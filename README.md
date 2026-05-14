# Med Bridge – Credentialing & Billing Portal

**Live Link:** [https://devwaqas.pythonanywhere.com/](https://devwaqas.pythonanywhere.com/)

## Project Overview

Healthcare organizations frequently encounter operational inefficiencies due to fragmented credentialing data, manual provider onboarding, and the absence of automated document expiration tracking. **Med Bridge** is a comprehensive web-based credentialing and billing management system developed to centralize these workflows.

The application provides a secure environment for healthcare providers to manage their professional profiles, track credentialing progress through real-time completion analytics, and handle complex document requirements. By consolidating disparate data points—such as NPI, DEA, and tax identifiers—into a unified digital record, the system eliminates administrative bottlenecks and ensures compliance readiness for state applications.

---

## Technical Architecture

The platform is architected as a full-stack monolithic application using the **Django** framework, prioritizing security, data integrity, and rapid server-side rendering.

### Backend and Database

- **Python 3 / Django:** Utilized for its robust ORM and built-in security features. The backend manages complex relational logic between Users, Profiles, Organizations, and Documents.
- **Django ORM:** Manages data persistence across five primary models (`Profile`, `Organization`, `ProviderDetail`, `Document`, and `Insurance`), ensuring referential integrity via automated Cascades.
- **Database:** SQLite is utilized for current deployment, with an architecture designed for seamless migration to PostgreSQL or MySQL for high-concurrency environments.

### Frontend and UI

- **Django Template Language:** Used to render dynamic server-side content, ensuring fast initial load times and SEO-friendly structures.
- **Bootstrap 5 & CSS3:** Provides a responsive, mobile-first grid system and standardized UI components.
- **ReportLab:** Integrated for the programmatic generation of structured PDF state applications, mapping database fields directly onto document templates.

### Security and Authentication

- **Django Authentication System:** Implements secure session-based authentication.
- **Middleware Protection:** Sensitive routes are secured via `@login_required` decorators and server-side validation to prevent unauthorized data access.

---

## Key Functionality

### 1. Provider Registration and Authentication

- Multifaceted registration capturing personal identifiers (SSN, NPI, DOB) and professional specialties.
- Automated creation of related Profile and ProviderDetail entities upon account initialization.
- Secure email-based authentication with session persistence.

### 2. Centralized Credentialing Dashboard

- **Progress Tracking:** Dynamic calculation of profile completion percentages across Personal, Organizational, and Provider data segments.
- **Status Alerts:** Automated notification system for document lifecycle management, including "Pending," "Approved," "Expiring Soon," and "Expired" statuses.

### 3. Document Lifecycle Management

- Secure file upload system for critical credentials (W9, DEA, Board Certifications, CLIA).
- Categorization and metadata tagging, including expiration date tracking and state-specific licensing details.

### 4. Data Export and Reporting

- **Data Summary:** A consolidated view of all provider data for internal auditing.
- **PDF Generation:** Automated generation of a printable State Application PDF, pre-populated with provider data to facilitate external submissions.

---

## About ShadowCode

**ShadowCode** is a web design and development studio building clean, professional websites for businesses that want to stand out online.

Website: [shadowcodeweb.vercel.app](https://shadowcodeweb.vercel.app)

### Interested in a Similar Website?

If you need a website for your business, get in touch directly.

**[Contact ShadowCode](https://shadowcodeweb.vercel.app/contact.html)**
