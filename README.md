# AI Notice Board

An AI-powered smart campus notice board web application built with **React 19**, **TypeScript**, **Vite**, **Tailwind CSS**, **Google Gemini API**, **Firebase**, and **Cloudinary**. It streamlines campus announcements with AI-assisted notice extraction, an interactive Q&A chatbot, PDF viewing/downloading, analytics, and role-based dashboards.

---

## Features

- **AI Chatbot (`Chatbot.tsx`):** Interactive assistant powered by `@google/genai` that answers student questions about campus notices, with voice input/speech support.
- **AI Notice Extraction (`extractor.ts`, `gemini.ts`):** Automatically extracts structured notice details from uploaded text, images (via `tesseract.js` OCR), and PDFs (via `pdfjs-dist` / `react-pdf`).
- **Role-Based Dashboards:** Dedicated flows for creating, publishing, filtering, and viewing notices (`Dashboard`, `CreateNotice`, `NoticeDetails`, `Analytics`).
- **Cloud Storage & Auth:** Firebase Authentication, Cloud Firestore (with `firestore.rules`), Firebase Storage (`storage.rules`), and Cloudinary integration for media/document uploads.
- **Modern UI & Theming:** Responsive Tailwind CSS v4 interface with Motion animations, toast notifications, and Light/Dark mode (`ThemeToggle`, `useTheme`).

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons, Motion
- **AI & OCR / PDF:** Google Gemini API (`@google/genai`), `pdfjs-dist`, `react-pdf`, `tesseract.js`
- **Backend / Services:** Firebase (Auth, Firestore, Storage), Cloudinary, Express

---

## Setup & Running Locally

**Prerequisites:** Node.js (v18+ recommended) and npm.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ashish-51/AI-Notice-.git
   cd AI-Notice-
   ```
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Configure environment variables:**
   Copy `.env.example` to `.env.local` (or `.env`) and fill in your credentials:
   - `GEMINI_API_KEY`
   - `APP_URL`
   - `VITE_CLOUDINARY_CLOUD_NAME`
   - `VITE_CLOUDINARY_UPLOAD_PRESET`
4. **Run the development server:**
   ```bash
   npm run dev
   ```
5. **Type-check and build for production:**
   ```bash
   npx tsc --noEmit
   npm run build
   ```
