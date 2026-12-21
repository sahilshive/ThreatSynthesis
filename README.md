# ThreatSynthesis

'### AI-Assisted Public Safety & Fraud Intelligence Workbench

An integrated platform for analysing suspicious communications, screening currency images, exploring potential fraud networks, and bringing disconnected risk signals into a shared intelligence view.

**Developed for the ET AI Hackathon 2.0 — The Economic Times**

*Challenge: AI for Digital Public Safety — Counterfeiting, Fraud & Digital Arrest Scams*

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API%20Backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent%20Workflows-3178C6?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-LLM%20Integration-FF6B35?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20Search-FF6B9D?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-Graph%20Analysis-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Image%20Analysis-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-User%20Interface-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

---

## Project Overview

Digital fraud is rarely confined to a single interaction. A suspicious message, an unfamiliar account, a questionable financial document, and a recurring contact number may each appear insignificant when examined independently. Their relationship can become much more meaningful when examined together.

ThreatSynthesis explores this problem through a modular intelligence architecture.

It combines language-model-assisted analysis, computer vision, graph-based relationship mapping, and geographic visualisation within one application. Each analytical workflow can operate independently while contributing relevant information to a shared intelligence layer.

The platform is designed to support two complementary activities:

- **Initial risk assessment:** Help users examine potentially fraudulent communications and suspicious currency images.
- **Investigation support:** Organise extracted entities, explore relationships between indicators, and review patterns across collected reports.

ThreatSynthesis is a hackathon-developed prototype and decision-support project, not an official government or law-enforcement system.

![ThreatSynthesis Project Preview](https://github.com/user-attachments/assets/4c3b00ce-5934-43c4-b987-fbb6509f3711)

## System Design

ThreatSynthesis follows a service-oriented architecture in which the interface, API layer, analytical workflows, and shared intelligence services have separate responsibilities.

Instead of forcing every request through one model, the system selects an appropriate processing path based on the type of input.

### Processing architecture

```mermaid
flowchart TB
    U["User / Analyst"] --> UI["Streamlit Application"]
    UI --> API["FastAPI Service Layer"]

    API --> R{"Request Classification"}

    R --> M["Communication Risk Analysis"]
    R --> C["Currency Image Screening"]
    R --> G["Entity & Network Analysis"]
    R --> GEO["Geographic Intelligence"]

    M --> V["Shared Intelligence Store"]
    C --> V
    G --> V
    GEO --> V

    G <--> N["Neo4j / NetworkX"]

    V --> X["Cross-Module Correlation"]
    X --> D["Intelligence Dashboard"]
    D --> UI
```

### Core processing stages

1. **Input handling:** Requests are received through the Streamlit interface or REST API.
2. **Domain-specific analysis:** The appropriate rule-based, computer-vision, language-model, or graph-processing workflow is executed.
3. **Structured output:** Results are organised into consistent data structures for downstream processing.
4. **Context retention:** Relevant information is stored in the shared vector intelligence layer.
5. **Relationship discovery:** Available indicators are compared to identify potentially related reports.
6. **Review and reporting:** Findings are presented through dashboards, visualisations, and downloadable reports.

This structure allows individual components to evolve without requiring a complete redesign of the application.

## Functional Capabilities

### 1. Communication Risk Assessment

The message-analysis workflow examines suspicious communications for common fraud and impersonation patterns.

A lightweight rule-based pre-classifier identifies obvious indicators before the request proceeds to semantic analysis using a Groq-hosted language model through a LangGraph workflow.

**Supported demonstration categories:**
- Digital arrest impersonation
- Fraudulent KYC requests
- Investment-related scams
- Fake employment offers
- Lottery and prize scams
- Identity impersonation
- Romance-related fraud

**Language coverage:** English, Hindi, Bengali, Tamil, and Telugu.

**Analysis outputs:**
- Categorised risk assessment
- Explanation of suspicious language and behavioural indicators
- Recommended protective actions
- Links to relevant official reporting resources
- Structured alert data for integration with the wider intelligence layer

The workflow is designed to combine deterministic checks with semantic reasoning instead of relying exclusively on an LLM response.

### 2. Currency Image Screening

An image-analysis workflow uses OpenCV to examine visual characteristics of uploaded currency images.

The implementation combines image quality assessment, feature extraction, rule-based screening, and additional reasoning where configured.

**Configured inspection areas:**

| Inspection | Purpose |
|---|---|
| Image quality | Determine whether the image is suitable for analysis |
| Aspect ratio | Examine dimensional consistency |
| Colour distribution | Identify unusual colour characteristics |
| Security thread region | Inspect the relevant image area |
| Serial number region | Examine visible serial-number features |
| Watermark region | Inspect the designated watermark area |
| Print sharpness | Evaluate visible printing characteristics |

**Possible outcomes:**
- GENUINE
- SUSPECT
- COUNTERFEIT
- INCONCLUSIVE

The module also includes a preliminary play-money screening mechanism.

Analysis results can be exported as PDF reports for review.

*Important: This is image-based screening, not an official banknote authentication service. Its results should not be used as definitive proof of currency authenticity.*

### 3. Fraud Entity & Network Analysis

This component converts information from structured evidence and free-text descriptions into a graph of potentially related entities.

Language-model-assisted extraction is used to identify relevant entities from unstructured narratives, followed by graph construction and relationship analysis.

**Entity categories include:**
- Telephone numbers
- Bank account identifiers
- Devices
- Victims
- Geographic locations

Graph processing uses connected-component analysis and betweenness centrality to explore clusters and relationships.

**Investigation export package:**

| Output | Format |
|---|---|
| Analytical report | PDF |
| Network visualisation | Interactive HTML |
| Extracted entity inventory | CSV |
| Structured analysis | JSON |
| Supporting manifest | Included in ZIP |

The export package is intended to make analytical findings easier to inspect, share, and review. It is not a forensic certification or a guarantee of legal admissibility.

### 4. Geographic Intelligence

The geographic interface presents configured fraud and counterfeit hotspot reference data alongside available incident information.

Its purpose is to provide spatial context to individual analytical results rather than treating every report as an isolated record.

**Current demonstration capabilities:**
- Geographic heatmap visualisation using PyDeck
- Configured hotspot reference data covering 15 locations
- Filtering by analytical module and risk level
- Geographic representation of available incident records

The included geographic dataset is a reference dataset, not a continuously verified real-time national crime feed.

### 5. Conversational Analysis Interface

A WhatsApp-inspired chat interface provides a familiar way to submit suspicious messages for assessment.

It communicates with the same underlying analysis service used by the main communication-risk workflow.

Features include:
- Chat-oriented interaction
- Backend-powered message analysis
- Demonstration conversations and sample inputs

This is a simulated messaging interface, not a live WhatsApp integration.

### 6. Unified Intelligence Dashboard

The dashboard brings together activity from the separate analytical workflows.

Its purpose is to make relationships between otherwise disconnected indicators easier to identify.

**Dashboard components:**
- Threat activity timeline
- Recent analysis feed
- Cross-module correlation alerts
- Module availability and health indicators
- Aggregated intelligence statistics

For example, a telephone number identified in a suspicious communication may also appear in a separately submitted network investigation. ThreatSynthesis can surface that overlap for further examination.

A correlation is an investigative lead, not proof that the reports are connected or that a particular person has committed a crime.

---

## Technical Architecture

| Component | Technology | Responsibility |
|---|---|---|
| Application interface | Streamlit | User interaction and dashboards |
| API layer | FastAPI | REST endpoints and request handling |
| Workflow orchestration | LangGraph | Multi-stage analytical pipelines |
| Language models | Groq API | Semantic analysis and entity extraction |
| Vector intelligence | ChromaDB | Context storage and similarity retrieval |
| Graph processing | Neo4j / NetworkX | Entity relationships and network analysis |
| Computer vision | OpenCV | Currency image feature inspection |
| Embeddings | HuggingFace all-MiniLM-L6-v2 | Text embeddings |
| Data validation | Pydantic | Structured request and response models |
| Document generation | ReportLab | PDF report generation |
| Network visualisation | NetworkX / PyVis | Interactive relationship graphs |
| Geographic visualisation | PyDeck | Spatial data presentation |

## Project Organisation

The current Python package retains the `sentinel` import path used by the application. ThreatSynthesis is the updated project branding; the internal package name has not been changed.

```text
repository/
│
├── sentinel/
│   ├── backend/
│   │   ├── api/                 # REST API handlers
│   │   ├── agents/              # LangGraph workflow definitions
│   │   ├── core/                # Shared configuration and services
│   │   ├── models/              # Pydantic data models
│   │   └── modules/
│   │       ├── scamwatch/
│   │       ├── currencyguard/
│   │       ├── fraudgraph/
│   │       ├── geointel/
│   │       ├── whatsapp/
│   │       └── intelligence/
│   │
│   ├── frontend/
│   │   ├── app.py
│   │   └── pages/
│   │
│   ├── data/                    # Reference data and sample inputs
│   ├── reports/                 # Generated analytical reports
│   ├── requirements.txt
│   └── .env.example
│
├── docker-compose.yml
└── test_all.py
```

## Installation & Local Execution

### Requirements

- Python 3.11 or newer
- Git
- A Groq API key
- Neo4j (optional; an in-memory graph fallback is available)

### 1. Clone the repository

Replace the placeholders with the GitHub account and repository containing this project.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### 2. Create a virtual environment

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r sentinel/requirements.txt
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r sentinel/requirements.txt
```

### 3. Configure environment variables

Copy the example configuration:

**Windows PowerShell:**

```powershell
Copy-Item sentinel/.env.example sentinel/.env
```

**Linux / macOS:**

```bash
cp sentinel/.env.example sentinel/.env
```

Edit `sentinel/.env`:

```env
GROQ_API_KEY=your_groq_api_key

# Optional Neo4j configuration
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_neo4j_password
```

Keep API keys and credentials private. Do not commit `.env` to a public repository.

### 4. Launch the application

Start the backend in the first terminal:

```bash
uvicorn sentinel.backend.main:app --reload --port 8000
```

Start the frontend in a second terminal:

```bash
streamlit run sentinel/frontend/app.py
```

Open the application:

**http://localhost:8501**

The backend is available on port `8000`.

If enabled in the FastAPI configuration, its interactive API documentation can be accessed at:

**http://localhost:8000/docs**

---

## REST API Reference

The current API implementation exposes the following principal routes:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/scamwatch/analyze` | Assess suspicious communications |
| GET | `/api/scamwatch/patterns` | Retrieve configured scam patterns |
| POST | `/api/currencyguard/analyze` | Screen currency images |
| GET | `/api/currencyguard/report/{id}` | Retrieve a currency report |
| POST | `/api/fraudgraph/analyze` | Analyse entity relationships |
| GET | `/api/fraudgraph/report/{id}` | Retrieve an investigation export |
| GET | `/api/geointel/hotspots` | Retrieve geographic reference data |
| POST | `/api/whatsapp/analyze` | Analyse chat-submitted messages |
| GET | `/api/intelligence/stats` | Retrieve aggregated statistics |
| GET | `/api/intelligence/recent` | Retrieve recent analytical activity |
| GET | `/api/intelligence/correlations` | Retrieve cross-module correlations |

Refer to the running API documentation for request schemas, response structures, and available parameters.

## Design Principles

### Efficient analysis pipelines

Deterministic checks are executed before more expensive model-based operations wherever practical. This reduces unnecessary LLM requests and makes processing behaviour easier to reason about.

### Separation of responsibilities

The interface, API handlers, analytical agents, data models, and storage services are maintained as distinct components.

### Shared analytical context

ChromaDB provides a common vector-based context layer for retrieving relevant information across workflows. This enables potential cross-module relationships to be surfaced without requiring every component to share the same processing logic.

### Resilient graph processing

Neo4j can be used for graph persistence, with NetworkX providing an in-memory alternative when the database service is unavailable.

### Structured data exchange

Pydantic models provide defined data contracts between application components, helping maintain consistent request and response structures.

### Graceful failure handling

Individual analytical workflows are designed to handle unavailable services and model failures through fallback behaviour where implemented.

---

## Testing & Evaluation

The repository includes an integration test entry point:

```bash
python test_all.py
```

The system's outputs should be assessed using representative test cases for each analytical workflow.

No independently validated production accuracy or false-positive benchmark is claimed in this README. Meaningful performance figures should be accompanied by a documented evaluation dataset, sample size, labelling method, and per-category results.

## Responsible Use & Current Limitations

ThreatSynthesis is an experimental decision-support platform. Its results require human interpretation and verification.

- **Scam classification:** Language-model outputs and risk scores are probabilistic. Legitimate communications may be flagged, and fraudulent messages may be missed.
- **Currency screening:** Image-based feature inspection cannot establish authenticity with the certainty of an authorised verification process.
- **Network analysis:** Shared identifiers and graph connections indicate possible relationships, not proof of common ownership or wrongdoing.
- **Geographic intelligence:** Hotspot reference data depends on the supplied dataset and should not be interpreted as a live or complete representation of national crime patterns.
- **Messaging integration:** The chat experience is simulated; it does not connect directly to WhatsApp or telecom infrastructure.
- **Advanced media detection:** Voice-spoofing and deepfake-image detection are not implemented as validated production classifiers.
- **External integrations:** Government and law-enforcement system integrations are not currently established.

### Data handling

Users should avoid entering sensitive real-world personal, financial, or investigative information into an untrusted demonstration environment. Storage, retention, and deletion behaviour depend on the application's configuration and deployment environment.

ThreatSynthesis does not replace official reporting channels, professional forensic examination, or decisions made by authorised investigators.

---

## Development Roadmap

Potential extensions include:

- Audio-based scam and voice-spoofing analysis
- Deepfake and manipulated-image screening
- OCR-assisted document extraction
- Live messaging-platform integrations
- Additional Indian-language support
- Event-driven notifications and WebSocket updates
- Better source attribution and evidence provenance
- Mobile-friendly citizen reporting interface
- More comprehensive evaluation datasets and model benchmarking

These items represent possible future development rather than currently available functionality.

## Contributing

Contributions, issue reports, and improvement suggestions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Make and test your changes.
4. Commit your work:

   ```bash
   git commit -m "Describe your changes"
   ```

5. Push the branch and open a Pull Request.

Please avoid including API keys, credentials, private datasets, or personal information in commits and issue attachments.

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for the applicable terms.

---

<div align="center">

### ThreatSynthesis

**Connecting signals. Exploring relationships. Supporting safer decisions.**

Developed for the ET AI Hackathon 2.0

*AI-assisted intelligence for digital public safety.*

</div>
