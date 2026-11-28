
# 🏥 CareVoice AI – Voice-First Healthcare Prototype

> A voice-first healthcare prototype for India, currently supporting Telugu and English symptom input.

**Status:** Working Hackathon Prototype  
**Hackathon:** Scaler × Wispr Flow – India Runs on Voice  
**Focus:** Voice-First Healthcare Accessibility

## About the Project

CareVoice is a voice-first healthcare prototype designed to make symptom reporting easier for Indian patients.

Users can describe symptoms in Telugu or English. The application demonstrates rule-based symptom urgency flags and provides a guided healthcare interface with sample specialist profiles, medical report upload, and video consultation controls.

Our long-term goal is to improve voice-based healthcare accessibility across India.

**Important:** CareVoice is a demonstration prototype, not a clinically validated diagnostic or treatment system.

## 🎙️ Demonstrated Features

- Telugu and English voice symptom input
- Rule-based symptom urgency alerts
- Patient dashboard
- Medical PDF upload confirmation
- Sample specialist doctor directory
- Sample hospital information
- Video consultation interface

## Planned or Pending Verification

- Real doctor-to-patient video calling
- Automated WhatsApp and email reminders
- Production-grade authentication and security
- Clinical validation of symptom urgency rules
- Real hospital and doctor integrations
- Expansion to additional Indian languages

## 🩺 Medical Safety Disclaimer

CareVoice is intended for prototype demonstration and healthcare accessibility research.

It does not provide a confirmed medical diagnosis, replace qualified healthcare professionals, or guarantee accurate symptom assessment.

Potentially serious symptoms, including chest pain, require prompt medical evaluation. Users should contact emergency medical services when appropriate.

## 🔐 Privacy and Security

Production deployment will require appropriate patient consent, secure data handling, access controls, privacy safeguards, and security testing.

No regulatory certification or compliance is claimed based solely on prototype interface labels.

## Demo Data Notice

All doctor profiles, hospital details, ratings, and patient counts are illustrative demonstration data.

They do not represent verified hospital partnerships, real patient adoption, or independently confirmed clinical services.

## Project Vision

To develop an accessible, multilingual, voice-first healthcare assistance platform that helps Indian patients communicate symptoms and navigate appropriate care pathways.

## 🏆 Hackathon Objective

Demonstrate one working end-to-end voice-first healthcare workflow:

Patient Voice Input
        ↓
Speech Recognition
        ↓
Symptom Identification
        ↓
Rule-Based Urgency Flag
        ↓
Suggested Next Step

The current prototype focuses on demonstrating this core flow rather than delivering a fully validated hospital management system.

## How to Run with Docker

### Prerequisites

Install the following:

- Git
- Docker Desktop (with Docker Compose)

Ensure Docker Desktop is running before executing the commands.

### Step 1 – Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/pramodkumar0604/CareVoice-AI-Healthcare-System.git
```

### Step 2 – Open the Project Directory

```bash
cd CareVoice-AI-Healthcare-System
```

### Step 3 – Build and Start the Application

```bash
docker compose up --build
```

Docker Compose will build and start the configured application services.

### Step 4 – Open CareVoice in Your Browser

Based on the previously reviewed application configuration, the expected local address is:

http://localhost:8081

Confirm the actual host port in docker-compose.yml.

### Step 5 – Check Running Containers

Open another terminal in the project directory:

```bash
docker compose ps
```

### Step 6 – Stop the Application

Press Ctrl+C in the running terminal.

To stop and remove the containers:

```bash
docker compose down
```

### Troubleshooting

If the application does not start, check the logs:

```bash
docker compose logs
```

If changes are made to the application, rebuild:

```bash
docker compose up --build
```

### Important Notes

- Microphone access requires browser permission.
- Speech recognition depends on browser support.
- Use only sample data when testing this prototype.
- Docker startup and complete functionality should be verified on a clean machine before evaluation.
- Never commit passwords, API keys, or patient records to the public repository.

