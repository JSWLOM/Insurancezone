# Insurancezone-frontend

## ONE-LINE SUMMARY 

"Architected and deployed a production full-stack insurance agency management
 platform with real users across Uttar Pradesh — handling leads, bilingual
 public website, role-based staff portal, GPS geo-fence attendance, leave
 management, holiday tracking, and automated payroll reports."

---
## LIVE LINK - https://insurancezone.co.in/
## TECH STACK (complete list)

### Backend
- Language        : Python 3.11
- Framework       : FastAPI (async REST API)
- Server          : Uvicorn (ASGI)
- Database        : MongoDB Atlas (cloud NoSQL)
- DB Driver       : Motor 3.4 (fully async)
- Authentication  : JWT — python-jose (access tokens, 30 min)
                    Opaque refresh tokens (7 days, stored in MongoDB with TTL index)
- Password hashing: bcrypt via passlib
- HTTP client     : httpx (async, used for Sheets sync)
- Data validation : Pydantic v2 + pydantic-settings
- Config mgmt     : python-dotenv + environment variables

### Frontend
- Languages       : HTML5, CSS3, Vanilla JavaScript (ES2022)
- No framework    : Pure DOM APIs, Fetch API, template literals
- Fonts           : Google Fonts (Cormorant Garamond + DM Sans + Noto Sans Devanagari)
- Storage         : localStorage (JWT tokens, user session)
- Maps            : Google Maps Embed API
- PWA-ready       : Mobile-responsive, bottom nav, safe-area insets

### Infrastructure & DevOps
- Backend host    : Koyeb (containerized cloud, Singapore region)
- Frontend host   : Static (insurancezone.co.in)
- Version control : Git + GitHub (private repo)
- CI/CD           : Koyeb auto-deploy on GitHub push
- Domain          : Custom domain with HTTPS

### Integrations
- Google Sheets   : Google Apps Script Web App (POST webhook)
                    Auto-syncs enquiries, attendance, leaves to spreadsheet
- Google Maps     : Embedded office location with directions link
- Geolocation API : Browser GPS for real-time distance tracking

### Algorithms & Systems
- Haversine Formula: Custom Python + JS implementation for GPS geo-fence
                     Calculates great-circle distance between two coordinates
- RBAC system     : 4 roles — Admin / Manager / Agent / Viewer
                    Role-based route guards on both backend and frontend
- IST timezone    : All datetime stored in UTC, displayed in Asia/Kolkata
                    Custom IST offset math to avoid library dependency

---

## FEATURES BUILT (exhaustive list)

### Public Website (index.html)
- Hero section with animated stats
- 8 service cards with Unsplash images (Life, Health, Vehicle, Business,
  Property, Machine, Finance/Refinance, Factory Insurance)
- Hindi ↔ English bilingual toggle (all content switches instantly)
- Lead enquiry form → MongoDB + Google Sheets sync (simultaneous)
- Google Maps office embed with directions
- Trust bar with infinite scroll animation
- Blog/resource section (3 articles, bilingual)
- SEO: Schema.org JSON-LD (InsuranceAgency type), meta tags, OG tags,
  canonical URL, XML sitemap link, IRDAI disclosure

### Authentication System (portal.html)
- Separate Staff Login and Admin Login tabs
- JWT access token (30 min) + opaque refresh token (7 days)
- Auto-redirect if already logged in
- Refresh token auto-rotation on 401
- Role-based dashboard redirect
- Secure logout (server-side token revocation)

### Admin Dashboard (dashboard.html)

  OVERVIEW TAB
  - Live KPI cards: Total Leads, Policies Issued, Team Present Today, Monthly Revenue
  - Editable metrics (admin/manager click-to-edit via prompt)
  - Revenue formatter: auto-converts to ₹L / ₹Cr notation
  - Recent enquiries table with time-ago formatting
  - Today's attendance list with online/offline dots

  LEADS & ENQUIRIES TAB
  - Full enquiry table (name, phone, type, city, status, source, date)
  - Status management: New → Contacted → Converted
  - Real-time count display

  ATTENDANCE TAB
  - Admin/Manager view: Today's full team log (present/absent/on-leave cards)
  - Staff view: Own monthly records with present/absent/late cards
  - GPS Punch panel (all roles):
    • Live watchPosition (updates every 5 sec)
    • Animated green/red ring — inside/outside geo-fence
    • Live distance counter badge ("85m from office")
    • Blinking green dot while GPS is active
    • Cached GPS → instant punch on button tap
    • Auto-stops GPS watch on punch-out or tab switch
  - Employee Attendance History (admin/manager):
    • Employee dropdown (auto-defaults to self)
    • Month navigation (‹ July 2026 ›)
    • Calendar View (📅) ↔ Table View (☰) toggle
    • Color-coded calendar: Present/Late/Absent/Leave/Holiday/Sunday/Future
    • Hover tooltip shows punch times
    • Clickable calendar cells for admin mark attendance
  - Staff Calendar View: defaults to calendar, toggle to table
  - Admin Mark Attendance (admin/manager):
    • Click any non-future, non-Sunday calendar cell
    • Modal: punch-in time + punch-out time (IST input → UTC storage)
    • Auto-calculates: is_late, working_hours, status, early_departure
    • Stores manual_entry flag + marked_by name
    • Calendar shows ✏ badge on manually-marked days
    • Dashed inner border to visually distinguish from GPS entries
  - Holiday Management (admin/manager):
    • Declare any date as holiday (name + date)
    • Holidays shown as purple 🎉 cells in all calendars
    • Auto-excluded from absent count and working days calculation
    • Remove holiday option

  LEAVE TAB
  - Staff view: Apply form (Annual/Unpaid) + own history table
  - Leave balance tracker with progress bar (Annual: X/6 days)
  - Overlap detection (server-side: no duplicate date range)
  - Past-date block (uses IST date, not UTC — Koyeb is Singapore timezone)
  - Admin/Manager view: Pending requests with Approve/Reject buttons
  - On approval: auto-marks attendance days as "on-leave"
  - On approval: auto-deducts from leave balance

  EMPLOYEES TAB (admin/manager only)
  - Full staff directory table
  - Add Employee modal (name, email, password, phone, dept, role)
  - Role-colored badges (admin=red, manager=amber, agent=green, viewer=blue)
  - Remove employee (admin only, cannot remove self)
  - Token revocation on deletion

  REPORTS TAB
  - Admin/Manager: Team monthly report
    • Correct working days = month days − Sundays − holidays
    • Absent = working days − present (NOT hardcoded 26)
    • Holidays column (replaces old "Leaves" column)
    • Avg attendance %, Late arrivals count
  - Staff: Personal monthly report (present/absent/late/attendance %)
  - 🖨 Print / Payroll Report:
    • Select any employee + month + year
    • Opens new browser tab with print-ready page
    • Company header (Insurance Zone, address, IRDAI)
    • 8 summary stat cards
    • Full daily log (every day, color-coded rows)
    • Shows GPS vs Admin-marked distinction
    • Live Salary Calculator:
        - Enter basic salary → auto-calculates per-day rate
        - Deduction for absent days
        - Net payable after deductions
    • Three signature lines (Employee / Manager / Authorized Signatory)
    • Window.print() triggered automatically

### Mobile Experience
- Fully responsive (works on all screen sizes)
- Mobile: sidebar hidden → mobile top bar + bottom navigation
- Logout button visible in mobile top bar
- Bottom nav tap fix: env(safe-area-inset-bottom), min-height, touch-action
- Toast positioned above bottom nav on mobile
- Attendance GPS works on mobile browser (uses device GPS)
- Calendar scrollable on small screens

---

## ARCHITECTURE DECISIONS (for interviews)

1. Why FastAPI over Django/Flask?
   Async-first for MongoDB Motor driver, automatic Swagger docs, Pydantic
   validation, fastest Python framework for I/O-bound workloads.

2. Why opaque refresh tokens (not JWT refresh)?
   Individual revocation — when admin deletes an employee, all their tokens
   are immediately invalidated. JWT refresh tokens can't be revoked without
   a denylist anyway, so opaque + MongoDB TTL is cleaner.

3. Why MongoDB over PostgreSQL?
   Schema flexibility (attendance records have optional GPS fields), no
   migrations needed for new fields (like manual_entry), good fit for
   document-style data like enquiries and leave records.

4. Why no framework (Vue/React) for frontend?
   Small team, no build step needed, faster iteration, no npm dependency
   hell, single HTML file = one click deploy to any static host.

5. Why Haversine in JS AND Python?
   Backend validates on punch-in (cannot be spoofed), frontend shows
   real-time distance as you walk (watchPosition). Both use identical math.

6. Why IST-aware date logic?
   Koyeb deploys to Singapore (UTC+8). India is UTC+5:30. Without IST
   correction, a 9 AM IST punch-in would be filed under yesterday's date
   (it's past midnight in Singapore at some hours).

7. Why Google Apps Script over Sheets API?
   Zero credentials needed — no service account JSON, no OAuth flow.
   One URL, POST JSON. Non-blocking (httpx async). If it fails, the main
   request still succeeds.

---

## DATABASE COLLECTIONS (7 total)

| Collection      | Purpose                                      |
|-----------------|----------------------------------------------|
| users           | Employee accounts, hashed passwords, roles   |
| refresh_tokens  | Opaque tokens with 8-day TTL auto-expiry     |
| enquiries       | Lead form submissions + status tracking      |
| attendance      | Daily punch-in/out records, GPS + manual     |
| leaves          | Leave applications + approval status         |
| leave_balances  | Annual leave balance per employee per year   |
| holidays        | Declared office holidays (unique per date)   |
| metrics         | Editable KPIs: policies_issued, revenue      |

---

## API ENDPOINTS (20+ routes)

Auth:     POST /login  /register  /refresh  /logout  GET /me  /users
Enquiry:  POST /  GET /  /{id}  PATCH /{id}  GET /stats/summary
Attendance: POST /punch-in  /punch-out  /admin-mark
            GET /today  /me  /employee/{id}  /geofence
Leave:    POST /apply  PATCH /{id}/action
          GET /  /me  /balance/me  /balance/{id}
Holidays: POST /  GET /  DELETE /{date}
Metrics:  GET /  PATCH /{key}
Health:   GET /health

---

## METRICS (for resume bullet points)

- 20+ API endpoints across 6 resource groups
- 7 MongoDB collections with 15+ compound indexes
- 4-tier RBAC (Admin / Manager / Agent / Viewer)
- 200m geo-fence with Haversine great-circle math
- Real users: Insurance Zone, Ghazipur, Uttar Pradesh
- Bilingual: Hindi + English (full content toggle)
- 8 insurance categories covered
- Payroll report with salary deduction calculator
- Zero framework frontend — pure HTML/CSS/JS

---

## RESUME BULLET POINTS (copy-paste ready)

• Architected and deployed InsureDesk, a production full-stack insurance
  agency management platform with real users; handles lead CRM, bilingual
  public website (Hindi/English), HR ops, and payroll reporting.

• Built FastAPI backend with async MongoDB (Motor), implementing JWT + opaque
  refresh token auth, 4-tier RBAC (Admin/Manager/Agent/Viewer), and automatic
  token revocation on employee deletion.

• Engineered real-time GPS geo-fence attendance system using Haversine
  great-circle formula (Python + JS); employees punch in/out only within 200m
  of office, with live distance ring and IST-aware timezone correction for
  Koyeb Singapore deployment.

• Integrated Google Sheets CRM via Google Apps Script webhook; enquiry form
  submissions sync to MongoDB and Google Sheets simultaneously, non-blocking.

• Designed admin HR module: leave application/approval workflow with balance
  tracking, holiday declaration system, admin attendance correction with manual
  audit trail (✏ badge), and printable monthly payroll report with live
  salary deduction calculator.

• Implemented bilingual public website with SEO (Schema.org JSON-LD,
  meta tags, OG tags), Schema.org InsuranceAgency markup, Google Maps embed,
  and animated hero section.

• Deployed on Koyeb (backend) with CI/CD via GitHub push; managed environment
  configuration for production vs. development across 3 frontend pages.

---

## LINKEDIN PROJECT DESCRIPTION

InsureDesk — Full-Stack Insurance Agency Platform

Built a production-grade web platform for an insurance advisory firm in
Uttar Pradesh, India. The system serves real users daily for lead management,
employee HR operations, and payroll processing.

Tech: Python · FastAPI · MongoDB Atlas · JWT Auth · Vanilla JS · Koyeb

Key features: GPS geo-fence attendance with Haversine algorithm, bilingual
(Hindi/English) public website with SEO, role-based staff dashboard (Admin/
Manager/Agent/Viewer), leave management with auto-balance deduction, holiday
tracking, admin attendance correction with audit trail, and printable monthly
payroll reports with salary calculator.

#Python #FastAPI #MongoDB #FullStack #BackendDevelopment #WebDevelopment

---

## SKILLS THIS PROJECT DEMONSTRATES

Technical:
  ✓ Full-stack development (frontend + backend + database)
  ✓ REST API design and implementation
  ✓ Database design (NoSQL, indexing strategy)
  ✓ Authentication & authorization (JWT, RBAC, token lifecycle)
  ✓ Geospatial algorithms (Haversine formula)
  ✓ Async programming (Python async/await, Motor)
  ✓ Timezone-aware date handling
  ✓ Browser APIs (Geolocation, localStorage, Fetch, Print)
  ✓ Mobile-responsive design
  ✓ Third-party API integration (Google Sheets, Google Maps)
  ✓ Cloud deployment and CI/CD

Soft / Professional:
  ✓ Real client/user requirements → working software
  ✓ Iterative development (built in phases, deployed live)
  ✓ Debugging production issues (timezone bug, index conflict, syntax errors)
  ✓ Writing maintainable, documented code
  ✓ Balancing scope vs. delivery (geo-fence in Phase 2, etc.)

