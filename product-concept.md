# Micheline Subscription Platform Concept (Bilingual EN/ES)

## 1) Brand

### Primary Brand Name
**Micheline PracticeVault**

Why this works: includes teacher trust signal (“Micheline”), conveys organized long-term value (“Vault”), and is easy to pronounce in English and Spanish.

### Alternate Names
1. **Micheline StudyNest**
2. **Micheline PackHub**

### Tagline
- **EN:** Monthly practice packs that make home learning easy.
- **ES:** Paquetes mensuales de práctica para aprender en casa sin estrés.

---

## 2) One-Paragraph Concept

### English
Micheline PracticeVault is a bilingual subscription platform (web + mobile) where parents pay **$25/month** to access curated printable and digital practice resources for Pre-K through Grade 12, organized by grade, subject, topic, and skill. Parents can quickly find worksheets, quizzes, exams, answer keys, and study guides, receive personalized monthly packs automatically, track lightweight completion progress, and submit custom requests through an in-app request queue and messaging system. Micheline’s admin portal is optimized for low effort: bulk upload and tagging, scheduled pack delivery, canned EN/ES responses, and automations that reuse evergreen content so the platform keeps delivering value with minimal ongoing work.

### Español
Micheline PracticeVault es una plataforma de suscripción bilingüe (web + móvil) donde los padres pagan **$25/mes** para acceder a materiales imprimibles y digitales de práctica desde Pre-K hasta 12.º grado, organizados por grado, materia, tema y habilidad. Los padres pueden encontrar rápidamente hojas de trabajo, quizzes, exámenes, claves de respuestas y guías de estudio, recibir paquetes mensuales personalizados de forma automática, llevar un seguimiento ligero de progreso y enviar solicitudes personalizadas mediante una cola de solicitudes y mensajería dentro de la app. El portal administrativo de Micheline está diseñado para reducir esfuerzo: carga masiva con etiquetado, programación de paquetes, respuestas predefinidas EN/ES y automatizaciones que reutilizan contenido evergreen para generar valor continuo con trabajo mínimo.

---

## 3) User Personas (Parents/Guardians)

### Persona 1: Busy Working Parent (Elementary)
- **Profile:** Ana, 34, mother of a 3rd grader, limited prep time, uses mobile after work.
- **Needs:** Fast filtering by grade/subject, print-ready worksheets, weekly reminders, bilingual interface.
- **Success metric:** Can find and print 2–3 activities in under 5 minutes.

### Persona 2: Test-Prep Focus Parent (Middle/High School)
- **Profile:** Carlos, 42, guardian of 8th-grade and 10th-grade students, focused on exams.
- **Needs:** Topic-specific quizzes/exams, answer keys, score summaries, monthly packs emphasizing test prep.
- **Success metric:** Consistent weekly practice and visible quiz score trends.

### Persona 3: Spanish-First Family New to U.S. Curriculum
- **Profile:** Mariana, 29, parent of 5th grader, prefers Spanish UI and support.
- **Needs:** Full Spanish labels/messages/emails, clear EN-only/ES-only content labels, easy request form for help.
- **Success metric:** Completes onboarding in Spanish without confusion and receives relevant materials.

---

## 4) User Journeys

### A) Parent subscribes → selects preferences → receives monthly pack
1. Parent lands on homepage (auto locale EN/ES, manual toggle visible).
2. Creates account via email + OTP.
3. Chooses language, student grade(s), subjects, goals, and weekly time.
4. Starts Stripe subscription ($25/month).
5. System confirms subscription and generates initial recommendation profile.
6. Parent receives “Welcome + First Pack” in-app and email.
7. On first day of each month, auto monthly pack delivered in app + email link.

### B) Parent finds worksheet → prints → logs completion
1. Parent opens Library.
2. Filters: Grade 4 → Math → Fractions → Worksheet.
3. Opens content preview, sees language label and estimated time.
4. Clicks Download PDF / Print.
5. After use, marks item as Completed.
6. Weekly streak and completion count update in dashboard.

### C) Parent submits custom request → receives recommended pack
1. Parent opens “Request Practice” form.
2. Fills: name, email, grade, subject, topic/skill, struggle details, optional deadline, language, attachment.
3. On submit, system runs tag-matching against existing library.
4. Parent immediately sees suggested matching items/pack (“Try these now”).
5. Request status set to “Received,” then progresses via queue.
6. Micheline accepts/declines or fulfills with “Send Pack.”
7. Parent gets in-app + email status updates.

### D) Micheline uploads content → tags → schedules pack
1. Micheline enters Admin Portal.
2. Bulk uploads PDFs/DOCX/images.
3. Auto-suggested tags appear (filename + simple text extraction); Micheline edits quickly.
4. Saves metadata (language, grade, subject, topic, type, difficulty, time).
5. Adds items to monthly pack template or enables auto-assemble rules.
6. Schedules release date and email send.
7. Analytics later show opens/downloads and top resources.

---

## 5) Sitemap / Information Architecture

### Web (Parent)
- Home / Landing
- Pricing
- Login / Sign Up (OTP)
- Onboarding Wizard
- Parent Dashboard
  - Monthly Pack
  - Continue Practicing
  - Favorites
  - Progress
- Library
  - Grade
  - Subject
  - Topic/Skill
  - Content Type
  - Search Results
- Content Detail
- Quiz Player + Results
- Requests
  - New Request
  - Request History + Status
- Messages
- Billing & Subscription
- Profile & Settings (language, notifications)
- Help / FAQ

### Web (Admin – Micheline)
- Admin Dashboard
- Content Library Manager
  - Upload
  - Bulk Tagging
  - Versions
- Pack Builder
  - Templates
  - Scheduled Releases
- Request Queue
- Messaging Center
- Analytics
- Canned Responses / FAQ Templates
- Admin Settings

### Mobile App (Parent)
- Same parent IA optimized into bottom tabs:
  - Home
  - Library
  - Requests
  - Messages
  - Account

---

## 6) Screen List (22 screens)

1. Landing Page (value prop, CTA, language toggle)
2. Pricing Page ($25/month + FAQ)
3. Sign Up (email input)
4. OTP Verification
5. Login
6. Onboarding Step 1: Language + Student Grades
7. Onboarding Step 2: Subjects + Goals
8. Onboarding Step 3: Weekly Time + Notifications
9. Subscription Checkout (Stripe)
10. Parent Dashboard
11. Monthly Pack Detail
12. Library Browse (filters)
13. Search Results
14. Content Detail (preview, download, print, favorite)
15. Quiz Player
16. Quiz Results (score + explanations)
17. Request Practice Form
18. Request Status Detail (timeline + suggested content)
19. Messages Inbox
20. Billing & Invoices
21. Profile & Settings (language, preferences)
22. Admin Content Upload + Bulk Tagging
23. Admin Pack Builder + Schedule
24. Admin Request Queue
25. Admin Analytics

---

## 7) Data Model (Postgres Style)

### `users`
- `id (uuid, pk)`
- `role (enum: parent, admin)`
- `email (unique)`
- `is_email_verified (bool)`
- `preferred_language (enum: en, es)`
- `created_at`, `updated_at`

### `parent_profiles`
- `id (uuid, pk)`
- `user_id (fk users.id)`
- `full_name`
- `timezone`
- `weekly_time_minutes`
- `notification_email (bool)`
- `notification_push (bool)`

### `students`
- `id (uuid, pk)`
- `parent_user_id (fk users.id)`
- `display_name (optional, pseudonym)`
- `grade_level (enum: pre_k, k, 1..12)`
- `notes (optional)`

### `subjects`
- `id (pk)`
- `code (math, ela, spanish, science, social_studies)`
- `name_en`, `name_es`

### `topics`
- `id (uuid, pk)`
- `subject_id (fk subjects.id)`
- `slug`
- `name_en`, `name_es`

### `content_items`
- `id (uuid, pk)`
- `title_en`, `title_es`
- `description_en`, `description_es`
- `language_availability (enum: en_only, es_only, bilingual)`
- `content_type (enum: worksheet, quiz, exam, answer_key, study_guide)`
- `difficulty (enum: easy, medium, hard)`
- `estimated_minutes`
- `file_url`
- `preview_image_url`
- `version_number`
- `is_active`
- `created_by (fk users.id)`
- `created_at`, `updated_at`

### `content_grades`
- `content_id (fk content_items.id)`
- `grade_level`

### `content_subjects`
- `content_id`
- `subject_id`

### `content_topics`
- `content_id`
- `topic_id`

### `quizzes`
- `id (uuid, pk)`
- `content_item_id (fk content_items.id)`
- `is_auto_gradable`
- `passing_score`

### `quiz_questions`
- `id`
- `quiz_id`
- `question_type (mcq, short_answer)`
- `prompt_en`, `prompt_es`
- `explanation_en`, `explanation_es`
- `correct_answer (jsonb)`
- `points`

### `quiz_attempts`
- `id`
- `quiz_id`
- `parent_user_id`
- `student_id (nullable)`
- `score_percent`
- `submitted_at`

### `subscriptions`
- `id`
- `user_id`
- `stripe_customer_id`
- `stripe_subscription_id`
- `status (active, paused, canceled, past_due)`
- `plan_amount_cents`
- `current_period_start`, `current_period_end`

### `invoices`
- `id`
- `user_id`
- `stripe_invoice_id`
- `amount_cents`
- `currency`
- `invoice_pdf_url`
- `paid_at`

### `pack_templates`
- `id`
- `name_en`, `name_es`
- `criteria_json` (grade/subject/goals rules)
- `is_auto_generated`

### `monthly_packs`
- `id`
- `user_id`
- `month (date)`
- `status (scheduled, delivered, opened)`
- `delivery_channel (in_app, email, both)`
- `generated_from_template_id`

### `pack_items`
- `pack_id`
- `content_item_id`
- `position`

### `user_preferences`
- `id`
- `user_id`
- `preferred_grades (text[])`
- `preferred_subjects (text[])`
- `goals (text[])`
- `pack_weighting_json` (e.g., {math:70, reading:30})

### `progress_events`
- `id`
- `user_id`
- `student_id (nullable)`
- `content_item_id`
- `event_type (viewed, downloaded, printed, completed, favorited)`
- `event_at`

### `requests`
- `id`
- `parent_user_id`
- `parent_name`
- `parent_email`
- `student_grade`
- `subject`
- `topic_skill`
- `struggle_details`
- `deadline (nullable)`
- `language_preference`
- `status (received, in_review, accepted, delivered, declined)`
- `attachment_url (nullable)`
- `auto_suggested_pack_id (nullable)`
- `created_at`, `updated_at`

### `request_messages`
- `id`
- `request_id`
- `sender_user_id`
- `message_body`
- `sent_at`

### `conversations`
- `id`
- `parent_user_id`
- `category (billing, content_help, request, general)`
- `status (open, closed)`

### `conversation_messages`
- `id`
- `conversation_id`
- `sender_user_id`
- `body`
- `template_key (nullable)`
- `created_at`

### `audit_logs`
- `id`
- `actor_user_id`
- `action`
- `entity_type`
- `entity_id`
- `metadata_json`
- `created_at`

---

## 8) API Endpoints (REST)

### Auth
- `POST /auth/signup` (email)
- `POST /auth/verify-otp`
- `POST /auth/login-otp`
- `POST /auth/logout`
- `GET /me`
- `PATCH /me/language`

### Subscription & Billing
- `POST /subscriptions/checkout-session`
- `GET /subscriptions/current`
- `PATCH /subscriptions/pause`
- `PATCH /subscriptions/resume`
- `DELETE /subscriptions/cancel`
- `GET /billing/invoices`
- `POST /billing/portal-session`
- `POST /webhooks/stripe`

### Library & Search
- `GET /library/content` (filters: grade, subject, topic, type, difficulty, language, query)
- `GET /library/content/:id`
- `GET /library/topics`
- `POST /library/content/:id/favorite`
- `POST /library/content/:id/progress` (completed/downloaded/printed)

### Quizzes
- `GET /quizzes/:id`
- `POST /quizzes/:id/attempts`
- `GET /quizzes/attempts/:attemptId`

### Monthly Packs
- `GET /packs/current`
- `GET /packs/history`
- `PATCH /packs/preferences`
- `POST /admin/packs/generate`
- `POST /admin/packs/schedule`

### Requests
- `POST /requests`
- `GET /requests`
- `GET /requests/:id`
- `PATCH /requests/:id/status` (admin)
- `POST /requests/:id/send-pack` (admin)
- `GET /requests/:id/suggestions`

### Messaging
- `GET /conversations`
- `POST /conversations`
- `GET /conversations/:id/messages`
- `POST /conversations/:id/messages`
- `GET /admin/templates`
- `POST /admin/templates`

### Admin Content
- `POST /admin/content/upload`
- `POST /admin/content/bulk-upload`
- `PATCH /admin/content/:id`
- `POST /admin/content/:id/version`
- `POST /admin/content/bulk-tag`
- `GET /admin/analytics/overview`

---

## 9) Role-Based Access Control (RBAC)

### Parent Permissions
- Manage own profile, language, and preferences
- Manage own subscription/billing portal access
- Browse/filter/search content library
- Download/print content and take quizzes
- Mark favorites/completed
- Create/view own requests
- Send/receive own messages
- View own monthly packs and progress

### Admin (Micheline) Permissions
- Full content CRUD + bulk upload/tagging/versioning
- Create/schedule pack templates and deliveries
- View and process all parent requests
- Send packs and update request statuses
- View/respond all conversations, manage templates
- Access analytics dashboards and export summaries
- Manage FAQ and automation settings
- View audit logs

---

## 10) MVP Build Plan (6 Weeks)

### Week 1 — Foundations
- Set up monorepo, environments, CI
- Implement auth (email + OTP), i18n framework EN/ES, role model
- Create core DB schema and seed grade/subject/topic data
- Implement language detection fallback (device/browser)

### Week 2 — Parent Core + Subscription
- Onboarding flow (grade/subject/goals/time)
- Stripe checkout + webhook-driven subscription state
- Parent dashboard skeleton + account settings
- Billing portal and invoices list

### Week 3 — Library + Downloads + Quiz MVP
- Content browse/search/filter endpoints
- Content detail page + PDF download/print
- Quiz player (MCQ + short answer capture)
- Auto-grade MCQ + score summary view

### Week 4 — Requests + Messaging + Admin Upload
- Request form + status pipeline
- Suggestion engine (rule-based tag matching)
- Parent/admin messaging center with email notifications
- Admin upload, metadata tagging, bulk edit basics

### Week 5 — Monthly Packs + Automations
- Pack templates + monthly generation jobs
- In-app + email monthly pack delivery
- Reminder notifications + recommended next practice
- Canned responses and bilingual FAQ module

### Week 6 — Hardening + Analytics + Launch Readiness
- Analytics dashboard (downloads, pack open rates, subscription metrics)
- Security/privacy review, audit logging, rate limits
- QA, bilingual content checks, accessibility pass
- Launch checklist + support playbooks

---

## 11) Tech Stack Recommendation

- **Web:** Next.js (App Router, server actions)
- **Mobile:** React Native (Expo) for fast cross-platform shipping
- **Backend:** Node.js + NestJS (modular API, jobs, guards)
- **DB:** PostgreSQL
- **Auth:** Email + OTP (e.g., Supabase/Auth0 custom OTP flow)
- **Payments:** Stripe subscriptions + billing portal
- **Storage:** S3-compatible (AWS S3, Cloudflare R2, or Backblaze B2)
- **Email:** SendGrid (or Postmark)
- **Queue/Scheduler:** BullMQ + Redis (monthly packs/reminders)
- **Search (MVP):** Postgres full-text + indexed filters
- **Hosting:** Vercel (web), Render/Fly/railway for API, managed Postgres

---

## 12) Monetization & Pricing

### Core Plan
- **PracticeVault Monthly:** **$25/month**
- Includes full library access, monthly personalized pack, request submission, quiz scoring, and messaging.

### Optional Add-ons (simple)
1. **Custom Priority Pack:** $12 one-time (48-hour delivery target)
2. **1:1 Tutoring Slot (30 min):** $30 per slot
3. **Exam Bootcamp Pack (seasonal):** $9 one-time

Keep add-ons optional and lightweight; the base subscription remains primary revenue.

---

## 13) Copywriting Assets

### A) Onboarding Text
**EN**
- “Let’s personalize practice for your child in under 2 minutes.”
- “Choose grade, subjects, and goals so we can build your monthly pack.”
- “You can change preferences anytime in Settings.”

**ES**
- “Personalicemos la práctica para tu hijo/a en menos de 2 minutos.”
- “Elige grado, materias y objetivos para crear tu paquete mensual.”
- “Puedes cambiar tus preferencias en cualquier momento en Configuración.”

### B) 10 Menu Labels (EN/ES)
1. Home / Inicio
2. Library / Biblioteca
3. Monthly Pack / Paquete mensual
4. Quizzes / Quizzes
5. Requests / Solicitudes
6. Messages / Mensajes
7. Billing / Facturación
8. Progress / Progreso
9. Favorites / Favoritos
10. Settings / Configuración

### C) 5 System Emails (EN/ES)
1. **Welcome**
   - EN: “Welcome to Micheline PracticeVault! Your first practice pack is ready.”
   - ES: “¡Bienvenido/a a Micheline PracticeVault! Tu primer paquete de práctica está listo.”

2. **Monthly Pack Released**
   - EN: “Your new monthly practice pack is now available.”
   - ES: “Tu nuevo paquete mensual de práctica ya está disponible.”

3. **Payment Receipt**
   - EN: “Payment received: $25 subscription for this month.”
   - ES: “Pago recibido: suscripción de $25 para este mes.”

4. **Request Status Updated**
   - EN: “Your request is now In Review. We’ll update you soon.”
   - ES: “Tu solicitud ahora está En revisión. Te actualizaremos pronto.”

5. **Reminder**
   - EN: “Friendly reminder: complete this week’s practice to keep your streak.”
   - ES: “Recordatorio: completa la práctica de esta semana para mantener tu racha.”

---

## 14) Low-Active Automation Ideas (10)

1. **Automatic monthly pack delivery** by user preferences (grade/subject/goals).
2. **Recommended next practice** after quiz completion based on missed skills.
3. **Request smart-match** to existing content before manual review.
4. **Automated receipts + subscription renewal emails** via Stripe webhook.
5. **Weekly reminders** (“new pack available” / “finish this week’s practice”).
6. **FAQ auto-suggestions + canned replies** in EN/ES in messaging.
7. **Evergreen learning paths** (e.g., 4-week fractions) auto-assigned by tags.
8. **Auto-expiring bonus packs** for campaigns (back-to-school, exam week).
9. **Low-activity nudges** if no completion event in 7 days.
10. **Content gap alert** for admin when many requests target missing topic.

---

## 15) Bilingual Requirement Implementation

- Every UI string stored in i18n dictionaries (`en.json`, `es.json`) and referenced by key.
- Language toggle:
  - **Web:** top navigation persistent toggle.
  - **App:** settings screen + quick switch in onboarding.
- Preference priority:
  1. User profile saved preference.
  2. Device/app locale (mobile) or browser locale (web).
  3. Default EN fallback.
- All system emails and canned responses maintained in EN/ES templates.
- Content tagged with `language_availability`.
- Filters include language.
- If only one language exists, show badge:
  - “Available in EN only” / “Disponible solo en inglés”
  - “Available in ES only” / “Disponible solo en español”
- Admin can later upload translated variant and link as same logical content family.

---

## 16) Privacy & Safety

- **Data minimization:** collect only parent account data + minimal student info (grade, optional nickname).
- **No public child profiles:** platform is private and subscription-gated.
- **Encryption:** TLS in transit; encrypted storage at rest for DB and files.
- **Access control:** signed URLs for file downloads; subscription check middleware.
- **Least privilege:** strict RBAC for parent vs admin actions.
- **Audit logs:** track admin actions (content updates, request status changes, message actions).
- **Retention policy:** configurable retention for attachments and old request data.
- **Compliance posture:** clear privacy policy, COPPA-aware minimal data practices, parental control over deletion requests.

---

## 17) Realistic MVP Scope Notes

What is **in MVP**:
- OTP auth, bilingual UI, $25 subscription flow, library filters, download/print, basic quizzes, monthly packs, request queue, messaging, admin upload/tagging, core analytics.

What is **post-MVP**:
- Advanced adaptive recommendations (AI), OCR-based auto-tagging at high precision, deep student proficiency modeling, multi-teacher marketplace.

This keeps launch practical while still delivering a polished parent experience and a low-maintenance operating model for Micheline.
