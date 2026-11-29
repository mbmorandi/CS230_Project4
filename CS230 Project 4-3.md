## 1: Ethical Business Plan 

### 1.A. Company Name 

StudentShare 

### 1.B. Long-Term Vision Statement 

#### 1.B.1 Goals: 

StudentShare is a peer-to-peer software company specializing in academic file sharing. Our long-term company goals are to establish a user base at major California universities and to become a hub that supports diverse forms of resource sharing among students. Over the course of the next five years, we will focus our efforts on increasing user engagement by developing a platform that is efficient, promotes responsible file sharing, provides extra functionality for registered users, and maintaining low costs. 

#### 1.B.2 Idea Origination: 

Within an academic setting, group work is a common modality of course engagement. When new groups form, there is an immediate need to share contact information, which often entails identifying a shared platform, logging in or registering for an account, and searching for users before a connection can be established. This initial process is time-consuming and perhaps redundant, since groups, once disbanded, often have little need for retaining contact information. With this in mind, we set out to create a technology that would reduce time spent establishing short-lived connections by providing a way for students to share files without account registration, login credentials, or handle searches. 

Having identified our core function as a technology company, we asked ourselves how we could improve academia and whether these improvements aligned with our file-sharing service. Through this process, the idea of developing a public library and student marketplace emerged. These services unify our platform, placing resource sharing at the heart of StudentShare. 

#### 1.B.3 Purpose/Values/Mission: 

Our mission as a software company is to support academic success by providing resource sharing services. As a P2P, student focused network, we are dedicated to steering the development of our platform towards responsible academic file sharing, resource acquisition, and academic support through design features that facilitate copyright protection, uphold academic integrity, and reduce misinformation. Our core values align with this sentiment, placing a high value on integrity, transparency, and the user-centric commitment to improving academic success. 

#### 1.B.4 Key Questions: 

As we develop StudentShare, there are a few questions that we must revisit throughout the design and development process to ensure that our decisions support our core values. First we must ask ourselves if a feature contributes to a student's academic success. If the answer is resoundingly no, the feature does not belong on our platform. Second, we must evaluate the accessibility of a feature. Who is harmed or excluded by our service? Lastly, we must assess responsible use by considering how our application could be misused. Asking ourselves these questions throughout the development lifecycle will help us ensure that our actions align with our values. 

### 1.C. Strategy with Ethical Impacts AND Ethical Safeguards: 

#### 1.C.1 – OKR 1 

##### 1.C.1.1 OKR 1 Objective and Key Result 

StudentShare’s first objective is to encourage ethical sharing of documents, safeguarding intellectual-property rights, privacy, and student control over the items they share. Because students may share original resources using our public library, file-sharing services, or marketplace, StudentShare must ensure that users understand responsible sharing. 

Our intended customers include undergraduate and graduate students from diverse backgrounds. Recruitment and design of our trial must account for students who are commuters, international students, or students with disabilities. We must also consider the socioeconomic status, technical confidence, and device accessibility of our intended audience. 

StudentShare’s objective to encourage ethical document sharing involves many stakeholders. To begin, students are recipients and creators who benefit from the protection of their own work. Secondly, instructors and universities set standards and rules that depend on students to distinguish permitted collaboration from academic misconduct. Third, authors, publishers, and authorized marketplace partners depend on appropriate licensing and distribution. Lastly, StudentShare is a stakeholder whose promotion of ethical document sharing protects users, artists, and StudentShare itself from intellectual property infringement. 

##### 1.C.1.2 OKR 1 Metric(s) with Experiment(s) 

StudentShare’s initial  trial will run for four weeks. During week one, we will establish an inventory of sharing flows and expert-reviewed scenarios. During weeks two and three, we will conduct interface checks, report drills, and include student sessions. To conclude our trial, a 48-hour observation window will occur during week four. Data gathered from this observation will be analyzed and used for future software revision. We will recruit 20 adult students at three CSU and three UC campuses for a total of 120 participants. These recruits will come from various backgrounds and use different types of devices. During this trial, participants will be 

encouraged to share files among each other. No experiment will require participants to distribute actual unauthorized textbook chapters or personal records. 

Experiment one will involve checking all possible paths a document can pass through before it is uploaded or shared. Our reminder coverage experiment will ensure copyright and privacy warnings are sufficiently provided to users across different devices, browsers, or operating systems. Additionally, we will test direct transfers, temporary fallback, library uploads, marketplace resource flows, group sharing, and link creation, including account-free and signed-in paths wherever supported. During week one, we will bring on an independent contractor to inventory applicable combinations of mobile and desktop, supported browsers, keyboard use, and screen-reader access. In weeks 2 and 3, this contractor will execute every inventory case and attempt alternate entry routes and repeat actions, recording the build, flow, display state, accessibility result, and screenshot using test accounts. The reminder coverage experiment will pass only at 100% coverage with no bypass among supported cases; repair failures and rerun affected paths before release. 

Experiment two will measure the response rate of reported copyright infringement violations. For the first week, reports will be recorded in a log that tracks the time of the event, system acknowledgement, and initial response. During weeks 2 and 3, we will expand our experiment to include weekends, missing information, and small bursts. We will route reports through the actual test reporting queue without notifying moderators of exact arrival times to simulate real user performance. For this KR, a generic receipt qualifies as system acknowledgement. If the lapsed time between the start of the event and the initial response is less than 48 hours for 90% of reports, we will have successfully met our goal. These results guide staffing and escalation schedules rather than establishing legal compliance. 

Our third experiment will focus on user comprehension of StudentShare’s sharing guide and the ability to select the correct privacy settings. To begin, each of the 20 students will complete a 30-to-40-minute session after seeing the prototype guidance and be presented with six randomized scenarios. Scenarios will involve topics such as original notes, unlicensed textbook chapters, and prohibited lecture recordings. Participants will explain whether sharing is appropriate and select from a list of options such as  private, study-group, or class access. We will record and assess test outcomes, task times, errors, and voluntary explanations. The facilitator of this experiment will use a fixed script to describe subgroup patterns cautiously due to small sample size. With experiment results, we will revise confusing language or settings and perform the test again with a new sample set. 

##### 1.C.1.3 OKR 1 Ethical Impact(s)/Issue(s) 

There are benefits and drawbacks associated with technological copyright enforcement. For instance, a student using our platform could publicly post an unauthorized textbook chapter, harming the publisher and exposing the student and platform to disputes. Conversely, a similarity detector could flag a student’s original study guide because it contains common course terminology. A blanket restriction could interrupt studying and penalize legitimate expression. 

Ownership and similarity are not equivalent, and educational purpose alone does not settle whether a use is permitted [1]. 

Privacy and academic integrity intersect with ethical document sharing. A student might send a document containing a classmate’s grade to a public group by mistake. Broad server scanning could expose more sensitive information while attempting to prevent that disclosure. Another student could circulate a prohibited answer key. Paying subscribers could receive faster appeals while free users lose access near an exam. A company seeking low moderation costs might automate acknowledgments to meet KR2 without investigating reports. These scenarios show why reminders and response speed need comprehension, access-control, fairness, and review safeguards. 

Relevant to our objective is the case Metro-Goldwyn-Mayer Studios Inc. v. Grokster, Ltd., 545 U.S. 913 (2005). During this trial, the Supreme Court discussed inducement of infringement and stated: “mere knowledge of infringing potential or of actual infringing uses would not be enough here to subject a distributor to liability” [2]. The Court vacated and remanded the lower judgment based on its inducement analysis. For StudentShare, the ethical lesson is to align marketing, support, and product incentives with permitted sharing. P2P design alone does not resolve the issue, and reminders or filters do not guarantee immunity. The absence of filtering alone was not the Court’s test for inducement [2]. 

The ACM Code of Ethics supports protecting creators under Principle 1.5 and privacy under 1.6. Principle 1.2 supports preventing foreseeable harm; 1.4 supports fair treatment when enforcement is mistaken or uneven; and 2.5 supports evaluating system risks before deployment [3]. Applied here, these principles require assessing both unauthorized sharing and the harm caused by mistaken restrictions. They support the safeguards below rather than treating high removal counts as success. 

##### 1.C.1.4 OKR 1 Ethical Safeguards 

Ratings estimate foreseeable risk during early deployment. Ratings are qualitative judgments about likelihood and severity, not measured probabilities. Each cell explains its rating. The “Financial Risk” column includes cost, lost revenue, and legal expense. The “Privacy” column considers personal information while the “Conflicting Interests” column concerns competing incentives. The final column titled “Rights” involves ownership, access, and fair treatment. 

|Stakeholder|Financial Risk|Privacy Risk|Conflicting<br>Interest|Violation of<br>Rights|
|---|---|---|---|---|
|Students|Mid|High|High|High|
|Instructors|Mid|Mid|High|High|
|Campus IT and|Mid|Mid|Mid|Mid|



|Accessibility<br>Staff|||||
|---|---|---|---|---|
|Copyright|High|Low|High|High|
|Holders|||||
|StudentShare|High|Mid|High|Mid|



**Students:** Financial risks are moderate because wrongful restrictions or disputes can impose indirect costs. Shared records or file inspection can expose sensitive data, posing a high privacy risk. Conflicting interests are high between students and copyright holders since easy access to files can impose on creators’ control and fair enforcement of their work. Lastly, unauthorized copying or false bans can harm ownership and legitimate sharing, a significant violation of copyright. 

**Instructors:** Replacing leaked assessments takes time and money, placing financial risk at a moderate level. Privacy risks associated with recordings and course files that disclose personal information are also moderate since individuals can be identified through these materials. Conflicting interests are high among students and instructors when collaboration conflicts with assessment rules, and violations of rights are high since teaching materials can be redistributed without authority. 

**Campus IT and Accessibility Staff:** Introducing a new technology to campus can increase financial risks for IT and Accessibility staff as integrations, incidents, and accessible alternatives add work for these departments, potentially increasing time and money spent. Support logs could expose user activity, incurring privacy risks. Conflicting interests between these departments and StudentShare may arise as privacy and accessibility needs compete with monitoring demands. Lastly, violations of rights are moderate since poorly designed controls can exclude disabled users. 

**Copyright Holders:** For copyright holders, financial risks are high because broad unauthorized distribution may reduce sales or licensing income. Privacy risks are low since claims may expose contact information. Conflicting interests and violations of rights are high as control over distribution competes with student affordability and unauthorized copying directly threatens exclusive rights. 

**StudentShare:** Copyright violation reviews consume staff resources, and repeat violations or legal actions taken against StudentShare decisions carry a high financial risk. Complaint files and reviewer accounts require protection, a moderate privacy risk. Growth and speed targets compete with careful review, a conflict of interest between students and StudentShare. Finally, violations of rights for StudentShare are moderate since unsafe workflows or pressured decisions can undermine fair treatment. 

#### 1.C.2 – OKR 2 

##### 1.C.2.1 OKR 2 Objective and Key Result 

StudentShare’s second objective is to scale file sharing while maintaining strict capital efficiency. We will use WebRTC technology to reduce bandwidth costs by facilitating file transfers directly between users, therefore limiting use of our centralized server. During our initial pilot, at least 40% of eligible local transfers will use WebRTC peer-to-peer connections; a key result that will be used to measure the success of our objective. 

StudentShare’s target users are students at UC and CSU campuses, whose income, race, gender, ethnicity, and technological experience will vary. Moreover, students with older devices or limited internet access may experience issues with WebRTC transfers. To determine the accessibility of our technology to the broader university community, our pilot must include students using various devices, operating systems, and web browsers. 

Primary stakeholders of scaling by capital efficiency are StudentShare, students, and campus networks. Importantly, copyright law and privacy regulations influence how these stakeholders are affected by or interact with our services. StudentShare benefits from reduced server bandwidth and related costs, while students benefit from free file-sharing services that are reliable and convenient. Conversely, campus networks and IT departments have layers of security that may conflict with StudentShare’s WebRTC network. For this reason, campus networks may restrict access to our file-sharing services to protect security, performance, and copyright concerns. 

##### 1.C.2.2 OKR 2 Metric(s) with Experiment(s) 

For this OKR, we chose a 40% transfer rate to establish a reasonable and measurable starting point for future analysis. Importantly, we do not yet know how technical limitations will affect the efficiency or reliability of our P2P network. 

To measure the success or failure of this OKR, we will perform a four-week trial run for StudentShare at three UC and three CSU campuses, for a total of six locations. We will prioritize recruiting students who use different types of devices, operating systems, and browsers to test technological compatibility on our P2P network. Ideally, 50 students from each campus will contribute to our study for a total of 300 participants. During the four-week trial run, students will send and receive files using our network, with a minimum of 20 transfers each. While the trial is active, StudentShare will collect WebRTC transfer data such as local transfer eligibility, connection type, connection attempt, transfer completion, relay fallback, and transfer duration. When the trial ends, we will analyze the data collected to determine if we have met our goals. 

Our first metric will involve the direct measure of WebRTC transfer rates. To understand this rate we will look at connection type, which will tell us if a transfer used WebRTC or an alternative route. After the four-week trial, we will calculate the transfer rate using this mathematical 

formula: successful direct WebRTC transfer count ÷ total eligible local transfer attempts x 100. The OKR succeeds if the transfer rate is greater than or equal to 40%. 

Our second metric supports the first, and will be used to determine if WebRTC transfers are reliable using a success rate of 95%. We will examine connection attempt data collected from our trial to determine how frequently transfers succeed following a WebRTC connection. We will use the same formula listed above using different variables: WebRTC connection attempt (successful) ÷ total number of WebRTC initiated transfers x 100. For this metric to support our OKR, the success rate must be greater than or equal to 95%. 

##### 1.C.2.3 OKR 2 Ethical Impact(s)/Issue(s) 

Use of WebRTC may introduce ethical concerns related to privacy and copyright infringement. Because StudentShare is designed for peer-to-peer file sharing, students could use our platform to distribute textbooks and other resources protected by copyright law. 

A significant case related to P2P technology and copyright infringement is _MGM Studios, Inc. v. Grokster, Ltd._ (2005). In this case, the Supreme Court ruled that a software company “with the object of promoting its use to infringe copyright,” can be held legally responsible for copyright infringement when intention is demonstrated [2]. The ruling and context of this case are important for StudentShare because as we scale our platform and increase our use of WebRTC, we are likely to encounter greater risks associated with copyright infringement. 

WebRTC may also introduce privacy concerns since P2P connections can expose IP addresses. With this information, a user of StudentShare could misuse our network to identify, track, or harass other users. Moreover, we do not verify the identities of users accessing our file-sharing services, which means primary and secondary students as well as the general public might use our platform, increasing privacy and safety concerns. 

|Stakeholder|Financial Risk|Privacy Risk|Conflicting<br>Interest Risk|Violation of<br>Rights|
|---|---|---|---|---|
|StudentShare|High|Mid|High|High|
|Students|Low|High|Mid|High|
|University<br>Networks|Mid|Low|Mid|Mid|



**StudentShare:** P2P networking carries a high financial risk for StudentShare. Scaling decentralized file-sharing services could proportionately scale instances of copyright infringement, increasing legal costs. Privacy risks are moderate since StudentShare is not 

directly affected by issues related to IP address exposure but is responsible for ensuring users are aware of privacy concerns. Conflicting interests are high between University networks and StudentShare because campus demand for greater privacy protections could hinder StudentShare’s growth rate. Lastly, violations of rights such as copyright law, ownership rights, and privacy rights are a high risk area for StudentShare. 

**Students:** Financial risks associated with WebRTC transfers are low but not negligible for students. There could be indirect costs for students if legal or cybersecurity costs increase significantly. Privacy risks for students are high since IP address exposure can reveal information such as the location, service provider, and network associated with a student, which could be used maliciously to track or target students. Conflicting interests for students are moderate since students want convenient and fast file sharing services, but these services could become slower due to required copyright warnings and transfer restrictions. Furthermore, campus networks may limit StudentShare access to protect network security and to ensure copyright policies are upheld. Violations of student rights are high due to privacy concerns, as discussed above. 

**University Networks:** University networks could experience financial costs associated with increased traffic volume. Financial risks are moderate since easy file sharing could increase the scale of file transfers occurring on campus networks. Privacy risks are low because WebRTC transfers don’t create new privacy risks for campus networks and the level of information exposed during document transmission is limited. Conflicting interests could arise as academic institutions seek to protect network performance and avoid legal issues related to copyright law violations. Violations of rights are also moderate since campus networks could be used to transfer copyrighted material. If campus networks restrict access to StudentShare, they could also be restricting student access to academic resources. 

##### 1.C.2.4 OKR 2 Ethical Safeguards 

StudentShare will use two safeguards to reduce risks associated with WebRTC file sharing. First, we will add an AI checker, designed by StudentShare software developers and copyright professionals, to scan uploaded documents for potentially copyrighted material. If a document is flagged by our AI, it will be sent to a StudentShare team for review. Because AI can mistakenly flag file content, we will remedy this issue by providing users with an appeal process. We will also design our system to allow flagged documents to transfer at least once, with the condition that non-registered users create an account. Collecting flagged data associated with user accounts will allow us to identify repeat offenders and suspend accounts conducting unlawful activities. To measure the effectiveness of our system we will collect and analyze data associated with our AI checker, such as false positives, repeat violations, and user registration triggered by flagged content. By implementing these processes, we are designing a system that discourages copyright infringement, an important component missing from MGM Studios v. Grokster [2]. 

For our second safeguard, we will configure short-lived share codes and connection tokens to minimize risk associated with IP address and network exposure. This method does not directly 

address exposure, but minimizes risks associated with it. The National Institute of Standards and Technology suggests that session management secrets should be randomly generated, travel through protected channels, and be invalidated after expiration [4]. Limiting the lifespan of codes and connections can prevent old links from being reused to access files or reestablish unwanted connections. Professionals involved in the design of our share code and connection token lifespan will include StudentShare software developers, cybersecurity specialists, as well as university IT and network administrators. We can measure the success of our session management by using security testing and system logs to track the lifecycle of share codes and connection tokens. This safeguard will be considered successful if 100% of old links are invalidated and cannot reestablish a connection. 

#### 1.C.3 – OKR 3 

##### 1.C.3.1 OKR 3 Objective and Key Result 

Our third objective is to encourage account registration, converting 12% of guest downloaders into registered users. This presents a challenge considering account-free access is one of StudentShare's primary attractions, but registered users are important for long-term engagement and financial sustainability. Our primary goal is to increase the value of having an account rather than the inconvenience of not having one. 

StudentShare is intended to serve university populations who have diverse incomes, racial and gender identities, and technical backgrounds. Students seeking privacy or occasional file sharing may particularly value guest access, while frequent users may benefit from registration. Educational institutions benefit from accessible academic resources, and regulatory agencies have an interest in protecting users from deceptive practices. StudentShare must balance these interests while pursuing growth. 

##### 1.C.3.2 OKR 3 Metric(s) with Experiment(s) 

To evaluate registration incentives, StudentShare will recruit students from university campuses to conduct an experiment involving 900 guest download sessions, randomly divided into three groups of 300. Each group will receive an invitation after successfully downloading a file, but the contents of the invitation will be different, emphasizing different features of our platform. The first group will be our control, and will be given a generic registration invitation. The second group’s invitation will emphasize private library storage and the third group will be offered access to student groups and ongoing file sharing. The primary metric of this experiment is the percentage of eligible download sessions resulting in registration within 15 minutes. This can be expressed as: Conversion Rate = Completed Registrations / Eligible Download Sessions × 100%. Our initial target for these conversions is 12%. Temporary session identifiers would associate registrations with downloads, then be deleted after the measurement period, which will help maintain privacy for the user while allowing us to track conversions. 

During this trial, participants will also have the option to complete a survey, which will ask the following questions: 

1. Which account feature interests you most? (Private Library / Student Groups / Neither) 

2. How important is account-free sharing? (1–5, not important to extremely important) 

3. How intrusive was the registration invitation? (1–5, not intrusive to extremely intrusive) 

To conclude this experiment, we will compare conversion rates, invitation dismissals, and survey responses between groups. The initial experiment would be exploratory, with larger follow-up studies needed to establish reliable results. Voluntary survey participation could also introduce response bias. 

##### 1.C.3.3 OKR 3 Ethical Impact(s)/Issue(s) 

Pressure to meet registration targets could tempt StudentShare to compromise its commitment to accessibility through repeated prompts, misleading interface designs, or artificially restricted guest functionality. 

The Supreme Court's decision in MGM Studios, Inc. v. Grokster, Ltd. illustrates how commercial incentives can influence a technology company's conduct. Grokster and StreamCast attracted former Napster users and benefited from increased software usage. The Court observed, “The more their software is used, the more ads are sent out and the greater the advertising revenue." [2] While the case involving Grokster concerned copyright infringement rather than coercive registration, it illustrates how pursuing growth can encourage practices conflicting with broader ethical responsibilities. 

|Stakeholder|Financial Risk|Privacy Risk|Conflicting<br>Interest|Violation of<br>Rights|
|---|---|---|---|---|
|Guest Students|Low|High|High|Mid|
|Registered<br>Students|Low|Mid|Mid|Mid|
|Student Share|High|Mid|High|Mid|
|Educational<br>Institutions|Low|Mid|Mid|Low|
|Regulatory<br>Agencies|Low|Low|Low|Low|



**Guest Students:** Financial risk is low because core services are free, but privacy and conflicting-interest risks are high if StudentShare introduces invasive tracking or pressures users to register. Rights-related risk is moderate because such practices could undermine informed choice. 

**Registered Students:** Financial risk is low, while privacy, conflicting-interest, and rights-related risks are moderate because accounts contain personal information and users could be misled about registration benefits or data collection. 

**StudentShare:** Financial and conflicting-interest risks are high because aggressive conversion strategies could damage reputation or invite regulatory consequences. Privacy and rights-related risks are moderate due to the company's responsibility for user information and practices. 

**Educational institutions:** Financial and rights-related risks are low. Privacy and 

conflicting-interest risks are moderate because institutions may support sharing while opposing inappropriate collection or disclosure of student information. 

**Regulatory agencies:** Direct risks across all four categories are low because agencies are not themselves using the service. However, deceptive practices or privacy violations could require regulatory intervention. 

##### 1.C.3.4 OKR 3 Ethical Safeguards 

StudentShare should establish firm policies protecting guest access regardless of registration performance. Legitimate file transfers must remain available without accounts, subject to existing safety restrictions. Registration invitations must be optional, dismissible, and non-disruptive. The Federal Trade Commission's report *Bringing Dark Patterns to Light* identifies deceptive interfaces that undermine consumer choice [5]. Its findings support clear, non-manipulative registration design. 

StudentShare could recruit students from different educational backgrounds, along with accessibility and privacy specialists, to evaluate registration interfaces before deployment. These reviewers would help establish usability standards and identify potentially coercive practices. 

Effectiveness would be measured through conversion data, prompt dismissal rates, interface audits, and survey responses. For example, no more than 10% of survey respondents should rate invitations as highly intrusive (4 or 5). Most importantly, these standards should remain in place even if conversion targets are missed. StudentShare's long-term success depends on developing a reputation for convenient, trustworthy file sharing. Ethical design should be part of the company's growth strategy, not an obstacle to it. 

#### 1.C.4 – OKR 4 

##### 1.C.4.1 OKR 4 Objective and Key Result 

StudentShare's fourth objective is to make instant academic file sharing the fastest and most seamless tool that students can use on campus. The company aims to achieve this by minimizing unnecessary steps and making file sharing immediately accessible. When a user opens the sharing page, a unique share code and corresponding QR code are automatically generated, allowing users to connect without completing a setup process or creating an account. Each code expires after 15 minutes or when the session ends, whichever occurs first, regenerating a new code if the page remains open after 15 minutes. Measurable key results for this objective include: maintaining a sharing flow without mandatory interstitial screens, generating share codes and QR codes within 2.5 seconds of page load, and achieving a 0% failure rate for code expiration and regeneration. 

StudentShare primarily serves college and university students who regularly exchange lecture notes, assignments, presentations, and other educational materials. The platform's simple interface and account-free sharing process are especially useful for students who value convenience, have limited technical experience, or prefer not to provide personal information. 

The main stakeholders of our fourth objective are students, educators, StudentShare, academic institutions, and copyright holders. Students benefit from immediate share codes without registration. Educators can use our platform to distribute legitimate educational resources more efficiently, supporting collaboration among students. StudentShare's developers must ensure that codes generate, expire, and regenerate reliably while maintaining security and protecting users’ files. Academic institutions may benefit from improved student collaboration but may also be concerned about unauthorized distribution of academic materials. Copyright holders have an interest in preventing widespread infringement, so StudentShare must balance convenient sharing with content scanning, reporting, and appropriate safeguards. By prioritizing speed without neglecting privacy, security, and copyright responsibilities, StudentShare aims to create a positive user experience while maintaining the trust of the broader educational community. 

##### 1.C.4.2 OKR 4 Metric(s) with Experiment(s) 

First, StudentShare will conduct a usability experiment with 100 college students from different academic backgrounds and levels of technical experience. This experiment will be used to measure the learning curve of first-time users. Participants of this study will be asked to use StudentShare to complete a realistic task such as open the website, select a file, and connect with another participant using the automatically generated share code or QR code. Participants will not receive instructions or demonstrations beforehand as the goal of the experiment is to determine whether the platform is simple enough to use without any outside assistance. Researchers will record the number of participants who successfully complete the task 

independently, the time it took for each participant to complete it, and any difficulties encountered. The success target is for at least 90% of participants to complete the task without assistance. Participants will also rate the ease of use on a scale of 1 to 10, with a target average score of at least 8. If the experiment falls short of either target, researchers will review participants' difficulties and feedback to identify confusing interface elements and make improvements. The experiment will be repeated after significant interface changes to ensure that new features do not make the basic sharing process more complicated. 

Second, developers will run 1000 automated page load tests across desktop and mobile devices and record the time it took for share codes to generate. Each test will measure the time between the sharing page beginning to load and a valid share code and corresponding QR code becoming available. The researchers will record data such as the average time it took to load those codes and what percentage of those tests hit the sub 2.5 second threshold. Our goal is to have 95% of those tests score a load time of less than 2.5 seconds. 

Lastly, developers will run 1000 automated session tests that simulate codes reaching their 15-minute expiration time or becoming invalid when a session ends. Tests will verify that expired codes can no longer be used to join the session and that a new code and corresponding QR code are generated when the page remains open beyond 15 minutes. The failure rate will be calculated by dividing the number of tests with incorrect expiration or regeneration behavior by the total number of tests then multiplying by 100. The target is 0% failures across the test set. 

##### 1.C.4.3 OKR 4 Ethical Impact(s)/Issue(s) 

StudentShare values the safety of its users so in order to prevent copyright infringement and the spread of harmful content, StudentShare has incorporated an AI detection system to scan for prohibited content within files. StudentShare will flag the content and display a dismissible warning to both the sender and recipient. Flagged accounts will still be reviewed by moderators but only after the files have already been sent. Implementing an AI system to check for copyright infringement has its own ethical concerns. For instance, the scanner could miss harmful files, and users might ignore warnings because they assume the system has flagged something incorrectly, exposing them to malware or other risks. Additionally, interruptions could make it harder for students to share legitimate files. Ultimately, the ethical dilemma is deciding how much safety should be prioritized over efficiency in each situation. 

|Stakeholder|Financial Risk|Privacy Risk|Conflicting<br>Interest Risk|Violation of<br>Rights|
|---|---|---|---|---|
|StudentShare|High|Mid|Mid|Mid|
|Users (Students)|Low|Mid|Low|Low|
|Educational<br>Institutions|Low|Mid|Mid|Low|



|Copyright<br>Owners|Mid|Low|High|High|
|---|---|---|---|---|



**StudentShare:** If a significant security incident, copyright dispute, or loss of user trust lead to substantial legal expenses, lost revenue, or reputational damage, financial consequences could be severe. Privacy risks are moderate because StudentShare stores private library files in a database and handles file sharing activity. A serious data breach could expose many users' information. Conflicting interests and violations of rights are also moderate risks since StudentShare must continually balance speed and convenience against privacy, security, copyright protection, and moderation. Inadequate safeguards could contribute to copyright infringement or mishandling of user information. 

**Students:** Financial harm from malware or scams is possible, but serious losses are not expected to be routine. Sharing a file containing sensitive personal or academic information with the wrong audience could cause substantial harm to privacy. Conflict of interest is low but not negligible. Students want fast, unrestricted sharing, while StudentShare needs safeguards to protect users. Lastly, users could unknowingly distribute copyrighted materials or have their own work redistributed without permission, violating user rights associated with intellectual property. 

**Academic Institutions:** Most ordinary incidents may create limited direct costs for an institution, although a major breach or unauthorized distribution of licensed content could cause greater losses. Exposure of student records or confidential institutional documents could seriously harm affected individuals and the institution. Institutions may prioritize information security and control over educational materials, while students prioritize accessibility and convenience. Unauthorized disclosure of student information or redistribution of protected institutional content could infringe privacy or intellectual property rights. 

**Copyright Owners:** Unauthorized distribution through the public library could reduce sales or licensing revenue, especially if widely accessed materials are shared at scale. The actual impact depends on the content and reach. Copyright holders generally face limited direct privacy risk from the file-sharing system itself, although personal information included in files could create exceptions. Conflict of interest may occur as copyright holders seek to control distribution of their work, while students push for quick and inexpensive access to educational materials. Copyrighted works could be distributed without permission, particularly if moderation fails to detect infringement. This could cause serious harm to creators' legal rights and interests. 

##### 1.C.4.4 OKR 4 Ethical Safeguards 

StudentShare aims to make file sharing as fast and convenient as possible while protecting users from potentially harmful or copyrighted content. To balance these goals, StudentShare will implement a context-aware scanning system that adjusts its moderation according to the potential risk and the audience receiving the file. One-to-one sharing will prioritize efficiency by using relatively lightweight scanning and providing concise warnings when potentially 

problematic content is detected. However, files identified as containing malware will receive stronger protections because they could directly compromise users’ devices or information. In comparison, the public library will use stricter moderation because its content can reach a much larger audience. Files flagged for potential copyright violations or other policy concerns may be temporarily restricted until they have been reviewed. A team of cybersecurity experts, copyright and technology-law specialists, student representatives, and  user experience designers will help develop this safeguard. Their involvement will help ensure that the scanning system addresses genuine security and legal concerns without unnecessarily interfering with legitimate file sharing. 

StudentShare's objective is to make academic file sharing as fast and seamless as possible. However, testing the platform primarily with technically experienced users could produce misleading results because students have different levels of technical knowledge, accessibility needs, and familiarity with digital tools. A system that appears simple to its developers might still be difficult for other students to use. To address this issue, StudentShare will conduct inclusive usability testing and monitor performance across different user groups. User experience researchers, accessibility specialists, software engineers, and students from varied academic backgrounds will help design and conduct these tests. 

## 2: Cultural Policy 

### 2.A. Core Values 

At StudentShare, our goal is to create a workplace culture based on honesty, integrity, respect, inclusion, collaboration, accountability, and responsible innovation. As a company that provides academic file-sharing services, we believe our employees should follow the same ethical standards that we expect from our users. We want StudentShare to be recognized by employees, students, universities, and the public as a trustworthy company that supports academic success while protecting privacy, intellectual property, and academic integrity. 

Honesty and integrity are essential to our company culture. Employees should communicate truthfully, acknowledge mistakes, and make decisions that protect users rather than simply increase company profits. For example, if a developer discovers a privacy vulnerability or a problem with our copyright detection system, they should feel comfortable reporting it without fear of punishment. Transparency allows us to identify problems early and maintain public trust. 

Respect and inclusion are equally important. StudentShare should provide equal opportunities to employees regardless of their backgrounds, identities, disabilities, or personal circumstances. We want employees to feel respected, valued, and comfortable sharing their opinions. Different perspectives can help us design accessible technology for students with different financial situations, language abilities, and technical experiences. 

Collaboration and accountability will guide how our teams work together. Developers, designers, cybersecurity specialists, and customer support employees should communicate openly and share responsibility for maintaining a safe platform. We also value responsible innovation, meaning that new features should improve the student experience without compromising security, privacy, or academic integrity. 

### 2.B. Motivation 

#### What do we love? 

We want to create a supportive, welcoming, and motivating workplace where employees enjoy their responsibilities and feel that their contributions matter. We value teamwork, creativity, professional development, and opportunities to learn new skills. Employees should feel encouraged to suggest improvements, ask questions, and participate in decisions that affect their work. 

We also value a healthy work-life balance. StudentShare should support reasonable workloads, flexible working arrangements when possible, and respectful communication between managers and employees. We believe employees who feel supported are more likely to produce thoughtful, reliable technology. 

One of our greatest motivations is knowing that our work can positively affect students. By helping students share legitimate academic resources conveniently and responsibly, we can support collaboration and educational success. 

#### What do we fear? 

We want to avoid a workplace characterized by discrimination, harassment, dishonesty, excessive pressure, or poor communication. Employees should never feel that they must hide problems, ignore ethical concerns, or sacrifice their well-being to meet company goals. 

We are particularly concerned about business decisions that prioritize growth or profits over student safety. For example, pressuring developers to release a feature despite known privacy risks or ignoring copyright complaints to increase user engagement would contradict our values. 

To prevent these problems, StudentShare should encourage open communication, provide confidential ways to report workplace concerns, and hold managers and employees accountable for their actions. Our desired culture is one where people feel safe speaking up and where ethical responsibilities remain important even when the company faces financial or competitive pressure. 

### 2.C. Summary 

###### **Collaborate Honestly, Innovate Responsibly, Respect Everyone.** 

# 3: Ethics Policy 

StudentShare’s Ethics Policy establishes the principles that will guide the company’s technical, operational, and business decisions. The company will pursue growth and financial sustainability without compromising its commitment to educational collaboration and the well-being of its users. 

### 3.A. Core Items 

#### 1. User Privacy and Data Security 

StudentShare will collect only the information necessary to provide, maintain, and secure its services. Private libraries will be protected through encryption and appropriate access controls. Users will be informed of how their data is collected and used and will be able to delete their accounts and associated data, subject to disclosed retention requirements. StudentShare will not sell personal information. 

User trust is essential to a platform that encourages students to store their educational materials. New features will therefore be evaluated for unnecessary data collection and security risks. This policy reflects principles 1.6 and 2.9 of the ACM Code of Ethics [3]. 

#### 2. User Autonomy and Ethical Growth 

StudentShare will pursue growth by improving its services rather than manipulating users through deceptive design practices, commonly known as dark patterns [5]. Registration prompts will be optional, easily dismissed, and non-disruptive. Anonymous functionality will not be intentionally degraded to encourage registration. 

Experiments measuring registration conversion will use temporary session identifiers that will be deleted following data collection, with aggregate results retained. Experiments that increase registration but significantly undermine the user experience will not be adopted. 

#### 3. Intellectual Property and Academic Integrity 

StudentShare will respect intellectual property rights while supporting legitimate educational collaboration, consistent with principle 1.5 of the ACM Code of Ethics [3]. Widespread infringement or academic misconduct could undermine the company’s educational purpose and its relationship with academic institutions. 

The company will provide mechanisms for reporting copyright infringement, unauthorized distribution of examinations, and the exchange of materials intended to facilitate cheating. Content policies will distinguish between misconduct and legitimate sharing, including openly licensed materials, original student work, and materials protected under fair use. 

#### 4. Fair Moderation and Moderator Welfare 

StudentShare will balance the prevention of misuse with the protection of legitimate educational sharing. Users will receive explanations for content removal and account restrictions and will have access to an appeals process. Automated moderation tools will not independently determine the outcome of disputed cases. 

Employees and contractors responsible for moderation will receive appropriate training, fair compensation, reasonable workloads, and support. Decisions concerning moderation staffing and automation will consider worker well-being alongside operational efficiency. 

#### 5. Equitable Access and Accessibility 

StudentShare will reduce barriers to educational collaboration by keeping basic file-sharing functionality free and available without registration. Restrictions addressing documented misuse will be narrowly tailored, regularly reviewed, and never used to encourage registration. 

Product development will account for students with disabilities, older devices, and limited internet connections. The company will incorporate accessibility testing into development using the Web Content Accessibility Guidelines (WCAG) 2.2 [6]. Pricing and product decisions will consider their potential to exclude students from educational opportunities. 

#### 6. Accountability and Ethical Oversight 

StudentShare will provide users and employees with mechanisms for reporting ethical concerns and security vulnerabilities. Employees reporting concerns in good faith will be protected from retaliation. 

The Ethics Board will meet quarterly and have the authority to require modifications to or suspend features and experiments presenting significant unresolved ethical concerns. All board members will share responsibility for ethical oversight and reviewing an annual transparency report documenting moderation decisions, appeals, and significant ethical issues without compromising user privacy. 

### 3.B. Board 

Dr. Lorrie Faith Cranor 

Dr. Cranor is a professor at Carnegie Mellon University, director of its CyLab Security and Privacy Institute, and former Chief Technologist at the Federal Trade Commission. Her research focuses on online privacy, usable security, and privacy engineering [7]. 

She was selected to oversee StudentShare’s privacy, security, and user autonomy policies. Her expertise would help the company develop understandable privacy protections and evaluate the ethical implications of data collection and registration experiments. 

#### Dr. Corynne McSherry 

Dr. McSherry is the Legal Director of the Electronic Frontier Foundation, where her work addresses intellectual property, open access, and digital rights. She is also the author of _Who Owns Academic Work?_ [8]. 

She was selected to oversee StudentShare’s intellectual property, academic integrity, and moderation policies. Her expertise would help the company balance the rights of content creators with legitimate educational sharing while developing fair content removal and appeals procedures. 

#### Dr. Cable Green 

Dr. Green is the former Director of Open Education at Creative Commons. He holds a doctorate in educational psychology and has more than 25 years of experience in digital learning and open education [9]. 

He was selected to oversee StudentShare’s equitable access and accessibility policies. His expertise would help the company evaluate whether its technology and business model reduce barriers to education and encourage the responsible distribution of openly licensed educational materials. 

## 5: References 

[1] U.S. Copyright Office. n.d. What Is Copyright? Retrieved October 22, 2026 from https://www.copyright.gov/what-is-copyright/ 

[2] Supreme Court of the United States. 2005. Metro-Goldwyn-Mayer Studios Inc. v. Grokster, Ltd., 545 U.S. 913 (2005). Retrieved October 22, 2026 from https://www.law.cornell.edu/supremecourt/text/04-480 

[3] Association for Computing Machinery. 2018. ACM Code of Ethics and Professional Conduct. Retrieved October 22, 2026 from 

https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-booklet.pdf 

[4] National Institute of Standards and Technology. 2025. Digital Identity Guidelines: Authentication and Authenticator Management. NIST Special Publication 800-63B-4. Retrieved October 25, 2026 from https://pages.nist.gov/800-63-4/sp800-63b/session/ 

[5] Federal Trade Commission. 2022. Bringing Dark Patterns to Light. Bureau of Consumer Protection, Washington, DC. Retrieved October 25, 2026 from https://www.ftc.gov/reports/bringing-dark-patterns-light 

[6] World Wide Web Consortium. 2023. Web Content Accessibility Guidelines (WCAG) 2.2. W3C Recommendation. Retrieved October 25, 2026 from https://www.w3.org/TR/WCAG22/ 

[7] Lorrie Faith Cranor. n.d. Lorrie Cranor. Carnegie Mellon University. Retrieved November 27, 2026 from https://www.ece.cmu.edu/directory/bios/cranor-lorrie.html 

[8] Corynne McSherry. 2001. Who Owns Academic Work? Battling for Control of Intellectual Property. Harvard University Press, Cambridge, MA. 

[9] Cable Green. n.d. Cable Green. Creative Commons. Retrieved November 27, 2026 from https://creativecommons.org/person/cable-green/ 

