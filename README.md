VeriSight
> **Omnikon National Hackathon 2026**\
> **Problem Statement:** `Omni_CyberTech_4` --- Detecting Deepfake and
> Manipulated Media
👥 Team
Shreyas Pawar --- Team Leader
Prachi Sharma --- Team Member
📌 Problem Statement
Deepfakes and AI-generated media are making it increasingly difficult to
determine whether digital images and videos can be trusted. Manipulated
media can be used for impersonation, misinformation, financial fraud,
and misleading digital evidence.
Existing detection tools often provide only a probability or a simple
real/fake result. This leaves an important gap: users may know that
media is suspicious, but may not know why it was flagged, whether
similar content exists elsewhere, or how its authenticity can be further
verified.
💡 Proposed Solution
VeriSight is a proposed digital media forensics platform built
around a:
Detect → Explain → Verify → Trace → Respond
pipeline.
The platform will allow users to upload an image or short video and
analyze it for visual, facial, and frame-level inconsistencies. It will
generate a Manipulation Risk Score (0--100) and identify suspicious
regions or video frames.
VeriSight will combine multiple forensic signals, including:
AI-based deepfake detection
Metadata inspection
C2PA Content Credentials verification
SHA-256 file hashing
Perceptual hashing (pHash/dHash)
Similar-media search and exposure tracking
Explainable evidence visualization
Incident and response tracking
The final output will be a structured forensic report that helps users
understand the evidence behind a suspicious-media assessment.
🚀 Key Features
1. AI Deepfake Detection & Risk Score
Detect potential manipulation and calculate a 0--100 Manipulation Risk
Score.
2. Explainable AI & Region Highlighting
Show suspicious regions in images and suspicious frames in videos to
explain where manipulation may be present.
3. Multi-Signal Forensic Analysis
Combine AI detection, metadata, C2PA provenance, compression-related
signals, and temporal analysis.
4. Media Fingerprinting & Exposure Tracking
Generate file fingerprints and identify potentially related or visually
comparable media.
5. Forensic Evidence Report
Generate a concise report containing the detected evidence and analysis
findings.
6. Incident & Response Tracking
Provide a way to document and track suspicious-media incidents and their
responses.
🛠️ Proposed Technology Stack
---
Layer                   Technology              Purpose
---
Frontend                React.js + Vite         Web dashboard and user
interface
Backend                 Python + FastAPI        API layer and analysis
orchestration
AI/ML                   PyTorch                 Deepfake detection and
risk analysis
Computer Vision         OpenCV, Pillow,         Image, frame and face
RetinaFace              processing
Video Processing        FFmpeg                  Video decoding and
frame extraction
Digital Forensics       ExifTool                Metadata analysis
Provenance              C2PA Library            Content credentials
verification
Fingerprinting          SHA-256, pHash/dHash    File integrity and
similar-media detection
Database & Storage      Firebase                Users, evidence and
Authentication,         media
Firestore, Storage
Reporting               ReportLab               Automated forensic
reports
Deployment              Docker + Vercel/Cloud   Application deployment
Platform
Version Control         Git + GitHub            Development and
collaboration
🏗️ Proposed System Architecture
``` text
User / Dashboard
       │
       ▼
React.js + Vite
Upload • Dashboard • Results • Reports
       │
       ▼
FastAPI Backend
Auth • API • Tasks
       │
       ▼
Media Ingestion & Processing
Validation • SHA-256 • Frames • Faces
       │
       ▼
Analysis Engines
AI Detection • Digital Forensics • C2PA
       │
       ▼
Multi-Signal Risk Fusion
Risk Score: 0–100
       │
       ▼
Explainability & Evidence
Heatmaps • Frames • Comparisons • Reason
       │
       ▼
Exposure & Response
Fingerprinting • Related Copies • Incident Tracking
       │
       ▼
Final Dashboard & Forensic Report
```
Firebase will provide the authentication, Firestore database, and
storage layer.
🔄 Development Roadmap
The project is planned to be developed in the following phases:
Setup --- React/Vite, FastAPI, Firebase and supporting
infrastructure
Media Processing --- Secure image/video upload, validation,
storage and processing
AI Detection --- Deepfake detection for image/video analysis
Video Analysis --- Frame sampling and analysis
Forensics & Provenance --- Metadata, compression and C2PA
analysis
Localization --- Heatmaps and suspicious-region/frame
identification
Risk Scoring --- Multi-factor 0--100 risk assessment
Explainability --- Flag reasons, comparisons and evidence
visualization
Exposure & Reporting --- Media fingerprinting and forensic
incident reporting
Integration & Deployment --- Testing, optimization and
deployment
🎯 Expected Final Product
VeriSight aims to become a unified platform for:
Deepfake Detection + Forensic Analysis + Risk Scoring +
Explainability + Exposure Detection + Incident Reporting
The goal is not only to identify suspicious media, but also to provide
users with understandable evidence that can help them verify and respond
to potentially manipulated digital content.
📌 Project Status
This repository represents the idea/proposal stage of the Omnikon
National Hackathon 2026 submission. Implementation will be carried out
according to the development roadmap above.
📄 Problem Statement
Omni_CyberTech_4 --- Detecting Deepfake and Manipulated Media
---
Team VeriSight | Omnikon National Hackathon 2026
