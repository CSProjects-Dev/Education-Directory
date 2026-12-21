# Conductivity — Karachi Education Directory

A modern, responsive, single-page education directory for Karachi, Pakistan — built for **Conductivity Consultancy (Pvt.) Ltd.** It brings together **Schools, Intermediate Colleges, Degree Colleges, Professional Colleges, and Universities** in one clean interface with live filtering, per-program fee tables, scholarship details, entry-test information, admission processes, and an interactive chatbot assistant.

## ✨ Features

### 🏫 Schools Directory (80+ listings)
- Filter by **Level/Stage** (Primary, Middle, Secondary, A-Level)
- Filter by **Board/Curriculum** (Cambridge, Matric, AKU-EB, Both)
- Filter by **Sector** (Private / Public)
- Filter by **Area** (North Nazimabad, DHA, Clifton, Gulshan-e-Iqbal, Gulistan-e-Johar, Gulshan-e-Hadeed, PECHS, Saddar, Korangi, Malir, F.B. Area, North Karachi, Orangi Town, Bahadurabad)
- Filter by **Maximum Monthly Fee** and **Scholarship/Aid availability**
- Each card shows monthly tuition, one-time admission fee, board tag, stages, programs, and official link

### 🎓 Colleges Directory
Organised into three sub-tabs:
- **Intermediate Colleges** — Pre-Medical, Pre-Engineering, ICS, Commerce, Arts (BIEK affiliated)
- **Degree Colleges** — BS programs (BS-BBA, BS-Commerce, BS-Computer Science, BS-Economics & Finance, etc.) with Program Group filter
- **Professional Colleges** — Medical, Dental, Nursing, Pharmacy, Allied Health, Education
- Public (government) colleges show **SECCAP admission** guidance automatically

### 🏛️ Universities Directory (30+ listings)
- Filters: **Search by name**, **Sector** (Public/Private), **Area**, **Program/Faculty**, **Scholarship**
- The **Program/Faculty filter searches across all four arrays** (`faculties`, `departments`, `programs`, `degrees`) — so selecting **"BBA"** returns every university offering BBA, not just one
- Each university card shows sector, established year, area, top programs, tuition preview, and scholarship banner
- **"View Full Profile"** opens a detailed modal containing:
  - Faculties
  - Departments
  - Degrees
  - Programs
  - **Fee Structure — Per Program** (table with tuition per semester/credit hour)
  - Scholarships & need-based aid
  - Entry Test details (e.g., NED: 40% HSC + 60% NED test)
  - Documents Required
  - Admission Process step-by-step
  - Official Website & Admission Portal links

### 💬 Conductivity Assistant (Chatbot)
- Floating launcher button with your **red "o" icon** (`chatbot-icon.png`)
- Ask questions in plain English:
  - *"Which universities offer BBA in Karachi?"*
  - *"Tell me about NED University"*
  - *"Find Cambridge schools in North Nazimabad"*
  - *"Which universities offer scholarships?"*
  - *"Show me medical colleges"*
  - *"What is SECCAP?"*
- The assistant searches the **live dataset** (not static text) and returns real, clickable results
- Clicking a university link in the chat **auto-switches to the Universities tab and opens its full profile modal**
- Quick-reply chips for common questions

### 🎨 Design & UX
- Official Conductivity brand palette: **Navy `#101042`** + **Crimson Red `#ff2020`**
- Sticky white navbar with logo, Services dropdown, search icon, and CTA
- Hero section with gradient mesh, animated orbs, grid pattern, and Unsplash background photo
- Category tabs with thumbnail images and icons
- Scroll-reveal animations (IntersectionObserver)
- Hover lift/glow effects, smooth transitions, and a responsive mobile drawer menu
- Fully responsive for mobile, tablet, and desktop
- `prefers-reduced-motion` respected for accessibility
- Modal supports **Esc** to close and backdrop click

### 📚 Parent & Student Guide
Six image-backed cards with practical advice:
1. Government Colleges: Apply Through SECCAP
2. Intermediate Groups Decide Your Path
3. University Recognition: Check HEC
4. University Fees: Compare Per-Program
5. Scholarships: Merit and Need-Based
6. Entry Tests: Prepare Early

