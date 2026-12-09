## pickmesafe  College PRoject First Build

<div align="center">

# 🛡️ PickMeSafe

### Smart Women's Travel Safety & Vehicle Identification System

**Travel Safely • Stay Connected • Reach Securely**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![OCR](https://img.shields.io/badge/Tesseract-OCR-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Prototype-orange?style=for-the-badge)

### Developed by Dinesh Kumar R | C.S

[Overview](#-project-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Installation](#-installation-and-setup) •
[Developer](#-developer)

</div>

---

## 📖 Project Overview

**PickMeSafe** is a smart web-based travel safety and vehicle identification system designed to improve passenger safety, particularly for women travelling through public and private transportation.

The application integrates vehicle identification, driver information management, journey records, emergency location sharing and guardian notification workflows into a single platform.

Using Python, Flask, MySQL, OpenCV and Optical Character Recognition (OCR), the system explores image-based vehicle number plate recognition and allows passengers to retrieve registered vehicle and driver information before starting their journey.

PickMeSafe aims to promote safer transportation through technology, awareness, accountability and communication.

---

## 🎯 Project Objectives

- Enhance women's travel safety.
- Provide vehicle and driver information.
- Reduce risks associated with unfamiliar transportation.
- Explore automatic vehicle number plate recognition.
- Maintain passenger journey records.
- Support emergency location sharing.
- Prepare journey updates for trusted guardians.
- Provide centralized vehicle and driver management.
- Promote secure and responsible transportation.

---

## ⚠️ Problem Statement

Passengers travelling alone may face difficulties verifying vehicle details, identifying drivers and communicating their journey information to trusted contacts.

Traditional transportation systems may not provide passengers with sufficient access to vehicle information or emergency communication facilities.

PickMeSafe addresses these challenges by providing a centralized application that combines vehicle identification, passenger management and journey safety workflows.

---

## 💡 Proposed Solution

PickMeSafe provides a web-based platform where passengers can search registered vehicle details, review driver information, maintain journey records and prepare emergency messages.

The platform combines computer vision techniques with database-driven information retrieval to support safer and more informed travel decisions.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 👤 Passenger Registration | Create and manage passenger accounts. |
| 🔐 User Authentication | Session-based login and logout system. |
| 🚘 Vehicle Registration | Store registered vehicle information. |
| 🪪 Driver Management | Manage driver records and associated vehicles. |
| 📷 Image Recognition | Process uploaded vehicle number plate images. |
| 🔍 OCR Technology | Extract text experimentally using Tesseract OCR. |
| 🔎 Vehicle Search | Retrieve vehicle and driver information. |
| 🔑 OTP Generation | Generate one-time passwords using PyOTP. |
| 📍 Location Sharing | Record submitted journey and emergency locations. |
| 🚨 Emergency Assistance | Prepare emergency messages for guardians. |
| 👨‍👩‍👧 Guardian Management | Maintain trusted guardian contact information. |
| 🛣️ Journey History | Store passenger travel records. |
| ✅ Safe Arrival | Update journey completion status. |
| 📝 Feedback System | Collect passenger travel feedback. |
| 📊 Reports | Display travel and vehicle-related reports. |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Passenger] --> D[Web Interface]
    B[Vehicle Owner] --> D
    C[RTO Module] --> D

    D --> E[Flask Backend]

    E --> F[Authentication]
    E --> G[Vehicle Identification]
    E --> H[Journey Management]
    E --> I[Emergency Assistance]

    G --> J[OpenCV]
    J --> K[Tesseract OCR]

    F --> L[(MySQL Database)]
    G --> L
    H --> L
    I --> L

    I --> M[Guardian Message Preparation]
```

---

## ⚙️ System Workflow

```mermaid
flowchart TD
    A[Start] --> B[Passenger Registration or Login]
    B --> C[Search Vehicle]
    C --> D[Vehicle and Driver Information]
    D --> E[Start Journey]
    E --> F[Record Journey Details]
    F --> G{Emergency Situation?}

    G -->|Yes| H[Submit Emergency Location]
    H --> I[Prepare Guardian Alert]
    G -->|No| J[Continue Journey]

    I --> J
    J --> K[Confirm Safe Arrival]
    K --> L[Submit Feedback]
    L --> M[End]
```

---

## 👥 System Modules

### 1. Passenger Module

The passenger module allows users to register, log in, search vehicle details and manage their journey information.

**Functions:**

- Passenger registration and login
- Guardian contact management
- Vehicle and driver information lookup
- Journey registration
- Emergency location submission
- Safe arrival confirmation
- Feedback submission

### 2. RTO Module

The RTO module provides an interface for maintaining vehicle records and reviewing transportation reports within the application.

**Functions:**

- RTO-module login
- Vehicle registration
- Vehicle information management
- Overall travel reports

> This is an application-level RTO module and is not connected to an official government RTO database.

### 3. Vehicle Owner Module

The vehicle owner module allows registered owners to maintain vehicle and driver information.

**Functions:**

- Owner registration and login
- OTP generation
- Vehicle information management
- Driver registration
- Driver record management
- Travel reports

### 4. Vehicle Number Plate Recognition Module

This module uses computer vision and OCR techniques to process uploaded vehicle images.

**Technologies:**

- OpenCV
- Tesseract OCR
- Python
- Pillow

The current implementation explores number plate text extraction. Vehicle lookup primarily depends on stored records and selected registration information.

### 5. Emergency Assistance Module

The emergency assistance module allows passengers to submit their location and prepare emergency messages for their registered guardian.

**Functions:**

- Latitude and longitude submission
- Emergency message preparation
- Guardian contact retrieval
- Journey status updates
- Safe arrival message preparation

### 6. Database Management Module

The database module stores passenger, vehicle, owner, driver and journey-related information using MySQL.

---

## 🧠 Number Plate Recognition Process

The image processing module follows these stages:

```mermaid
flowchart LR
    A[Vehicle Image] --> B[Grayscale Conversion]
    B --> C[Noise Reduction]
    C --> D[Edge Detection]
    D --> E[Contour Detection]
    E --> F[Number Plate Region]
    F --> G[Tesseract OCR]
    G --> H[Extracted Text]
```

### Image Processing Techniques

- Grayscale conversion
- Gaussian blur
- Canny edge detection
- Contour detection
- Region selection
- Optical Character Recognition

The extracted text can support future improvements to automated vehicle identification.

---

## 💻 Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Frontend | HTML, CSS and static web assets |
| Template Engine | Jinja2 |
| Database | MySQL |
| Computer Vision | OpenCV |
| Text Recognition | Tesseract OCR |
| Image Processing | Pillow |
| OTP Generation | PyOTP |
| Database Connectivity | MySQL Connector |
| Authentication | Flask Sessions |
| Version Control | Git |
| Repository Hosting | GitHub |

---

## 📂 Project Structure

```text
pickmesafe/
│
├── database/
│   └── Database-related files
│
├── sample/
│   └── Sample project assets
│
├── static/
│   ├── Web assets
│   ├── proof/
│   ├── vehicle/
│   └── driver/
│
├── templates/
│   └── HTML template files
│
├── main.py
│
└── README.md
```

### File Description

| File / Directory | Purpose |
|---|---|
| `main.py` | Main Flask application and backend logic. |
| `database/` | Database-related project files. |
| `templates/` | Application frontend templates. |
| `static/` | Static resources and image upload directories. |
| `sample/` | Sample project resources. |
| `README.md` | Project documentation. |

---

## 🗄️ Database Design

The application uses MySQL to maintain structured project information.

| Table Name | Description |
|---|---|
| `pm_user` | Passenger and guardian information. |
| `pm_owner` | Vehicle owner information. |
| `pm_vehicle` | Registered vehicle details. |
| `pm_driver` | Driver information. |
| `pm_rto` | RTO-module account information. |
| `pm_travel` | Journey history, status and feedback. |

### Logical Database Relationship

```mermaid
erDiagram
    PM_USER ||--o{ PM_TRAVEL : creates
    PM_OWNER ||--o{ PM_VEHICLE : owns
    PM_OWNER ||--o{ PM_DRIVER : manages
    PM_VEHICLE ||--o{ PM_TRAVEL : used_for
```

> The diagram represents intended logical relationships. Actual database constraints may differ.

---

## 🚀 Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Python 3
- MySQL Server
- Git
- Tesseract OCR
- Visual Studio Code or another code editor

### Step 1: Clone the Repository

```bash
git clone https://github.com/mrdinesh2005/pickmesafe.git
```

### Step 2: Open the Project Directory

```bash
cd pickmesafe
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### Step 4: Install Required Libraries

```bash
pip install flask werkzeug mysql-connector-python opencv-python pytesseract pillow pyotp requests
```

### Step 5: Configure MySQL Database

Open MySQL and create the database:

```sql
CREATE DATABASE IF NOT EXISTS pickmesafe;
```

```sql
USE pickmesafe;
```

Inspect the `database` directory and import the provided database schema if available.

Update the database connection settings inside `main.py` according to your local MySQL configuration.

### Step 6: Configure Tesseract OCR

Install Tesseract OCR:

https://github.com/tesseract-ocr/tesseract

For Windows, configure the executable path according to your installation:

```python
pytesseract.pytesseract.tesseract_cmd = (
    r"C:\Program Files\Tesseract-OCR\tesseract.exe"
)
```

For Ubuntu or Debian:

```bash
sudo apt install tesseract-ocr
```

### Step 7: Run the Application

```bash
python main.py
```

### Step 8: Open the Application

Open your web browser and navigate to:

```text
http://127.0.0.1:5000
```

The application requires correctly configured database tables, dependencies and upload directories.

---

## 🔗 Application Routes

| Route | Description |
|---|---|
| `/` | Home page |
| `/user_reg` | Passenger registration |
| `/user_log` | Passenger login |
| `/rto_log` | RTO-module login |
| `/add_veh` | Vehicle registration |
| `/owner_reg` | Owner registration |
| `/owner_log` | Owner login |
| `/get_otp` | OTP generation |
| `/add_driver` | Driver registration |
| `/view_driver` | Driver information |
| `/veh_details` | Vehicle details |
| `/num_search` | Vehicle search |
| `/location` | Journey location |
| `/distance` | Distance page |
| `/view_status` | Journey status |
| `/feedback` | Passenger feedback |
| `/report` | Travel reports |
| `/over_report` | Overall reports |
| `/logout` | Logout |

---

## 📸 Project Screenshots

Project screenshots can be added to the repository to demonstrate the application interface.

Suggested screenshots:

- Home page
- Passenger registration
- Passenger dashboard
- Vehicle registration
- Driver management
- Vehicle number plate recognition
- Emergency assistance
- Journey history

---

## 🌟 Advantages

- User-friendly web interface.
- Centralized vehicle information.
- Computer vision-based image processing.
- Improved passenger awareness.
- Organized journey history.
- Guardian communication support.
- Emergency location assistance.
- Structured vehicle and driver management.
- Expandable system architecture.

---

## 🔒 Security and Privacy

PickMeSafe handles potentially sensitive passenger, driver and location information.

Recommended security improvements include:

- Password hashing and secure authentication.
- Role-based access control.
- Secure OTP verification.
- Database credential protection.
- Environment-based configuration.
- Input and image validation.
- CSRF protection.
- HTTPS communication.
- Location-sharing consent.
- Secure session management.

The current application is a development prototype and requires additional security improvements before public deployment.

---

## ⚠️ Current Limitations

- OCR accuracy depends on vehicle image quality.
- Automatic OCR-to-database matching requires improvements.
- An official government RTO integration is not available.
- Continuous real-time GPS tracking is not implemented.
- Automated emergency SMS delivery has not been verified.
- OTP generation requires secure verification and expiry handling.
- Production-level security testing is required.

PickMeSafe is not a replacement for official emergency services.

---

## 🔮 Future Enhancements

- [ ] Advanced AI-based number plate recognition.
- [ ] Automatic Number Plate Recognition (ANPR).
- [ ] Real-time GPS tracking.
- [ ] Google Maps integration.
- [ ] Automated SMS emergency alerts.
- [ ] WhatsApp notification integration.
- [ ] Android and iOS mobile applications.
- [ ] One-click SOS emergency button.
- [ ] Voice-activated emergency assistance.
- [ ] AI-based journey risk analysis.
- [ ] Facial recognition-based driver verification.
- [ ] Secure cloud database integration.
- [ ] Multi-language support.
- [ ] Advanced analytics dashboard.
- [ ] Production deployment and security testing.

---

## 🧪 Testing

The application should be tested using synthetic vehicle, passenger and driver information.

Recommended testing areas:

| Testing Type | Purpose |
|---|---|
| Functional Testing | Validate application features. |
| Database Testing | Verify database operations. |
| Authentication Testing | Check login and access controls. |
| OCR Testing | Evaluate number plate text extraction. |
| Security Testing | Identify application vulnerabilities. |
| Integration Testing | Verify communication between modules. |
| Usability Testing | Evaluate the user experience. |

---

## 🎓 Educational Purpose

This project demonstrates the practical implementation of:

- Python programming
- Full-stack web development
- Database management
- Computer vision
- Optical Character Recognition
- Web authentication
- Image processing
- Transportation safety technology
- Software engineering concepts

PickMeSafe combines academic knowledge with a practical, socially relevant application.

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test the application.
5. Commit your changes.
6. Submit a pull request.

```bash
git checkout -b feature/new-feature
```

```bash
git commit -m "Add new feature"
```

```bash
git push origin feature/new-feature
```

---

## 📜 License

No explicit open-source license has been specified.

Please contact the repository owner for permission regarding redistribution or reuse.

---

## 🙏 Acknowledgements

- Python Software Foundation
- Flask Development Community
- OpenCV Community
- Tesseract OCR Contributors
- MySQL
- GitHub
- Open-source developer community

---

## 👨‍💻 Developer

<div align="center">

### DINESH KUMAR R

**Computer Science | Software Developer**

Python • Full Stack Development • Computer Vision • Cybersecurity

[![GitHub](https://img.shields.io/badge/GitHub-mrdinesh2005-181717?style=for-the-badge&logo=github)](https://github.com/mrdinesh2005)

![Profile Views](https://komarev.com/ghpvc/?username=mrdinesh2005&color=blue&style=flat-square)

</div>

---

## ⭐ Support the Project

If you find this project useful:

- Star this repository.
- Fork the project.
- Share your suggestions.
- Contribute to future improvements.

---

<div align="center">

### 🛡️ PickMeSafe

**Technology for Safety. Innovation for Society.**

*Every journey deserves to be a safe journey.*

**Designed & Developed by Dinesh Kumar R**

© 2026 PickMeSafe

</div>
