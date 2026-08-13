# MediFlow - Enterprise Clinic Management System (CMS)

A full-stack Clinic Management System (CMS) designed for modern healthcare facilities. Built with a robust **Django REST Framework** backend API and an **Angular 14** enterprise frontend with custom glassmorphism styling and department dashboards.

> 📖 **For non-technical stakeholders & project overview**: Check the comprehensive **[PROJECT_OVERVIEW.md](file:///d:/cms/PROJECT_OVERVIEW.md)** for user role walkthroughs, recent enhancements, and the future development roadmap.

---

## 📁 Repository Directory Structure

```text
d:\cms\
├── cms-Api/               # Django REST Framework Backend
│   ├── cms_app/           # Core Django App (Models, Views, Serializers, URLs)
│   ├── cmsrest_api/       # Django Project Settings & Root Router
│   ├── manage.py          # Django Management Script
│   ├── requirements.txt   # Python Dependencies
│   └── README.md          # Backend Specific Documentation
│
├── cms-frontend/          # Angular 14 Frontend Application
│   ├── src/               # Components, Modules, Services, Design Tokens
│   │   ├── app/           # Role Modules (Pharmacist, Doctor, Receptionist, Lab, Admin)
│   │   ├── assets/        # Static Media & Icons
│   │   ├── environments/  # Dev & Production API URL Configs
│   │   └── styles.scss    # Global Design Tokens & Theme
│   ├── angular.json       # Angular CLI Config
│   ├── package.json       # Node Dependencies & Scripts
│   └── README.md          # Frontend Specific Documentation
│
├── .gitignore             # Root Git Ignore Rules
└── README.md              # Main Project Readme (This File)
```

---

## ✨ System Features & Modules

### 1. 💊 Pharmacy Operations (`/medicines`)
- Real-time pharmaceutical stock catalog & status indicators (`In Stock`, `Low Stock`, `Disabled`).
- Medicine registration & price management.
- Doctor prescription queue fulfillment & itemized billing history.
- Printable medical invoice view with GST header & total calculation.

### 2. 👨‍⚕️ Doctor Consultation Hub (`/doctor`)
- Specialist doctor directory and qualification schedules.
- Duty shift management & consultation fee tracking.
- OPD consultation appointment queues.

### 3. 📋 Reception & Registration Desk (`/receptionist`)
- Patient registration, OPD token generation, and live waiting queue.
- Consultation booking and patient records.

### 4. 🔬 Diagnostics & Laboratory (`/labtechnician`)
- Pathology lab test catalog & sample processing queue.
- Test report result entry & verified report output.

### 5. 🛡️ Executive Admin Command Center (`/admin`)
- Executive dashboard with staff headcount, OPD revenue tracking, and security audit logs.

---

## 🚀 Quick Start Guide

### Prerequisites
- **Python**: `3.10+` or `3.12`
- **Node.js**: `v16+` or `v18+`
- **npm**: `v8+`

---

### Step 1: Start Backend Server (`cms-Api`)

```bash
# Navigate to backend folder
cd cms-Api

# Install Python dependencies
pip install -r requirements.txt

# Run Database Migrations
python manage.py makemigrations
python manage.py migrate

# Start Django Development Server (listening on http://127.0.0.1:8000)
python manage.py runserver
```

---

### Step 2: Start Frontend Application (`cms-frontend`)

```bash
# Navigate to frontend folder
cd cms-frontend

# Install Node dependencies
npm install

# Build Production Bundle (0 errors)
npm run build

# Start Angular Live Development Server (listening on http://localhost:4200)
npm start
```

Open your web browser and navigate to **`http://localhost:4200/`**.

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | Angular 14, RxJS, TypeScript, SCSS, FontAwesome 6, Google Fonts (Inter & Outfit) |
| **Backend** | Python 3.12, Django 4.2, Django REST Framework, Django CORS Headers |
| **Database** | SQLite3 (Development) / MySQL (Production Configured) |
| **Architecture** | RESTful API + Lazy-Loaded Angular Feature Modules |

---

## 📄 License
This project is licensed under the MIT License.
