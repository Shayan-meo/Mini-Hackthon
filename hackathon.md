MaintainIQ ko hackathon mein top-tier aur production-ready banane ke liye, hum pure project ko 6 structured phases mein divide karenge. Isme database design se lekar deployment tak ka har ek chota aur bada point shamil hai taake aapse koi bhi requirement miss na ho.

Phase 1: Database Schema Design (The Foundation)
Sab se pehle aapka data model solid hona chahiye. Aapko database mein darj-zail tables/collections design karni hain:

Users Table:

Fields: id, name, email, password_hash, role (Admin / Technician).

Assets Table:

Fields: id, asset_code (Unique), name, category, location, current_condition, current_status (Operational, Issue Reported, etc.), last_service_date, next_service_date, public_uuid (Ek unique string jo public URL mein use hogi taake internal ID expose na ho).

Issues Table:

Fields: id, issue_number (Unique generated e.g., #ISS-1024), asset_id (Foreign Key), title, description, priority (Low, Medium, High, Critical), category, status (Reported, Assigned, etc.), reporter_info (Name/Contact), evidence_url (Cloudinary link), assigned_technician_id (Foreign Key, Nullable).

Maintenance Records Table:

Fields: id, issue_id, inspection_findings, work_performed, parts_replaced, cost (Cannot be negative), time_spent, completion_date, final_condition.

Asset History Table:

Fields: id, asset_id, date, actor (System / User Name), action (e.g., "Issue Created", "Status Changed to Under Maintenance"), related_issue_id (Nullable). Yeh table casually edit ya delete nahi honi chahiye.

Phase 2: Backend Architecture & Business Rules (The Brain)
Backend banate waqt aapko Controllers aur Services ko modular rakhna hai aur strict logic lagana hai:

1. Authentication & Security (RBAC)
JWT token-based auth implement karein.

Backend Authorization Control: Frontend par button hide karna kafi nahi hai. Backend API routes par check lagayein ke agar user Technician hai to woh kisi dusre ka issue update na kar sake, aur assets delete/create sirf Admin kar sake.

2. Asset Management & QR Code Utility
Asset Registration: Jaisay hi naya asset register ho, backend par ek automatic QR Code generator utility run ho (e.g., using qrcode library).

QR code ke andar aapka Public Asset URL encode hoga (e.g., [https://maintainiq.vercel.app/public/asset/](https://maintainiq.vercel.app/public/asset/)<public_uuid>).

QR ko backend se download karne aur copy karne ke endpoints banayein.

3. Business Logic Implementation (Strict Rules)
Validation: DTOs ya schemas ke zariye duplicate asset codes ko direct reject karein.

Status Transitions Checking: Code mein check lagayein ke agar status Closed hai to jab tak Reopened na ho, edit na kiya ja sakay.

Date Check: Logic likhein ke next_service_date hamesha >= maintenance_completion_date ho.

History Logger Interceptor: Ek global interceptor ya middleware likhein jo har ahamm action (create issue, change status, add maintenance note) par automatically Asset History Table mein entry insert kare.

Phase 3: GenAI Integration (AI Issue Triage)
Yeh aapka key highlight feature hai. Isko chatbot ki tarah nahi, balki ek API utility ki tarah treat karna hai:

Secure API Handling: OpenAI ya Google Gemini ki API key ko backend ke .env file mein rakhein. Frontend par kabhi expose na karein.

Prompt Engineering: Jab user public page par rough complaint likhe (e.g., "AC paani phek raha hai aur awaz bht hai"), to backend ek prompt taiyar kare:

Prompt Context: Asset Type, Model, Location, Recent History + User Complaint.

Instruction: "Return a clean structured JSON only matching this schema..."

Structured JSON Output: Model se direct structured JSON output lein (using Structured Outputs feature or JSON Mode).

Safety Guardrails: Prompt mein strictly likhein ke agar issue critical ya hazardous (electrical/fire) hai to physical checks ke bajaye foran professional technician bulane ki instruction Safe Initial Checks mein dale.

Error Handling: Agar AI service down ho ya timeout ho jaye, to backend crash na ho balki ek default empty schema return kare aur frontend par notification dikhaye (Graceful degradation).

Phase 4: Frontend Development & UI/UX (The Face)
Frontend par screens ko bht clean aur usable banana hai:

1. Admin & Technician Protected Dashboard
Dashboard: Decorative charts ke bajaye useful summary cards lagayein (e.g., Total Assets Out of Service, Critical Issues Pending, Overdue Services).

Search & Filters: Assets aur issues ki screens par real-time search field aur dropdown filters (by location, category, priority, status) dein.

Workflow UI: Technician ke paas status transition ka saaf-suthra dropdown ho, lekin backend validation rules ke mutabiq.

2. Public Asset Access & Issue Reporting Page (No Login Required)
Mobile-First Design: Yeh page har size ke mobile par flawless chalna chahiye kyunki yeh QR scan se khulega.

Public Asset Page: Sirf safe fields dikhayein (Name, Code, Status, Location, Recent Public Activity). Private notes, cost, aur technician info yahan hidden honi chahiye.

AI Human-in-the-loop UI: Jab user issue report karne lage aur complaint dale, to "Analyze with AI" ka button ho. AI jo values (Title, Category, Priority, Checks) suggest kare, woh form fields mein auto-populate ho jayein jahan user unhe save karne se pehle edit ya reject kar sakay.

3. Evidence Upload & Media Storage
Frontend par image/video capture ka option dein.

Form submit hote waqt file ko Cloudinary par upload karke uski secure URL database mein store karein.

Phase 5: Advanced Bonus Capabilities (The Edge)
Agar aapka core workflow upar wala 100% complete chal raha ho, to in bonus features ko functional tariqay se integrate karein:

Docker: Poore project (Frontend, Backend, Database/Redis config) ki ek docker-compose.yml file banayein taake evaluator ek single command se aapka environment run kar sakay.

Rate Limiting: Public issue reporting endpoint aur AI endpoint par express-rate-limit ya equivalent tool lagayein taake koi script chala kar aapki API key exhaust na kar sakay.

Redis Caching: Asset details ya dashboards ke static lookups ko Redis mein cache karein taake performance behtareen ho.

Email Notifications: Jaisay hi Admin kisi Technician ko issue assign kare, technician ko email alert chala jaye.

Phase 6: Submissions & Documentation (The Pitch)
Aakhri aur sab se crucial part jo aapke project ko judge karwayega:

README.md: Ek behtareen documentation likhein jisme:

Project ka architectural diagram ho.

Installation steps (local setup aur docker setup) clear hon.

Demo Credentials bilkul top par wazih likhi hon (e.g., Admin Email/Password, Technician Email/Password).

API Documentation: Postman collection ka public link ya Swagger/Scalar docs provide karein.

LinkedIn Video Demo: Project ka end-to-end working flow (QR scan karne se lekar maintenance resolution tak) ki ek 2-3 minute ki video bana kar LinkedIn par upload karein aur uska link submission form mein dalein.