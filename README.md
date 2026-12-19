# Gali - a Hebrew health information chatbot for two research projects

**Gali** is a Hebrew LLM chatbot that gives general health information from a knowledge base curated by physicians. It is a research tool: it does not diagnose, recommend treatment or replace the medical team. It serves two separate research projects:

- **Gali 1** - a study at the Obstetrics and Gynecology department of Wolfson Medical Center, for women after an induced termination of pregnancy or a missed miscarriage. Live, and in its first third.
- **Gali 2** - a study for teenage girls, a collaboration between Tel-Hai College, Holon Municipality and Wolfson Medical Center. In development.

> The source code is private and belongs to the hospital. This page describes the system, the engineering decisions behind it and its results.

<p align="center">
  <img src="gali-overview.gif" alt="Overview video" width="85%">
  <br>
  <sub><a href="gali-overview.mp4">Watch in full quality</a></sub>
</p>


**Role:** co-author of the Gali 1 study, and sole developer - backend, frontend, infrastructure, security, validation tooling and deployment. The system architecture is by the hospital's software architect; clinical content and rulings by the department's physicians.

**Stack:** Serverless RAG on AWS Bedrock · Claude Sonnet 4.5 with Claude Haiku 4.5 fallback · Bedrock Knowledge Bases · Lambda - Python 3.12 · API Gateway · DynamoDB · S3 · EventBridge · SES · CloudWatch · SAM · React 19 · TypeScript · Vite · Tailwind · AWS Amplify

---

## The problem it solves

**Every hospital treats differently.** Treatment protocols for medical abortion and missed miscarriage vary from one hospital to another. A Wolfson patient who asks a general-purpose AI will most likely get an answer that does not match her own treatment protocol. Gali answers from the department's own protocols only.

**The challenge is sensitivity.** Gali has to give general information without diagnosing, and to contain and offer emotional support without crossing the boundaries of treatment. It must also recognise a red flag and send the patient to the ER, never invent a drug, a dose or a phone number, and behave the same way every time so physicians can validate it.

## By the numbers

| | |
|---|---|
| **100** | patients planned for the clinical study, **37** enrolled at the preliminary report |
| **380** | validation questions, each reviewed by two physicians |
| **20 of 20** | holdout cases needing an ER referral or an ER clarifying question caught, **0** critical misses |
| **3.6%** | over-escalation rate on the holdout |
| **2** | model calls per patient turn, every other step deterministic code |
| **24 h** | conversation retention, then automatic deletion |
| **800+** | automated tests |

## Status

| | |
|---|---|
| **Gali 1** | Wolfson OB/GYN study, for women after an induced termination of pregnancy or a missed miscarriage. In the first third of a Helsinki-approved prospective clinical study; by its end, 100 patients will have used Gali |
| **Gali 2** | A study for teenage girls by Tel-Hai College, Holon Municipality and Wolfson Medical Center. In development - non-diagnostic information on puberty, anatomy, the gynecological exam, contraception and STIs |
| **Shared platform** | One backend serving both assistants, each with its own site, knowledge base, conversations and safety rules |

<p align="center">
  <img src="gali-desktop.png" alt="Gali opening screen on desktop" width="78%">
  &nbsp;
  <img src="gali-mobile.png" alt="Gali opening screen on mobile" width="19%">
</p>

## Preliminary clinical results

From the study's preliminary results abstract, *"Feasibility, Usability, and Patient Satisfaction with an AI-Based Digital Assistant for Medical Abortion and Medical Management of Missed Miscarriage: Preliminary Results"*:

- **37** patients enrolled, **12** completed the follow-up questionnaire
- **87.5%** of users reported ease of use
- **75%** found the information useful, **75%** were satisfied and **75%** used Gali repeatedly
- Users' understanding of what to expect rose from **4.00 to 4.63**

The study is ongoing; larger-scale evaluation is planned.

---

## Architecture

```mermaid
flowchart LR
    U[Patient] --> FE[React site<br/>AWS Amplify]
    FE -->|HTTPS| API[API Gateway]
    API --> CHAT[Chat Lambda]
    API --> HIST[History Lambda]
    CHAT --> CLS[Safety classifier<br/>Claude on Bedrock]
    CHAT --> KB[Bedrock Knowledge Base<br/>multilingual embeddings]
    CHAT --> GEN[Answer model<br/>Claude Sonnet, Haiku fallback]
    CHAT --> DDB[(DynamoDB<br/>24h TTL)]
    HIST --> DDB
    S3[(S3<br/>physician-curated documents)] -->|upload triggers ingestion| KB
    SCH[EventBridge nightly] --> EXP[Export Lambda] --> SES[SES research export]
```

Fully serverless: no server to maintain, conversations expire automatically after 24 hours, and a nightly export sends the day's conversations to the research team, deleting them only after a confirmed send.

## RAG on Bedrock

Both Galis run on a fully serverless architecture and answer through retrieval-augmented generation on AWS Bedrock:

- **Source documents** approved by the physicians live in S3, and every upload triggers ingestion into a **Bedrock Knowledge Base**.
- **Embeddings:** Cohere Embed Multilingual v3 at 1024 dimensions, with hierarchical chunking of about 500-token parent chunks and 150-token child chunks, stored in a **vector database**.
- **Retrieval:** each answer is generated from the passages found by vector search, passed to the model as data, separate from its instructions.
- **Isolation:** each assistant has its own Knowledge Base and vector store, so Gali 2 never retrieves Gali 1's content.

## The answer pipeline

Every patient message goes through seven steps. Only two of them call a model; the rest are deterministic code, which is what makes the system testable.

```mermaid
flowchart LR
    O[1 Observe<br/>LLM classifier] --> D[2 Decide<br/>rules to contract]
    D --> R[3 Retrieve<br/>vector search]
    R --> G[4 Generate<br/>LLM within contract]
    G --> S[5 Scrub<br/>remove forbidden content]
    S --> RE[6 Render<br/>fill approved contacts]
    RE --> V[7 Verify<br/>output matches contract]
```

- **One decision, made once.** Step 2 turns the classifier's facts into a single contract: what the answer must and must not contain. Everything after it obeys the contract and cannot re-decide.
- **The model never writes a phone number or a link.** It writes a placeholder, and code fills in only the contacts the contract allows.
- **Verification is a separate step.** A mismatch between the contract and the rendered answer is logged as a defect and removed.

## Safety and validation

- **Four-tier safety classifier** - ER referral, clarify-then-ER, soft referral and information - and any classifier error fails safe to ER.
- On a frozen holdout set never used for tuning: **100% recall on cases requiring an ER referral or an ER clarifying question, 20 of 20**, zero critical misses and a **3.6%** over-escalation rate.
- **380-question validation bank**, reviewed independently by two physicians, submitted to the hospital's Helsinki ethics committee and approved.
- Clinical corrections are made in the knowledge base source documents and re-ingested, never patched into prompts, so there is one source of truth for clinical content.
- PII is scrubbed before anything is stored, input is sanitized and every response passes output guardrails.
- **800+ automated tests**, including a frozen behaviour test proving the live assistant's answers are unchanged by platform work.

## From one assistant to a platform

Gali started as a low-code prototype, became a FastAPI proof of concept, and was rebuilt on the serverless architecture above. To launch Gali 2 without risking the live study, the backend was refactored to serve several assistants:

```mermaid
flowchart LR
    S1[Gali 1 site] -->|project id + secret| API[One API]
    S2[Gali 2 site] -->|project id + secret| API
    API --> P1[Gali 1<br/>KB · table · rules]
    API --> P2[Gali 2<br/>KB · table · stricter rules]
    API -. unknown or mismatched project .-> X[403]
```

- Each request names its project in a header and proves it with that project's secret; nothing else selects the project.
- Each project has its own knowledge base, conversation table, nightly export, decision tree, prompts and contacts.
- Gali 2's users are minors, so its safety rules are stricter.
- The research deployment is never touched while the study runs.

