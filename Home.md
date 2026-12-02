<html>
<body>
<!--StartFragment--><h1><span>MedLink Voice Agent — Documentation</span></h1><blockquote><p><span>Bridging the healthcare accessibility gap through multilingual, phone-based artificial intelligence.</span></p></blockquote><h2><span>Welcome to MedLink</span></h2><p><span>MedLink is a multilingual AI-powered healthcare voice assistant designed to make preliminary healthcare guidance accessible to rural and underserved communities across India.</span></p><p><span>Unlike conventional digital healthcare platforms that require smartphones, internet connectivity or mobile applications, MedLink operates through ordinary telephone calls, making it accessible through feature phones and landlines.</span></p><p><span>The system combines conversational AI, real-time speech processing, structured clinical knowledge and deterministic safety mechanisms to provide preliminary symptom assessment, self-care guidance and escalation recommendations.</span></p><h2><span>Project at a Glance</span></h2>
Parameter | Details
-- | --
Project | MedLink Voice Agent
Domain | AI, Healthcare and Accessibility
Primary Language | Python
Voice Infrastructure | LiveKit
AI Provider | Sarvam AI
Supported Languages | 6
Unit and Integration Tests | 438
Conversation Simulation Scenarios | 16
Triage Presentations | 22
Structured OTC Formulary | 20 medicines
Database | PostgreSQL and Firebase Firestore
Deployment | Docker
License | MIT
Project Status | Functional research prototype

<h2><span>Quick Start</span></h2><p><span>Clone the repository:</span></p><p><code><span>git clone https://github.com/dharanishvijayakumar7-lgtm/medlink-voice-agent.git</span></code></p><p><span>Navigate to the project directory and install dependencies:</span></p><p><code><span>uv sync</span></code></p><p><span>Configure the required LiveKit and Sarvam AI credentials in </span><code><span>.env.local</span></code><span>.</span></p><p><span>Run the agent in console mode:</span></p><p><code><span>uv run python src/agent.py console</span></code></p><p><span>Run the development worker:</span></p><p><code><span>uv run python src/agent.py dev</span></code></p><p><span>Run the production worker:</span></p><p><code><span>uv run python src/agent.py start</span></code></p><p><span>Execute the automated test suite:</span></p><p><code><span>uv run pytest</span></code></p><h2><span>Testing and Validation</span></h2><p><span>The documented test suite includes 438 automated tests, covering:</span></p><ul><li><p><span>Clinical knowledge retrieval.</span></p></li><li><p><span>Medicine safety filtering.</span></p></li><li><p><span>Severity scoring and workflow routing.</span></p></li><li><p><span>Multilingual text processing.</span></p></li><li><p><span>Prompt-injection protection.</span></p></li><li><p><span>Audio processing.</span></p></li><li><p><span>Database operations and consent.</span></p></li><li><p><span>Firestore export.</span></p></li></ul><p><span>An additional 16 LLM conversation simulation scenarios evaluate conversational behavior and safety-related responses.</span></p><p><span>The reported automated test results are from September 23, 2026, and do not constitute clinical validation.</span></p><h2><span>Current Limitations</span></h2><p><span>MedLink remains a research and engineering prototype.</span></p><ul><li><p><span>Clinical knowledge and medicine data require licensed clinician and pharmacist review.</span></p></li><li><p><span>Deterministic emergency red-flag detection is implemented and tested but currently disabled in the live conversation path.</span></p></li><li><p><span>The current telephony demonstration uses a US-based phone number.</span></p></li><li><p><span>Real-call audio verification of the replacement phone number remains pending.</span></p></li><li><p><span>Production-level privacy and access controls require further development.</span></p></li><li><p><span>Healthcare provider lookup, SMS notifications and direct doctor handoffs are not currently implemented.</span></p></li></ul><h2><span>Medical Disclaimer</span></h2><p><span>MedLink is an experimental AI healthcare assistant, not a medical professional or a substitute for clinical diagnosis, treatment or emergency medical services.</span></p><p><span>The system must undergo appropriate clinical validation, safety review and privacy improvements before being used in real-world patient care.</span></p><h2><span>Author</span></h2><p><strong><span>Dharanish Vijayakumar</span></strong></p><p><span>Project: MedLink Voice Agent</span></p><p><a href="https://github.com/dharanishvijayakumar7-lgtm/medlink-voice-agent"><span>GitHub Repository</span></a></p><h2><span>License</span></h2><p><span>This project is distributed under the MIT License.</span></p><div><hr></div><p><em><span>Making healthcare information more accessible through voice, language and responsible artificial intelligence.</span></em></p><!--EndFragment-->
</body>
</html># MedLink Voice Agent — Documentation

> Bridging the healthcare accessibility gap through multilingual, phone-based artificial intelligence.

## Welcome to MedLink

MedLink is a multilingual AI-powered healthcare voice assistant designed to make preliminary healthcare guidance accessible to rural and underserved communities across India.

Unlike conventional digital healthcare platforms that require smartphones, internet connectivity or mobile applications, MedLink operates through ordinary telephone calls, making it accessible through feature phones and landlines.

The system combines conversational AI, real-time speech processing, structured clinical knowledge and deterministic safety mechanisms to provide preliminary symptom assessment, self-care guidance and escalation recommendations.

## Project at a Glance

| Parameter | Details |
|---|---|
| Project | MedLink Voice Agent |
| Domain | AI, Healthcare and Accessibility |
| Primary Language | Python |
| Voice Infrastructure | LiveKit |
| AI Provider | Sarvam AI |
| Supported Languages | 6 |
| Unit and Integration Tests | 438 |
| Conversation Simulation Scenarios | 16 |
| Triage Presentations | 22 |
| Structured OTC Formulary | 20 medicines |
| Database | PostgreSQL and Firebase Firestore |
| Deployment | Docker |
| License | MIT |
| Project Status | Functional research prototype |

## Problem Statement

Accessing preliminary healthcare guidance remains challenging for individuals in rural and underserved communities due to barriers such as:

- Limited smartphone and internet accessibility.
- Language barriers in digital healthcare platforms.
- Limited access to healthcare professionals.
- Difficulty understanding the seriousness of symptoms.
- Lack of accessible preliminary healthcare information.
- Dependence on unverified sources for medical guidance.

MedLink explores a voice-first approach to addressing these challenges without requiring users to install applications or operate complex digital interfaces.

## Project Objectives

- Enable healthcare guidance through ordinary telephone calls.
- Support conversations in multiple Indian languages.
- Perform structured symptom assessment.
- Separate conversational intelligence from safety-critical decision-making.
- Provide safety-filtered OTC and home-care information where appropriate.
- Identify situations requiring professional medical attention.
- Maintain consent-aware healthcare records.
- Reduce technological and linguistic barriers to healthcare accessibility.

## Core Features

### 1. Voice-First Accessibility

Users interact with the system through natural speech over an ordinary telephone call without requiring a smartphone or mobile data connection.

### 2. Multilingual Conversational AI

MedLink supports:

| Language | Language Code |
|---|---|
| English | `en-IN` |
| Hindi | `hi-IN` |
| Tamil | `ta-IN` |
| Telugu | `te-IN` |
| Kannada | `kn-IN` |
| Malayalam | `ml-IN` |

The system also supports code-mixed speech, automatic speech-language detection and conversational language switching.

### 3. Multi-Agent Architecture

MedLink divides the healthcare conversation into four specialized agents:

- **Intake Agent:** Understands the caller's primary concern.
- **Triage Agent:** Collects relevant symptom information.
- **Recommendation Agent:** Provides safety-filtered guidance.
- **Escalation Agent:** Directs callers towards professional medical assistance.

Each agent operates with a focused set of responsibilities and shares structured session state.

### 4. Deterministic Safety Engine

MedLink separates natural language generation from safety-critical decisions.

The LLM manages the conversation, while deterministic Python components handle severity scoring, urgency classification, medicine selection, contraindication filtering and output guardrails.

### 5. Clinical Knowledge Retrieval

The system uses a structured triage knowledge base and curated OTC formulary supported by BM25 retrieval and multilingual symptom aliases.

Medicine recommendations are filtered against patient context, age restrictions, contraindications, interactions and other safety constraints.

### 6. Real-Time Audio Processing

MedLink incorporates multiple voice engineering mechanisms:

- Semantic turn detection.
- Background noise cancellation.
- Speakerphone echo filtering.
- Adaptive interruption handling.
- Audio loudness normalization.
- Streaming speech recognition and synthesis.

These components improve conversational quality over telephone connections.

### 7. Healthcare Data Management

Optional PostgreSQL persistence and Firebase Firestore integration support structured call summaries, patient history, consent tracking and mobile application synchronization.

## System Architecture

The system follows a real-time speech-to-speech architecture:

**Caller → LiveKit Telephony → Audio Processing → Sarvam Speech-to-Text → Multi-Agent Workflow → Safety Guardrails → Sarvam Text-to-Speech → Caller**

Structured call information can optionally be persisted in PostgreSQL and exported to Firebase Firestore at the end of a session.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Agent Framework | LiveKit Agents |
| Telephony | LiveKit SIP |
| Speech Recognition | Sarvam Saaras v3 Realtime |
| Large Language Model | Sarvam 105B Conversations |
| Speech Synthesis | Sarvam Bulbul v3 |
| Knowledge Retrieval | BM25 |
| Noise Cancellation | ai-coustics |
| Audio Processing | NumPy |
| Relational Database | PostgreSQL 16 |
| Cloud Database | Firebase Firestore |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Package Management | uv |
| Testing | Pytest |
| Containerization | Docker |
| CI/CD | GitHub Actions |

## Engineering Philosophy

MedLink is built around the following principles:

- **Accessibility first:** Healthcare information should not depend on smartphone ownership.
- **Language inclusivity:** Users should be able to communicate in familiar languages.
- **Safety by design:** Safety-critical decisions should not rely exclusively on generative AI.
- **Modular architecture:** Individual system components should be independently maintainable and testable.
- **Privacy awareness:** Healthcare information should be handled through explicit consent and appropriate data protection mechanisms.
- **Reproducibility:** Dependencies, configurations and deployment environments should remain consistent.

## Documentation Index

| Wiki Page | Description |
|---|---|
| [[Project Overview]] | Motivation, objectives and project scope |
| [[System Architecture]] | Architecture diagrams and component interactions |
| [[Technology Stack]] | Frameworks, libraries and AI infrastructure |
| [[Agent Workflow]] | Multi-agent conversation lifecycle |
| [[Multilingual Support]] | Language detection and switching |
| [[Clinical Safety and Guardrails]] | Safety controls and known limitations |
| [[Knowledge Base and Medicine Engine]] | Retrieval and medicine filtering |
| [[Voice and Audio Engineering]] | Speech processing and audio optimization |
| [[Telephony Integration]] | Phone connectivity and SIP configuration |
| [[Database and Privacy]] | Data models, encryption and consent |
| [[Installation and Configuration]] | Development environment setup |
| [[Deployment Guide]] | Docker and production configuration |
| [[Testing and Validation]] | Automated tests and LLM simulations |
| [[Repository Structure]] | Codebase and module organization |
| [[Limitations and Future Roadmap]] | Development gaps and planned improvements |

## Quick Start

Clone the repository:

`git clone https://github.com/dharanishvijayakumar7-lgtm/medlink-voice-agent.git`

Navigate to the project directory and install dependencies:

`uv sync`

Configure the required LiveKit and Sarvam AI credentials in `.env.local`.

Run the agent in console mode:

`uv run python src/agent.py console`

Run the development worker:

`uv run python src/agent.py dev`

Run the production worker:

`uv run python src/agent.py start`

Execute the automated test suite:

`uv run pytest`

## Testing and Validation

The documented test suite includes 438 automated tests, covering:

- Clinical knowledge retrieval.
- Medicine safety filtering.
- Severity scoring and workflow routing.
- Multilingual text processing.
- Prompt-injection protection.
- Audio processing.
- Database operations and consent.
- Firestore export.

An additional 16 LLM conversation simulation scenarios evaluate conversational behavior and safety-related responses.

The reported automated test results are from September 23, 2026, and do not constitute clinical validation.

## Current Limitations

MedLink remains a research and engineering prototype.

- Clinical knowledge and medicine data require licensed clinician and pharmacist review.
- Deterministic emergency red-flag detection is implemented and tested but currently disabled in the live conversation path.
- The current telephony demonstration uses a US-based phone number.
- Real-call audio verification of the replacement phone number remains pending.
- Production-level privacy and access controls require further development.
- Healthcare provider lookup, SMS notifications and direct doctor handoffs are not currently implemented.

## Medical Disclaimer

MedLink is an experimental AI healthcare assistant, not a medical professional or a substitute for clinical diagnosis, treatment or emergency medical services.

The system must undergo appropriate clinical validation, safety review and privacy improvements before being used in real-world patient care.

## Author

**Dharanish Vijayakumar**

Project: MedLink Voice Agent

[[GitHub Repository](https://github.com/dharanishvijayakumar7-lgtm/medlink-voice-agent)](https://github.com/dharanishvijayakumar7-lgtm/medlink-voice-agent)

## License

This project is distributed under the MIT License.

---

*Making healthcare information more accessible through voice, language and responsible artificial intelligence.*