# Independent Review: Mayo Clinic Platform Case (ITEC-617)

- Review date: December 14, 2026
- Reviewer: Claude (separate session; not the session that drafted the case)
- Scope: `case-study/MayoClinic_Case.md`, `MayoClinic_Supplement.md`, `MayoClinic_Additional_Sources.md`, the exports, `verify-all-2026-12-15.log`, `verification-debt.yaml`, `sources/`
- Method: Traced quotes and figures to the saved source PDFs. No case files were changed.

## Fixes applied (December 14, 2026)

Applied to `case-study/` and the matching `exports/*.md` files. The export PDFs were **not** regenerated (no PDF tool on this machine), so the PDFs still show the earlier text.

- **#2:** Section 1 now says the "week or two" is algorithm approval and that the lawsuit concerns a different step. Q2 has been reworded to follow S13 and says the two are different reviews.
- **#3:** Section 7 now attributes the denial and the 33-page memorandum to S14 and describes the S32 statement as given while Mayo declined to discuss the litigation.
- **#1, partly:** Section 7 adds "As of late November, no ruling had been reported [S27]." The live docket could not be checked (CourtListener refused the automated request), so a manual check is **still needed**.
- **#7:** Section 3 now uses the 2025 figures from S3 (every state, more than 140 countries, nearly 85,000 staff). The "each … single disease" wording in the case and the supplement is softened to match S24. Dates completed are now December 14, 2026.
- **#4 and #6:** The AI-disclosure and About lines now point to this review, Additional Sources has its "5." heading, and its checks line no longer says "independent re-verification pending."
- **Correction to #6:** S36 and S37 are left as they are. The balance line already says that the 14-of-34 count excludes them and that 15 of 36 includes them, so it is consistent.
- **Not changed:** the stale verify-all log (it is a historical record), the Additional Sources word count, the open debt items, and the supplement's "Many algorithms need no FDA clearance [S15]".

New word counts (plain whitespace count): Case 2,925, Supplement 1,340, Additional Sources 5,330.

**Second pass (same day):**
- **Analyst voice:** Section 8 of the case now quotes Caroline Pearson, executive director of the Peterson Health Technology Institute (S31). Both quotes were checked against the Axios PDF. The second quote was also added to Additional Sources §2.6.
- **Case cuts:** the unverified "this senator" sentence was removed, and three passages were tightened. The case is now **2,958** words.
- **Additional Sources** is down to **4,882** words by the strictest count (every token, including table pipes and URLs). The cuts:
  - Quotes not used in the case: S5 Halamka appointment, S20 Halamka/Cerrato, Bethke "short term", Goyal's date-shift quote (it is covered in the Supplement)
  - Shortened quotes: Farrugia, STAT, Shen
  - Timeline rows not used in the case: 70 care sites, Advanced Care at Home, May 2023 partners, Aug 20 MPR
  - Data rows not used in the case: CDS coverage, startup program, Advanced Care at Home, the "avoid" 1.2M row
  - Two rows of §3.6 (inconsistencies)
  - Wording in the front matter and the methodology note
- **Bibliography:** S34 and S35 now have descriptions, and the disclaimer now mentions this review.
- **Exports:** the export `.md` files were rebuilt from the edited files, with the page breaks kept. The export PDFs still need regenerating.

---

**Summary:** About 40 quotes and figures were checked against the source PDFs, and every one matched word for word. Nothing appears to be made up. The open issues are about framing, how current the case is, and out-of-date records.

---

## Fix before submission

### 1. The lawsuit status may be out of date
Section 7 says the motion to dismiss was "taken under advisement," based on S27 (Nov 24). The court docket in `sources/news/2026-11-23_Eto_docket.md` shows later activity:
- Nov 20, 2026: an order on a motion to supplement the record (entry 30)
- Nov 23, 2026: a notice of intent to request redaction (entry 31)

The case sets its decision point in December 2026. **Action:** Check the docket again (Eto v. Mayo, 0:26-cv-03189, D. Minn.) right before submission.

### 2. Section 1 and Discussion Question 2 compare two different review processes
- Halamka's "a week or two turnaround time" (S1, KFF) is about approving algorithms to go into production.
- The lawsuit is about the IRB taking a second look at de-identification.
- The case reads as if one contradicts the other. They are different processes.
- Q2's paraphrase, "reviews were skipped to protect 'competitive advantage'," says more than the source does. That quote is about resisting reopening the de-identification process. The claims about bypassing the IRB are separate allegations.

**Action:** Say plainly that these are different processes, and reword Q2 so it stays close to the quote.

### 3. "Mayo disputes all of it" (Section 7) cites the wrong source
- The sentence is followed by a July statement from S32, in which Mayo declined to comment.
- The actual denial ("categorically denies") comes from S14.
- The 33-page memo mainly answers the discrimination claims ("especially her allegations that her termination was a result of discrimination").

**Action:** Cite S14 for the denial and soften "all of it."

---

## Housekeeping

### 4. The project's self-check log is out of date
`verify-all-2026-12-15.log` does not match the current files:

| | Log | Current file |
|---|---|---|
| Case words / bytes | 2,647 / 16,723 | 2,830 / 17,907 |
| Supplement words / bytes | 1,186 / 7,564 | 1,335 / 8,599 |

- Warnings W1–W3 quote sentences that are no longer in the case ("can be used and licensed without asking patients", "Neither company disclosed financial terms", "but Google ran the infrastructure").
- W6 has been fixed (S15, "some 950").
- The log's checklist still lists independent re-verification as not done.

**Action:** Re-run verify-all, or note that this review covers the re-verification step.

### 5. Word counts

| Deliverable | Current | Target | Assignment range |
|---|---|---|---|
| Main case | 2,830 | 2,500 | 1,500–3,000 ✔ |
| Supplement | 1,335 | 1,200 | 500–1,500 ✔ |
| Additional Sources | 5,321 (plain whitespace count) | 4,000 | 3,000–5,000 ⚠ |

The log puts Additional Sources at about 4,987 when URLs and table pipes are excluded. Check which way the instructor counts.

### 6. Small fixes in Additional Sources
- S36 (audited financials) and S37 (Eto docket) are counted in the source balance (14 of 34 independent), but they have no bibliography entries.
- The "AI Development Methodology Note" heading has no "5." in the case-study copy, though the export copy and the Contents list both number it 5.
- Seven items in `verification-debt.yaml` are still open:
  - S6 full text (paywalled; the case uses only the opening, which was checked)
  - S7
  - S11
  - S23 affiliations
  - S15 and S20 URLs
  - NAM hyphenation
  - S13 vs. S14 wording of the lawsuit quote ("pace on… would compromise" vs. "pace of… could")

### 7. Minor
- "Date completed: December 15, 2026" is a day after this review.
- Section 3 uses the 2024 figures (nearly 83,000 staff, 135 countries). S3 has 2025 figures (nearly 85,000, 140+).
- The supplement's "128 … each built for a single disease" may overgeneralize.
- The supplement's "Many algorithms need no FDA clearance [S15]" may need a closer citation.
- S10 says the Platform launched in 2020; other sources say 2019.

---

## Verified against the source PDFs (all passed)

| Source | What it supports |
|---|---|
| S1 KFF transcript | "every algorithm at Mayo has a data card", six risk ranks, "week or two" (algorithm approval for production), Berwick quote, "categorically different", AI-assisted disclosure |
| S2 Mayo 2024 release | 135 countries, nearly 83,000 staff, 9 partners, 56M lives, 81 developers, 61 providers, $275M (1.4%), $1.29B (6.5%) |
| S3 Mayo 2025 release | 22 Platform solutions, $473M (2.3%), $9B Bold. Forward. Unbound., $1.47B philanthropy |
| S4 Google release | "cornerstone", data storage and control wording, Kurian and Farrugia quotes |
| S5 Halamka appointment | IT scope, Jan 1, 2020, Otley as CMO, Farrugia and Halamka quotes |
| S6 STAT (opening only) | 16 companies, "not notified… or asked to consent", "privacy and progress" quote |
| S10 Mayo Magazine | Halamka quotes, 10M patients, 99.6%, 40M records, 4 billion |
| S13 MPR, Jul 9 | Lawsuit quote, early 2024, Kalmanovitz quotes, July 2024 IRB device claim, MAYA, 67%, Davis quote. Its "September 2024" carries a correction note; Sept 2025 is correct |
| S14 MPR, Aug 20 | Shen and Singletary quotes, "categorically denies", 33-page memo |
| S19 Faculty profile | Education, BIDMC 1998–2019, HMS CIO 2002–12, HITSP, ARRA, 40 countries, Diercks |
| S23 Cosmos abstract | Over 330 organizations, more than 300M records, single-vendor-bias quote |
| S25 Truveta paper | "Embassy", founded 2020, 130M patients, "virtuous cycle", authors are Truveta employees |
| S32 Fierce | Timeline from Dec 2023 to Dec 1, the FCA, ADA and FMLA claims, Mayo statement |

**Done well:** Allegations are labeled as allegations throughout, and the September 2025 date conflict is handled correctly.

---

## Not verified in this review

I did not open the PDFs for these, so they are unconfirmed:
- The S21 phrases "but the data never leaves the Mayo container" and "this senator"
- Whether the case calls Kreitmair an "ethicist" (the WPR note gives "associate professor, UW-Madison School of Medicine and Public Health")
- The S9 Bethke quote
- Whether S17's 15.1M records are Mayo's own data or the whole Platform

For S8, S12, S15, S16, S17, S21, S22, S24, S26, S27, S29, S30, S31, S33, S34 and S35, this review relied on the project's notes saying they were checked against the PDFs.
