# Sharma PG — Rent & Electricity Manager

A lightweight, offline-ready Progressive Web App (PWA) designed to simplify monthly rent collection and metered electricity tracking across 10 rooms for local PG/hostel operations.

## Live Demo & Packaging
* **Live Web App:** [https://still-sun-c327.nandinimahajan2408.workers.dev](https://still-sun-c327.nandinimahajan2408.workers.dev)
* **Mobile Build:** Packaged as an Android TWA (.apk) using PWABuilder for direct device installation.

## Features
* **Automated Utility Billing:** Calculates total monthly dues dynamically (`Rent + Electricity Units × Rate per unit`).
* **Payment Status Tracking:** Toggle between `Paid` and `Due` states with real-time summary indicators for total billed, collected, and pending amounts.
* **Direct Payment & Reminders:** Trigger payment flows via PhonePe/UPI links and launch WhatsApp payment reminders with pre-filled tenant bill details.
* **Offline-First Storage:** Powered by Service Workers and LocalStorage to run without continuous internet connectivity.

## Tech Stack
* **Frontend:** HTML5, CSS3, JavaScript (ES6+)
* **PWA:** Web App Manifest (`manifest.json`), Service Worker (`sw.js`)
* **Deployment:** Cloudflare Workers (Static Assets)
* **Mobile Packaging:** PWABuilder (Android TWA / APK)

## Repository Structure
