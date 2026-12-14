# AI Usage Log

Running log of AI tool use for the ITEC-617 digital transformation case study on **Mayo Clinic Platform**.
Each session records what was planned, the main actions and prompts, where the AI helped, and where its output had to be corrected or verified.

---

## Session 1 — December 14, 2026 (about 4:10–4:35 PM ET)

**Tool:** Claude (Claude Code session working in the local repository folder)

**Where we left off:** First session. The repository was created from the starter kit (v4.5.0) and cloned to `Documents(local)\ITEC-617-CaseStudy\CaseStudy-New`. Nothing had been configured yet.

**Plan for today:** Connect the AI to the repository, understand the assignment, choose a company, and configure the case.

### Actions taken
- Gave Claude the assignment instructions PDF and asked it to summarize the requirements. It summarized the three required documents, the word counts, the verification steps and the deliverables.
- Connected Claude to the repository folder.
  - *Correction:* the folder path first given (`Documents\...`) did not exist. The real folder is under `Documents(local)\...`. Claude checked the parent folder and found the right path.
- Replaced `QUICKSTART-CLAUDE-COWORK.md`, `QUICKSTART-COPILOT.md` and `STARTER_PROMPT.md` with the updated versions from the course. The previous versions are kept in `Originals/`.
- Chose the company and initiative: **Mayo Clinic Platform**, with **John Halamka** (President, Mayo Clinic Platform) as protagonist.
  - *Verified:* Claude checked that 2026 sources (Mayo Clinic News Network, Milken Institute 2026 speaker page) still list Halamka in this role.
  - *Noted gap:* Mayo Clinic is a nonprofit and has no SEC filings, so financial sources will be its annual performance reports and bond disclosures.
- Configured `case-config.yaml`:
  - company, topic, protagonist and course (ITEC-617, Fall 2026)
  - Teaching Note removed from the required documents (it is optional)
  - word-count targets set inside the assignment's ranges
- Source gathering:
  - Claude searched the web and saved 12 candidate sources as summary notes in `sources/`: 1 interview, 2 financial, 6 news and 3 reports. They are indexed in `sources/SOURCE_SHORTLIST.md`.
  - *Verification note:* the notes come from an AI reading of each page, not verbatim copies. Every quote and figure must be checked against the original URL before use.
  - *Caught during the search:* Claude first wrote a made-up "clean" URL for the STAT article. It was replaced with the link the search actually returned.
- Registered all 12 sources in `sources/Source_Registry.md` and ran the source assessment (`assess-sources-2026-12-14.log`).
  - Result: **RED**. There are no full-text (T1) sources yet, and only 25% are independent.
  - *AI limitation noted:* Claude's web research produces summaries, not evidence. The assessment correctly refused to treat them as primary sources.
- Added 2 independent sources (MPR News, July and August 2026, on a whistleblower lawsuit about Mayo's AI review practices). Independent share rose from 25% to 36%. The gate is still RED until full-text PDFs are saved.
  - *Judgment call:* Claude skipped a HIT Consultant article on Platform_Orchestrate because it read like a rewritten press release rather than independent reporting.

### Key prompts
- "Help walk through this assignment based on the PDF."
- "Add the following updated documents to my repository … save the originals in a new folder called Originals."

### Where AI helped / where I intervened
- **Helped:** quick summary of a 12-page instruction PDF, and an early check that the protagonist is current.
- **Intervened:** I corrected the semester. Claude had guessed Spring 2027; the correct semester is Fall 2026.

### Next session
- Read `READING_A_CASE.md`.
- Gather sources into `sources/`: Halamka interviews and keynotes, Mayo annual performance reports, news coverage (Google Cloud partnership, Platform partners), and industry reports on health-care AI and data platforms.
- Register and assess the sources.
- Commit in GitHub Desktop.

## Perplexity review | December 14, 2026, 5:14 PM ET start

- Prior state: Claude had registered 14 partial sources. Request: “Yes, go ahead and work in my GitHub repository alongside Claude”. Goal: strengthen evidence before drafting.
- Perplexity opened all 14 cited URLs for selected checks, found Mayo’s audited statements and the court docket, and aligned nine conflicting shortlist IDs with the registry. See [the review](research/evidence-review.md) for evidence, limitations and corrections.
- Useful finding: the audit lets us reconcile operating income without mistaking Mayo-wide results or construction spending for Platform returns. The KFF transcript is edited, so paraphrase rather than claiming audio accuracy.
- Handoff: four study extracts prepared separately for local use. Git-only counts stay T2. Next: install the local copies, reassess, read READING_A_CASE.md before drafting, and personally check all facts used. This entry records AI work, not a student attestation.
