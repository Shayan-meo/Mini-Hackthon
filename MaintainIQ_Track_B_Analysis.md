# MaintainIQ — Track B Deep Analysis & Implementation Guide

## 1. Main problem kya solve ho rahi hai?

**MaintainIQ** physical assets—jaise projector, AC, computer, lab equipment, printer aur machinery—ki maintenance ko organised aur trackable banata hai.

Aksar organisations mein maintenance complaints:

- Registers mein likhi hoti hain
- WhatsApp, calls ya messages par aati hain
- Excel sheets mein scattered hoti hain
- Previous repairs ka clear record nahi hota
- Repeated faults, responsible technician, cost aur service due dates track nahi hotay

### MaintainIQ ka solution

Har asset ko **digital identity** di jati hai. Uska **unique asset code** aur **QR code** generate hota hai. QR scan karne se public asset page khulta hai, jahan se issue report kiya ja sakta hai. Phir issue reporting se maintenance resolution tak poora workflow database mein permanently record hota hai.

> QR code asal product nahi hai—woh sirf entry point hai. Real value issue workflow, evidence, accountability, maintenance history aur preventive tracking mein hai.

---

## 2. Track B ka target

Aapko **Supabase** ya **Firebase** ke saath ek persistent application banana hai. Product single-owner ya multi-user ho sakta hai, lekin authentication mandatory hai.

### Required end-to-end workflow

```mermaid
flowchart LR
    A[Admin logs in] --> B[Create Asset]
    B --> C[Unique Code + QR Generated]
    C --> D[Public Asset Page]
    D --> E[Reporter submits Issue]
    E --> F[Issue saved in database]
    F --> G[Technician adds notes / updates status]
    G --> H[Maintenance record saved]
    H --> I[Asset history timeline updated]
    I --> J[Issue resolved / asset operational]
```

Agar yeh complete end-to-end flow properly working hai, project strong hoga.

---

# 3. Mandatory requirements checklist

## 3.1 Authentication

- [ ] Supabase Auth **ya** Firebase Authentication use karo.
- [ ] Login aur signup screen honi chahiye.
- [ ] Internal dashboard protected hona chahiye.
- [ ] Public asset page QR scan karne par login ke baghair open ho sake.

> Track B mein Admin aur Technician roles strictly mandatory nahi hain, lekin basic role field ya technician selection add karna project ko stronger banayega.

---

## 3.2 Asset management

Admin dashboard se assets create, view, edit aur manage honay chahiye.

### Recommended asset fields

| Field | Example |
|---|---|
| Asset name | Classroom Projector 01 |
| Asset code | PRJ-CLS-001 |
| Category | Projector |
| Location | Block A, Room 203 |
| Condition | Good / Fair / Poor |
| Asset status | Operational / Issue Reported / Under Maintenance |
| Last service date | 2026-06-10 |
| Next service date | 2026-12-10 |
| Assigned technician | Ali Technician |
| Created by | Logged-in user |

### Important rules

- [ ] Asset code unique hona chahiye.
- [ ] Duplicate asset code reject hona chahiye.
- [ ] Asset name ya location edit hone ke baad bhi QR/public link break nahi hona chahiye.

---

## 3.3 Unique QR code aur public asset page

Har asset create karte waqt:

1. Database se permanent unique asset ID lo.
2. Asset code generate ya validate karo, example: `SMIT-PROJ-001`.
3. Public URL banao:

```text
https://your-app.vercel.app/asset/public/{asset-id}
```

4. Isi URL ka QR code generate karo.
5. QR scan karne par correct asset open hona chahiye.

### Public page par kya dikhana chahiye?

- Asset name
- Asset code
- Category
- Location
- Current condition
- Current status
- Last service date
- Next service date
- Safe recent activity
- **Report an Issue** button

### Public page par kya expose nahi karna?

- Private technician notes
- Internal costs
- Sensitive serial information
- Admin controls
- Private attachments
- Private user information

---

## 3.4 Issue reporting

Public asset page se user ko issue report karne ka option milna chahiye.

### Issue form fields

| Field | Required? |
|---|---|
| Asset | Auto-selected from public page |
| Title | Yes |
| Description | Yes |
| Category | Yes / optional with default |
| Priority | Yes |
| Reporter name | Recommended |
| Reporter contact/email | Optional |
| Evidence image | Optional |
| Issue number | Automatically generated |
| Issue status | Default: `Reported` |

### Example issue

> **Asset:** Classroom Projector 01  
> **Complaint:** “Projector display flickering hai aur HDMI kabhi detect nahi hota.”  
> **Priority:** High  
> **Status:** Reported

### Issue submit hote hi

- [ ] Issue database mein save ho.
- [ ] Asset status `Issue Reported` ho.
- [ ] Timeline mein activity create ho, example: `Issue #ISS-001 reported`.
- [ ] Date/time aur actor/reporter record ho.

---

## 3.5 Maintenance workflow

Issue dashboard mein list honi chahiye aur technician/admin issue ka status update kar sake.

### Recommended issue statuses

| Issue status | Meaning |
|---|---|
| Reported | New complaint submitted |
| Assigned | Technician ko assign hua |
| Inspection Started | Technician checking kar raha hai |
| Maintenance In Progress | Repair work chal rahi hai |
| Waiting for Parts | Part required hai |
| Resolved | Repair completed |
| Closed | Final closure |
| Reopened | Problem dobara aa gaya |

### Recommended asset statuses

- Operational
- Issue Reported
- Under Inspection
- Under Maintenance
- Out of Service
- Retired

### Technician/work note example

```text
Inspection: HDMI cable physically damaged found.
Action: Replaced damaged HDMI cable and tested display output.
Parts: HDMI Cable (1)
Cost: Rs. 850
Final condition: Operational
```

### Important validations

- [ ] Maintenance/work note ke baghair issue resolve na ho.
- [ ] Maintenance cost negative na ho.
- [ ] Next service date completion date se pehle na ho.
- [ ] Issue resolve hone par asset status `Operational` ho.
- [ ] Har important action timeline mein save ho.

---

## 3.6 Evidence upload

Evidence issue reporting ya maintenance process mein upload ho sakta hai:

- Faulty asset image
- Broken part image
- Before repair photo
- After repair photo
- Technician service proof

### Supabase

- Supabase Storage bucket use karo, example: `issue-evidence`
- Database mein file URL/path save karo.

### Firebase

- Firebase Storage use karo.
- Firestore document mein download URL aur metadata save karo.

Evidence URL ko `issues` ya `maintenance_records` ke saath associate karo.

---

## 3.7 Asset history / activity timeline

Asset detail page par permanent timeline honi chahiye.

### Timeline example

```text
11 Jul 2026, 10:00 AM — Asset created
11 Jul 2026, 10:05 AM — QR code generated
11 Jul 2026, 11:30 AM — Issue #ISS-001 reported
11 Jul 2026, 12:00 PM — Status changed to Inspection Started
11 Jul 2026, 01:00 PM — HDMI cable replacement recorded
11 Jul 2026, 01:15 PM — Issue resolved; asset marked Operational
```

History manually delete/edit nahi honi chahiye. System significant actions par automatic activity record create kare.

---

## 3.8 Search aur filters

Assets ya issues par functional search/filter mandatory hai.

### Assets filters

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

### Example

```text
Search: projector
Filter: Status = Under Maintenance
```

> Search/filter sirf UI buttons nahi honay chahiye; data actually filter hona chahiye.

---

## 3.9 Responsive deployed app

- [ ] Mobile par public QR asset page properly open ho.
- [ ] Desktop dashboard usable ho.
- [ ] Deployed URL ho, for example Vercel, Netlify ya Firebase Hosting.
- [ ] Live Supabase/Firebase database connected ho.
- [ ] QR laptop screen se scan karne par mobile par correct asset public page khole.

---

# 4. Suggested Supabase database design

Agar aap Supabase use karte ho to yeh clean schema follow karo:

```mermaid
erDiagram
    PROFILES ||--o{ ASSETS : creates
    PROFILES ||--o{ ISSUES : reports
    ASSETS ||--o{ ISSUES : has
    ISSUES ||--o{ MAINTENANCE_RECORDS : has
    ASSETS ||--o{ ASSET_ACTIVITY : has
    ISSUES ||--o{ ASSET_ACTIVITY : creates

    PROFILES {
      uuid id PK
      string full_name
      string role
      string email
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
      uuid created_by FK
    }

    ISSUES {
      uuid id PK
      string issue_number UK
      uuid asset_id FK
      string title
      string description
      string priority
      string category
      string status
      string reporter_name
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

### Minimum tables

1. `profiles`
2. `assets`
3. `issues`
4. `maintenance_records`
5. `asset_activity`

---

# 5. AI requirement — Track B

Track B ke liye **GenAI optional but encouraged** hai.

### Important AI rules

- API key frontend/client-side JavaScript mein expose nahi karni.
- Secure integration ke liye Supabase Edge Function, Firebase Cloud Function, trainer-provided endpoint use kar sakte ho.
- Safe mocked AI response acceptable hai.
- Agar secure AI API integration trainer ne cover nahi ki, to rule-based issue classifier acceptable hai.

### Safe practical AI feature: Issue Triage

Complaint input ke base par suggested fields show karo:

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
    "Inspect HDMI cable for visible damage",
    "Reconnect and test another HDMI cable",
    "Escalate to technician if flickering persists"
  ]
}
```

User ko final submit se pehle AI suggestions **edit** ya **reject** karne ka option do. AI final authority nahi honi chahiye.

---

# 6. Recommended screens

1. **Login / Sign up**
2. **Dashboard**
   - Total assets
   - Open issues
   - Critical issues
   - Assets under maintenance
3. **Assets list**
   - Search, filters aur Add Asset
4. **Create/Edit asset page**
5. **Asset detail page**
   - Asset information
   - QR code
   - Open public page
   - Related issues
   - Maintenance records
   - Activity timeline
6. **Public asset page**
   - Safe details aur Report Issue button
7. **Issue report form**
8. **Issues list**
9. **Issue detail / maintenance page**
   - Status update
   - Technician notes
   - Parts/cost
   - Evidence upload
   - Resolve button

---

# 7. 8-hour hackathon priority plan

| Time | Kaam |
|---|---|
| Hour 1 | Supabase/Firebase project, authentication aur database schema setup |
| Hour 2 | Asset CRUD aur unique asset code |
| Hour 3 | QR code aur public asset page |
| Hour 4 | Issue reporting aur database persistence |
| Hour 5 | Issue status update aur maintenance/work notes |
| Hour 6 | Activity timeline aur evidence upload |
| Hour 7 | Search/filter aur responsive UI |
| Hour 8 | Testing, deployment, demo data aur README |

> Pehle core workflow complete karo. Realtime, analytics, AI, fancy charts aur bulk labels baad mein add karo.

---

# 8. Final demo scenario

Aapke final demo mein yeh exact scenario chalna chahiye:

1. Admin login karta hai.
2. `Classroom Projector 01` asset create karta hai.
3. System `PRJ-001` code aur QR generate karta hai.
4. QR scan se public asset page open hota hai.
5. User complaint report karta hai: _“Display flickering hai aur HDMI detect nahi hota.”_
6. Issue dashboard mein `Reported` status ke saath nazar aata hai.
7. Technician issue open karke status update karta hai aur note add karta hai: HDMI cable damaged.
8. Technician part, cost, evidence aur completed work record karta hai.
9. Issue `Resolved` hota hai aur asset `Operational` ho jata hai.
10. Asset timeline par full history show hoti hai.

---

# 9. Final verdict

Aapke Track B project ka target yeh hona chahiye:

> **A responsive Supabase/Firebase maintenance management app where users securely manage assets, scan QR codes to view public asset information, report issues, upload evidence, record maintenance actions, update statuses, and preserve a permanent asset history.**

Agar yeh complete workflow polished aur properly working ho, to aap Track B ki requirements successfully follow kar rahe ho.
