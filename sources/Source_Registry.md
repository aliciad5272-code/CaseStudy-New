# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 0 | Full-text source in `sources/` folder |
| T2 — Partial | 16 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 0 | Cited but not in repo; unverified |
| **Total** | **16** | |

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

> Counts describe a fresh Git checkout. Local study extracts are deliberately excluded from Git. See [evidence review](../research/evidence-review.md) before reassessing. Verify all quotations against the publisher; paraphrase the edited KFF transcript.

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| 1 | KFF, *The Business of Health with Chip Kahn*: "What AI can do and what it can't" | T2 | 2026-05-05 | John Halamka; Chip Kahn (host) | COMPANY voice on an INDEPENDENT platform: the protagonist speaking about his own program. KFF says the transcript is AI-assisted and edited (**EDITED**). | `transcripts/2026-05-05_KFF_Halamka-interview_what-ai-can-do.md` | AI governance (data cards, six risk tiers), limits of AI, consumer LLMs, medical education |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| 2 | Mayo Clinic 2024 performance release | T2 | 2025-03-05 | Annual results (nonprofit; no SEC filing) | COMPANY: self-reported, unaudited summary | `financial/2025-03-05_Mayo_2024-performance.md` | $275M operating income (1.4%); Platform reaches 56M lives, 81 developers, 61 providers |
| 3 | Mayo Clinic 2025 performance release | T2 | 2026-03-03 | Annual results | COMPANY: self-reported, unaudited summary | `financial/2026-03-03_Mayo_2025-performance.md` | $473M operating income (2.3%); $9B Bold. Forward. Unbound.; 22 Platform solutions in practice |
| 15 | Mayo Clinic consolidated financial report | T2 | 2026-03-02 | Audited statements, p. 6 | COMPANY: external audit, not a Platform P&L | `financial/2026-03-02_Mayo_audit.md` | 2024 and 2025 operating income bridge |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| 4 | Mayo selects Google as strategic partner (`news/2019-09-10_Mayo_Google-Cloud-partnership.md`) | T2 | 2019-09-10 | Mayo Clinic News Network | Mayo Clinic | COMPANY: joint release with the vendor (Google) | 10-year Google Cloud deal; Mayo keeps control of the data |
| 5 | Halamka named president of Mayo Clinic Platform (`news/2019-12-03_Mayo_Halamka-named-president.md`) | T2 | 2019-12-03 | Mayo Clinic News Network | Traci Klein | COMPANY: press release | Appointment effective 2020-01-01; protagonist background |
| 6 | Sharing patient data fuels AI innovation and consent concerns (`news/2020-06-03_STAT_Mayo-data-sharing-consent.md`) | T2 | 2020-06-03 | STAT News | Casey Ross | INDEPENDENT: investigative health journalism (may be paywalled) | 16 data-licensing deals; consent critique; Mayo response |
| 7 | Mayo Clinic Platform leader turning "healthcare data into wisdom" (`news/2022-07-14_Beckers_Halamka-data-into-wisdom.md`) | T2 | 2022-07-14 | Becker's Hospital Review | Giles Bruce | INDEPENDENT outlet, but a profile built largely on the protagonist's own account | Background; 10M de-identified patients; 220M images in Google Cloud |
| 8 | COO says de-identified data loses utility (`news/2026-02-12_MedCity_Goyal-deidentified-data.md`) | T2 | 2026-02-12 | MedCity News | Arundhati Parmar | INTERESTED: independent outlet relaying a Mayo executive's claims without independent checks | 100 PB EHR data, 28 PB de-identified; clean rooms; Orchestrate |
| 9 | Mayo Clinic Platform helping health systems and startups (`news/2026-12-10_ChiefHealthcareExec_Platform-startups.md`) | T2 | 2026-12-10 | Chief Healthcare Executive | Ron Southwick | INTERESTED: independent outlet relaying a Mayo VP interview | Accelerator model; "hype cycle" caution |
| 13 | Lawsuit alleges Mayo cuts corners with AI (`news/2026-07-09_MPR_whistleblower-lawsuit-AI.md`) | T2 | 2026-07-09 | MPR News | Molly Castle Work | INDEPENDENT: public radio; contents are lawsuit ALLEGATIONS | Former AI compliance lead alleges bypassed reviews and a masked error rate; Mayo declines comment |
| 14 | "If you're not first, you're last": Mayo lawsuit highlights AI race tensions (`news/2026-08-20_MPR_race-to-use-AI-tensions.md`) | T2 | 2026-08-20 | MPR News | Molly Castle Work | INDEPENDENT: public radio; one quoted expert is INTERESTED (health-data company founder) | Speed versus review tension; Mayo "categorically denies"; 33-page response |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| 10 | Platform Powers Answers | T2 | 2024-02-22 | Mayo Clinic Magazine | COMPANY: own publication | `reports/2024-02-22_MayoMagazine_Platform-powers-answers.md` | 40M records; 99.6% de-identified (claim); 4B-patient goal; Advanced Care at Home outcomes |
| 11 | Generative AI in healthcare: trends and outlook 2025 | T2 | 2025-03-26 | McKinsey & Company | INTERESTED: consultancy selling AI services; survey method disclosed | `reports/2025-03-26_McKinsey_GenAI-in-healthcare-2025.md` | 85% exploring or adopted gen AI; 61% partner vs. 20% build |
| 12 | Mayo unveils global data and insights platform | T2 | 2025-11-25 | AHA Center for Health Innovation | INDEPENDENT: industry association (summarizes Mayo's announcement) | `reports/2025-11-25_AHA_Platform-Insights-launch.md` | Platform_Insights; 26 PB of data offered to other health systems |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|
| 16 | Eto v. Mayo Clinic | T2 | 2026-11-23 | Federal docket snapshot | INDEPENDENT procedural record, not proof of allegations | `news/2026-11-23_Eto_docket.md` | Entries 27–31; check for later developments |

---

## Source Credibility Notes

| Source Type | Typical Credibility | Typical Tier | Notes |
|-------------|-------------------|--------------|-------|
| SEC Filings | Highest | T1 | Legally required accuracy |
| Direct Interviews | High | T1 | First-hand accounts, verify transcript accuracy |
| Earnings Calls | High | T1-T2 | Official statements; T1 if full transcript available |
| Major Publications | Medium-High | T1-T2 | T1 if full text downloaded; T2 if paywalled |
| Company Blog/PR | Medium | T1-T2 | Self-reported; useful for quotes and dates |
| Industry Reports | Medium-High | T1-T2 | T1 if full report; T2 if excerpts only |
| Social Media | Low | T3 | Verify independently before citing |
| AI-generated claims | Unverified | T3 | Must be sourced before publication |
| Sponsored podcasts/webinars | Medium | T1-T2 | Check for a sponsor read; classify INTERESTED and name the sponsor |
| Consultancy interviews/reports | Medium-High | T1-T2 | INTERESTED when the firm summarizes its own research or sells related services |
| Vendor technical content | Medium | T2-T3 | INTERESTED by construction; useful for product facts, not for market claims |

---

*Updated by Claude and Perplexity. Last updated: 2026-12-14.*
