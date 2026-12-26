# AIGP Sample Questions with Answers

20 worked practice questions for the **IAPP Artificial Intelligence Governance Professional (AIGP)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AIGP practice questions](https://www.savemycert.com/practice/iapp-artificial-intelligence-governance-professional/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide) on SaveMyCert.

## Question 1

*Understanding the foundations of AI governance*

**A vendor's model finds defects in X-ray images of welds with high accuracy but can perform no other task. How is this system BEST classified?** Choose one.

- **a.** Artificial superintelligence
- **b.** Narrow artificial intelligence
- **c.** Agentic artificial intelligence
- **d.** Artificial general intelligence

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Superintelligence is a hypothetical capability beyond humans across domains, not high accuracy on one task.
- **b** ✅ Narrow (weak) AI performs a specific task or a small set of related tasks, however well it does them.
- **c** ❌ Agentic AI plans and takes actions through tools toward a goal; this model only classifies images.
- **d** ❌ General intelligence would handle a broad range of tasks at a human level; this system does one task.

**The concept.** Narrow AI performs specific tasks; artificial general intelligence and superintelligence describe broad capability across domains.

**Why this is correct.** Accuracy does not change the classification: a system that excels at one task and can do nothing else is narrow AI. General intelligence and superintelligence describe breadth of capability, and agentic AI describes a system that acts toward goals, none of which fits a single-purpose image classifier.

**How to reason it out**

1. Note the scope of the system: one task only.
2. Recall that narrow AI is defined by task scope, not by performance level.
3. Rule out the broad-capability and goal-acting categories.

> **Exam tip:** Narrow AI is about scope, not skill: superhuman at one task is still narrow.

</details>

📖 Learn this topic: [AIGP: What AI Is, Its Risks and Harms, and Responsible AI Principles (BoK I.A)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-what-is-ai-risks-harms-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 2

*Understanding the foundations of AI governance*

**Under the OECD definition of an AI system, which capability separates an AI system from conventional software that executes rules written by its programmers?** Choose one.

- **a.** It produces outputs that influence its environment
- **b.** It operates without a person reviewing each output
- **c.** It processes large volumes of personal data
- **d.** It infers from its inputs how to generate outputs

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Conventional software also produces outputs that affect physical or virtual environments, so this does not separate the two.
- **b** ❌ Plenty of conventional software runs unattended; the OECD definition also says autonomy varies by system.
- **c** ❌ Data volume and personal data are not part of the definition; many AI systems use no personal data.
- **d** ✅ Inference is the defining element: the system works out how to produce outputs rather than following logic fully specified by people.

**The concept.** The OECD defines an AI system as a machine-based system that, for explicit or implicit objectives, infers from the input it receives how to generate outputs such as predictions, content, recommendations or decisions.

**Why this is correct.** The element that conventional, programmer-specified software lacks is inference: an AI system derives how to map inputs to outputs. Influencing an environment and running without review are true of ordinary software too, and personal data is not part of the definition at all.

**How to reason it out**

1. Recall the elements of the OECD definition.
2. Ask which element conventional rule-following software does not share.
3. Select inference from input to output.

> **Exam tip:** In the OECD definition, the word that marks AI is 'infers'.

</details>

📖 Learn this topic: [AIGP: What AI Is, Its Risks and Harms, and Responsible AI Principles (BoK I.A)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-what-is-ai-risks-harms-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 3

*Understanding the foundations of AI governance*

**A governance team is writing an inventory rule, based on the OECD definition, that lists the elements a tool needs to have before it counts as an AI system. Which proposed element would wrongly leave out tools that the OECD definition covers?** Choose one.

- **a.** It keeps adapting or learning after deployment
- **b.** It pursues objectives that are explicit or implicit
- **c.** It generates outputs such as predictions or decisions
- **d.** It infers from its input how to generate outputs

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The definition says systems vary in their adaptiveness after deployment, so a model frozen at release is still an AI system.
- **b** ❌ This is part of the definition: objectives may be stated or implicit, so requiring one of the two excludes nothing.
- **c** ❌ Generating outputs such as predictions, content, recommendations or decisions is part of the definition.
- **d** ❌ Inference is the core element of the definition, so requiring it is correct.

**The concept.** The OECD definition (updated 2023) adds that AI systems vary in their levels of autonomy and adaptiveness after deployment; neither is a precondition.

**Why this is correct.** Most production models are frozen when released and do not learn afterwards, yet they still infer outputs from inputs for an objective, so they are AI systems. Making post-deployment adaptiveness a requirement would drop them from the inventory. The other three elements are all part of the definition itself.

**How to reason it out**

1. List the required elements: machine-based, objectives, inference from input, outputs that can influence environments.
2. Recall the qualifier: autonomy and adaptiveness vary between systems.
3. Find the proposed element that turns a varying feature into a requirement.

> **Exam tip:** Adaptiveness and autonomy vary between AI systems; inference is what every AI system has.

</details>

📖 Learn this topic: [AIGP: What AI Is, Its Risks and Harms, and Responsible AI Principles (BoK I.A)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-what-is-ai-risks-harms-responsible-ai-principles/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 4

*Understanding the foundations of AI governance*

**In an AI governance program, who should be accountable for how a specific AI system is used in the business?** Choose one.

- **a.** The internal audit function
- **b.** The data scientist who trained it
- **c.** The business owner of the use case
- **d.** The vendor that supplied the model

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Internal audit gives independent assurance. Owning a system it must later audit would destroy that independence.
- **b** ❌ Data scientists are responsible for building and testing the model, but they do not own the business decision to use it or its consequences.
- **c** ✅ The business owner decides to use the system for a purpose and owns the outcomes of that use, so accountability sits with them.
- **d** ❌ A vendor carries its own obligations, but an organization cannot hand accountability for its own use of a system to a supplier.

**The concept.** Accountability for an AI system's use rests with a named business (system) owner, separate from the people who build it and the people who audit it.

**Why this is correct.** Governance frameworks separate who builds a system (responsible), who answers for its use (accountable) and who checks it (assurance). The business owner chose the use case, controls how it is used and benefits from it, so they are accountable. Builders, vendors and auditors each have defined roles, but none of them can carry the organization's accountability for the decision to use the system.

**How to reason it out**

1. Ask who made the decision to use the system for this purpose.
2. Separate building (responsible) from answering for outcomes (accountable).
3. Rule out functions whose role depends on independence, such as internal audit.
4. Name one accountable owner per AI system.

> **Exam tip:** Builders are responsible, the business owner is accountable, and audit stays independent.

</details>

📖 Learn this topic: [AIGP AI Governance Roles, Operating Models and Value-Chain Roles (I.B)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-governance-roles-and-responsibilities/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 5

*Understanding the foundations of AI governance*

**Which policy design gives an organisation oversight and accountability across the whole AI life cycle?** Choose one.

- **a.** A model validation standard applied during training and testing
- **b.** Stage-by-stage controls with a named owner from intake to retirement
- **c.** A single go-live approval gate signed off by the enterprise risk committee
- **d.** An annual audit of the AI systems already running in production

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Validation covers one technical stage. It says nothing about use case approval, deployment, monitoring or incident handling.
- **b** ✅ Oversight across the life cycle needs controls at each stage (use case assessment, data, development, testing, deployment, monitoring, incidents) and someone accountable for each.
- **c** ❌ One gate covers one moment. Nothing governs the use case decision before it or the monitoring, changes and incidents after it.
- **d** ❌ An audit looks back at deployed systems once a year; it gives no control over design, data or deployment decisions as they are made.

**The concept.** AI governance policies must reach every life cycle stage, from use case assessment through monitoring and incident management.

**Why this is correct.** The IAPP AIGP Body of Knowledge lists the stages a policy set should cover: use case assessment, risk management, ethics by design, data acquisition and use, development, training and testing, deployment and monitoring, documentation and reporting, and incident management. A control at only one point, such as a go-live gate, an annual audit or a validation standard, leaves the other stages without oversight or an accountable owner.

**How to reason it out**

1. Note the requirement: oversight and accountability across all stages.
2. Check each option for how many stages it reaches.
3. Reject controls that act at one point in time only.
4. Choose the design that puts controls and owners at every stage.

> **Exam tip:** Life cycle governance means a control and an owner at every stage, not one checkpoint.

</details>

📖 Learn this topic: [AIGP AI Life Cycle Policies and Third-Party Risk (Body of Knowledge I.C)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-lifecycle-policies-third-party-risk/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 6

*Understanding how laws, standards and frameworks apply to AI*

**A company wants to reuse customer support transcripts, collected to resolve tickets, to train a sales chatbot. Which data protection principle does this mainly raise?** Choose one.

- **a.** Storage limitation
- **b.** Accuracy
- **c.** Integrity and confidentiality
- **d.** Purpose limitation

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Storage limitation is about how long data is kept, not whether it may be put to a new use.
- **b** ❌ Accuracy concerns keeping personal data correct and up to date, not reusing it for another goal.
- **c** ❌ This principle covers security of the data, not the purpose it is used for.
- **d** ✅ Data collected for one specified purpose may not be further processed for a new purpose that is incompatible with it; training a sales chatbot is a new purpose.

**The concept.** Purpose limitation: personal data is collected for specified, explicit and legitimate purposes and not further processed in a way incompatible with them.

**Why this is correct.** The transcripts were collected to resolve support tickets. Using them to train a sales chatbot is a new purpose, so the question is whether that further use is compatible with the original one. Storage limitation, accuracy and security still apply to the data, but none of them governs a change of purpose.

**How to reason it out**

1. Identify the original purpose of collection: resolving tickets.
2. Identify the proposed use: training a sales model.
3. A change of purpose engages purpose limitation.

> **Exam tip:** Reusing data to train AI for a new goal is first a purpose limitation question.

</details>

📖 Learn this topic: [How Data Privacy Laws Apply to AI: GDPR Principles, Controller Duties and Sensitive Data (IAPP AIGP II.A)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-data-privacy-laws-and-ai/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 7

*Understanding how laws, standards and frameworks apply to AI*

**A retailer collected purchase histories to run its loyalty points scheme. It now wants to use the same data to train a model that predicts which customers will stop shopping, without asking for consent. What must it assess first?** Choose one.

- **a.** Whether the training data can be stored within the original region
- **b.** Whether the model's accuracy meets an agreed business threshold
- **c.** Whether the loyalty processor's contract allows model training
- **d.** Whether the new use is compatible with the original purpose

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Data location is a transfer and security question; it does not settle a change of purpose.
- **b** ❌ Model accuracy matters for quality, but it does not decide whether the data may lawfully be reused.
- **c** ❌ A processor contract governs the vendor's role; the retailer as controller must still assess its own change of purpose.
- **d** ✅ Further processing without consent or a legal mandate is allowed only if it is compatible with the purpose of collection, judged on the link between purposes, context, data, consequences and safeguards.

**The concept.** Compatibility assessment for further processing.

**Why this is correct.** Without new consent or a legal requirement, a controller may reuse personal data for a new purpose only if that purpose is compatible with the original. The assessment weighs the link between the purposes, the context of collection and the customers' reasonable expectations, the nature of the data, the possible consequences for individuals and safeguards such as pseudonymisation. Accuracy, storage location and vendor contracts are real concerns but answer different questions.

**How to reason it out**

1. Note that no new consent is planned.
2. Recall that further processing then needs a compatible purpose.
3. Pick the compatibility assessment over the operational checks.

> **Exam tip:** No new consent? Then the new AI use must be compatible with the purpose the data was collected for.

</details>

📖 Learn this topic: [How Data Privacy Laws Apply to AI: GDPR Principles, Controller Duties and Sensitive Data (IAPP AIGP II.A)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-data-privacy-laws-and-ai/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 8

*Understanding how laws, standards and frameworks apply to AI*

**Which exclusive right of a copyright owner is MOST directly engaged when a developer copies protected works into an AI training dataset?** Choose one.

- **a.** The reproduction right
- **b.** The public performance right
- **c.** The distribution right
- **d.** The moral right of attribution

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Copying works into a dataset, and into memory during training, makes reproductions of them.
- **b** ❌ Performance rights cover playing or showing works publicly, not copying them for training.
- **c** ❌ Distribution means making copies available to the public; assembling an internal training set does not do that.
- **d** ❌ Attribution concerns crediting the author when a work is used publicly; it is not what copying into a dataset engages first.

**The concept.** Copyright law gives owners exclusive rights, and building a training set involves making copies of the works.

**Why this is correct.** Collecting works into a training corpus, cleaning them and feeding them to a model all involve copying, which is what the reproduction right controls. Distribution and performance need the work to reach the public, and attribution is a moral right about crediting authors, so none of them is engaged first by the act of building the dataset.

**How to reason it out**

1. Identify the act: copying works into a dataset.
2. Match the act to the exclusive right that controls copying.
3. Rule out rights that need public dissemination or credit.

> **Exam tip:** Training data questions start with the reproduction right: the copies are made before the model ever outputs anything.

</details>

📖 Learn this topic: [IAPP AIGP: How IP, Nondiscrimination, Consumer Protection and Product Liability Laws Apply to AI](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ip-nondiscrimination-consumer-product-liability-laws/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 9

*Understanding how laws, standards and frameworks apply to AI*

**Under the EU AI Act, a call centre's AI that infers agents' emotions from their voices to rate their performance falls into which risk category?** Choose one.

- **a.** Minimal-risk system
- **b.** Limited-risk transparency system
- **c.** Prohibited practice
- **d.** High-risk system

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Minimal risk covers uses such as spam filters; inferring workers' emotions is specifically targeted by the Act.
- **b** ❌ Emotion recognition triggers a notice duty where it is allowed, but workplace use is not allowed at all.
- **c** ✅ Emotion recognition in the workplace is banned outright, except for medical or safety reasons; rating staff performance is neither.
- **d** ❌ Emotion recognition is high risk only where it is not banned; in a workplace it falls under the prohibition first.

**The concept.** The EU AI Act bans a short list of practices, including emotion recognition in workplaces and educational institutions except for medical or safety reasons.

**Why this is correct.** The system infers emotions of workers at their workplace, and the purpose is performance rating rather than medicine or safety. That is one of the listed prohibited practices, so the system cannot be placed on the EU market or used for this purpose at all. High risk and the transparency tier both apply to emotion recognition elsewhere, which is why they tempt, but the prohibition is checked first.

**How to reason it out**

1. Identify the practice: inferring emotions of natural persons.
2. Identify the setting: a workplace.
3. Check the medical or safety exception: performance rating is neither.
4. A listed practice in a banned setting is prohibited.

> **Exam tip:** Emotion recognition at work or school is banned unless it serves medical or safety reasons.

</details>

📖 Learn this topic: [IAPP AIGP: The EU AI Act and Other AI-Specific Laws (Risk Tiers, High-Risk Duties, GPAI, Penalties)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-eu-ai-act-and-ai-specific-laws/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 10

*Understanding how laws, standards and frameworks apply to AI*

**A lender's AI declines an applicant, who asks which factors drove the result. Which OECD values-based principle is MOST directly engaged by answering that request?** Choose one.

- **a.** Human rights and democratic values
- **b.** Transparency and explainability
- **c.** Accountability
- **d.** Robustness, security and safety

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Fairness and privacy sit here, but the request for the factors behind a decision is the subject of a separate principle.
- **b** ✅ This principle asks AI actors to give plain, easy-to-understand information on the factors and logic behind an output so affected people can understand and challenge it.
- **c** ❌ Accountability is about AI actors answering for the proper functioning of systems; it does not itself require giving the applicant the factors behind an outcome.
- **d** ❌ This principle concerns systems functioning appropriately and safely under normal use and misuse, not telling people why a decision was reached.

**The concept.** The OECD AI Principles set five values-based principles for trustworthy AI.

**Why this is correct.** The transparency and explainability principle expects AI actors to provide meaningful information, including plain information on the factors and logic that served as the basis for a prediction or decision, so that people adversely affected can understand and challenge the outcome. Accountability is a near-twin but concerns who answers for the system, not what the affected person is told.

**How to reason it out**

1. Identify what the applicant asks for: the reasons behind an output.
2. Recall which OECD principle covers information on factors and logic.
3. Separate it from accountability, which concerns responsibility rather than disclosure.

> **Exam tip:** Factors and logic behind an outcome, so it can be challenged: OECD transparency and explainability.

</details>

📖 Learn this topic: [AIGP: OECD AI Principles, NIST AI RMF and ISO/IEC 42001, 22989 and 42005](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-oecd-nist-ai-rmf-iso-42001-standards/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 11

*Understanding how to govern AI development*

**When a team defines the business context of a proposed AI system, what belongs at the centre of the use case?** Choose one.

- **a.** The accuracy figures reported on public model leaderboards
- **b.** The model architecture and the training compute it will need
- **c.** The intended purpose and the people affected by its outputs
- **d.** The vendor shortlist and the licence terms each one offers

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Leaderboard figures describe models in general, not the problem this system is meant to solve or who it affects.
- **b** ❌ Architecture is a later design choice that should follow from the use case, not define it.
- **c** ✅ Purpose and affected people anchor everything that follows: the impact assessment, the risk tier, the metrics and the oversight design all depend on them.
- **d** ❌ Sourcing comes after the organisation knows what it needs and why; a shortlist says nothing about purpose or impact.

**The concept.** The business context and use case state why the system exists, where it will be used and whom it affects.

**Why this is correct.** Governing design starts by defining the business context: the problem, the intended purpose, the setting and the people whose lives the outputs touch. Those facts drive the impact assessment, the risk rating and the design requirements. Architecture, vendors and leaderboard scores are inputs to later choices and cannot tell anyone whether the use is appropriate.

**How to reason it out**

1. Ask what the use case must let reviewers judge: appropriateness and impact.
2. Separate purpose-level facts from technical or sourcing details.
3. Choose the option that describes purpose and affected people.

> **Exam tip:** Define purpose and who is affected before choosing any model or vendor.

</details>

📖 Learn this topic: [IAPP AIGP: Governing AI Design and Build — Use Cases, Impact Assessments, Oversight and Risk](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-govern-ai-design-build-impact-assessment/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 12

*Understanding how to govern AI development*

**A hospital submits a use case for an AI tool that will rank incoming scans for radiologists to read. The only stated goal is "improve efficiency". The governance lead sends it back. Which addition would most help the later risk work?** Choose one.

- **a.** The target cut in radiologist hours and its expected saving
- **b.** The cloud region and storage tier that will hold the images
- **c.** The preferred model family and its expected retraining cycle
- **d.** The clinical setting, intended users and foreseeable misuse

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A savings target sharpens the business case but tells reviewers nothing about where harm could arise or to whom.
- **b** ❌ Hosting details matter for security and data transfer, but they do not describe the use or its risks to patients.
- **c** ❌ Model and retraining choices come later and should be made against the context, which is still missing.
- **d** ✅ Risk work needs the context of use: where the ranking is applied, who relies on it and how it could be misused (for example, treating a low rank as "normal").

**The concept.** A use case must state the context of use, including intended users and reasonably foreseeable misuse.

**Why this is correct.** An impact or risk assessment can only judge harms against a described context: the setting, the users who act on the output, the patients affected and the ways the tool could be relied on wrongly. NIST AI RMF MAP 1 puts this context first. A savings target, a model family or a hosting plan are real project facts, but none of them lets anyone assess harm.

**How to reason it out**

1. Note what the reviewer needs next: a risk assessment.
2. Ask which facts a risk assessment cannot do without.
3. Reject business, technical and hosting details that do not describe use.
4. Choose context of use, users and foreseeable misuse.

> **Exam tip:** No context of use, no meaningful risk assessment.

</details>

📖 Learn this topic: [IAPP AIGP: Governing AI Design and Build — Use Cases, Impact Assessments, Oversight and Risk](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-govern-ai-design-build-impact-assessment/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 13

*Understanding how to govern AI development*

**Which record traces how a dataset was filtered, joined and labelled as it moved through a training pipeline?** Choose one.

- **a.** A model card
- **b.** Data lineage
- **c.** Data provenance
- **d.** A data inventory

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A model card describes a trained model, its intended use, performance and limits, not the pipeline steps applied to data.
- **b** ✅ Lineage records the path data takes and the transformations applied to it between source and model.
- **c** ❌ Provenance records where data originally came from and on what terms, not each later transformation.
- **d** ❌ An inventory lists the data assets an organisation holds; it does not trace the processing steps applied to one of them.

**The concept.** Provenance and lineage are related but distinct records: provenance is the origin of data, lineage is its journey and transformations.

**Why this is correct.** Lineage documents each step data passes through: extraction, cleaning, joins, filtering, labelling and the versions produced. That lets a team reproduce a training set and trace an error back to the step that caused it. Provenance addresses a different question (where the data came from and under what rights), and a model card or data inventory sits at a different level altogether.

**How to reason it out**

1. Note what the record must show: transformations through a pipeline.
2. Separate origin (provenance) from journey (lineage).
3. Rule out documents that describe the model or list assets.

> **Exam tip:** Provenance = where the data came from; lineage = what happened to it on the way to the model.

</details>

📖 Learn this topic: [AIGP: Governing Training Data and Testing of AI Models](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-training-data-governance-and-testing/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 14

*Understanding how to govern AI development*

**Which document summarises a trained system's intended uses, out-of-scope uses and performance broken down by user group?** Choose one.

- **a.** A risk register
- **b.** A lineage record
- **c.** A model card
- **d.** A datasheet

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A risk register tracks identified risks, owners and treatments; it is not a summary of the model's uses and results.
- **b** ❌ A provenance or lineage record traces where data came from and how it was transformed; it says nothing about intended use.
- **c** ✅ A model card is the standard summary of a model's intended and out-of-scope uses, evaluation results by group, data used and limitations.
- **d** ❌ A datasheet describes a dataset (motivation, composition, collection, labelling), not the trained model's uses and performance.

**The concept.** A model card is the release-time summary of what a model is for, what it is not for, and how well it performs for different groups.

**Why this is correct.** Model cards (Mitchell et al., 2019) were proposed so that anyone using a model can see its intended uses, out-of-scope uses, evaluation data and results disaggregated by relevant groups, and its known limitations. A datasheet does the same job for a dataset, a provenance record traces data origins, and a risk register tracks risks and treatments.

**How to reason it out**

1. Note what the document covers: uses, out-of-scope uses and per-group performance.
2. Ask whether it describes a dataset, a data trail, a risk list or a trained model.
3. Match per-group performance of a trained model to the model card.

> **Exam tip:** Datasheet = the data; model card = the trained model, its intended use and its results by group.

</details>

📖 Learn this topic: [AIGP: Governing AI Release, Monitoring, Maintenance and Incidents](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-release-monitoring-maintenance-incidents/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 15

*Understanding how to govern AI development*

**An AI impact assessment differs from a typical enterprise risk assessment mainly in its focus on which consequences?** Choose one.

- **a.** Effects on market share and brand standing
- **b.** Effects on individuals, groups and society
- **c.** Effects on the project budget and schedule
- **d.** Effects on infrastructure capacity and uptime

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Reputational and commercial effects are risks to the organisation, not the impacts on people the assessment centres on.
- **b** ✅ An AI impact assessment looks outward: how the system could affect people, communities and society, for better or worse.
- **c** ❌ Budget and schedule are project risks to the organisation, the usual subject of project or enterprise risk reviews.
- **d** ❌ Capacity and availability are operational risks; they do not capture how the system affects the people it touches.

**The concept.** AI impact assessments centre on effects on individuals, groups and society (ISO/IEC 42005).

**Why this is correct.** Enterprise risk assessments ask what could go wrong for the organisation. An AI impact assessment asks how the system could affect individuals, groups and society, including rights, fairness and safety, and weighs benefits against harms. ISO/IEC 42005 gives guidance on exactly this kind of assessment. The other options are all legitimate risks, but they are risks to the organisation.

**How to reason it out**

1. Recall who an AI impact assessment is about.
2. Sort the options into risks to the organisation and impacts on people.
3. Choose the option about people and society.

> **Exam tip:** Impact assessments look outward at people and society; enterprise risk looks inward.

</details>

📖 Learn this topic: [IAPP AIGP: Governing AI Design and Build — Use Cases, Impact Assessments, Oversight and Risk](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-govern-ai-design-build-impact-assessment/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 16

*Understanding how to govern AI deployment and use*

**Which type of AI model creates new text, images or code rather than assigning a label or score to an input?** Choose one.

- **a.** A generative model
- **b.** A classification model
- **c.** A clustering model
- **d.** A regression model

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Generative models produce new content such as text, images, audio or code in response to a prompt.
- **b** ❌ A classification model assigns an input to one of a set of known categories; it does not create new content.
- **c** ❌ A clustering model groups similar records together; it outputs group membership, not new content.
- **d** ❌ A regression model predicts a number, such as a price or a risk score, from its inputs.

**The concept.** Classic (predictive) AI labels, scores or groups inputs; generative AI creates new content.

**Why this is correct.** The defining feature of generative AI is that its output is new content: a paragraph, an image, a block of code. Classification, regression and clustering are classic machine learning tasks whose outputs are a label, a number or a group. Knowing which family a proposed system belongs to is the first step in judging which risks the deployment decision must weigh.

**How to reason it out**

1. Look at what the model outputs, not how it is trained.
2. Label, number or group means a classic model.
3. New content means a generative model.

> **Exam tip:** Classic models label or score; generative models create.

</details>

📖 Learn this topic: [IAPP AIGP: Deciding Whether to Deploy AI — Use-Case Factors, Model Types and Deployment Options (IV.A)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-deployment-decision-model-types-and-options/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 17

*Understanding how to govern AI deployment and use*

**A bank wants to flag which loan applications need manual review, using structured application data. Its regulator expects consistent, explainable decisions. Which model choice best fits?** Choose one.

- **a.** A classic predictive model trained on past application records
- **b.** A multimodal model that reads the scanned application forms
- **c.** A generative model fine-tuned to draft approval and refusal letters
- **d.** A large language model prompted with each application's details

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A classic model on structured data gives the same output for the same input and can be explained with standard feature-attribution methods.
- **b** ❌ The data is already structured; reading scans adds error and opacity without serving the stated objective.
- **c** ❌ Drafting letters is a different task; it does not decide which applications need review.
- **d** ❌ An LLM can vary its output between runs and its reasoning is hard to explain, which conflicts with the consistency requirement.

**The concept.** Match the model type to the task and to the business's consistency and explainability requirements.

**Why this is correct.** Flagging applications from structured data is a classic prediction task. A predictive model is deterministic for a given input and can be explained with established techniques, which suits a regulator that expects consistent, explainable decisions. A language model could be prompted to do it, but its outputs can vary between runs and are harder to explain. The multimodal and letter-drafting options solve different problems.

**How to reason it out**

1. Identify the task: a yes/no flag from structured data.
2. Note the requirement for consistency and explainability.
3. Pick the model family that is deterministic and explainable for that task.

> **Exam tip:** Structured prediction with explainability needs points to classic models, not generative ones.

</details>

📖 Learn this topic: [IAPP AIGP: Deciding Whether to Deploy AI — Use-Case Factors, Model Types and Deployment Options (IV.A)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-deployment-decision-model-types-and-options/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 18

*Understanding how to govern AI deployment and use*

**A city council will put a vendor's chatbot into use to answer residents' benefit questions. Who is responsible for assessing the chatbot's impact on those residents?** Choose one.

- **a.** The regulator, before it launches
- **b.** The vendor, as developer
- **c.** The council, as the deployer
- **d.** The model provider, upstream

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Regulators supervise and may require assessments, but they do not perform the impact assessment of an organisation's own deployment.
- **b** ❌ The vendor can assess the product in general, but it does not know this council's residents or how the council will use the chatbot's answers.
- **c** ✅ Only the deployer knows its residents, its purpose and how the answers will be used, so the assessment of impact on them is the council's to perform or review.
- **d** ❌ An upstream model provider is even further from the council's residents; its documentation is an input, not the assessment of this deployment.

**The concept.** The organisation that selects and deploys an AI system performs, or at least reviews and owns, the impact assessment for its own use of it.

**Why this is correct.** An impact assessment looks at benefits and harms to the people affected in a specific context. The vendor and any upstream model provider can supply documentation, test results and known limitations, but they cannot see the deployer's population, purpose or decision process. The deploying council therefore owns the assessment of how the chatbot affects its residents; regulators oversee rather than perform it.

**How to reason it out**

1. Identify the people affected: the council's residents.
2. Ask who knows how the system will be used with them: the deployer.
3. Treat vendor and provider material as inputs to that assessment, not a substitute.

> **Exam tip:** Vendors document the product; the deployer assesses its own use of it.

</details>

📖 Learn this topic: [IAPP AIGP: Assessing an AI System Before Deployment — Impact Assessments, Vendor Contracts and Own Models (IV.B)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-deployment-impact-assessment-vendor-contracts/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 19

*Understanding how to govern AI deployment and use*

**Which document tells employees the approved purposes of a company chatbot and the kinds of information they may not type into it?** Choose one.

- **a.** An acceptable use policy
- **b.** A model risk tiering standard
- **c.** An incident response plan
- **d.** A data retention schedule

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ An acceptable use policy sets out what staff may use the tool for and what they must not enter, such as confidential or personal data.
- **b** ❌ A tiering standard classifies systems by risk to decide how much review they get; it does not instruct individual users.
- **c** ❌ An incident response plan covers what to do when something goes wrong, not the everyday rules of use.
- **d** ❌ A retention schedule sets how long records are kept; it does not define permitted tasks or forbidden inputs.

**The concept.** An acceptable use policy turns the organisation's AI policy into rules for the people using a deployed tool.

**Why this is correct.** Deploying a tool responsibly means applying policy at the point of use. The acceptable use policy names the approved purposes and the prohibited inputs and uses. A retention schedule, a risk tiering standard and an incident response plan are all part of AI governance, but none of them tells an individual user what they may do with the tool.

**How to reason it out**

1. Identify the audience: everyday users of the tool.
2. Identify the content: permitted purposes and forbidden inputs.
3. Match it to the user-facing policy document.

> **Exam tip:** Users learn what they may and may not do with an AI tool from the acceptable use policy.

</details>

📖 Learn this topic: [AIGP: AI Deployment Policies, Monitoring, Audits and Red Teaming](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-deployment-policies-monitoring-audits/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

## Question 20

*Understanding how to govern AI deployment and use*

**In an AI system's incident and risk policy, what do pre-set triggers such as an error-rate threshold or a new legal ban decide?** Choose one.

- **a.** When the system is retrained on fresh data
- **b.** When the impact assessment is first started
- **c.** When the vendor contract is renegotiated
- **d.** When the system is stopped or restricted

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Retraining follows the maintenance schedule and monitoring findings; it is not what a deactivation trigger decides.
- **b** ❌ An impact assessment starts before deployment; deactivation triggers govern a system already in use.
- **c** ❌ Contract renewal is a procurement event. A deactivation trigger decides when use stops or is limited.
- **d** ✅ Triggers are the conditions, set in advance, under which the system is suspended, restricted or switched off, so nobody has to debate it during an incident.

**The concept.** A deactivation policy names, in advance, the conditions (legal or performance) that require a deployed AI system to be suspended, restricted or switched off.

**Why this is correct.** BoK IV.C asks for a policy and controls to deactivate or localise an AI system when regulation or performance requires it. The triggers are the part that removes guesswork: a new prohibition, or performance crossing a set threshold, means the system is stopped or limited. Retraining, contract renewal and impact assessment are other life-cycle activities with their own timing.

**How to reason it out**

1. Notice the examples: an error-rate threshold and a legal ban.
2. Ask what both would cause in a deployed system.
3. Both mean use has to stop or be limited, so they are deactivation triggers.

> **Exam tip:** Deactivation triggers say when to stop or restrict, decided before the incident, not during it.

</details>

📖 Learn this topic: [AIGP: AI Incidents, Secondary Uses, Downstream Harms and Deactivation (IV.C)](https://www.savemycert.com/revision/iapp-artificial-intelligence-governance-professional/aigp-ai-incidents-downstream-harms-deactivation/?utm_source=github&utm_medium=readme&utm_campaign=aigp-study-guide)

---

[← Back to the AIGP study guide](README.md)
