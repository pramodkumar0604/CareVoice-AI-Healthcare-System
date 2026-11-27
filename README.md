# 🏥 CareVoice AI - Healthcare Management System

> AI-powered Healthcare System for AP Hospitals - Telugu + English Support

![Java](https://img.shields.io/badge/Java-17-orange)
![SpringBoot](https://img.shields.io/badge/SpringBoot-3.x-green)
![Docker](https://img.shields.io/badge/Docker-Ready-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 🌟 About Project

CareVoice is a complete healthcare management system where patients can speak symptoms in **Telugu + English**, AI analyzes severity, upload medical reports, do video consultation with doctors, and get appointment reminders.

Built for **CareVoice Multi-Speciality Hospital, Pamuru, Andhra Pradesh.**

## ✨ Key Features

- 🎙️ **AI Voice Triage** - Speak symptoms, AI detects Fever / Chest Pain / Headache / Joint Pain / Skin Rash / Child Fever
- 👨‍⚕️ **Doctor & Patient Dashboards** - Separate dashboards for Doctor and Patient
- 📄 **Medical Report Upload** - PDF, JPG, PNG Upload - Always Visible on Dashboard
- 🎥 **Video Consultation** - Doctor tho live video call
- 📅 **Appointment Booking + 1 Day Before Reminder** - WhatsApp & Email lo Reminder vasthundi
- 🩺 **AI Symptom Checker** - Critical / Mild detection, Auto Doctor Matching
- 🏥 **Hospital Profile** - Hospital details, Doctors, Timings, Emergency
- 🔐 **Secure Authentication** - Patient / Doctor Login
- 🗄️ **MySQL / H2 Database Support**

## 👨‍⚕️ Specialist Doctors - 7

| Doctor | Speciality | Experience |
| :--- | :--- | :--- |
| Dr. K. Usha Rani | Cardiologist | 12 yrs |
| Dr. R. Hasini | General Physician | 8 yrs |
| Dr. R. Amulya | Neurologist | 10 yrs |
| Dr. R. Praveen Kumar | Orthopedician | 9 yrs |
| Dr. Anusha | Dermatologist | 6 yrs |
| Dr. Sneha | Pediatrician | 7 yrs |
| Dr. Mahendra | General Surgeon | 11 yrs |

## 🛠️ Tech Stack

- **Backend:** Java 17, Spring Boot, Spring Security
- **Frontend:** HTML5, CSS3, Tailwind CSS, JavaScript
- **Database:** MySQL / H2
- **DevOps:** Docker, Docker Compose
- **AI:** Web Speech API + Rule-based Triage Engine

## 🚀 How to Run

```bash
docker compose down
docker compose up --build
