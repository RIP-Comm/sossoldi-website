---
title: "Importing a CSV file"
navTitle: "CSV import"
description: "The layout of the Sossoldi CSV file, a template to start from, and what every import error code means."
lead: "The layout of the Sossoldi CSV file, a template to start from, and what every import error code means."
order: 35
updated: "2026-12-12"
---

Sossoldi can import a CSV file from **Settings → Import/Export → Import data → From Sossoldi CSV**. The file is a full backup of your data, with one row per record: accounts, categories, transactions, recurring transactions, budgets and currencies all live in the same file.

Before writing anything, Sossoldi checks the whole file. If something is wrong, **nothing is imported**: the app lists every problem with its row, its column and an error code. Each code is explained in [Error codes](#error-codes) below.

## Before you start

- **Start from an export.** The easiest way to get a valid file is to export your data (**Settings → Import/Export → Export data → Sossoldi CSV**), edit it and import it again. If you are starting from zero, download the [template](#template).
- **The import replaces all your data.** Every account, category, transaction, recurring transaction and budget currently in the app is deleted and replaced by the rows in the file. Currencies are the only exception: if the file has no `currency` rows, the currencies already in the app are kept.
- **Edit the file with a text editor.** Spreadsheets often rewrite dates in the local format when they save (for example `11/27/26 13:24`), and those dates are refused with [CSV-DATE-INVALID](#csv-date-invalid). If you use a spreadsheet, check the date columns before importing.

## File layout

- **First row:** the column names. One of them must be `table_name`.
- **Every other row:** one record. Its `table_name` cell says which table it belongs to, and only the columns of that table are filled; the others stay empty.
- **Separator:** comma (`,`), semicolon (`;`) or tab. Sossoldi picks the one used in the first row.
- **Encoding:** UTF-8 (with or without BOM) or Latin-1. Both Windows (`CRLF`) and Unix (`LF`) line endings are accepted.

## Value formats

| Kind | Format |
|---|---|
| Dates | `YYYY-MM-DD`, optionally followed by the time: `2026-01-31`, `2026-01-31 12:00:00`, `2026-01-31T12:00:00.000` |
| Numbers | dot as decimal separator, no thousands separator: `1250.50` |
| Amounts | always positive: the type gives the direction |
| Transaction type | `OUT` (expense), `IN` (income), `TRSF` (transfer) |
| Category type | `OUT` (expense), `IN` (income) |
| Recurrence | `DAILY`, `WEEKLY`, `MONTHLY`, `BIMONTHLY`, `QUARTERLY`, `SEMESTER`, `ANNUAL` |
| Yes/No columns | `1` (yes) or `0` (no): `active`, `mainAccount`, `countNetWorth`, `recurring`, `mainCurrency` |
| Ids | whole numbers greater than 0, unique within each table |
| Empty cell | no value |

### Links between tables

Rows refer to each other by id, and the row they refer to must be in the same file:

- `idBankAccount` and `idBankAccountTransfer` use the `id` of a `bankAccount` row;
- `idCategory` and `parent` use the `id` of a `categoryTransaction` row.

A transfer (`TRSF`) needs both accounts: `idBankAccount` is where the money leaves, `idBankAccountTransfer` is where it arrives. Income and expenses leave `idBankAccountTransfer` empty.

## Tables and columns

Columns marked with **\*** are required: a row of that table cannot leave them empty, and the column must be in the first row. The others can stay empty.

| Table | Columns |
|---|---|
| `bankAccount` | `id`, `name`\*, `symbol`\*, `color`\*, `startingValue`\*, `active`\*, `mainAccount`\*, `countNetWorth`, `position`, `createdAt`\*, `updatedAt`\*, `deletedAt` |
| `categoryTransaction` | `id`, `name`\*, `type`\*, `symbol`\*, `color`\*, `note`, `parent`, `position`, `createdAt`\*, `updatedAt`\*, `deletedAt` |
| `transaction` | `id`, `date`\*, `amount`\*, `type`\*, `note`, `idCategory`, `idBankAccount`\*, `idBankAccountTransfer`, `recurring`\*, `idRecurringTransaction`, `createdAt`\*, `updatedAt`\* |
| `recurringTransaction` | `id`, `fromDate`\*, `toDate`, `amount`\*, `type`, `note`\*, `recurrency`\*, `idCategory`\*, `idBankAccount`\*, `lastInsertion`, `createdAt`\*, `updatedAt`\* |
| `budget` | `id`, `idCategory`\*, `name`\*, `amountLimit`\*, `active`\*, `createdAt`\*, `updatedAt`\* |
| `currency` | `id`, `symbol`\*, `code`\*, `name`\*, `mainCurrency`\* |

An export also contains columns and tables used by bank synchronisation (`ebAccountUid`, `iban`, `lastSyncAt`, `bankConnection`, …). Leave them as exported, or empty in a file you write yourself.

## Template

[Download the template](/assets/docs/csv-import/sossoldi_template.csv) (`sossoldi_template.csv`). It contains one account, one expense category and one expense of 25.50 in that category, with the same columns as an export, and imports without errors. Replace the example rows with your own and add as many rows as you need.

## Error codes

Every problem found in the file is reported with a code. When the same problem repeats in the same column, the rows are grouped: `Rows 6, 7, 8 and 2 more (transaction), column "date"`. The app shows the first five problems: fix them and import again to see the next ones.

### CSV-FILE-EMPTY

The file is empty, or it has the first row but no records. Check that you picked the right file.

### CSV-HEADER-TABLE-MISSING

The first row has no `table_name` column, or the first row is not the list of column names. Copy the first row from an export or from the [template](#template).

### CSV-HEADER-DUPLICATE

The same column name appears twice in the first row. Remove one of the two columns.

### CSV-ROW-LENGTH

The row has more or fewer values than there are columns in the first row. This usually means an extra or missing separator, or a note that contains a comma without being enclosed in double quotes (`"Dinner, drinks"`).

### CSV-TABLE-UNKNOWN

The `table_name` cell is empty or is not one of the Sossoldi tables. The names are case-sensitive: `bankAccount`, `categoryTransaction`, `transaction`, `recurringTransaction`, `budget`, `currency`.

### CSV-COLUMN-UNKNOWN

The row has a value in a column that its table does not have, for example an `amount` in a `bankAccount` row. Leave that cell empty. See [Tables and columns](#tables-and-columns).

### CSV-COLUMN-MISSING

A column required by a table in the file is missing from the first row. It is reported once per table: add the column to the first row and fill it in for the rows of that table.

### CSV-VALUE-MISSING

A required column is in the first row, but the cell of this row is empty. Fill it in.

### CSV-NUMBER-INVALID

The cell must contain a number. Use a dot as decimal separator and no thousands separator: `1250.50`, not `1.250,50`.

### CSV-INTEGER-INVALID

The cell must contain a whole number, such as a colour, a position or the id of another row.

### CSV-BOOLEAN-INVALID

Yes/No columns accept only `1` (yes) and `0` (no).

### CSV-DATE-INVALID

The date is not in the `YYYY-MM-DD` format, or it does not exist (for example `2026-02-30`). Dates rewritten by a spreadsheet, such as `11/27/26 13:24`, fall in this case: put them back in the `2026-11-27 13:24:00` form.

### CSV-VALUE-NOT-ALLOWED

The column accepts only a fixed list of codes, such as the transaction type (`OUT`, `IN`, `TRSF`) or the recurrence. The message lists the allowed codes; they are case-sensitive.

### CSV-ID-DUPLICATE

Two rows of the same table have the same `id`. Each id must be unique within its table; rows of different tables may share an id.

### CSV-ID-INVALID

The `id` is zero or negative. Use a whole number greater than 0.

### CSV-AMOUNT-NEGATIVE

The amount of a transaction or recurring transaction is negative. Write the amount without a sign and use the type for the direction: `OUT` for an expense, `IN` for an income.

### CSV-ACCOUNT-NOT-FOUND

The row refers to an account id that is not among the `bankAccount` rows of the file. Since the import replaces all your data, the account must be in the file too: add its row or fix the id.

### CSV-CATEGORY-NOT-FOUND

The row refers to a category id that is not among the `categoryTransaction` rows of the file. Add the category or fix the id.

### CSV-CATEGORY-PARENT-LOOP

A category is its own parent, directly or through other categories (A inside B, B inside A). Empty the `parent` cell of one of them.

### CSV-TRANSFER-DESTINATION-MISSING

A transfer (`TRSF`) has no destination account. Fill in `idBankAccountTransfer` with the id of the account that receives the money.

### CSV-TRANSFER-DESTINATION-UNEXPECTED

An income or an expense has a destination account. Only transfers have one: empty `idBankAccountTransfer`, or change the type to `TRSF`.

### CSV-MAIN-ACCOUNT-MULTIPLE

More than one account has `mainAccount` set to `1`. Keep `1` on one account and set the others to `0`.

### CSV-MAIN-CURRENCY-MULTIPLE

More than one currency has `mainCurrency` set to `1`. Keep `1` on one currency and set the others to `0`.

### CSV-DATABASE-REJECTED

The row passed every check above, but the database refused it. The message contains the database error. If the file was not edited by hand, [open an issue](https://github.com/RIP-Comm/sossoldi/issues) and attach the message.
