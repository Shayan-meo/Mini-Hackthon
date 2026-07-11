# MaintainIQ — Software Requirements Specification (SRS)

**Track:** B — Supabase / Firebase Students  
**Product:** MaintainIQ — QR Maintenance & Asset History Platform  
**Version:** 1.0  
**Date:** 11 July 2026  

# 1. Project Overview (Ta'aruf)

## 1.1 Project Name

**MaintainIQ — QR Maintenance & Asset History Platform**

## 1.2 Description (Big Picture)

MaintainIQ ek web-based maintenance-management application hai jo physical assets—jaise projectors, computers, ACs, printers, laboratory equipment aur machinery—ko manage karne ke liye banayi ja rahi hai.

Har asset ka unique asset code aur QR code hoga. QR scan karne par user ko us asset ka safe public page milega. Wahan se woh issue report kar sakta hai. Admin ya technician issue ko check karega, status update karega, work/maintenance notes, used parts, cost aur evidence add karega. Har important activity asset ki permanent history timeline mein save hogi.

Is project ka main purpose paper registers, WhatsApp messages, calls aur scattered spreadsheets ki jagah aik centralised, searchable aur persistent maintenance system provide karna hai.

### Problem being solved

Organisations ko aksar yeh pata nahi hota:

- Kaunsa asset baar baar kharab ho raha hai?
- Kis ne issue report kiya aur kab?
- Pehle kya repair hui thi?
- Kis technician ne issue handle kiya?
- Kaun se parts replace hue aur kitna cost hua?
- Asset operational hai, maintenance mein hai ya retire ho chuka hai?
- Next service kab due hai?

MaintainIQ har issue, maintenance record aur activity event ko usi correct asset se connect karke yeh problem solve karta hai.

## 1.3 Target Audience

| User | Kaun hai? | Kya karega? |
|---|---|---|
| Administrator | School, office, hospital, lab ya organisation ka authorised staff | Assets create/manage karega, issues dekhega aur maintenance monitor karega |
| Technician | Repair aur inspection karne wala person | Issue status update karega, maintenance note, parts, cost aur evidence add karega |
| Reporter / Public User | QR scan karne wala student, staff member ya visitor | Safe asset details dekhega aur issue report karega |

> Track B mein basic single-owner app acceptable hai. Lekin Admin aur Technician roles implement karna stronger submission banayega.

---

# 2. Functional Requirements (Features ki List)

## 2.1 Core Features

| Feature | Requirement |
|---|---|
| Authentication | Signup, login aur logout using Supabase Auth ya Firebase Authentication |
| Protected dashboard | Internal dashboard sirf authenticated users ke liye |
| Asset management | Create, view, edit aur manage assets |
| Unique asset code | Har asset ka unique code; duplicate codes reject hon |
| QR code | Har new asset ke liye public URL ka QR code generate ho |
| Public asset page | QR scan se safe asset details open hon, login required na ho |
| Issue reporting | Public page se specific asset ke against issue report ho |
| Database persistence | Assets, issues, maintenance records aur history cloud database mein save hon |
| Issue workflow | Status change, technician assignment aur maintenance/work notes |
| Evidence upload | Issue ya maintenance ke saath image/file evidence upload ho |
| Activity timeline | Asset ki significant activities automatically history mein save hon |
| Search/filter | Assets aur issues functional search/filter ke saath milen |
| Responsive design | Mobile, tablet aur desktop par proper UI |
| Deployment | App public deployed URL par accessible ho |
| Optional AI triage | Complaint se suggested title/category/priority, user review ke saath |

## 2.2 User Stories / Flow

### Flow A: Admin creates an asset

1. Admin login karta hai.
2. Dashboard open hota hai.
3. Admin **Add Asset** button click karta hai.
4. Admin asset name, code, category, location, condition aur service dates fill karta hai.
5. Admin **Save Asset** click karta hai.
6. System duplicate asset code check karta hai.
7. Agar code unique ho to asset database mein save hota hai.
8. System asset ka permanent public URL aur QR code generate karta hai.
9. Asset detail page par QR code, asset information aur public-page link show hota hai.

### Flow B: Public user reports an issue

1. User asset ka QR code scan karta hai.
2. System public asset page open karta hai.
3. User safe asset details dekhta hai.
4. User **Report Issue** button click karta hai.
5. User title, description, category, priority, name aur optional image evidence enter karta hai.
6. User **Submit Issue** click karta hai.
7. System unique issue number generate karta hai.
8. Issue correct asset ke saath database mein save hota hai.
9. Asset status `Issue Reported` ho jata hai.
10. Asset timeline mein `Issue reported` activity create hoti hai.

### Flow C: Technician resolves an issue

1. Technician login karta hai aur Issues page open karta hai.
2. Technician issue select karta hai.
3. Technician issue status `Inspection Started` ya `Maintenance In Progress` karta hai.
4. Technician inspection findings aur work notes add karta hai.
5. Technician parts used, cost aur optional repair evidence upload karta hai.
6. Technician **Resolve Issue** click karta hai.
7. System check karta hai ke maintenance/work note available hai.
8. Issue status `Resolved` ho jata hai.
9. Asset status `Operational` ho jata hai, unless another valid final status select kiya gaya ho.
10. Activity timeline mein maintenance aur resolution events save hotay hain.

## 2.3 Core Data Fields

### Asset fields

| Field | Type | Required | Example |
|---|---|---:|---|
| Asset ID | UUID / document ID | Yes | Generated by database |
| Asset code | Text | Yes | `PRJ-CLS-001` |
| Name | Text | Yes | Classroom Projector 01 |
| Category | Text/select | Yes | Projector |
| Location | Text | Yes | Block A, Room 203 |
| Condition | Select | Yes | Good / Fair / Poor |
| Status | Select | Yes | Operational |
| Last service date | Date | No | 2026-06-10 |
| Next service date | Date | No | 2026-12-10 |
| Assigned technician | User reference/text | No | Ali Technician |

### Issue fields

| Field | Type | Required | Default / Example |
|---|---|---:|---|
| Issue ID | UUID / document ID | Yes | Generated by database |
| Issue number | Text | Yes | `ISS-0001` |
| Asset ID | Foreign key/reference | Yes | Current public asset |
| Title | Text | Yes | Projector flickering issue |
| Description | Long text | Yes | HDMI sometimes not detected |
| Category | Select/text | Yes | Display / Connectivity |
| Priority | Select | Yes | Low / Medium / High / Critical |
| Reporter name | Text | Recommended | Zubair |
| Reporter contact | Text | No | Email or phone |
| Status | Select | Yes | `Reported` |
| Evidence URL | Text | No | Storage file URL |

---

# 3. Non-Functional Requirements (Performance & Security)

## 3.1 Security

- Passwords ko app database, LocalStorage ya SessionStorage mein manually/direct save nahi kiya jayega.
- Authentication Supabase Auth ya Firebase Authentication handle karega.
- Auth provider passwords ko secure hashing ke saath manage karega.
- Logged-out users internal dashboard aur private management pages access nahi kar sakenge.
- Public asset page par private technician notes, internal cost, confidential serial data, admin controls, private files ya user personal details expose nahi honge.
- Supabase use karne ki surat mein Row Level Security (RLS) policies configure ki jayengi.
- Firebase use karne ki surat mein Firestore Security Rules aur Storage Rules configure ki jayengi.
- API secret keys frontend code mein nahi rakhi jayengi.
- AI integration use hone par API key sirf secure server-side function, Supabase Edge Function, Firebase Cloud Function ya trainer-provided endpoint mein use hogi.

## 3.2 Performance

- Normal internet par primary dashboard/list pages approximately 2–3 seconds ke andar load honay chahiye.
- Search/filter ka response small-to-medium data set par approximately 1 second ke andar hona chahiye.
- QR generation asset save hone ke baad immediate ya near-immediate honi chahiye.
- Images upload hote waqt loading/progress state dikhni chahiye.
- Failed request par user ko clear retry/error message milna chahiye.

## 3.3 Compatibility

Application modern web browsers par kaam kare:

- Google Chrome (latest version)
- Microsoft Edge (latest version)
- Mozilla Firefox (latest version)
- Safari (latest version, where available)

Application Windows, macOS, Linux, Android aur iOS ke modern browsers par usable honi chahiye. Public asset page specially mobile-friendly honi chahiye, kyun ke QR scan mostly mobile phone se hoga.

## 3.4 Usability and Reliability

- Interface mobile, tablet aur desktop screens par responsive ho.
- Critical issues visually distinguishable hon—example: red badge.
- Form validation clear aur understandable ho.
- Loading, empty, error aur not-found states available hon.
- Data refresh ke baad bhi database mein persist rahe.

---

# 4. Tech Stack & Dependencies (Technology)

## 4.1 Recommended Stack: Supabase Version

| Layer | Technology |
|---|---|
| Frontend languages | HTML, CSS, JavaScript |
| Frontend framework | React + Vite (recommended) |
| Styling | Tailwind CSS ya plain CSS |
| Authentication | Supabase Auth |
| Database | Supabase PostgreSQL |
| File storage | Supabase Storage |
| Backend logic | Supabase client SDK; optional Supabase Edge Function |
| QR generation | `qrcode` JavaScript library |
| Routing | React Router DOM |
| Deployment | Vercel / Netlify |

## 4.2 Alternative Stack: Firebase Version

| Layer | Technology |
|---|---|
| Frontend languages | HTML, CSS, JavaScript |
| Frontend framework | React + Vite (recommended) |
| Styling | Tailwind CSS ya plain CSS |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File storage | Firebase Storage |
| Backend logic | Firebase SDK; optional Cloud Functions |
| QR generation | `qrcode` JavaScript library |
| Routing | React Router DOM |
| Deployment | Firebase Hosting / Vercel / Netlify |

## 4.3 Required Dependencies

```text
react
react-dom
react-router-dom
@supabase/supabase-js      # Supabase option
# OR
firebase                   # Firebase option
qrcode
```

Optional dependencies:

```text
lucide-react               # UI icons
react-hot-toast            # Toast messages
chart.js                   # Simple analytics, only if needed
```

> Ek hi backend-as-a-service select karo: **Supabase** ya **Firebase**. Dono ko ek saath use karna core project ke liye zaroori nahi hai.

---

# 5. File & Folder Structure

Recommended React + Vite + Supabase project structure:

```text
maintainiq/
├── public/
│   └── logo.svg
├── src/
│   ├── components/
│   │   ├── AssetForm.jsx
│   │   ├── AssetCard.jsx
│   │   ├── IssueForm.jsx
│   │   ├── IssueStatusBadge.jsx
│   │   ├── QRCodePanel.jsx
│   │   ├── MaintenanceForm.jsx
│   │   ├── ActivityTimeline.jsx
│   │   ├── SearchFilters.jsx
│   │   └── ProtectedRoute.jsx
│   ├── pages/
│   │   ├── LoginPage.jsx
│   │   ├── SignupPage.jsx
│   │   ├── DashboardPage.jsx
│   │   ├── AssetsPage.jsx
│   │   ├── AssetDetailsPage.jsx
│   │   ├── PublicAssetPage.jsx
│   │   ├── ReportIssuePage.jsx
│   │   ├── IssuesPage.jsx
│   │   ├── IssueDetailsPage.jsx
│   │   └── NotFoundPage.jsx
│   ├── services/
│   │   ├── supabaseClient.js
│   │   ├── authService.js
│   │   ├── assetService.js
│   │   ├── issueService.js
│   │   ├── maintenanceService.js
│   │   ├── activityService.js
│   │   ├── storageService.js
│   │   └── qrService.js
│   ├── utils/
│   │   ├── generateAssetCode.js
│   │   ├── generateIssueNumber.js
│   │   ├── validations.js
│   │   └── statusTransitions.js
│   ├── styles/
│   │   └── index.css
│   ├── App.jsx
│   └── main.jsx
├── .env
├── package.json
└── README.md
```

### Important folder responsibilities

| Folder | Purpose |
|---|---|
| `components` | Reusable UI components |
| `pages` | Full application screens/routes |
| `services` | Supabase/Firebase database, auth, storage operations |
| `utils` | Validation, ID generation, helpers and business logic |
| `.env` | Public client configuration only; never secret server keys |

---

# 6. Data Models / Schema (Data ka Dhancha)

## 6.1 Database tables / collections

Minimum required tables/collections:

1. `profiles`
2. `assets`
3. `issues`
4. `maintenance_records`
5. `asset_activity`

## 6.2 Entity relationship overview

```mermaid
erDiagram
    PROFILES ||--o{ ASSETS : creates
    PROFILES ||--o{ ISSUES : reports
    PROFILES ||--o{ ISSUES : assigned_to
    ASSETS ||--o{ ISSUES : has
    ISSUES ||--o{ MAINTENANCE_RECORDS : has
    ASSETS ||--o{ ASSET_ACTIVITY : has
    ISSUES ||--o{ ASSET_ACTIVITY : relates_to
```

## 6.3 Example data objects

### Profile

```json
{
  "id": "auth-user-uuid",
  "full_name": "Zubair Pathan",
  "email": "zubairpathan2007@gmail.com",
  "role": "admin",
  "created_at": "2026-07-11T10:00:00Z"
}
```

### Asset

```json
{
  "id": "asset-uuid-001",
  "asset_code": "PRJ-CLS-001",
  "name": "Classroom Projector 01",
  "category": "Projector",
  "location": "Block A, Room 203",
  "condition": "Fair",
  "status": "Operational",
  "last_service_date": "2026-06-10",
  "next_service_date": "2026-12-10",
  "assigned_technician_id": "technician-user-uuid",
  "created_by": "admin-user-uuid",
  "created_at": "2026-07-11T10:10:00Z"
}
```

### Issue

```json
{
  "id": "issue-uuid-001",
  "issue_number": "ISS-0001",
  "asset_id": "asset-uuid-001",
  "title": "Projector display flickering and HDMI issue",
  "description": "Projector display flickers and HDMI is sometimes not detected.",
  "category": "Display / Connectivity",
  "priority": "High",
  "status": "Reported",
  "reporter_name": "Public User",
  "reporter_contact": "user@example.com",
  "evidence_url": "https://storage.example.com/evidence/projector.jpg",
  "assigned_to": null,
  "created_at": "2026-07-11T11:30:00Z"
}
```

### Maintenance record

```json
{
  "id": "maintenance-uuid-001",
  "issue_id": "issue-uuid-001",
  "inspection_findings": "HDMI cable was physically damaged.",
  "work_notes": "Replaced damaged HDMI cable and tested display output.",
  "parts_used": [
    {
      "name": "HDMI Cable",
      "quantity": 1,
      "cost": 850
    }
  ],
  "cost": 850,
  "evidence_url": "https://storage.example.com/evidence/repaired-projector.jpg",
  "completed_at": "2026-07-11",
  "final_condition": "Operational",
  "created_by": "technician-user-uuid",
  "created_at": "2026-07-11T13:15:00Z"
}
```

### Asset activity

```json
{
  "id": "activity-uuid-001",
  "asset_id": "asset-uuid-001",
  "issue_id": "issue-uuid-001",
  "action": "Issue ISS-0001 reported",
  "actor_name": "Public User",
  "created_at": "2026-07-11T11:30:00Z"
}
```

## 6.4 Status rules

### Issue statuses

```text
Reported → Assigned → Inspection Started → Maintenance In Progress → Resolved → Closed
                                      ↘ Waiting for Parts
Resolved / Closed → Reopened
```

### Asset status mapping

| Event | Asset status |
|---|---|
| New issue submitted | Issue Reported |
| Technician starts inspection | Under Inspection |
| Repair work starts | Under Maintenance |
| Repair successfully completed | Operational |
| Critical safety problem found | Out of Service |
| Asset permanently removed | Retired |

---

# 7. Error Handling (Galtiyon ko Rokna)

## 7.1 Authentication errors

| Situation | Message / Behaviour |
|---|---|
| Wrong email or password | `Email ya password ghalat hai. Dobara try karein.` |
| Empty email/password | `Email aur password required hain.` |
| Invalid email format | `Valid email address enter karein.` |
| Account already exists | `Is email ke saath account already maujood hai. Login karein.` |
| Session expired | `Aapka session expire ho gaya hai. Dobara login karein.` |
| Unauthorised route access | User ko login page par redirect karein |

## 7.2 Asset validation errors

| Situation | Message / Behaviour |
|---|---|
| Empty asset name | `Asset name required hai.` |
| Empty asset code | `Asset code required hai.` |
| Duplicate asset code | `Yeh asset code already use ho raha hai. Different code enter karein.` |
| Invalid next service date | `Next service date, last service date se pehle nahi ho sakti.` |
| Asset not found | Clear `Asset not found` page show karein |

## 7.3 Issue and maintenance errors

| Situation | Message / Behaviour |
|---|---|
| Empty issue title/description | `Issue title aur description required hain.` |
| No priority selected | `Priority select karein.` |
| Invalid issue ID / asset ID | `Requested issue ya asset nahi mila.` |
| Resolve without work note | `Issue resolve karne se pehle maintenance/work note add karein.` |
| Negative cost | `Maintenance cost negative nahi ho sakta.` |
| Upload failure | `Evidence upload nahi ho saka. Internet check karke retry karein.` |
| Invalid status transition | `Is issue ko current status se selected status mein move nahi kiya ja sakta.` |

## 7.4 Network, database and storage errors

| Situation | App behaviour |
|---|---|
| Internet unavailable | `Internet connection check karein aur phir retry karein.` message aur Retry button show ho |
| Database request fails | User data lose kiye baghair clear error toast/message show ho |
| Storage upload fails | Form data retain ho aur upload retry ka option ho |
| Loading state | Button disabled ho aur `Saving...`, `Uploading...` ya loader show ho |
| Empty list | Useful empty state show ho, example: `Abhi koi issue report nahi hua.` |

---

# 8. Implementation Plan (Phase-by-Phase Timeline)

## Phase 1: Planning and Setup

- Supabase **ya** Firebase select karo.
- React + Vite project create karo.
- Git repository initialise karo.
- Environment variables setup karo.
- Database tables/collections aur storage bucket plan karo.
- Basic responsive layout aur routes create karo.

**Deliverable:** Project run ho raha ho aur backend service connected ho.

## Phase 2: Authentication

- Signup page build karo.
- Login page build karo.
- Logout add karo.
- Protected dashboard route banao.
- User profile/role record create karo.

**Deliverable:** User account bana, login aur protected dashboard access kar sake.

## Phase 3: Asset Management

- Assets list page banao.
- Create asset form banao.
- Duplicate asset code validation implement karo.
- Asset detail aur edit page banao.
- Asset data cloud database mein persist karo.

**Deliverable:** Admin assets create, view aur edit kar sake.

## Phase 4: QR Code and Public Asset Page

- Stable public asset route banao.
- QR code generate karo.
- QR code asset detail page par show karo.
- Mobile-friendly public asset page banao.
- Invalid public URL ke liye not-found state add karo.

**Deliverable:** QR scan correct public asset page open kare.

## Phase 5: Issue Reporting

- Public report-issue form banao.
- Unique issue number generate karo.
- Issue ko correct asset ke saath save karo.
- Asset status `Issue Reported` update karo.
- Activity record automatically create karo.

**Deliverable:** Public user issue report kar sake aur issue dashboard mein show ho.

## Phase 6: Maintenance Workflow and Evidence

- Issues list aur filters banao.
- Issue details page banao.
- Status-update functionality add karo.
- Technician work notes, parts aur cost form banao.
- Evidence upload implement karo.
- Resolution validation add karo.

**Deliverable:** Technician issue ko inspect, maintain aur resolve kar sake.

## Phase 7: Asset History and Search

- Automatic activity events implement karo.
- Asset activity timeline display karo.
- Asset search and filters add karo.
- Issue search and filters add karo.

**Deliverable:** User asset/issue find kar sake aur full history dekh sake.

## Phase 8: Testing, Deployment and Demo Preparation

- Mobile, tablet aur desktop responsiveness test karo.
- Authentication, QR, issue reporting, maintenance aur timeline full workflow test karo.
- Error states test karo.
- App Vercel, Netlify ya Firebase Hosting par deploy karo.
- Demo data create karo.
- README mein setup, features, demo credentials aur deployed URL add karo.

**Deliverable:** Fully deployed, tested aur demo-ready application.

---

# Definition of Done

Project complete tab samjha jayega jab:

- [ ] Authentication works.
- [ ] Assets create aur manage hotay hain.
- [ ] Duplicate asset codes reject hotay hain.
- [ ] Har asset ka working QR code aur stable public link ho.
- [ ] Public asset page sirf safe information show kare.
- [ ] User correct asset ke against issue report kar sake.
- [ ] Assets, issues aur maintenance records database mein persist hon.
- [ ] Status update aur technician/work notes work karein.
- [ ] Evidence upload ya justified alternative implemented ho.
- [ ] Asset history automatic aur visible ho.
- [ ] Search/filter functional hon.
- [ ] App responsive aur deployed ho.
- [ ] Full asset → issue → maintenance → history workflow demo mein successfully chale.

---

# 9. Detailed Functional Requirements Reference

## FR-01: Authentication

1. The system shall provide user signup and login using **Supabase Auth** or **Firebase Authentication**.
2. The system shall restrict internal pages to authenticated users.
3. The system shall allow users to sign out.
4. The public asset page shall be accessible without internal login.

### Acceptance criteria

- A new user can create an account.
- A logged-out user cannot open the dashboard directly.
- A public QR link opens without requiring login.

---

## FR-02: Asset Management

1. The system shall allow an authenticated user to create an asset.
2. The system shall allow an authenticated user to view an asset list.
3. The system shall allow an authorised user to edit asset details.
4. The system shall show an asset detail page.
5. The system shall persist asset data in Supabase/Firebase.

### Asset fields

| Field | Type | Required | Example |
|---|---|---:|---|
| Asset ID | UUID / document ID | Yes | Generated by database |
| Asset code | Text | Yes | `PRJ-CLS-001` |
| Name | Text | Yes | Classroom Projector 01 |
| Category | Text/select | Yes | Projector |
| Location | Text | Yes | Block A, Room 203 |
| Condition | Select | Yes | Good / Fair / Poor |
| Status | Select | Yes | Operational |
| Last service date | Date | No | 2026-06-10 |
| Next service date | Date | No | 2026-12-10 |
| Assigned technician | User reference/text | No | Ali Technician |
| Created at | Timestamp | Yes | Generated automatically |
| Created by | User ID | Yes | Authenticated user ID |

### Business rules

- Asset code must be unique.
- The system must reject a duplicate asset code.
- Editing an asset’s name or location must not change its public URL or QR mapping.
- Retired assets must remain readable but clearly show `Retired` status.

---

## FR-03: QR Code and Public Asset Access

1. The system shall automatically generate a QR code for each new asset.
2. The QR code shall encode only a safe, public URL linked to the specific asset.
3. Each QR code shall map to exactly one asset.
4. The system shall display the QR code on the asset detail page.
5. The system shall provide an **Open Public Asset Page** action.
6. Invalid asset identifiers shall display a proper not-found page.

### Public URL format

```text
https://your-domain.com/public/assets/{asset-id}
```

### Public page information

The public asset page shall show only safe information:

- Asset name
- Asset code
- Category
- Location
- Condition
- Current status
- Last service date
- Next service date
- Safe recent activity
- Report Issue action

### Restricted public information

The public page must not display:

- Private technician notes
- Internal costs
- Confidential serial numbers
- Administrative controls
- Private attachments
- Personal details of users

---

## FR-04: Issue Reporting

1. The system shall allow a reporter to submit an issue from a public asset page.
2. Every reported issue shall be linked to exactly one asset.
3. The system shall generate a unique issue number.
4. The system shall save the issue in the database.
5. When an issue is submitted, the asset status shall become `Issue Reported`.
6. When an issue is submitted, the system shall create an activity-history event.

### Issue fields

| Field | Type | Required | Default / Example |
|---|---|---:|---|
| Issue ID | UUID / document ID | Yes | Generated by database |
| Issue number | Text | Yes | `ISS-0001` |
| Asset ID | Foreign key/reference | Yes | Current public asset |
| Title | Text | Yes | Projector flickering issue |
| Description | Long text | Yes | HDMI sometimes not detected |
| Category | Select/text | Yes | Display / Connectivity |
| Priority | Select | Yes | Low / Medium / High / Critical |
| Reporter name | Text | Recommended | Zubair |
| Reporter contact | Text | No | Email or phone |
| Status | Select | Yes | `Reported` |
| Evidence URL | Text | No | Storage file URL |
| Assigned technician | User reference | No | Technician ID |
| Created at | Timestamp | Yes | Generated automatically |

---

## FR-05: Issue and Maintenance Workflow

1. The system shall allow an internal user to view reported issues.
2. The system shall allow issue status updates.
3. The system shall allow a technician/work note to be added.
4. The system shall allow maintenance records to be saved.
5. The system shall update the related asset status according to maintenance progress.
6. The system shall create an activity event for meaningful actions.

### Recommended issue statuses

| Status | Description |
|---|---|
| Reported | A new issue has been submitted |
| Assigned | Issue has been assigned to a technician |
| Inspection Started | Technician has started inspection |
| Maintenance In Progress | Repair work is ongoing |
| Waiting for Parts | A part is needed before repair can continue |
| Resolved | Repair has been completed |
| Closed | Final issue closure |
| Reopened | A resolved/closed problem has returned |

### Recommended asset statuses

| Asset status | Trigger |
|---|---|
| Operational | Asset is available and working |
| Issue Reported | A new issue is submitted |
| Under Inspection | Technician begins inspection |
| Under Maintenance | Repair work begins |
| Out of Service | Critical/safety problem identified |
| Retired | Asset permanently removed from service |

### Workflow rules

- An issue should not be resolved without a maintenance/work note.
- Maintenance cost cannot be negative.
- Next service date cannot be earlier than maintenance completion date.
- A resolved issue can be reopened.
- A closed issue cannot be edited until it is reopened.
- Critical issues must be visually distinct.
- On successful resolution, the related asset status should change to `Operational`, unless the technician selects another valid status.

---

## FR-06: Maintenance Records

1. The system shall allow an authenticated user to create a maintenance record for an issue.
2. Each maintenance record shall be linked to an issue and its asset.
3. The system shall persist maintenance records in the database.

### Maintenance record fields

| Field | Type | Required |
|---|---|---:|
| Maintenance record ID | UUID / document ID | Yes |
| Issue ID | Foreign key/reference | Yes |
| Inspection findings | Long text | Recommended |
| Work notes | Long text | Yes for resolution |
| Parts used | Text / list | No |
| Cost | Number | No |
| Evidence URL | Text | No |
| Completion date | Date | No |
| Final condition | Select/text | No |
| Created by | User ID | Yes |
| Created at | Timestamp | Yes |

---

## FR-07: Evidence Upload

1. The system shall allow optional image/file evidence upload during issue reporting or maintenance.
2. The system shall use Supabase Storage or Firebase Storage where available.
3. The system shall save evidence metadata or URL with the related issue or maintenance record.
4. The system shall display evidence only to authorised internal users if the file is private.

### Example evidence

- Faulty asset photo
- Damaged cable or broken part photo
- Before-repair photo
- After-repair photo
- Service proof

---

## FR-08: Asset History / Activity Timeline

1. The system shall automatically create activity entries for significant actions.
2. The asset detail page shall display an activity timeline.
3. Each timeline entry shall include date/time, actor, action and related issue where applicable.
4. History records should not be casually editable or deleted through the normal user interface.

### Activity events

- Asset created
- Asset updated
- QR code generated
- Issue reported
- Issue assigned
- Issue status changed
- Inspection started
- Maintenance note added
- Evidence uploaded
- Part/cost recorded
- Issue resolved
- Issue reopened
- Asset retired

### Timeline example

```text
11 Jul 2026, 10:00 AM — Asset created
11 Jul 2026, 10:05 AM — QR code generated
11 Jul 2026, 11:30 AM — Issue #ISS-0001 reported
11 Jul 2026, 12:00 PM — Status changed to Inspection Started
11 Jul 2026, 01:00 PM — HDMI cable replacement recorded
11 Jul 2026, 01:15 PM — Issue resolved; asset marked Operational
```

---

## FR-09: Search and Filtering

1. The system shall allow users to search assets.
2. The system shall allow users to filter assets.
3. The system shall allow users to search and filter issues.

### Asset filters

- Status
- Category
- Location
- Condition
- Assigned technician

### Issue filters

- Status
- Priority
- Category
- Asset
- Technician
- Date

---

## FR-10: Dashboard

The internal dashboard shall show useful operational summaries, such as:

- Total assets
- Operational assets
- Assets under maintenance
- Open issues
- Critical issues
- Recently reported issues
- Recently serviced assets

> Decorative charts are not required. The dashboard must provide actionable maintenance information.

---

## FR-11: Optional AI Issue Triage

GenAI is optional for Track B but encouraged.

1. The system may convert a natural-language complaint into structured issue suggestions.
2. The user must be able to review, edit or reject suggestions before saving.
3. AI output must be treated as advisory only.
4. API keys must never be exposed in client-side code.
5. A Supabase Edge Function, Firebase Cloud Function, trainer-provided endpoint or safe mocked response may be used.
6. If secure AI integration has not been taught, a rule-based classifier is acceptable.

### Suggested AI output

```json
{
  "title": "Projector display flickering and HDMI connection issue",
  "category": "Display / Connectivity",
  "priority": "High",
  "possibleCauses": [
    "Damaged HDMI cable",
    "Loose cable connection",
    "Projector input port issue"
  ],
  "initialChecks": [
    "Inspect the HDMI cable for visible damage",
    "Reconnect and test another HDMI cable",
    "Escalate to a technician if flickering continues"
  ]
}
```

---

## 7. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | The application shall be responsive on mobile, tablet and desktop screens. |
| NFR-02 | The public asset page shall be mobile-friendly because users may open it through a phone QR scan. |
| NFR-03 | Data shall persist after page refresh and across sessions through Supabase/Firebase. |
| NFR-04 | The system shall show validation messages for invalid data and failed actions. |
| NFR-05 | The application shall be deployed and accessible through a public URL. |
| NFR-06 | Private internal data shall not be exposed on public asset pages. |
| NFR-07 | The system shall provide loading, empty, error and not-found states. |
| NFR-08 | The user interface shall make critical priority issues visually distinguishable. |

---

## 8. Data Model

```mermaid
erDiagram
    PROFILES ||--o{ ASSETS : creates
    PROFILES ||--o{ ISSUES : reports
    PROFILES ||--o{ ISSUES : assigned_to
    ASSETS ||--o{ ISSUES : has
    ISSUES ||--o{ MAINTENANCE_RECORDS : has
    ASSETS ||--o{ ASSET_ACTIVITY : has
    ISSUES ||--o{ ASSET_ACTIVITY : relates_to

    PROFILES {
      uuid id PK
      string full_name
      string email
      string role
      timestamp created_at
    }

    ASSETS {
      uuid id PK
      string asset_code UK
      string name
      string category
      string location
      string condition
      string status
      date last_service_date
      date next_service_date
      uuid assigned_technician_id FK
      uuid created_by FK
      timestamp created_at
    }

    ISSUES {
      uuid id PK
      string issue_number UK
      uuid asset_id FK
      string title
      string description
      string category
      string priority
      string status
      string reporter_name
      string reporter_contact
      string evidence_url
      uuid assigned_to FK
      timestamp created_at
    }

    MAINTENANCE_RECORDS {
      uuid id PK
      uuid issue_id FK
      string inspection_findings
      string work_notes
      string parts_used
      number cost
      string evidence_url
      date completed_at
      string final_condition
      uuid created_by FK
      timestamp created_at
    }

    ASSET_ACTIVITY {
      uuid id PK
      uuid asset_id FK
      uuid issue_id FK
      string action
      string actor_name
      timestamp created_at
    }
```

### Minimum database collections/tables

1. `profiles`
2. `assets`
3. `issues`
4. `maintenance_records`
5. `asset_activity`

---

## 9. Required Screens

| Screen | Purpose |
|---|---|
| Login / Signup | Authenticated access to internal functions |
| Dashboard | Maintenance summary and quick actions |
| Assets list | Asset listing with search, filters and add action |
| Create/Edit Asset | Create or update asset information |
| Asset Detail | Asset information, QR code, issues, history and maintenance records |
| Public Asset Page | Safe public asset details and issue-report action |
| Report Issue | Submit a complaint against the selected asset |
| Issues List | Search, filter and manage reported issues |
| Issue Detail / Maintenance | Status update, notes, evidence, parts, cost and resolution |

---

## 10. Final Demonstration Scenario

The final product should demonstrate this workflow:

1. Administrator logs in.
2. Administrator creates **Classroom Projector 01**.
3. System generates unique code `PRJ-001` and a QR code.
4. QR code is scanned and opens the correct public asset page.
5. Public user submits: _“The projector display is flickering and sometimes does not detect HDMI.”_
6. Issue appears in the internal dashboard with status `Reported`.
7. Technician begins inspection and records: _“HDMI cable is damaged.”_
8. Technician adds a maintenance record, replacement part, cost and optional evidence.
9. Technician resolves the issue.
10. Asset status returns to `Operational`.
11. Full activity history is visible on the asset detail page.

---

## 11. Recommended Build Priority

| Priority | Feature |
|---:|---|
| 1 | Authentication and database setup |
| 2 | Asset CRUD with unique asset code |
| 3 | QR generation and public asset page |
| 4 | Issue reporting and database persistence |
| 5 | Issue status changes and maintenance notes |
| 6 | Asset history timeline |
| 7 | Evidence upload |
| 8 | Search, filters and responsive UI |
| 9 | Deployment, testing and demo data |
| 10 | Optional AI, realtime, analytics and notifications |

---

## 12. Definition of Done

The Track B project is complete when:

- [ ] Authentication works.
- [ ] Assets can be created and managed.
- [ ] Duplicate asset codes are rejected.
- [ ] Every asset has a working QR code and stable public link.
- [ ] Public asset pages show safe information only.
- [ ] A user can report an issue against the correct asset.
- [ ] Assets, issues and maintenance records persist in the database.
- [ ] Issue status can be updated and technician/work notes can be recorded.
- [ ] Evidence can be uploaded or a justified alternative is implemented.
- [ ] Activity history is generated and displayed.
- [ ] Search or filters work.
- [ ] The application is responsive and deployed.
- [ ] The full asset-to-issue-to-maintenance-to-history workflow works during the demo.
