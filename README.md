# Mesharah — Phase 2: Core Workflow Integrity & Validation

**Branch:** `phase-2` (branched from `phase-1` at `c279bd5`)  
**Modified File:** [`index.html`](./index.html)

Phase 2 replaces placeholder demo shortcuts with genuine workflow validation across readiness scoring, deliverable reviews, CV skill matching, course prerequisites, and multi-mentor enrollment.

> **Base Branch:** Builds on [`phase-1`](../../tree/phase-1) (strict login/signup validation, role-based routing & guards, dynamic role-aware navigation, and mentor-scoped workspace).

---

## Summary of Changes

| Part | Commit | Focus | Key Changes |
| :--- | :--- | :--- | :--- |
| **Part 2.1** | `1b25223` | Honest Readiness Scoring | Separated baseline/CV coverage (`coveragePct`) from mentor-verified readiness (`pct`, `verifiedPct`) |
| **Part 2.2** | `3124754` | Submission Validation & Review Queue | Required deliverable file/note/link, queued `"Pending Review"` submissions, removed 1-click self-verify bypass |
| **Part 2.3** | `4b54b7b` | Client-Side CV Parsing & Matching | Keyword extraction from `.txt`/`.md` uploads & pasted `#cv-text`, interactive `#input-skill-checks` confirmation |
| **Part 2.4** | `60a7aec` | Course-Open Tracking & Multi-Mentor Access | Multi-mentor `chosenMentorIds[]`, `openedCourses[]` tracking before course completion, shared `renderCourseListInto()` |

---

## Detailed Breakdown

### Part 2.1 — Honest Readiness Scoring (`1b25223`)
* **Readiness Calculation (`computeReadiness()`):**
  * Computes `coveragePct` (baseline + CV + verified skills divided by `required.length`), `verifiedPct` (mentor-verified skills divided by `required.length`), and weighted `pct` (50% credit for unverified covered skills, 100% once mentor-verified).
* **Screen Readouts (`renderHome()`, `renderGap()`, `renderReward()`, `renderStudentPage()`):**
  * `#gap` displays exact `coveragePct` alongside mentor-verified count so baseline skills are no longer reported as `0%`.
  * `#home`, `#reward`, and `#student` display weighted readiness with clear counts of covered vs. verified skills.

### Part 2.2 — Real Submission Validation & Pending Review Queue (`3124754`)
* **Deliverable Validation (`#screen-task`, `setTaskError()`, `handleTaskSubmit()`):**
  * Added `#task-error` (`role="alert"`) and enforced that submissions include either an uploaded file (`#work`), a valid HTTP(S) portfolio link, or at least 15 characters in `#work-note`, while also checking course prerequisites in JS.
* **Pending Review Workflow (`submitTaskForReview()`, `renderMentorStudentList()`):**
  * Replaced `completeTaskForStudent()` (which previously auto-verified on submit) with `submitTaskForReview()`, creating submissions with `status: "Pending Review"` and redirecting to `#student`.
  * Skills are only added to `verifiedSkills` and `completedTasks` when approved by a mentor in `renderMentorStudentList()` (which now displays uploaded `fileName` details and updates `matchedSub.taskId`).
* **Removed Self-Verify Bypass (`renderMentorship()`):**
  * Removed the `.ms-complete-task-btn` 1-click completion button and added `⏳ Pending Review` status badges for tasks awaiting mentor feedback.

### Part 2.3 — Client-Side CV Parsing & Skill Matching (`4b54b7b`)
* **Keyword Extraction (`SKILL_KEYWORDS`, `extractSkillsFromText()`):**
  * Added keyword/synonym matching for all `TRACKS` skills across `.txt`/`.md` uploads (via `FileReader`) and the new `#cv-text` summary input on `#screen-input`.
  * For binary `.pdf`/`.doc`/`.docx` files without plain-text keywords, `#cv-status` prompts users to paste CV text or confirm skills manually rather than faking extraction.
* **Skill Confirmation & Labeling (`renderInputSkillCheckboxes()`, `populateMajorJobSelects()`, `renderGap()`):**
  * Added `#input-skill-checks` checkboxes synced to `#major` / `#job` selection so students can review detected skills before generating their roadmap.
  * `#gap-have-list` distinguishes `CV Matched`, `Baseline`, and `Mentor Verified` skills.

### Part 2.4 — Course-Open Tracking & Multi-Mentor Access (`60a7aec`)
* **Multi-Mentor Enrollment (`getChosenMentorIds()`, `isMentorChosen()`, `enrollMentor()`, `leaveMentor()`):**
  * Replaced the single-mentor `chosenMentorId` lockout with `chosenMentorIds[]` (backward-compatible with `chosenMentorId`) across `createSeedData()`, `renderMentorCardHTML()`, `bindMentorCardButtons()`, `renderHome()`, `renderMentorship()`, `renderStudentPage()`, `renderMentorPage()`, `renderMentorStudentList()`, and `#task-mentor-select`.
  * Students can view any mentor's recommended courses and tips on `#mentorship` and enroll with multiple mentors simultaneously.
* **Course-Open Verification (`isCourseOpened()`, `markCourseOpened()`, `toggleCourseDone()`, `renderCourseListInto()`):**
  * Extracted shared `renderCourseListInto()` used by both `#mentorship` and `#student`.
  * Tracked `openedCourses[]` when students click `Open Course` / `Take Required Course`, disabling `Mark Completed` / `Mark Course Done to Unlock` until the course link is actually opened.

---

## Verification
* JavaScript syntax verified via `node --check` on the embedded `<script>` (`exit code 0`) after every part.
* Verified removal of instant self-verification (`completeTaskForStudent`) and 1-mentor lockout strings, plus presence of all new CV, task validation, and course-open DOM elements.
