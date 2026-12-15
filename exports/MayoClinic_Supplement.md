# Mayo Clinic Platform: Technical Supplement

*Companion to "Mayo Clinic Platform: Speed, Trust, and the Race to Build Health Care's AI Foundation." Source IDs in brackets [S#] refer to the Additional Sources document and `sources/Source_Registry.md`. [S1] is an edited transcript and is paraphrased, not quoted.*

> **AI-Assisted Case Study**: This case study was developed with AI assistance using the Agentic AI Case Study Development methodology (v4.5.0). All quotes and data points come from publicly available sources listed in the Additional Sources document. Verification includes a self-review by the AI session that drafted the text and a separate review against the saved sources (`independent-review-2026-12-14.md`); no items remain open in `verification-debt.yaml`. This case is intended for classroom discussion and is not intended to serve as an endorsement, source of primary data, or illustration of effective or ineffective management.

## 1. Industry Economics

National health spending in the United States grew 7.2% to $5.3 trillion in 2024, or 18.0% of GDP [S34]. A large share of that spending is overhead. The Peterson Health Technology Institute (PHTI) estimates $350 billion a year in administrative waste [S30].

AI money has followed the payment system. Under fee-for-service, providers are paid per encounter. Administrative AI, such as billing and coding tools, has therefore spread fastest, because it earns money for the organizations that adopt it [S31]. PHTI warns that providers and insurers deploying AI against each other "risks increasing levels of system activity without reducing costs" [S30]. Clinical AI, the kind Mayo Clinic Platform builds, faces higher barriers: thin evidence standards, unclear liability, workflows not designed for AI, and payment models that do not pay for AI-delivered care [S31].

Mayo has large financial resources, but a thin operating margin. In 2025 it took in about $21.5 billion in revenue and earned $1.5 billion in net income [S33]. Its operating income alone was $473 million, a 2.3% margin [S3]. (The two figures measure different things: Mayo reports investment returns and philanthropy separately from operating income [S2].) Mayo is spending $9 billion on Bold. Forward. Unbound., a program that combines digital capabilities with construction of new facilities [S3].

The Platform makes money in several ways:
- **Data licensing.** By 2020, 16 companies had licensed de-identified Mayo patient data [S6].
- **Subscriptions.** Biopharma and device companies subscribe to Platform_Orchestrate to run research on Mayo data with Mayo specialists [S8].
- **Services to other health systems.** Platform_Insights offers health systems worldwide Mayo's data-driven insights, benchmarks and support for implementing AI [S3, S12].
- **Model distribution.** The planned Mayo-owned frontier model is to be offered through Microsoft's Azure Foundry APIs [S22]. The announcement did not disclose financial terms.

## 2. Competitive Landscape

Several organizations are racing to become the place where health data is turned into evidence and AI. Three prominent models make different bets about who controls the data.

| | Mayo Clinic Platform | Epic Cosmos | Truveta |
|---|---|---|---|
| **Run by** | Mayo Clinic, a nonprofit health system | Epic Systems, an EHR vendor | A company founded in 2020 by a consortium of health systems [S25] |
| **Scale** | 15.1 million Mayo patient records [S17]; 56 million patient lives across 9 network partners (2024) [S2] | More than 300 million deduplicated records from over 330 organizations [S23] | Over 130 million patients, about 1 in 3 Americans [S25] |
| **Where data sits** | Stays in each partner's controlled container ("data behind glass") [S21, S8] | Sent to a central host at Epic [S23] | Normalized inside each health system's own environment (an "Embassy"), then pooled as de-identified data [S25] |
| **Edge** | Mayo's clinical experts and validation; Mayo's brand | Scale; reach of Epic's EHR | Daily updates; health systems as incentivized partners |

*Note: the Cosmos and Truveta descriptions come from papers by authors at, or working with, those companies [S23, S25].*

Each model has a weakness. Cosmos draws only on organizations that use Epic, which can bias its data [S23]. Truveta relies on its member health systems to keep contributing data. Mayo Clinic Platform is the smallest by record count. It emphasizes depth instead. Orchestrate pairs Mayo's data with a Mayo specialist, IRB review and Mayo's core lab expertise [S8].

Mayo also works through large technology partners. Google Cloud became the "cornerstone" of Mayo's digital transformation in a 10-year deal signed in 2019 [S4]. In 2026, Mayo turned to Microsoft to build a frontier AI model that Mayo will own [S22]. These deals give Mayo engineering capacity it could not easily build alone. They also tie Mayo to outside companies and, as STAT's 2020 reporting showed, raise questions about how patient data is used [S6].

## 3. Key Technology Concepts

**De-identification.** Once 18 types of identifiers, such as names and phone numbers, are removed, HIPAA no longer treats data as protected patient data [S21, S8]. Mayo goes further. It set a "bin size" of 10, meaning each record must match at least 10 people in the database. It also had an outside expert certify the data as unlikely to be re-identified [S21]. Its tools replace each patient with "a fictitious person" and shift every date in the record by a random amount [S8].

**Re-identification risk.** De-identification is weaker than it sounds. Maneesh Goyal, the Platform's chief operating officer, says HIPAA de-identification is "not sufficient to protect the patient data because, especially as you have more and more compute, you can actually figure it out" [S8]. An independent ethicist makes the same point about powerful AI systems [S26].

**Data behind glass, clean rooms and federated learning.** Partners do not receive copies of the data. They work inside a controlled environment and leave only with "the finished algorithm or completed analysis" [S21]. Federated learning extends this across institutions. A question is sent to each partner's data, and only the combined answer comes back [S8].

**Point solutions versus foundation models.** Mayo had 128 clinical AI tools in practice by 2026, which its AI leadership described as "point solutions" for single diseases [S24]. A foundation model is trained on broad data and can be adapted to many tasks. The Microsoft collaboration aims for one model that learns from whole patient histories [S22, S24].

**Validation and governance.** By mid-2024 the FDA had cleared about 950 AI-enabled devices [S15]. By September 2026 the number was over 1,700 [S35]. Many algorithms need no FDA clearance at all [S15]. Halamka has described Mayo's own checks: a "data card" records what data trained each algorithm, a "model card" records how it performs in practice, and each algorithm is ranked on six levels of risk [S1, paraphrased]. Across the industry, however, there are still "no widely adopted organizational practices and procedures to ensure patient safety when clinical AI tools are used" [S29].

<!-- pagebreak -->

## 4. Glossary

- **Clean room:** a controlled computing environment where outsiders can analyze data without being able to copy it out.
- **Data card / model card:** documentation of what data trained an algorithm, and of how the algorithm performs in practice.
- **De-identified data:** patient data with identifying details removed or altered. HIPAA no longer treats it as protected patient data.
- **Expert determination:** a HIPAA route to de-identification in which a qualified expert certifies that the risk of re-identification is low.
- **Federated learning:** analyzing or training on data held in several places without pooling it.
- **Foundation (frontier) model:** a large AI model trained on broad data that can be adapted to many tasks. "Frontier" refers to the most advanced models.
- **IRB (institutional review board):** the committee that must approve research on human subjects.
- **Point solution:** an AI tool built for a single disease, organ or task.
- **Real-world data / real-world evidence (RWD/RWE):** data from routine care (records, claims), and the evidence drawn from it, as opposed to data from clinical trials.

---

### About This Case

**Prepared for**: ITEC-617 at Kogod School of Business, American University, Fall 2026
**Development methodology**: Agentic AI Case Study Development Starter Kit v4.5.0
**AI tools used**: Claude (Anthropic) for drafting, verification and independent review; Perplexity for evidence review
**Source verification**: Quotes and data points traced to dated sources; see `verify-all-2026-12-15.log` and `independent-review-2026-12-14.md` for what was checked and what remains open
**Date completed**: December 14, 2026
