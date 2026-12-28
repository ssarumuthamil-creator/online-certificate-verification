# Online Verification System (Frontend Demo)

A modern, responsive multi-page **Online Verification System** built with **HTML5**, **internal CSS (`<style>`)**, **internal JavaScript (`<script>`)**, and browser **LocalStorage**.

> **Important Demo Notice:** Authentication and document verification are simulated locally in your browser. Uploaded files never leave your device, and verification statuses are **not** officially authenticated.

## Project Structure

```text
Online/
├── index.html                        # Home page, quick tracking, live feed, feature cards
├── README.md                         # Project documentation
├── docs/
│   └── sample-documents/
│       └── sample-id-card.png        # Sample PNG image for testing document upload preview
└── pages/
    ├── register.html                 # User registration with validation & strength meter
    ├── login.html                    # User login with one-click demo fill
    ├── user-dashboard.html           # Personal user dashboard & status sync
    ├── upload-document.html          # Document upload, preview & duplicate prevention
    ├── track-status.html             # Search & track applications by Application ID
    ├── admin-login.html              # Dedicated admin sign-in portal
    ├── admin-dashboard.html          # Admin console (Approve, Reject, Update Status, CSV, Reset)
    ├── about.html                    # Platform overview & demo transparency details
    └── contact.html                  # Contact form (LocalStorage) & FAQ
```

## Demo Credentials

- **Demo Admin:** `admin@verifytrust.demo` / `Admin@123`
- **Demo User:** `alex@verifytrust.demo` / `User@123`

## Features

- Unique auto-generated Application IDs (`OVS-YYYY-XXXX`)
- Duplicate application prevention (blocks matching active Document Type + Document Number)
- File type validation (`PDF`, `JPG`, `PNG`) and 5 MB max size check
- Live document previews (image thumbnails & inline PDF preview)
- Color-coded status badges (**Pending**, **Verified**, **Rejected**)
- Real-time LocalStorage sync between Admin Dashboard, User Dashboard, and Track Status
- Responsive sidebar navigation drawer on mobile/tablet
- CSV export & Reset Demo Data utility
