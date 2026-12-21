# GHOST 2.0 — Financial Safety Build, status report

**Date:** 21 December 2026, 04:30 EET
**Baseline:** `land/dec15` = `a87adce7344f3644a3b0dc23f86697c95f11df53`
**Repo:** https://github.com/youssef-elqady/GHOST-2.0

## Rules in force for every item

One branch per item, cut from the baseline. Tests written first that fail on the unfixed code, then the fix, then every CI workflow green, then a pull request opened for verification only. Nothing is merged. `main` is never touched. No migration, no schema change and no change to a financial rule, price or policy without the owner's explicit approval. No work against the real venue database. Every claim carries a run ID.

## Where the build stands

| Item | Subject | State |
|---|---|---|
| 1 | Treasury concurrency protection | Closed |
| 2 | Partial refunds and the profit figure (DEF-2) | Closed |
| 3 | Supplier accounts and receipt payments (QA-AX03) | Closed |
| 4 | Expense, withdrawal and payment sources | Closed |
| 5 | Inventory and recipes, no double deduction | Closed |
| 6 | Cashier permissions | API closed, then reopened by an independent review with two real holes; fix in progress |
| 7 | Duplicate product names | Step 1 approved and in progress; no migration |
| 8 | Session timing | Report delivered, no code changed, two decisions open |

## Item 6 — cashier permissions

**What was wrong.** A cashier could read the whole debtors register; could see the Admin's expense recorded on the same cash drawer; and received every worker's daily wage inside the attendance card.

**What the change does.** The debts screen requires a name before it answers; the Admin's drawer entries are stripped from the cashier's view while the Admin still reads everything; the wage field is removed from the shared attendance payload entirely and served to the Admin from a separate Admin-only endpoint (`GET /api/worker-attendance/rates`); a cashier's withdrawal naming another employee is refused with 403 and writes nothing, where it used to be silently recorded against him.

**Evidence on head `8006ef6`.** Backend CI `50682279554` 1,482 of 1,482 passed, including fourteen new tests named after each case. SQL Server integration `50682279506` green. Frontend CI `50682279622` and Frontend tests `50682279555` green. PR #44, draft, verification only.

**Independent review of that fix.** A second reviewer read the diff and its claims were then checked against the branch. Two findings are real holes in the fix itself:

1. The debt search still permits enumeration. The controller accepts any non-whitespace search and the store matches with a folded `Contains`, so a cashier typing a single common letter receives up to fifty debtors, and repeated fragments slice past the cap. The rule is that a cashier cannot browse the register, and the current change does not enforce it.
2. The fifty-row cap is applied before the "owes money" filter, so settled customers consume cap slots and a genuine debtor can be missing with no truncation signal.
3. Smaller: a search that folds to empty returns 200 with an empty list instead of 400; the Admin attendance table prints a dash when the rates read fails or is still loading, which reads as "no rate"; and the 403 also fires when no beneficiary is named at all.

The review also named test gaps that matter more than the code holes: the debt tests run on EF InMemory, so SQL Server `LIKE` and collation behaviour is unproved; the browser assertions on the debts panel check a zero count on an asynchronously loaded screen and can pass before the load finishes; and the drawer test never covers an Admin-recorded withdrawal or another staff member's entry.

**State of item 6.** Not closed. Fixes for 1, 2 and 3 are in progress with SQL Server-level tests, and the test gaps are being closed in the same pass. The UI half additionally needs a real browser run that has not happened yet: the workflow that produces it is `workflow_dispatch` only and its file is not on the default branch, so the "Run workflow" button does not exist in the web UI at all. It is dispatched with:

```
gh workflow run 434613678 --ref fix/cashier-read-scope-a87adce -f grep="cashier: no wage on the attendance card"
```

That run produces six screenshots from the real rendered pages: the cashier's attendance card with no wage, the debts screen before and after a name, the cashier's drawer panel without the Admin's expense, the Admin attendance table with the day-rate column, and the Admin worker money screen.

## Item 7 — duplicate product names

**Finding.** There is no uniqueness rule on product names anywhere. The column carries a plain index; uniqueness is enforced only on barcode and SKU; the only guard is on the staff quick-add screen and it uses a weaker rule (spacing and lower-case) than the shared fold the rest of the system uses, so it misses Arabic letter variants, Arabic-Indic digits and tatweel. The admin product screen has no check at all. The seed already assumes names are unique, so the seed and the API disagree today.

**Cost of a duplicate.** Stock splits across two rows and neither shows the real balance; two prices for one item; a recipe pointing at one row deducts nothing when the other row is sold; reports split the item; and `GHOST.Seed --apply` throws and rolls back, so new items cannot be loaded.

**Approved scope, step 1 only.** Use the system's own normalization, the same one the seed uses, covering Arabic letter variants and spacing. Products and ingredients share one namespace. A server-side guard on create, on edit and on the staff quick-add. On a duplicate, refuse the operation and show the existing record's name clearly. No migration, no unique constraint, no merge, no rename, no delete, no touching historical data.

**Before any migration.** A duplicate audit on the existing data using the system's real normalization rather than simplified SQL; the full list of duplicate groups; the records that may legitimately be different items despite similar names; and a separate plan per group with nothing automatic.

## Item 8 — session timing

Read-only report, no calculation changed.

**Time source.** One function in the API process supplies every session timestamp, in UTC, stored as `datetimeoffset`. Nothing reads the database clock and no endpoint accepts a time from the client. In practice the venue PC's own clock is the single authority for every pound of play time, and a session starts when the server handled the request, not when the customer sat down. The test-only clock override exists only under a test flag, loopback and a `GHOST_E2E_` database.

**Paused time.** Excluded from the bill completely, through the union of pause windows clipped to the segment, floored at zero. An open pause is counted to the calculation instant; a pause closed late is deducted for its whole stored window; overlapping pauses are deducted once. There is no path that edits or deletes a pause row.

**Boundaries.** Start is the segment's own timestamp for billing and the session's creation timestamp for the time limit, which are two separate reads of the same clock, microseconds apart. End is the segment end; nothing after it is billed. A timed session closes at exactly its limit, written up to fifteen seconds late but never early. After a power cut the session ends at the last saved heartbeat, so up to thirty seconds of play is not billed, and the outage itself is stored as a closed pause.

**Rounding.** Per segment the amount is exact to the tick; the segment amounts are summed and exactly one `decimal.Round(total, 0, AwayFromZero)` is applied per session. No minimum charge, so a very short session can be free.

**Worked examples at 60 EGP per hour.** Sixty minutes of play with ten minutes paused: fifty billable minutes, 50 EGP. A forty-five-minute limit closes at exactly forty-five minutes: 45 EGP. The same session with a ten-minute pause inside still closes at forty-five wall-clock minutes, leaving thirty-five minutes of play and a 35 EGP bill: the pause consumes the player's time and the venue keeps those ten minutes.

**Two things worth deciding.** A half-pound boundary: forty-five minutes at 30 EGP per hour is 22.50, which should round to 23, but the microseconds lost between the two start timestamps can make it 22.4998 and round to 22, so the same session at the same rate can produce two different pounds. And in a timed session a pause currently eats the player's time rather than extending the limit.

**Three display-level disagreements**, none of them in the calculation: the receipt prints wall-clock duration when the billable figure is zero for a fully paused segment; the staff screen's live estimate subtracts each pause separately instead of their union, so overlapping pauses show less play and less money than the server will charge; and the "session past its time" alert measures billable duration, so a session held on pause past its wall-clock limit raises no alert even though the sweep will close it.

**Not covered by any test:** the start-timestamp gap and the half-pound flip, the receipt fallback, the client estimate with overlapping pauses, and a startup race between outage recovery and the timed sweep, both of which are concurrent background services.

## Open decisions for the owner

1. Item 8: in a timed session, should a pause continue to consume the player's time, or extend the limit?
2. Item 8: leave the half-pound boundary as it is, or align the billing start with the countdown start so the same session cannot produce two different pounds?
3. Item 6: the two smaller findings, the dash in the Admin attendance table on a failed rates read, and the 403 firing when no beneficiary is named, are reported and unchanged pending a decision.
4. Item 7: after the duplicate audit, a decision per duplicate group; nothing automatic will be applied.

## What is not claimed

No item is merged, `main` is untouched, no migration has been written, and no real venue data has been read or changed. Item 6 is not signed off, and its UI half has no browser evidence yet.
