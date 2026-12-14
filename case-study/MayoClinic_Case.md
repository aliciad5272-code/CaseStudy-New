# Mayo Clinic Platform: Speed, Trust, and the Race to Build Health Care's AI Foundation

*ITEC-617 Information and Technology · Kogod School of Business, American University · Fall 2026*

*Bracketed IDs such as [S13] refer to entries in the companion document, MayoClinic_Additional_Sources.md. Quotations marked [S1] come from a transcript that KFF says was created with AI assistance and edited by its staff.*

---

## 1. Five Weeks

On June 2, 2026, Mayo Clinic and Microsoft announced that they would jointly build a "frontier AI model" for health care. The model would combine Mayo's de-identified clinical data with Microsoft's AI and cloud engineering. It would be owned by Mayo Clinic, tested first inside Mayo's own clinical environment, and then offered to organizations worldwide through Microsoft's Azure Foundry [S22]. "Seven years ago, we launched Mayo Clinic Platform to move healthcare from a pipeline to a platform model," said Gianrico Farrugia, Mayo's president and CEO, "through a safe, trusted, patient-centric de-identified data foundation designed to accelerate innovation, breakthroughs, and cures" [S22].

Five weeks later, on July 9, Minnesota Public Radio reported that Traci Tamiko Eto, a former Mayo research director and AI compliance lead, had sued the organization in federal court [S13]. According to the lawsuit, Eto told her supervisor in early 2024 that some de-identification processes for patient data on Mayo Clinic Platform had not been properly reviewed. She alleged that her supervisor "insisted that having the de-identification process revisited by [the review board] would jeopardize the pace on ongoing research projects, which in turn would compromise Mayo's competitive advantage" [S13]. She further alleged that she was retaliated against and pushed out after reporting her concerns. "Mayo Clinic does not comment on pending or active litigation," said Andrea Kalmanovitz, Mayo's communications director [S13]. Weeks later, Mayo told MPR News that it "categorically denies" the allegations [S14].

None of the claims had been proven. But they went to the heart of what Mayo Clinic Platform's president, John Halamka, had presented as its strength: governance. Two months earlier, Halamka had told a KFF podcast audience that "every algorithm at Mayo has a data card," that each one was ranked on "six different ranks of risk," and that the review was "a relatively quick process, I mean, a week or two turnaround time" [S1].

Mayo had just placed a large new bet on scale and speed with one of the world's biggest technology companies. Now a lawsuit was asking whether its safeguards had kept up. The question facing Halamka and the Platform was no longer whether Mayo could build health care's AI foundation. It was how fast Mayo could afford to move, and who should decide.

## 2. The Protagonist

John Halamka came to Mayo after more than 25 years of building health care's digital plumbing [S19]. He is an emergency physician trained in medical informatics, with degrees from Stanford and the University of California, San Francisco [S5, S19]. From 1998 to 2019 he was chief information officer of Beth Israel Deaconess Medical Center in Boston, responsible for "all clinical, financial, administrative and academic IT" [S5, S19]. He was also chief information officer of Harvard Medical School from 2002 to 2012 [S19].

His influence reached well beyond one hospital. Under President George W. Bush, he chaired the Healthcare Information Technology Standards Panel, whose standards became official requirements for federal procurement in 2008. Under President Obama, he chaired the committee that developed criteria for allocating $30 billion in stimulus incentives for health IT [S19]. As Harvard's International Healthcare Innovation Professor, he visited 40 countries and advised governments on their health IT strategies [S5, S19].

Mayo recruited him in December 2019 to lead a new venture, Mayo Clinic Platform, with Clark Otley, M.D., as its chief medical officer. Halamka started on January 1, 2020 [S5]. "Dr. Halamka has a proven track record of success in innovation and value creation," Farrugia said at the time [S5]. In 2024 he was named the Dwight and Dian Diercks President of Mayo Clinic Platform [S19].

Halamka's public message combined enthusiasm with caution. "If your doctor can be replaced by AI, then your doctor should be replaced by AI," he told *Mayo Clinic Magazine*. "But that's not the reason we go to the doctor. We go to the doctor for listening, empathy and respect" [S10].

By 2026, though, he was not the only senior figure shaping Mayo's AI strategy. The Platform had its own chief operating officer, Maneesh Goyal [S8], and Mayo had appointed Micky Tripathi, PhD, as its Chief AI Implementation Officer [S24].

## 3. Why a Platform?

Mayo Clinic is a nonprofit academic medical center based in Rochester, Minnesota. In 2024 it cared for patients from every U.S. state and 135 countries and employed nearly 83,000 people [S2]. Its strategy, called Bold. Forward., aimed to "Cure, Connect and Transform healthcare for its patients and as a blueprint for all of healthcare" [S2]. Mayo Clinic Platform was a central part of that plan. The idea was that Mayo "could turn the data of past patients into new cures and treatments for future patients" by de-identifying "more than 150 years' worth of patient data" and opening it to innovators, "from small startups to large companies" [S10].

The case for a platform rested on a gap in the industry. Many AI tools never made it into everyday care. Mayo Clinic Platform's own leaders wrote in 2025 that AI adoption "remains limited due to safety, efficacy, and equity concerns" [S16]. By mid-2024 the U.S. Food and Drug Administration had cleared some 950 AI-enabled medical algorithms. Even so, Halamka and his co-authors argued that many such tools "have a credibility problem because they lack transparency, measures of reliability, and demonstrated consistency" [S15]. A platform could provide the scarce ingredients: large, well-curated data, rigorous validation, and a route into clinical workflows.

Mayo's own data had a limit, too. Despite seeing 10 million patients, Mayo "mostly sees people from the Midwest, Arizona and Florida, meaning the data are not representative of populations around the world" [S10]. An algorithm trained on one population could fail on another. "The question is, 'Are we going to be able to take technologies, like emerging AI, and make them fair, appropriate, valid, equitable and safe? How can you reach even beyond Mayo Clinic's extraordinary data and harness the data of the world?'" Halamka asked [S10].

That ambition set the Platform's course. It would need partners, other health systems and technology companies, and partners would need access to patient data.

## 4. Data Behind Glass, 2019–2022

In September 2019, Mayo Clinic and Google announced a 10-year strategic partnership [S4]. Google Cloud would "secure and store Mayo Clinic's data," but Mayo "will continue to control access and use of its patient data" [S4]. Halamka took charge of the new Platform on January 1, 2020 [S5].

The design answered a question every partner would ask: how could outsiders learn from Mayo's records without taking them? Mayo built a private container inside Google Cloud, and "Google is not able to access Mayo data independently since Mayo holds the key" [S21]. Approved partners could use a de-identified copy to build and test algorithms, "but the data never leaves the Mayo container." Partners could "only take wisdom with them in the form of the finished algorithm or completed analysis." Mayo called this "data behind glass" [S21].

De-identification was slow work. Mayo spent January to April 2020 on structured data such as medications and lab results, then April to August on clinical notes, which leaders called "a much more difficult task" [S21]. A note mentioning "this senator" could give a patient away. Data requests went to a review group called "One Table," which reported to Mayo's board of governors. Leaders admitted that "the tradeoff with establishing a multi-level governance structure is speed and efficiency" [S21].

Not everyone was reassured. In June 2020, STAT reported that "16 companies have gained access to de-identified patient data through licensing deals" in the previous two years. Ethics experts worried because patients "were not notified of the deals or asked to consent to the use of their data" [S6]. In STAT's summary, Mayo executives described a "cycle of innovation in which privacy and progress are not mutually exclusive" [S6]. In 2021 Mayo created a patient advisory group, the Health Data and Technology Advisory (DaTA) Board, to weigh in on data sharing [S21].

For other health systems, Mayo's advice was "starting small, thinking big, and moving fast" [S21]. Speed was part of the model from the start.

## 5. Scaling and Selling, 2023–2026

By 2024 the Platform had grown from a Mayo project into a network. Nine data partners on four continents had joined, covering 56 million patient lives, an increase of about 29 million in a single year [S2]. The number of companies building solutions on the Platform nearly doubled, to 81, and 61 health care providers were using Platform-based tools in their workflows [S2]. Mayo's own share was about 15.1 million de-identified patient records [S17].

Mayo then began to sell more of what it had built. Platform_Orchestrate, aimed at drug and device makers, paired Mayo data with Mayo specialists and laboratories, and access was "subscription based" [S8]. Platform_Insights, launched in November 2025, offered health systems worldwide analytics drawn from 26 petabytes of clinical data [S12]. Inside Mayo, 22 Platform-driven solutions were in clinical practice by the end of 2025 [S3].

Growth sharpened the privacy question. Maneesh Goyal, the Platform's chief operating officer, argued that standard HIPAA de-identification was "not sufficient to protect the patient data because, especially as you have more and more compute, you can actually figure it out" [S8]. Mayo's answer was to go further. It replaced each patient with "a fictitious person," shifted every date by a random amount, and kept the data inside a controlled container. "No individual patient record is visible," Goyal said [S8].

The pitch to partners rested on trust. Each new partner, product and data source added value. Each also added another place where that trust could be tested.

## 6. From Google to Microsoft

In 2019 Mayo had made Google Cloud the "cornerstone" of its digital transformation [S4]. The June 2026 announcement went further. Mayo and Microsoft would together build "a frontier AI model designed specifically for healthcare," combining Mayo's expertise and de-identified clinical data with Microsoft's AI and cloud capabilities [S22]. Mayo would own the model. It would be tested first inside Mayo's own clinical environment, and Microsoft planned to offer it to other organizations through its Azure Foundry service [S22]. Neither company disclosed financial terms.

Mayo's CEO, Gianrico Farrugia, framed the deal as the next step in the Platform's story: "Seven years ago, we launched Mayo Clinic Platform to move healthcare from a pipeline to a platform model" [S22]. Microsoft AI's chief executive, Mustafa Suleyman, was blunter: "Frontier medical intelligence is around the corner" [S22].

For Micky Tripathi, the chief AI implementation officer, the model answered a limit of the Platform's success. Mayo had 128 clinical AI tools in practice, but each was a "point solution" for one disease or specialty [S24]. "What if we looked at every patient and their entire story?" he asked [S24].

The deal raised the stakes of every earlier choice. A model built from whole patient histories, and offered to other organizations, would put Mayo's de-identification and review processes under more pressure than ever.
