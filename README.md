# Mesharah — Complete Documentation (Phases 1–4)

**Branch:** `main` (consolidated from [`phase-1`](../../tree/phase-1), [`phase-2`](../../tree/phase-2), [`phase-3`](../../tree/phase-3), and [`phase-4`](../../tree/phase-4))  
**Modified File:** [`index.html`](./index.html)

This README combines the documentation from all four development phases of **Mesharah** into a single reference on `main`.

## Phases Overview

| Phase | Branch | Focus |
| :--- | :--- | :--- |
| **[Phase 1](#phase-1--auth-role-routing--data-scoping)** | [`phase-1`](../../tree/phase-1) | Strict authentication, role-based navigation and route guards, and mentor workspace scoping |
| **[Phase 2](#phase-2--core-workflow-integrity--validation)** | [`phase-2`](../../tree/phase-2) | Honest readiness scoring, deliverable validation & pending review queue, CV keyword matching, and multi-mentor access |
| **[Phase 3](#phase-3--information-architecture--page-redesign)** | [`phase-3`](../../tree/phase-3) | Streamlined homepage, 3-phase Skill Gap roadmap, shared mentor search/filtering, tabbed Student dashboard, and full Mentor profile editor |
| **[Phase 4](#phase-4--visual-system--bilingual-enar--rtl-support)** | [`phase-4`](../../tree/phase-4) | Color hierarchy & semantic tokens, CSS logical properties for RTL readiness, and live EN/AR language toggle |
| **[Known Issues](#known-issues--importance-ratings)** | `main` | Audit of current issues across security, persistence, i18n, UX, and repository hygiene (rated 1–5) |
| **[Old vs. New Comparison](#old-version-vs-new-version-comparison)** | `main` | Feature-by-feature comparison between earlier versions (`691e270` & `indexa.html`) and current `index.html` |

---

## Phase 1 — Auth, Role Routing & Data Scoping

**Branch:** `phase-1` (branched from `main` at `691e270`)  
**Modified File:** [`index.html`](./index.html)

Phase 1 establishes strict authentication, role-based navigation and route guards, and mentor workspace scoping so Guest, Student, and Mentor sessions are cleanly separated.

### Summary of Changes (Phase 1)

| Part | Commit | Focus | Key Changes |
| :--- | :--- | :--- | :--- |
| **Part 1.1** | `fea490d` | Strict Login & Sign-Up Validation | Password verification, duplicate/missing account checks, clean login UI, student-only mentor selection |
| **Part 1.2** | `416f427` | Role-Based Redirects & Guards | Direct post-login routing to `#mentor`, `#student`, or `#input`; route guards in `show()`; mentor-safe `#home` |
| **Part 1.3** | `7f68b0c` | Role-Aware Top Navigation | `data-roles` filtering in `#main-nav` and `renderHeader()` |
| **Part 1.4** | `c279bd5` | Scoped Mentor Workspace | Mentor-owned courses/tips/tasks, scoped stats, `#mt-student-scope` filter |

### Detailed Breakdown (Phase 1)

#### Part 1.1 — Strict Login & Sign-Up Validation (`fea490d`)
* **Login UI Cleanup (`#screen-login`, `renderLoginScreen()`):**
  * Removed 1-click temp login panels, live login log table, and pre-filled `"1234"` password defaults.
  * Hid `#auth-name-wrap` during `login` mode and required `#auth-name` only in `signup` mode.
  * Added an accessible inline alert element (`#auth-error`, `role="alert"`) and `setAuthError()` helper, plus mode-appropriate `autocomplete` (`current-password` / `new-password`).
* **Auth Validation (`#auth-form` submit handler, `findUserByEmail()`, `completeAuthSession()`):**
  * **Login mode:** Requires an existing account in the selected role (`DB.students` or `DB.mentors`) and verifies `existing.pass === pass`. Unknown emails no longer auto-create accounts; emails registered under the opposite role display a hint to switch tabs.
  * **Sign-up mode:** Requires full name, password $\ge 4$ characters, blocks duplicate emails across both students and mentors, and validates required mentor fields (`#signup-title`, `#signup-location`, `#signup-skills`, `#signup-bio`).
* **Role-Gated Mentor Selection:**
  * `renderMentorCardHTML()`, `bindMentorCardButtons()`, and `renderMentorship()` now require a logged-in `student` session before choosing a mentor, prompting guests/mentors to sign in as a student.

#### Part 1.2 — Role-Based Landing Redirects & Screen Guards (`416f427`)
* **Post-Auth Routing (`completeAuthSession()`):**
  * Removed forced `setHeroView(true)` during login/signup.
  * Redirects **Mentor** logins/sign-ups directly to `#mentor`, returning **Student** logins to `#student`, and new **Student** sign-ups to `#input`.
* **Route Guards (`show()`):**
  * Defaults empty/unknown hashes to `#mentor` for mentors and `#home` for guests/students.
  * Blocks logged-in mentors from student workflow screens (`input`, `gap`, `mentorship`, `task`, `reward`, `student`) and redirects them to `#mentor`.
  * Redirects logged-out guests from `task` and `reward` to `#login`.
* **Mentor-Safe Homepage (`renderHome()`):**
  * Forces hook view and hides `#toggle-view` and `#home-courses-tips-panel` when a mentor views `#home` so student progress trackers are not shown to mentors.

#### Part 1.3 — Dynamic Role-Aware Top Navigation (`7f68b0c`)
* Added `data-roles` attributes to all links in `#main-nav` and updated `renderHeader()` to filter navigation items by `DB.session.role`:
  * **Guest:** `Home`, `Career Plan`, `Mentorship`, `Login / Sign Up`
  * **Student:** `Home`, `Student Page`, `Career Plan`, `Skill Gap`, `Mentorship`, `Action`, `Reward`, `Switch Account`
  * **Mentor:** `Mentor Workspace`, `Switch Account`

#### Part 1.4 — Scope Mentor Workspace to Logged-In Mentor (`c279bd5`)
* **Mentor-Owned Content & Stats (`renderMentorPage()`):**
  * Filtered `#mt-courses-list`, `#mt-tips-list`, `#mt-tasks-list`, and dashboard counters (`#mt-stat-students`, `#mt-stat-courses`, `#mt-stat-tips`, `#mt-stat-pending`) to items owned by or targeting `mt.id`.
  * Scoped `.del-course-btn`, `.del-tip-btn`, and `.del-task-btn` handlers to `mentorId === mt.id`, clearing dangling `requiresCourseId` links when a course is deleted.
* **Student Review Scoping (`renderMentorStudentList()`):**
  * Added `#mt-student-scope` (`All Students` vs. `My Mentees & Reviews`), prioritized pending submissions assigned to `mt.id`, and labeled assigned students with `✓ Your Mentee`.

### Verification (Phase 1)
* JavaScript syntax verified via `node --check` on the embedded `<script>` (`exit code 0`) after each part.
* Verified all auth and mentor workspace DOM element IDs exist with zero missing targets.

---

## Phase 2 — Core Workflow Integrity & Validation

**Branch:** `phase-2` (branched from `phase-1` at `c279bd5`)  
**Modified File:** [`index.html`](./index.html)

Phase 2 replaces placeholder demo shortcuts with genuine workflow validation across readiness scoring, deliverable reviews, CV skill matching, course prerequisites, and multi-mentor enrollment.

> **Base Branch:** Builds on [`phase-1`](../../tree/phase-1) (strict login/signup validation, role-based routing & guards, dynamic role-aware navigation, and mentor-scoped workspace).

### Summary of Changes (Phase 2)

| Part | Commit | Focus | Key Changes |
| :--- | :--- | :--- | :--- |
| **Part 2.1** | `1b25223` | Honest Readiness Scoring | Separated baseline/CV coverage (`coveragePct`) from mentor-verified readiness (`pct`, `verifiedPct`) |
| **Part 2.2** | `3124754` | Submission Validation & Review Queue | Required deliverable file/note/link, queued `"Pending Review"` submissions, removed 1-click self-verify bypass |
| **Part 2.3** | `4b54b7b` | Client-Side CV Parsing & Matching | Keyword extraction from `.txt`/`.md` uploads & pasted `#cv-text`, interactive `#input-skill-checks` confirmation |
| **Part 2.4** | `60a7aec` | Course-Open Tracking & Multi-Mentor Access | Multi-mentor `chosenMentorIds[]`, `openedCourses[]` tracking before course completion, shared `renderCourseListInto()` |

### Detailed Breakdown (Phase 2)

#### Part 2.1 — Honest Readiness Scoring (`1b25223`)
* **Readiness Calculation (`computeReadiness()`):**
  * Computes `coveragePct` (baseline + CV + verified skills divided by `required.length`), `verifiedPct` (mentor-verified skills divided by `required.length`), and weighted `pct` (50% credit for unverified covered skills, 100% once mentor-verified).
* **Screen Readouts (`renderHome()`, `renderGap()`, `renderReward()`, `renderStudentPage()`):**
  * `#gap` displays exact `coveragePct` alongside mentor-verified count so baseline skills are no longer reported as `0%`.
  * `#home`, `#reward`, and `#student` display weighted readiness with clear counts of covered vs. verified skills.

#### Part 2.2 — Real Submission Validation & Pending Review Queue (`3124754`)
* **Deliverable Validation (`#screen-task`, `setTaskError()`, `handleTaskSubmit()`):**
  * Added `#task-error` (`role="alert"`) and enforced that submissions include either an uploaded file (`#work`), a valid HTTP(S) portfolio link, or at least 15 characters in `#work-note`, while also checking course prerequisites in JS.
* **Pending Review Workflow (`submitTaskForReview()`, `renderMentorStudentList()`):**
  * Replaced `completeTaskForStudent()` (which previously auto-verified on submit) with `submitTaskForReview()`, creating submissions with `status: "Pending Review"` and redirecting to `#student`.
  * Skills are only added to `verifiedSkills` and `completedTasks` when approved by a mentor in `renderMentorStudentList()` (which now displays uploaded `fileName` details and updates `matchedSub.taskId`).
* **Removed Self-Verify Bypass (`renderMentorship()`):**
  * Removed the `.ms-complete-task-btn` 1-click completion button and added `⏳ Pending Review` status badges for tasks awaiting mentor feedback.

#### Part 2.3 — Client-Side CV Parsing & Skill Matching (`4b54b7b`)
* **Keyword Extraction (`SKILL_KEYWORDS`, `extractSkillsFromText()`):**
  * Added keyword/synonym matching for all `TRACKS` skills across `.txt`/`.md` uploads (via `FileReader`) and the new `#cv-text` summary input on `#screen-input`.
  * For binary `.pdf`/`.doc`/`.docx` files without plain-text keywords, `#cv-status` prompts users to paste CV text or confirm skills manually rather than faking extraction.
* **Skill Confirmation & Labeling (`renderInputSkillCheckboxes()`, `populateMajorJobSelects()`, `renderGap()`):**
  * Added `#input-skill-checks` checkboxes synced to `#major` / `#job` selection so students can review detected skills before generating their roadmap.
  * `#gap-have-list` distinguishes `CV Matched`, `Baseline`, and `Mentor Verified` skills.

#### Part 2.4 — Course-Open Tracking & Multi-Mentor Access (`60a7aec`)
* **Multi-Mentor Enrollment (`getChosenMentorIds()`, `isMentorChosen()`, `enrollMentor()`, `leaveMentor()`):**
  * Replaced the single-mentor `chosenMentorId` lockout with `chosenMentorIds[]` (backward-compatible with `chosenMentorId`) across `createSeedData()`, `renderMentorCardHTML()`, `bindMentorCardButtons()`, `renderHome()`, `renderMentorship()`, `renderStudentPage()`, `renderMentorPage()`, `renderMentorStudentList()`, and `#task-mentor-select`.
  * Students can view any mentor's recommended courses and tips on `#mentorship` and enroll with multiple mentors simultaneously.
* **Course-Open Verification (`isCourseOpened()`, `markCourseOpened()`, `toggleCourseDone()`, `renderCourseListInto()`):**
  * Extracted shared `renderCourseListInto()` used by both `#mentorship` and `#student`.
  * Tracked `openedCourses[]` when students click `Open Course` / `Take Required Course`, disabling `Mark Completed` / `Mark Course Done to Unlock` until the course link is actually opened.

### Verification (Phase 2)
* JavaScript syntax verified via `node --check` on the embedded `<script>` (`exit code 0`) after every part.
* Verified removal of instant self-verification (`completeTaskForStudent`) and 1-mentor lockout strings, plus presence of all new CV, task validation, and course-open DOM elements.

---

## Phase 3 — Information Architecture & Page Redesign

**Branch:** `phase-3` (branched from `phase-2` at `0c63305`)  
**Modified File:** [`index.html`](./index.html)

Phase 3 declutters the homepage, replaces the flat Skill Gap lists with a 3-phase roadmap, adds shared mentor search and filtering, splits the Student dashboard into focused tabs, and unlocks full Mentor profile editing.

> **Base Branches:** Builds on [`phase-2`](../../tree/phase-2) (honest readiness scoring, deliverable validation & pending review workflow, client-side CV keyword parsing, and multi-mentor access with course-open tracking) and [`phase-1`](../../tree/phase-1) (auth validation, role routing & guards, role-aware nav, and mentor scoping).

### Summary of Changes (Phase 3)

| Part | Commit | Focus | Key Changes |
| :--- | :--- | :--- | :--- |
| **Part 3.1** | `6272c6f` | Streamlined Homepage | Removed `.debugbar`, `#toggle-view`, `#view-wire`, and locked `#home-courses-tips-panel`; added 5-step `.how-it-works` strip |
| **Part 3.2** | `5a803db` | 3-Phase Career Roadmap (`#gap`) | Replaced flat `What you have` / `What you are missing` columns with Foundations, Step-by-Step Milestones, and Target Roles |
| **Part 3.3** | `ff38d25` | Mentor Search & Filtering | Extracted shared `renderMentorDirectory()` filtering by keyword, major, skill, location, and max review price |
| **Part 3.4** | `02c73fe` | Tabbed Student Dashboard (`#student`) | Split `#student-dashboard` into `Learning Workspace`, `My Profile & Portfolio`, and `Browse Mentors` tabs |
| **Part 3.5** | `a4eff88` | Full Mentor Profile Editor (`#mentor`) | Added `#signup-price` on mentor signup and full `#mt-edit-profile-box` editing (name, price, title, location, skills, avatar, bio) |

### Detailed Breakdown (Phase 3)

#### Part 3.1 — Clean Homepage & Guided Onboarding Loop (`6272c6f`)
* **Removed Demo Clutter (`#screen-home`, `renderHome()`):**
  * Removed `.debugbar` (`LIVE DEMO`), `#toggle-view`, `#view-wire`, `setHeroView()`, and `#home-courses-tips-panel` from the landing screen.
* **Added 5-Step Flow (`.how-it-works`, `.strip`):**
  * Displays the full platform loop (`1. Onboarding` $\rightarrow$ `2. Skill Gap` $\rightarrow$ `3. Mentor & Courses` $\rightarrow$ `4. Mini-Tasks` $\rightarrow$ `5. Verified Profile`) with role-aware hero and onboarding CTAs.

#### Part 3.2 — Structured Career Roadmap on `#gap` (`5a803db`)
* **3-Phase Roadmap (`#screen-gap`, `renderGap()`):**
  * **Phase 1 — Foundations You Already Have:** Lists covered skills with `Baseline`, `CV Matched`, or `Mentor Verified` tags.
  * **Phase 2 — Step-by-Step Skill Gap Roadmap (`#gap-roadmap-steps`):** Renders ordered milestone cards (`Step 1`, `Step 2`, ...) pairing each missing skill with its matching mentor, recommended course, mini-task brief, and direct `Mentor & Course` / `Start Mini-Task` CTAs.
  * **Phase 3 — Target Jordan & GCC Roles (`#gap-target-roles`):** Shows matching regional roles and verification progress linking to `#reward`.

#### Part 3.3 — Shared Mentor Search & Filtering (`ff38d25`)
* **Reusable Filter Component (`renderMentorDirectory()`, `filterMentorsList()`, `getMajorSkillsSet()`, `parseMentorPrice()`):**
  * Mounted above both `#home-mentors-grid` (`#home-mentor-filters`) and `#st-mentors-grid` (`#st-mentor-filters`).
  * Filters mentors live by keyword, Major, Skill, Location, and Max Review Price (`12` / `15` / `18` / `25 JOD`), with a `Clear` button and live match count.

#### Part 3.4 — Split `#student` into Workspace vs. Profile (`02c73fe`)
* **Accessible Tabbed Layout (`#student-dashboard`, `setStudentTab()`, `renderStudentPage()`):**
  * **Learning Workspace (`#st-pane-workspace`):** Missing skills, task submissions & mentor feedback, enrolled courses, and mentor tips.
  * **My Profile & Portfolio (`#st-pane-profile`):** Stat summary grid, earned verified badges (`#st-profile-badges`), covered skills (`#st-profile-skills`), and applied jobs (`#st-profile-jobs`).
  * **Browse Mentors (`#st-pane-mentors`):** Filterable mentor directory.

#### Part 3.5 — Full Mentor Profile Editor (`a4eff88`)
* **Signup Pricing (`#signup-price`):**
  * Added required `15-Min Review Price` input to `#signup-mentor-fields`.
* **Profile Editor (`#mt-edit-profile-btn`, `#mt-edit-profile-box`, `AVATAR_PRESETS`):**
  * Replaced the bio-only editor with a full profile form updating `name`, `price`, `title`, `location`, `skills`, `description`, and `avatar` (preset styles or uploaded image via `FileReader.readAsDataURL`), syncing mentor name updates across `DB.courses` and `DB.tips`.

### Verification (Phase 3)
* JavaScript syntax verified via `node --check` on the embedded `<script>` (`exit code 0`) after every part.
* Verified all newly added DOM element IDs across `#screen-home`, `#screen-gap`, `#screen-student`, `#screen-login`, and `#screen-mentor`.

---

## Phase 4 — Visual System & Bilingual (EN/AR + RTL) Support

**Branch:** `phase-4` (branched from `phase-3` at `4324b61`)  
**Modified File:** [`index.html`](./index.html)

Phase 4 refines visual hierarchy by reserving red for alerts and prerequisites, converts directional CSS rules to logical properties for right-to-left rendering, and adds a live English / Arabic (`EN` / `العربية`) language and RTL toggle.

> **Base Branches:** Builds on [`phase-3`](../../tree/phase-3) (streamlined homepage, 3-phase Skill Gap roadmap, shared mentor filters, tabbed Student dashboard, and full Mentor profile editor), [`phase-2`](../../tree/phase-2), and [`phase-1`](../../tree/phase-1).

### Summary of Changes (Phase 4)

| Part | Commit | Focus | Key Changes |
| :--- | :--- | :--- | :--- |
| **Part 4.1** | `a19a1ce` | Color Hierarchy & Semantic Tokens | Primary `.btn` shifted to `--royal`/`--navy`, added `--surface` and `--warn`/`--warn-bg`, `.bar span` gradient to `--royal → --ok`, reserved red for errors/locks |
| **Part 4.2** | `d9ec991` | CSS Logical Properties | Replaced `border-left`, `border-right`, `text-align:left`, and `right:` with `border-inline-*`, `text-align:start`, and `inset-inline-end` |
| **Part 4.3** | `e0802e8` | EN/AR Toggle & RTL Support | Added `#lang-toggle`, `I18N` (`en`/`ar`) + `AR_TERMS` dictionaries, `applyLang()`, and dynamic `dir="rtl"` / `lang="ar"` switching |

### Detailed Breakdown (Phase 4)

#### Part 4.1 — Color Hierarchy & Semantic Token Cleanup (`a19a1ce`)
* **Updated Design Tokens (`:root`):**
  * Added soft `--surface` (`#F7F9FC`) page background and semantic warning tokens (`--warn:#B45309`, `--warn-bg:#FEF3C7`, `.tag.warn`, `.stat-box.warn`).
  * Changed primary `.btn` to `--royal` (hover `--navy`), `.btn.secondary` to `--navy`, and introduced `.btn.danger` for destructive/red actions.
  * Changed `.bar span` progress gradient from blue-to-red to calm `--royal` $\rightarrow$ `--ok`, and `.card.tall` border accent to `--royal`.
* **Semantic State Separation:**
  * Moved neutral review price tags (`Review: 15 JOD`) and mentor tip categories to neutral `.tag` styling.
  * Moved `Pending Review` / `Missing Skill` states and pending submission alert boxes to `.tag.warn` / `#FFFBEB`.
  * Reserved `.panel.accent-red` and `.tag.red` strictly for guards, validation errors, and locked course prerequisites.

#### Part 4.2 — CSS Logical Properties for RTL Readiness (`d9ec991`)
* Converted all directional rules across `<style>` and inline JS card styles to CSS logical equivalents:
  * `border-left` / `border-left-color` $\rightarrow$ `border-inline-start` / `border-inline-start-color`
  * `border-right` $\rightarrow$ `border-inline-end`
  * `text-align:left` $\rightarrow$ `text-align:start` (`.notif-pop`, `table.data-tbl`)
  * `right:0` / `right:20px` $\rightarrow$ `inset-inline-end:0` / `inset-inline-end:20px` (`.notif-pop`, `.toast`)
  * Added Arabic-friendly fallback fonts (`"Noto Sans Arabic", Tahoma`) to `--font`.

#### Part 4.3 — EN/AR Language Toggle & Translation Dictionary (`e0802e8`)
* **Header Language Switcher (`#lang-toggle`):**
  * Added an `العربية` / `English` toggle button in `#topbar-auth` persisting `DB.lang` (`"en"` / `"ar"`).
* **Translation Layer (`I18N`, `AR_TERMS`, `t()`, `trTerm()`, `applyLang()`):**
  * Annotated static HTML labels and placeholders with `data-i18n` and `data-i18n-placeholder` (144 keys verified in both `en` and `ar`).
  * Translated major, job title, and skill display labels via `trTerm()` while keeping canonical English identifiers in `DB` so switching languages never mutates stored data.
  * `applyLang()` updates `<html lang>` and `<html dir="rtl" | "ltr">`, document title, static markup, and triggers live re-rendering across active views and filter bars.

### Verification (Phase 4)
* JavaScript syntax verified via `node --check` on the embedded `<script>` (`exit code 0`) after every part.
* Verified zero remaining directional CSS properties (`border-left`, `border-right`, `text-align:left`, `right:`) after Part 4.2.
* Verified all 144 `data-i18n` / `data-i18n-placeholder` keys exist in both `I18N.en` and `I18N.ar` after Part 4.3.

---

## Known Issues & Importance Ratings

> **Rating Scale (1–5):** `5` = Critical / Highest Importance · `4` = High · `3` = Medium · `2` = Low · `1` = Minor / Informational.

| # | Rating (1–5) | Category | Issue |
| :---: | :---: | :--- | :--- |
| 1 | **5** | Security & Auth | **Client-side-only authentication & plaintext passwords:** `createSeedData()` and `#auth-form` store plaintext `pass` strings in `DB` / `localStorage`, and login/session checks (`DB.session`) run purely in browser JS, allowing anyone to read credentials or forge `role`/`userId`. |
| 2 | **5** | Architecture & Data | **No backend persistence or cross-device sync:** Users, deliverable submissions, mentor reviews, `DB.messages`, and `DB.sessions` are stored only in a single browser's `localStorage` (`loadDB()`/`saveDB()`). Students and mentors on separate devices cannot interact; demo mentors only use canned `scheduleAutoReply()` responses. |
| 3 | **4** | Security & Video | **Unauthenticated Jitsi room links & no booking conflict checks:** `roomUrl()` links to public `https://meet.jit.si/Mesharah-<id>` rooms without passwords or moderator tokens, and `#sched-form` does not check for overlapping mentor sessions before booking. |
| 4 | **4** | Data Reliability | **Silent `localStorage` quota failures & uncapped portrait uploads:** `saveDB()` catches and swallows `localStorage.setItem()` exceptions, while `#mt-edit-profile-box` stores uploaded `#mt-avatar-file` images as raw `FileReader.readAsDataURL()` strings without size/dimension limits, risking silent data loss on quota overflow. |
| 5 | **4** | Privacy & UX | **Shared global notification feed across accounts:** `DB.notifications` and `renderNotifications()` display one shared alert list across guests, students, and mentors, exposing activity alerts from other users after logout or account switching. |
| 6 | **4** | Localization (i18n) | **Incomplete Arabic (`ar`) translation coverage:** `#mt-edit-profile-box` labels/buttons, `#ms-locked-notice` heading, dynamic renderers (`renderCourseListInto()`, `renderTask()`, `renderReward()`, `renderStudentPage()`, `renderMentorPage()`), and most `toast()`/`failAuth()` messages remain hardcoded in English when Arabic is active. |
| 7 | **3** | Core Workflow | **No PDF/Word CV parsing or deliverable file storage:** `#screen-input` only reads `.txt`/`.md` via `FileReader.readAsText()` (`.pdf`/`.doc`/`.docx` only match `file.name`), and `handleTaskSubmit()` records only `workFile` (`file.name`) without storing or forwarding file contents for mentor review. |
| 8 | **3** | Routing & Payments | **Inconsistent route guards & unimplemented review checkout:** `show()` redirects guests away from `#gap`, `#task`, and `#reward` to `#login`, yet leaves guests on `#student` and `#mentor` (showing inline guard panels); `#btn-book-review` ("Book 15-Min Review") also submits without payment or time-slot selection. |
| 9 | **3** | Repo Hygiene | **Stale duplicate HTML snapshot & legacy file in root:** Commit `3272d48` left [`indexa.html`](./indexa.html) (a 3,356-line pre-chat snapshot of `index.html`) alongside [`index.html`](./index.html) (marked executable `100755`), plus [`Portfoloi.html`](./Portfoloi.html) (misspelled filename, unrelated portfolio page). |
| 10 | **2** | State Management | **Unbounded logs & missing schema migrations:** `DB.loginLog`, `DB.sessions`, `st.tracker`, and `st.submissions` grow without pruning (only `DB.messages` caps at 500 and `DB.notifications` at 12), and `loadDB()` performs no versioned schema migration on older saved state. |
| 11 | **2** | Maintainability & QA | **Monolithic single-file app & no automated tests:** All 3,667 lines of HTML, CSS, seed data, translations, and JS live in one [`index.html`](./index.html) file with no modular build or automated test suite beyond manual `node --check` syntax checks. |

---

## Old Version vs. New Version Comparison

### 1. Original Prototype (`691e270`) vs. Current `main` ([`index.html`](./index.html))

| Area | Old Version (`691e270` · 2,425 lines) | New Version (`main` · 3,667 lines) |
| :--- | :--- | :--- |
| **Authentication & Roles** | 1-click temp logins, pre-filled `"1234"` password, auto-account creation on login, static `#main-nav` | Password validation, duplicate/role checks, role-filtered `#main-nav` (`data-roles`), route guards in `show()`, mentor-scoped workspace |
| **Homepage & Navigation** | `.debugbar`, `#toggle-view` hero/wireframe switcher, locked courses/tips panel on `#home` | Streamlined `#home` with 5-step `.how-it-works` strip, role-aware CTAs, and live mentor search/filter directory |
| **Career Plan & Skill Gap** | Flat `What you have` / `What you are missing` lists; dummy CV filename only; 0% baseline gap | Client-side `.txt`/`.md` & `#cv-text` keyword matching (`SKILL_KEYWORDS`), `#input-skill-checks`, 3-phase `#gap` roadmap, weighted `computeReadiness()` |
| **Mentorship & Verification** | Single-mentor lockout (`chosenMentorId`), 1-click self-verify bypass (`completeTaskForStudent()`), no course-open check | Multi-mentor `chosenMentorIds[]`, `openedCourses[]` check before completion, deliverable validation + `"Pending Review"` mentor queue |
| **Student & Mentor Dashboards** | Single combined Student page; bio-only mentor editor | Tabbed Student dashboard (`Learning Workspace`, `My Profile & Portfolio`, `Browse Mentors`); full Mentor profile editor + `#signup-price` |
| **Visual System & i18n** | Red used across primary buttons/bars; physical CSS (`border-left`, `right`); English-only UI | `--royal`/`--navy` primary hierarchy & `--warn` tokens; CSS logical properties; `#lang-toggle` with EN/AR `I18N` + `AR_TERMS` & `dir="rtl"` |
| **Communication** | No chat or video call capability | Integrated student-mentor text chat and Jitsi Meet video session scheduling |

### 2. Pre-Chat Snapshot ([`indexa.html`](./indexa.html)) vs. Latest Version ([`index.html`](./index.html))

| Area | Old Snapshot (`indexa.html` · 3,356 lines) | Latest Version (`index.html` · 3,667 lines) |
| :--- | :--- | :--- |
| **Mentorship Screen (`#mentorship`)** | Displays mentor header, courses, tips, and mini-tasks only | Adds `#ms-connect` panel with `Text Chat` and `Video Call` tabs (`renderConnect()`) |
| **Mentor Workspace (`#mentor`)** | Manages courses, tips, mini-tasks, and student review queue only | Adds `#mt-connect-panel` inbox for replying to student threads and viewing/cancelling video sessions (`renderMentorInbox()`) |
| **Messaging & Video Calls** | None | Adds `DB.messages`, `DB.sessions`, `DB.rooms`, demo `scheduleAutoReply()`, and `https://meet.jit.si/Mesharah-<id>` booking/instant links |
| **Styling & Localization** | No chat/video styles; 144 `I18N` keys per language | Adds `.chat-box`, `.msg`, `.chat-form`, `datetime-local` CSS (+9 lines) and 36 new `conn.*` / `chat.*` / `vid.*` / `mtc.*` keys in both `en` and `ar` |
