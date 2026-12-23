# Interview learning guide

## Prepare in 15 minutes

1. Run the January CLI and identify the row where DEV-06 triggers two checks. Then find the matching asset row and invoice rows in the CSV files.
2. Change a copy of the fixture: correct LINE-06B's customer from CUSTOMER-B to CUSTOMER-A, retaining both lines, and rerun with `--data-dir`. Expect one less anomaly, but the multiple-lines review flag should stay.
3. Run February and explain why DEV-02's January missing-bill finding disappears.
4. Read the invoice anti-join, then sketch how you would replace current device/SIM snapshots with valid_from/valid_to records.

## Questions to be ready for

- **Why not inner-join all four files?** Inner joins silently drop unmatched records. Reconciliation needs to keep the missing links and report which source is absent.
- **How do you avoid charge normalization or join fan-out errors?** Define each grain first. Preserve uniqueness at extraction, group invoice rows by device and month for billing counts, and keep row-level evidence separately. Avoid SUM after an unrestricted many-to-many join.
- **Could two lines be legitimate?** Yes. Some plans have recurring and one-time charge components. This fixture has no charge type and can only flag multiplicity for review.
- **How would you make it production-ready?** Enforce source completeness and delivery cutoffs, model effective dates, handle corrected lines and late arrivals, keep immutable source provenance and monitor exceptions by rule and source. At Spark scale, partition large invoice tables by month and check join skew; test those decisions against real distributions before claiming gains.
- **What did you actually do?** This is an AI-assisted prototype. Describe only work you personally ran, inspected, changed or can explain. Do not present these toy findings as employer data or production experience.

## Migration validation exercise

Imagine a reporting platform is being migrated. Before switching users to the new platform, compare reports at the same billing period and business grain; do not compare one month's total against another. This small project demonstrates why that matters.

From the repository root, run:

```bash
python3 reconcile.py --month 2027-01 > january.json
python3 reconcile.py --month 2027-02 > february.json
python3 -m unittest -v
````

Expected results on the supplied synthetic snapshots:

| Check | January 2027 | February 2027 |
|---|---:|---:|
| Asset rows | 6 | 6 |
| Invoice lines in month | 7 | 1 |
| Exception rows | 7 | 5 |
| Missing invoice flags | 1 | 3 |

Notice DEV-02: the active SIM has a February invoice but no January invoice. An unrestricted join would incorrectly clear the January missing-invoice flag. DEV-06 demonstrates a second pitfall: two invoice line IDs can belong to one device, so counting device rows after joining to invoices can overstate the asset count.

To validate a real old-versus-new migration, first agree the meaning of each metric and the effective date of each input. Compare record counts and amount totals by billing month, then compare source keys and rows to classify missing records, duplicates, changed values and agreed business-definition changes. Only after resolving differences and checking source completeness should the team approve cutover. These are recommended production checks, not capabilities implemented by this prototype.

The five unit tests and both CLI runs were checked against the supplied fixtures. Generated JSON reports are local comparison artifacts and should not be committed.
