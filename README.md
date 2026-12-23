# MediSave AI

**Unbiased Branded vs. Generic & Jan Aushadhi Salt Comparison for India**

MediSave AI is a single-page web application built with **Vite + React + Tailwind CSS** and **Google Gemini Vision** that helps patients and families compare prescribed branded medicines against exact same-salt **Jan Aushadhi (PMBJP)** and **Indian Generic** alternatives.

> **Medical Disclaimer:** Always verify with a Doctor or Pharmacist before switching brands.

---

## Key Features

1. **Three Input Modes**:
   - **Scan Prescription**: Upload or take a photo of a doctor's prescription using Gemini Vision OCR.
   - **Scan Medicine Strip**: Upload or take a photo of the back salt label on a medicine strip.
   - **Quick Search**: Instant autocomplete search across 25+ curated Indian chronic & acute medicines.
   - **One-Click Demo Samples**: Load *Diabetes + BP Monthly Rx* or *Gastric + Antibiotic Rx* offline without an API key.

2. **Human-in-the-Loop Verification Table**:
   - Inline editing for Brand Name, Active Salt, Strength, and Duration (days).
   - Highlights `Medium` and `Low` OCR confidence rows in amber with a *"Please verify spelling"* tag.

3. **Unbiased Savings & Comparison Dashboard**:
   - **Dynamic Duration Toggle**: Switch between *As Prescribed*, *Monthly (30 Days)*, and *Yearly (365 Days)*.
   - **4–5 Same-Salt Alternatives**: Compares Jan Aushadhi / PMBJP, Affordable Indian Generics, and Alternate Branded options sorted lowest-to-highest by price.
   - **Interactive Selection & Printable PDF Checklist**: Choose which option to buy per medicine and print/save a clean `@media print` Pharmacist Checklist.
   - **Find Nearest Shop**: Direct Google Maps links for *Jan Aushadhi Kendra* and *Nearby Medical Stores*.

4. **"How to Use" Patient Guide & MediSave Assistant**:
   - Expandable **How to Use** guide on each medicine card (purpose, typical timing, key precaution).
   - Floating **MediSave Assistant** chatbot aware of your current prescription, savings, and selected language.

5. **Multilingual & Privacy-First**:
   - **4 Languages**: English, Hinglish, हिंदी (Hindi), and বাংলা (Bengali).
   - **Prescription History & Local Auth**: User-scoped history and demo Login / Sign Up stored locally in `localStorage` (with optional Firebase Firestore sync).

---

## Tech Stack

- **Frontend**: React 19, Vite, Tailwind CSS v4, Lucide Icons
- **AI / Vision**: Google Gemini API (`gemini-3.5-flash-lite` with automatic fallback)
- **Database / Storage**: Browser `localStorage` + Firebase Firestore (optional)

---

## Local Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Configure Gemini API Key**:
   Create or edit `.env.local` in the project root:
   ```env
   VITE_GEMINI_API_KEY=your_gemini_api_key_here
   ```

3. **Start the development server**:
   ```bash
   npm run dev
   ```

4. **Build for production**:
   ```bash
   npm run build
   ```
