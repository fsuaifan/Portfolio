# Mesharah — Phase 1: Auth, Role Routing & Data Scoping

**Branch:** `phase-1` (branched from `main` at `691e270`)  
**Modified File:** [`index.html`](./index.html)

Phase 1 establishes strict authentication, role-based navigation and route guards, and mentor workspace scoping so Guest, Student, and Mentor sessions are cleanly separated.

---

## Summary of Changes

| Part | Commit | Focus | Key Changes |
| :--- | :--- | :--- | :--- |
| **Part 1.1** | `fea490d` | Strict Login & Sign-Up Validation | Password verification, duplicate/missing account checks, clean login UI, student-only mentor selection |
| **Part 1.2** | `416f427` | Role-Based Redirects & Guards | Direct post-login routing to `#mentor`, `#student`, or `#input`; route guards in `show()`; mentor-safe `#home` |
| **Part 1.3** | `7f68b0c` | Role-Aware Top Navigation | `data-roles` filtering in `#main-nav` and `renderHeader()` |
| **Part 1.4** | `c279bd5` | Scoped Mentor Workspace | Mentor-owned courses/tips/tasks, scoped stats, `#mt-student-scope` filter |

---

## Detailed Breakdown

### Part 1.1 — Strict Login & Sign-Up Validation (`fea490d`)
* **Login UI Cleanup (`#screen-login`, `renderLoginScreen()`):**
  * Removed 1-click temp login panels, live login log table, and pre-filled `"1234"` password defaults.
  * Hid `#auth-name-wrap` during `login` mode and required `#auth-name` only in `signup` mode.
  * Added an accessible inline alert element (`#auth-error`, `role="alert"`) and `setAuthError()` helper, plus mode-appropriate `autocomplete` (`current-password` / `new-password`).
* **Auth Validation (`#auth-form` submit handler, `findUserByEmail()`, `completeAuthSession()`):**
  * **Login mode:** Requires an existing account in the selected role (`DB.students` or `DB.mentors`) and verifies `existing.pass === pass`. Unknown emails no longer auto-create accounts; emails registered under the opposite role display a hint to switch tabs.
  * **Sign-up mode:** Requires full name, password $\ge 4$ characters, blocks duplicate emails across both students and mentors, and validates required mentor fields (`#signup-title`, `#signup-location`, `#signup-skills`, `#signup-bio`).
* **Role-Gated Mentor Selection:**
  * `renderMentorCardHTML()`, `bindMentorCardButtons()`, and `renderMentorship()` now require a logged-in `student` session before choosing a mentor, prompting guests/mentors to sign in as a student.

### Part 1.2 — Role-Based Landing Redirects & Screen Guards (`416f427`)
* **Post-Auth Routing (`completeAuthSession()`):**
  * Removed forced `setHeroView(true)` during login/signup.
  * Redirects **Mentor** logins/sign-ups directly to `#mentor`, returning **Student** logins to `#student`, and new **Student** sign-ups to `#input`.
* **Route Guards (`show()`):**
  * Defaults empty/unknown hashes to `#mentor` for mentors and `#home` for guests/students.
  * Blocks logged-in mentors from student workflow screens (`input`, `gap`, `mentorship`, `task`, `reward`, `student`) and redirects them to `#mentor`.
  * Redirects logged-out guests from `task` and `reward` to `#login`.
* **Mentor-Safe Homepage (`renderHome()`):**
  * Forces hook view and hides `#toggle-view` and `#home-courses-tips-panel` when a mentor views `#home` so student progress trackers are not shown to mentors.

### Part 1.3 — Dynamic Role-Aware Top Navigation (`7f68b0c`)
* Added `data-roles` attributes to all links in `#main-nav` and updated `renderHeader()` to filter navigation items by `DB.session.role`:
  * **Guest:** `Home`, `Career Plan`, `Mentorship`, `Login / Sign Up`
  * **Student:** `Home`, `Student Page`, `Career Plan`, `Skill Gap`, `Mentorship`, `Action`, `Reward`, `Switch Account`
  * **Mentor:** `Mentor Workspace`, `Switch Account`

### Part 1.4 — Scope Mentor Workspace to Logged-In Mentor (`c279bd5`)
* **Mentor-Owned Content & Stats (`renderMentorPage()`):**
  * Filtered `#mt-courses-list`, `#mt-tips-list`, `#mt-tasks-list`, and dashboard counters (`#mt-stat-students`, `#mt-stat-courses`, `#mt-stat-tips`, `#mt-stat-pending`) to items owned by or targeting `mt.id`.
  * Scoped `.del-course-btn`, `.del-tip-btn`, and `.del-task-btn` handlers to `mentorId === mt.id`, clearing dangling `requiresCourseId` links when a course is deleted.
* **Student Review Scoping (`renderMentorStudentList()`):**
  * Added `#mt-student-scope` (`All Students` vs. `My Mentees & Reviews`), prioritized pending submissions assigned to `mt.id`, and labeled assigned students with `✓ Your Mentee`.

---

## Verification
* JavaScript syntax verified via `node --check` on the embedded `<script>` (`exit code 0`) after each part.
* Verified all auth and mentor workspace DOM element IDs exist with zero missing targets.
