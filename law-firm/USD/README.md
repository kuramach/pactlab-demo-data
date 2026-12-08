# Marlowe Ashby Inc. — Law firm (USD)

**Fictional target.** Marlowe Ashby Inc. is the management company of a 130-lawyer insurance-defence practice with offices in Arizona, California and Utah. A PE-backed platform buys it through a management services organization (MSO); the lawyers keep the practice in their own professional corporation.
Based in Columbus, Ohio, United States; reports in USD. Data runs October 2024 to September 2026.

> Synthetic demo data. Every company, person, address, account and figure here is invented.

## Before you start

- Download this whole folder (on GitHub: **Code → Download ZIP** at the top of the repository, then unzip).
- Sign in to Pactlab. The steps take about 15 minutes.
- You upload **10 CSV files** and **5 PDFs**. Nothing else.
- **Never upload the `.md` files** in `documents/`. They are the text each PDF is built from; Pactlab reads the PDFs.
- `vdr-index.csv` is for reference only (how a data room would list these files). Do not upload it.
- Text in **bold** below is a button, tab or option exactly as Pactlab shows it.

## Two ways to test this company

- **Part A — Buyer side** (Steps 1 onwards): you are a buyer doing diligence on Marlowe Ashby Inc..
- **Part B — Seller side** ([below](#part-b--seller-side-run-a-bid-process)): you are Marlowe Ashby Inc., inviting several buyers — they ask questions, then offer or pass, and you choose one. Uses `bidders.csv`.
- Each part starts its own Pact, so you can do either one, or both.

# Part A — Buyer side

## Step 1 — Start the Pact

1. Click **Start a Pact** (top right).
2. **Name the Pact** — Pact name: `Project Marlowe` · Base currency: **USD** → **Next**.
3. **Buying entity** — Legal or trading name: `Demo Buyer` · **Private** → **Next**.
4. **Selling entity** — Legal or trading name: `Marlowe Ashby Inc.` · **Private** · What kind of company is it?: **Law firm** → **Next**.
5. **Asking price** — choose **We have an asking price**, then:

   | Field | Enter |
   |---|---|
   | Asking price | `34000000` (USD 34,000,000) |
   | Currency | **USD** |
   | Quoted as | **Enterprise value** |
   | Where it came from | **Teaser or information memorandum** |
   | Date quoted | 30 September 2026 |
   | Of which earn-out, Note | leave empty |

   → **Next**. (This is the seller's ask: 1.4× the September 2026 billed revenue run-rate. The demo shows how far the evidence supports it.)
6. **Review and start** — check the summary → **Start Pact**.

**You should see:** the Pact overview for `Marlowe Ashby Inc.`, with the asking price USD 34,000,000.

## Step 2 — Upload the billing export

1. Open the **Sources** tab → **Upload billing export**.
2. *1. Where is the export from?* → **Pactlab standard template**.
3. *2. Choose the file* → `invoice-lines.csv` → **Upload and map columns**.
4. The columns are matched for you. Click **Check every row**, then **Import 168 lines**.

**You should see:** a green message ending "Finances now include them." The **Finances** tab now shows the revenue ledger.

## Step 3 — Upload the industry data

Open the **Sources** tab and scroll to **Industry data**. Upload these files one at a time:

| # | Click | Choose the file | Then | Button should read |
|---|---|---|---|---|
| 1 | **Upload office register** | `office-register.csv` | **Upload and map columns** → **Check every row** | **Import 4 rows** |
| 2 | **Upload ownership regime by state** | `ownership-regime.csv` | **Upload and map columns** → **Check every row** | **Import 3 rows** |
| 3 | **Upload structure register (management and licensed entities)** | `structure-register.csv` | **Upload and map columns** → **Check every row** | **Import 16 rows** |
| 4 | **Upload fees by client and originator** | `matter-billing.csv` | **Upload and map columns** → **Check every row** | **Import 399 rows** |
| 5 | **Upload wip, unbilled and receivables ageing** | `wip-ar-ageing.csv` | **Upload and map columns** → **Check every row** | **Import 30 rows** |
| 6 | **Upload carrier panel rates** | `panel-rates.csv` | **Upload and map columns** → **Check every row** | **Import 24 rows** |
| 7 | **Upload partner register** | `partner-register.csv` | **Upload and map columns** → **Check every row** | **Import 5 rows** |
| 8 | **Upload conflicts check** | `conflicts-check.csv` | **Upload and map columns** → **Check every row** | **Import 5 rows** |
| 9 | **Upload trust account reconciliations** | `trust-reconciliations.csv` | **Upload and map columns** → **Check every row** | **Import 21 rows** |

**You should see** after each import: "… imported … Industry checks ran on them". Some findings may already appear as drafts; that is expected.

## Step 4 — Upload the documents

Open the **Documents** tab. Under **Upload a document**, upload each PDF from the `documents/` folder, one at a time — choose the file, set **Data class**, leave **Keep away from AI** unticked, click **Upload**.

| # | File | Data class | What it is |
|---|---|---|---|
| 1 | `documents/01-information-memorandum.pdf` | **business information** | Information memorandum: growth, offices and the retention claim |
| 2 | `documents/02-management-services-agreement.pdf` | **business information** | Management services agreement between the MSO and the lawyer-owned practice |
| 3 | `documents/04-ownership-regime-memo.pdf` | **business information** | Counsel's memo on who may own the practice, what it must hold and fee splitting in each state (the ownership regime register's source) |
| 4 | `documents/03-professional-liability-policy.pdf` | **business information** | Malpractice (professional liability) policy declarations |
| 5 | `documents/99-data-room-extracts.pdf` | **financial information** | Every CSV extract in this folder as one paged PDF, so findings can cite a page |

**You should see:** all 5 documents listed on the **Documents** tab.

## Step 5 — Upload the P&L by year

Open the **Sources** tab, scroll to **Industry data** and click **Upload profit and loss (p&l)**.

1. Choose `pnl.csv` → **Upload and map columns**. Pactlab reads the four years across the columns (FY2022 to FY2025).
2. Say what each line is: *Legal fee revenue* is **Revenue**, the two lines starting *Cost of* are **Cost of revenue**, and the rest are **Operating expenses**.
3. **Check every row**, then **Import 32 rows**.

**You should see:** the import succeed. **Finances** shows the four years side by side with fees, realization and collection, and the checks in the next step read every year.

## Step 6 — Run the checks and review the findings

1. Open the **Findings** tab → **Run law firm checks**.
2. **You should see exactly these 17 findings** (running the checks again adds nothing):

   1. **Two-entity structure: what sits with the MSO and what with the practice** — `structure-register.csv`, `office-register.csv` and `ownership-regime.csv` — each side's items with their headcounts and annual amounts, the four offices and their lawyers, and each state's regime as counsel's memo states it.
   2. **1 item the services company holds in CA must sit with the licensed practice** — `structure-register.csv` puts six contract attorneys (S-009) with the MSO in California, where `ownership-regime.csv` reserves lawyer staff to the practice. Phoenix's fees sit with the MSO too, and draw no finding: counsel's memo says Arizona permits it.
   3. **The services agreement’s fee is a share of the practice’s collections, where fee splitting is prohibited** — `structure-register.csv` (S-016, MSA §4.1: 32% of collected legal fees) read against California's regime in `ownership-regime.csv`.
   4. **Revenue growing while realization falls, FY2022–FY2025** — `matter-billing.csv` — realization FY2022 93.0%, FY2023 90.5%, FY2024 88.0%, FY2025 85.0% while fees billed grew every year (FY2022 USD 18,372,550, FY2023 USD 19,510,791, FY2024 USD 21,107,413, FY2025 USD 22,805,484).
   5. **Fee mix, twelve months to 2026-09** — `matter-billing.csv` — hourly, flat, contingency and subscription fees, each with its risk read.
   6. **One carrier panel is 32.9% of fees: Granite Mutual Insurance (synthetic)** — `matter-billing.csv`, panel work over the twelve months to September 2026.
   7. **Panel rate held flat by Granite Mutual Insurance (synthetic), 2022–2025** — `panel-rates.csv` — the partner rate unchanged for four years.
   8. **Panel rate cut by Bayline Casualty (synthetic), 2025** — `panel-rates.csv` — the partner rate cut in 2025.
   9. **Two originators carry 71.0% of the work** — `matter-billing.csv` and `partner-register.csv` — O-01 49.0% (age 64) and O-02 22.0% (age 61).
   10. **Retention of O-01 rests on a non-compete** — `partner-register.csv` — no MSO equity, no guarantee, a non-compete; covenants that restrict a lawyer from practising are largely unenforceable.
   11. **Retention of O-02 rests on a non-compete** — the same register; the memorandum's retention claim rests on these covenants.
   12. **Open matter adverse to a platform client: Corvid Logistics (synthetic) against Harbor Freight Lines (synthetic)** — `conflicts-check.csv`, hit CC-101, unresolved; CC-103 has a waiver on file and draws no finding.
   13. **Trust account reconciliation gap: IOLTA-1, 3 months** — `trust-reconciliations.csv` — April to June 2026 have no reconciliation date, and in May 2026 the client ledgers fall short of the book. A noted gap, not a clean pass.
   14. **Claims-made malpractice policy with no tail on file** — `documents/03-professional-liability-policy.pdf` — claims-made, and no extended reporting period described.
   15. **Public discipline on record: O-04** — `partner-register.csv` — a public reprimand in 2019.
   16. **P&L trend, 2022–2025** — every imported year side by side: revenue, growth, margins and the attorney, staff, malpractice and occupancy ratios.
   17. **Gross margin and Operating margin down across 2022–2025** — `pnl.csv` — gross margin 51.8% to 47.6%, operating margin 23.0% to 18.8%: attorney cost follows the hours worked while each hour bills for less.

3. Open each finding, read the quoted evidence, then click **Accept**, **Reject** or **Ask for support**. A person decides; Pactlab only drafts.

## Step 7 — Test the price

1. Open the **Valuation** tab → **New scenario**.
2. Fill in the valuation method's fields — the hint under each field says where its number comes from (usually the **Finances** tab) — and save.
3. Click **Run** on the scenario.

**You should see:** **Asking vs Sextant** — the asking price against the value the evidence supports, before and after the findings you accepted.

# Part B — Seller side: run a bid process

Here you are Marlowe Ashby Inc. You invite three bidders from `bidders.csv`, share a little, answer their questions and choose one.
Each bidder sees only their own bid — never another bidder's questions, offers or whether they passed. Part B checks that too.

**Addresses.** This folder holds no email addresses. Invite **an address you can read for each firm**: your own address with `+` and the firm's tag from `bidders.csv` added before the @ (for tag `harbor`: *yourname+harbor* at your email domain — Gmail, Outlook and most providers deliver it to you). On your own computer (`pnpm dev`) any made-up address works: every email Pactlab sends, invitations and sign-in codes, is written to `apps/api/.data/mail/`.

## Step B1 — Start the Pact as the seller

1. Click **Start a Pact** (top right).
2. Under *Who are you in this deal?* choose **We are selling (or raising)**. Pact name: `Project Marlowe Sale` · Base currency: **USD** → **Next**. (There is no buying-entity step.)
3. **Selling entity** — Legal or trading name: `Marlowe Ashby Inc.` · **Private** · What kind of company is it?: **Law firm** → **Next**.
4. **Asking price** — enter the same asking price as Part A, Step 1 (`34000000`) → **Next**.
5. **Review and start** — the Buyer box says *Bid process — you invite buyers once the pact starts* → **Start Pact**.

**You should see:** the **Bidders** page, with no bidders yet.

## Step B2 — Decide what bidders see

On **Bidders**, under **What bidders see**:

| Field | Enter |
|---|---|
| Shared summary | `Marlowe Ashby Inc. is the management company of a 130-lawyer insurance-defence practice with offices in Arizona, California and Utah. A PE-backed platform buys it through a management services organization (MSO); the lawyers keep the practice in their own professional corporation.` |
| Your data room (link) | `https://dataroom.example/law-firm` (Pactlab is not the data room; this is where you would grant access) |
| NDA | `Mutual NDA (synthetic): everything shared about Marlowe Ashby Inc. stays confidential.` |
| Offer deadline (UTC) | a date a week from today |

→ **Save**.

Then open the **Documents** tab and upload `documents/01-information-memorandum.pdf` with **Share with bidders** ticked (it is chosen at upload and cannot be changed later). Upload nothing else as shared — the rest stays with you.

**You should see:** "Saved. Bidders see the shared view once they accept the NDA." On Documents, `01-information-memorandum.pdf` is listed.

## Step B3 — Add the three bidders and invite them

On **Bidders**, for each row of `bidders.csv`:

| Bidding firm | Then invite | Tag |
|---|---|---|
| `Harbor Capital Partners (synthetic)` → **Add bidder** | your address with `+harbor` in *Invite someone from Harbor Capital Partners (synthetic)* → **Invite** | `harbor` |
| `Northline Strategic (synthetic)` → **Add bidder** | your address with `+northline` in *Invite someone from Northline Strategic (synthetic)* → **Invite** | `northline` |
| `Atlas Growth Equity (synthetic)` → **Add bidder** | your address with `+atlas` in *Invite someone from Atlas Growth Equity (synthetic)* → **Invite** | `atlas` |

**You should see:** three firms marked **Invited**, each listing the address you invited.

## Step B4 — Be each bidder (a private window per bidder)

For each bidder: open the invitation link (from the email, or the newest file in `apps/api/.data/mail/`) in a **private window**, create the account with the firm's name, sign in with the code, then **Accept and open the pact**.

1. You land on **Your bid** and see only the NDA. Click **I accept the NDA** — the shared summary, the data-room link and the shared document appear.
2. **Harbor Capital Partners (synthetic)**: ask `Can any customer or supplier contract be ended on a change of control?` → **Ask**. Then offer:

   | Field | Enter |
   |---|---|
   | Price | `31000000` (USD 31,000,000) |
   | Currency | `USD` |
   | Structure (cash, shares, earn-out…) | `Cash at close for 100% of the shares` |
   | Conditions | `Subject to confirmatory diligence and committed financing` |

   → **Submit offer**.
3. **Northline Strategic (synthetic)**: ask `Can you share the last three years of audited accounts?` → **Ask**. Then offer **Price** `29000000` (USD 29,000,000), **Structure** `80% cash at close, 20% earn-out over 24 months`, **Conditions** `Key-person retention for the founders` → **Submit offer**.
4. **Atlas Growth Equity (synthetic)**: accept the NDA, then type `Outside our sector focus this year.` as the reason → **Pass on this pact**.

**You should see**, as Northline Strategic (synthetic): your own question and offer only — nothing of Harbor Capital Partners (synthetic)'s question or offer, and no sign that Atlas Growth Equity (synthetic) passed. There are no deal tabs; trying `/deals/<id>/bidders` shows nothing of the seller's side.

## Step B5 — Answer the questions

Back as the seller (your normal window), on **Bidders** under **Questions from bidders**:

- Harbor Capital Partners (synthetic)'s question → answer `One customer contract has a change-of-control clause; it is in the shared documents.` → choose **All bidders (without naming who asked)** → **Answer**.
- Northline Strategic (synthetic)'s question → answer `FY2024 and FY2025 are audited; FY2026 closes in December. We will add them to the data room.` → keep **Only Northline Strategic (synthetic)** → **Answer**.

**You should see**, as Northline Strategic (synthetic) (refresh **Your bid**): your private answer, and under *Answered to all bidders* the change-of-control question — without the name of who asked it. Harbor Capital Partners (synthetic) sees the answer to all, but not Northline Strategic (synthetic)'s private one.

## Step B6 — Compare the offers

On **Bidders**, **Offers side by side** sets the two offers next to each other — price, structure, conditions, version. Pactlab does not rank them or recommend one.

**You should see:** Harbor Capital Partners (synthetic) at USD 31,000,000 and Northline Strategic (synthetic) at USD 29,000,000; Atlas Growth Equity (synthetic) marked **Passed** with its reason.

## Step B7 — Shortlist, run round 2 and choose

1. Click **Shortlist** on Harbor Capital Partners (synthetic) and on Northline Strategic (synthetic), then **Start round 2 with 2 shortlisted**.
2. As each bidder, submit a revised offer on **Your bid**: Harbor Capital Partners (synthetic) `33000000`, Northline Strategic (synthetic) `30000000` → **Submit revised offer**. Every version stays listed.
3. As the seller, click **Award to Harbor Capital Partners (synthetic)**.

**You should see:** "Awarded. Every other bidder has been declined and their access ended." Harbor Capital Partners (synthetic)'s **Your bid** says **Selected by the seller**; Northline Strategic (synthetic) can no longer open the pact. The **Team** tab and the audit log record every step.

## Every file in this folder

| File | What it is | Upload it? |
|---|---|---|
| `invoice-lines.csv` | 168 revenue lines, one per client per month | **Yes** — billing export step |
| `matter-billing.csv` | Fees by month, client, fee arrangement and originating partner (pseudonymous): standard value of the time, billed and collected, January 2022 to September 2026 (399 rows) | **Yes** — industry data step |
| `office-register.csv` | The four offices, their states and lawyers (a count) (4 rows) | **Yes** — industry data step |
| `ownership-regime.csv` | Ownership regime by state, as counsel's memo states it: lay ownership, what only the lawyer-owned practice may hold, fee splitting (3 rows) | **Yes** — industry data step |
| `structure-register.csv` | Structure register: which entity, the MSO or the lawyer-owned practice, holds each item, per state; staff as counts, never names (16 rows) | **Yes** — industry data step |
| `wip-ar-ageing.csv` | Unbilled WIP and receivables by age band at each year end, FY2023 to FY2025 (30 rows) | **Yes** — industry data step |
| `panel-rates.csv` | Panel hourly rates by carrier, year and timekeeper level, 2022 to 2025 (24 rows) | **Yes** — industry data step |
| `partner-register.csv` | Originating partners by pseudonymous reference: age, tenure, what binds them to the platform, bar status and public discipline (5 rows) | **Yes** — industry data step |
| `conflicts-check.csv` | The conflicts check of the target's clients against the platform's, one row per hit (5 rows) | **Yes** — industry data step |
| `trust-reconciliations.csv` | Client trust (IOLTA) account three-way reconciliations by month, January 2025 to September 2026; no client is named (21 rows) | **Yes** — industry data step |
| `pnl.csv` | Profit and loss by fiscal year, FY2022 to FY2025 (8 lines) | **Yes** — P&L step |
| `documents/01-information-memorandum.pdf` | Information memorandum: growth, offices and the retention claim | **Yes** — documents step |
| `documents/02-management-services-agreement.pdf` | Management services agreement between the MSO and the lawyer-owned practice | **Yes** — documents step |
| `documents/04-ownership-regime-memo.pdf` | Counsel's memo on who may own the practice, what it must hold and fee splitting in each state (the ownership regime register's source) | **Yes** — documents step |
| `documents/03-professional-liability-policy.pdf` | Malpractice (professional liability) policy declarations | **Yes** — documents step |
| `documents/99-data-room-extracts.pdf` | Every CSV extract in this folder as one paged PDF, so findings can cite a page | **Yes** — documents step |
| `bidders.csv` | The three bidding firms for Part B: who to invite, what each asks and offers | **No** — read it while you follow Part B |
| `documents/*.md` | The text each PDF is built from | **No** — never |
| `vdr-index.csv` | Index of every file, as a data room would list it | **No** — reference only |

## Notes

- Originators and partners are pseudonymous references (O-01 …), never names, bar numbers or pay; no person is assessed.
- The structure is read against counsel's regime register (`ownership-regime.csv`, from `documents/04-ownership-regime-memo.pdf`); Pactlab never decides what a state's law is, and a state with no regime row is asked for. The regimes here are invented for the demo; whether the structure complies is for counsel.
- The offices are in US states in every currency folder; amounts are scaled to the folder's currency.
- `matter-billing.csv` runs January 2022 to September 2026, so FY2022–FY2025 are complete years; fees tie to the P&L year by year.

## Intake test — hand over the whole data room

`dataroom/` is the same material arranged the way a seller hands it over, and `dataroom.zip` is that folder zipped.
Use it to check that Pactlab sorts files on its own and asks only when unsure.

1. Open the pact's **Diligence** tab, then **Documents**.
2. Drop `dataroom.zip` on the upload box and click **Upload**.
3. Watch each file get its own row. Clear files are filed with no click from you.
4. Answer the one question under **Pactlab needs you**.

**You should see** each file filed as:

| File in the data room | Pactlab should file it as | Note |
|---|---|---|
| `02 Finance/Exports/Marlowe invoice lines export Sep26.csv` | Invoice lines |  |
| `02 Finance/Information memorandum.pdf` | Other |  |
| `02 Finance/Marlowe FY26 summary.md` | Pactlab asks: income statement or cash flow statement? | Mixes profit and cash flow lines. |
| `02 Finance/Mgmt accounts FY26 - Marlowe.md` | Income statement (P&L) | Revenue matches the invoice lines for Oct 2025 – Sep 2026. |
| `02 Finance/Ownership regime memo.pdf` | Other |  |
| `03 Commercial/Customers/Management services agreement (signed copy).pdf` | Duplicate — shown once | Same bytes as the agreement above. |
| `03 Commercial/Customers/Management services agreement.pdf` | Customer contract |  |
| `05 Policies/Professional liability policy.pdf` | Policy |  |

**And on the Intake checklist**, these should show as missing: **Cash flow statement**.
Once billing is imported, **Customer contract** shows **Some missing** and names the largest billed customers with no contract in the room.
Click **Ask the seller** (or **Copy request for missing items**) to send the list.
