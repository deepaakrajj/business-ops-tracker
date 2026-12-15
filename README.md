# Business Operations Practice Tracker

Practice Excel tracker for reimbursements, purchase requests, and P-Card verification. All data is fictional.

## Tabs
- **Reimbursements**: who is owed money, missing paperwork, days open
- **Purchases**: each order from request to payment
- **P-Card**: card charges checked against receipts and documents
- **Summary**: counts, totals, and flags

## Flags
| Flag | Rule | Source |
|---|---|---|
| Missing docs | Required document marked N | FIN 420-01 |
| Past deadline | Open more than 60 days | FIN 420-01 |
| Extra approval | Over $1,000 | FIN 420-01 |
| Over limit | Over $10,000 | P-Card Guide |
| Split purchase | Same cardholder, merchant, date | P-Card Guide |
| Past 30 days | Not approved in 30 days | P-Card Guide |
| Stuck | Same stage more than 14 days | My rule |
| Variance | Statement and receipt differ | My check |

## How to use
Type in the white cells or pick from the drop-downs. Flags and the Summary update automatically. Day counts use TODAY().

## Also included
`Deepak_Reimbursement_PCard_Checklist.pdf`: 1-page checklist and follow-up steps.

## Sources
- ASU FIN 420-01, Faculty and Staff Reimbursements (rev. 11/1/2025)
- ASU P-Card Guide (02/10/2025)

Built by Deepak Raj Vinoj Rajishree, Dec 2026.
