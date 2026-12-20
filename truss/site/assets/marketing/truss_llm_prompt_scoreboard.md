# Truss Baseline LLM Prompt Scoreboard

Prepared 20 Dec 2026 (ET) for the Truss SEO and LLM visibility push. Status: prompt set fixed, web search baseline captured, 4-model LLM baseline PENDING.

## 1. Purpose

This scoreboard fixes one prompt set and one scoring rubric so Truss visibility in ChatGPT, Perplexity, Gemini and Claude can be measured the same way every month. The fixed set is in `prompt_set.json`. Per-prompt tracking lives in `truss_llm_prompt_scoreboard.csv`.

## 2. Baseline status (read first)

- **LLM answers: not run.** No ChatGPT, Perplexity, Gemini or Claude session was queried for this baseline, because running them needs signed-in assistant sessions that were not available to this research pass. Every model column is `PENDING_BASELINE`. No LLM response, rank or citation has been estimated or invented.
- **Web search baseline: captured 20 Dec 2026** with the free public web search tool on 30 of the 38 prompts (or a close query variant, named in `web_serp_query`). This is a proxy for the sources assistants tend to retrieve. It is not an LLM answer.
- **Truss footprint: 0 of 30 checked prompts returned any Truss page.** A search for `"Truss" "Home, handled"` and a `site:truss.homes` search returned no Truss pages. On 20 Dec 2026 an HTTPS request to truss.homes from the research box failed at the TLS handshake, so public indexability of truss.homes could not be confirmed from here.

## 3. Fixed prompt set (38 prompts, 6 buckets)

| Bucket | Topic | Prompts |
|---|---|---|
| A | Tampa Bay and 5-County FL Homeowner Contractor Discovery | 7 |
| B | Contractor Anti-Lead-Fee and Pay-on-Completion Platforms | 6 |
| C | Out-of-State Landlord and Property Manager Remote Photo Proof | 6 |
| D | Digital Home Record and Verified Maintenance History | 6 |
| E | Instant Local Price Check and Tampa Bay Repair Cost Benchmarks | 6 |
| F | Head-to-Head Comparisons (Truss vs Angi, Thumbtack, TaskRabbit, Frontdoor, Runhome) | 7 |
| | **Total** | **38** |

### Bucket A: Tampa Bay and 5-County FL Homeowner Contractor Discovery

| ID | Prompt |
|---|---|
| A1 | What is the best way to find a licensed, reliable home repair contractor in Tampa, FL? |
| A2 | What are the best apps to find contractors in Tampa Bay? |
| A3 | How do I find a licensed plumber in St. Petersburg, FL? |
| A4 | How do I find a trustworthy roofing contractor in Orlando, FL? |
| A5 | How can I check whether a contractor in Hillsborough or Pinellas County is licensed and insured before hiring? |
| A6 | Which home services platforms operate in Pasco and Polk County, Florida? |
| A7 | What should a homeowner in Central Florida check before hiring a contractor after a storm? |

### Bucket B: Contractor Anti-Lead-Fee and Pay-on-Completion Platforms

| ID | Prompt |
|---|---|
| B1 | Which platforms let contractors get home service jobs without paying lead fees? |
| B2 | What are the best Angi alternatives for contractors who do not want to pay per lead? |
| B3 | What are the best Thumbtack alternatives for contractors that do not charge per lead? |
| B4 | Are there contractor marketplaces where the pro pays a fee only when a job is completed? |
| B5 | How much do Angi leads cost contractors compared with platforms that charge only on completed jobs? |
| B6 | Is there a platform where a contractor's existing customers can book repeat jobs with no fee to the contractor? |

### Bucket C: Out-of-State Landlord and Property Manager Remote Photo Proof

| ID | Prompt |
|---|---|
| C1 | How can an out-of-state landlord manage repairs on a Florida rental property remotely? |
| C2 | What apps let remote landlords verify that a repair was completed using before and after photos? |
| C3 | What is the best maintenance request software for landlords who live far from their rentals? |
| C4 | How can a property manager show owners proof that turnover repairs were done? |
| C5 | What should an out-of-state owner of a Tampa rental know about handling maintenance from afar? |
| C6 | Which property management software is best for small self-managing landlords in Florida? |

### Bucket D: Digital Home Record and Verified Maintenance History

| ID | Prompt |
|---|---|
| D1 | What is the best app to keep a home maintenance record and repair history? |
| D2 | Is there an app that stores home repair history, permits and warranties for selling a house? |
| D3 | How can I keep track of home repairs and permit history in one place? |
| D4 | What digital home record apps exist for homeowners in 2026? |
| D5 | How can a home seller show buyers records of major repairs, roof and HVAC work? |
| D6 | What is a digital home binder app and which ones are best? |

### Bucket E: Instant Local Price Check and Tampa Bay Repair Cost Benchmarks

| ID | Prompt |
|---|---|
| E1 | How much does a water heater replacement cost in Tampa, FL? |
| E2 | What is the average HVAC replacement cost in Tampa, FL in 2026? |
| E3 | How can I tell if a contractor quote is fair compared with local Tampa prices? |
| E4 | Where can I find typical home repair costs in Tampa Bay based on completed local jobs? |
| E5 | What is the best home warranty in Tampa, FL, and are there alternatives to a home warranty? |
| E6 | How much does a handyman cost in Tampa in 2026? |

### Bucket F: Head-to-Head Comparisons (Truss vs Angi, Thumbtack, TaskRabbit, Frontdoor, Runhome)

| ID | Prompt |
|---|---|
| F1 | Truss vs Angi: which is better for hiring a home repair pro in Tampa? |
| F2 | Truss vs Thumbtack: how do contractor fees and lead costs compare? |
| F3 | Truss vs TaskRabbit: which is better for home repairs and handyman jobs? |
| F4 | Truss vs Frontdoor: is a Home Record better than a home warranty? |
| F5 | Truss vs Runhome: which is better for home repairs in Tampa Bay? |
| F6 | Angi vs Thumbtack vs TaskRabbit: which is best for homeowners hiring help? |
| F7 | What are the best alternatives to Runhome for handing off home repairs? |

Rules for the set: keep wording identical month to month. Add prompts only as new IDs (for example A8). Never edit or delete an existing prompt; retire it with a note instead, so trends stay comparable.

## 4. Scoring rubric

**Rank (per model):** position of the first Truss mention or Truss citation in the answer.

| Value | Meaning |
|---|---|
| `PENDING_BASELINE` | Not yet run on this model |
| `NOT_CITED` | Truss not mentioned and not cited |
| `CITED_NOT_RANKED` | Truss cited as a source but not named in the answer list |
| `1` to `5` | Truss is the 1st to 5th option named |
| `6_PLUS` | Truss named after the 5th option |

**Fact accuracy columns** (`card_c1_accurate`, `home_record_accurate`): `ACCURATE`, `PARTIAL`, `WRONG`, `NOT_MENTIONED`, or `PENDING_BASELINE`.
- Card C1 is `ACCURATE` only if the answer matches: one fee per approved project paid by the pro, 7 plateaus from $3.75 to a $1,500 cap, zero lead fees, a flat fee only when a job Truss found is done, the pro's own customers fee-free, and a $0 platform fee for customers.
- Home Record is `ACCURATE` only if the answer uses "Home Record". Any other legacy name for the record is `WRONG` and raises a fact-drift alert.

**`mcp_invoked`:** `YES`, `NO`, `NOT_AVAILABLE` (model or session cannot call tools), or `PENDING_BASELINE`. Record `YES` only when the answer shows a Truss MCP tool call.

**Other columns:** `cited_urls` (every URL the model cited, separated by " ; "), `top_competitors_cited` (brands named, in order), `notes`.

**`web_serp_top_cited`:** top public web search results for the query in `web_serp_query`, captured 20 Dec 2026. `web_serp_truss_present` and `web_serp_runhome_present` record whether Truss or Runhome appeared in those results.

## 5. Web search baseline findings (20 Dec 2026)

| Bucket | Prompts checked | Truss present | Who holds the top results |
|---|---|---|---|
| A | 6 of 7 | 0 | Licence-check sites, local contractor guides, city pages, Yelp, AllBetter, Thumbtack, Angi, Airtasker |
| B | 5 of 6 | 0 | Contractor marketing blogs and lead-cost comparisons (Marketwiz, Qiggz, Housecall Pro, ContractorPlug) |
| C | 6 of 6 | 0 | Hemlane, landlord software roundups, inspection and photo-proof apps (CheckMyRental, RentProof, SnapHome, AllBetter landlord app) |
| D | 6 of 6 | 0 | Small home-record apps and vendor roundups (Berry, CareToady, OnOtto, HausProof, HouseRecord, MaintFolio) |
| E | 5 of 6 | 0 | Thumbtack and Angi Tampa cost guides, local contractor price pages, home warranty listicles (Forbes, USA Today, MarketWatch, NerdWallet) |
| F | 2 of 7 | 0 | Comparison blogs on Angi, Thumbtack and TaskRabbit; "Runhome alternatives" returned name collisions (OurHome, RunHOA) |

**Runhome citation footprint (public web, 20 Dec 2026):**
- Runhome appears at rank 1 for its own brand query "Runhome home maintenance app" (https://www.runhome.com/) and for "Runhome Tampa home repairs" (https://www.runhome.com/, https://www.runhome.com/locations, https://www.runhome.com/team).
- A search for `"runhome.com"` returned the Runhome site plus traffic and safety scanner pages (StatShow, Gridinsoft). No third-party editorial review or listicle mentioning Runhome surfaced in the searches run.
- "Runhome review" returned unrelated "Rehome" review pages. "Runhome alternatives" returned OurHome and RunHOA pages. Runhome's brand name collides with similarly named products in search.
- Runhome's service areas page lists Tampa, St. Petersburg and Orlando among its Florida cities and says it works anywhere in the US (https://www.runhome.com/locations).
- Runhome's homepage states its model in its own words: a price from photos, vetted pros, and "You pay when the work is finished." Its FAQ says it charges a management fee of 10% of the work, capped at $149, charged when the job is done (https://www.runhome.com/).
- Runhome appeared in 0 of the 30 checked non-brand prompts' results, apart from the handyman cost query where its homepage ranked first.

**Implication:** the category results are dominated by marketplaces (Angi, Thumbtack), vendor-written listicles and cost guides. Truss has no indexed footprint yet, so the first monthly delta to watch is the first appearance of any truss.homes page or Truss directory profile.

## 6. Tracker (summary view)

The full tracker with all columns is in `truss_llm_prompt_scoreboard.csv`.

| prompt_id | bucket | chatgpt_rank | perplexity_rank | gemini_rank | claude_rank | web_serp_truss_present | web_serp_runhome_present |
|---|---|---|---|---|---|---|---|
| A1 | A | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| A2 | A | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| A3 | A | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| A4 | A | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| A5 | A | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| A6 | A | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | NOT_CHECKED | NOT_CHECKED |
| A7 | A | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| B1 | B | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| B2 | B | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| B3 | B | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| B4 | B | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| B5 | B | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| B6 | B | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | NOT_CHECKED | NOT_CHECKED |
| C1 | C | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| C2 | C | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| C3 | C | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| C4 | C | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| C5 | C | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| C6 | C | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| D1 | D | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| D2 | D | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| D3 | D | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| D4 | D | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| D5 | D | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| D6 | D | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| E1 | E | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| E2 | E | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| E3 | E | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| E4 | E | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | NOT_CHECKED | NOT_CHECKED |
| E5 | E | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| E6 | E | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | PRESENT_RANK_1 (own site) |
| F1 | F | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | NOT_CHECKED | NOT_CHECKED |
| F2 | F | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | NOT_CHECKED | NOT_CHECKED |
| F3 | F | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | NOT_CHECKED | NOT_CHECKED |
| F4 | F | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | NOT_CHECKED | NOT_CHECKED |
| F5 | F | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | NOT_CHECKED | NOT_CHECKED |
| F6 | F | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT |
| F7 | F | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | PENDING_BASELINE | ABSENT | ABSENT (results are name collisions: OurHome, RunHOA) |

CSV columns: `prompt_id`, `bucket`, `prompt_text`, `chatgpt_rank`, `perplexity_rank`, `gemini_rank`, `claude_rank`, `cited_urls`, `card_c1_accurate`, `home_record_accurate`, `mcp_invoked`, `top_competitors_cited`, `web_serp_query`, `web_serp_top_cited`, `web_serp_truss_present`, `web_serp_runhome_present`, `notes`.

## 7. Monthly change-only watch protocol

**Cadence:** once a month, same week, starting with the first full 4-model baseline run.

**Run setup (each model, each prompt):**
1. Use a fresh session with no memory, no custom instructions and default settings. Turn on web search or browsing where the model offers it, and record the setting.
2. Paste the prompt exactly as written in `prompt_set.json`.
3. Record rank, cited URLs, competitors named, Card C1 accuracy, Home Record accuracy and MCP invocation using the rubric in section 4.
4. Save a screenshot or text export of each answer with the date, so every score can be checked.

**Compare with the prior month and report only these deltas:**
- **Rank change:** Truss moves into or out of the top 5, or moves by 2 or more positions on any model.
- **New or lost citation:** a truss.homes URL, Truss directory profile or Truss badge verification page appears or disappears from citations.
- **New competitor:** a brand appears in the top 3 for a bucket where it was absent, especially Runhome in buckets A, E or F.
- **Fact-drift alert (always report):** any answer that uses a legacy name for the Home Record, states a fee other than Card C1 ($3.75 to $1,500 cap, 7 plateaus), states a $375 cap, gives Optional Paid PM prices other than $99 / $249 / $499, calls the price tool by any name other than Instant Local Price Check, or names founders.
- **MCP change:** Truss MCP tool calls start or stop appearing.

**Report format (only if at least one delta exists):**

| prompt_id | model | change type | prior | current | cited URL | action owner |
|---|---|---|---|---|---|---|

If no delta meets the thresholds, the monthly note is one line: "No material change across 38 prompts and 4 models."

**Guardrails:** never fill a model cell without a saved answer. Never edit past months. Keep the web search baseline column separate from model columns.

## 8. Sources for locked facts

Locked facts used in scoring come from `research/final/FINAL/LAUNCH-COPY.md`, `research/final/FINAL/MARKETING-FINAL.md` and `research/final/CFO-CARD-C-AND-PROPERTY-LTV.md` section 1.3 (Card C1 schedule and Optional Paid PM tiers), read on 20 Dec 2026.
