# Aloha Tech Ventures — conversation record

User and assistant exchanges in chronological order. Attachment filenames are preserved in the repository. Screenshot descriptions below are transcribed from the images in chat.

## Cloud setup

**User:** Use $cloud-environment-onboarding:setup to set up this cloud environment

Repository selected: srinivasareddygali/Aloha-techvenchers, main.

**Assistant:** The cloud environment is running, and Git can reach srinivasareddygali/Aloha-techvenchers. The remote returned no branches or tags, and the local checkout has no commits or project files. The requested main branch is therefore unavailable.

There was nothing to install, start, or test, so I left the configuration draft unchanged. Once an initial commit is pushed to main, onboarding can continue.

## Interview and technical assessment

**User:** I have given an interview to this company today. After that interview they sent a mail. In that mail they mentioned this one. Ask me if you want anything and let me know if you have any questions

Attachment: R_and_D_Technical_Assessment_Case_Study_Gali.pdf

**Assistant:** The attachment is an R&D Chemist take-home assessment from Aloha Tech Ventures. They’re asking for a 3–4 slide PDF named Fullname.pdf, due Monday, December 7, 2026, before 5:00 p.m. IST.

The slides need to propose a graphene-based conductive ink for screen printing on fabric. They should give a formulation with target weight percentages, explain how you’d prevent mesh clogging and sedimentation while preserving adhesion and conductivity, and describe how you’d test the cured print for electrical performance, flexibility, and wash durability. The brief emphasizes practical lab procedures, safety controls, troubleshooting, and citations.

I have three questions before preparing anything:

1. Would you like me to draft the slides and create the PDF, or help you develop and review your own answer?
2. Did the email or interview specify a fabric, equipment, performance targets, or submission instructions beyond the attachment? You can paste the relevant excerpt here.
3. If you want me to create the PDF, what exact full name should I use for the filename?

**User:** I have provided you my resume and company job notification and the mail ID which I have sent to the company, which I received from the company and the PPT which I prepared for the interview. But in the interview they didn't ask PPT. Ask me if you have any questions

Attachments: résumé and interview PPTX. Two inline images accompanied this message.

**Screenshot description — invitation email.** Careers, 7:00 PM, addressed to Gali Srinivasulu Reddy. The recruitment team asked for availability on Friday 4/12/26. Timeslot 1: 9:30am to 10:00am. Timeslot 2: 12:30pm to 1:00pm. Interview focus: past projects, graphene and other nanomaterial synthesis, conductive ink development. PPT slides allowed if needed. Test internet, camera, and audio ahead of time. Reply to confirm availability to receive the meeting link and share questions or concerns. Signed Sasikala, Recruitment Team, Aloha Tech Ventures, Coimbatore.

**Screenshot description — job notification.** Sasikala S, LinkedIn. “We are Hiring – Full-Time and Internships!” Aloha Tech Ventures, Coimbatore, developing graphene prototypes and expanding its formulation pipeline. Full-time R&D Chemist – Nanotechnology: M.Sc. / M.Tech in Chemistry, Nanotechnology, Polymers, or Materials Science. Hands-on wet-lab formulation experience in nanomaterial synthesis, dispersions, and functional conductive inks. R&D Lab Interns / Trainees (3–6 Months): chemistry or nanotech students / fresh graduates interested in taking 2D materials from synthesis to prototype devices. Coimbatore, Tamil Nadu (On-site). Send résumé to careers@alohatechventures.com with subject “Application: [Position] - [Your Full Name].” Post asks readers to tag/share. Hashtags: #CoimbatoreJobs #Hiring #Graphene #Nanotechnology #MaterialsScience #ChemistryJobs #DeepTechStartup #FunctionalInks #RDJobs.

**Assistant:** I reviewed your résumé, interview deck, the job posting, and the interview invitation. The invitation made the PPT optional, and the take-home assessment calls for a separate 3–4 slide PDF. I have your full name for the filename, Gali Srinivasulu Reddy.pdf.

Your M.Tech work with rGO–silver nanoparticle dispersions and electrode coatings gives you relevant experience to draw on. For the case study, I’d present the textile ink as a proposed formulation and validation plan, keeping your measured electrode results tied to the project where you obtained them.

Two questions before we proceed:

1. Would you like me to create the submission-ready PDF, or would you prefer to develop the technical answer together first?
2. Could you share the relevant text from the post-interview email that accompanied the case study? The screenshot shows the interview invitation. I’d also like to know if the interviewers mentioned a specific fabric, available equipment, or a conductivity or wash-durability target. If they gave no extra requirements, the case study is enough to proceed.

**User:** didn't mention anything in the post interview email except What PDF I provide you, the same thing they mentioned in the email. Nothing extra. Ask me if you have any questions

**Assistant:** That clears it up. The case study PDF contains all the company’s requirements, and I have your full name for the submission. I have no further questions about the brief.

Would you like me to prepare the four-slide PDF for you to review, or would you prefer to work through the formulation together first so you can explain each choice if the interviewers follow up?

**User:** work through the formulation together first

**Assistant:** Let’s start with the choice that affects almost everything else: how much binder to use for a given amount of graphene. I’ll assume we’re screen printing onto prewashed, plain-weave cotton for our first trial. The company left the fabric open, so we can choose one and explain our reasoning.

Your M.Tech work gives us a starting point. You used sonication to disperse rGO and deposited a film on ITO glass. On cotton, the ink faces two additional demands. It has to pass through a screen and hold its printed shape, and the conductive path has to survive as the yarns bend and move during washing.

Here’s a proposed 100 g trial batch. Each gram is also 1 wt% of the wet ink. These are starting quantities we would test in the lab.

| Ingredient | Amount | Why I’d choose it |
|---|---:|---|
| Graphene nanoplatelets | 10.0 g | Overlapping platelets form the main conductive paths as the print dries. |
| Conductive carbon black | 2.0 g | Smaller aggregates can bridge gaps between platelets. |
| Flexible waterborne polyurethane dispersion, 40% polymer solids | 25.0 g | Supplies 10 g of dry polymer to hold the carbon on the yarns as the fabric bends. |
| Deionized water | 57.0 g | Adjusts the solids concentration and flow through the screen. |
| Propylene glycol | 5.0 g | Slows drying on the mesh during pauses between prints. |
| Carbon-compatible polymeric dispersant, active basis | 0.7 g | Helps wet the carbon and limits agglomeration. |
| Hydroxyethyl cellulose, dry basis | 0.3 g | Builds viscosity at rest to slow settling and limit spreading after printing. |
| Total | 100.0 g | |

The detail I’d want you to be able to explain in an interview is why 25 g of binder dispersion counts as only 10 g of binder after drying. The dispersion is 40% polymer solids. That gives us 12 g of conductive filler for 10 g of dry binder, a 1.2:1 filler-to-binder mass ratio. More binder may improve adhesion and wash durability, but it can also separate neighboring carbon particles and raise resistance. That trade-off is the reason to run a trial.

Let’s make the first troubleshooting decision together. Suppose the printed line conducts well after curing. After one wash, black material rubs off onto a white cloth and the line resistance rises sharply. For the next batch, would you increase the graphene, increase the polyurethane binder, or increase the dispersant? Which observation led you to that choice?

## Literature discussion

**User:** make a deep resasrch in the literature And if you if you found anything related to this, bring here. Ask me if you have any questions

**Assistant:** The literature gives us a reason to keep the graphene–carbon black blend in the first trial and to test the polyurethane level. It also points to a variable we had overlooked: how much conductive material stays on the surface of the cotton after printing. Two inks with the same composition can give different resistance if one penetrates farther into the yarns.

I could identify three relevant primary papers. The publisher-index search was blocked in this session, so this is a focused literature review. I’ve kept the findings qualitative where I couldn’t verify the experimental tables. The 100 g formulation we discussed is a proposed experiment. The exact percentages and wash performance still need validation.

### What the papers contribute

| Primary study | What the researchers investigated | What we can use for the Aloha case study |
|---|---|---|
| Karim et al., “Scalable Production of Graphene-Based Wearable E-Textiles,” ACS Nano (2017) | The authors applied an aqueous graphene-based dispersion to cotton using a scalable pad–dry process and evaluated the resulting conductive textile. | This supports choosing cotton and a water-based process. Padding distributes material through fabric differently from printing a narrow line. For our print, measure dry coating add-on and inspect the front and back for penetration before interpreting resistance. https://doi.org/10.1021/acsnano.7b05921 |
| Phillips et al., “The effect of graphite and carbon black ratios on conductive ink performance,” Journal of Materials Science (2017) | The authors varied the proportions of graphite and carbon black in screen-printing inks and examined the relationship between composition, print behaviour, and electrical performance. | This is the strongest rationale for testing a mixed carbon filler. Plate-like particles can carry current over a distance, while smaller carbon-black aggregates can provide contacts between them. Carbon black also changes the ink’s flow. Their study used graphite, so our proposed 10 g graphene nanoplatelets + 2 g carbon black ratio remains an experimental choice. https://doi.org/10.1007/s10853-017-1114-6 |
| Carey et al., “Fully inkjet-printed two-dimensional material field-effect heterojunctions for wearable and textile electronics,” Nature Communications (2017) | The authors printed electronic devices on textiles and addressed the rough, porous fabric surface using a planarization layer. Their process used inkjet printing. | This shows why the fabric surface itself belongs in troubleshooting. If an otherwise conductive ink gives broken lines on cotton, inspect gaps at yarn crossings and ink penetration before changing filler loading. A print on a smooth reference substrate helps diagnose the cause. https://doi.org/10.1038/s41467-017-00708-6 |

### How I’d change our first experiment

The earlier proposal combined 12 g total conductive filler with 10 g dry polyurethane in a 100 g wet batch. That gives a dry filler-to-binder ratio of 1.2:1. The literature gives us a stronger case if we can explain how we would decide whether the blend earns its place.

I’d start with two prints on the same prewashed plain-weave cotton:

| Per 100 g wet ink | A · Graphene control | B · Proposed blend |
|---|---:|---:|
| Graphene nanoplatelets | 12 g | 10 g |
| Conductive carbon black | 0 g | 2 g |
| Polyurethane dispersion at 40% solids | 25 g | 25 g |
| Dry polyurethane supplied | 10 g | 10 g |

Use the same remaining ingredients, mixing sequence, screen, print passes, fabric lot, and supplier-recommended cure. Print at least three replicate strips per condition. Record the mass of each conditioned swatch before and after coating, and inspect line width and continuity. Equal filler in the mixing cup does not guarantee equal filler on the fabric because carbon black can change how much paste passes through the mesh.

Three observations would guide the next decision:

1. Does the blend improve initial conduction? Measure resistance over a fixed track length and width after curing and conditioning. Use four-terminal contacts if available. If B has lower resistance at comparable coating add-on and line width, that supports retaining carbon black. If B deposits a substantially heavier film, repeat at comparable add-on before attributing the improvement to particle contacts.
2. Does it survive washing? Measure the same strips before washing and after drying and conditioning following 1, 5, and 10 cycles. Record the wash procedure, detergent, temperature, and drying method. Report initial resistance R₀, the ratio Rₙ/R₀, and any open circuits. These cycle counts are proposed development checkpoints. ISO 6330 provides a framework for specifying a reproducible domestic washing and drying procedure. https://www.iso.org/standard/75934.html
3. What actually failed? If resistance rises and black material transfers to a white cloth, inspect for coating loss and verify that the fabric reached the binder supplier’s cure temperature for the required time. If cure is adequate, test a higher binder level. If the coating stays attached but cracks at yarn crossings during bending, investigate flexibility and film thickness. Those observations lead to different formulation changes.

For the interview question about black material rubbing off after washing: I’d answer, “My first suspicion would be loss of the conductive coating. I’d check the actual cure and inspect the washed print. If the cure was adequate, I’d increase dry polyurethane in a controlled trial, then measure both initial resistance and resistance retention after washing.” That explains why adding more graphene would be premature and how you would judge whether the binder change helped.

One detail matters for the formulation slide: “polymeric dispersant” is still too vague for the company’s request for a proposed chemical agent. The same applies to a generic polyurethane if we want to specify a defensible cure schedule. The next formulation decision is to select an aqueous carbon dispersant and a textile-grade polyurethane dispersion with documented solids content and curing conditions. That would let us turn the draft percentages into a batch someone could actually weigh and print.

## Draft research paper

**User:** Once go through this paper also

Attachment: draft Paper (1).docx

**Assistant:** I read the draft, Development of non-enzymatic glucose sensor using direct ink writing method. Its strongest contribution to the Aloha assessment is how to test whether an ink will print well. It also gives us a way to compare conductive fillers while holding their total loading constant. [Uploaded draft, Tables 1–3 and Figure 5](<draft Paper (1).docx>)

| What the draft reports | How I’d apply it to our textile ink |
|---|---|
| Three filler combinations. The authors compare 3.066 g of single-walled carbon nanotubes, 3.066 g of graphene, and a blend containing 1.533 g of each. All three inks also contain copper oxide, copper, and PVDF binder. | Use the same experimental design for our first comparison. Print one ink with 12 g graphene and another with 10 g graphene + 2 g carbon black per 100 g wet ink. Hold the dry polyurethane content constant and measure how much coating each print deposits. The draft uses nanotubes, so our carbon-black blend still needs its own test. |
| Viscosity changes with shear. For the CuO/CNT ink, Figure 5’s discussion reports approximately 200 Pa·s at 1 s⁻¹ and 20 Pa·s at 100 s⁻¹. That tenfold decrease explains why a paste can hold its shape at rest and flow under pressure. | For screen printing, there’s a second question: how quickly does the ink recover once the squeegee passes? Run a low–high–low shear test, record viscosity recovery after 10 and 60 seconds, and compare it with the width and edge definition of a printed line. This gives us a practical way to tune the thickener. |
| The electrode receives a high-temperature treatment. The draft describes printing on a copper-film support and heating in stages up to 280 °C for one hour, partly to remove binder. Its performance tests concern glucose sensing and charge transfer at an electrode–electrolyte interface. | On cotton, the polyurethane needs to stay in the coating to anchor the conductive particles during bending and washing. Select the cure from the textile binder’s technical data sheet. Measure resistance along a dry printed strip before and after bending and laundering. Those measurements answer the company’s durability question directly. |

One correction matters if we quote the draft. The component masses in Table 3 add to 23.111 g, while its total row says 23.271 g. The methods also specify a 1.2 mm nozzle, while the abstract and rheology discussion refer to 0.2 mm. I’d use the reported shear-thinning trend as background and avoid adopting either nozzle size or the quoted viscosity as a screen-printing specification.

What this changes in our formulation: I’d keep the graphene–carbon black–polyurethane recipe as a candidate and add a print–pause–restart test. Print a line, leave the screen flooded for a fixed pause, then print the same line again. Gaps appearing chiefly after the pause would point us toward drying on the mesh and justify testing the propylene glycol level. Lines that print continuously but widen on the cotton would direct us toward viscosity recovery and fabric wetting. That distinction gives you a concrete answer when the interviewer asks, “The print looks poor. Which ingredient would you change first, and why?”

One question about attribution: Did you personally work on the draft’s ink preparation, rheology, printing, or electrochemical testing, or did you receive it as a reference? That determines which parts you can describe as hands-on experience.

**User:** electrochemical testing,

**Assistant:** Your hands-on contribution to the direct ink writing study was electrochemical testing. If it comes up in the interview, you can say, “I contributed to the electrochemical testing of printed glucose-sensor electrodes. The study compared electrodes containing graphene, carbon nanotubes, and a blend of both.”

For Aloha’s textile case study, the connection is choosing a measurement that answers the performance question. In the sensor study, charge-transfer resistance describes how readily charge crosses the electrode–electrolyte interface. For a textile conductor, the practical question is whether current can still travel along the printed line after the fabric bends or goes through the wash. I’d propose measuring each dry strip over a fixed length before and after washing, then reporting both its initial resistance and the percentage change. A strip can retain nearly all its conductivity through washing and still have too much resistance for its intended use.

## Questions about conductive inks and smart shirts

**User:** conductive ink formulation, and analytical characterization.
Explain this line briefly

**Assistant:** Conductive ink formulation means choosing the ingredients and their amounts so the ink prints well, sticks to the fabric, and carries electricity. For example, graphene provides the conductive path, while a binder helps the graphene stay on the fibres during washing.

Analytical characterization means measuring how the ink and the printed coating perform. For example, you can measure the ink’s viscosity to assess printability and the printed line’s electrical resistance before and after washing to see how well it retains conductivity.

In your case study, the company is asking two questions: What would you put in the ink, and how would you test whether it works?

**User:** Stretchable conductive inks allow electronic circuits, sensors, and heaters to be printed onto fabrics and elastic films that bend, twist, and stretch with the body. Unlike conventional conductors that crack when deformed, stretchable inks are engineered to retain electrical performance through repeated mechanical strain, making them central to applications including garments, virtual and augmented reality, automotive eg seat heaters, e-textiles fitness and sports, defence and skin-contact medical devices.
How this is useful in real-time applications?

**Assistant:** Stretchable conductive ink lets the fabric itself carry power or a signal while a person moves. For example, you could print a conductive line across the elbow of a sports sleeve. As the athlete bends their arm, the sleeve stretches and the line’s resistance changes. After calibration, a small electronic reader can use that change to estimate elbow angle and count repetitions in real time.

The ink can serve different roles depending on the application:

| Application | What the printed ink does |
|---|---|
| Smart shirt for ECG monitoring | Flexible printed tracks carry the heart’s electrical signal from skin-contact electrodes to a recorder as the shirt moves. |
| Heated car seat or jacket | Current flowing through a printed resistive pattern produces heat across the fabric. The pattern needs to heat evenly as the material flexes. |
| VR glove | Printed strain sensors on the fingers change resistance as the fingers bend. The controller uses those changes to update the virtual hand. |

For your Aloha case study, the intended use determines what you test. For a track carrying an ECG signal, you want resistance to stay stable during movement and after washing. For an elbow sensor, you want resistance to change predictably with bending and return close to its starting value when the arm straightens.

**User:** Flexible printed tracks carry the heart’s electrical signal from skin-contact electrodes to a recorder as the shirt moves.
I didn't get this. Can you explain in brief

**Assistant:** Think of a printed track as a soft wire drawn on the shirt with conductive ink. A small patch called an electrode touches your skin and picks up a tiny electrical signal from each heartbeat. The printed track carries that signal to a recording device. Because the track bends with the shirt, you can move while your heartbeat is recorded.

**User:** Still I didn't get it.

**Assistant:** Imagine a shirt with a small patch touching your chest and a recorder in the pocket. Each heartbeat creates a tiny electrical signal that the patch can pick up.

How does the signal get from your chest to the pocket? Through a line of special ink printed on the shirt. The ink line works like a wire. That’s what “printed track” means.

Chest patch → ink line → pocket recorder

**User:** Initially, you said a small patch called an electrode touches your skin. Is that electrode on part of the shirt or an extra small patch? What it is exactly?

**Assistant:** In the smart-shirt example, the electrode is part of the shirt. Imagine a small square of conductive fabric sewn onto the inside, over your chest. When you put on the snug shirt, that square rests against your bare skin and picks up the tiny electrical signal from your heartbeat. That square is the electrode.

The printed track is the thin ink line that runs from the square to the recorder. A separate sticky electrode, like the kind used for a hospital ECG, is another design.

## GitHub archive request

**User:** @GitHub Yeah, all these files in GitHub

**Assistant:** I found four files for srinivasareddygali/Aloha-techvenchers: your résumé, Aloha’s case study, your interview presentation, and the draft research paper. The two screenshots are visible in the chat but unavailable as uploadable files.

I haven’t uploaded anything yet. Your résumé includes personal contact details, and I couldn’t verify the repository’s visibility. Should I upload all four documents only if I can confirm the repository is private, or is a public upload also okay?

**User:** یار  the context also and every paragraph and every detail

**Assistant:** I understand you want GitHub to include the four original documents and a transcript of our conversation, preserving each question and answer in order, paragraph by paragraph, including the formulation tables, calculations, literature links, corrections, and your clarification about electrochemical testing. I’ll use the original wording wherever it’s available and label any descriptions of screenshots.

One question remains before uploading: Should I upload these materials only to a verified private repository, or do you also authorize a public upload? The files include your contact details and the draft research paper.

**User:** private repository
