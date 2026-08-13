# MediFlow Frontend - Angular 14 Enterprise App

Modern, responsive Angular application for the MediFlow Clinic Management System (CMS). Built with custom dark glassmorphic design tokens, FontAwesome 6, Google Fonts, and lazy-loaded role modules.

---

## 📂 Directory Structure

```text
cms-frontend/
├── src/
│   ├── app/
│   │   ├── admin/             # Admin Command Center Module
│   │   ├── doctor/            # Doctor Hub & Schedule Module
│   │   ├── labtechnician/     # Diagnostics & Pathology Module
│   │   ├── pharmacist/        # Pharmacy Stock & Billing Module
│   │   ├── receptionist/      # OPD Reception & Patient Desk Module
│   │   ├── shared/            # Shared Models, Services & Utilities
│   │   ├── app-routing.module.ts # Lazy Loading Root Router
│   │   ├── app.component.html # Top Navigation Bar & Shell Layout
│   │   └── app.module.ts      # Root Angular Module
│   ├── assets/                # Images & Favicon
│   ├── environments/          # API Base URL Settings (`environment.ts` & `environment.prod.ts`)
│   ├── index.html             # Fonts, CDNs & App Root HTML
│   └── styles.scss            # Central CSS Custom Properties & Design Tokens
├── angular.json               # Angular CLI Configuration & Budgets
└── package.json               # Scripts & Node Modules
```

---

## 🚀 Quick Start Guide

### 1. Installation
```bash
npm install
```

### 2. Development Server
```bash
npm start
# App will open automatically on http://localhost:4200/
```

### 3. Building Production Artifacts
```bash
npm run build
```
Output files will be generated in `dist/demo-cms-app`.

---

## 🎨 Theme & Customization
- **Primary Color:** `#06b6d4` (Cyan Accent)
- **Background Theme:** Deep Slate `#090d16` with Glassmorphism (`backdrop-filter: blur(12px)`)
- **Typography:** `Inter` (Body) & `Outfit` (Headings)
- **Icons:** FontAwesome 6 Free CDN
