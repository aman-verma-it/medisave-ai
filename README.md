# medisave-ai
Unbiased AI prescription analyzer that compares branded medicines with exact same-salt Generic &amp; Jan Aushadhi alternatives. Features OCR scanning, human-in-the-loop verification, multilingual support (EN/HI/BN/Hinglish), dynamic duration savings, printable PDF checklists, and a context-aware AI assistant.
jhftydf# MediSave AI

**Unbiased AI Prescription Analyzer & Salt-Equivalent Medicine Cost Optimizer for India**

MediSave AI helps patients scan doctor prescriptions or medicine strips to compare expensive branded medicines with exact same-salt **Generic** and **Jan Aushadhi (PMBJP)** alternatives — showing dynamic duration-based savings, multilingual guidance, and a printable pharmacist checklist.

---

## Features

- **Prescription & Strip OCR Scanning:** Upload a photo or use your device camera to scan doctor prescriptions or printed medicine strip labels via **Gemini Vision (`gemini-3.5-flash-lite`)**.
- **Human-in-the-Loop Verification:** Inline editable table for Brand Name, Active Salt, Strength, and Duration (days) with **Confidence Badges (`High` / `Medium` / `Low`)** to prevent OCR mistakes.
- **Unbiased Multi-Tier Comparison:** Compares prescribed brands against 4–5 exact same-salt alternatives across **Jan Aushadhi (PMBJP)**, **Indian Generics**, and **Alternate Brands**, sorted lowest to highest.
- **Dynamic Duration Savings:** Calculates savings based on exact prescribed duration, with quick toggles for **As Prescribed**, **Monthly (30 Days)**, and **Yearly (365 Days)**.
- **Multilingual Support:** Seamless UI & AI explanation switching between **English**, **Hinglish**, **हिंदी (Hindi)**, and **বাংলা (Bengali)**.
- **Printable Pharmacist Checklist (PDF):** Select the exact medicines you want to buy and export a clean print-ready checklist for any local medical store or Jan Aushadhi Kendra.
- **Nearest Store Locator:** One-click Google Maps shortcuts for nearby **Jan Aushadhi Kendras** and medical stores.
- **Context-Aware AI Chatbot (`MediSave Assistant`):** Floating assistant that answers questions about your currently scanned prescription in your chosen language, with medical safety guardrails.
- **Privacy-First Local History:** Saves past scans in browser `localStorage` — no patient medical data is stored on any external cloud database.

---

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS
- **AI / OCR:** Google Gemini API (`gemini-3.5-flash-lite`)
- **Storage:** Browser `localStorage` (on-device privacy)
- **Data:** Curated local JSON dataset (`src/data/medicines.json`) + AI estimation fallback

---

## Local Setup

1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/medisave-ai.git
   cd medisave-ai
