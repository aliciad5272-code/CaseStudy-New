# Mayo Clinic Platform: Speed, Trust, and the Race to Build Health Care's AI Foundation

*ITEC-617 Information and Technology · Kogod School of Business, American University · Fall 2026*

*Bracketed IDs such as [S13] refer to entries in the companion document, MayoClinic_Additional_Sources.md. Quotations marked [S1] come from a transcript that KFF says was created with AI assistance and edited by its staff.*

> **AI-Assisted Case Study**: This case study was developed with AI assistance using the Agentic AI Case Study Development methodology (v4.5.0). All quotes and data points come from publicly available sources listed in the Additional Sources document. Verification includes a self-review by the AI session that drafted the text and a separate review against the saved sources (`independent-review-2026-12-14.md`); open items are listed in `verification-debt.yaml`. This case is intended for classroom discussion and is not intended to serve as an endorsement, source of primary data, or illustration of effective or ineffective management.

---

## 1. Five Weeks

On June 2, 2026, Mayo Clinic and Microsoft announced that they would jointly build a "frontier AI model" for health care. The model would combine Mayo's de-identified clinical data with Microsoft's AI and cloud engineering. It would be owned by Mayo Clinic, tested first inside Mayo's own clinical environment, and then offered to organizations worldwide through Microsoft's Azure Foundry [S22]. "Seven years ago, we launched Mayo Clinic Platform to move healthcare from a pipeline to a platform model," said Gianrico Farrugia, Mayo's president and CEO, "through a safe, trusted, patient-centric de-identified data foundation designed to accelerate innovation, breakthroughs, and cures" [S22].

Five weeks later, on July 9, Minnesota Public Radio reported that Traci Tamiko Eto, a former Mayo research director and AI compliance lead, had sued the organization in federal court [S13]. According to the lawsuit, Eto told her supervisor in early 2024 that some de-identification processes for patient data on Mayo Clinic Platform had not been properly reviewed. She alleged that her supervisor "insisted that having the de-identification process revisited by [the review board] would jeopardize the pace on ongoing research projects, which in turn would compromise Mayo's competitive advantage" [S13]. She further alleged that she was retaliated against and pushed out after reporting her concerns. "Mayo Clinic does not comment on pending or active litigation," said Andrea Kalmanovitz, Mayo's communications director [S13]. Weeks later, Mayo told MPR News that it "categorically denies" the allegations [S14].

None of the claims had been proven. But they went to the heart of what Mayo Clinic Platform's president, John Halamka, had presented as its strength: governance. Two months earlier, Halamka had told a KFF podcast audience that "every algorithm at Mayo has a data card," that each one was ranked on "six different ranks of risk," and that approving an algorithm for use was "a relatively quick process, I mean, a week or two turnaround time" [S1]. The lawsuit concerned a different step, review-board scrutiny of de-identification, but both raised the question of how much review was enough.

Mayo had just placed a large new bet on scale and speed with one of the world's biggest technology companies. Now a lawsuit was asking whether its safeguards had kept up. The question facing Halamka and the Platform was no longer whether Mayo could build health care's AI foundation. It was how fast Mayo could afford to move, and who should decide.

## 2. The Protagonist

John Halamka came to Mayo after more than 25 years of building health care's digital plumbing [S19]. He is an emergency physician trained in medical informatics, with degrees from Stanford and the University of California, San Francisco [S5, S19]. From 1998 to 2019 he was chief information officer of Beth Israel Deaconess Medical Center in Boston, responsible for "all clinical, financial, administrative and academic IT" [S5, S19]. He was also chief information officer of Harvard Medical School from 2002 to 2012 [S19].

His influence reached well beyond one hospital. Under President George W. Bush, he chaired the Healthcare Information Technology Standards Panel, whose standards became official requirements for federal procurement in 2008. Under President Obama, he chaired the committee that developed criteria for allocating $30 billion in stimulus incentives for health IT [S19]. As Harvard's International Healthcare Innovation Professor, he visited 40 countries and advised governments on their health IT strategies [S5, S19].

Mayo recruited him in December 2019 to lead a new venture, Mayo Clinic Platform, with Clark Otley, M.D., as its chief medical officer. Halamka started on January 1, 2020 [S5]. "Dr. Halamka has a proven track record of success in innovation and value creation," Farrugia said at the time [S5]. In 2024 he was named the Dwight and Dian Diercks President of Mayo Clinic Platform [S19].

Halamka's public message combined enthusiasm with caution. "If your doctor can be replaced by AI, then your doctor should be replaced by AI," he told *Mayo Clinic Magazine*. "But that's not the reason we go to the doctor. We go to the doctor for listening, empathy and respect" [S10].

By 2026, though, he was not the only senior figure shaping Mayo's AI strategy. The Platform had its own chief operating officer, Maneesh Goyal [S8], and Mayo had appointed Micky Tripathi, PhD, as its Chief AI Implementation Officer [S24].

## 3. Why a Platform?

Mayo Clinic is a nonprofit academic medical center based in Rochester, Minnesota. In 2025 it cared for patients from every state and more than 140 countries and employed nearly 85,000 people [S3]. Its strategy, called Bold. Forward., aimed to "Cure, Connect and Transform healthcare for its patients and as a blueprint for all of healthcare" [S2]. Mayo Clinic Platform was a central part of that plan. The idea was that Mayo "could turn the data of past patients into new cures and treatments for future patients" by de-identifying "more than 150 years' worth of patient data" and opening it to innovators, "from small startups to large companies" [S10].

The case for a platform rested on a gap in the industry. Many AI tools never made it into everyday care. Mayo Clinic Platform's own leaders wrote in 2025 that AI adoption "remains limited due to safety, efficacy, and equity concerns" [S16]. By 2024 the U.S. Food and Drug Administration had cleared some 950 AI-enabled medical algorithms, up from almost 700 a year earlier [S15]. Even so, Halamka and his co-authors argued that many such tools "have a credibility problem because they lack transparency, measures of reliability, and demonstrated consistency" [S15]. A platform could provide the scarce ingredients: large, well-curated data, rigorous validation, and a route into clinical workflows.

Mayo's own data had a limit, too. Despite seeing 10 million patients, Mayo "mostly sees people from the Midwest, Arizona and Florida, meaning the data are not representative of populations around the world" [S10]. An algorithm trained on one population could fail on another. "The question is, 'Are we going to be able to take technologies, like emerging AI, and make them fair, appropriate, valid, equitable and safe? How can you reach even beyond Mayo Clinic's extraordinary data and harness the data of the world?'" Halamka asked [S10].

That ambition meant partners, and partners would need access to patient data.

## 4. Data Behind Glass, 2019–2022

In September 2019, Mayo Clinic and Google announced a 10-year strategic partnership [S4]. Google Cloud would "secure and store Mayo Clinic's data," but Mayo "will continue to control access and use of its patient data" [S4]. Halamka joined Mayo to lead the new Platform on January 1, 2020 [S5].

The design answered a question every partner would ask: how could outsiders learn from Mayo's records without taking them? Mayo built a private container inside Google Cloud, and "Google is not able to access Mayo data independently since Mayo holds the key" [S21]. Approved partners could use a de-identified copy to build and test algorithms, "but the data never leaves the Mayo container." Partners could "only take wisdom with them in the form of the finished algorithm or completed analysis." Mayo called this "data behind glass" [S21].

De-identification was slow work. Mayo spent January to April 2020 on structured data such as medications and lab results, then April to August on clinical notes, which leaders called "a much more difficult task" [S21]. Data requests went to a review group called "One Table," which reported to Mayo's board of governors. Leaders admitted that "the tradeoff with establishing a multi-level governance structure is speed and efficiency" [S21].

Not everyone was reassured. In June 2020, STAT reported that "16 companies have gained access to de-identified patient data through licensing deals" in the previous two years. Ethics experts worried because patients "were not notified of the deals or asked to consent to the use of their data" [S6]. In STAT's summary, Mayo executives described a "cycle of innovation in which privacy and progress are not mutually exclusive" [S6]. In 2021 Mayo created a patient advisory group, the Health Data and Technology Advisory (DaTA) Board, to weigh in on data sharing [S21].

For other health systems, Mayo's advice was "starting small, thinking big, and moving fast" [S21]. Speed was part of the model from the start.

## 5. Scaling and Selling, 2023–2026

By 2024 the Platform had grown from a Mayo project into a network. Mayo reported that nine data partners on four continents had joined, covering 56 million patient lives, an increase of about 29 million in a single year [S2]. The number of companies building solutions on the Platform nearly doubled, to 81, and 61 health care providers were using Platform-based tools in their workflows [S2]. Mayo's own share was about 15.1 million de-identified patient records [S17].

Mayo then began to sell more of what it had built. Platform_Orchestrate, aimed at drug and device makers, paired Mayo data with Mayo specialists and laboratories, and access was "subscription based" [S8]. Platform_Insights, announced in November 2025, offered health systems worldwide analytics drawn from 26 petabytes of clinical data [S12]. Inside Mayo, 22 Platform-driven solutions were in clinical practice by the end of 2025 [S3].

Growth sharpened the privacy question. Maneesh Goyal, the Platform's chief operating officer, argued that standard HIPAA de-identification was "not sufficient to protect the patient data because, especially as you have more and more compute, you can actually figure it out" [S8]. Mayo's answer was to go further. It replaced each patient with "a fictitious person," shifted every date by a random amount, and kept the data inside a controlled container. "No individual patient record is visible," Goyal said [S8].

The pitch to partners rested on trust. Each new partner, product and data source added value, and another place where that trust could be tested.

## 6. From Google to Microsoft

In 2019 Mayo had made Google Cloud the "cornerstone" of its digital transformation, using Google's cloud computing, data analytics and AI tools [S4]. The Microsoft deal went further. This time Mayo would own the model itself, and Microsoft would offer it to other organizations [S22]. The announcement did not disclose financial terms [S22]. Microsoft AI's chief executive, Mustafa Suleyman, said: "Frontier medical intelligence is around the corner" [S22].

For Micky Tripathi, the chief AI implementation officer, the model answered a limit of the Platform's success. Mayo had 128 clinical AI tools in practice, for uses such as cardiovascular risk and pancreatic cancer detection, but they were "point solutions" aimed at single diseases [S24]. "What if we looked at every patient and their entire story?" he asked [S24].

The deal raised the stakes of every earlier choice. A model built from whole patient histories and offered to others would put Mayo's de-identification and review processes under more pressure than ever.

## 7. The Allegations

Eto had joined Mayo in December 2023 as director of research operations, leading its compliance with a 2023 federal executive order on AI security and privacy safeguards [S32]. Her complaint, filed in federal court in Minnesota, claims that over 18 months she found "a disturbing set of flaws in Mayo's AI compass" [S32]. Among the allegations: in July 2024 a colleague authorized a high-risk investigational device for cardiac surgery without review by Mayo's institutional review board. The team behind MAYA, Mayo's digital assistant, allegedly misrepresented its results, and ten separate whistleblower reports raised similar concerns, including claims that investigators tried to disguise a 67% error rate [S13].

The complaint describes what followed. Eto filed an internal report with Mayo's legal department in February 2025. In April she was placed on a performance plan. Her position was eliminated in September 2025, as she returned from medical leave, and she was terminated on December 1 [S32]. She claims retaliation under the False Claims Act, the Americans with Disabilities Act and the Family and Medical Leave Act [S32].

Mayo denies the allegations. In late July it filed a 33-page memorandum disputing the claims and said it "categorically denies" them [S14]. While declining to discuss the litigation, Mayo said it is "committed to the responsible development and deployment of AI, with privacy, security, transparency and compliance embedded throughout our processes" [S32]. Mayo renewed a motion to dismiss the case, which a judge heard on October 22, 2026 and took under advisement. As of late November, no ruling had been reported [S27].

Outside experts saw a wider problem. "It does have this feel where if you're not first, you're last," said Francis Shen, a University of Minnesota law professor [S14]. A UW-Madison ethicist, Karola Kreitmair, warned that powerful AI makes it "more possible to sort of re-identify data points" [S26]. Whatever the court decided, the case had put a question in public: who checks the checkers?

## 8. Rivals

Mayo was not the only organization trying to turn patient records into evidence and AI. Epic Systems, the electronic health record company, had built Cosmos with health systems that use its software. More than 330 organizations sent data to a central host at Epic, giving it more than 300 million deduplicated patient records [S23]. Truveta, founded in 2020 by a group of U.S. health systems, covered 130 million patients, "1 in 3 Americans," with data updated daily [S25].

By record count, Mayo Clinic Platform was smaller. Its own de-identified data covered about 15.1 million patients [S17], although its partner network reached 56 million patient lives [S2]. Mayo's case rested on something else: its clinical experts, its validation process and its name. Against rivals offering more data with less friction, Mayo's careful reviews were part of what made it worth choosing. They could also make it slower.

Industry analysts warned that speed alone would not deliver results. Without changes, said Caroline Pearson, executive director of the Peterson Health Technology Institute, "we're going to layer technology on top of existing broken workflows" [S31]. Her advice to AI builders was blunt: "The investors and the technology companies need to be thinking really hard about evidence generation and ongoing monitoring and guardrails" [S31].

## 9. The Decision

By December 2026, Mayo Clinic Platform was more than a technology project. It was a digital transformation of an institution with "150 years' worth of patient data" [S10]. An organization built on caring for patients one at a time was becoming a data and AI business serving partners, drug makers and other health systems. That transformation rested on one asset that could not be rebuilt once lost: patients' trust that their records were handled carefully.

Halamka faced choices that pulled against each other. He could keep the pace the Microsoft partnership and the competition seemed to demand, and rely on governance that Mayo said was working. He could slow down to commission an outside review of the de-identification and review processes that the lawsuit challenged, at the risk of delay and of appearing to concede the point while the motion to dismiss was pending. Or he could change who decides, separating compliance from the teams under pressure to ship, or giving patients more say over how their data is used.

Steve Bethke, a Platform vice president, had said it plainly: "I think we're definitely in the hype cycle" [S9]. The question was how fast to move, and who should decide.

<!-- pagebreak -->

## 10. Discussion Questions

1. **Digital transformation.** Mayo describes a move "from a pipeline to a platform model" [S22]. Which parts of Mayo Clinic Platform are a genuine transformation of how Mayo creates and captures value, and which are existing work done digitally? What changes when a hospital's most valuable asset becomes its data?
2. **Speed versus safeguards.** Halamka said approving an algorithm for use takes "a week or two" [S1]. The lawsuit alleges that a supervisor resisted sending de-identification processes back to the review board in order to protect Mayo's "competitive advantage" [S13]. These are different reviews. How should an organization decide how much review is enough, and who should make that call?
3. **Data and consent.** In 2020, STAT reported that Mayo patients were not notified of the data deals or asked to consent to the use of their data [S6]. Is "data behind glass" [S21] a sufficient answer to the consent concerns raised since 2020? What would you change?
4. **Partners and ownership.** Compare the Google (2019) and Microsoft (2026) partnerships. Does owning the AI model reduce Mayo's dependence on big technology companies, or deepen it?
5. **The decision.** You are Halamka in December 2026. Which of the options in Section 9 would you choose, and how would you explain it to patients, partners and Mayo's board?

---

### About This Case

**Prepared for**: ITEC-617 at Kogod School of Business, American University, Fall 2026
**Development methodology**: Agentic AI Case Study Development Starter Kit v4.5.0
**AI tools used**: Claude (Anthropic, via Claude Code) for research, drafting and verification
**Source verification**: Quotes and data points traced to dated sources; see `verify-all-2026-12-15.log` and `independent-review-2026-12-14.md` for what was checked and what remains open
**Date completed**: December 14, 2026
