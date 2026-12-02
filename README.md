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
