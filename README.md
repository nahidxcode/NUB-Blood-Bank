# 🩸 NUB Blood Bank Management System

A Django-based blood bank management system developed as an academic project for **Software Development 3 (CSE 3292)** at Northern University Bangladesh.

The application provides separate workflows for administrators, blood donors, and patients, making it easier to manage blood donations, requests, and inventory.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python" />
  <img src="https://img.shields.io/badge/Django-3.0.5-green?logo=django" alt="Django" />
  <img src="https://img.shields.io/badge/Database-SQLite-blue?logo=sqlite" alt="SQLite" />
  <img src="https://img.shields.io/badge/Project-Academic-orange" alt="Academic Project" />
</p>

---

## ✨ Features

### 👨‍💼 Administrator
- Dashboard with an overview of donors, patients, requests, and blood inventory.
- Manage donor and patient records.
- View and manage blood requests.
- Review and approve or reject donation submissions.
- Monitor blood stock across all blood groups.

### 🩸 Blood Donor
- Register and log in as a donor.
- Create and manage a donor profile.
- Submit blood donation information.
- Track donation history and approval status.
- Submit blood requests and monitor their status.

### 🏥 Patient
- Register and log in as a patient.
- Create and manage a patient profile.
- Submit blood requests.
- View request history and approval status.

### 📦 Blood Inventory
- Maintain stock for eight blood groups.
- Automatically initialize inventory records.
- Update available stock after approved donations.
- Deduct stock after approved blood requests.
- Check stock availability before approving requests.

---

## 🩸 Supported Blood Groups

| Blood Group | Blood Group | Blood Group | Blood Group |
|:---:|:---:|:---:|:---:|
| A+ | A- | B+ | B- |
| AB+ | AB- | O+ | O- |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django 3.0.5 | Web framework |
| SQLite | Database |
| HTML5 & CSS3 | Frontend structure and styling |
| JavaScript | Client-side functionality |
| Bootstrap | Responsive UI components |
| django-widget-tweaks | Form customization |
| Pillow | Image handling |

---

## ⚙️ How It Works

1. **Registration:** Donors and patients create accounts through their respective registration pages.
2. **Authentication:** Users log in and access their role-specific dashboards.
3. **Blood Requests:** Patients and donors can submit blood requests.
4. **Donation Submission:** Donors submit donation details for administrative review.
5. **Approval:** Administrators review submitted requests and donations.
6. **Inventory Update:** Approved donations increase stock, while approved blood requests reduce the available quantity.

---

## 📁 Project Structure

```text
NUB-Blood-Bank/
│
├── blood/                    # Blood inventory and request management
├── donor/                    # Donor registration and donation workflows
├── patient/                  # Patient registration and request workflows
├── bloodbankmanagement/      # Main Django project configuration
│
├── static/                   # Static assets
├── templates/                # HTML templates
│
├── manage.py                 # Django management utility
├── requirements.txt          # Python dependencies
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/nahidxcode/NUB-Blood-Bank.git
cd NUB-Blood-Bank
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Create an administrator account

```bash
python manage.py createsuperuser
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

---

## 🗄️ Main Database Models

| Model | Description |
|---|---|
| `Stock` | Stores available quantities for each blood group. |
| `BloodRequest` | Stores blood requests submitted by patients or donors. |
| `Donor` | Stores donor profile information. |
| `BloodDonate` | Stores submitted blood donation records. |
| `Patient` | Stores patient profile information. |

---

## 🔮 Potential Improvements

- Real-time notifications for request and donation updates.
- Search and filtering for registered blood donors.
- Improved blood availability tracking.
- Email notifications for important updates.
- Enhanced authentication and access control.
- Automated testing and improved error handling.
- Modernized and more responsive user interface.

---

## 🎓 Academic Information

| Detail | Information |
|---|---|
| Project | NUB Blood Bank Management System |
| Course | Software Development 3 |
| Course Code | CSE 3292 |
| Institution | Northern University Bangladesh |
| Project Type | Academic Software Development Project |

---

## 📄 License

This project was developed for academic and educational purposes. You are welcome to explore the source code and use it as a learning reference.

---

<p align="center">
  <b>Developed as part of the CSE academic coursework at Northern University Bangladesh.</b>
</p>
