# Statement Parsing

The core pipeline: a file in, transactions waiting in the review queue out.

> **Have a statement from a bank Lumio does not parse well?** Real samples are what parsers are built from. Send one (redacted as you like) to **peterbaikov12@proton.me** — see [Wanted: real bank statements](https://github.com/symonbaikov/lumio#-wanted-real-bank-statements-for-parser-development) in the README.

## Pipeline

```
Upload (POST /statements/upload)
 └─ SHA-256 file hash          → same hash in this workspace: 409 STATEMENT_DUPLICATE_FILE (+ duplicateStatementId)
                                 same name + size within 5 min: 409 STATEMENT_DUPLICATE_RECENT
                                 (both under a pg advisory lock; allowDuplicates bypasses them)
 └─ Statement saved as UPLOADED
 └─ BullMQ queue `statement-parsing` (jobId = statementId, 3 attempts, exponential backoff)
 └─ StatementParsingProcessor  → concurrency STATEMENT_PARSING_CONCURRENCY (default 5 per worker)
     └─ status PROCESSING
     └─ text extraction        → pdfplumber for PDFs (PDF_PARSE_TIMEOUT_MS, default 60 s), Tesseract OCR for images
     └─ ParserFactoryService   → detect bank + file type, first parser whose canParse() is true
     └─ parse()                → ParsedStatement; parserUsed / parserVersion recorded
     └─ metadata extraction, optional AI reconciliation (only when AI is on), balance validation
     └─ createTransactions     → categorization (rules → payee history → optional AI), tax assignment,
                                 fingerprint duplicates marked isDuplicate (kept, not dropped),
                                 all in one DB transaction
     └─ COMPLETED — or NEEDS_REVIEW when the balance does not reconcile
        (kept out of analytics until POST /statements/:id/confirm-balance)
     └─ emits import.committed
 └─ Review queue               → every row waits until a person confirms it
```

`StaleStatementReaper` re-enqueues statements that got stuck in processing. Import-preview sessions (`import` module) go through `commitImport`, which adds cross-statement dedupe and transfer pairing.

**Only confirmed rows count.** Dashboards, reports, budgets and the ledger read the "counted" rows — `isVerified = true` and `isDuplicate = false` (`common/utils/counted-transactions.util.ts`). A freshly imported statement changes nothing in the numbers until its rows are approved in Review. Categorization never guesses a category from free text alone; rows nothing matched stay uncategorised in the queue.

Limits: 10 MB per file (`config/multer.config.ts`), up to 5 files per multi-file upload.

## Parsers

`backend/src/modules/parsing/parsers/`, registered in this order in `ParserFactoryService`:

| Parser | Input |
|---|---|
| `BerekeNewParser` / `BerekeOldParser` | Bereke Bank PDF, two formats, shared `bereke-base` |
| `KaspiParser` | Kaspi Bank PDF — native table extraction |
| `HapoalimParser` | Bank Hapoalim / Isracard PDF and images (Hebrew, RTL) |
| `GenericPdfParser` | Any other PDF (`BankName.OTHER`) — pdfplumber tables first, an OpenAI-compatible model only as a fallback |
| `ExcelParser` | XLSX / XLS |
| `CsvParser` | CSV with delimiter sniffing and per-bank column presets (`csv-presets.ts`: Revolut, Wise, N26, Monzo, Starling, Chase, Bank of America, Capital One, American Express, Wells Fargo, PayPal, ING, Rabobank, Sparkasse / DKB, Commerzbank, Nordea, Santander UK, Barclays, HSBC, Lloyds, T-Bank) |
| `DocxParser` | DOCX tables |
| `OfxParser` | OFX / QFX |
| `QifParser` | QIF |
| `Camt053Parser` | ISO 20022 CAMT.053 XML |
| `Mt940Parser` | SWIFT MT940 |

Images are OCR'd in the processing service before the factory runs.

Order matters: the factory takes the **first** parser whose `canParse()` returns true — native parsers before `GenericPdfParser`, the catch-all.

Bank detection is evidence-based: the factory reads the header block (lines before the first date + amount line) and matches bank-name patterns in Latin, Cyrillic and Hebrew, collecting `evidence` strings for the logs. Known banks are in `BankName` (`entities/statement.entity.ts`); supported file types in `FileType` (PDF, XLSX, CSV, IMAGE, DOCX, OFX, QIF, CAMT, MT940, XML).

## The parser contract

```ts
export interface IParser {
  canParse(bankName: BankName, fileType: FileType, filePath: string, cachedText?: string): Promise<boolean>;
  parse(filePath: string, cachedText?: string, ocrConfidence?: number): Promise<ParsedStatement>;
  getVersion?(): string;
}
```

`cachedText` is the already-extracted text — **use it** instead of re-reading the file; extraction is the expensive step. `ocrConfidence` tells the parser how far to trust OCR text.

`getVersion()` is stored on the statement (`parsingDetails.parserVersion`), so a bad import can be traced to the parser build that produced it. Bump it when output changes intentionally.

## Adding a bank

**A bank that exports CSV** usually needs only a preset: add its column mapping to `csv-presets.ts` and a test.

**A bank with its own PDF layout:**

1. Get a real sample. Keep the original in `backend/golden-private/<bank>/` — that directory is git-ignored and never leaves your machine.
2. Dump the raw structure:
   ```bash
   npm --prefix backend run parse:tables -- /path/to/statement.pdf
   ```
3. Extend `BaseParser` or `BaseTabularParser` in `modules/parsing/parsers/`. Tabular banks usually only need column mapping.
4. Make `canParse()` strict — match on issuer markers, not on "it's a PDF". A loose `canParse()` steals files from other parsers because the factory takes the first match.
5. Register it in `ParserFactoryService`'s list, **before** `GenericPdfParser`.
6. Add the bank to `BankName` and to the frontend supported-banks page.
7. Add a golden test (below).

## Golden tests

Golden tests pin a parser's full output for a real statement.

```bash
# 1. Anonymize a copy (needs qpdf 12+). Long digit runs are re-hashed consistently;
#    names and other text are swapped with --replace. Amounts, dates and balances stay.
cd backend
python3 scripts/anonymize_statement_pdf.py golden-private/kaspi/real.pdf golden/kaspi/case.pdf \
    --replace "Иванов=Петров" --replace "*3454=*7781"
#    (--dump lists the text runs, to see what still needs replacing)

# 2. Record the expected output next to it, then read it by hand before committing
npm run golden:record -- golden/kaspi/case.pdf   # or --all

# 3. Run the suite
npm run test:golden
```

Only anonymized files go in `backend/golden/<bank>/` (committed). Originals stay in `backend/golden-private/`.

## Debugging a bad import

```bash
npm --prefix backend run parse:debug -- /path/to/statement.pdf            # what the pipeline makes of it
npm --prefix backend run parse:diff  -- /path/to/statement.pdf expected.json  # compare with a recorded result
```

| Symptom | Look at |
|---|---|
| Wrong parser chosen | Factory `evidence` in the logs; tighten the winning parser's `canParse()` |
| Dates or amounts off | The parser's own column mapping first, then the shared amount/date helpers it uses |
| Statement stuck in NEEDS_REVIEW | Opening/closing balance vs the sum of rows — a missed or doubled row, or a sign flipped |
| Rows marked duplicate | The transaction fingerprint (`transactions/services/transaction-fingerprint.service.ts`) and cross-statement dedupe |
| Statement stuck in PROCESSING | The `statement-parsing` queue and worker logs; `StaleStatementReaper` re-enqueues it |

Several services in `parsing/services/` are **not wired** into the live pipeline — their providers are commented out in `parsing.module.ts`: parsing rules, statement normalization, text cleaning, column validation / auto-fix, checksum validation / auto-fix, quality logging / metrics, bank profiles, feature flags and profile config. Do not debug there. (`IntelligentDeduplicationService` is used only by import sessions.)

## Idempotency

Re-uploading the same file is refused by design: statements carry a SHA-256 `fileHash`, and upload endpoints accept an `Idempotency-Key` header persisted in the `IdempotencyKey` entity. A statement in the trash (soft delete via `deleted_at`) still holds its hash, so the same file is refused until it is restored or deleted permanently (`DELETE /statements/:id?permanent=true`). Do not bypass the hash check to "force" a re-import; `allowDuplicates` exists for the rare deliberate case.
