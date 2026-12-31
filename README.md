# CyberSentinel-AI

### Enterprise-Grade Multimodal Phishing Detection, Browser Security & Digital Forensics Platform

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Framework-Flask%203.x-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/ORM-Flask--SQLAlchemy-red)](https://flask-sqlalchemy.palletsprojects.com/)
[![Groq Cloud](https://img.shields.io/badge/AI%20Inference-Groq%20Cloud-F05A28)](https://groq.com/)
[![Chrome Extension](https://img.shields.io/badge/Chrome%20Extension-Manifest%20V3-4285F4?logo=google-chrome&logoColor=white)](https://developer.chrome.com/docs/extensions/)
[![Status](https://img.shields.io/badge/Status-Portfolio%20Project-blue)](#)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Chrome Extension Setup](#chrome-extension-setup)
- [API Reference](#api-reference)
- [Security Controls](#security-controls)
- [Acknowledgements](#acknowledgements)
- [Developer](#developer)

---

## Overview

**CyberSentinel-AI** is a multimodal cybersecurity platform designed to identify phishing attempts, suspicious URLs, algorithmically generated domains (DGAs), fraudulent messages, and deceptive screenshots.

The platform combines classical machine learning, lexical URL analysis, Shannon entropy calculations, domain reputation intelligence, browser-based DOM forensics, and multimodal Vision AI to provide security analysis across web applications and browser endpoints.

Its detection capabilities integrate:

- **Machine Learning:** TF-IDF vectorization and Multinomial Naive Bayes classification for phishing and benign message identification.
- **URL Intelligence:** Lexical heuristics, suspicious URL pattern detection, Shannon entropy, and Tranco Top 100,000 domain whitelisting.
- **Screenshot Forensics:** Groq-powered Qwen Vision AI for image-based text extraction and phishing indicator analysis.
- **Browser Protection:** Chrome Manifest V3 extension with live DOM inspection and suspicious-page detection.
- **External Threat Intelligence:** VirusTotal multi-engine intelligence integration.
- **Risk Assessment:** Dynamic risk scoring and threat categorization.
- **AI Assistance:** Context-aware cybersecurity copilot with technical explanations and remediation recommendations.
- **Forensic Reporting:** Automated PDF reports containing scan information and security findings.

CyberSentinel-AI brings multiple phishing detection techniques together in one application, allowing users to analyze suspicious content through different input methods.

---

## Key Features

### 1. Multimodal Vision AI & Screenshot Forensics

- **Image-Based Analysis:** Upload screenshots of suspicious SMS messages, emails, QR codes, or fake login portals.
- **Vision-Based Text Extraction:** Uses the Qwen Vision model through Groq Cloud to extract text embedded in images.
- **Brand Impersonation Detection:** Identifies indicators of impersonation involving organizations and services such as SBI, HDFC, PayPal, and Microsoft.
- **Phishing Indicator Analysis:** Examines urgent messaging patterns and credential-harvesting prompts.
- **Risk Assessment:** Produces a risk score and recommendations based on the screenshot analysis.

### 2. Tri-Layer URL & DGA Detection Engine

- **Lexical URL Analysis:** Identifies suspicious URL characteristics, including IP-based routing, URL shortening, excessive subdomains, hexadecimal encoding, and homoglyph or typosquatting patterns.
- **Shannon Entropy Analysis:** Evaluates character randomness, vowel-to-consonant ratios, and consonant clustering to identify potential Domain Generation Algorithm (DGA) patterns.
- **Tranco Domain Whitelist:** Checks domains against the Tranco Top 100,000 global domain list to help reduce false positives.
- **SSL Inspection:** Extracts SSL certificate validity information.
- **SSRF Protection:** Applies outbound URL validation to help prevent access to internal and private network resources.

### 3. NLP Message Detection & Telecom False-Positive Suppression

- **Machine Learning Classification:** Uses TF-IDF vectorization with a Multinomial Naive Bayes classifier trained on more than 5,500 labelled phishing, spam, and benign SMS/email samples.
- **Telecom Provider Intelligence:** Recognizes legitimate transactional message patterns associated with Vi, Airtel, Jio, and BSNL.
- **False-Positive Suppression:** Helps distinguish legitimate service notifications from suspicious messages.
- **Phishing Pattern Detection:** Identifies indicators such as fake KYC requests, SIM deactivation threats, suspicious APK links, and fraudulent banking messages.

### 4. Chrome Manifest V3 Extension

- **Live DOM Forensics:** Inspects browser pages for hidden iframes, cross-domain password submission forms, and obfuscated redirects.
- **Local In-Memory Cache:** Stores scan outcomes using a one-hour TTL cache to reduce repeated scanning overhead.
- **Backend Integration:** Communicates with the Flask backend for security analysis.
- **Rate-Limited API Requests:** Uses backend rate limiting to help prevent excessive client-side requests.
- **Browser Notifications:** Provides badge notifications through the extension background service worker.

### 5. AI Cyber Copilot

- Integrates a cybersecurity assistant powered by Groq LLMs.
- Analyzes individual scan telemetry.
- Explains technical indicators in accessible language.
- Provides actionable remediation guidance based on scan findings.

### 6. Automated Forensic PDF Reports

- Generates structured PDF reports using ReportLab.
- Includes timestamped scan parameters and threat scores.
- Documents lexical indicators and SSL status.
- Provides security recommendations and defensive guidance.
- Makes scan findings available in a report format for further review.

---

## System Architecture

CyberSentinel-AI follows a multi-layer architecture that combines input ingestion, forensic analysis, risk assessment, and security reporting.

```mermaid
flowchart TD
    subgraph Inputs["1. Ingestion Layer"]
        A1["Suspicious URL"]
        A2["SMS / Email Text"]
        A3["Screenshot / Image"]
        A4["Chrome Extension (DOM Inspector)"]
    end

    subgraph Engines["2. Forensic & AI Analysis Engines"]
        E1["Tri-Layer URL Inspector<br/>Lexical Analysis<br/>Shannon Entropy<br/>Tranco 100K Whitelist<br/>Passive SSL & SSRF Protection"]
        E2["NLP Message Engine<br/>TF-IDF Vectorizer<br/>Naive Bayes Classifier<br/>Telecom Service Whitelist<br/>False-Positive Suppression"]
        E3["Multimodal Vision OCR<br/>Groq Qwen Vision AI<br/>Image Text Extraction<br/>Brand Impersonation Detection"]
        E4["External Threat Intelligence<br/>VirusTotal Integration"]
    end

    subgraph Core["3. Risk Scoring & Decision Core"]
        C1["Dynamic Risk Calculation"]
        C2["Threat Categorization"]
        C3["Security Recommendations"]
    end

    subgraph Outputs["4. Defense & Reporting"]
        O1["Interactive Security Dashboard"]
        O2["Forensic PDF Reports"]
        O3["Chrome Extension Alerts"]
        O4["AI Cyber Copilot"]
    end

    Inputs --> Engines
    Engines --> Core
    Core --> Outputs
```

### Detection Workflow

1. **Input Collection:** Accepts suspicious URLs, SMS/email text, screenshots, and browser page information.
2. **Forensic Analysis:** Routes the input to the relevant URL, NLP, Vision AI, or DOM inspection engine.
3. **Threat Intelligence:** Uses domain reputation and external intelligence integrations where applicable.
4. **Risk Calculation:** Evaluates analysis results and assigns a risk score.
5. **Threat Categorization:** Classifies results into Safe, Suspicious, or High Risk categories.
6. **Security Recommendations:** Provides relevant guidance through the dashboard and AI Cyber Copilot.
7. **Reporting:** Stores scan records and supports forensic PDF export.

---

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python 3.10+, Flask 3.x |
| Real-Time / Web Application | Flask |
| Database ORM | Flask-SQLAlchemy |
| Database | SQLite |
| Machine Learning | Scikit-learn, Multinomial Naive Bayes |
| Text Processing | TF-IDF Vectorization |
| DGA Detection | Shannon Entropy, lexical heuristics |
| Domain Intelligence | Tranco Top 100K |
| Vision AI | Groq Cloud, Qwen Vision model |
| AI Assistant | Groq LLM |
| External Threat Intelligence | VirusTotal API |
| Browser Security | Chrome Extension, Manifest V3 |
| Frontend | HTML5, CSS, JavaScript, Jinja2 |
| PDF Generation | ReportLab |
| Security | Flask-Limiter, Flask-WTF, SQLAlchemy |

---

## Project Structure

```text
CyberSentinel-AI/
│
├── app_sqlalchemy.py           # Flask application entry point
├── app.py                      # Core application logic and API endpoints
├── dga_detector.py             # DGA detection and Tranco domain whitelist
├── models.py                   # SQLAlchemy database models
├── requirements.txt            # Python dependencies
├── .env.example                # Environment configuration template
├── .gitignore                  # Git exclusion rules
│
├── models/                     # Trained machine learning artifacts
│   ├── phishing_model.pkl      # Trained NLP classifier
│   └── vectorizer.pkl          # Pre-fitted TF-IDF vectorizer
│
├── chrome_extension/           # Chrome Manifest V3 extension
│   ├── manifest.json           # Extension configuration and permissions
│   ├── popup.html              # Extension popup interface
│   ├── popup.js                # Popup logic and backend communication
│   ├── content.js              # Browser DOM inspection
│   ├── background.js           # Service worker and badge notifications
│   └── icons/                  # Extension icons
│
├── templates/                  # HTML and Jinja2 dashboard templates
│   ├── index.html              # Main landing and scanner interface
│   ├── dashboard.html          # Analytics and statistics dashboard
│   ├── history.html            # Scan history and PDF export links
│   ├── text_scan.html          # SMS and email analysis interface
│   ├── screenshot_scan.html    # Screenshot analysis interface
│   └── login.html              # Administrator authentication
│
└── static/                     # Frontend assets
    ├── css/                    # Stylesheets and responsive design
    └── js/                     # Client-side scripts and AJAX handlers
```

---

## Installation

### Requirements

- Python 3.10 or newer
- pip package manager
- Git
- Google Chrome for browser extension functionality
- Groq API key for Vision AI and AI Copilot features
- VirusTotal API key for optional external threat intelligence

### 1. Clone the Repository

```bash
git clone https://github.com/Safiq417/AI-Based-Phishing-Detection.git
cd AI-Based-Phishing-Detection
```

> The repository URL and directory above are retained from the supplied README. Update them if the GitHub repository itself has been renamed or transferred.

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Configuration

Create a `.env` file in the project root directory. Use `.env.example` as a reference.

```env
# Flask application secret
SECRET_KEY=replace_with_a_secure_random_key

# Initial administrator password
ADMIN_PASSWORD=replace_with_a_strong_unique_password

# Groq Cloud API key
GROQ_API_KEY=gsk_your_groq_api_key_here

# VirusTotal API key (optional)
VIRUSTOTAL_API_KEY=your_virustotal_api_key_here

# Database configuration
DATABASE_URL=sqlite:///database/cybersentinel.db
```

### Configuration Details

| Variable | Description | Requirement |
|---|---|---|
| `SECRET_KEY` | Secret used for Flask application sessions | Required |
| `ADMIN_PASSWORD` | Password for initial administrator account creation | Required |
| `GROQ_API_KEY` | Enables Vision AI and AI Copilot functionality | Required for AI features |
| `VIRUSTOTAL_API_KEY` | Enables external multi-engine threat intelligence | Optional |
| `DATABASE_URL` | Database connection configuration | Defaults to local SQLite |

**Important:**

- Set a private and secure `SECRET_KEY` before starting the application.
- Configure a strong, unique `ADMIN_PASSWORD`.
- The application requires a secret key to start.
- The initial administrator account cannot be created without an administrator password.
- Keep `.env` private and do not commit API keys or credentials to GitHub.

---

## Running the Application

After installing dependencies and configuring the environment, start the Flask application:

```bash
python app_sqlalchemy.py
```

The local development server will be available at:

```text
http://127.0.0.1:5000
```

The application provides a landing page, scanning interfaces, dashboard, authentication portal, and scan history.

---

## Chrome Extension Setup

CyberSentinel-AI includes a Chrome extension based on Manifest V3.

### Installation Steps

1. Open Google Chrome.
2. Navigate to `chrome://extensions/`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the `chrome_extension` directory inside the project.
6. Pin **CyberSentinel-AI** to the Chrome toolbar.

The extension communicates with the Flask backend and provides browser-based security inspection.

### Browser Inspection Capabilities

- Hidden iframe inspection.
- Cross-domain password form detection.
- Obfuscated redirect inspection.
- Cached scan outcomes.
- Backend-connected scanning.
- Browser badge notifications.

---

## API Reference

CyberSentinel-AI exposes endpoints for URL analysis, message inspection, screenshot analysis, and forensic report generation.

### 1. URL Scanning

**Endpoint:** `POST /api/scan/url`

**Example payload:**

```json
{
  "url": "https://example-suspicious-domain.com"
}
```

**Example response:**

```json
{
  "url": "https://example-suspicious-domain.com",
  "risk_score": 85.0,
  "risk_level": "High Risk",
  "reasons": [
    "DGA pattern detected (High Shannon Entropy: 4.12)",
    "Domain not in Tranco Top 100K Whitelist",
    "Missing or untrusted SSL certificate"
  ],
  "ssl_valid": false,
  "cached": false
}
```

### 2. SMS / Email Text Scanning

**Endpoint:** `POST /api/scan_text`

**Example payload:**

```json
{
  "text": "Urgent: Your SIM will be blocked today! Update KYC immediately at http://bit.ly/fake-kyc"
}
```

**Example response:**

```json
{
  "risk_score": 92.5,
  "risk_level": "High Risk",
  "threat_type": "Fake KYC Phishing / Urgent Credential Lure",
  "extracted_urls": [
    "http://bit.ly/fake-kyc"
  ],
  "telecom_verified": false
}
```

### 3. Screenshot Analysis

**Endpoint:** `POST /api/scan_screenshot`

**Request format:** `multipart/form-data`

**Parameter:** `file` containing the uploaded image.

**Example response:**

```json
{
  "extracted_text": "Dear customer, your bank account has been locked. Verify here.",
  "ocr_model": "Groq Qwen-3.8-27b Vision",
  "risk_score": 88.0,
  "risk_level": "High Risk",
  "brand_impersonation": "Banking Fraud",
  "recommendations": [
    "Do not click on links",
    "Verify directly through official mobile banking app"
  ]
}
```

### 4. Forensic PDF Export

**Endpoint:** `GET /export-pdf/<scan_id>`

**Response:** PDF binary stream (`application/pdf`) containing the structured forensic report for the selected scan.

---

## Security Controls

CyberSentinel-AI incorporates application-level security controls to help protect its scanning interfaces and backend operations.

### 1. SQL Injection Prevention

- Uses Flask-SQLAlchemy ORM.
- Applies parameterized database operations.
- Helps prevent SQL injection through unsafe query construction.

### 2. Rate Limiting

- Uses Flask-Limiter on scanning endpoints.
- Helps control excessive API requests.
- Provides protection against request abuse and brute-force activity.

### 3. XSS & CSRF Protection

- Uses Jinja2 auto-escaping.
- Integrates Flask-WTF CSRF tokens.
- Applies defensive Content Security Policy headers.

### 4. SSRF Protection

- Applies outbound URL validation.
- Blocks access to internal and private IP address spaces, including:
  - `127.0.0.1`
  - `10.0.0.0/8`
  - `192.168.0.0/16`
  - `169.254.169.254`

### Security Considerations

The application includes multiple defensive controls, but its actual deployment security depends on configuration, infrastructure, and operational practices. Configure secrets securely and review the application's deployment environment before exposing it to external users.

---

## Acknowledgements

CyberSentinel-AI builds on open-source technologies and external security intelligence services.

Special thanks to:

- [Tranco](https://tranco-list.eu/) for domain ranking data.
- [VirusTotal](https://www.virustotal.com/) for multi-engine threat intelligence.
- [Groq](https://groq.com/) for accelerated AI inference.
- [Flask](https://flask.palletsprojects.com/) for the web application framework.
- [Scikit-learn](https://scikit-learn.org/) for machine learning functionality.
- [ReportLab](https://www.reportlab.com/) for PDF generation.
- [Google Chrome Extensions](https://developer.chrome.com/docs/extensions/) for Manifest V3 browser integration.

---

## 👩‍💻 Developer

| **Aliza Malik** | **Security Engineer · Cybersecurity** |
|:---:|---|
| | 🔗 **GitHub:** [@alizamalik-539](https://github.com/alizamalik-539) |
| | 📧 **Email:** [alizaghafoor10@gmail.com](mailto:alizaghafoor10@gmail.com) |
| | 💼 **LinkedIn:** [Aliza Malik](YOUR_LINKEDIN_URL) |
| | 🚀 **Focus:** Building practical security tools for safer applications, networks, AI systems, and digital infrastructure. |
| | **Specialization:** Application Security · Network Defense · AI Security · SOC |
