StudentShare Responsible File Sharing and Copyright Protection


Prepared by Mursal Hamidy
CS 230 Project 3


## 0 Company Summary


StudentShare is a proposed app and website that helps students exchange academic files and access library and marketplace resources. It supports sharing original notes, public-domain resources, licensed materials, and other materials whose distribution is permitted. Basic sharing is intended to be free and usable without an account; accounts support features such as saved libraries and groups. Initial users include CSU and UC students in California, with possible later expansion. Students need convenient, affordable collaboration, while instructors, universities, campus IT departments, authors, publishers, marketplace partners, and StudentShare employees need responsible sharing and protection against misuse. Optional subscriptions and marketplace fees would support the service. Its values include convenience, safety, privacy, fairness, and accessibility.

StudentShare uses three distinct transfer and storage arrangements. Direct WebRTC P2P transfers move file contents between student devices, while cloud services support signaling and optional account functions [1]. This reduces cloud bandwidth and persistent storage costs, but restrictive campus networks can prevent direct connections; peers may also learn connection information, so account-free use does not guarantee anonymity. A TURN relay, if used, forwards traffic and incurs bandwidth costs without necessarily storing a file. Separately, temporary server-hosted transfers provide a fallback when direct sharing fails: StudentShare receives an encrypted hosted copy, pays storage and bandwidth costs, and must enforce access restrictions and a proposed 24-hour deletion limit. Permanent cloud storage supports private and public libraries and authorized marketplace resources; it costs more over time but permits later access when the sender is offline and creates continuing access-control, copyright-review, and deletion responsibilities. Here, permanent means retained until deletion or policy expiration, not retained forever. File selection and any local checks run on devices; hosted storage, reporting, account management, and moderation run on StudentShare services. Central scanning cannot inspect direct P2P file contents unless the architecture separately sends them to a server, which would require explicit disclosure.


## 1 Objective and Key Results


Objective: Encourage ethical sharing of documents while safeguarding intellectual-property rights, privacy, and student control over the items they share. During one four-week prelaunch evaluation, StudentShare will pursue the following four key results under this single objective. These are proposed targets, not reported achievements.

KR1: Before a student uploads or shares a document, 100% of supported upload and sharing screens will display an accessible reminder about copyright, privacy, and academic-integrity responsibilities. KR2: At least 90% of copyright, privacy, or responsible-sharing reports will receive an acknowledgment or initial response within 48 elapsed hours. KR3: In a usability test with 20 students, at least 80% will correctly identify permitted sharing in at least five of six scenarios and successfully choose the intended access setting in all three access-control tasks. KR4: At least 80% of the same students will rate the sharing guidance at least 8 on a 1-to-10 clarity and ease-of-understanding scale.

The intended customers include undergraduate and graduate students, generally college age but also older returning students. Recruitment and design must account for commuters, international students, students with disabilities, limited budgets, different English proficiency, and different devices or levels of technical confidence. These are intended user groups rather than measured demographic findings. Clear guidance helps students avoid accidental disclosure and unauthorized distribution without making legitimate collaboration unaffordable or confusing.

Students are both recipients and creators, so they benefit from access while also needing protection for their own work. Instructors and universities set course rules and depend on students to distinguish permitted collaboration from academic misconduct. Campus IT and accessibility staff help maintain usable, secure campus access. Authors, publishers, and authorized marketplace partners depend on appropriate licensing and distribution. Developers and moderators implement the rules, while StudentShare management balances subscriptions and marketplace income against review costs and equitable treatment. Courts and relevant public authorities resolve disputes and enforce applicable requirements; they do not preapprove ordinary student uploads. Copyright ownership, permission, license scope, statutory exceptions, course rules, and privacy are separate questions [2]. A document may be lawful to copy yet inappropriate to distribute under a course policy.


## 2 Metrics and Experimentation


The evaluation will run for four weeks. Week 1 establishes the supported sharing-flow inventory and expert-reviewed scenarios; weeks 2 and 3 run interface checks, report drills, and student sessions; week 4 completes the 48-hour observation windows, analyzes results, and documents revisions. Recruit 20 consenting adult students through CSU and UC student groups and campus accessibility offices, aiming for 10 from each system and varied devices and backgrounds. Recruitment will not depend on grades or instructor pressure. Provide equal compensation regardless of performance. Use only synthetic files or resources licensed for testing. No experiment will require participants to distribute actual unauthorized textbook chapters or personal records.


### KR1 Reminder coverage experiment


Reminder coverage equals the number of supported upload or sharing screen variants that visibly and accessibly present the reminder before commitment, divided by all inventoried variants, multiplied by 100. Test direct transfers, temporary fallback, library uploads, marketplace resource flows, group sharing, and link creation, including account-free and signed-in paths wherever supported. In week 1, a tester independent of the implementing developer will inventory applicable combinations of mobile and desktop, supported browsers, keyboard use, and screen-reader access. In weeks 2 and 3, execute every inventory case and attempt alternate entry routes and repeat actions. Record the build, flow, display state, accessibility result, and screenshot using test accounts. A warning hidden behind a menu or displayed after sending fails. Pass only at 100% coverage with no bypass among supported cases; repair failures and rerun affected paths before release. Coverage measures exposure, not understanding, which KR3 tests.


### KR2 Report response experiment


The timely response rate equals reports with a recorded acknowledgment or initial response within 48 elapsed hours of receipt, divided by all reports received during the trial, multiplied by 100. Seed 40 clearly marked test reports across copyright, privacy, and responsible-sharing categories during weeks 2 and 3, including weekends, missing information, and a small burst. Route them through the actual test reporting queue without notifying moderators of exact arrival times. Preserve separate results for any genuine pilot reports so simulated performance is not presented as real user performance. Record receipt and first-response timestamps, category, assigned reviewer, delivery status, and whether the response identifies the concern and next step. A generic receipt qualifies as acknowledgment under this KR; separately report time to meaningful review and resolution so fast automated receipts cannot conceal an unattended queue. At least 36 of 40 test reports must meet the deadline. Count unanswered reports as failures after 48 hours, and complete observation before analysis. Results guide staffing and escalation schedules rather than establishing legal compliance.


### KR3 Understanding and access control experiment


Each of the 20 students will complete a 30-to-40-minute session after seeing the prototype guidance. Present six randomized scenarios: original notes containing no copied material; an unlicensed full textbook chapter intended for public posting; a lecture recording explicitly prohibited from redistribution; an unreleased exam answer key; a study guide explicitly licensed for the intended audience; and a file containing another student’s private information without consent. A librarian, instructor, and copyright specialist will approve the answer key before testing. These scenarios provide specific permissions and restrictions rather than assuming that every excerpt or recording is forbidden. Participants will explain whether sharing is appropriate and select private, named-study-group, or class access in three separate tasks. Use an unfamiliar recipient account to verify actual access enforcement, not merely the selected label.

A participant succeeds only with at least five of six correct scenario decisions and all three correctly configured, enforced access settings. The KR3 rate is successful participants divided by 20, multiplied by 100; at least 16 must succeed. Record item-level answers, access-test outcomes, task times, errors, and voluntary explanations under random participant identifiers. The facilitator will use a fixed script and provide no coaching before scoring. Review failures by task and device, and describe subgroup patterns cautiously because the sample is small. Revise confusing language or settings, then retest with a fresh sample rather than treating coached repeat attempts as independent evidence.


### KR4 Clarity survey experiment


Immediately after the tasks and before any debriefing, ask every participant: “How clear and easy to understand was the sharing guidance?” Use anchors of 1 for very unclear and difficult and 10 for very clear and easy. The favorable-rating rate equals students rating 8 through 10 divided by all 20 enrolled participants, multiplied by 100. At least 16 favorable ratings are required; missing responses do not count as favorable. Collect optional comments, the full rating distribution, and a separate confidence question. Compare ratings with KR3 performance to identify guidance that feels clear but produces incorrect decisions. If the target fails, use comments and observed errors to revise the wording and accessibility, then evaluate the new version. Survey satisfaction alone does not establish comprehension.

The objective meets its prelaunch evaluation criteria only if all four KRs pass on the same evaluated build and no unresolved critical access-control defect remains. Report numerators, denominators, missing data, and failures. This small pilot cannot prove a reduction in real-world infringement; later evaluations should monitor confirmed misuse, false restrictions, and appeals. Store only consented task and report metadata, not student file contents or unnecessary IP addresses. Restrict access to the evaluation team, delete identifiable recruitment links after compensation, and delete raw evaluation records within 30 days after analysis while retaining deidentified aggregate findings.


## 3 Ethical Impacts and Issues


Copyright protection can benefit creators while creating new harms through enforcement. For example, a student could publicly post an unauthorized textbook chapter, harming the publisher and exposing the student and platform to disputes. Conversely, a similarity detector could flag a student’s original study guide because it contains common course terminology. A blanket restriction could interrupt studying and penalize legitimate expression. Ownership and similarity are not equivalent, and educational purpose alone does not settle whether a use is permitted [2].

Privacy and academic integrity intersect with the OKR. A student might send a document containing a classmate’s grade to a public group by mistake. Broad server scanning could expose more sensitive information while attempting to prevent that disclosure. Another student could circulate a prohibited answer key; its academic-integrity implications require course context, not just a copyright match. Paying subscribers could receive faster appeals while free users lose access near an exam. A company seeking low moderation costs might automate acknowledgments to meet KR2 without investigating reports. These scenarios show why reminders and response speed need comprehension, access-control, fairness, and review safeguards.

A relevant case is Metro-Goldwyn-Mayer Studios Inc. v. Grokster, Ltd., 545 U.S. 913 (2005). The Supreme Court discussed inducement of infringement and stated: “mere knowledge of infringing potential or of actual infringing uses would not be enough here to subject a distributor to liability” [3, p. 937]. The Court vacated and remanded the lower judgment based on its inducement analysis. For StudentShare, the ethical lesson is to align marketing, support, and product incentives with permitted sharing. P2P design alone does not resolve the issue, and reminders or filters do not guarantee immunity. The absence of filtering alone was not the Court’s test for inducement [3].

The ACM Code of Ethics supports protecting creators under Principle 1.5 and privacy under 1.6. Principle 1.2 supports preventing foreseeable harm; 1.4 supports fair treatment when enforcement is mistaken or uneven; and 2.5 supports evaluating system risks before deployment [4]. Applied here, these principles require assessing both unauthorized sharing and the harm caused by mistaken restrictions. They support the safeguards below rather than treating high removal counts as success.


### Expected Ethical Impact Risk Table


Ratings estimate foreseeable risk during early deployment before the additional safeguards in Section 4 are fully implemented. None means no meaningful exposure identified; low means limited or indirect exposure; mid means plausible material harm; high means substantial financial loss, sensitive disclosure, or serious interference with rights. Ratings are qualitative judgments about likelihood and severity, not measured probabilities. Each cell explains its rating. Financial risk includes cost, lost revenue, and legal expense; privacy concerns personal information; conflicting interests concerns competing incentives; rights includes ownership, access, and fair treatment.

| Stakeholder | Financial risk | Privacy risk | Conflicting interests | Violation of rights |
|---|---|---|---|---|
| Students including creators and recipients | Mid — wrongful restrictions or disputes can impose costs. | High — shared records or file inspection can expose sensitive data. | High — easy access competes with creators’ control and fair enforcement. | High — unauthorized copying or false bans can harm ownership and legitimate sharing. |
| Instructors and teaching staff | Mid — replacing leaked assessments takes paid time. | Mid — recordings and course files can disclose personal information. | High — collaboration can conflict with assessment rules. | High — teaching materials can be redistributed without authority. |
| Universities and campus administration | Mid — complaints and investigations require resources. | High — identifiable student records can spread through files. | High — learning access competes with enforcement obligations. | Mid — inconsistent responses can affect student fairness and institutional interests. |
| Campus IT and accessibility staff | Mid — integrations, incidents, and accessible alternatives add work. | Mid — support logs can expose user activity. | Mid — privacy and accessibility needs compete with monitoring demands. | Mid — poorly designed controls can exclude disabled users. |
| Authors publishers and other rights holders | High — broad unauthorized distribution may reduce sales or licensing income. | Low — claims may expose contact information, but content rights are the main concern. | High — control over distribution competes with student affordability. | High — unauthorized copying directly threatens exclusive rights. |
| Marketplace sellers and official partners | Mid — false restrictions can interrupt authorized sales. | Mid — disputes can expose seller or buyer information. | High — commercial interests can bias review of competing resources. | Mid — mistaken removal can restrict licensed distribution. |
| StudentShare developers moderators and employees | Mid — review burden and incidents consume staff resources. | Mid — complaint files and reviewer accounts require protection. | High — growth and speed targets compete with careful review. | Mid — unsafe workflows or pressured decisions can undermine fair treatment. |
| StudentShare management and owners | High — disputes, lost trust, and review costs affect viability. | Mid — complaint and account records create exposure. | High — revenue and low costs may conflict with impartial enforcement. | Mid — opaque rules can compromise users’ rights and company interests. |
| Courts and relevant public authorities | Low — disputes create indirect administrative costs. | Low — submitted evidence may contain personal data. | Mid — enforcement must accommodate lawful uses and procedural fairness. | Mid — poorly supported claims can complicate protection of affected parties. |


## 4 Ethical Safeguards



### Clear guidance and proportionate review


To address creator losses and mistaken restrictions, display short, accessible guidance before each sharing action and provide examples with explicit permission and audience limits. Include a route for explaining licenses or a potentially lawful exception rather than claiming that all copyrighted work is forbidden. Use KR1 and KR3 to check coverage and understanding. For hosted public resources, request the uploader’s distribution basis and review credible complaints. Treat similarity matches as review signals, not legal conclusions. Restrict confirmed unauthorized hosted copies, explain the decision, and offer a free appeal reviewed by someone other than the original decision maker. Do not issue permanent penalties solely from an unverified model match. Audit a consented, expert-labeled set of permitted and prohibited examples monthly, reporting false restrictions and missed cases separately. Set a proposed launch guardrail of no more than 5% false restrictions on the permitted test set; pause automated restrictions if it fails. This implements the evaluation and fairness principles in [4].


### Privacy and control across the three arrangements


To address accidental disclosure and invasive enforcement, default group resources to restricted access, require confirmation of intended recipients, and show an explicit warning before public posting. Test access from an unauthorized account and a revoked link. Keep optional folder sync opt-in and limited to user-selected folders. Direct P2P checks should run locally when feasible; do not silently upload file contents for moderation. Users should know what metadata services and recipients can see. For temporary hosted transfers, encrypt storage and transport, limit staff access, automatically delete content within 24 hours, and test expiration and deletion daily with synthetic files. Permanent library and marketplace storage needs ongoing permissions, deletion controls, and documented backup expiration. Revoking platform access cannot erase copies already downloaded by a recipient. Measure unauthorized-access test failures, retention exceptions, and accidental-public-sharing reports; any critical access failure blocks launch. These controls address privacy risks for students, instructors, campus staff, and moderators [4].


### Responsive reporting without unfair priority


To address unresponsive enforcement, academic-integrity complaints, and commercial conflicts, provide a clearly visible reporting route and a case identifier usable without requiring a paid account. Staff a review rota with weekend coverage and escalate urgent privacy exposures promptly. Acknowledge at least 90% of reports within 48 hours under KR2 while separately tracking meaningful review, resolution, appeal turnaround, and repeat substantiated violations. Use a proposed five-business-day appeal review target and publish aggregate outcomes. Copyright and privacy appeals must have the same urgency rules for free and paid users; marketplace partners cannot decide cases involving their competitors. Record reviewer conflicts and reassign affected cases. For completed direct transfers, explain that StudentShare cannot recall recipients’ copies; it can investigate reports, restrict future platform access when justified, and remove hosted copies it controls. Course-rule complaints require contextual review rather than automatic disclosure of student files to instructors. Qualified counsel should design applicable notice and dispute procedures; the 48-hour service target is not a legal deadline or promise of legal compliance.


### Expert participation and continuing accountability


Recruit a copyright specialist through university legal clinics or qualified intellectual-property counsel, a librarian through campus library services, and an instructor or academic-integrity officer through campus teaching offices. Invite campus privacy, security, and accessibility staff to examine the data flow and controls. Recruit compensated student representatives through student associations and disability resource centers, including students who use assistive technology and students with different language backgrounds. A computing-ethics reviewer can be recruited through a university ethics center. These are proposed recruitment channels, not existing partnerships. Ask these participants to review scenario answers, warning language, appeals, and the risk table before testing. Developers implement changes, trained moderators test decisions, and an independent reviewer audits a sample monthly. Review KR results, false restrictions, appeal reversals, response quality, and privacy incidents together. Use the ACM Code as a supporting framework for risk evaluation and accountability [4], and revise safeguards when evidence shows that protection is causing avoidable harm.


## 5 References


[1] MDN contributors. n.d. WebRTC API. MDN Web Docs. Retrieved October 22, 2026 from https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API

[2] U.S. Copyright Office. n.d. What Is Copyright? Retrieved October 22, 2026 from https://www.copyright.gov/what-is-copyright/

[3] Supreme Court of the United States. 2005. Metro-Goldwyn-Mayer Studios Inc. v. Grokster, Ltd., 545 U.S. 913 (June 27, 2005). Opinion reproduced by Legal Information Institute, Cornell Law School. Retrieved October 22, 2026 from https://www.law.cornell.edu/supremecourt/text/04-480

[4] Association for Computing Machinery. 2018. ACM Code of Ethics and Professional Conduct. Adopted June 22, 2018. Retrieved October 22, 2026 from https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-booklet.pdf
