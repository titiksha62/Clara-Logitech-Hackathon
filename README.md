# Clara — Women's Mental Health Navigation Assistant

> A privacy-conscious, multilingual GenAI health-navigation prototype designed to help women understand mental-wellbeing concerns, identify an appropriate next step, and prepare for conversations with qualified healthcare professionals.

[![AWS](https://img.shields.io/badge/AWS-PartyRock-orange?logo=amazonaws)](https://partyrock.aws/)
[![Generative AI](https://img.shields.io/badge/Generative%20AI-Amazon%20Bedrock-purple)](https://aws.amazon.com/bedrock/)

---

## 🔗 Live Demo

**AWS PartyRock:**  
https://partyrock.aws/u/titikshabhavsar/R3HKOFVKf/Clara

> The application is hosted on AWS PartyRock. Access to the live app may depend on PartyRock's current sharing/access requirements.

---

## 📌 Overview

**Clara** is a GenAI-powered mental-health navigation prototype created for the **Women Who Master Hackathon 2026 — Logitech × Aspire for Her**.

The project focuses on the problem of women being unsure whether a mental-wellbeing concern is important enough to seek help for, what their symptoms or feelings might mean, and what they should discuss with a healthcare professional.

Rather than attempting to diagnose a condition, Clara is designed around **health navigation**:

- helping users describe what they are experiencing,
- translating complex concepts into understandable language,
- providing general mental-health education,
- identifying an appropriate level of support,
- preparing questions for a healthcare provider or therapist,
- providing a conversational navigation experience,
- supporting multiple languages, and
- applying a privacy-filtering step before downstream guidance is generated.

The goal is to help a user move from:

> **"I don't know whether this matters."**

towards:

> **A clearer understanding → an appropriate next step → questions to ask → a safe escalation path when necessary.**

---

## 🎯 Problem Statement

The hackathon challenge, **"Health: From Confusion to the Right Next Step,"** asks participants to design a multilingual, privacy-conscious GenAI health-navigation solution for women.

The challenge specifically emphasizes:

- collecting the minimum necessary information,
- converting medical language into understandable language,
- distinguishing general education from diagnosis,
- detecting red-flag situations and escalating appropriately,
- helping users prepare questions or a summary for a consultation,
- handling uncertainty, privacy and sensitive information, and
- supporting different language or literacy needs.

An important boundary in the challenge is that participants **do not need to build a diagnostic tool**. The intended value is trustworthy health navigation.

---

## 💡 Our Solution

Clara uses a sequence of AI-powered components to turn a user's description of their mental-wellbeing concern into structured, supportive guidance.

### Core flow

```text
User describes concern
        │
        ▼
┌───────────────────────┐
│    Privacy Filter     │
│  Redacts PII /        │
│  sanitizes the input  │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│ Mental Health         │
│ Education & Guidance  │
└───────────┬───────────┘
            │
       ┌────┴─────┐
       ▼          ▼
┌─────────────┐ ┌─────────────────┐
│ Questions   │ │ Navigation Chat │
│ for Doctor  │ │                 │
└─────────────┘ └─────────────────┘
```

### Placeholder — Architecture Diagram

> **[DIAGRAM PLACEHOLDER]**  
> Replace this section with a polished architecture/workflow diagram, e.g. `docs/architecture.png`.

`![Clara Architecture](docs/architecture.png)`

---

# ✨ Key Features

## 1. Privacy Filtering

Before the user's information is used for downstream guidance, Clara includes a dedicated **Privacy Filter**.

The filter is instructed to identify and redact personally identifiable information such as:

- names,
- specific locations,
- phone numbers,
- email addresses,
- workplace names, and
- other identifying information.

The sanitized content is then passed to the guidance components.

**Important:** this is a prototype-level privacy-filtering mechanism and should not be interpreted as a guarantee of complete privacy or anonymization.

---

## 2. Mental Health Education & Guidance

The main guidance component is designed to:

1. acknowledge the user's experience,
2. explain relevant concepts in accessible language,
3. provide general mental-health education,
4. explicitly distinguish education from diagnosis, and
5. guide the user toward an appropriate next step.

The component is instructed not to present itself as a medical professional or diagnose the user.

---

## 3. Consultation Preparation

Clara includes a dedicated **Questions for Your Doctor** component.

Based on the sanitized concern, it generates **3–5 practical questions** that a user can take to a healthcare provider or therapist.

This is intended to make the user an active participant in their own healthcare conversation rather than simply giving them an AI-generated conclusion.

---

## 4. Conversational Mental Health Navigation

The **Mental Health Navigation Chat** provides an interactive follow-up experience.

It is designed to:

- respond empathetically,
- remain concise,
- provide one actionable coping strategy,
- suggest one practical next step or resource,
- avoid diagnosis, and
- switch to escalation guidance when the conversation indicates severe distress, self-harm, domestic abuse, or immediate danger.

---

## 5. Multilingual Support

Users can select their preferred language before receiving guidance.

The PartyRock app currently provides options including:

- English
- Hindi
- Marathi
- Spanish
- French
- Arabic
- Portuguese
- Swahili
- Mandarin Chinese
- German
- Thai

The guidance components are instructed to respond in the selected language.

This allows the same navigation experience to be used by people with different language preferences.

---

## 6. Optional Context

The user can optionally provide additional background such as:

- recent life changes,
- stress triggers,
- sleep difficulties,
- physical symptoms, or
- other relevant context.

The app also provides an optional document upload area for notes or summaries.

The additional information is not mandatory, keeping the primary interaction relatively lightweight.

---

## 7. Supportive Visual Experience

Clara includes a generated abstract visual based on the sanitized emotional tone of the user's input.

The visual is intentionally abstract and calming rather than attempting to represent the user, a diagnosis, or a specific medical condition.

---

# 🧠 AI Architecture

Clara is built as a no-code/low-code generative AI application using **AWS PartyRock**, with Amazon Bedrock foundation models configured for different tasks.

### Components

| Component | Model / Technology | Purpose |
|---|---|---|
| Privacy Filter | Anthropic Claude 4.5 Haiku via Amazon Bedrock | Sanitizes user-provided information |
| Mental Health Education & Guidance | Anthropic Claude 4.6 Sonnet via Amazon Bedrock | Provides structured education and next-step guidance |
| Questions for Your Doctor | Anthropic Claude 4.6 Sonnet via Amazon Bedrock | Generates consultation questions |
| Mental Health Navigation Chat | Anthropic Claude 4.6 Sonnet via Amazon Bedrock | Provides conversational navigation |
| Supportive Visual | Stable Image Core v1.1 via Amazon Bedrock | Generates an abstract calming visual |
| App Interface / Orchestration | AWS PartyRock | Connects inputs, prompts, models and outputs |

---

# 🔄 How the Application Works

### Step 1 — User shares a concern

The user describes what they have been experiencing in their own words.

The app does not require the user to already know medical terminology.

### Step 2 — Language selection

The user selects their preferred language.

### Step 3 — Optional context

The user can add additional context or upload notes if they believe it is relevant.

### Step 4 — Privacy filtering

The submitted information passes through the Privacy Filter.

Its role is to remove identifying information before the content is used by the downstream guidance components.

### Step 5 — Education and guidance

The sanitized concern is passed to the mental-health education component.

The response is structured into:

- understanding the user's experience,
- general education,
- the right next step, and
- a supportive closing.

### Step 6 — Consultation preparation

The app generates practical questions that can be taken to a healthcare professional or therapist.

### Step 7 — Follow-up conversation

The user can continue the interaction through the Mental Health Navigation Chat.

The chat is designed to provide concise support and redirect situations requiring professional or urgent assistance toward appropriate escalation.

---

# 🎯 Mapping to the Hackathon Requirements

| Problem Statement Requirement | Clara's Implementation |
|---|---|
| Collect minimum necessary information | Primary concern is the main required input; additional context and documents are optional |
| Convert medical language into understandable language | Education component explains concepts in plain, accessible language |
| Distinguish education from diagnosis | Guidance explicitly states that the output is general education and not a medical diagnosis |
| Detect red-flag situations and escalate | Chat instructions include escalation behavior for severe distress, self-harm, domestic abuse and immediate danger |
| Prepare questions for a consultation | Dedicated Questions for Your Doctor component generates 3–5 questions |
| Handle uncertainty, privacy and sensitive information | Privacy Filter sanitizes identifying information before downstream guidance |
| Support different language needs | User-selectable multilingual responses including English, Hindi and Marathi |

---

# 🛠️ Technology Stack

### AI / Cloud

- **AWS PartyRock**
- **Amazon Bedrock**
- **Anthropic Claude**
  - Claude 4.6 Sonnet
  - Claude 4.5 Haiku
- **Stable Image Core v1.1**

### Application Approach

- No-code / low-code generative AI application
- Prompt-based component orchestration
- Structured AI outputs
- Multilingual prompt conditioning
- Privacy-filtering pipeline

---

# 📸 Screenshots

### Placeholder — App Overview

> **[IMAGE PLACEHOLDER 1]**  
> Replace with a screenshot showing the overall Clara interface.

`![Clara App Overview](screenshots/app-overview.png)`

---

### Placeholder — Guidance / Navigation Experience

> **[IMAGE PLACEHOLDER 2]**  
> Replace with a screenshot showing the generated guidance, consultation questions, or navigation chat.

`![Clara Guidance and Navigation](screenshots/guidance.png)`

---

# 📂 Repository Structure

```text
Clara-Logitech-Hackathon/
│
├── README.md
├── LICENSE
│
├── app/
│   ├── app-link.txt
│   └── partyrock-app.json
│
├── presentation/
│   └── WWM26-MUM-G-T044-M02_TitikshaBhavsar_Submission.pdf
│
├── screenshots/
│   ├── Screenshot 2026-08-10 224518.png
│   ├── Screenshot 2026-08-10 224532.png
│   ├── Screenshot 2026-08-10 224557.png
│   ├── Screenshot 2026-08-10 224610.png
│   └── Screenshot 2026-08-10 224752.png
│
└── docs/
    └── Problem Statements & Template/
        ├── 1st Problem Statement.docx.pdf
        ├── 2nd Problem Statement.docx.pdf
        ├── 3rd Problem Statement.docx.pdf
        ├── 4th Problem Statement.docx.pdf
        └── AFH Hackathon Presentation.pptx
```

---

# 📁 Project Files

### `app/partyrock-app.json`

Contains the exported PartyRock application configuration, including:

- widget definitions,
- input fields,
- model selections,
- prompts,
- language options,
- privacy-filter instructions,
- guidance logic, and
- chat configuration.

### `app/app-link.txt`

Contains the link to the live PartyRock application.

### `presentation/`

Contains the project submission/presentation material prepared for the hackathon.

### `screenshots/`

Contains screenshots of the PartyRock application and its outputs.

### `docs/`

Contains the hackathon problem statements and presentation source material for reference.

---

# 🏆 Hackathon

**Women Who Master Hackathon 2026**

**Organized / associated with:** Logitech × Aspire for Her

**Problem Statement:**  
**Health — From Confusion to the Right Next Step**

The challenge emphasizes trustworthy health navigation rather than diagnosis. Clara was developed as a prototype addressing this direction through multilingual mental-health education, privacy filtering, consultation preparation and escalation-aware navigation.

---

# 🚀 Future Improvements

Clara is a hackathon prototype and can be extended substantially.

### 1. Stronger clinical safety layer

Introduce a dedicated safety/triage layer that can more systematically identify high-risk situations and route users toward appropriate professional or emergency resources.

### 2. Localized escalation resources

Provide location-aware, verified emergency and mental-health resources instead of relying only on generic escalation instructions.

### 3. Better privacy architecture

Move beyond prompt-based redaction toward a stronger privacy architecture with formal data-minimization, retention and security controls.

### 4. Evidence-backed information

Connect educational responses to carefully selected, authoritative medical sources and provide citations where appropriate.

### 5. Accessibility improvements

Add support for:

- simpler reading modes,
- voice input/output,
- accessibility-friendly layouts,
- additional regional languages, and
- low-literacy interaction patterns.

### 6. Personalized conversation summaries

Generate a concise, user-controlled summary that can be reviewed and edited before being shared with a healthcare professional.

### 7. Evaluation and testing

Evaluate the system using structured test cases covering:

- ordinary wellbeing concerns,
- ambiguous symptoms,
- severe distress,
- self-harm indicators,
- sensitive personal information,
- multilingual inputs, and
- attempts to obtain a diagnosis.

---

# ⚠️ Important Disclaimer

**Clara is a hackathon prototype for health education and navigation. It is not a diagnostic tool, does not replace a qualified healthcare professional, and should not be used as a substitute for professional medical or mental-health care.**

AI-generated information can be incomplete or incorrect. Users should seek professional or urgent care when appropriate, particularly in situations involving immediate danger or severe distress.

---

# 👩‍💻 Project

**Project:** Clara  
**Hackathon:** Women Who Master Hackathon 2026  
**Focus:** Women's Mental Health & GenAI Health Navigation  
**Platform:** AWS PartyRock  
**Repository:** `Clara-Logitech-Hackathon`

---

## 📚 Reference Material

- [Live PartyRock Application](https://partyrock.aws/u/titikshabhavsar/R3HKOFVKf/Clara)
- Hackathon problem statements — available under `docs/`
- Hackathon presentation — available under `presentation/`

---

<p align="center">
  Built as a hackathon prototype exploring trustworthy, privacy-conscious and multilingual GenAI health navigation.
</p>
