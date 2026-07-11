# MaintainIQ — AI-Powered Asset Tracking & Maintenance Platform

> Saylani Mass IT Training (SMIT) — Hackathon Project

## Overview

MaintainIQ is a web-based maintenance management platform that centralizes asset tracking, issue reporting, and maintenance workflows for educational institutions. It replaces scattered WhatsApp messages, paper registers, and phone calls with a searchable, persistent system.

## Features

- **Authentication** — Login/Signup with role-based access (Admin, Technician, Reporter)
- **Asset Management** — Create, view, search, and filter 20+ preloaded assets (CCTV cameras & AC units)
- **QR Code Generation** — Real scannable QR codes for each asset linking to public asset pages
- **Public Asset Page** — Mobile-friendly page accessible without login via QR scan
- **Issue Reporting** — Public users can report issues with AI-powered triage (category, priority, diagnosis)
- **Issue Workflow** — Admin assigns technicians, technicians update status and resolve issues
- **Maintenance Notes** — Parts replaced, cost tracking, work performed logs
- **Evidence Upload** — Photo evidence attachment for issues and repairs
- **Activity Timeline** — Automatic lifecycle logging for every asset
- **Dashboard** — Real-time stats with campus-wise filtering and donut chart
- **Dark/Light Theme** — Toggle between themes with persistent preference
- **Responsive Design** — Works on mobile, tablet, and desktop

## Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@smit.com | admin123 |
| Technician | tech@smit.com | tech123 |
| Reporter | Select role and click Enter | — |

You can also sign up for a new account.

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **QR Code:** qrcode.js library
- **Icons:** Font Awesome 6.4
- **Fonts:** Google Fonts (Outfit, Plus Jakarta Sans)
- **Storage:** LocalStorage (client-side persistence)
- **No Backend Required** — Runs entirely in the browser

## Project Structure

```
.mini hackathon 18/
├── index.html          # Main application (login, dashboard, all sections)
├── public-asset.html   # Public asset page (accessible via QR code URL)
├── app.js              # Application logic and state management
├── style.css           # Complete styling with dark/light themes
└── README.md           # This file
```

## How to Run

1. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari)
2. Login with demo credentials or sign up for a new account
3. Explore the dashboard, assets, issues, and technician views

### Public Asset Page

Each asset has a unique public URL format:
```
public-asset.html?id=asset-cctv-01
```

## AI Issue Triage

When a reporter describes an issue, the system automatically:
- Categorizes the issue (HVAC, Security, General)
- Assigns priority (Low, Medium, High, Critical)
- Provides initial diagnostic recommendations

This is implemented as a rule-based classifier (acceptable per Track B guidelines).

## Workflow

1. **Admin** logs in → Creates/views assets → Registers new assets with auto-generated QR codes
2. **Public User** scans QR → Views asset details → Reports issue with evidence photo
3. **Admin** sees new issue → Assigns technician with priority and dispatch notes
4. **Technician** logs in → Views assigned work queue → Updates status → Resolves with parts/cost/notes
5. **System** automatically updates asset status and logs activity timeline

## Browser Compatibility

- Google Chrome (latest)
- Microsoft Edge (latest)
- Mozilla Firefox (latest)
- Safari (latest)

## License

This project was built for Saylani Mass IT Training (SMIT) Hackathon.
