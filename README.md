# TVET Survey (`tvet_survey`)

A web application to conduct a **TVET Skill Gap Survey between Institutions of Higher Learning (IPT) and Industries** in Malaysia. It collects data on IPTs, academic courses, qualification levels, annual student intake, and technical/soft skills, while allowing users to suggest missing IPTs, courses, or skills for admin review and providing AI-assisted skill-gap analysis.

---

## Tech Stack & Requirements

- **Backend:** PHP (PDO MySQL; compatible with PHP 7.4+ / 8.x, includes `mbstring` fallback in `api.php`)
- **Database:** MySQL / MariaDB
- **Frontend:** HTML5, CSS3 (`style.css`), Vanilla JavaScript (`script.js` using `Fetch API`)
- **Optional Integration:** Google Gemini API (for AI analysis in `analisa_ai.php`)

---

## Project Files Overview (31 tracked files)

### 1. Core Public & API Files (5 files)
| File | Purpose |
| :--- | :--- |
| `index.php` | Main public survey page with cascaded dropdowns (State → IPT → Course → Qualification Level), skill selection, and modals for suggesting new IPTs, courses, or skills. |
| `api.php` | Central JSON API endpoint handling dropdown queries, survey submissions, user suggestions (`suggest_institute`, `suggest_course`, `suggest_skill`), and admin CRUD operations. |
| `script.js` | Frontend JavaScript for dynamic cascaded dropdowns, form validation, AJAX submissions, and suggestion modals. |
| `style.css` | Application stylesheet. |
| `config.php.example` | Configuration template for database credentials (`DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`), session handling, and `GEMINI_API_KEY`. Copy to `config.php` before running. |

### 2. Admin Panel & Authentication (7 files)
| File | Purpose |
| :--- | :--- |
| `login.php` | Admin login page. |
| `logout.php` | Admin session logout handler. |
| `menu.php` | Shared navigation bar for admin pages. |
| `admin.php` | Main admin dashboard for managing states, IPTs, courses, skills, submissions, and admin users. |
| `responden.php` | View and manage survey respondent submissions. |
| `skills.php` | Manage official technical and soft skills. |
| `analisa_ai.php` | AI-powered TVET skill gap analysis using Google Gemini API. |

### 3. Suggestions & Industry Skills Framework (6 files)
| File | Purpose |
| :--- | :--- |
| `cadang_institusi.php` | Admin review & approval page for user-suggested institutions (`temp_institutes`). |
| `cadang_kursus.php` | Admin review & approval page for user-suggested courses (`temp_courses`). |
| `cadang_skill.php` | Admin review & approval page for user-suggested skills (`temp_skills`). |
| `industry_framework.php` | Industry skills framework reference view. |
| `industry_skills_helper.php` | Helper functions for industry skills processing. |
| `import_industry_skills.php` | Importer script to load industry skills from `skill_Industries.csv`. |

### 4. Database & Reference Data (5 files)
| File | Purpose |
| :--- | :--- |
| `full_install.sql` | Full MySQL schema and initial seed data for fresh installation. |
| `database.sql` | Base MySQL database schema. |
| `industry_skills.sql` | SQL schema/data for industry skills. |
| `skill_Industries.csv` | Industry skills dataset (CSV). |
| `skill_Industries.pdf` | Industry skills reference document (PDF). |

### 5. Backup Copies & Repository Config (8 files)
- **Backup/Copy files (5):** `index copy.php`, `index copy 2.php`, `index copy 3.php`, `admin copy.php`, `admin copy 2.php`
- **Repository files (3):** `README.md`, `.gitignore`, `gitignore`

---

## File Structure

```text
tvet_survey/
├── index.php                    # Public survey form & suggestion modals
├── api.php                      # Central JSON AJAX API endpoint
├── script.js                    # Frontend cascaded dropdowns & modal handlers
├── style.css                    # Application stylesheet
├── config.php.example           # Config template (DB & Gemini API key)
│
├── login.php                    # Admin login
├── logout.php                   # Admin logout
├── menu.php                     # Admin navigation menu
├── admin.php                    # Admin dashboard (states, IPT, courses, users)
├── responden.php                # Survey respondent submissions view
├── skills.php                   # Official skills management
├── analisa_ai.php               # AI skill-gap analysis (Google Gemini)
│
├── cadang_institusi.php         # Review suggested IPTs (temp_institutes)
├── cadang_kursus.php            # Review suggested courses (temp_courses)
├── cadang_skill.php             # Review suggested skills (temp_skills)
├── industry_framework.php       # Industry skills framework viewer
├── industry_skills_helper.php   # Industry skills helper functions
├── import_industry_skills.php   # CSV-to-DB importer for industry skills
│
├── full_install.sql             # Complete MySQL schema + seed data
├── database.sql                 # Base MySQL schema
├── industry_skills.sql          # Industry framework SQL data
├── skill_Industries.csv         # Industry skills dataset (CSV)
├── skill_Industries.pdf         # Industry skills reference (PDF)
│
├── README.md                    # Project documentation
├── .gitignore                   # Git ignore rules
└── (* copy*.php)                # Legacy backup copies (5 files)
```

---

## Database Structure (`survey_ipt`)

The MySQL database consists of **12 core tables** (plus `temp_course` / `temp_institute` compatibility views in `full_install.sql`):

### 1. Master / Reference Tables
- **`states`**: `id`, `state_name`, `status` (`enable`/`disable`), `created_at`
- **`institutes`**: `id`, `state_id` → `states.id`, `institute_name`, `status` (`enable`/`disable`), `created_at`
- **`courses`**: `id`, `institute_id` → `institutes.id`, `course_name`, `campus_branch`, `qualification_level`, `status` (`enable`/`disable`), `created_at`
- **`skills`**: `id`, `skill_name`, `skill_type` (`technical`/`soft`), `qualification_level`, `created_at`

### 2. Survey Submissions
- **`survey_submissions`**: `id`, `respondent_name`, `respondent_email`, `respondent_position`, `state_id`, `institute_id`, `course_id`, `annual_intake`, `submitted_at`
- **`survey_submission_skills`**: `id`, `submission_id` → `survey_submissions.id`, `skill_id` → `skills.id`

### 3. User Suggestions (Pending Admin Review)
- **`temp_institutes`**: `id`, `state_id` → `states.id`, `institute_name`, `status` (`KIV`/`Approve`), `created_at`
- **`temp_courses`**: `id`, `institute_id` → `institutes.id`, `course_name`, `campus_branch`, `qualification_level`, `status` (`KIV`/`Approve`), `created_at`
- **`temp_skills`**: `id`, `skill_name`, `skill_type` (`technical`/`soft`), `qualification_level`, `skill_description`, `status` (`KIV`/`Approve`), `created_at`

### 4. Industry Framework & Admin
- **`industry_skills_framework`**: `id`, `focus_area`, `job_area`, `job_position`, `job_description`, `soft_skills_raw`, `technical_skills_raw`, `total_soft_skills`, `total_technical_skills`, `created_at`
- **`industry_job_required_skills`**: `id`, `framework_id` → `industry_skills_framework.id`, `skill_name`, `skill_type` (`technical`/`soft`), `created_at`
- **`admin_users`**: `id`, `username`, `password_hash`, `full_name`, `role`, `created_at`

```mermaid
erDiagram
    states ||--o{ institutes : "has"
    institutes ||--o{ courses : "offers"
    states ||--o{ temp_institutes : "suggested in"
    institutes ||--o{ temp_courses : "suggested for"
    survey_submissions ||--o{ survey_submission_skills : "selects"
    skills ||--o{ survey_submission_skills : "referenced by"
    industry_skills_framework ||--o{ industry_job_required_skills : "requires"
```

---

## Setup & Installation

1. **Configure database & API settings:**
   - Copy `config.php.example` to `config.php`.
   - Update `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`, and optionally `GEMINI_API_KEY`.
2. **Import the database:**
   - Create a MySQL database (default: `survey_ipt`).
   - Import `full_install.sql` (or `database.sql` + `industry_skills.sql`) via phpMyAdmin or MySQL CLI.
3. **Deploy:**
   - **Local (XAMPP):** Place the project folder in `htdocs/survey_ipt` and open `http://localhost/survey_ipt/`.
   - **Production (Linux cPanel):** Upload the files to `public_html` (or a subdirectory), ensure `pdo_mysql` is enabled, and configure `config.php` with your cPanel database credentials.
