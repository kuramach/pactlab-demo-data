# Helixa Biosciences Inc. — Pharma and biotech (USD)

**Fictional target.** Helixa Biosciences Inc. is an AI-first biotech: a discovery platform (code, datasets and models) behind two development programmes, with royalties and supply revenue on two marketed products and two platform partnerships. The AI-platform variant of the pharma demo.
Based in Columbus, Ohio, United States; reports in USD. Data runs January 2021 to September 2026.

> Synthetic demo data. Every company, person, address, account and figure here is invented.

## Before you start

- Download this whole folder (on GitHub: **Code → Download ZIP** at the top of the repository, then unzip).
- Sign in to Pactlab. The steps take about 15 minutes.
- You upload **8 CSV files** and **12 PDFs**. Nothing else.
- **Never upload the `.md` files** in `documents/`. They are the text each PDF is built from; Pactlab reads the PDFs.
- `vdr-index.csv` is for reference only (how a data room would list these files). Do not upload it.
- Text in **bold** below is a button, tab or option exactly as Pactlab shows it.

## Two ways to test this company

- **Part A — Buyer side** (Steps 1 onwards): you are a buyer doing diligence on Helixa Biosciences Inc..
- **Part B — Seller side** ([below](#part-b--seller-side-run-a-bid-process)): you are Helixa Biosciences Inc., inviting several buyers — they ask questions, then offer or pass, and you choose one. Uses `bidders.csv`.
- Each part starts its own Pact, so you can do either one, or both.

# Part A — Buyer side

## Step 1 — Start the Pact

1. Click **Start a Pact** (top right).
2. **Name the Pact** — Pact name: `Project Helixa` · Base currency: **USD** → **Next**.
3. **Buying entity** — Legal or trading name: `Demo Buyer` · **Private** → **Next**.
4. **Selling entity** — Legal or trading name: `Helixa Biosciences Inc.` · **Private** · What kind of company is it?: **Pharma & biotech** →
   Under the company type, tick **AI platform** (the company discovers or designs with AI) → **Next**.
5. **Asking price** — choose **We have an asking price**, then:

   | Field | Enter |
   |---|---|
   | Asking price | `44000000` (USD 44,000,000) |
   | Currency | **USD** |
   | Quoted as | **Enterprise value** |
   | Where it came from | **Teaser or information memorandum** |
   | Date quoted | 30 September 2026 |
   | Of which earn-out, Note | leave empty |

   → **Next**. (This is the seller's ask: 4× the September 2026 billed revenue run-rate. The demo shows how far the evidence supports it.)
6. **Review and start** — check the summary → **Start Pact**.

**You should see:** the Pact overview for `Helixa Biosciences Inc.`, with the asking price USD 44,000,000.

## Step 2 — Upload the billing export

1. Open the **Sources** tab → **Upload billing export**.
2. *1. Where is the export from?* → **Pactlab standard template**.
3. *2. Choose the file* → `invoice-lines.csv` → **Upload and map columns**.
4. The columns are matched for you. Click **Check every row**, then **Import 417 lines**.

**You should see:** a green message ending "Finances now include them." The **Finances** tab now shows the revenue ledger.

## Step 3 — Upload the industry data

Open the **Sources** tab and scroll to **Industry data**. Upload these files one at a time:

| # | Click | Choose the file | Then | Button should read |
|---|---|---|---|---|
| 1 | **Upload patent schedule** | `patent-schedule.csv` | **Upload and map columns** → **Check every row** | **Import 4 rows** |
| 2 | **Upload trial registry records** | `trial-registry.csv` | **Upload and map columns** → **Check every row** | **Import 2 rows** |
| 3 | **Upload pipeline** | `pipeline.csv` | **Upload and map columns** → **Check every row** | **Import 2 rows** |
| 4 | **Upload payment obligations model** | `obligations-model.csv` | **Upload and map columns** → **Check every row** | **Import 3 rows** |
| 5 | **Upload r&d roster** | `rd-roster.csv` | **Upload and map columns** → **Check every row** | **Import 5 rows** |
| 6 | **Upload dataset register** | `dataset-register.csv` | **Upload and map columns** → **Check every row** | **Import 5 rows** |
| 7 | **Upload model register** | `model-register.csv` | **Upload and map columns** → **Check every row** | **Import 4 rows** |

**You should see** after each import: "… imported … Industry checks ran on them". Some findings may already appear as drafts; that is expected.

## Step 4 — Upload the documents

Open the **Documents** tab. Under **Upload a document**, upload each PDF from the `documents/` folder, one at a time — choose the file, set **Data class**, leave **Keep away from AI** unticked, click **Upload**.

| # | File | Data class | What it is |
|---|---|---|---|
| 1 | `documents/01-revenue-forecast.pdf` | **business information** | Management revenue forecast and its exclusivity assumption |
| 2 | `documents/02-supplier-inspection-report.pdf` | **business information** | Contract manufacturer inspection summary |
| 3 | `documents/03-investor-presentation.pdf` | **business information** | Investor presentation: pipeline claims, the accelerated readout, the closing date and the hold |
| 4 | `documents/04-fda-meeting-minutes.pdf` | **business information** | Regulatory correspondence: minutes of the FDA meeting on PX-410 |
| 5 | `documents/05-patent-record.pdf` | **business information** | Patent record extract with each family's expiry |
| 6 | `documents/06-licence-agreement-brennick.pdf` | **business information** | In-licence of PX-330: milestones, royalty and annual fee |
| 7 | `documents/07-supply-agreement-halvorsen.pdf` | **business information** | Manufacturing and supply agreement for Product A |
| 8 | `documents/08-platform-overview.pdf` | **business information** | Platform overview: the hit-rate claim for HelixGen |
| 9 | `documents/09-data-licence-structura.pdf` | **business information** | Licence for the StructuraBase conformer library (DS-03) |
| 10 | `documents/10-orrin-collaboration-agreement.pdf` | **business information** | Orrin platform collaboration: data grant, fees and milestones |
| 11 | `documents/11-cloud-compute-agreement.pdf` | **business information** | Cloud compute commitment and its term |
| 12 | `documents/99-data-room-extracts.pdf` | **financial information** | Every CSV extract in this folder as one paged PDF, so findings can cite a page |

**You should see:** all 12 documents listed on the **Documents** tab.

## Step 5 — Connect the code (Engineering)

Code comes through the GitHub connector, never as files. Local and dev Pactlab include the synthetic repository recorded in `repository-snapshot.json` (commit metadata only):

1. Open the **Sources** tab → **Connect synthetic code and Jira data**.
2. Repository: **helixa/discovery-platform** · Jira site: leave empty → **Connect and sync**.
3. Pactlab opens **Engineering** when the sync finishes (a few seconds).

**You should see** on **Engineering**: five engineers, `models/` maintained by one person, and that person behind 61.1% of the 275 commits. On **Findings**, one engineering draft from the same analysis Software & SaaS runs:

- **Single-contributor concentration in models/** — one engineer wrote every change to the models.

## Step 6 — Upload the P&L by year

Open the **Sources** tab, scroll to **Industry data** and click **Upload profit and loss (p&l)**.

1. Choose `pnl.csv` → **Upload and map columns**. Pactlab reads the five years across the columns (FY2021 to FY2025).
2. Say what each line is: the three lines ending in *revenue* are **Revenue**, `Cost of product supply` is **Cost of revenue**, and the rest are **Operating expenses**.
3. **Check every row**, then **Import 35 rows**.

**You should see:** the import succeed. The **Pipeline** tab shows R&D year by year, **Finances** the five years side by side with revenue by product, and the checks in the next step read every year.

## Step 7 — Run the checks and review the findings

1. Open the **Findings** tab → **Run pharma & biotech checks**.
2. **You should see exactly these 17 findings** (running the checks again adds nothing):

   1. **Key patent expires earlier than the forecast assumes** — the forecast assumes exclusivity through 2031; `patent-schedule.csv` shows the Product A composition-of-matter patents expiring in 2028.
   2. **Open manufacturing observations at the supplier** — `documents/02-supplier-inspection-report.pdf` page 2 — three open observations.
   3. **Partner concentration** — Aldermoor Therapeutics accounts for both of the two largest revenue lines; the royalty line alone is 51.2% of September 2026 revenue.
   4. **Claim contradicted: PX-410 phase** — the pipeline schedule says Phase 2; `trial-registry.csv` files CTR-2025-04101 as Phase 1, and the FDA minutes (`documents/04-fda-meeting-minutes.pdf`) describe an ongoing Phase 1 study.
   5. **Claim not verified: PX-410 timeline** — no Phase 2 trial is registered for PX-410, so no registered date bears on the 2027-Q4 interim data.
   6. **Claim verified: PX-330 phase** — CTR-2024-03301 is registered as Phase 1 (completed).
   7. **Key patent expires 18 months after closing: Product A** — PF-01 (US) expires on 31 March 2028 (`documents/05-patent-record.pdf`), 18 months after the 30 September 2026 closing and inside the 5-year hold; priced on Product A's USD 7,433,939 of trailing revenue.
   8. **Milestone payment omitted from the seller's model: Brennick Biologics (synthetic)** — clause 7.1 of `documents/06-licence-agreement-brennick.pdf` — USD 12,000,000 on the first Phase 2 dosing of PX-330, which the pipeline expects in 2027-Q3; `obligations-model.csv` has no such line.
   9. **Single-source manufacturing: Product A** — `documents/07-supply-agreement-halvorsen.pdf` — one manufacturer, no second source qualified.
   10. **Key-scientist concentration: S-01** — `rd-roster.csv` — S-01 leads both programmes and is an inventor on all 3 patent families; no retention agreement is on file.
   11. **R&D spend flat while the timeline is brought forward, 2021–2025** — `pnl.csv` — R&D of USD 22,200,000, USD 21,900,000, USD 22,000,000, USD 22,300,000, USD 22,100,000 across FY2021–FY2025, while the investor presentation brings the PX-410 readout forward a year; FY2025 alone shows nothing.
   12. **Product B revenue falling every year, FY2021–FY2025** — `invoice-lines.csv` — the Kingsway Health royalties on Product B by calendar year: FY2021 USD 1,916,793, FY2022 USD 1,764,015, FY2023 USD 1,608,882, FY2024 USD 1,392,462, FY2025 USD 1,190,687. The last twelve months alone show it growing.
   13. **P&L trend, 2021–2025** — every imported year side by side: revenue, growth, margins and the R&D, supply and royalties-paid ratios.
   14. **Non-commercial dataset feeds a commercial model: DS-03** — `dataset-register.csv` — the StructuraBase conformer library is held under CC-BY-NC-4.0 (commercial use: no), and `model-register.csv` lists it in the training data of HelixGen (M-01), used commercially.
   15. **Lab results fall short of the AI claim: M-01** — `model-register.csv` claims a 32% hit rate for HelixGen (also in `documents/08-platform-overview.pdf`); the lab confirmed 4 of 50 tested (8.0%, ASSAY-2025-031 and ASSAY-2025-044).
   16. **Platform code concentrated in one or two engineers** — one pseudonymous contributor wrote 61.1% of the 275 commits in helixa/discovery-platform (needs the code step).
   17. **Platform models depend on one ML lead: ML-01** — `model-register.csv` — ML-01 leads 3 of the 4 models, and `rd-roster.csv` lists ML-01 too; no retention agreement is on file.

3. Open each finding, read the quoted evidence, then click **Accept**, **Reject** or **Ask for support**. A person decides; Pactlab only drafts.

## Step 8 — Test the price

1. Open the **Valuation** tab → **New scenario**.
2. Fill in the valuation method's fields — the hint under each field says where its number comes from (usually the **Finances** tab) — and save.
3. Click **Run** on the scenario.

**You should see:** **Asking vs Sextant** — the asking price against the value the evidence supports, before and after the findings you accepted.

# Part B — Seller side: run a bid process

Here you are Helixa Biosciences Inc. You invite three bidders from `bidders.csv`, share a little, answer their questions and choose one.
Each bidder sees only their own bid — never another bidder's questions, offers or whether they passed. Part B checks that too.

**Addresses.** This folder holds no email addresses. Invite **an address you can read for each firm**: your own address with `+` and the firm's tag from `bidders.csv` added before the @ (for tag `harbor`: *yourname+harbor* at your email domain — Gmail, Outlook and most providers deliver it to you). On your own computer (`pnpm dev`) any made-up address works: every email Pactlab sends, invitations and sign-in codes, is written to `apps/api/.data/mail/`.

## Step B1 — Start the Pact as the seller

1. Click **Start a Pact** (top right).
2. Under *Who are you in this deal?* choose **We are selling (or raising)**. Pact name: `Project Helixa Sale` · Base currency: **USD** → **Next**. (There is no buying-entity step.)
3. **Selling entity** — Legal or trading name: `Helixa Biosciences Inc.` · **Private** · What kind of company is it?: **Pharma & biotech** → **Next**.
4. **Asking price** — enter the same asking price as Part A, Step 1 (`44000000`) → **Next**.
5. **Review and start** — the Buyer box says *Bid process — you invite buyers once the pact starts* → **Start Pact**.

**You should see:** the **Bidders** page, with no bidders yet.

## Step B2 — Decide what bidders see

On **Bidders**, under **What bidders see**:

| Field | Enter |
|---|---|
| Shared summary | `Helixa Biosciences Inc. is an AI-first biotech: a discovery platform (code, datasets and models) behind two development programmes, with royalties and supply revenue on two marketed products and two platform partnerships. The AI-platform variant of the pharma demo.` |
| Your data room (link) | `https://dataroom.example/pharma-biotech` (Pactlab is not the data room; this is where you would grant access) |
| NDA | `Mutual NDA (synthetic): everything shared about Helixa Biosciences Inc. stays confidential.` |
| Offer deadline (UTC) | a date a week from today |

→ **Save**.

Then open the **Documents** tab and upload `documents/01-revenue-forecast.pdf` with **Share with bidders** ticked (it is chosen at upload and cannot be changed later). Upload nothing else as shared — the rest stays with you.

**You should see:** "Saved. Bidders see the shared view once they accept the NDA." On Documents, `01-revenue-forecast.pdf` is listed.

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
   | Price | `40000000` (USD 40,000,000) |
   | Currency | `USD` |
   | Structure (cash, shares, earn-out…) | `Cash at close for 100% of the shares` |
   | Conditions | `Subject to confirmatory diligence and committed financing` |

   → **Submit offer**.
3. **Northline Strategic (synthetic)**: ask `Can you share the last three years of audited accounts?` → **Ask**. Then offer **Price** `37000000` (USD 37,000,000), **Structure** `80% cash at close, 20% earn-out over 24 months`, **Conditions** `Key-person retention for the founders` → **Submit offer**.
4. **Atlas Growth Equity (synthetic)**: accept the NDA, then type `Outside our sector focus this year.` as the reason → **Pass on this pact**.

**You should see**, as Northline Strategic (synthetic): your own question and offer only — nothing of Harbor Capital Partners (synthetic)'s question or offer, and no sign that Atlas Growth Equity (synthetic) passed. There are no deal tabs; trying `/deals/<id>/bidders` shows nothing of the seller's side.

## Step B5 — Answer the questions

Back as the seller (your normal window), on **Bidders** under **Questions from bidders**:

- Harbor Capital Partners (synthetic)'s question → answer `One customer contract has a change-of-control clause; it is in the shared documents.` → choose **All bidders (without naming who asked)** → **Answer**.
- Northline Strategic (synthetic)'s question → answer `FY2024 and FY2025 are audited; FY2026 closes in December. We will add them to the data room.` → keep **Only Northline Strategic (synthetic)** → **Answer**.

**You should see**, as Northline Strategic (synthetic) (refresh **Your bid**): your private answer, and under *Answered to all bidders* the change-of-control question — without the name of who asked it. Harbor Capital Partners (synthetic) sees the answer to all, but not Northline Strategic (synthetic)'s private one.

## Step B6 — Compare the offers

On **Bidders**, **Offers side by side** sets the two offers next to each other — price, structure, conditions, version. Pactlab does not rank them or recommend one.

**You should see:** Harbor Capital Partners (synthetic) at USD 40,000,000 and Northline Strategic (synthetic) at USD 37,000,000; Atlas Growth Equity (synthetic) marked **Passed** with its reason.

## Step B7 — Shortlist, run round 2 and choose

1. Click **Shortlist** on Harbor Capital Partners (synthetic) and on Northline Strategic (synthetic), then **Start round 2 with 2 shortlisted**.
2. As each bidder, submit a revised offer on **Your bid**: Harbor Capital Partners (synthetic) `43000000`, Northline Strategic (synthetic) `39000000` → **Submit revised offer**. Every version stays listed.
3. As the seller, click **Award to Harbor Capital Partners (synthetic)**.

**You should see:** "Awarded. Every other bidder has been declined and their access ended." Harbor Capital Partners (synthetic)'s **Your bid** says **Selected by the seller**; Northline Strategic (synthetic) can no longer open the pact. The **Team** tab and the audit log record every step.

## Every file in this folder

| File | What it is | Upload it? |
|---|---|---|
| `invoice-lines.csv` | 417 revenue lines, one per partner royalty and supply payment per month | **Yes** — billing export step |
| `patent-schedule.csv` | Patent families, products and expiry dates (4 rows) | **Yes** — industry data step |
| `pipeline.csv` | Development pipeline: each programme's claimed phase and next milestone (2 rows) | **Yes** — industry data step |
| `trial-registry.csv` | Trial-registry records for the pipeline programmes, as filed (2 rows) | **Yes** — industry data step |
| `obligations-model.csv` | The seller's model of milestones, royalties and licence fees owed (3 rows) | **Yes** — industry data step |
| `rd-roster.csv` | R&D roster by pseudonymous reference: programmes led and patent families as inventor (5 rows) | **Yes** — industry data step |
| `pnl.csv` | Profit and loss by fiscal year, FY2021 to FY2025 (7 lines) | **Yes** — P&L step |
| `dataset-register.csv` | Dataset register: what each dataset is, its source, owner, licence and consent basis (metadata only) (5 rows) | **Yes** — industry data step |
| `model-register.csv` | Model register: purpose, training datasets, weights and licence, the validation claim and the lab evidence (4 rows) | **Yes** — industry data step |
| `documents/01-revenue-forecast.pdf` | Management revenue forecast and its exclusivity assumption | **Yes** — documents step |
| `documents/02-supplier-inspection-report.pdf` | Contract manufacturer inspection summary | **Yes** — documents step |
| `documents/03-investor-presentation.pdf` | Investor presentation: pipeline claims, the accelerated readout, the closing date and the hold | **Yes** — documents step |
| `documents/04-fda-meeting-minutes.pdf` | Regulatory correspondence: minutes of the FDA meeting on PX-410 | **Yes** — documents step |
| `documents/05-patent-record.pdf` | Patent record extract with each family's expiry | **Yes** — documents step |
| `documents/06-licence-agreement-brennick.pdf` | In-licence of PX-330: milestones, royalty and annual fee | **Yes** — documents step |
| `documents/07-supply-agreement-halvorsen.pdf` | Manufacturing and supply agreement for Product A | **Yes** — documents step |
| `documents/08-platform-overview.pdf` | Platform overview: the hit-rate claim for HelixGen | **Yes** — documents step |
| `documents/09-data-licence-structura.pdf` | Licence for the StructuraBase conformer library (DS-03) | **Yes** — documents step |
| `documents/10-orrin-collaboration-agreement.pdf` | Orrin platform collaboration: data grant, fees and milestones | **Yes** — documents step |
| `documents/11-cloud-compute-agreement.pdf` | Cloud compute commitment and its term | **Yes** — documents step |
| `documents/99-data-room-extracts.pdf` | Every CSV extract in this folder as one paged PDF, so findings can cite a page | **Yes** — documents step |
| `repository-snapshot.json` | The synthetic repository helixa/discovery-platform: 275 commits as metadata (pseudonymous authors, paths, counts; no source) | **No** — connect it on Sources (code step) |
| `bidders.csv` | The three bidding firms for Part B: who to invite, what each asks and offers | **No** — read it while you follow Part B |
| `documents/*.md` | The text each PDF is built from | **No** — never |
| `vdr-index.csv` | Index of every file, as a data room would list it | **No** — reference only |

## Notes

- `invoice-lines.csv` runs January 2021 to September 2026, so each of FY2021–FY2025 is a complete year (five years of history, read side by side on **Finances**); the P&L's revenue lines tie to it year by year.
- The P&L (`pnl.csv`) imports through Sources like any extract; the multi-year checks read every year it holds. A single year still imports: the trend then reports that year alone.
- Pactlab checks documents, dates and consistency only: it never opines on efficacy, approvability or trial design.
- The AI-platform module is off on every pharma pact unless ticked: off, this folder reads exactly as the pharma demo does; on, it adds the dataset and model registers, the code sources and the platform checks.
- `pnl.csv` is the product business's P&L. The platform's partnership revenue (collaboration fees and milestones) is billed in `invoice-lines.csv` and read on its own line on **Finances**, beside the pipeline and never blended into it.
- The registers are metadata only: Pactlab never receives, stores, prompts or embeds the datasets, sequences, structures or compounds themselves.
- Clear on purpose: DS-05 is human-subject data with a recorded consent basis; HelixFold-tuned's third-party weights are Apache-2.0, read at the release's licence file; ADMET-Screen's lab results support its claim; the compute discount runs past the hold; neither platform partner holds most of the collaboration revenue.
