# SUBHAM SARKAR
## Senior Agentic AI Engineer | Enterprise RAG | Multi-Agent Systems | Production AI

**Senior Data Scientist at Optum | 8+ years of experience | Bengaluru, India**

[LinkedIn](https://www.linkedin.com/in/subham-sarkar-4224aa147/) · [GitHub](https://github.com/SubhamIO) · [Email](mailto:kingsubham27@gmail.com)

---

## About

I am a Senior Data Scientist and Agentic AI practitioner with 8+ years of experience across software engineering, classical machine learning, applied data science and enterprise Generative AI. My work focuses on designing and building enterprise RAG and multi-agent systems, translating complex business needs into reliable AI workflows, and combining hands-on implementation with solution architecture and technical leadership.

I have contributed to healthcare literature research automation, production employee self-service agents, telecom experience analytics, account-takeover detection and an independently built AutoML prototype. My strengths span retrieval engineering, agent orchestration, LLM evaluation, applied ML, stakeholder collaboration and mentoring. I aim to build AI systems that are useful, measurable and appropriately governed in real operating environments.

## At a glance

- **8+ years** of professional experience since July 2018.
- **Current role:** Senior Data Scientist, Optum (December 2025–present).
- **Primary positioning:** Senior Agentic AI Engineer specialising in enterprise RAG, multi-agent systems and production AI.
- **Professional focus:** Enterprise Agentic AI, RAG, retrieval optimisation, LLM evaluation, applied ML and technical leadership.
- **Education:** B.Tech in Computer Science and Engineering, 8.71/10 CGPA.
- **Core public evidence:** Six independent project repositories plus a public cancer mutation-classification project.

## Selected impact

| Outcome | Context |
|---|---|
| **15–20 hours to approximately 4 minutes** | Automated end-to-end clinical literature retrieval and critical-appraisal workflow; clinical experts validate the generated findings before use. |
| **Approximately 8,000 requests/day** | Reported current daily usage of the production HR Self-Service AI Agent solution. |
| **Approximately 70% recall** | Bank Account Takeover / Fraud Detection model using non-transactional behavioural signals. |
| **10–12 ML algorithms** | Approximate model coverage in an independently built AutoML prototype. |
| **70–80 participants monthly** | Typical audience for cross-functional AI innovation knowledge-transfer sessions. |

*Metrics are candidate-reported and are not independently audited in this portfolio. Project-specific scope and qualifications appear in each case study.*

# Selected professional case studies

## 1. Clinical Literature RAG — Optum
**January 2026–April 2026 | Healthcare AI | Proof of Concept**

### Business problem

Within a Clinical Decision Support ecosystem, clinical content experts need to research and critically appraise hundreds of publications from journal databases such as PubMed when developing clinical content. The manual research and critical-appraisal process took approximately **15–20 hours per content expert** and was repetitive and time-consuming.

### Solution

Contributed to an 18-stage LangGraph workflow that automates the process from literature retrieval through document processing, evidence-oriented analysis and final consolidated result generation. The automated workflow completed in approximately **4 minutes**. Clinical content experts then review and validate the generated findings before using them to develop clinical content; the workflow does not replace expert validation.

### My role and contributions

- Co-architected the solution with the Principal Data Scientist and designed most of the 18 workflow nodes and their sequence.
- Personally coded selected nodes; other nodes were implemented by a teammate according to the jointly designed architecture.
- Implemented four-way retrieval using **BM25, lemmatized BM25, semantic search and Maximum Marginal Relevance (MMR)**.
- Combined and scored retrieved results using **Reciprocal Rank Fusion (RRF)**.
- Designed and implemented a **PICO-aware boost** to give additional weight to reranked chunks containing PICO-relevant information.
- Researched clinical critical-appraisal frameworks and identified **PICO** and **GRADE**; coded the associated logic and designed prompts.
- Co-designed the retrieval evaluation approach with the Principal Data Scientist. A teammate implemented the evaluation code.
- Participated in client communications and technical decision-making with the Principal Data Scientist.

### Architecture and technology

**Python · LangGraph · OpenAI GPT-4.1-mini (used for specific LLM-powered tasks) · ChromaDB · PubMedBERT embeddings · MedCPT Cross-Encoder · BM25 · MMR · RRF · PICO · GRADE · Flask API · GCP · Git**

PubMed retrieval and document processing were coded by a teammate following the jointly designed architecture. GCP deployment and Flask API implementation were handled by full-stack engineers. The model and retrieval stack listed here describes the project; it does not imply that every component was personally implemented by me.

### Evaluation and quality improvement

Clinical content experts provided ground-truth relevance data. The evaluation strategy used **Recall@K, Precision@K, Mean Reciprocal Rank (MRR) and Normalized Discounted Cumulative Gain (NDCG)**. The team used evaluation results iteratively to refine retrieval and prompts. Exact before-and-after metric values and dataset volume are not included because they are not available for disclosure.

### Outcome

**Approximately 15–20 hours of manual research and critical appraisal reduced to approximately 4 minutes of end-to-end automated workflow execution.** Expert review and validation remain part of the process.

### Learning

The work strengthened my experience in hybrid retrieval, rank fusion, domain-aware retrieval boosting, evidence appraisal, evaluation design and human-in-the-loop healthcare AI. It also reinforced the importance of using domain-expert ground truth and retaining expert validation in high-stakes workflows.

### Evidence and confidentiality

This was an Optum client project. Project details included here are limited to information approved for public disclosure. Source code, internal documents, screenshots, client data and proprietary implementation artifacts are not included. The reported timing is a candidate-provided project outcome, not a publicly reproducible benchmark.

---

## 2. HR Self-Service AI Agent — Optum
**April 2026–present | Enterprise Agentic AI | Production**

### Business problem

Employees need a conversational self-service experience for common HR and income-related questions. The solution supports two business-specific agents:

- **Income Agent:** Handles questions about paystubs, W-2 forms and income verification.
- **Work Policy Agent:** Handles questions about resignation and remote-work policies.

### Solution architecture

The agents use a shared enterprise retrieval pattern. Source documents are held in SharePoint and ingested into **Google Cloud Discovery Engine**. A **Chunk Search API**, built by the Data Engineering team, retrieves relevant chunks from Discovery Engine. The agent consumes those chunks and uses an LLM to formulate the final response.

The wider solution includes a Supervisor Agent developed by the EVA team and agent-to-agent communication using the existing A2A architecture. Firestore supports conversation history, session management, agent memory, user context and workflow state.

### My role and contributions

- Worked as an individual contributor on the Income Agent.
- Led the Work Policy Agent development while remaining hands-on with implementation.
- Architected agent flows and coded the logic at each step of my agents' workflows.
- Designed prompts and a shared response structure so outputs from different agents remain consistent.
- Used **Pydantic** to define structured input/output schemas, validate LLM responses and enforce a shared, validated response contract.
- Designed agent interactions and integrated my agents into the existing **A2A** architecture. My role was protocol understanding, interaction design and integration, not implementation of the underlying A2A protocol.
- Integrated with the separate Governance API by identifying the applicable skill and assembling the contextual request payload.
- Personally implemented evaluation using **DeepEval** alongside a teammate, using ground-truth data supplied by the HR team.
- Iteratively improved prompts using evaluation results.

### Governance-service integration

A separate Governance team built and maintained the governance layer. My team's responsibility was to identify the skill and send the required context to the Governance API. The request payload included **request ID, source agent name, user ID, user role, user location, persona, employment type, intent and payload query**. For example, a resignation request from an employee could be mapped to a skill such as `resignation-employee`.

The Governance API evaluates its own policies and returns a decision:

- **Approved:** The agent proceeds with retrieval and response generation.
- **Denied:** The agent returns the denial message as the final response.
- **Approved with Actions:** Currently follows the same handling as Approved; differentiated action execution is not implemented.

The governance engine and policy definitions were not built by me.

### Evaluation, monitoring and operational context

The HR team supplied ground-truth data. Evaluation covered **answer correctness, retrieval relevance, policy compliance, hallucinations and response consistency**. I implemented the DeepEval evaluation with a teammate and used the results for iterative prompt improvement.

I defined agent-level monitoring requirements and a response-latency target of approximately **6–7 seconds**; this is a target, not a reported measured result. Token usage is currently tracked. OpenTelemetry instrumentation was implemented by another team, and the EVA team built dashboards and monitoring tools on the Arize platform.

### Production outcome

The solution is used by employees in production. The current reported volume is approximately **8,000 requests per day**. This is actual reported usage, not merely load-tested capacity.

### Technology

**Python · Pydantic · Google ADK · Vertex AI Gemini · Google Cloud Platform · A2A · Firestore · Cloud Run · DeepEval · OpenTelemetry · Arize · SharePoint · Google Cloud Discovery Engine**

### Ownership boundaries

- **My work:** Income Agent IC contribution; Work Policy Agent technical leadership and implementation; agent flow logic; prompts; Pydantic response contracts; A2A interaction design/integration; Governance API request construction and decision handling; DeepEval implementation with a teammate; agent-level metric requirements.
- **EVA team:** Supervisor Agent, dashboards and monitoring tools.
- **Data Engineering team:** Chunk Search API.
- **Governance team:** Governance engine and policy definitions.
- **Other engineering team:** OpenTelemetry instrumentation.

### Learning

The project deepened my practical understanding of A2A-based multi-agent communication, enterprise governance integration, structured agent contracts, systematic evaluation and productionisation of an employee-facing AI workflow.

### Evidence and confidentiality

The project is in production, but no public source code, employee information, internal API schemas, policy documents or proprietary screenshots are included. The organisation and high-level details listed here are approved for disclosure; operational metrics are candidate-reported.

---

## 3. AI PMO Platform — Optum
**January 2026–April 2026 | Proof of Concept | Solution Designer**

### Business problem

Project Management Office information is distributed across unstructured and semi-structured sources. Project leaders need a consolidated view of project status, delivery risks, dependencies, budget utilisation and resource capacity to support decisions.

### POC capabilities

- Data-agnostic handling of PMO information arriving in different formats, including presentations, emails, PDFs, Word documents and Excel files.
- Automated project status reporting.
- Identification of project delivery risks.
- Analysis of project dependencies and surfacing of related signals.
- A Finance view for budget utilisation and related financial information.
- A Capability view for allocated resources, capacity and resource availability.

### My role

I contributed as a **solution designer for a rapid POC prototype**. My involvement was approximately **50% alongside MLAA** during January–April 2026. The capabilities above were demonstrated in the POC, but I am not claiming that I personally coded the platform or delivered it as a production system.

### Architecture and technology context

The project profile records a **17-node LangGraph workflow** and a POC stack involving Azure OpenAI GPT-4o, Qdrant, Flask and Docker. These describe the prototype architecture and team stack, not individual implementation ownership.

### Outcome and learning

The POC demonstrated how heterogeneous PMO information could be brought into a unified project-intelligence experience covering reporting, delivery risk, dependencies, finance and resource capacity. It provided experience in rapid solution design and translating PMO workflows into an AI-enabled application concept.

### Evidence and disclosure

Optum and the high-level business problem, POC capabilities, solution-design role and technology context are approved for disclosure. No public project repository or shareable internal artifacts have been provided.

---

## 4. Network Quality Experience Score (NQES) — Fractal Analytics
**My involvement: February 2024–November 2025 | Telecom | End-to-end applied ML**

### Business problem

Telecom operators need to understand customer network experience, identify customers experiencing poor service, predict network quality and help field teams prioritise network improvements.

### My role and contributions

I worked across the end-to-end Data Science pipeline and collaborated directly with the client:

- Data preprocessing and preparation.
- Feature engineering.
- Predictive model development using a **LightGBM (LGBM) classifier**.
- Model evaluation using **Recall, F1-score and Balanced Accuracy**.
- Explainability using **SHAP**.
- Client discussions and collaborative problem-solving throughout delivery.

### Outcome

The solution generated experience scores and component-level subscores that helped field engineers identify specific network quality issues and prioritise corrective actions. The work received strong positive feedback from field engineers, and I received client appreciation. Exact final model scores and quantified operational improvement are not available and are not claimed.

### Technology

**Python · LightGBM · SHAP · Domino · GCP**

### Learning

This project strengthened my end-to-end applied ML capability, particularly translating model outputs into actionable operational signals, explaining model behaviour and working directly with client stakeholders.

### Timeline and evidence

My involvement ended when I moved to Optum in December 2025. The project itself had not closed at that point and continued after my transition. The end client's identity and confidential data are omitted. No public code or project artifacts are included; client feedback and appreciation are self-reported.

---

## 5. Bank Account Takeover / Fraud Detection — Fractal Analytics
**August 2022–July 2023 | Financial Services | Applied ML**

### Business problem

Identify potential bank account takeovers and fraudulent activity in near real time using non-transactional behavioural signals, rather than relying only on transaction data. Inputs included net-banking activity and call-log data.

### Analytical approach

Exploratory Data Analysis showed that account-related changes, such as email or password changes, often occurred approximately **2–3 days before the fraud date**. Based on this pattern, I helped define a **7-day cohort lookback period** to capture relevant behavioural signals preceding suspected fraud.

### My role and contributions

- Conducted EDA and identified behavioural patterns preceding fraud.
- Designed cohort creation using the 7-day lookback window.
- Performed feature engineering using non-transactional data.
- Developed a **Random Forest classifier**.
- Evaluated the model and selected classification thresholds.
- Participated in daily client calls, communicated progress, discussed requirements and explained model findings and results.

### Outcome

The model achieved approximately **70% recall**, as recorded in my project history. Exact precision, dataset volume and other performance metrics are not recalled.

### Team ownership and learning

Production deployment was handled by the DevOps and Data Engineering teams. My ownership was in analysis, cohort design, feature engineering, modelling, evaluation, threshold selection and client communication. The project strengthened my experience in behavioural fraud analytics and in connecting EDA findings to model and cohort design.

### Evidence and disclosure

The project name, general problem, non-transactional data categories, lookback approach, model, approximate recall and my contributions are approved for public disclosure. The banking client's identity and confidential data are excluded. The metric is candidate-reported; no public repository is available.

---

## 6. Automated Machine Learning (AutoML) Platform — Amantya Technologies
**October 2020–September 2021 | Independently built prototype**

### Business problem

An early-stage startup was experimenting with an AutoML product that could accept uploaded datasets and generate initial predictive results without requiring users to build a modelling pipeline manually. The data was primarily from the OEM automotive domain, while the intended platform was designed to work with varied datasets.

### My role

I was the **sole technical contributor** and built the complete AutoML prototype.

### What I built

- Automated identification of classification versus regression problems.
- Automated preprocessing and selection of suitable algorithms.
- Training and evaluation of multiple candidate models.
- Recommendation of the best-performing model.
- Prediction generation and SHAP-based explainability.
- Flask REST APIs for the backend.
- GitHub-based code storage, AWS EC2 deployment and log tracing.

The platform covered approximately **10–12 ML algorithms**. Algorithms I specifically recall include Logistic Regression, SVM, Decision Tree, Random Forest, GBDT, XGBoost, RANSAC classifier and ANN classifier, with corresponding regression approaches where applicable.

### Evaluation and model selection

- **Classification:** ROC-AUC used as the model-selection metric.
- **Regression:** R-squared used as the model-selection metric.
- **Validation:** Stratified train/test splitting; for regression, continuous target values were grouped into bins for stratification.

### Technology

**Python · scikit-learn ecosystem · Flask REST APIs · SHAP · GitHub · AWS EC2**

### Outcome and learning

Delivered an implemented prototype/demo deployed on AWS EC2. It was not a commercially adopted product or a production service; I moved to another organisation after the prototype phase. The project demonstrates end-to-end independent ownership across ML automation, API engineering, cloud deployment and logging.

### Evidence

No public repository or demo link has been supplied. The project is described from my first-hand work history; no commercial adoption or model-performance uplift is claimed.

---

## 7. GraphRAG Implementation and Experiment — MLAA, Optum
**January 2026–April 2026 | Experimental implementation**

### Objective

Explore whether graph-based retrieval could complement conventional retrieval and improve information discovery for the MLAA initiative.

### My contribution

I researched and built a GraphRAG implementation using **Neo4j** and **Cypher** queries. This went beyond reading about the approach: I implemented an experimental version and assessed its limitations.

### What did not work as expected

- Graph construction and entity extraction quality did not meet expectations.
- The number and complexity of relationships to capture became difficult to manage.
- Graph-based retrieval also introduced some latency challenges.

The experiment concluded after these limitations were identified. No verified improvement in Recall or MRR and no production deployment are claimed.

### Learning

The experiment reinforced that GraphRAG depends heavily on entity and relationship quality, a manageable graph schema and retrieval latency. A graph is not automatically an improvement over vector retrieval; the data and retrieval problem must justify the additional modelling and operational complexity.

### Technology and evidence

**Neo4j · Cypher · GraphRAG**. The Optum initiative and high-level experimental outcome are approved for disclosure. No public implementation artifacts are available.

---

## 8. Personalised Cancer Diagnosis — Personal Project
**Approximately May 2019 | Public GitHub project**

### Problem and objective

A multi-class classification project using clinical and genetic information to classify genetic mutations into **nine mutation classes**. The public repository describes the MSKCC dataset obtained through Kaggle and includes a Jupyter notebook and project report.

### My work

- Worked with a highly imbalanced multi-class classification problem.
- Experimented with probability calibration using `CalibratedClassifierCV`.
- Tested **Platt Scaling (sigmoid)** and **Isotonic Regression** to improve the reliability of predicted probabilities.
- Used **Log Loss** to evaluate probability quality.

### Evidence

[GitHub repository — Personalised Cancer Diagnosis](https://github.com/SubhamIO/Personalised-Cancer-Diagnosis) · [Project report (PDF)](https://github.com/SubhamIO/Personalised-Cancer-Diagnosis/blob/master/Personalized%20Cancer%20Diagnosis.pdf)

The repository is public evidence of the project. The calibration comparison is described from my project experience; exact comparative Log Loss values are not reproduced here.

---

# Selected independent AI projects

These are shorter project snapshots. They are separated by origin so that self-initiated work is not confused with projects completed as part of a structured programme.

## Independently researched and built

### RAG-based Q&A Chatbot
A multi-PDF question-answering application with document ingestion, retrieval-based answering and an interactive interface.

- Repository: [github.com/SubhamIO/rag-qna-chatbot](https://github.com/SubhamIO/rag-qna-chatbot)
- Live demo: [rag-qna-chatbot.streamlit.app](https://rag-qna-chatbot.streamlit.app/)

### ReAct-based Text-to-SQL Agent
A conversational database assistant that translates natural-language requests into SQL, executes queries and retrieves results through an agent workflow.

- Repository: [github.com/SubhamIO/chat-with-sql-db](https://github.com/SubhamIO/chat-with-sql-db)
- Live demo: [chat-with-sqldb.streamlit.app](https://chat-with-sqldb.streamlit.app/)

### LLM Fine-tuning — Gemma / LoRA
Hands-on fine-tuning experimentation using Gemma and LoRA, documented in a Kaggle-oriented repository. Broader learning and experimentation also includes LoRA, QLoRA, SFT and PEFT.

- Repository: [github.com/SubhamIO/llm-finetuning-KAGGLE](https://github.com/SubhamIO/llm-finetuning-KAGGLE)

## Analytics Vidhya Agentic AI Pioneer Program — 2025

### Multimodal RAG System
A retrieval-augmented system designed to work across text, tables and images.

- Repository: [github.com/SubhamIO/Multimodal-RAG-System](https://github.com/SubhamIO/Multimodal-RAG-System)

### Multi-user Financial Analyst
A supervisor-based, multi-user financial research and visualisation system using LangGraph to coordinate a Financial Researcher agent and a coding/visualisation agent.

- Repository: [github.com/SubhamIO/Multi_User_Conversational_Financial_Analyst_Tool_Use_AI_Agent](https://github.com/SubhamIO/Multi_User_Conversational_Financial_Analyst_Tool_Use_AI_Agent)

### CrewAI Event Management System
A multi-agent event-management workflow covering venue identification and booking, catering, equipment management, event marketing and participant communication.

- Repository: [github.com/SubhamIO/event-planning-automation-CREW-AI](https://github.com/SubhamIO/event-planning-automation-CREW-AI)

---

# Technical skills

## Agentic AI and LLM applications
Agentic AI · Multi-agent systems · Supervisor-based orchestration · Google ADK · LangGraph · LangChain · CrewAI · AutoGen · ReAct agents · A2A interaction design and integration · Tool use · Agent memory · Session and workflow state · Prompt engineering · Structured outputs · Pydantic schemas · LLM application development.

## RAG and knowledge engineering
Enterprise RAG · Hybrid retrieval · BM25 · Lemmatized BM25 · Semantic search · Maximum Marginal Relevance (MMR) · Reciprocal Rank Fusion (RRF) · Embeddings · Cross-encoder reranking · PICO-aware retrieval boosting · Document ingestion · Vector search · ChromaDB · Qdrant · FAISS · familiarity with Pinecone, Astra DB and Cassandra DB · GraphRAG experimentation with Neo4j and Cypher.

## LLM evaluation and quality
DeepEval · Ragas · Retrieval Recall@K · Precision@K · MRR · NDCG · Answer correctness · Retrieval relevance · Policy compliance evaluation · Hallucination assessment · Response consistency · Ground-truth-based evaluation · Iterative prompt and retrieval improvement.

## Machine learning and applied data science
Classification · Regression · Random Forest · LightGBM · XGBoost · SVM · Decision Trees · Gradient Boosting · Artificial Neural Networks · Fraud analytics · Behavioural cohort analysis · Feature engineering · Model selection · Threshold selection · ROC-AUC · Recall · F1-score · Balanced Accuracy · R-squared · Log Loss · Statistical modelling · Probability calibration · Platt Scaling · Isotonic Regression · SHAP · Time-series modelling · CLTV · Churn and attrition analytics · NLP · AutoML.

## LLM fine-tuning and deep learning
LoRA · QLoRA · Supervised Fine-Tuning (SFT) · PEFT · Hugging Face PEFT · TensorFlow · Gemma fine-tuning experimentation.

## Programming and application engineering
Python · Pandas · SQL · JavaScript · Flask · REST APIs · Pydantic · Streamlit · Gradio · Git · GitHub · Docker · Jupyter Notebook · VS Code · Linux · Postman.

## Cloud, data and observability platforms
Google Cloud Platform · Vertex AI · Gemini · Cloud Run · Firestore · BigQuery · GCP Workbench · Azure OpenAI · Azure environments · AWS EC2 · ChromaDB · Qdrant · OpenTelemetry (project exposure; instrumentation on the HR solution was implemented by another team) · Arize (project monitoring platform; dashboards built by the EVA team).

## Technical leadership and collaboration
Solution architecture · End-to-end problem ownership · Technical design · Client communication · Stakeholder management · Mentoring · Cross-functional collaboration · Project planning and delivery coordination · Knowledge sharing · Technical guidance and code/solution review.

---

# Technical leadership and knowledge sharing

- Regularly mentor junior Data Scientists.
- Conduct monthly AI innovation knowledge-transfer sessions with approximately **70–80 participants** per session.
- Audience includes Data Science, AI, Engineering, Architecture and other cross-functional teams.
- Topics covered include **Agentic AI, Google ADK and Jev decision-model architecture**.
- Support colleagues with solution design and architecture when they seek technical guidance.

These activities demonstrate technical influence and knowledge sharing beyond individual project delivery. The 70–80 figure is an approximate typical audience size, not a verified attendance register.

# Recognition

- **Optum:** Bravo Award and special client recognition for the Clinical Literature RAG work. Supporting records are held on the office laptop and are not included in this public portfolio.
- **Fractal Analytics:** Client appreciation for the Network Quality Experience Score work, alongside positive field-engineer feedback. No internal appreciation record is published here.

# Education and professional development

## Formal education

| Qualification | Institution / Board | Year | Result |
|---|---|---:|---:|
| B.Tech, Computer Science and Engineering | Haldia Institute of Technology, MAKAUT (formerly WBUT) | 2014–2018 | **8.71/10 CGPA** |
| Class 12 | CBSE | 2014 | 89.8% |
| Class 10 | ICSE | 2012 | 85% |

## Professional programmes and certification

- **Applied AI Course — AppliedAICourse.com / AppliedRoots:** Completed in 2019; approximately 12 months. Covered Python, Machine Learning, Deep Learning, NLP and Reinforcement Learning.
- **Agentic AI Pioneer Program — Analytics Vidhya:** Completed in 2025; approximately 6 months. Covered LLMs, RAG, LangChain, LangGraph, multi-agent systems, AutoGen and CrewAI.
- **Anthropic Claude Certified Architect — Foundations:** Preparing; exam scheduled for **18 December 2026**. Not yet completed or certified.

## Languages

Bengali (Native) · English (Fluent) · Hindi (Fluent)

## Professional experience chronology

| Organisation / title | Dates | Scope |
|---|---|---|
| Optum — Senior Data Scientist | December 2025–present | Enterprise Agentic AI, RAG, evaluation, governance-service integration, client communication, mentoring and solution design. |
| Fractal Analytics — Senior Data Scientist | September 2021–November 2025 | End-to-end Data Science across telecom and financial services; supervised and guided 3 Data Scientists. |
| Amantya Technologies — Data Scientist | October 2020–September 2021 | Sole technical contributor to an AutoML prototype, including ML pipeline, Flask APIs, AWS EC2 deployment and logging. |
| Cognizant Technology Solutions — Developer, Product Development | July 2018–October 2020 | Adobe Campaign product development using JavaScript and SOAP API integrations; development, testing, debugging and deployment support. |

# Portfolio alignment with target roles

## SAP — Senior Data & Applied Scientist, SuccessFactors Agents

**Relevant evidence:** Clinical Literature RAG (hybrid retrieval, clinical evidence frameworks, expert ground truth and IR evaluation); HR Self-Service AI Agent (production agent workflows, governance-service integration and DeepEval); Fraud Detection (behavioural modelling and threshold selection); Cancer Diagnosis (multi-class probability calibration); NQES (LightGBM, Recall/F1/Balanced Accuracy and SHAP).

**Strengths demonstrated:** Applied ML and GenAI combination; retrieval quality; evaluation strategy; calibration experimentation; human-in-the-loop healthcare AI; technical leadership and client collaboration.

**Gaps not to overstate:** No hands-on SAP AI Core, Generative AI Hub or SAP HANA Cloud experience has been established. Formal fairness evaluation, PII/GDPR implementation, payroll-domain modelling and online production evaluation ownership have not been established in the evidence collected.

## Enterprise AI Engineer — Third-Party / Supplier Risk

**Relevant evidence:** HR Self-Service AI Agent (enterprise RAG, ADK, governance-service integration, structured contracts, Firestore and production use); AI PMO POC (unstructured enterprise information, risk and dependency signals, finance and resource views); Clinical Literature RAG (hybrid retrieval and quality evaluation); GraphRAG experiment (Neo4j, Cypher and graph construction); AutoML (Python backend APIs and AWS EC2 prototype).

**Strengths demonstrated:** Enterprise AI application design; retrieval and knowledge engineering; Python API development; multi-agent integration; evaluation; cross-team delivery; production HR workflow experience.

**Gaps not to overstate:** No supplier-risk domain project, production knowledge-graph deployment, Kubernetes ownership, formal CI/CD implementation, or hands-on PII/RBAC/prompt-injection engineering has been established in the evidence collected.

---

# Evidence, confidentiality and accuracy notes

1. **Public evidence:** The Cancer Diagnosis project and six independent AI projects have public GitHub repositories. Two independent projects also have live Streamlit demos.
2. **Confidential client projects:** Optum and Fractal client projects are described using high-level information approved for disclosure. No proprietary source code, internal screenshots, employee data, clinical data, client names or confidential documents are included.
3. **Ownership:** Each case study distinguishes personal implementation, joint architecture, team implementation and work owned by other teams.
4. **POC versus production:** Clinical Literature RAG and AI PMO are described as POC work. HR Self-Service AI Agent is described as production. AutoML is an AWS-deployed prototype/demo. GraphRAG is an experimental implementation that did not meet expectations.
5. **Metrics:** Approximate and candidate-reported figures are labelled as such. Unknown model scores, dataset sizes and unverified performance improvements are omitted.
6. **No unsupported security claims:** This portfolio does not claim that I personally implemented PII masking, RBAC, prompt-injection protection, fairness evaluation or formal GDPR controls.

## Contact

**Subham Sarkar**  
Senior Data Scientist | Senior Agentic AI Engineer positioning  
Bengaluru, India  

- **Email:** [kingsubham27@gmail.com](mailto:kingsubham27@gmail.com)
- **LinkedIn:** [linkedin.com/in/subham-sarkar-4224aa147](https://www.linkedin.com/in/subham-sarkar-4224aa147/)
- **GitHub:** [github.com/SubhamIO](https://github.com/SubhamIO)

---

*Master portfolio | Prepared December 2026. This is the role-neutral source version. For a specific job description, reorder and tailor the relevant case studies while preserving exact facts, dates, metrics, links, ownership boundaries and evidence qualifications.*
