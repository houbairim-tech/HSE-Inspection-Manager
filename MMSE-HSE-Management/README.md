# MMSE – HSE Management System

Foundation 0.1.0. This project is a local-first Android/Windows application foundation for MMSE's six-zone HSE operations.

## Run
Requires Node.js 20+.

```bash
npm install
npm run dev
npm run build
```

Android packaging uses Capacitor 7; Windows packaging uses Electron + electron-builder. See package.json for scripts.

## Current scope
Responsive French UI, six predefined zones, IndexedDB storage, basic record management for 17 HSE modules, date-based alerts, CSV export, print-to-PDF, and local audit history.

## Not production-ready yet
Central API deployment, authentication, server-side role/zone enforcement, cross-device synchronization, sync conflict resolution, push/email delivery, private file storage, and full module workflows must be implemented and tested before field deployment. Do not store confidential medical records in this foundation.
