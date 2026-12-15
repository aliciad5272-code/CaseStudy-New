# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 33 | Full-text source in `sources/` folder |
| T2 — Partial | 6 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 0 | Cited but not in repo; unverified |
| **Total** | **39** | |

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

> Update 2026-12-14: full-text PDFs are now saved beside most notes, and each note has a "Verification against the PDF" section. Original note: all 12 first entries were AI summary notes (Claude web fetch, 2026-12-14), not verbatim captures. They are T2 until the full text or PDF is saved beside each note, and no quotation may be treated as verbatim until checked against the original.

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| 1 | KFF, *The Business of Health with Chip Kahn*: "What AI can do and what it can't" | **T1** (EDITED transcript) | 2026-05-05 | John Halamka; Chip Kahn (host) | COMPANY voice on an INDEPENDENT platform: the protagonist speaking about his own program. KFF says the transcript is AI-assisted and edited (**EDITED**). | `transcripts/2026-05-05_KFF_Halamka-interview_what-ai-can-do.md` | AI governance (data cards, six risk tiers), limits of AI, consumer LLMs, medical education |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| 2 | Mayo Clinic 2024 performance release | **T1** | 2025-03-05 | Annual results (nonprofit; no SEC filing) | COMPANY: self-reported, unaudited summary | `financial/2025-03-05_Mayo_2024-performance.md` | $275M operating income (1.4%); Platform reaches 56M lives, 81 developers, 61 providers |
| 3 | Mayo Clinic 2025 performance release | **T1** | 2026-03-03 | Annual results | COMPANY: self-reported, unaudited summary | `financial/2026-03-03_Mayo_2025-performance.md` | $473M operating income (2.3%); $9B Bold. Forward. Unbound.; 22 Platform solutions in practice |
| 36 | Mayo Clinic consolidated financial report, 2025 and 2024 (audited) | T2 | 2026-03-02 | Audited statements, p. 6 (via EMMA) | COMPANY: externally audited; not a Platform P&L | `financial/2026-03-02_Mayo_audit.md` | Revenue 21,526 and expenses 20,058 ($M, 2025); reconciles the $473M and $275M operating income figures. Added by Perplexity as #15 |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| 4 | Mayo selects Google as strategic partner (`news/2019-09-10_Mayo_Google-Cloud-partnership.md`) | **T1** | 2019-09-10 | Mayo Clinic News Network | Mayo Clinic | COMPANY: joint release with the vendor (Google) | 10-year Google Cloud deal; Mayo keeps control of the data |
| 38 | Mayo Clinic, Google announce 10-year cloud data partnership (`news/2019-09-11_HealthcareDive_Mayo-Google-partnership.pdf` + notes `.md`) | **T1** | 2019-09-11 | Healthcare Dive | Rebecca Pifer Parduhn | INDEPENDENT: trade-press staff reporter | Financial terms not disclosed; third-party research use likely to concern patient advocates |
| 5 | Halamka named president of Mayo Clinic Platform (`news/2019-12-03_Mayo_Halamka-named-president.md`) | **T1** | 2019-12-03 | Mayo Clinic News Network | Traci Klein | COMPANY: press release | Appointment effective 2020-01-01; protagonist background |
| 6 | Sharing patient data fuels AI innovation and consent concerns (`news/2020-06-03_STAT_Mayo-data-sharing-consent.md`) | T2 (PDF partial: paywall / first page only) | 2020-06-03 | STAT News | Casey Ross | INDEPENDENT: investigative health journalism (may be paywalled) | 16 data-licensing deals; consent critique; Mayo response |
| 7 | Mayo Clinic Platform leader turning "healthcare data into wisdom" (`news/2022-07-14_Beckers_Halamka-data-into-wisdom.md`) | T2 | 2022-07-14 | Becker's Hospital Review | Giles Bruce | INTERESTED (reclassified 2026-12-14 for consistency with #8, #9 and #24): independent outlet, but the profile relays only the protagonist's own account | Background; 10M de-identified patients; 220M images in Google Cloud |
| 8 | COO says de-identified data loses utility (`news/2026-02-12_MedCity_Goyal-deidentified-data.md`) | **T1** | 2026-02-12 | MedCity News | Arundhati Parmar | INTERESTED: independent outlet relaying a Mayo executive's claims without independent checks | 100 PB EHR data, 28 PB de-identified; clean rooms; Orchestrate |
| 9 | Mayo Clinic Platform helping health systems and startups (`news/2026-12-10_ChiefHealthcareExec_Platform-startups.md`) | **T1** | 2026-12-10 | Chief Healthcare Executive | Ron Southwick | INTERESTED: independent outlet relaying a Mayo VP interview | Accelerator model; "hype cycle" caution |
| 13 | Lawsuit alleges Mayo cuts corners with AI (`news/2026-07-09_MPR_whistleblower-lawsuit-AI.pdf` + notes `.md`) | **T1** (VERBATIM PDF) | 2026-07-09 | MPR News | Molly Castle Work | INDEPENDENT: public radio; contents are lawsuit ALLEGATIONS | Former AI compliance lead alleges bypassed reviews and a masked error rate; Mayo declines comment |
| 14 | "If you're not first, you're last": Mayo lawsuit highlights AI race tensions (`news/2026-08-20_MPR_race-to-use-AI-tensions.pdf` + notes `.md`) | **T1** (VERBATIM PDF) | 2026-08-20 | MPR News | Molly Castle Work | INDEPENDENT: public radio; one quoted expert is INTERESTED (health-data company founder) | Speed versus review tension; Mayo "categorically denies"; 33-page response |
| 22 | Mayo and Microsoft collaborate on a frontier AI model (`news/2026-06-02_Mayo_Microsoft-frontier-AI-model.pdf` + notes) | **T1** | 2026-06-02 | Mayo Clinic News Network | Andrea Kalmanovitz | COMPANY: joint release with vendor (Microsoft) | Mayo-owned frontier model; Azure Foundry; Farrugia "pipeline to platform" |
| 24 | Inside Mayo's AI bet with Microsoft (`news/2026-09-08_Beckers_Mayo-Microsoft-AI-bet.pdf` + notes) | **T1** | 2026-09-08 | Becker's Hospital Review | Naomi Diaz | INTERESTED: relays only a Mayo executive (Micky Tripathi, Chief AI Implementation Officer) | 128 AI solutions in practice; shift from point solutions to a foundation model |
| 26 | Former employee accuses Mayo Clinic leaders of risking patient data in adopting AI (`news/2026-07-17_WPR_lawsuit-patient-data-AI.pdf` + notes `.md`) | **T1** (VERBATIM PDF) | 2026-07-17 | Wisconsin Public Radio | Hope Kirwan | INDEPENDENT: public radio; original reporting with two outside academics (UW Law, UW-Madison medicine); lawsuit contents are ALLEGATIONS | Lawsuit says concerns about de-identification review for Mayo Clinic Platform were dismissed; MAYA error rates; Mayo statement; re-identification risk from AI |
| 31 | The barriers to realizing AI's promise in health care (`news/2026-10-14_Axios_barriers-AI-promise.pdf` + notes `.md`) | **T1** | 2026-10-14 | Axios | Caitlin Owens | INDEPENDENT: staff reporter; reports a new (Oct 2026) PHTI report and quotes PHTI's director; Mayo not mentioned | Clinical AI blocked by evidence, liability, workflow and payment barriers; admin AI spreads because it pays |
| 32 | Former Mayo Clinic research director sues system over alleged retaliation for raising AI practice concerns (`news/2026-07-09_Fierce_Mayo-retaliation-suit.pdf` + notes `.md`) | **T1** | 2026-07-09 | Fierce Healthcare | Cailey Gleeson | INDEPENDENT: trade-outlet staff reporter drawing on the complaint; Mayo statement included; contents are ALLEGATIONS | Precise lawsuit timeline (Dec 2023 to Apr 2026); False Claims Act, ADA, FMLA claims; confirms Sept 2025 position elimination |
| 37 | Eto v. Mayo Clinic, No. 0:26-cv-03189 (D. Minn.), docket snapshot (`news/2026-11-23_Eto_docket.md`) | T2 | 2026-11-23 | CourtListener | — | INDEPENDENT: procedural court record, not proof of allegations | Last visible entries Nov 20 and Nov 23, 2026; recheck before submission. Added by Perplexity as #16 |
| 33 | Mayo Clinic earned $1.5 billion profit in 2025, but is still below average in charity care (`news/2026-03-05_MPR_Mayo-2025-profit-charity-care.pdf` + notes `.md`) | **T1** (VERBATIM PDF) | 2026-03-05 | MPR News | Molly Castle Work | INDEPENDENT: public radio; two outside analysts | 2025 revenue ~$21.5B, expenses ~$20B, net income $1.5B; charity care 0.7% of revenue |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| 10 | Platform Powers Answers | **T1** | 2024-02-22 | Mayo Clinic Magazine | COMPANY: own publication | `reports/2024-02-22_MayoMagazine_Platform-powers-answers.pdf` + notes | 40M records; 99.6% de-identified (claim); 4B-patient goal; Advanced Care at Home outcomes |
| 11 | Generative AI in healthcare: trends and outlook 2025 | T2 (PDF partial: paywall / first page only) | 2025-03-26 | McKinsey & Company | INTERESTED: consultancy selling AI services; survey method disclosed | `reports/2025-03-26_McKinsey_GenAI-in-healthcare-2025.md` | 85% exploring or adopted gen AI; 61% partner vs. 20% build |
| 16 | A Comprehensive Approach to Responsible AI Development and Deployment | **T1** | 2025-12 | *Mayo Clinic Proceedings: Digital Health* (peer-reviewed) | COMPANY: Platform leaders' own framework; peer-reviewed | `reports/2025-12_MayoProcDigHealth_responsible-AI-framework.pdf` + notes | Four-phase responsible-AI framework; bias risks |
| 17 | Accelerating AI innovation in healthcare: real-world clinical research on the Mayo Clinic Platform | **T1** | 2026-02-16 | *npj Health Systems* (Nature Portfolio, peer-reviewed) | COMPANY: Mayo authors incl. Halamka and Goyal; independent journal | `reports/2026-02-16_npj-HealthSystems_MCP-real-world-research.pdf` + notes | 15.1M patients, 12B images, 1.65B notes; four demo projects; stated limitations |
| 21 | Sharing Health Data (2022), ch. 12: Case Study: Mayo-Google Partnership | **T1** | 2022 | National Academy of Medicine / NAP | INDEPENDENT publisher; content built on interviews with Mayo leaders | `reports/2022_NAM_Sharing-Health-Data_Mayo-Google-case-study.pdf` + notes | Data-behind-glass design; One Table; DaTA Board; governance-versus-speed tradeoff |
| 23 | Advancing Real-World Evidence Generation: Early Years of Cosmos | T2 (abstract only) | 2026-04-24 | *ACI Open* (Thieme), peer-reviewed | INTERESTED: describes Epic's own platform; author affiliations to confirm in full text | `reports/2026-04-24_ACIOpen_Epic-Cosmos-early-years.pdf` + notes | Competitor: 330+ orgs, 300M+ records; single-vendor bias |
| 25 | From fragmented records to living evidence: Truveta | **T1** | 2026-07-29 | *JAMIA Open* (Oxford), peer-reviewed | INTERESTED: "All authors are employees of Truveta Inc." | `reports/2026-07-29_JAMIAOpen_Truveta-platform.pdf` + notes | Competitor: 130M patients (1 in 3 Americans); health-system consortium model |
| 12 | Mayo unveils global data and insights platform | **T1** | 2025-11-25 | AHA Center for Health Innovation | INDEPENDENT: industry association (summarizes Mayo's announcement) | `reports/2025-11-25_AHA_Platform-Insights-launch.md` | Platform_Insights; 26 PB of data offered to other health systems |
| 27 | The First Lawsuits at the Center of Medical AI Adoption | **T1** (VERBATIM PDF; cookie-banner text interleaved in extraction) | 2026-11-24 | *Journal of Medical Internet Research*, News and Perspectives (Simon Spichak, JMIR Correspondent) | INDEPENDENT: journal correspondent; reports Mayo's position; lawsuit contents are ALLEGATIONS | `reports/2026-11-24_JMIR_first-medical-AI-lawsuits.pdf` + notes | Eto case in context of first medical-AI lawsuits; position eliminated Sept 2025; motion to dismiss argued Oct 22, 2026, under advisement |
| 29 | AI Safety in Health Systems: Building Infrastructure and Strengthening Risk Management Practices | **T1** | 2026-03-26 | Duke-Margolis Institute for Health Policy (white paper; funded by the Duke Endowment) | INDEPENDENT: university policy institute; Mayo not mentioned; workshop included vendors, FDA, HHS, CHAI | `reports/2026-03-26_DukeMargolis_AI-safety-in-health-systems.pdf` + notes | No widely adopted AI patient-safety practices; fragmented regulation; governance and accountability across tool lifecycle |
| 30 | Administrative AI: Current Use and Potential Impact | **T1** | 2026-04 | Peterson Health Technology Institute (Industry Insight) | INDEPENDENT: nonprofit research institute (funding not stated in PDF); Mayo not mentioned | `reports/2026-04_PHTI_administrative-AI.pdf` + notes | $350B admin waste; AI in prior auth and billing may raise activity without cutting costs |
| 34 | National Health Expenditure Fact Sheet | **T1** (VERBATIM PDF) | 2026-06-24 (2024 data) | Centers for Medicare & Medicaid Services | INDEPENDENT: federal statistics | `reports/2026-06_CMS_NHE-fact-sheet.pdf` + notes | NHE $5.3T in 2024, +7.2%, 18.0% of GDP |
| 35 | Super Intelligence-Enabled Medical Devices (FDA resource page; "SI, formerly known as artificial intelligence or AI") | **T1** (VERBATIM PDF) | current as of 2026-12-09 | U.S. FDA, Digital Health Center of Excellence | INDEPENDENT: federal regulator | `reports/2026-12_FDA_AI-enabled-devices-list.pdf` + notes | Over 1,700 AI-enabled devices authorized as of Sept 2026 |
| 39 | Patient data in the cloud (Paul Webster) | **T1** | 2019-12 | The Lancet Digital Health (news feature) | INDEPENDENT: journal correspondent; quotes UK regulator Denham and patient advocate Booth (UK context, not about Mayo) | `reports/2019-12_LancetDigitalHealth_patient-data-in-cloud.pdf` + notes; DOI 10.1016/S2589-7500(19)30202-X | Regulator and patient-advocate warnings on Big Tech data deals; Mayo CIO says Mayo "retains complete control" |
| 40 | Hospital Trends in the Use, Evaluation, and Governance of Predictive AI, 2023–2024 (Data Brief 80) | **T1** | 2025-09 | ASTP/ONC, HHS | INDEPENDENT: federal agency analysis | `reports/2025-09_ONC_predictive-AI-hospital-trends.pdf` + notes | 71% of hospitals used predictive AI in 2024; fewer evaluated all or most models for accuracy and bias |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|
| 15 | Halamka et al., "How Do You Construct a Safe, Effective Algorithm?" | **T1** | 2024-11-13 | Protagonist-authored blog (Mayo Clinic Platform) | COMPANY: protagonist writing about his own program | `reports/2024-11-13_MayoPlatform_Halamka-safe-effective-algorithm.pdf` + notes | Validation roadmap; Platform_Connect, Validate and Deploy; "deployment is king" |
| 18 | Mayo Clinic Platform homepage | **T1** | captured 2026-12-14 | Company website | COMPANY: marketing | `reports/2026-12-14_MayoClinicPlatform_homepage.pdf` + notes | Data Network / AI Solutions / Clinical Integration model |
| 19 | John D. Halamka faculty profile | **T1** | captured 2026-12-14 | Official bio | COMPANY: official bio | `reports/2026-12-14_Mayo_Halamka-faculty-profile.pdf` + notes | Career dates; $30B ARRA standards role; Diercks President since 2024 |
| 20 | Halamka & Cerrato, "Meeting the Challenge of Clinical Research in a Digital World" | **T1** | 2026-03-03 | Protagonist-authored column | COMPANY: protagonist on own program | `reports/2026-03-03_MayoPlatform_Halamka-clinical-research-digital-world.pdf` + notes | Cohort built in minutes versus 5 years; external approval process |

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

> Note: #36 and #37 were added by a Perplexity review that worked from an older copy of this registry and numbered them #15 and #16. They were renumbered on 2026-12-14 to avoid clashing with existing S15 and S16. `research/evidence-review.md` still uses the old numbers.
>
> Note: #28 (Lu et al., ACM CSCW 2026, a study of patient consent for sharing de-identified data) was registered and then removed at Alicia's request on 2026-12-14 because it has no connection to Mayo. The number is retired so that #29–#31 keep their IDs.

*Updated by Claude (add-sources procedure) and Perplexity. Last updated: 2026-12-14.*
