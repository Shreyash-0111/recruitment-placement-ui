# Kiran Academy — Recruitment & Placement Management System (UI Prototype)

This project is a static, clickable **UI Prototype** for Kiran Academy's **Recruitment & Placement Management System**, built strictly from [docs/ui-prototype-specification.pdf](docs/ui-prototype-specification.pdf). It demonstrates the complete recruitment and placement workflow—from login and candidate tracking to company management, job openings, applications, interviews, offers, joining, and management reports—using realistic hardcoded sample data.

> **Note:** Sample data is fictional and dated as of 02-Nov-2026 to match the specification samples.

---

## 2. Technology

- **Static HTML5** (12 linked pages)
- **One shared CSS3 stylesheet** ([css/style.css](css/style.css))
- **No backend**, **no database**, **no build tools**, and **no JavaScript** (tabs on the Placement Process page work using pure CSS radio inputs).

---

## 3. How to Open and Use the Prototype

1. **Download or clone** this repository to your computer:
   ```powershell
   git clone https://github.com/Shreyash-0111/recruitment-placement-ui.git
   ```
2. Open the project folder (`recruitment-placement-ui/`).
3. Double-click **`login.html`** (or right-click → *Open with* any modern web browser such as Chrome, Edge, or Firefox).
4. On the Login screen, review the pre-filled demo values (**Username:** `recruiter@demo.com`, **Role:** `Recruiter` — prototype only, no real authentication is performed).
5. Click **Login** to open `dashboard.html`, then use the **left sidebar** or in-page buttons to explore all 12 screens.

---

## 4. Page Inventory

| # | Page | File Name | Purpose |
|---|---|---|---|
| 1 | Login | [login.html](login.html) | Entry point and role selection (`Admin` / `Recruiter` / `Placement Officer`) |
| 2 | Dashboard | [dashboard.html](dashboard.html) | Operational summary cards, recruitment funnel, and recent activity |
| 3 | Candidate List | [candidates.html](candidates.html) | Search, filter, and browse candidate records |
| 4 | Candidate Add/Edit | [candidate-form.html](candidate-form.html) | Candidate profile entry and update with validation preview |
| 5 | Candidate Details | [candidate-details.html](candidate-details.html) | 360-degree candidate profile, applications, interviews, and offer history |
| 6 | Companies | [companies.html](companies.html) | Company master list, filters, and inline add/edit form |
| 7 | Job Openings | [jobs.html](jobs.html) | Browse and filter active, draft, and closed job requirements |
| 8 | Create/Edit Job | [job-form.html](job-form.html) | Detailed job requirement and eligibility criteria form |
| 9 | Applications | [applications.html](applications.html) | Candidate-job application pipeline and eligibility checks |
| 10 | Interviews | [interviews.html](interviews.html) | Interview scheduling form, upcoming cards, and interview status table |
| 11 | Placement Process | [placement-process.html](placement-process.html) | Pure CSS tabs for Interview Feedback, Offer Details, and Joining / Placement |
| 12 | Reports | [reports.html](reports.html) | Management dashboards, funnel, placement breakdowns, and job aging |

---

## 5. Click-by-Click Navigation Flows (PDF Section 6)

You can test all 5 core user journeys directly in your browser:

1. **Candidate Flow** (`Login → Dashboard → Candidates → Add Candidate → Candidate Details → Applications`)
   - Open [login.html](login.html) → click **Login** → arrives at [dashboard.html](dashboard.html).
   - Click **Candidates** in the sidebar (or **View Candidates**) → opens [candidates.html](candidates.html).
   - Click **+ Add Candidate** → opens [candidate-form.html](candidate-form.html) → click **Cancel** (or **Save** / **Update**) to return to [candidates.html](candidates.html).
   - Click **View** on `CAN1001 Rahul Patil` → opens [candidate-details.html](candidate-details.html).
   - Click **Open Pipeline** (or **View All Applications**) in Applications History → opens [applications.html](applications.html).

2. **Job Flow** (`Dashboard → Jobs → Create Job → Jobs List → View Applications`)
   - On [dashboard.html](dashboard.html), click **Jobs** in the sidebar (or **View Open Jobs**) → opens [jobs.html](jobs.html).
   - Click **+ Create Job** → opens [job-form.html](job-form.html) → click **Save Job** / **Cancel** to return to [jobs.html](jobs.html).
   - Click **View Applications** on `JOB-2026-001` → opens [applications.html](applications.html).

3. **Application Flow** (`Applications → Check Eligibility → Shortlist → Schedule Interview`)
   - On [applications.html](applications.html), review the **Check Eligibility** and **Shortlist** actions and eligibility/status badges.
   - Click **Schedule Interview** on `APP1001` → opens [interviews.html](interviews.html).

4. **Interview Flow** (`Interviews → Add Feedback → Selection / Offer / Placement`)
   - On [interviews.html](interviews.html), review the scheduling form and interview rows (`INT1001`–`INT1009`).
   - Click **Add Feedback** on `INT1008` → opens [placement-process.html](placement-process.html) showing Tab 1 (*Interview Feedback*), Tab 2 (*Offer Details*), and Tab 3 (*Joining / Placement*).

5. **Placement Flow** (`Selected → Offer → Offer Accepted → Joining → Mark Placed → Reports`)
   - On [placement-process.html](placement-process.html), view Rahul Patil (`SELECTED | Java Developer | 5.2 LPA | Offer ACCEPTED | Joining 01-Dec-2026`).
   - Click **Tab 2: Offer Details**, then **Tab 3: Joining / Placement** to inspect the offer and joining steps.
   - Click **Reports** (or **View Reports**) → opens [reports.html](reports.html).

---

## 6. Folder Structure

```text
recruitment-placement-ui/
├── .gitignore
├── README.md
├── login.html
├── dashboard.html
├── candidates.html
├── candidate-form.html
├── candidate-details.html
├── companies.html
├── jobs.html
├── job-form.html
├── applications.html
├── interviews.html
├── placement-process.html
├── reports.html
├── css/
│   └── style.css
├── images/
│   └── logo.png
├── docs/
│   └── ui-prototype-specification.pdf
└── screenshots/
    ├── .gitkeep
    ├── 01-login.png
    ├── 02-dashboard.png
    ├── 03-candidates.png
    ├── 04-candidate-form.png
    ├── 05-candidate-details.png
    ├── 06-companies.png
    ├── 07-jobs.png
    ├── 08-job-form.png
    ├── 09-applications.png
    ├── 10-interviews.png
    ├── 11-placement-process.png
    ├── 11b-placement-offer-tab.png
    ├── 11c-placement-joining-tab.png
    └── 12-reports.png
```

---

## 7. Screenshots

| | |
|---|---|
| ![Login Page](screenshots/01-login.png)<br>**01 — Login Page (`login.html`):** Role selector, demo credentials, and validation preview. | ![Dashboard Page](screenshots/02-dashboard.png)<br>**02 — Dashboard (`dashboard.html`):** 8 KPI cards, recruitment funnel, upcoming interviews, recent jobs, and placements. |
| ![Candidate List](screenshots/03-candidates.png)<br>**03 — Candidate List (`candidates.html`):** Filter panel, 10 candidate records (`CAN1001`–`CAN1010`), and pagination. | ![Candidate Form](screenshots/04-candidate-form.png)<br>**04 — Candidate Add/Edit (`candidate-form.html`):** Pre-filled profile form (`CAN1001`) and 4 validation previews. |
| ![Candidate Details](screenshots/05-candidate-details.png)<br>**05 — Candidate Details (`candidate-details.html`):** 360-degree view of `CAN1001 Rahul Patil` with applications, interviews, and offer history. | ![Companies](screenshots/06-companies.png)<br>**06 — Companies (`companies.html`):** Company master table (`COM101`–`COM106`), clickable open job counts, and inline form. |
| ![Job Openings](screenshots/07-jobs.png)<br>**07 — Job Openings (`jobs.html`):** Job summary cards (`30` total / `28` open) and 8 job requirements (`JOB-2026-001`–`008`). | ![Job Form](screenshots/08-job-form.png)<br>**08 — Create/Edit Job (`job-form.html`):** Pre-filled `JOB-2026-001` eligibility form and 3 job validation previews. |
| ![Applications](screenshots/09-applications.png)<br>**09 — Applications (`applications.html`):** Pipeline summary, 13 applications (`APP1001`–`APP1013`), and eligibility validation previews. | ![Interviews](screenshots/10-interviews.png)<br>**10 — Interviews (`interviews.html`):** Scheduling form, today/upcoming cards, 9 interviews (`INT1001`–`INT1009`), and past-date preview. |
| ![Placement Process Tab 1](screenshots/11-placement-process.png)<br>**11 — Placement Process Tab 1 (`placement-process.html`):** Interview feedback form for `INT1004` and offers tracking table. | ![Placement Process Tab 2](screenshots/11b-placement-offer-tab.png)<br>**11b — Placement Process Tab 2:** Offer details (`OFF1001` — `5.2 LPA`, `ACCEPTED`). |
| ![Placement Process Tab 3](screenshots/11c-placement-joining-tab.png)<br>**11c — Placement Process Tab 3:** Joining / Placement confirmation (`01-Dec-2026`, `Awaiting joining`). | ![Reports](screenshots/12-reports.png)<br>**12 — Reports (`reports.html`):** Management KPIs (`83.3%`), funnel, company/tech/recruiter tables, pending interviews, and job aging. |

---

## 8. Standard Status Labels (PDF Section 7)

| Entity | Standard Status Labels |
|---|---|
| **Candidate** | `ACTIVE`, `INACTIVE`, `ON_HOLD`, `PLACED` |
| **Job** | `DRAFT`, `OPEN`, `CLOSED` |
| **Application** | `APPLIED`, `ELIGIBLE`, `SHORTLISTED`, `INTERVIEW_SCHEDULED`, `SELECTED`, `REJECTED`, `WITHDRAWN` |
| **Interview** | `SCHEDULED`, `COMPLETED`, `RESCHEDULED`, `NO_SHOW`, `CANCELLED` |
| **Offer** | `OFFERED`, `ACCEPTED`, `REJECTED`, `EXPIRED`, `WITHDRAWN` |
| **Joining** | `JOINED`, `NOT_JOINED`, `DEFERRED`, `NO_SHOW` |

---

## 9. Sample Data Summary

- **Master Record Counts:**
  - **Candidates:** 10 (`CAN1001`–`CAN1010`)
  - **Companies:** 6 (`COM101`–`COM106`)
  - **Jobs:** 8 (`JOB-2026-001`–`JOB-2026-008`)
  - **Applications:** 13 (`APP1001`–`APP1013`)
  - **Interviews:** 9 (`INT1001`–`INT1009`)
  - **Offers / Placements:** 4 (`OFF1001`–`OFF1004`)
- **Dashboard & Report Funnel Totals (`01-Jan-2026 to 02-Nov-2026`):**
  - **Applications:** `1,200` → **Shortlisted:** `760` → **Interviewed:** `480` → **Selected:** `210` → **Joined:** `175` (**Placement % Offer-to-Join:** `83.3%`)

---

## 10. Prototype Acceptance Checklist (PDF Section 11)

- [x] **All 12 HTML pages are present** — Verified 12 `.html` files in the repository root matching Section 4/10.
- [x] **All pages use a common header, sidebar, typography, spacing, and button style** — All 12 pages link to [css/style.css](css/style.css) and share identical header/sidebar markup across pages 2–12.
- [x] **Navigation links between major pages work** — All relative `href` and `src` links resolve cleanly with 0 broken links.
- [x] **Pages contain realistic static sample data** — Includes 10 candidates, 6 companies, 8 jobs, 13 applications, 9 interviews, 4 offers, and reconciled report totals.
- [x] **Candidate, job, application, interview, offer, joining, and report workflows are visually represented** — All 5 Section 6 flows and all 3 placement tabs are present and clickable.
- [x] **No backend or database integration is required** — Pure static HTML5 + CSS3 with zero scripts or server calls.
- [x] **No technology-specific backend terminology appears in the prototype UI** — Verified 0 backend framework terms across all 12 HTML screens.
- [x] **Forms show expected fields and sample validation messages** — All 10 Section 8 validation messages are displayed via "Validation preview (prototype only)" panels and red-bordered fields.
- [x] **Tables include meaningful columns, status badges, and action links/buttons** — Every table uses consistent headers, alternating rows, Section 7 badges, and action links/buttons.
- [x] **The prototype is readable on common laptop screen sizes** — Verified 0 horizontal page overflow at `1366px`, `768px`, and `375px` widths across all 12 pages.

---

## 11. Deliverables Checklist (PDF Section 12)

- [x] **12 HTML files listed in the specification** (`login.html` through `reports.html`)
- [x] **One shared CSS file** ([css/style.css](css/style.css))
- [x] **Logo/image assets used by the prototype** ([images/logo.png](images/logo.png))
- [x] **Screenshots of all major pages** (`screenshots/01-login.png`–`12-reports.png`, including tabs `11b` and `11c`)
- [x] **Short README explaining how to open the prototype and navigate between pages** ([README.md](README.md))

---

## 12. Git Workflow Used

- **Branches:**
  - `main`: Stable milestone releases
  - `develop`: Integration branch
  - `feature/*`: Short-lived feature branches (`feature/design-system`, `feature/prototype-pages`, `feature/qa-docs`)
- **Commit Style:** Conventional Commits (`chore:`, `style:`, `feat:`, `fix:`, `test:`, `docs:`)
- **Pull Request Flow:** `feature/*` → `develop` → `main`
- **Release Tags:** `v0.1` (design system), `v0.5` (all 12 pages), `v1.0` (final QA, screenshots, and documentation)

---

## 13. Known Limitations

- **Static UI Prototype Only:** Forms do not save, update, or persist records across page reloads.
- **Placeholder Controls:** Action buttons such as **Save**, **Update**, **Search**, **Apply Filters**, **Check Eligibility**, **Shortlist**, **Reject**, **Schedule**, and **Print / Export (prototype only)** do not execute backend logic.
- **Static Pagination & Filters:** Pagination links (`1`, `2`, `3`, `Next`) and filter dropdowns are visual placeholders showing the intended interface behavior.
