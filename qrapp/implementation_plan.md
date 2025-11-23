# Implementation Plan - Frecuenzy QR Scanner PWA

## Goal Description
Build a **Progressive Web App (PWA)** that fulfills the requirements of the Frecuenzy QR Scanner. Since a native Android build environment is not available, this PWA will provide a functional, installable, and offline-capable alternative that can be executed immediately in the browser and installed on devices.

The app will feature:
-   **Offline-first architecture** using IndexedDB.
-   **QR Code Scanning** using the device camera.
-   **Data Import** from the provided JSON file.
-   **Validation Logic** (Duplicate detection, Ticket validation).
-   **Audit Logging** and CSV Export.
-   **Premium UI** with smooth animations and dark mode.

## User Review Required
> [!IMPORTANT]
> **Platform Adaptation**: I will build this as a **Web Application (PWA)** instead of a native Android App (APK). This allows you to run and test it immediately in your browser. It can still be installed on Android devices via Chrome ("Add to Home Screen").
>
> **Security**: Instead of SQLCipher (native), I will use standard IndexedDB. For a web app, data is sandboxed by the browser.

## Proposed Changes

### Project Structure
I will create a new Vite + React project.

#### [NEW] [package.json](file:///c:/Users/USER/Downloads/qrapp/package.json)
-   Dependencies: `react`, `react-dom`, `dexie` (DB), `react-qr-reader` (Scanner), `framer-motion` (Animations), `lucide-react` (Icons), `papaparse` (CSV), `tailwindcss`.

#### [NEW] [vite.config.ts](file:///c:/Users/USER/Downloads/qrapp/vite.config.ts)
-   Configured with `vite-plugin-pwa` for offline support.

### Database Layer (Dexie.js)
#### [NEW] [src/db/db.ts](file:///c:/Users/USER/Downloads/qrapp/src/db/db.ts)
-   Define `FrecuenzyDatabase` class extending `Dexie`.
-   Tables: `participantes`, `tickets`, `scan_logs`.
-   Schema matches `DATABASE_SCHEMA.md`.

### Logic Layer
#### [NEW] [src/services/TicketService.ts](file:///c:/Users/USER/Downloads/qrapp/src/services/TicketService.ts)
-   `validateTicket(code)`: Implements the validation logic (Check existence, check duplicates, update `n_lecturas`, log result).
-   `getStats()`: Returns counts for the dashboard.

#### [NEW] [src/services/DataService.ts](file:///c:/Users/USER/Downloads/qrapp/src/services/DataService.ts)
-   `importData(json)`: Parses and saves the JSON export.
-   `exportLogs()`: Generates CSV from logs.

### UI Layer (React + Tailwind)
#### [NEW] [src/App.tsx](file:///c:/Users/USER/Downloads/qrapp/src/App.tsx)
-   Main routing and layout.

#### [NEW] [src/pages/Dashboard.tsx](file:///c:/Users/USER/Downloads/qrapp/src/pages/Dashboard.tsx)
-   Stats cards.
-   Buttons for Scan, Import, Export, Clear.

#### [NEW] [src/pages/Scanner.tsx](file:///c:/Users/USER/Downloads/qrapp/src/pages/Scanner.tsx)
-   Full-screen QR scanner.
-   Overlay for validation results (Valid/Duplicate/Error).

#### [NEW] [src/components/ResultOverlay.tsx](file:///c:/Users/USER/Downloads/qrapp/src/components/ResultOverlay.tsx)
-   Animated overlay showing scan results.

## Verification Plan

### Automated Tests
-   I will create a test script `src/test-db.ts` to programmatically verify the database logic (import -> validate -> duplicate check).

### Manual Verification
1.  **Import Data**: Upload `frecuenzy_database_export.json`. Verify stats update (64 records).
2.  **Scan Valid**: Simulate scanning a valid code (e.g., `FREQ-1763848684210-TRH7FEHWZ`). Verify "Valid" result and green screen.
3.  **Scan Duplicate**: Scan the same code again. Verify "Duplicate" result and orange screen.
4.  **Scan Invalid**: Scan a random QR. Verify "Not Found" and red screen.
5.  **Export**: Click export and verify a CSV is downloaded.
