# Harborview Dental Partners B.V. — Small clinics (EUR)

**Fictional target.** Harborview Dental Partners B.V. is a multi-site dental group: general dentistry and hygiene at three of its six clinics (physiotherapy at the others), paid by PPO plans, Medicaid and patients, and run through a dental services organization beside the dentist-owned practice. The dental practice variant of the small clinics demo.
Based in Utrecht, the Netherlands; reports in EUR. Data runs October 2024 to September 2026.

> Synthetic demo data. Every company, person, address, account and figure here is invented.

## Before you start

- Download this whole folder (on GitHub: **Code → Download ZIP** at the top of the repository, then unzip).
- Sign in to Pactlab. The steps take about 15 minutes.
- You upload **17 CSV files** and **9 PDFs**. Nothing else.
- **Never upload the `.md` files** in `documents/`. They are the text each PDF is built from; Pactlab reads the PDFs.
- `vdr-index.csv` is for reference only (how a data room would list these files). Do not upload it.
- Text in **bold** below is a button, tab or option exactly as Pactlab shows it.

## Two ways to test this company

- **Part A — Buyer side** (Steps 1 onwards): you are a buyer doing diligence on Harborview Dental Partners B.V..
- **Part B — Seller side** ([below](#part-b--seller-side-run-a-bid-process)): you are Harborview Dental Partners B.V., inviting several buyers — they ask questions, then offer or pass, and you choose one. Uses `bidders.csv`.
- Each part starts its own Pact, so you can do either one, or both.

# Part A — Buyer side

## Step 1 — Start the Pact

1. Click **Start a Pact** (top right).
2. **Name the Pact** — Pact name: `Project Harborview` · Base currency: **EUR** → **Next**.
3. **Buying entity** — Legal or trading name: `Demo Buyer` · **Private** → **Next**.
4. **Selling entity** — Legal or trading name: `Harborview Dental Partners B.V.` · **Private** · What kind of company is it?: **Small clinics** →
   Under the company type, tick **Dental practice** (the practice is a dental practice, often sold into a DSO) → **Next**.
5. **Asking price** — choose **We have an asking price**, then:

   | Field | Enter |
   |---|---|
   | Asking price | `3700000` (EUR 3,700,000) |
   | Currency | **EUR** |
   | Quoted as | **Enterprise value** |
   | Where it came from | **Teaser or information memorandum** |
   | Date quoted | 30 September 2026 |
   | Of which earn-out, Note | leave empty |

   → **Next**. (This is the seller's ask: 1.3× the September 2026 billed revenue run-rate. The demo shows how far the evidence supports it.)
6. **Review and start** — check the summary → **Start Pact**.

**You should see:** the Pact overview for `Harborview Dental Partners B.V.`, with the asking price EUR 3,700,000.

## Step 2 — Upload the billing export

1. Open the **Sources** tab → **Upload billing export**.
2. *1. Where is the export from?* → **Pactlab standard template**.
3. *2. Choose the file* → `invoice-lines.csv` → **Upload and map columns**.
4. The columns are matched for you. Click **Check every row**, then **Import 96 lines**.

**You should see:** a green message ending "Finances now include them." The **Finances** tab now shows the revenue ledger.

## Step 3 — Upload the industry data

Open the **Sources** tab and scroll to **Industry data**. Upload these files one at a time:

| # | Click | Choose the file | Then | Button should read |
|---|---|---|---|---|
| 1 | **Upload patient volume** | `patient-volume.csv` | **Upload and map columns** → **Check every row** | **Import 264 rows** |
| 2 | **Upload equipment schedule** | `equipment-schedule.csv` | **Upload and map columns** → **Check every row** | **Import 4 rows** |
| 3 | **Upload coding summary** | `coding-summary.csv` | **Upload and map columns** → **Check every row** | **Import 4 rows** |
| 4 | **Upload remittances by payer** | `remittances.csv` | **Upload and map columns** → **Check every row** | **Import 276 rows** |
| 5 | **Upload collections by clinician** | `clinician-collections.csv` | **Upload and map columns** → **Check every row** | **Import 828 rows** |
| 6 | **Upload credentialing register** | `credentialing-register.csv` | **Upload and map columns** → **Check every row** | **Import 12 rows** |
| 7 | **Upload payer contract register** | `payer-contracts.csv` | **Upload and map columns** → **Check every row** | **Import 3 rows** |
| 8 | **Upload service lines by provider** | `service-lines.csv` | **Upload and map columns** → **Check every row** | **Import 156 rows** |
| 9 | **Upload visits by referral source** | `referrals.csv` | **Upload and map columns** → **Check every row** | **Import 48 rows** |
| 10 | **Upload associate register** | `dental-associates.csv` | **Upload and map columns** → **Check every row** | **Import 6 rows** |
| 11 | **Upload dental production by provider** | `dental-production.csv` | **Upload and map columns** → **Check every row** | **Import 414 rows** |
| 12 | **Upload dental collections by payer** | `dental-collections.csv` | **Upload and map columns** → **Check every row** | **Import 345 rows** |
| 13 | **Upload patient base and hygiene recall** | `dental-patient-base.csv` | **Upload and map columns** → **Check every row** | **Import 207 rows** |
| 14 | **Upload malpractice cover and board standing** | `dental-compliance.csv` | **Upload and map columns** → **Check every row** | **Import 3 rows** |
| 15 | **Upload ownership regime by state** | `ownership-regime.csv` | **Upload and map columns** → **Check every row** | **Import 1 rows** |
| 16 | **Upload structure register (management and licensed entities)** | `structure-register.csv` | **Upload and map columns** → **Check every row** | **Import 10 rows** |

**You should see** after each import: "… imported … Industry checks ran on them". Some findings may already appear as drafts; that is expected.

## Step 4 — Upload the documents

Open the **Documents** tab. Under **Upload a document**, upload each PDF from the `documents/` folder, one at a time — choose the file, set **Data class**, leave **Keep away from AI** unticked, click **Upload**.

| # | File | Data class | What it is |
|---|---|---|---|
| 1 | `documents/01-coding-policy.pdf` | **business information** | Coding and billing policy |
| 2 | `documents/02-confidential-information-memorandum.pdf` | **business information** | Confidential information memorandum, with the owner, the closing date and a days-in-AR claim |
| 3 | `documents/03-lease-harbour-street.pdf` | **business information** | Lease of the flagship clinic at 12 Harbour Street |
| 4 | `documents/04-licence-verification.pdf` | **business information** | Primary-source verification of every provider's licence, by pseudonymous reference |
| 5 | `documents/05-dental-services-agreement.pdf` | **business information** | Dental services agreement between the services company and the dentist-owned practice |
| 6 | `documents/06-ownership-regime-memo.pdf` | **business information** | Counsel's memo on who may own the practice, what it must hold and fee splitting (the ownership regime register's source) |
| 7 | `documents/07-malpractice-certificates.pdf` | **business information** | Malpractice certificates for each dentist, by pseudonymous reference |
| 8 | `documents/08-dental-board-lookups.pdf` | **business information** | Dental board lookups for each dentist, by pseudonymous reference |
| 9 | `documents/99-data-room-extracts.pdf` | **financial information** | Every CSV extract in this folder as one paged PDF, so findings can cite a page |

**You should see:** all 9 documents listed on the **Documents** tab.

## Step 5 — Upload the P&L by year

Open the **Sources** tab, scroll to **Industry data** and click **Upload profit and loss (p&l)**.

1. Choose `pnl.csv` → **Upload and map columns**. Pactlab reads the five years across the columns (FY2021 to FY2025).
2. Say what each line is: the two lines ending in *revenue* are **Revenue**, `Cost of care: clinical staff` is **Cost of revenue**, and the rest are **Operating expenses**.
3. **Check every row**, then **Import 35 rows**.

**You should see:** the import succeed. The **Practice** tab shows the P&L year by year, **Finances** the five years side by side with visits, the commercial share and the denial rate, and the checks in the next step read every year.

## Step 6 — Run the checks and review the findings

1. Open the **Findings** tab → **Run small clinics checks**.
2. **You should see exactly these 13 findings** (running the checks again adds nothing):

   1. **One provider carries Site 3** — P07 earns 73.8% of Site 3 revenue in `patient-volume.csv` — a retention risk after closing.
   2. **High-complexity coding above policy** — `coding-summary.csv` shows 31–36% of visits at the highest code against the 15% expected by `documents/01-coding-policy.pdf`.
   3. **Imaging equipment past its useful life** — two panoramic X-ray units in `equipment-schedule.csv` (2014 and 2015, ten-year lives). Price as remediation.
   4. **58.0% of visits come from one referral source: Harbourside Hospital orthopaedics (synthetic)** — recomputed from `referrals.csv`: Harbourside Hospital referred 58.0% of visits in the twelve months to September 2026.
   5. **Clinic lease ends 14 months after closing, with no renewal option** — `documents/03-lease-harbour-street.pdf` — the term ends on 31 January 2028, 14 months after the 30 November 2026 target closing in `documents/02-confidential-information-memorandum.pdf`; no option to renew. Price as relocation or renegotiation risk.
   6. **Clinic lease: assignment on a sale needs the landlord’s consent** — `documents/03-lease-harbour-street.pdf` — assignment or a change of control needs the landlord’s written consent: a closing condition.
   7. **The selling owner is the only provider of the highest-margin service line: Implants** — `service-lines.csv` — implants are 17.0% of collections at a 66.0% margin after direct costs, and only P01, the selling owner, collects on them. P01 delivers 19.7% of collections overall.
   8. **Claim verified: Days in accounts receivable** — 37 days at 31 December 2025, recomputed from `remittances.csv` (37.1).
   9. **P&L trend, 2021–2025** — every imported year side by side: revenue, growth, margins and the supplies, laboratory, clinical staff and occupancy ratios.
   10. **Clinical and dental supplies growing faster than revenue, 2021–2025** — `pnl.csv` — from 4.5% of revenue in FY2021 to 10.3% in FY2025 (EUR 92,650 to EUR 272,197); FY2025 alone looks ordinary.
   11. **Write-off and adjustment rate rising every year, FY2021–FY2025** — `dental-collections.csv` — FY2021 29.0%, FY2022 32.0%, FY2023 35.0%, FY2024 38.0%, FY2025 41.0% of gross production written off, while gross production in `dental-production.csv` grows every year (EUR 3,318,348 to EUR 4,169,825).
   12. **One associate produces 45.5% of the practice, with no retention instrument in force: D-02** — `dental-production.csv`, the twelve months to September 2026, and `dental-associates.csv` — D-02 has no employment term, equity or earnout.
   13. **Hygiene recall rate falling every year, FY2021–FY2025** — `dental-patient-base.csv` — FY2021 80.0%, FY2022 77.0%, FY2023 74.0%, FY2024 71.0%, FY2025 68.0% of recalls due were kept.

3. Open each finding, read the quoted evidence, then click **Accept**, **Reject** or **Ask for support**. A person decides; Pactlab only drafts.

## Step 7 — Test the price

1. Open the **Valuation** tab → **New scenario**.
2. Fill in the valuation method's fields — the hint under each field says where its number comes from (usually the **Finances** tab) — and save.
3. Click **Run** on the scenario.

**You should see:** **Asking vs Sextant** — the asking price against the value the evidence supports, before and after the findings you accepted.

# Part B — Seller side: run a bid process

Here you are Harborview Dental Partners B.V. You invite three bidders from `bidders.csv`, share a little, answer their questions and choose one.
Each bidder sees only their own bid — never another bidder's questions, offers or whether they passed. Part B checks that too.

**Addresses.** This folder holds no email addresses. Invite **an address you can read for each firm**: your own address with `+` and the firm's tag from `bidders.csv` added before the @ (for tag `harbor`: *yourname+harbor* at your email domain — Gmail, Outlook and most providers deliver it to you). On your own computer (`pnpm dev`) any made-up address works: every email Pactlab sends, invitations and sign-in codes, is written to `apps/api/.data/mail/`.

## Step B1 — Start the Pact as the seller

1. Click **Start a Pact** (top right).
2. Under *Who are you in this deal?* choose **We are selling (or raising)**. Pact name: `Project Harborview Sale` · Base currency: **EUR** → **Next**. (There is no buying-entity step.)
3. **Selling entity** — Legal or trading name: `Harborview Dental Partners B.V.` · **Private** · What kind of company is it?: **Small clinics** → **Next**.
4. **Asking price** — enter the same asking price as Part A, Step 1 (`3700000`) → **Next**.
5. **Review and start** — the Buyer box says *Bid process — you invite buyers once the pact starts* → **Start Pact**.

**You should see:** the **Bidders** page, with no bidders yet.

## Step B2 — Decide what bidders see

On **Bidders**, under **What bidders see**:

| Field | Enter |
|---|---|
| Shared summary | `Harborview Dental Partners B.V. is a multi-site dental group: general dentistry and hygiene at three of its six clinics (physiotherapy at the others), paid by PPO plans, Medicaid and patients, and run through a dental services organization beside the dentist-owned practice. The dental practice variant of the small clinics demo.` |
| Your data room (link) | `https://dataroom.example/small-clinics` (Pactlab is not the data room; this is where you would grant access) |
| NDA | `Mutual NDA (synthetic): everything shared about Harborview Dental Partners B.V. stays confidential.` |
| Offer deadline (UTC) | a date a week from today |

→ **Save**.

Then open the **Documents** tab and upload `documents/01-coding-policy.pdf` with **Share with bidders** ticked (it is chosen at upload and cannot be changed later). Upload nothing else as shared — the rest stays with you.

**You should see:** "Saved. Bidders see the shared view once they accept the NDA." On Documents, `01-coding-policy.pdf` is listed.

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
   | Price | `3400000` (EUR 3,400,000) |
   | Currency | `EUR` |
   | Structure (cash, shares, earn-out…) | `Cash at close for 100% of the shares` |
   | Conditions | `Subject to confirmatory diligence and committed financing` |

   → **Submit offer**.
3. **Northline Strategic (synthetic)**: ask `Can you share the last three years of audited accounts?` → **Ask**. Then offer **Price** `3100000` (EUR 3,100,000), **Structure** `80% cash at close, 20% earn-out over 24 months`, **Conditions** `Key-person retention for the founders` → **Submit offer**.
4. **Atlas Growth Equity (synthetic)**: accept the NDA, then type `Outside our sector focus this year.` as the reason → **Pass on this pact**.

**You should see**, as Northline Strategic (synthetic): your own question and offer only — nothing of Harbor Capital Partners (synthetic)'s question or offer, and no sign that Atlas Growth Equity (synthetic) passed. There are no deal tabs; trying `/deals/<id>/bidders` shows nothing of the seller's side.

## Step B5 — Answer the questions

Back as the seller (your normal window), on **Bidders** under **Questions from bidders**:

- Harbor Capital Partners (synthetic)'s question → answer `One customer contract has a change-of-control clause; it is in the shared documents.` → choose **All bidders (without naming who asked)** → **Answer**.
- Northline Strategic (synthetic)'s question → answer `FY2024 and FY2025 are audited; FY2026 closes in December. We will add them to the data room.` → keep **Only Northline Strategic (synthetic)** → **Answer**.

**You should see**, as Northline Strategic (synthetic) (refresh **Your bid**): your private answer, and under *Answered to all bidders* the change-of-control question — without the name of who asked it. Harbor Capital Partners (synthetic) sees the answer to all, but not Northline Strategic (synthetic)'s private one.

## Step B6 — Compare the offers

On **Bidders**, **Offers side by side** sets the two offers next to each other — price, structure, conditions, version. Pactlab does not rank them or recommend one.

**You should see:** Harbor Capital Partners (synthetic) at EUR 3,400,000 and Northline Strategic (synthetic) at EUR 3,100,000; Atlas Growth Equity (synthetic) marked **Passed** with its reason.

## Step B7 — Shortlist, run round 2 and choose

1. Click **Shortlist** on Harbor Capital Partners (synthetic) and on Northline Strategic (synthetic), then **Start round 2 with 2 shortlisted**.
2. As each bidder, submit a revised offer on **Your bid**: Harbor Capital Partners (synthetic) `3600000`, Northline Strategic (synthetic) `3300000` → **Submit revised offer**. Every version stays listed.
3. As the seller, click **Award to Harbor Capital Partners (synthetic)**.

**You should see:** "Awarded. Every other bidder has been declined and their access ended." Harbor Capital Partners (synthetic)'s **Your bid** says **Selected by the seller**; Northline Strategic (synthetic) can no longer open the pact. The **Team** tab and the audit log record every step.

## Every file in this folder

| File | What it is | Upload it? |
|---|---|---|
| `invoice-lines.csv` | 96 revenue lines, one per payer remittance per month | **Yes** — billing export step |
| `patient-volume.csv` | Visits and revenue by site and pseudonymous provider (264 rows) | **Yes** — industry data step |
| `equipment-schedule.csv` | Equipment with acquisition dates and useful lives (4 rows) | **Yes** — industry data step |
| `coding-summary.csv` | Share of visits billed at the highest complexity code (4 rows) | **Yes** — industry data step |
| `remittances.csv` | Remittances by month and payer: claims, denials, charges billed, cash collected and receivables at month end (276 rows) | **Yes** — industry data step |
| `service-lines.csv` | Collections and direct costs by month, service line and pseudonymous provider, from the schedule and billing exports (156 rows) | **Yes** — industry data step |
| `clinician-collections.csv` | Collections by clinician and month, pseudonymous, from the practice-management system, January 2021 to September 2026 (828 rows) | **Yes** — industry data step |
| `referrals.csv` | Visits by referral source and month, from the schedule export (48 rows) | **Yes** — industry data step |
| `credentialing-register.csv` | Credentialing register: a licence per pseudonymous provider (12 rows) | **Yes** — industry data step |
| `payer-contracts.csv` | Payer contract and enrolment register (3 rows) | **Yes** — industry data step |
| `pnl.csv` | Profit and loss by fiscal year, FY2021 to FY2025 (7 lines) | **Yes** — P&L step |
| `dental-production.csv` | Gross production by month, site and pseudonymous provider (owner dentist, associates, hygienists), January 2021 to September 2026 (414 rows) | **Yes** — industry data step |
| `dental-collections.csv` | Gross production, write-offs and adjustments, and collections by month and payer or plan, January 2021 to September 2026 (345 rows) | **Yes** — industry data step |
| `dental-patient-base.csv` | Active patients, new patients, hygiene recall and reappointment and operatories by month and site (counts only), January 2021 to September 2026 (207 rows) | **Yes** — industry data step |
| `dental-associates.csv` | Associate register: each dentist and hygienist by pseudonymous reference, start date and retention instrument (never the pay terms) (6 rows) | **Yes** — industry data step |
| `dental-compliance.csv` | Malpractice cover and dental board standing for each dentist, as the certificates and the board lookups record them (3 rows) | **Yes** — industry data step |
| `ownership-regime.csv` | Ownership regime by state, as counsel's memo states it: lay ownership, what only the dentist-owned practice may hold, fee splitting (1 rows) | **Yes** — industry data step |
| `structure-register.csv` | Structure register: which entity, the services company or the dentist-owned practice, holds each asset, contract, staff group and flow (10 rows) | **Yes** — industry data step |
| `documents/01-coding-policy.pdf` | Coding and billing policy | **Yes** — documents step |
| `documents/02-confidential-information-memorandum.pdf` | Confidential information memorandum, with the owner, the closing date and a days-in-AR claim | **Yes** — documents step |
| `documents/03-lease-harbour-street.pdf` | Lease of the flagship clinic at 12 Harbour Street | **Yes** — documents step |
| `documents/04-licence-verification.pdf` | Primary-source verification of every provider's licence, by pseudonymous reference | **Yes** — documents step |
| `documents/05-dental-services-agreement.pdf` | Dental services agreement between the services company and the dentist-owned practice | **Yes** — documents step |
| `documents/06-ownership-regime-memo.pdf` | Counsel's memo on who may own the practice, what it must hold and fee splitting (the ownership regime register's source) | **Yes** — documents step |
| `documents/07-malpractice-certificates.pdf` | Malpractice certificates for each dentist, by pseudonymous reference | **Yes** — documents step |
| `documents/08-dental-board-lookups.pdf` | Dental board lookups for each dentist, by pseudonymous reference | **Yes** — documents step |
| `documents/99-data-room-extracts.pdf` | Every CSV extract in this folder as one paged PDF, so findings can cite a page | **Yes** — documents step |
| `bidders.csv` | The three bidding firms for Part B: who to invite, what each asks and offers | **No** — read it while you follow Part B |
| `documents/*.md` | The text each PDF is built from | **No** — never |
| `vdr-index.csv` | Index of every file, as a data room would list it | **No** — reference only |

## Notes

- Providers are pseudonymous (P01, P02, …); P01, the selling owner, is named only by that reference. Pactlab never sends people data to a model.
- `remittances.csv` and `clinician-collections.csv` run January 2021 to September 2026, so each of FY2021–FY2025 is a complete year (five years of history, read side by side on **Finances**); the clinic's visits and payer mix stay steady.
- The remittances, collections by clinician, credentialing register and payer contracts are the healthcare pack’s own imports, reused as they are; the clinic adds service lines, referrals and the lease.
- The P&L (`pnl.csv`) imports through Sources like any extract; the multi-year checks read every year it holds. A single year still imports: the trend then reports that year alone.
- Diligence support only: the pack checks documents, dates and arithmetic. It does not assess the quality of care, whether the referral arrangement is lawful, or what the lease means in law.
- The Dental practice module is off on every small clinics pact unless ticked: off, this folder reads exactly as the small clinics demo does; on, it adds the dental and structure imports, the dental checks and the dental figures on **Finances**.
- The dental exports come from the group's dental practice-management system, which keeps its own pseudonymous references (D-01, H-01, …); the clinics files keep theirs (P01, …). Pay terms are never in the associate register.
- The structure is read against counsel's regime register (`ownership-regime.csv`, from `documents/06-ownership-regime-memo.pdf`); Pactlab never decides what a state's law is. The regime for Netherlands (synthetic) is invented for the demo.
- Clear on purpose: no PPO plan carries 35% of collections (the largest, 26.9%); active patients grow; every dentist is covered and in good standing; and everything only the practice may hold sits with it, with a cost-plus management charge.
