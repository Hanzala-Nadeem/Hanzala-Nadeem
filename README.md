<h1 align="center">Hi, I'm Muhammad Hanzala</h1>
<h3 align="center">Computer Science student who builds and ships complete products, from the data model to the live deployment.</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/hanzala-nadeem"><img src="https://img.shields.io/badge/LinkedIn-hanzala--nadeem-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:hanzalanadeem9926@gmail.com"><img src="https://img.shields.io/badge/Email-hanzalanadeem9926%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://screenlife.org"><img src="https://img.shields.io/badge/Live-screenlife.org-2E7D32?style=flat&logo=googlechrome&logoColor=white" alt="screenlife.org"></a>
  <img src="https://img.shields.io/badge/Lahore-Pakistan-555555?style=flat&logo=googlemaps&logoColor=white" alt="Lahore, Pakistan">
</p>

- BS Computer Science at **COMSATS University Islamabad, Lahore Campus**
- **1st place, LoopVerse 2.0 Hackathon** as team lead
- **Freelance web developer** since June 2025: 5+ responsive websites for international clients
- Comfortable across the stack: Android, Python and Java backends, databases, and cloud deployment

---

## Featured work

### Screenlife: digital wellbeing research platform (Final Year Project)
A complete research system that studies how people use their phones, with a public website that explains it.

| Part | What it is |
|------|------------|
| **Android data-collection app** | Kotlin, Room and WorkManager. Collects consented phone-usage data, keeps it in a local outbox and uploads it in the background, even on unreliable networks. |
| **Backend and research console** | FastAPI, SQLAlchemy, PostgreSQL and Alembic, with an admin console for the research team. Deployed on Azure with scheduled backups and monitoring. |
| **[screenlife.org](https://screenlife.org)** | Public blog and knowledge site covering digital addiction, screen time, sleep, mental health, focus, kids and screens, and digital detox. Written for real readers, not researchers. |

Privacy is part of the design: no message contents, contacts, location or notification text is ever collected.

### [CodeForge](https://github.com/Hanzala-Nadeem/CodeForge): QR code and barcode generator &nbsp; [Live demo](https://hanzalanadeem.pythonanywhere.com/)
- Django app with 6 QR types (URL, text, email, phone, SMS, Wi-Fi) and 6 barcode formats (EAN-13, EAN-8, UPC-A, Code 128, Code 39, ITF).
- **Checks its own output:** every code is decoded back with ZXing-C++ before you can download it.
- Validates GS1 check digits, colour contrast and logo size; live preview as you type; PNG, SVG and print-ready PDF export.
- Security headers, CSRF and Content Security Policy, uploads checked by file content. No database: everything is generated in memory.

### SnapStock: inventory from a single photo &nbsp; *(in progress)*
Point a camera at a product and SnapStock does the rest:
- **Photo quality check** for blur, exposure, glare, contrast, noise and resolution, with a Good / Acceptable / Retake verdict and tips.
- **Finds and verifies every barcode**, rejecting text, logos and stripes. Each result is confirmed with the check digit and by redrawing the number as bars and comparing it with the image.
- **Explains failures** such as a barcode cut off at the edge, too small, blurred or under glare.
- **Reads expiry dates with OCR**, including dot-matrix print.
- **Product lookup** through a local catalog, Open Food / Beauty / Pet Food / Products Facts, Open Library and UPCitemdb, and still reports the GS1 country when nothing matches.
- **Inventory management:** SQLite, categories, expiry tracking, scan history and analytics, bulk scanning, CSV and Excel export, and a digital image processing lab.

### DukaanX: retail inventory, production and POS system
- Spring Boot platform that unifies purchasing, multi-department inventory, in-house production, point of sale and profit and loss accounting.
- FIFO batch costing and three-level role-based access (Admin, Manager, Cashier).
- Java, Spring Boot, Spring Security, Spring Data JPA / Hibernate, MySQL, Thymeleaf, HTMX.

### Company support chatbot (RAG)
- Embeds a company knowledge base into a vector store and retrieves the most relevant passages to ground every answer, reducing made-up responses.
- Python, Gemini API, Supabase (pgvector), embeddings.

### Full-stack e-commerce store
- Storefront, cart, atomic checkout with Stripe payments, and an admin panel.
- Node.js, Express 5, EJS, MongoDB / Mongoose, JWT, Helmet.

---

## Tech stack

**Languages**
<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" alt="SQL">

**Backend**
<br>
<img src="https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white" alt="Django">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white" alt="Spring Boot">
<img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/REST_APIs-555555?style=flat&logo=postman&logoColor=white" alt="REST APIs">

**Mobile and frontend**
<br>
<img src="https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white" alt="Android">
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5">
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3">
<img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white" alt="Bootstrap">
<img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=flat&logo=thymeleaf&logoColor=white" alt="Thymeleaf">

**Databases**
<br>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" alt="SQLite">
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase">

**AI and data**
<br>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white" alt="Pandas">
<img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat&logo=googlegemini&logoColor=white" alt="Gemini API">

**Cloud and tools**
<br>
<img src="https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white" alt="Azure">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white" alt="Postman">

---

## Certifications

- **Machine Learning Specialization** by Andrew Ng (Coursera)
- **Spring Boot and REST API Development** by Chad Darby (Udemy)

## Right now

- Field-testing Screenlife with real participants
- Building SnapStock
- Open to **internships and junior developer roles** in backend, full-stack or mobile development

<p align="center"><a href="https://www.linkedin.com/in/hanzala-nadeem">LinkedIn</a> &nbsp;|&nbsp; <a href="mailto:hanzalanadeem9926@gmail.com">hanzalanadeem9926@gmail.com</a> &nbsp;|&nbsp; <a href="https://screenlife.org">screenlife.org</a> &nbsp;|&nbsp; <a href="https://hanzalanadeem.pythonanywhere.com/">CodeForge live</a></p>
