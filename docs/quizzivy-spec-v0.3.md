# Quizzivy — Frontend Portal & Data Model Specification

**Version:** 1.3 · **Owner:** Thuong · **Audience:** AI coding agent + future contributors
**Scope:** the web app (the teacher's, the Admin's and the student's consoles), the landing site, the rules the Go server enforces for them, and the PostgreSQL data model. The API contract is `api/openapi.yaml`, published from `Quizzivy/sdk`; §15 says what its operations are for, and where the two differ the contract wins and §15 is corrected.

**Changes since v1.2**

v1.2.2, marking beside late answers, and one name for a test.

- Quizzivy/web#313 §5.2 §9 A sign-out removes only that student's unsent answers from the browser. Another student's stay until that student is back; past seven days they go when somebody else signs in or out there.
- Quizzivy/api#209 §9 A mark counts only for the answer it was given to. When a late answer is accepted in its place first, the save is refused and the teacher's page reads the answer again, without the mark. The comment they typed stays, unless the late answer was given one already.
- Quizzivy/sdk#70 §8 The activity log and the data export say "đề thi" for a test, as the rest of the app does.
- Quizzivy/web#287 §8 A question's title in a list, an outline or a search result is plain text, without its Markdown marks.
- Quizzivy/web#329 §8 In the grading queue a notice stays clear of the card's buttons. One of them asks for Save & next and used to lie on it.

**Changes since v1.1**

v1.2.0, telling of what fails in silence (`docs/plan/82-after-v1.md`, *Running the service*).

- T-OPS.3 (Quizzivy/infra#42) §8 §13.8 The Admin Overview says how many addresses email does not reach, names the newest with what its message was for, and opens that account.

**Changes since v1.0**

v1.1.0, the first five tasks for the pilot with one class (`docs/plan/82-after-v1.md`).

- T-V11.4 (Quizzivy/api#191) §8 §9 §13.3 §15 A teacher who moves, cancels, restores or adds a session, or changes a repeating one, chooses whether to tell the class and may add a short note. The class is told in the app at once and in one email ten minutes after the first change.
- T-V11.5 (Quizzivy/api#192) §8 §9 §13.3 §15 The notices that come with time are written for everyone, not only for the person who opens the app. A test that opens is emailed. Eleven switches instead of eight, and a notice opens the thing it is about. `join_codes.rotated` leaves the contract.
- T-V11.14 (Quizzivy/api#193) §8 §9 §13.3 §15 A student is told when a test's dates move, when it is reopened or deleted, when they missed it, when they get more time, a reset or a voided attempt, when a mark changes, when a class gets a course and when a teacher adds them to a class or removes them. At most three notification emails a day reach a student; the rest come in one the next morning.
- T-V11.8 (Quizzivy/api#187) §8 §11.1 §11.2 §11.3 §11.6 A recording may be 95 MB and 45 minutes. Its link lasts as long as it plays, a link renewed in the middle of a play neither stops it nor spends another, and the assignment wizard says when a test's recordings outlast its time limit.
- T-V11.2 (Quizzivy/web#268) §8 §9 §13.3 §15 An answer typed offline that reaches the server after the paper's time ran out is kept beside the marks instead of being dropped. The student is told which questions it concerns, and a teacher who may grade reads the answer with its times and may let it count, which is audited.

**Changes since v0.129**

R11, v1.0.0 (`docs/plan/81-r11.md`): the hardening before 1.0, and this document read against what runs.

- Quizzivy/web#4 §5.2 §5.4 A sign-out signs out the browser's other tabs of that host, once the server has answered it.
- T-R11.2 §5.9 The landing site has a picture for when its link is shared, and the app's two hosts answer `X-Robots-Tag: noindex`.
- T-R11.10 §6.5 §14 Every limit is driven past each of its windows by a test, which found `Retry-After` rounded down; it is rounded up. What each open operation tells a stranger is written down in a file a test compares.
- T-R11.11 §12 §14 Every page is scanned against WCAG 2.2 A and AA in both themes, and an attempt, a flashcards session, the gradebook and the Landing are walked by keyboard alone.
- T-R11.12b §2 §14 Each route has a budget for the JavaScript it downloads.
- T-R11.13 T-R11.15 §8 §9 §12 The Vietnamese strings were read through and corrected, and every route was opened at 360 and 1280 px loaded, loading, failing and empty: a date in another year names its year, a score takes a comma, a course's tests name their course in the assignments list, and every page names the browser's tab.
- T-R11.16 to T-R11.23 §5.4 §6.2 §8 §9 §12 Eight changes from the review of the design before 1.0 (Quizzivy/web#291): a page that did not load says why, a page change shows at once, something removed says so inside the app, a new test opens ready to write in, an answer is graded on one card, Home says what today holds, a class's page leads to its work, and six gaps in signing in and joining are closed.
- T-R11.14 The document read against the code and the contract. Written in: the four addresses (§2, §4), the consultation requests on the Landing, in the Admin console and in the database (§6.5, §8, §9.1, §13.3, §15), the Landing's type scale and breakpoints (§12), the operations of the contract §15 had left out, and the releases as they shipped (§16). Corrected: what the text still called pending, not yet enabled or for a later release and has shipped (§1, §7, §11.5, §12, §16), the repository's layout (§3), and where the nightly sweep runs (§13.3).

**Changes since v0.128**

R10, Learn (`docs/plan/80-r10.md`): word lists and flashcards, courses and lessons, and video as a media kind.

- T-R10.1 T-R10.3 T-R10.7 T-R10.8a T-R10.8b T-R10.10 §13.3 The ten Learn tables, `assignments.course_lesson_id`, and the word list and the course as two more kinds of `content_shares` (`00183` to `00205`, `docs/plan/20-data-model.md` §62 and §72 to §74).
- T-R10.2 §11.6 Video is a media kind: MP4, at most 95 MiB and 30 minutes, one long upload at a time.
- T-R10.4 T-R10.5 §7 §7.4 §15 Word lists, words, their import, their classes, and the review schedule: when a word is known, how a word is going, the day's new words and the days in a row.
- T-R10.6 §13.3 §15 The daily practice reminder, an eighth switch, in the app only.
- T-R10.8a T-R10.8b T-R10.9 §7 §7.5 §15 Courses, units and lessons of five kinds, the release rules, the lesson gate on `startOrResumeAttempt` (`409 LESSON_LOCKED`), progress, and who needs a look. A test lesson is delivered as an assignment that the course manages and that stays out of Coming up, the calendar and Insights.
- T-R10.10 §8 §15 Word lists and courses are shared and copied as tests and question sets are. A course shared with a teacher lets them read and assign what it uses, never edit it.
- T-R10.13 T-R10.14 T-R10.22 §8 The teacher's Courses, a course's units, classes and progress, the lesson editor, and word lists and courses in Shared with me.
- T-R10.12 §8 §15 The teacher's Vocabulary pages, and "Tạo từ văn bản" (`generateWords`), which asks the AI assistant for words from a text.
- T-R10.15 T-R10.16 T-R10.17 T-R10.18 §9 The student's Learn, Course, Lesson and Flashcards pages, and the Practice card on Home.
- Quizzivy/web#255 §8 The Media library holds videos as it holds audio and images: a Video tab, a video kind in its upload (MP4, at most 95 MiB and 30 minutes, sent again when the server is busy with another video), a video's own limits when it is replaced, its storage beside audio and images, and a card that shows its first frame and plays it. "Choose from Media" filters on Video, and where a question or a word picks a file it offers no video.

**Changes since v0.127**

Attachment previews (Quizzivy/web#222, the approved proposal `Message Attachment Preview.dc.html`, decided by Thuong on 2026-12-17 with every default).

- Quizzivy/web#222 §15 `MessageAttachment.preview` is `{width, height}` (each 1 to 640) or null, always present: the size of a JPEG the server made from a PNG or JPEG, never cropped, at most 640 pixels on its long side, upright and laid on white. `getStaffMessageAttachmentUrl` and `getStudentMessageAttachmentUrl` take `variant=original|preview` (default `original`): `preview` signs that JPEG as `{name}-preview.jpg`, for the same readers, and answers 404 when the file has none; an unknown variant answers 400 (Quizzivy/sdk#51, Quizzivy/api#144).
- Quizzivy/web#222 §13.3 §13.5 `00182` adds `message_attachments.preview_key`, `preview_width`, `preview_height` and `preview_tried`, a check that keeps the three preview columns together and within 640, and grants the app role `UPDATE` on those four columns alone (`docs/plan/20-data-model.md` §71, D-88). A picture over the server's decode budget is accepted with no preview; the daily housekeeping's `message_attachment_previews` step tries, once each, the pictures sent before previews existed.
- Quizzivy/web#222 §8 §9 A thread shows a message's file by its kind, for staff and students alike: a picture as its preview in the bubble, at most 280 × 320 (232 × 280 on a phone), its box reserved before it loads; a PDF as its first page above its name; an audio file as an inline player; any other file, and a picture with no preview, as the chip. A picture opens the viewer, near-black in both themes, which zooms, pans, steps through the thread's pictures and offers Download; a PDF opens the in-app PDF viewer. pdf.js is loaded only when a PDF is shown (DG-234).

**Changes since v0.126**

- Quizzivy/web#199 §8 The Gradebook's export toast names the file the browser saved, under the server's name (for example "Đã xuất gradebook-ielts-6-5-evening-term-3.csv"), and "gradebook.csv", ".xlsx" or ".zip" only when the server gives none (decided by Thuong on 2026-12-17).

**Changes since v0.125**

- Quizzivy/web#208 §8 The Gradebook and Reports pick a class the same way, whatever the number of classes: one class is its name with the graduation cap and nothing to press; two or more are one button with the cap and the whole name, whose list searches from eight classes; and an archived class opened by its address is named, marked "Đã lưu trữ" and listed last. The Gradebook's tabs and the select from the sixth class are retired, and Reports' class menu moves below the title (`R9 One Class Picker.dc.html`, approved by Thuong on 2026-12-16).

**Changes since v0.124**

- Quizzivy/api#127 §5.4 §15 In the teacher workspace an Admin's lists and aggregates hold only the classes the Admin teaches, like every teacher's: the classes, students, attempts, the grading queue, the gradebook's tabs, Reports and the export across classes, the calendar, Attendance, the class channels and "Students in my classes". One class, assignment or attempt named by id still opens under `scope.all`, and the centre-wide lists stay in the Admin console (O-R5.5, decided by Thuong on 2026-12-16).

**Changes since v0.123**

R9, insights (`docs/plan/79-r9.md`): an assignment's gradebook category and weight, the teacher's Gradebook with its CSV and Excel export, Reports, and the student's Grades. T-R9.12 records the release's tasks below; the release PR numbers the version (§18).

- T-R9.1 §7 §15 An assignment has `gradebook: GradebookSettings {category: test | homework, weight: 0..100}`, always answered on `Assignment` and optional on `AssignmentInput`: a create without it counts as `test` with weight 10, and an update without it keeps the stored values, so a v0.15.x tab cannot reset a weight. It is editable at any time, while the assignment is open or has attempts too: it is not in the "Test & timing" lock (DG-65). Duplicate copies it, and the data export's `assignments.csv` gains `gradebook_category` and `gradebook_weight`. The weight is the source of truth; a category's share of a term is derived, never stored (Quizzivy/sdk#43, Quizzivy/api#113).
- T-R9.1 §13.3 `00181` adds `assignments.gradebook_category` (`test` or `homework`, default `test`) and `assignments.gradebook_weight` (`smallint`, 0 to 100, default 10), each check added `NOT VALID` and validated in the same file (`docs/plan/20-data-model.md` §70, D-87). Every assignment made before R9 reads "test, weight 10", so the Final starts as a plain average.
- T-R9.2 §15 `getGradebook` (`GET /teacher/gradebook`, `teaching.grading`): one class's gradebook for one term, a page of students at a time; its counted attempt, Final and term rules are §8's. Another teacher's `classId` answers 404 (Quizzivy/api#114).
- T-R9.2 T-R9.3 T-R9.7 §8 §15 `allTerms=true` on `getGradebook` and `exportGradebook`, added after the plan: every published assignment that targets the class is a column whatever term holds its close, `termId` is ignored, `term` is null, and the Final is renormalised over all of them. The term menu's "Tất cả học kỳ" reads it (Quizzivy/sdk#45, Quizzivy/api#118).
- T-R9.3 §15 `exportGradebook` (`GET /teacher/gradebook/export`, `teaching.grading`): one class as a CSV, every class as a ZIP of CSVs, or an Excel workbook with a sheet per class; formula-like text escaped in both formats; at most 40 classes, 200 columns and 20,000 cells a class, else `422 EXPORT_TOO_LARGE`; 10 files a minute per caller (Quizzivy/api#115).
- T-R9.4 §15 `getReports` (`GET /teacher/reports`, `people.students.read`): four KPIs with their deltas, the weekly average, skills and the watch list over one class or every class, for 4, 8 or 12 weeks or the current term (`422 NO_CURRENT_TERM` without one); the definitions are §8's (Quizzivy/api#117).
- T-R9.5 §9 §15 `getStudentGrades` (`GET /app/grades`, `learning.take_tests`): the student's own results, one item per assignment, newest first, paged by `before`; a score only where the review policy shows it now, and a class the student is not in answers 404 (Quizzivy/api#116).
- T-R9.6 §8 The wizard's Schedule step gains the Gradebook group ("Tính là": Bài kiểm tra or Bài tập; "Trọng số": 0 to 100 in steps of 5), the aside a Gradebook line, and the assignment's Settings tab a Gradebook card, editable while the assignment is live (DG-93, Quizzivy/web#196).
- T-R9.7 §8 The Gradebook (`/teacher/gradebook`) and its Export dialog; the sidebar's Insights group; the palette's Gradebook; Students' "View results" (DG-93, DG-83, Quizzivy/web#197).
- T-R9.8 §8 Reports (`/teacher/reports`) with its class and range menus in the address (DG-70, DG-83, Quizzivy/web#195).
- T-R9.9 §9 Grades (`/grades` on the student host) and its tab in the bar; Home's Recent results show the newest three (DG-81, DG-97, Quizzivy/web#194).

**Changes since v0.122**

F2, messaging to any student and between colleagues (`docs/plan/77g-f2-messaging.md`), a release outside the train that the owner asked for: every staff member who opens the teacher workspace may write to any enabled student, a student still writes first only to their own teachers and replies in any thread a staff member started, and two staff members have a direct thread of their own. T-F2.10 records the release's tasks below; the release PR numbers the version (§18).

- T-F2.1 T-F2.3 §8 §15 Staff write to any student. A staff member may read a direct thread with a student they have a thread with, or with any account that passes the student predicate and is not anonymised, never themselves; a post also needs the account enabled. Teaching the student, a tie (`messaging_ties`) and having created the account no longer decide it, and `scope.all` plays no part, so an Admin gains nothing a teacher lacks. A disabled account with no thread, a staff account with no thread, an anonymised account and the caller answer 404; a disabled one with a thread is readable and a post to it answers 409. The thread is always the caller's own: teacher B naming student S reads B's thread with S, never A's, and an Admin reads the Admin's own (D17). `StudentRow.canMessage` and `ClassMember.canMessage` are true for every enabled student.
- T-F2.1 T-F2.3 §15 `StaffThread` and `StaffDirectThreadPeer` carry a required `otherClassNames`: the names of the student's current classes that are not archived and that the caller does not teach, never an id (`[]` on a class row). The list's search lists, after the threads, up to 20 enabled students with no thread whose names, or the names of whose current classes, match.
- T-F2.1 T-F2.3 T-F2.4 §15 `listMessageRecipients` (`GET /teacher/messages/recipients`, `workspace.teacher`), the New message picker. `audience=students` lists every student a post would reach; `audience=colleagues` every enabled account that opens the teacher workspace and is not a student, an anonymised account or the caller. `q` matches the name accent-insensitively. For students one filter at most: `mine=true` (any current class in the caller's class scope), `classId` (one class in the caller's class scope; another answers 404 as a missing one does) or `inNoClass=true`; two filters, a students' filter with `audience=colleagues`, or a cursor the list did not give answer `400 VALIDATION_FAILED`. Rows (`MessageRecipient`: id, name, photo, `classNames` the caller's current classes, `otherClassNames` the rest, `roleName` and `roleBuiltinKey` for a colleague, `threadExists`, `canPost`) are under `recipients`, ordered by name then id and paged by an opaque `nextCursor`; a cursor naming an account the audience does not list ends the list. Never an email, a username, a result or a teacher's name. 60 a minute per user.
- T-F2.1 T-F2.4 §15 Colleague threads under `/teacher/messages/colleagues`, all `workspace.teacher`: `listColleagueThreads` (`{threads}`; with `q`, up to 20 colleagues with no thread as `candidate` rows), `getColleagueThread` (`{colleague, messages, nextBefore, latestId}`, no `contextEvents`, no "Seen by"), `postColleagueMessage` and `markColleagueThreadRead`. `{colleagueId}` is the new `x-resource` kind `messaging-colleague`: a colleague the caller has a thread with, or any enabled account that opens the teacher workspace and is not a student. One thread per pair, made by the first post; readable by its two members only, `scope.all` opening none. A disabled colleague with no thread answers 404; with one, the thread is readable and a post answers `409 MESSAGING_NOT_ALLOWED`, as it does for a colleague who no longer opens the workspace, whose row still reads `disabled: false` with `canPost: false`. Posts are limited to 30 a minute and 500 a day apart from posts to students; the list and the thread to 60 a minute, with a documented 429 (Quizzivy/sdk#40). A colleague's role is shown by `roleName`, or localised from `roleBuiltinKey` for a built-in role; never an email. Not audited.
- T-F2.4 §15 Files in a colleague thread: either side attaches, through R7's upload, types and size. The staff download decides by the thread's kind: a direct thread admits its staff member, a colleague thread its two members, a channel its readers, and the uploader while unsent; anyone else, an Admin included, gets 404, and the student download refuses a colleague thread's file.
- T-F2.4 §15 Counts and notices: `TeacherSummary.unreadMessages` adds the colleague threads past the caller's pointer. A colleague's message rings the other member as `message.received` under R7's key `msg:{conversation}`, its target `{route: messages, colleagueId}` (`NotificationTarget.colleagueId`, never beside `studentId`), with no `className`. Its email is the same switch, wait and dedupe as a student's thread, names the sender and no class, never the body, and links to `/teacher/messages/colleagues/{colleagueId}`.
- T-F2.2 §13.3 `00180` adds `kind = 'colleague'` to `conversations`, with `colleague_low_id` and `colleague_high_id` (the smaller uuid first, `RESTRICT`), the checks that keep each kind's columns apart, one thread per pair by a partial unique index, and `SELECT` on the pair for `quizzivy_maintenance`; its Down refuses while a colleague thread exists (`docs/plan/20-data-model.md` §69, D-86). Deleting a user with a colleague thread answers `409 RESOURCE_REFERENCED` with `referencedBy: messages`.
- T-F2.5 §15 The data export's `messages_summary.csv` writes a colleague thread as kind `colleague` with its two members in `colleague_a_id` and `colleague_b_id`, two columns appended at the end of the row so R7's keep their positions, and still no body, file name or attachment; `README.txt` says so in vi and en. D16's anonymisation deletes an account's colleague threads with its direct ones, in one transaction.
- T-F2.6 §8 New message ("Tin nhắn mới") at the head of staff Messages opens a picker of students and colleagues, with a search and, for students, a filter (all, my classes, one class, in no class), paged on scroll. A row shows the name, the photo and the student's current classes, the caller's first, or "Chưa vào lớp nào", and "Đã có cuộc trò chuyện" when a thread exists; a row opens that thread, or the empty one with the composer focused. A student's sub-line is "Học viên cũ", else the caller's classes, else `otherClassNames`, else "Chưa vào lớp nào"; Details for a student the caller does not teach says so in one sentence and links nothing.
- T-F2.7 §8 A fourth tab, Colleagues ("Đồng nghiệp"), and colleague threads in All, merged with the other rows by `lastMessageAt`; `/teacher/messages/colleagues/:colleagueId` opens a thread, which polls, pages, sends, retries and attaches as a student's does, with the colleague's role under the name, no attempt cards and no "Seen by". The composer follows `canPost`: for a colleague who is disabled or no longer opens the workspace it is replaced by R7's sentence. The bell's item opens the colleague thread.
- T-F2.8 §9 A student's direct row and thread header read "Giáo viên của trung tâm" ("Teacher at the centre") for a staff member who does not teach them and never did, an Admin included, with no role shown; "Giáo viên cũ" and "Giáo viên của bạn · {classes}" stay. No `/app/*` field changed.

**Changes since v0.121**

R8, schedule (`docs/plan/78-r8.md`): weekly class sessions with per-date changes, the teacher's Calendar, attendance with a "this term" rate, terms kept by admins, and a class's schedule and room derived from its sessions. T-R8.17 records the release's tasks below; the release PR numbers the version (§18).

- T-R8.1 §15 `updateQuestion` requires `expectedUpdatedAt` (R7's contract step): a body without it answers `400 VALIDATION_FAILED` from the contract's validator, and the handler adds no check.
- T-R8.2 §13.3 `00175` to `00178` add `terms`, `class_session_series`, `class_sessions` and `attendance_marks`, each a new empty table (`docs/plan/20-data-model.md` §68, D-82 to D-85). A series occurrence has no row until it is changed or marked; a class's series and sessions cascade with it, and a mark restricts it, so deleting a class with attendance, or a user with a mark, answers `409 RESOURCE_REFERENCED` with `referencedBy: attendance`, the enum's new value; a user who created a term, a series or a session answers `owned_content`.
- T-R8.2b §13.3 `00179` drops `00167`'s two deferred fill triggers for `messaging_ties` and their functions, the contract step D-78 promised: every binary since v0.14.0 writes its own ties in the transaction that enrols a student or changes a class's teacher. The table and its rows stay; F2 (`docs/plan/77g-f2-messaging.md`) decides what becomes of it. The dev seeds write a member's tie with the membership.
- T-R8.3 §8 §15 Terms (DG-93): `listTerms`, `createTerm`, `updateTerm` and `deleteTerm` under `/admin/settings/terms`, `system.settings.write`. A term is a name and two inclusive dates; terms never overlap, and an overlap answers `409 TERM_OVERLAPS` naming the other term, from the database's exclusion constraint. `state` (current, upcoming, past) is read in the caller's zone. Each write is audited (`term.created`, `term.updated`, `term.deleted`); a write that changes nothing writes no row.
- T-R8.4 §15 Weekly series, one-off sessions and per-date changes under `/teacher/classes/{id}/sessions`, `/teacher/sessions/{sessionId}` and `/teacher/session-series/{seriesId}`, `teaching.classes.write`. A session id is opaque: a one-off's uuid, or `{seriesId}.{yyyymmdd}` for an occurrence. Editing a repeating session splits it from a date on and never rewrites the past; ending one refuses a last date before yesterday or after the current end, removes the series only when it has not begun, and answers `409 SESSION_HAS_ATTENDANCE` when a later occurrence has attendance. A request that changes nothing writes nothing. Audited as `session.*` and `session_series.*`.
- T-R8.4 T-R8.6 §15 A session of an archived class that starts at or after the class's archiving does not exist for any read or write: it is left out of every list and a write to it answers 404. Earlier sessions keep their attendance, and restoring the class brings the later ones back. Only `createClassSession` answers `409 CLASS_ARCHIVED`.
- T-R8.5 §8 §15 `getCalendar` (`GET /teacher/calendar`, `workspace.teacher`): the caller's sessions, cancelled ones included, the opens and closes of the assignments they reach on each assignment's own window, and the terms that end on or after `from`. `to` is exclusive and 1 to 42 days after `from`.
- T-R8.6 §8 §15 Attendance (`teaching.attendance`): the list of started sessions with the count of those not marked, a session's register with each student's rate, and the save. Present, late or absent; unmarked is no row and is left out of the rate, and late counts as attended. The rate is a whole percent rounded half up, over the current term in the teacher's zone or, with no term, every session, and null when nothing is counted. A save is taken from 15 minutes before a session starts, never on a cancelled one, and writes one `attendance.saved` row, none when nothing changed; a note's text never enters the audit log.
- T-R8.7 §6.5 §15 `schedule` (`{slots, label}`) and `room` on `Class`, `ClassListItem`, `AdminClassRow` and `MyClass` are derived: the slots from the series active today or later, one per weekday and start time, at most 14; the room is the class's own, else the one room every active series shares, else none. An archived class's schedule is its label and its own room. `ownRoom` on the teacher's `Class` and `ClassListItem` is the stored room, which Edit class reads. `POST /join/preview` returns exactly five keys, adding `schedule` and `room`, with the leak review in its PR (Quizzivy/api#86).
- T-R8.8 §9 §15 `getStudentWeek` (`GET /app/week`, `learning.take_tests`): the student's ISO week in their zone, with the sessions of the classes they are a member of now, archived classes left out, and the assignments due for them from their open and upcoming lists; a flexible assignment's `durationMinutes` is null. No count, member, attendance or other student.
- T-R8.9 §8 §15 The dashboard's `today` holds the actor's sessions of the day, cancelled ones left out, beside the assignment items, at most 40. The weekly summary email gains a line per class from last week's marked sessions, "{class}: attendance {rate}% across {n} sessions" / "{class}: chuyên cần {rate}% qua {n} buổi", left out when none was marked.
- T-R8.10 T-R8.11 §8 The teacher's Calendar (`/teacher/calendar`): the week grid, the phone agenda, New session, and the session popover with its per-date and repeating-session actions (DG-92).
- T-R8.12 §8 Attendance (`/teacher/attendance`), and a class's Attendance tab with the register (DG-92, DG-198).
- T-R8.13 §8 Admin › System settings › Terms (`/admin/settings/terms`, DG-93).
- T-R8.14 §6.2 §8 Every class surface formats its schedule through `lib/i18n/schedule.ts`: "T2 · T4 · T6, 18:00 · Phòng 2", else the free-text label, else "Chưa có lịch học" / "No schedule yet". Edit class shows a derived schedule read-only with "Đổi trong Lịch", which opens the Calendar at the class's next session, and prefills Room from `ownRoom`. The dashboard's Today lists the day's sessions with their room, a started one linking to its register. The join card on `/join` and in the Join dialog carries the schedule and the room, and never a count (DG-02); the web pins the preview's five keys.
- T-R8.15 §9 The student's This week (`/week` on the student host) and each Classes card's timetable line; Classes gains "Tuần này".

**Changes pending (next release)**

- §10.2 Fullscreen is left on every way out of the paper and entered again on every way in (the owner, 2026-11-17): the × and any navigation away leave it, as a submit of any kind already did; Home's "Tiếp tục làm bài" enters it when the paper asks for it; an intro start the server refuses leaves the fullscreen its click entered (Quizzivy/web#144).

**Changes pending (F1, v0.14.x)**

F1, assignment modes (`docs/plan/77f-f1-assignment-modes.md`), a release outside the train that a teacher asked for: an assignment is strict, as every assignment has been, or flexible, whose deadline is the student's close and where a student may take a break and come back. T-F1.10 records the release's tasks below; the release PR numbers the version (§18).

- T-F1.1 T-F1.3 §7 §15 An assignment has a `mode`, `strict` or `flexible` (`AssignmentMode`). `Assignment.mode` is always answered; `AssignmentInput.mode` is optional: a create without it is strict and an update without it keeps the stored mode. Every assignment made before F1 is strict and behaves as before. Under flexible `durationMinutes`, `maxFocusLoss` and `onLimitExceeded` are still required and stored, and not applied, so a switch back to strict before the open finds them. A duplicate copies the mode. `StudentAssignmentCard`, `StudentAssignmentDetail` and `AttemptSession` carry the mode, the one field F1 adds to a student's payload; `assignmentDefaults.mode` stores the mode a teacher's new assignment starts from.
- T-F1.3 §13.3 §15 Under flexible an attempt's deadline is its student's close, an override's later close included, and no time limit, an override's included, is applied. `schedule.RecomputeDeadlines` uses the same rule, so an extension, a later close, a reopening or an override moves a flexible attempt in progress to its student's new close, and never earlier: closing early never cuts an attempt in progress, which keeps the deadline it has. `extendAttempt` still moves one attempt's deadline, past the close too.
- T-F1.3 §15 The mode locks with the time limit: changing it answers `409 ASSIGNMENT_LOCKED` while the assignment is open or once any attempt exists; before the open, with no attempt, it is accepted.
- T-F1.3 §13.9 A flexible start is refused only while a maintenance window is under way, never because one is scheduled ahead. Scheduling a window moves a strict attempt's deadline by its length, as before; a flexible attempt's deadline becomes the latest of itself, moved by the window's length when it falls inside the window (a teacher's extension past the close included), and its assignment's and its override's closes as the same statement moves them, so it moves by less than the window's length when only the assignment's close falls inside the window and an override's later close was the student's close. It never moves earlier. A window already scheduled moves a flexible attempt the same way when the attempt starts after it was scheduled, or when a writer moves its deadline after that (an extension, an update, a reopening or an override of the assignment, or `extendAttempt`): the rule is applied window by window, the earliest first, so the attempt ends where it would have if it had been running when each window was scheduled, and each move through a window is audited as `attempt.extended` with the reason `maintenance` and the window's id, as the writer. A strict start and a strict writer are unchanged.
- T-F1.4 §10.2 §10.4 Integrity under flexible: every signal is recorded as under strict; the first counted absence (`minAwayMs` or more) flags the attempt, whatever the stored `maxFocusLoss` and `onLimitExceeded`; no absence submits or locks the paper, on a save, an events flush or a submit, and the engine's automatic submission never fires. Strict writes what it wrote before.
- T-F1.4 §15 The teacher's notices under flexible: the first flag writes `attempt.flagged` under `flagged:<attemptId>`, as a strict flag does. Each later counted absence on a flagged flexible paper writes it again with the new `focusLost`, under `flagged:<attemptId>:<bucket>`, the bucket being the quarter of an hour on the clock it falls in, so a teacher holds at most one such notice per attempt for each quarter of an hour, which each later absence in it updates and marks unread again; its email, where the teacher's switch sends one, is keyed the same way and goes at most once per quarter of an hour. Events that arrive by the events flush are counted and announced as a save's are. No notification kind is added.
- T-F1.5 §10.4 §10.6 §15 Time on the paper, in both modes: the engine adds up the time the paper is visible and sends it as `activeMs` with its saves and the pagehide beacon. The server credits a save or an events flush with at most the time since that session's previous report plus 5 seconds, only while the attempt is in progress, before its deadline and from its current session. `MonitorRow.activeSeconds` and the attempt review's `activeSeconds` are it in whole seconds, rounded down, and null for an attempt started before F1; no student payload carries it.
- T-F1.2 §13.3 `00174` adds `app.assignment_mode`, `assignments.mode` (default `strict`), and `attempts.active_ms` and `active_reported_at` (both nullable), and grants `quizzivy_maintenance` `SELECT (mode)` on `assignments`; its Down refuses while a flexible assignment exists (`docs/plan/20-data-model.md` §67, D-81).
- T-F1.6 §8 The wizard asks the mode in its Schedule step ("Kiểu làm bài": "Nghiêm ngặt" or "Linh hoạt"). Under flexible it does not ask the time limit, and the Rules step replaces "Rời khỏi bài" and "Khi vượt giới hạn" with one sentence on what is recorded and who is told; fullscreen, copy and paste and the seconds an absence needs stay the teacher's, and the stored time limit and leaving rule are sent unchanged. The Settings tab shows the mode in "Đề và thời gian" and locks it with that group, and once any attempt exists. A flexible assignment carries a "Linh hoạt" chip in the list and on its detail. Settings › Assignment defaults stores the mode.
- T-F1.7 §9 §10.1 §10.2 The student under flexible: the intro's time-limit fact reads "Không tính giờ", its rules say the student may stop and come back, on another device too, before the close, and the start dialog and the line under the button name the close. The engine's timer pill shows when the paper closes until the last hour, then counts down as under strict, and the paper is submitted as `timer_expired` at the close. The header's × is named "Tạm nghỉ" and its dialog is a break; leaving by it records `paper_left`. The strike dialog says the absence is recorded and the teacher told, with no count, and points to the × for a break. Home's resume card counts minutes only in the last hour. The break button is written × (U+00D7), which Be Vietnam Pro draws, and not ✕ (§12); the spec now writes the header's button ×.
- T-F1.8 §8 §10.4 The teacher's roster and attempt sheet show time on the paper and, under it, the time from start to hand-in when that differs; an attempt from before F1 shows the elapsed time as before. The timelines date the first event of each day once an attempt spans more than one, and draw `paper_left` as a break in the neutral weight. Under flexible, Close early says students mid-test carry on until the planned close, and a student's extension says the deadline moves at once and can pass the close.
- T-F1.9 §9 §10.1 §10.4 §10.6 A break returned to in the same tab has its length. The × marks the tab's session as on a break, kept with the event buffer; when the paper is opened again in that session the engine records `paper_returned`, which the teacher's timeline ends the break at and draws no row for. A return in another session writes `resume` on the server as before, and records no `paper_returned`. Web only; the event log is not an enum, so the contract and the server are unchanged.

**Changes pending (R7, v0.14.0)**

R7, collaboration (`docs/plan/77-r7.md`): sharing between teachers, Messages and the email channel. T-R7.25 records the release's tasks below; the release PR numbers the version (§18).

- T-R7.1 to T-R7.8 §1 §8 §13 §15 A teacher shares a test or a question set with other teachers, each recipient getting Can use or Can edit (D4). A question set is a named, ordered selection of the owner's standalone bank questions, made from the bank's bulk bar (DG-90, interim): it holds references, at most 500. A grant (`content_shares`) stores no owner, so R5's transfer moves it without a write. Every read model of shared content carries the caller's `access` (`owner`, `edit`, `use`) and the `owner`. Can use reads the draft and every version, previews and assigns; Can edit also changes the draft, publishes, restores a version as the draft and makes one the default; deleting, archiving, duplicating by reference, deleting a version and sharing stay the owner's. Another teacher's content without a grant answers as a missing id. Stop sharing deletes the grant and nothing else: assignments made under it keep working. A disabled owner's grants stay valid.
- T-R7.5 §8 §15 Co-editing: every write of a test or a bank question records who made it (`updated_by`), and a save based on a revision someone else replaced is refused with `409 STALE_WRITE` naming that person and the time. `updateQuestion` takes an optional `expectedUpdatedAt`, which R8 plans to make required (T-R8.1).
- T-R7.4 T-R7.6 T-R7.7 §8 §15 A draft only references its test's owner's questions: a question a co-editor creates, duplicates or copies into a shared test lands in the owner's bank, created by the co-editor. A co-editor's edit of a bank question that anything else uses (another draft, another set) is a copy for this test or set (copy-on-write, `editTestQuestion`, `updateQuestion?setId=`), decided under the question's lock. Make a copy (`copyTest`, `copyQuestionSet`) gives the reader an independent copy. A file is readable through any content the reader can read, and a file another teacher's content uses cannot be deleted (`409 MEDIA_IN_USE_ELSEWHERE {count}`).
- T-R7.9 to T-R7.12 §9 §13 §15 Messages (D17): one announcement channel per class and direct threads between a staff member and a student, addressed by the counterpart. A direct thread is readable by its two participants only; `scope.all` does not open it. Messages are append-only, and posts, reads and uploads are not audited. Staff attach a PDF, Word, PNG, JPEG, MP3 or M4A file up to 20 MiB, sniffed by content; students attach nothing. Unread counts and read pointers, "Seen by" on announcements, and in-app items per thread. D16's anonymisation deletes an account's direct conversations; the data export gains `messages_summary.csv`, with counts and never a message.
- T-R7.13 T-R7.14 T-R7.23 §8 §9 §13 The notification switches' email column now sends email, and students start receiving email for tests due soon, released results and teacher messages (DG-82: one switch for both channels). New emails: a flagged attempt, an announced extension, an immediate result, a share, a change of teacher, a 15-minute submissions digest, a new message (after ten minutes, if still unread), due-soon reminders, closing warnings, after-close results, the weekly summary and the AI assistant's three notices. An email never carries a message body. One scheduler in the API process sends the timed ones. `NOTIFY_EMAIL_EVENTS` turns any event's email off without a code change.
- T-R7.15 §5 §13 §15 `POST /public/email-events` is Resend's signed webhook, the thirteenth open operation (§5's list, which also gains R11's `POST /public/leads`): a hard bounce or a complaint for an address Quizzivy holds adds it to `email_suppressions`, and no further mail goes to it (O-R5.2).
- T-R7.23 §5.6 §13 The maintenance console's `ai-credits approve` and `decline` with `-apply` email the teacher, as the Admin operation does (the owner's decision of 2026-11-16, O-R7.19). `00173` lets `quizzivy_maintenance` queue that one email and nothing else (data model §66, D-80), and the console honours `NOTIFY_EMAIL_EVENTS` as the API does. The email dispatcher now runs a pass at least once a minute, so a row another process queued goes within about a minute; R5's rule that an empty outbox never wakes the database is dropped, as it served the previous database's scale-to-zero, retired on 2026-11-16.
- T-R7.16 to T-R7.23 §5.6 §8 §9 The screens: the share dialog, Shared with me, the builder and test detail in each access mode, the bank's sets and the set page, teacher and student Messages, the entry points (nav, Students, class detail, the student's Classes card), Admin › Data & privacy's messages row and Settings › Notifications with the Email column.

**Changes pending (R6, v0.13.x)**

- T-R11.3 §5.9 (new) §9 `quizzivy.com` is the landing site (owner, 2026-11-14: it opens before v1.0, built from the design proposals web#66 and web#77). It serves the Landing at `/`, the privacy notice at `/privacy`, the status page at `/status` and a not-found page, and nothing of the app: no sign-in page, no session, no cookie read, so a signed-in visitor sees it like anyone. Opening the Landing asks the API for nothing; its two calls are the consultation form and the status page, each sent without credentials. Every link into the app carries its host: "Đăng nhập" offers the student host and the staff host, and a class code opens `/join/<code>` on the student host. Class links and QR codes are unchanged.
- T-R11.3 §5.9 §2 The landing site is a build output and a Pages project of its own (owner, 2026-11-15: "Project riêng"), not the app's build at one more origin as R11's plan had it. Built into the app's bundle, opening the Landing downloaded 326 KiB of JavaScript, gzip, because every page of that build loads the app's entry first (275 KiB), against the plan's cap of 200 KB; on its own it downloads 146 KiB. `web/dist-landing` (`pnpm build:landing`) shares the app's sources, tokens and public files and none of its entry, and one run of the deploy workflow ships both from one commit, the app first.
- T-R11.2 §5.9 §15 The API's optional `LANDING_URL` names the landing site's origin: `https://quizzivy.com` in production, and a list separated by commas so that a second origin (the Pages project's `pages.dev` host) can be admitted for a test and taken out again. A request from a listed origin is answered CORS for exactly `POST /public/leads` and `GET /public/status`, preflight included, with `Access-Control-Allow-Origin`, no `Access-Control-Allow-Credentials` and `Retry-After` exposed; any other path answers that origin no CORS header. Such an origin is never one of `CORS_ALLOWED_ORIGINS`, and the server refuses to start when it is, or when it equals a web host.
- T-R11.2 §5.9 The landing site has one address. Its Pages project also answers on its `pages.dev` host and on a host per deployment, with the same pages; both send `X-Robots-Tag: noindex`. The Landing and the notice name `https://quizzivy.com` as their own address (a canonical link and `og:url`, from the build value `VITE_LANDING_URL`), and the site's `robots.txt` and `sitemap.xml`, which lists `/` and `/privacy`, name it too.
- T-R11.6 §6.5 §15 `POST /public/leads` (`submitLead`) is the twelfth open operation: 3 a minute and 10 an hour per address, a 4 KiB body. It answers `202 {received: true}` to every request that passes validation and echoes nothing. A request that fills the field no person sees (`website`), or whose phone number already has two stored requests from the last 24 hours, is answered the same and not stored. The body carries the consent: `consent` is `true` or the request is refused, and `privacyNoticeVersion` is one of the notice's versions, `2026-11` the first.
- T-R11.6 §13 §15 `leads` holds a consultation request: the name, the phone number as digits, the interests, who the course is for, when to call, the page's language, the notice's version and the time of consent, and how the centre handled it (`status` new, contacted or closed, a note, who and when). No IP address and nothing about the device. Each new request queues one `lead_received` email per address in the settings' `leadRecipients` (at most five), in the same transaction: it names the given name only, never the phone number or the full name, and links to the request on the staff host. The nightly retention sweep deletes requests 12 months after they were sent (D18; `retention.leads_removed`), and an Admin deletes one on request.
- T-R11.6 §15 The Admin console reads and handles requests under the hidden key `system.leads`: `GET /admin/leads`, `GET`, `PATCH` and `DELETE /admin/leads/{id}`. `PATCH` and `DELETE` are audited (`lead.updated`, `lead.deleted`) without the note, the name or the phone number. The settings document gains `leadRecipients`, optional in a save as `limits` is, and the admin summary gains `newLeads`, `null` without the key. The data export includes the requests.
- T-R11.8 §9 The privacy notice (`/privacy`) says what the consultation form receives, what for, how long it is kept and what the person can ask for, shows its version and the day it took effect, and prints as the notice alone. It names consent under Law No. 91/2025/QH15 and where requests are kept since 2026-11-12 (Quizzivy's server in Ho Chi Minh City, encrypted backups with Cloudflare, email through Resend). It covers the site and the form, not accounts, and has had no legal review. The status page (`/status`) reads `GET /public/status` once when it opens and again only on "Kiểm tra lại", and says one of: all normal, an update is planned, being updated (the app's maintenance page, with a way home), or that it could not check.
- T-R11.9 §8 The Admin console's People group gains "Consultation requests" (`/admin/leads`, `system.leads`), with a count of new requests in the sidebar: tabs New, Contacted, Closed and All, a search, and a sheet per request with its consent, a status, a note and a delete. Organization settings gain "New consultation requests go to".

- T-R11.12a §2 The app's strings are split by surface (Quizzivy/docs#2 F-41): `common`, which the entry chunk and every screen may show, is the only file bundled; the sign-in and password screens fetch `auth`, the join page, the student's pages and the take-test screen `student`, `/teacher` `teacher`, and `/admin` `teacher` and `admin`, before they render. A student no longer downloads the teacher's and the Admin's strings: what every page downloads first is 70 KB gzip smaller. Keys are unchanged.

- web#51 §5.8 (new) §5.2 §5.4 §9 The web is two hosts from one build (owner, 2026-11-13): `my.quizzivy.com` for students, with their pages at its root (`/`, `/classes`, `/assignments/:id`, `/settings/:section?`, `/attempts/:id`, `/attempts/:id/result`) and `/join`, and `portal.quizzivy.com` for teachers and admins, with `/teacher/*` and `/admin/*`. `app.quizzivy.com` is gone, with no redirect; the `/app` prefix is gone from the web's addresses and stays in the API's paths. Any other origin serves every page from one host, as before (local development, a preview).
- web#51 §5.8 §5.2 §15 A session belongs to the host it was opened at. The API reads the request's `Origin` against `STUDENT_APP_URL` and `STAFF_APP_URL`, keeps one refresh cookie per host on its own host (`quizzivy_refresh_student`, `quizzivy_refresh_staff`; `quizzivy_refresh` for any other origin), records the session's audience (`refresh_tokens.audience`, migration 00155) and names it in the access token. A student session is refused under `/teacher` and `/admin` and a staff session under `/app`. One browser holds both, and signing out of one leaves the other.
- web#51 §5.8 An account is admitted only at the host it belongs at: the staff host takes an account with the teacher workspace or the Admin console, the student host one with the student app or with no staff workspace; an account with both signs in at each separately. A sign-in at the other host answers `403 FORBIDDEN` naming the right one (after the password or the Google identity is verified; before a set-password link sets anything), and a session whose account stops belonging ends at its next refresh. The web shows the message with a link to the other host's sign-in page.
- web#51 §5.8 §6.4 A class's join link and QR name the student host whatever page the teacher has open, and an email's link points into its recipient's host: the staff host for a role that opens the teacher workspace or the Admin console and for the data-export message, the student host otherwise. `APP_URL` is replaced by the two host settings.
- web#51 §5.2 §5.4 A signed-out visitor at the bare root is sent to `/login` with no `next`.

- DG-231 §8 §15 "Suggest wrong options" is on a gap's card in the builder's pane for a passage, a cloze or a recording (owner, 2026-11-12; question Q7 of the design proposal). `suggestAiGapDistractors` (`POST /teacher/ai/gaps/distractors`, `ai.use`) takes the gap as the pane holds it, saved or not: `{before, after, answers, options?}`, the gap's sentence on either side of the gap, the answers it accepts with the word it replaced first, and the wrong options it already has. It reads nothing stored, sends only those texts to the provider and answers what `suggestAiDistractors` does, up to four suggestions that are none of the answers or options; `422` when the first answer holds no word. It is metered and limited with the other suggestions (ten a minute and a hundred an hour for each user). An additive contract change; no migration.
- DG-231 §8 The builder's route row says what v0.13.4 built: a passage, a cloze or a recording opens one pane, its material on the left and its questions as cards on the right, and the Shared content dialog is gone with the group row's shared-content line and menu item (owner, 2026-11-12; question Q3 of the design proposal, web#21). The row said "Right: question editor". Text only: nothing in the product changes.
- DG-231 §7.3 A material's gap that is bound to a blank prints its question's number when it is the only gap of the group that question answers, in the student's test, the preview, the result and the teacher's reviews of an attempt; it printed its stored label, which the builder's pane no longer shows and which followed the order the gaps were made in (owner, 2026-11-12). Gaps answered by several blanks of one question keep their labels. Web only; the contract, the server and the schema are unchanged.

- web#5 §5.2 A 408 answered to the refresh call is not a lost session (owner, 2026-11-14). The API or a proxy before it answers 408 when a request was too slow to arrive, which says nothing about who asked: the session stays, as after a network failure or a 5xx.

**Changes since v0.120**

Patch v0.13.2: N-04, the AI assistant on every question type (#822). Server, web and an additive contract change; no migration.

- N-04 §8 §15 The AI assistant works on every question type (owner, 2026-10-27; D-079 lifts D-070 (iii)). "Generate" offers matching and essay beside the other six chips, from a passage and standalone: `AiQuestionType` gains `matching` and `essay`, a request names up to eight types, and `AiGeneratedQuestion` gains `matchItems` (`{text, answer}`, 2 to 8, each answer one of `options`, which takes up to 12 for matching). A matching draft is kept only as written (D-079): 2 to 12 distinct choices, 2 to 8 distinct items, each answer exactly one choice's text, nothing repaired; every other type keeps at most 8 options. It lands with its choices unmarked and each item keyed to its choice, and lets a choice answer two items only when two items share it; an essay draft's one-line brief is its sample answer, with no rubric and 9 points. "Write with AI" reads a True / False / Not given key, a matching question's key by its D-063 labels ("A: ii"), and an essay's sample answer; an essay with none is refused ("The essay has no sample answer yet."), and the editor's guard asks for it first ("Write a sample answer first"), as it asks a matching question for every item's choice. "AI check" and "Make a variant" read a matching question's items and key, a "Choose N" count and an essay's rubric criteria. Explain results reads a True / False / Not given key and answers in words and a matching key and answers by D-063 labels ("A: iii; B: i", "–" for an item left blank, a partly answered paper included; a colon rather than an arrow, so the model echoes a glyph Be Vietnam Pro has), and an insight's practice-set `types` take every type (up to eight).

**Changes since v0.119**

Patch v0.13.1: R6-21, the authoring follow-ups from the R6-05 QC (#811). Web only; the contract, the server and the schema are unchanged.

- §7 The question editor compares rubric criterion labels as the server does (per character, Go's lowercase), so two labels the server would refuse as the same ("İdea" and "idea") clash in the form, and the error of a save the server refuses lists the server's field reasons after its message.
- §7, §12 Matching's two columns follow the editor's content width rather than the viewport; a True / False / Not given card whose label wraps takes the whole row; a paused row's icons fade further than a live row's.
- §7 The builder's autosave sends back the ids the server gave the rows it created, so a later save updates those rows instead of replacing them. Add question waits for the selected draft to save and adds nothing while that save is refused, and a group member's outline row warns "No correct answer set" while its draft has no key, as a standalone question's row does.

**Changes since v0.118**

R6, v0.13.0: question types and scoring (the release PR numbers the bullets below, which each task added under "Changes pending" by D-022.4).

- R6-00 §12 O-R5.7 The paused-control sweep, screens: `Button` (every variant) and `Switch` draw a paused control's look themselves, so the screens that faded a paused button, switch, select, menu item, theme card or member row by its opacity now fade its colours and keep their focus ring whole. A paused primary fill is 55% (its label 3.3:1 in light, 5.3:1 in dark), a paused danger fill keeps its tone at half strength with a `--danger-ink` label, and a paused outline or ghost label is the text colour at half strength; each is 3:1 or more on its fill in both themes. Under forced colours a paused control takes the system's `GrayText` for its text and border, so it no longer looks enabled. `paused-opacity.test.ts` reads class strings, not comments, lets `opacity-100` and an opacity on the control's children through, sees a quoted attribute value, a props object or spread that carries `aria-disabled`, a quoted or shorthand `opacity` style key, and a class or style held in a constant in scope (one hop, only the paused branch of a ternary on the same condition), and now holds only the audio player. A caller that draws its own paused look, as the student intro's "Opens …" box does (DG-105), sets it under `aria-disabled:` so the primitive's fill does not replace it; a paused danger action keeps its hue at 60%.
- R6-00 §11.1 §12 O-R5.7 The paused-control sweep, engine: the audio player's button, inert while a recording that cannot be paused plays, fades its fill to 55% instead of the element (icon 3.3:1 light, 5.3:1 dark), so its focus ring stays whole; the navigator and the answer fields pause with the native `disabled` and take no focus, so they keep their look. `paused-opacity.test.ts`'s baseline is empty: no paused control in `src/` dims its element. The scan also sees a breakpoint or theme variant on the opacity, `aria-disabled` from a spread and a shorthand class in a props object, and no longer counts `aria-disabled={undefined}`, a negated or ternary pause's unpaused branch, `!paused &&` or a constant a parameter shadows.
- N-01 §5 Authentication and permission are decided before the path and query parameters are bound: an anonymous caller gets `401 UNAUTHORIZED` and a caller without the operation's permission `403 FORBIDDEN` where a malformed or missing parameter answered `400 VALIDATION_FAILED` first (QC-W-7, D-047).
- #371 §15 Every operation with a path or query parameter the server can refuse (a typed, formatted, patterned, enumerated or length-bounded parameter, or a required query parameter) declares `400 VALIDATION_FAILED`: 56 operations that take no JSON body and already answered it now say so in the contract.
- T-R6.2 §7 The contract gains the types `tfng` (true / false / not given: three fixed options, answered as `choice`), `matching` and `essay`; `multiple_choice` takes `selectCount` ("choose exactly N") and `short_answer` takes `maxWords` (advice, never truncation); matching items and an essay's rubric criteria are teacher shapes, a student sees only an item's id, key and text, and `matching` is answered with `pairs`. Keys are labels the server derives from the stored ordinal (choices i to xii, items A to T; D-063). A grade item takes points, or for an essay a band (3 to 9 in half steps) or its criteria; until essays are stored the server refuses a band or criteria with `GRADE_BAND_NOT_ALLOWED` and a missing score with `GRADE_NEEDS_POINTS`.
- T-R6.14 §14 The dev seed gains `seed/10-dev-question-types.sql`, a published paper in two parts with one question of every type, a reading-passage group, an essay with four criteria and images in a prompt and an explanation; `99-assert.sql` refuses a frozen row that breaks a publish rule of the new types. E2E 1 authors every type through the editor, E2E 9 runs against that paper and the result-only keys, and the new E2E 11 takes it from start to result (§14 also lists the Word import's E2E 10). E2E 11 found that the student's result showed a True / False / Not given answer by its stored English text; it now names it in the reader's language, as the engine and the teacher's review do.
- T-R6.15 §7 defines each type with its answer, its marking rule and the band rule; §13.3 lists R6's tables and columns (`00145` to `00154`); §15 summarises the R6 contract; the "stored once T-R6.1a and T-R6.3 land" marker goes.
- T-R6.7 §13.4 Every manual grade is audited (D-069): a grade that changes a mark writes one `attempt.graded` row for its attempt, in the grade's transaction, whose diff holds per changed question the `manualScore`, `band` and `criteria` that changed as `{old, new}`; the comment is never in it, and a grade that changes no mark writes no row. An essay is marked on a band (or its rubric criteria's bands), converted to `manual_score = round(band × points ÷ 9, 2)`, and a mark that does not fit its question's type answers 422 once the attempt is found.

**Changes since v0.117**

v0.12.2 is a patch release after the owner's request (2026-10-21, change request CR-002, D-060): Settings → Plan & usage only displayed figures the Overview already showed, its limits could not be set, and they did not start from the hosting plans in use.

- §5.6 Plan & usage is the centre's usage limits, edited in the settings form beside the other three sections (one save bar, one revision, one `organization.updated` row). Four cards: People (accounts, teachers), File storage (total, media library per teacher, import documents for the centre and per teacher), Email (per day, per month) and Database and warnings (the database size, warn at). Each row says what the limit bounds, what is in use now, and the default an empty field takes with where it comes from ("Default: 10 GB · Cloudflare R2 free tier"), with Use default once a value is typed. Sizes are typed in MB or GB, rounded to whole megabytes. A limit below what is in use saves, says what it will refuse, and disables nothing. The month's AI credits are a line with a link to the AI credits page. No meters and no plan name: the Overview draws the meters.
- §13.5, §15 `OrganizationSettings` gains `limits` (each `null` for the default) and `limitDefaults` (`{value, source}` each, `source` one of `none`, `app`, `deploy`, `r2_free`, `resend_free` and the database warning line's own source, `vps_disk` since 0.14.0); `PUT /admin/settings` takes `limits` and, when it is left out, keeps what is stored. A stored limit wins, then the deploy's variable (`MEDIA_OWNER_QUOTA_MIB`, `IMPORT_GLOBAL_MIB`, `IMPORT_ACTOR_MIB`, `EMAIL_DAILY_LIMIT`), then the hosting plan's figure read on 2026-10-21: 10 GB of files (R2 free), 100 emails a day and 3,000 a month (Resend free), 10 GB of database as a warning line (the previous database's plan, which had no cap), and the app's own 5 GB media library, 1 GB and 256 MB of import documents and warn at 80%. Seats and teachers default to no limit. `00142_add_organization_limits.sql` adds the ten nullable columns. The audit row records each changed limit's before and after value.
- §5.7, §15 Seats (accounts not disabled) and teachers (enabled accounts whose role opens the teacher workspace) are enforced under a transaction-scoped advisory lock when a limit is set: creating a user, a teacher adding a student, re-enabling, and a role change to a teacher role answer `409 SEAT_LIMIT` or `409 TEACHER_LIMIT`; a join-code enrolment that would create an account answers `403 SEAT_LIMIT` with a message that names no number. A user import row past a limit is a row issue (`OVER_SEAT_LIMIT`, `OVER_TEACHER_LIMIT`) in the preview and, when the job runs, is settled as `skipped_limit` and counted in the job's `overLimit` (`00144_add_user_import_over_limit.sql`).
- §11.2 The total file storage bounds every object whose size the database records (media, import documents and their read pages, exports ready to download): a media upload past it is refused with `409 STORAGE_LIMIT` and an import with the existing `IMPORT_QUOTA_EXCEEDED`, beside the per-teacher and per-centre quotas.
- §13.3 The outbox holds mail past the monthly cap until the 1st of the next local month, as it holds mail past the daily cap until the next day. A message whose link expires (an invite, a sign-in invite, a password reset, an export ready) stores `expires_at` (`00143_add_email_outbox_expires_at.sql`), and dispatch fails it with code `expired` and its sealed secret erased rather than send a dead link.
- §13.8, §15 `Usage` drops `plan` and gains `storage`, `media.largestLibrary` and `perTeacherLimit`, `imports.openBytes` and `perTeacherLimit`, `email` (today, this month, held, both caps), `database` (`pg_database_size`, approximate) and `warnAtPercent`. The Overview's Storage card draws file storage, the largest media library, open import documents, seats and the database against their limits, and its storage attention row quotes each of seats, teachers, file storage, the largest library, open imports and the database at or over the warning line (`AdminAttentionDetail` gains `seatsPercent` and `teachersPercent`). A new `email_held` row says how many messages a cap holds and when the next one goes. `PLAN_NAME`, `PLAN_RENEWS_ON` and the four `PLAN_*` limits are retired; DG-55 is superseded.
- §5.7 The built-in Admin role opens the teacher workspace by being the wildcard, so an Admin takes a teacher place: creating an Admin or changing a role to Admin at the teacher limit answers `409 TEACHER_LIMIT`. Editing the role matrix is the one change that can take the centre past the teacher limit without a refusal, as a limit set below use can; the Overview's attention row then shows it.
- §13.3 Mail a cap held is released as soon as budget remains (D-061): the cap that defers a message marks it in `email_outbox.held_by` (`day` or `month`, added by `00143`), and while both budgets have room dispatch clears the mark and sends the held mail first, ahead of newer mail, so raising either cap in Plan & usage sends it without waiting for the day or month to turn: a save that changes the limits wakes the saving server's dispatcher, and a dispatcher otherwise asleep wakes no later than the earliest pending link's expiry. A message enqueued for later is not held. A held message whose link expired while it waited is still failed `expired` and keeps its mark, and the Overview's `email_expired` attention row counts this month's such messages, whose links were never sent and need sending again. The `email_held` row promises no date, and the storage row reads "At or near a limit", since a reading can pass 100%. The user import preview's `emailBudget` counts held mail as waiting and names the cap that binds as its `limit`.

**Changes since v0.116**

Hotfix v0.12.1: the Admin console renders in the page frame of DG-205, as the teacher workspace does.

- §8, §12 Every route of `AdminLayout` renders in the one page frame: the full content width up to `--page-max` (1600px), centred beyond it, inside the same gutters. The Admin routes no longer declare 1320px or 1080px (the R5 deck's per-screen widths), a handle's `width` takes only `"full"`, and the splash's hand-off skeleton of an Admin destination draws the same frame. Fields stay at most 480px and prose at most 72ch; the reflows inside a page already follow the content width, so a wide screen gains columns where a page has them.

**Changes since v0.115**

R5, v0.12.0: the Admin console and email (T-R5.34 numbers the bullets below, which each task added under "Changes pending" by D-022.4).

- T-R5.30 §12 The deck's geometry is the primitives' only geometry: every `in-data-[scale=deck]:` class is a plain class, `data-scale="deck"` and `DeckScale` are gone, `--radius` is 8px at `:root`, and the aliases `destructive-ink`, `destructive-foreground`, `success-foreground` and `warning-foreground` are removed (`--success-solid-fg` is the text on a solid success fill). `DateTimeField` is the deck's one-trigger picker everywhere. A caller class the deck used to override is deleted rather than allowed to win (D-059), so no screen moves.
- T-R5.1 §6.1, §6.5, §13.3 A join code is found only by its keyed hash: the legacy SHA-256 lookup is gone from the preview, the join and the Google join, so a revoked or expired code issued before v0.8.0 answers `JOIN_CODE_INVALID`, as an unknown code does. The start-up rotation that replaced the live ones in v0.10.0 is removed with it. `00141_require_encrypted_join_codes.sql` adds `class_join_codes_live_encrypted`: a code that is not revoked has a ciphertext.
- T-R5.1 §15 `getDashboard` no longer returns `openAssignments`, `activeStudents`, `totalStudents` or `recentAttempts`, which the dashboard stopped reading in R4 (T-R4.23).
- T-R5.21 §12 The Admin Overview (`/admin`) draws `GET /admin/overview` as cards fed by one read, each drawing its own skeleton and error, whose Retry reads the whole page again: four KPI tiles (four columns from a content width of 900, else two), the daily-active stacked bars, Needs attention, Recent changes and Storage. A section the caller's keys do not open arrives as null and is left out; with none the page holds the header and Needs attention. `BarChart` gains a stacked mode (`series`, each datum's `parts`): the first series sits on the baseline, parts are 2 px apart with a 4 px rounded top on the last, the legend names the series and the table gains a column for each. The sidebar's Users badge is `GET /admin/summary`'s `mustChangePassword`, read every 60 seconds while the user is there, in the warning tone and hidden at 0.
- T-R5.15 §15 Three operations under `/admin/data-exports`, all `system.data_export` (Admin only): `requestDataExport` (`POST`, `{includeAnswers}` → `202 DataExport`; `409 EXPORT_IN_PROGRESS` while any export is queued or running; `429 RATE_LIMITED` with `Retry-After` while the caller has an export from the last hour that has not failed), `getDataExport` (`GET /:id`, the requester's own export, another's is `404`) and `downloadDataExport` (`POST /:id/download` → `{url, expiresInSeconds: 60}`, a presigned attachment named `quizzivy-export-YYYYMMDD.zip`; `404` for another admin's export, `410 EXPORT_UNAVAILABLE` unless the export is ready, unexpired and signed fewer than three times). A download is a signing and not a transfer, because the browser reads the object from storage and the server never learns whether it finished, so a ready export can be signed up to three times in its 24 hours (D-024): each signing is a fresh 60-second URL with its own `data_export.downloaded` audit row, `DataExport.downloadedAt` keeps the first and `DataExport.downloads` (0 to 3) counts them. Three new error codes, `EXPORT_IN_PROGRESS`, `EXPORT_UNAVAILABLE` and `EXPORT_OFF`. The hour belongs to the export and not to the transport (D-021): a failed export, a request refused with `409` and a request refused with `429` do not count, and the check runs in the transaction that inserts. Rate limits per actor in front of that: 10 requests a minute, 60 reads a minute (600 an hour), 10 downloads an hour. Without import storage and the worker the three answer `501 EXPORT_OFF`, as the AI operations answer `AI_OFF`.
- T-R5.15 §13 `app.data_exports` (`00134_create_data_exports.sql`): one row for each request. A partial unique index allows one export queued or running in the whole centre, so two Admins asking at once cannot both build a ZIP of everyone's data. The ZIP stays in the private import bucket at `exports/{id}.zip` for 24 hours and is fetched at most three times, by its requester, from the app page the email links to; nothing in the email or the table is a credential.
- T-R5.15 §15 The worker builds the ZIP from one `REPEATABLE READ`, read-only snapshot, so every file describes the same moment: `users.csv` (no hashes or tokens), `roles.csv`, `classes.csv` (no join codes), `class_members.csv`, `tests.csv`, `test_versions.csv`, `assignments.csv`, `attempts.csv` (no session or beacon secrets), `answers.csv` when asked, and a `README.txt` in Vietnamese then English that describes every column. Every CSV streams through `platform/tabular` (byte-order mark, CRLF, a cell that begins `=`, `+`, `-` or `@` is prefixed with `'`), so memory stays bounded: 50,000 attempts and 50,000 answers grew the live heap by 8 MiB. A claim lasts 30 minutes, a build is cut off after 25, and an export interrupted three times is failed with `WORKER_INTERRUPTED`. A failure records a code, never a message, and sends nothing. An archive a killed worker left in the work directory is removed the next time the worker finds nothing to claim.
- T-R5.15 §15 The audit log gains `data_export.requested` and `data_export.downloaded` (entity `data_export`, listed under All only), with their `vi` and `en` sentences.
- T-R5.16 §13 A daily housekeeping runs in the API at start-up and then on the 24-hour tick of the refresh-token prune, so it adds no wake of its own. Each step removes at most 500 rows or objects a batch, repeats while a batch comes back full (20 rounds and a minute a step), logs counts and, for a failure, its class and never the error's text, and a step that fails or runs out of time does not stop the others; the next run picks up where it stopped. It deletes `user_activity_days` rows older than 400 days (counted from the start of the local day in `APP_TIMEZONE`), outbox rows sent or failed more than 30 days ago (a pending row never), set-password links used, revoked or expired more than 30 days ago (a link that still works never), user imports finished more than 30 days ago with their rows (one still waiting or running never), and the `branding/` logo objects that neither the light nor the dark logo names and that were written more than 24 hours ago.
- T-R5.16 §15 An export past its 24 hours is expired in the table and not only on read: the housekeeping deletes its object from the imports bucket, then sets the row `expired` with no `storage_key`. The row stays, with its size, its time and its download count. A missing object is not an error, so a run that stopped between the two steps finishes on the next.
- T-R5.16 §13 The daily housekeeping deletes the profile photo objects of anonymised accounts: everything under `avatars/{userId}/` of an account with the reserved address, disabled and with no photo key, once per account. `app.avatar_sweeps` (`00140_create_avatar_sweeps.sql`) records the accounts swept, written only once the prefix is empty, and the app role may read and add rows only. The step runs only where media storage is configured, and marks nothing elsewhere (D-050).
- T-R5.17a §13.3 A nightly retention sweep applies the centre's three choices (`00139_grant_maintenance_role.sql`, no new table; `docs/plan/20-data-model.md` §55), and replaces the manual retention of O-23. With `keep_answers_months` set, an attempt that has ended (submitted, timed out, graded or voided) and whose assignment has closed for that student before the cutoff (the later of the assignment's close and the student's own extension), one voided before it was submitted having ended at its deadline, has each answer's `payload` replaced by `{"removed": true}`; scores, comments and the grader stay, an attempt still in progress is never touched however overdue (the sweep's report counts it as `overdueInProgress`), and each batch writes `retention.answers_removed`. `keep_focus_events_months` (default 13) is the integrity events' retention, deleted when both their receipt and the close of their assignment for that student (the same close as the answers rule, a later per-student close included) are older. With `anonymise_disabled_after_months` set, an account disabled before the cutoff is anonymised whatever its role, unless it owns a class or content or has an attempt in progress; notifications that carry its name are deleted first, its unused set-password links are revoked, and each account writes `user.anonymized`. Every comparison is a strict `<` on a UTC cutoff, every entry has no actor and carries the database role, and the defaults (answers kept for ever, accounts never anonymised) touch nothing.
- T-R5.17a §13.5 `cmd/maintenance` runs as a third database role, `quizzivy_maintenance` (`LOGIN`, `CONNECTION LIMIT 2`, owns nothing, no `CREATE`), created by `scripts/provision-db.sh` and given, column by column, only what the commands read and write: `INSERT` alone on `audit_log`, `DELETE` and a three-column `SELECT` on `attempt_events`, `UPDATE (payload)` on `attempt_answers`, and nothing on `ai_usage_ledger`. `privileges_test.go` pins the list in both directions. `.github/workflows/retention-sweep.yml` runs the sweep at 03:00 in Ho Chi Minh City from the GitHub environment `production-maintenance`, applying only when the repository variable `RETENTION_SWEEP_ENABLED` is `true`. A trigger on `users` refuses any update this role makes that does not leave the account anonymised, so a leaked credential can set no email or password hash and re-enable no account; which accounts may be anonymised stays the commands' rule, so it can still anonymise any account but the last active Admin. The credential is never set on the API or on the previous host.
- T-R5.17a §12 `maintenance anonymize-student` is `anonymize-user` (the old name stays as an alias), takes an account of any role, and still refuses an owner of content, an attempt in progress and the last active Admin; "Strict student targets" no longer applies to it, and it chooses the placeholder name by whether the role is student-like. The audit action `student.anonymized` is retired for `user.anonymized`.
- T-R5.17b §15 An answer the retention sweep removed (its payload is `{"removed": true}`) reads as removed everywhere a response is shown: `ResultQuestion`, `getAttemptForReview`'s answers and `QuestionAnswerRow` carry `answerRemoved: true` and no `answer`, and its scores stand. Grading one answers `409 ANSWER_REMOVED` with `details.questionIds` naming the removed items, and nothing in the grade is saved. A removed answer that never had a manual mark no longer waits for one: it leaves the grading queue, the pending counts on the dashboard, the nav badge, the monitor, the class scores, the student's own statistics and the due-time notifications (`answered.AwaitsGrade`), so none of them stays above zero for an answer nobody can mark. New error code `ANSWER_REMOVED`.
- T-R5.17b §15 `POST /admin/settings/retention-impact` (`getRetentionImpact`, `system.settings.write`) takes `{retention}`, a proposed `RetentionPolicy`, and answers what the nightly sweep would do today under it: `{answers {attempts, answers} | null, focusEvents, accounts {anonymise, skippedOwners} | null}`, `null` where the policy keeps answers for ever or never anonymises. It is read under the app role in one read-only transaction with the sweep's own count queries (`shared/retention`: the cutoff, `CountAnswers`, `CountEvents`, `CountAccounts` and the predicates of an owner, an attempt in progress and an anonymised account), which the dry run of `retention-sweep` now runs too, so the two cannot drift. Nothing is stored.
- T-R5.5 to T-R5.7: §5.6 (new) The centre's one settings document: profile, two logos, sign-in policy and retention choices, saved under a revision and audited as `organization.updated`; the logo rules; what each sign-in switch does; the lockout judgement; the 30-second propagation.
- T-R5.5 to T-R5.7: §15 `GET`/`PUT /admin/settings`, `POST /admin/settings/sign-in-impact` and `POST /admin/settings/logo` (`system.settings.write`), and the two open reads `GET /public/organization` and `GET /public/organization/logo`. That makes nine open operations, not seven. New error codes `SIGN_IN_POLICY_LOCKOUT`, `PASSWORD_SIGN_IN_DISABLED`, `GOOGLE_SIGN_IN_DISABLED` and `GOOGLE_DOMAIN_NOT_ALLOWED`.
- T-R5.5 to T-R5.7: §13.5 `app.organization_settings`, one row (`00130_create_organization_settings.sql`): the app role may read and update it and cannot insert or delete it.
- T-R5.5 to T-R5.7: §5.6 A name holds no line break, control or invisible character; a website is a domain or an `https` address without credentials; a contact email is an address with a domain; a save that changes nothing writes nothing and keeps its revision.
- T-R5.5 §5.6 The centre name and short name are stored in Unicode NFC, so the composed and decomposed forms of one name are one value and the second save is a no-op, and a name that holds only blank-looking characters (a Hangul or Braille filler, a variation selector, a lone combining accent) is refused like one with a control character (QC-S-5, QC-S-6). The contract bounds the text as sent at four times the limits (480 and 160), and the 120 and 40 count the composed form. The checks are the shared text helpers of `internal/shared/validation`.
- T-R5.5 to T-R5.7: §5.6, §12 The organization logo is stored and served as a PNG only (D-019). The server answers an SVG with `415 MEDIA_TYPE_UNSUPPORTED`; the settings page draws an SVG the Admin picks to a 1024 x 1024 canvas in the browser and uploads that PNG. The `svg` logo type, `branding/{sha256}.svg` and the sandbox header for SVG are gone.
- T-R5.7 §6.4 While the centre has turned joining by code off, the join-code card and the Classes list disable (not hide) the "Students can join" switch and New code or Create code with the centre's sentence as the reason, mark an existing code inactive, and stop promoting the code in the list's page lead; the callout is a row of its own above the cards and links a `system.settings.write` holder to the sign-in settings, and says to ask the admin otherwise (D-023).
- T-R5.7 §6.4 D-028: the rule reaches everything that hands a code on or invites its use. While joining by code is off, Copy code, Copy link, Download QR, the QR and the card's and menu's Copy link and Show QR are disabled with the same reason; New class creates the class without a code and its toast says why; the New class hint, the empty Classes list and a class's empty Members text stop pointing to a code; an expired or used-up code reads "Inactive" with the reason beside it. The query that tells a teacher's screen whether joining is off asks the browser to revalidate and is stale after 30 seconds, so the setting an Admin just changed reaches an open page in a moment, not minutes, and it follows the setting again when the tab is focused after 30 seconds (D-030). The replaced-codes notice and a code that cannot be read stop telling the teacher to send or make a new code while joining is off, and the card's Copy link and Show QR icons carry the reason as their title. A paused control draws its colours at half strength, not the element, so its focus ring stays whole.
- T-R5.7 §12 D-029: a control paused with `aria-disabled` fades its colours, not the element, so its focus ring keeps `--focus` at full strength; `FormDialog`'s submit, `BulkActions` and `DirtyBar` follow it, and a ratchet test (`paused-opacity.test.ts`) holds the other sites at an exact count per file, whichever way the opacity is written on an element that declares `aria-disabled`, until the sweep after R5 removes them; the submit buttons of Change password, Set password and Add member fade their colours now, and so do the pager's arrows and the segmented control (QC-U-31).
- T-R5.7 §6.4 QC-U-30: with joining by code off, the new-code note beside the paused button is hidden, and the archived-class advice, the member-remove confirm and the Students remove-all confirm no longer send a teacher to make, share or rejoin with a code.
- T-R5.12 §13.4 `GET /admin/audit-log` and `GET /admin/audit-log/export` (`system.audit.read`) read `audit_log` through `modules/audit`, newest first over `audit_log_recent_idx`, with the tab counts, the ranges in the viewer's stored zone and a CSV or JSON export of at most 100,000 entries that is itself audited before its first byte.
- T-R5.12 §13.4 A key whose name, compared without case or punctuation, contains `password`, `passcode`, `token`, `secret`, `authorization`, `credential`, `cookie`, `ciphertext`, `apikey`, `privatekey`, `accesskey` or `signingkey`, or is exactly `otp` or `pin`, is dropped from an audit entry's details and from exports, at any depth.
- T-R5.12 §13.4 Migration `00133` builds `audit_log_recent_idx` after dropping any invalid index of that name, so a rerun after an interrupted build repairs it.
- T-R5.18 §15 Three read-only Admin operations, no migration: `getAdminOverview` and `getAdminSummary` (`workspace.admin`) and `getUsage` (`system.settings.write`). A section the caller's keys do not open is `null` and costs no query: `people` and `dailyActive` need `people.users.manage`, `classes` `scope.all`, `recentChanges` `system.audit.read`, `storage` `system.settings.write` and the credit-request row `ai.credits.manage`.
- T-R5.18 §13.8 The Admin's readings count the whole centre under no scope. A day is a local date in `APP_TIMEZONE`: the chart is today and the thirteen days before it, and `activeThisWeek` the seven days ending today, both counting an account that was active on the day even if it has been disabled since. A teacher is an enabled account that is not a student target of `app.student_like_roles`, an Admin and a custom role included; `teachersDisabled` is the same over disabled accounts and a seat is an account that is not disabled. The storage row appears when a meter with a limit reads 80% or more, rounded half up as `attention[].detail` quotes it. The plan is six optional `PLAN_*` variables, validated at start-up (the numbers are plain digits) and never enforced (DG-55).
- T-R5.19 §15 `downloadOpenApi` serves `api/openapi.yaml` converted to JSON unchanged; `getApiReferenceSummary` reports the embedded contract's versions, operation count and count under each tag.
- T-R5.20 §2, §3, §5.4 The Admin console's shell and route tree (its screens are later R5 tasks; each route renders a placeholder until its task lands). Four route trees: public, `/teacher/*`, `/admin/*` and `/app/*`. `AdminWorkspace` holds `/admin` for the `admin` workspace, `RequirePermission` reads the `permission` of the leaf route's handle and answers the 403 page when the user lacks it (a custom role holding only `system.audit.read` gets 403 at `/admin/users`), and `AdminLayout` is the shell. A `/admin/*` address that is not a console route still redirects to the same path under `/teacher`; a console address answers the 403 page to a user without the `admin` workspace, except `/admin` and `/admin/classes`, whose `/teacher` twins are real pages and keep redirecting.
- T-R5.20 §5.4 `homePathFor` sends a built-in Admin (the holder of `scope.all`) to the console in `preferences.workspace` and to `/admin` the first time, any other holder of the `teacher` workspace to `/teacher`, a user with only the `admin` workspace to `/admin`, and anyone else to `/app`.
- T-R5.20 §7, §15 `UserPreferences.workspace` (`teacher` or `admin`), written by `PATCH /me/preferences` when the user switches console; any other value answers `400 VALIDATION_FAILED`. No new operation and no migration: the preferences are one JSON document.
- T-R5.20 §8 The consoles share one shell. The workspace switcher and the account menu gain the Admin console for a holder of both; the Admin menu has System settings, API reference, Teacher workspace, the theme and Sign out, and for a user without the `teacher` workspace also Change password (when the account has one) and Language. `/change-password` asks for the current password when the change is not forced, is titled "Change password" then, names the current-password field when it is empty, confirms the change with a toast, and goes back to the page the account menu was opened from (`?next=`).
- T-R5.20 (D-022.3) §7, §15 `CurrentUser.role` returns, as a different thing from the v0.9.x `role` string that stays refused: an optional `CurrentUserRole` (`id`, `builtinKey`, `name`) read with the user from `app.roles`, on the caller's own document only (every operation that answers `CurrentUser`: sign-in, Google sign-in, setting a password from a link, `GET`/`PATCH /auth/me`, linking Google and the avatar writes; `POST /auth/refresh` answers a token and no user); `User`, and so any payload about someone else, carries no role. No migration, no new operation and no new permission; the access module and the principal cache are untouched.
- T-R5.20 (D-022.3) §8 The sidebar footer's second line is the user's role name, as the deck draws it under the name. A built-in role reads from `role.builtin.<key>` (`vi` and `en`) while its stored name is still the seeded Vietnamese one, and as stored once an Admin renamed it; a custom role reads as stored. English therefore reads "Admin" for the built-in administrator, the Roles screen's word, not the deck's "Administrator". A response without a role draws the name alone. The line is read when the user's document is, so a rename of the user's own role shows after the next reload or `PATCH /auth/me`, not live. `lib/roleName.ts` is the one place that rule lives; the Roles screen (T-R5.24) reuses it.
- T-R5.28a §5.6 System settings is built at `/admin/settings/:section` with Organization and Sign-in: one form and one unsaved-changes bar over the whole document, the sections kept mounted, a save at the revision the form was last reset from (`STALE_WRITE` offers Reload), a server-refused field shown on its field with its section opened, a save tried even when the browser reports no connection (it fails with a message and does not wait), and a read of `GET /public/organization` past the browser's cache after every save, and whatever was typed while a save was in flight kept as an unsaved change. Data & privacy and Plan & usage are T-R5.28b. No operation, schema or migration changes.
- T-R5.28a §5.6 The Sign-in section: four switches, the Google domains as chips (Enter, comma or space adds; lower-cased, `@` stripped, deduplicated; at most 253 characters each; Backspace removes the last), the debounced sign-in impact as a warning, and a lockout (no method, or the server's count) that pauses Save changes with its reason; a `422 SIGN_IN_POLICY_LOCKOUT` from a save does the same until the policy changes.
- T-R5.28a §5.6, §12 The logo dialog refuses on its field a file that is not a PNG or an SVG, a PNG over 1 MiB and an SVG that does not draw or is not square, before anything is sent; an SVG is drawn to a 1024 x 1024 canvas and uploaded as a PNG (D-019); the server's refusal of a file shows its message on that field. The page has no control that removes a logo (DG-41).
- T-R5.28a §12 `uploadFile` takes `fields`, sent before the file in the same multipart form (the logo's `variant`). `DirtyBar` takes `blocked`, a reason that pauses Save changes alone and reads in the sentence's place, and `errorAction`, a button beside Discard while the error shows. `SettingsLayout` takes `footer`, which follows the sections in their column. `ChipInput` takes `spaceAdds`, `resolve` and `id`. `FormDialog` reveals field errors after any submit, valid or not, so a rule the caller finds while handling a submit shows on its field.
- T-R5.28b §5.6 System settings gains Data & privacy and Plan & usage (`SYSTEM_SECTIONS`, `/admin/settings/data` and `/plan`). Data & privacy holds the three retention selects (answers 1 year, 2 years or forever; focus-loss events 6 months, 1 year, 13 months or 2 years; disabled accounts anonymised never, after 1 year or after 2), which join the page's one form and unsaved-changes bar. Saving a retention that keeps anything for less time first asks the server what tonight's sweep would delete (`POST /admin/settings/retention-impact`) and lists it in a confirmation; Cancel leaves the form as it was, and a retention that keeps everything as long or longer saves without asking.
- T-R5.28b §5.6, §15 Export all data is a danger-bordered card beside the form, not part of it. Its dialog shows the requester's own address read-only and an off-by-default "Include attempt answers" switch; a request toasts where the link goes, and `EXPORT_IN_PROGRESS`, the hourly limit (with the minutes to wait from `Retry-After`) and `EXPORT_OFF` are each explained in the dialog.
- T-R5.28b §5.6 Plan & usage is read-only: the plan and its renewal date when `PLAN_NAME` is set, a meter for seats, media storage, import document storage (with the number of imports) and teachers, each showing only its figure when no limit is configured, and the AI credits row ("{used} of {pool} this month") only while `Usage.aiCredits` is not null. It reads `GET /admin/usage` itself and shows its own loading, failure and Retry.
- T-R5.28b §15 `/admin/exports/:id` is the page the export email lands on after sign-in (`next=`): a queued or running export is read again every five seconds while someone is there; a ready one shows its size and expiry and offers Download until it has been signed three times (D-024), with "Downloaded {time} · n/3 times" once it has, and says the downloads are used after the third; failed, expired and not-found (another user's, answered 404) each say so. No operation, schema or migration changes.
- T-R5.29 §12 The front door reads `GET /public/organization` through `useOrganization()`: a five-minute stale time, never blocking a render and never throwing, each line the centre's own value, else its `VITE_ORG_*` build value, else hidden, and every way in on when there is no answer. The answer is read member by member, so a wrong shape counts as no answer. The brand panel and the system pages' caption print the centre's name and logo, light or dark by theme (a logo made for the other theme sits on a tile of the opposite ground, and one that will not load is left out), and the name the settings row is born with, `Quizzivy`, counts as unset.
- T-R5.29 §12 Sign-in hides the password form when password sign-in is off and the Google button when Google is off or not configured, says no way in is available when none is left, and links "Have a class code?" and names a remembered class only while joining with a code is on. Forgot password shows the front desk's phone and hours, shows Continue with Google only where sign-in offers it, and sends a visitor to sign-in when password sign-in is off. The join page says joining with a code is off in place of the form and forgets the remembered class (DG-40, DG-41).
- T-R5.3 §5.4 An account sets or resets its password from an emailed link: a 256-bit token in the URL fragment, of which the database keeps the SHA-256, valid 24 hours and once. An unknown, used, expired or revoked link, and the link of a disabled account, all answer one `410 SET_PASSWORD_LINK_INVALID`. Using a link sets the password, clears `mustChangePassword`, ends the account's other links and sessions and signs the account in. Disabling an account revokes its unused links with its sessions, and enabling it again restores none; an Admin sends a new link through Reset. A Google-only account asks for its own link from Settings and keeps its session and its Google link. `/set-password` joins the public tree.
- T-R5.3 §5.4 The set-password page waits up to three seconds for the centre's public answer before it shows the form, shows the passwords-off state when that answer says so, and keeps a form it has shown; Settings withdraws the set-password control once the answer says off. The answer is revalidated and kept for thirty seconds, so a switch an Admin just changed reaches a person holding a link in a moment. The page's heading takes focus in every state.
- T-R5.3 §6.5 `checkSetPasswordLink` and `setPasswordWithLink` are open and limited per address and per token; `requestSetPasswordLink` is limited per signed-in user. The set of operations that need no bearer token is now eleven, and the bodies keyed on a field are six.
- T-R5.3 §13.3 `app.set_password_tokens` (`00135_create_set_password_tokens.sql`, `docs/plan/20-data-model.md` D-55, §53).
- T-R5.3 §15 Three operations: `POST /auth/set-password/check`, `POST /auth/set-password` and `POST /auth/set-password/request`, and the error code `SET_PASSWORD_LINK_INVALID`. Two audit actions: `user.password_set` and `user.password_link_requested`.
- T-R5.9a §15 `createUser` (`POST /admin/users`, `people.users.manage`) adds an account of any role the caller may give: `{fullName, email, roleId, classId?, delivery}` answers `201 {user, temporaryPassword?}` with `Cache-Control: no-store`. The role must be one the caller may give (the Assistant `422 ROLE_NOT_ASSIGNABLE`, a role beyond the caller's own permissions `403 TARGET_ROLE_NOT_ALLOWED`, an unknown one `404`); `classId` only for a student-target role and only with `scope.all`, and never an archived class (`400`/`404`); an email in use in any letter case `409 EMAIL_TAKEN`. `email_link` creates the account with no password and queues the invite in the same transaction, so an invite that cannot be queued takes the account back with it; `temporary_password` shows the password once, marks it for change unless the centre allows keeping it, and answers `422 PASSWORD_SIGN_IN_DISABLED` while password sign-in is off. `created_by` is the actor.
- T-R5.9a §15 `createUser` and a user import read a name the same way (QC-N-3, QC-I-3): composed to NFC, trimmed, each run of white space one space; a name that is then empty, over 200 characters, holds a control, format, bidirectional or filler character or an unassigned code point, or holds no letter, digit, punctuation mark or symbol, is `400 VALIDATION_FAILED` on `fullName` (a file's row is `INVALID` or `REQUIRED`). The role is held against edits from the check to the commit and checked again, up to three times, when it changed in between (`409 STALE_WRITE`) (QC-N-2).
- T-R5.9a §5.4 `createUser` joins the operations that hand out a credential: 30 a minute and 300 an hour per signed-in user, after the permission check.
- T-R5.9a §15 The audit action `user.created {role, roleId, delivery}`, in both languages.
- T-R5.9a §15 `listUsers` (`GET /admin/users`, `people.users.manage`) is the Users table: every account whatever its role, newest first, ten, twenty or fifty to a page (`limit`, twenty by default). The Admins tab is the built-in Admin role, Students the strict student targets of §5, Teachers everyone else, and a disabled account stays in its role's tab; `facets` count all five tabs under the same `q`, `email` and `status`, whichever tab is shown. `q` matches the name and the email together ignoring case and accents, `email` is an exact match in any letter case, and `status` (`must_change_password`, `never_signed_in`) never reaches a disabled account. A row carries the role with its icon and colour, whether the account signs in with a password and with Google, its class count with the first class's name (a student's classes are the ones it has joined, anyone else's the ones it teaches, archived classes never), when it was last active, and its status.
- T-R5.9a §15 `getUser` (`GET /admin/users/:id`, `people.users.manage`) answers any account whatever its role, with who created it, up to 20 of its classes, what it owns (`ownedContent`: every class it teaches, archived ones too, and the tests, questions, media and assignments not deleted), the tests it is taking, up to 8 recent events (the last sign-in and its method, its own audit entries, a student's submissions and class joins) and `can {changeRole, resetPassword, disable, enable, signOut, transfer}` (`enable` joined with T-R5.9b). `can` is the guards' answer for this caller and this account: the subset rule for the first five; additionally never on oneself (`signOut` and `enable` apart) and, for `changeRole` and `disable`, never on the last active Admin; `changeRole` also needs `people.roles.manage`; `disable` is false for an account already disabled, `enable` true only for one; `resetPassword` is false for a disabled account; `transfer` needs `scope.all` and a disabled account.
- T-R5.9b §15 Seven operations act on one account or a batch, all `people.users.manage` but the first: `changeUserRole` (`PUT /admin/users/:id/role`, `people.roles.manage`, `{roleId}`), `disableUser` and `disableUsers` (`POST /admin/users/:id/disable`, `POST /admin/users/disable`, 1 to 100 ids), `enableUser` (`POST /admin/users/:id/enable`), `signOutUser` (`POST /admin/users/:id/sign-out`, `204`), `resetUserPassword` and `resetUsersPasswords` (`POST /admin/users/:id/reset-password`, `POST /admin/users/reset-passwords`, `{delivery: email_link | temporary_password}`, `no-store`; 1 to 100 ids for a link, 1 to 40 for temporary passwords). Each applies the guards in this order: the account exists (`404`), the subset rule (`403 TARGET_ROLE_NOT_ALLOWED`), not oneself for a role change, a disable and a reset (`422 CANNOT_ACT_ON_SELF`; one's own password changes through Change password, one's own sign-out is allowed), and the last active Admin (`409 LAST_ADMIN`). A reset of a disabled account is `409 ACCOUNT_DISABLED` and, while password sign-in is off, `422 PASSWORD_SIGN_IN_DISABLED`. A role change moves the account only to a role the caller may give (the Assistant `422 ROLE_NOT_ASSIGNABLE`), and a move of an account that owns classes, tests, questions, media or assignments to a role that opens no teacher workspace is `409 USER_OWNS_CONTENT` with the five counts in `details`. A role edited between the guard and the write is read again up to three times, then `409 STALE_WRITE`. Three new error codes: `LAST_ADMIN`, `USER_OWNS_CONTENT` and `PASSWORD_CHANGE_REQUIRED`.
- T-R5.9b §5 Every write that ends someone's access (a role change, a disable, a sign-out and each kind of reset) revokes the account's refresh families and moves its `session_epoch` in the transaction of the change, and forgets its cached principal after it, so the account's next request is refused (or authorised by the new role) at once on this machine and within ten seconds on another. A disable also revokes the account's unused set-password links and ends the messages still queued for it (`failed`, code `cancelled`, the sealed link erased); enabling it again restores none of them. A reset either sets a temporary password, marked for change unless the centre allows keeping it, or clears the password and queues a `reset` link, and ends the account's sessions and its older links. The last active Admin is protected twice, by the command, which locks every active Admin in id order first, so two Admins ending each other's access at once leave one, and by the `users_last_admin` trigger.
- T-R5.9b §15 `enableUser` and `signOutUser` answer `409 STALE_WRITE` as the other single writes do: when the account's role changed while it was being written, or when the database ended the write over a lock another write held, three times in a row. Nothing is written either way.
- T-R5.9b §15 The bulk forms never fail once an account is done: each account is its own transaction, and the answer is `{disabled, failed}` or `{items, failed}` with a row `{userId, code}` for each account that was refused, `code` being `NOT_FOUND`, `TARGET_ROLE_NOT_ALLOWED`, `CANNOT_ACT_ON_SELF`, `LAST_ADMIN`, `ACCOUNT_DISABLED`, `STALE_WRITE` (the account's role, or another write to it, kept changing while it was written; nothing was written to it) or `INTERNAL`. The audit rows of one call share one `batchId`.
- T-R5.9b §5 An account marked `must_change_password` can do two things until it has changed the password: read itself (`getCurrentUser`) and change the password (`changePassword`). Every other operation that needs a bearer token answers `403 PASSWORD_CHANGE_REQUIRED`, in both languages, after the disabled and session checks and before the permission check, whatever the console. The two operations declare `x-allows-temporary-password: true` in the contract, which only an operation open to `self` may; sign-in, refresh and logout are open and unaffected. The flag is carried with the cached principal, and `changePassword` forgets it on commit. The web sends a caller who gets this code to Change password; until it does, an old tab holding a temporary password sees the code on every call.
- T-R5.9b §5.4 Per signed-in user, after the permission check: `resetUserPassword` 5 a minute and 30 an hour, `resetUsersPasswords` 2 a minute and 10 an hour, `changeUserRole` and `disableUser` 30 a minute, `disableUsers` 10 a minute. `enableUser` and `signOutUser` hand out no credential and take none.
- T-R5.9b §15 Five audit actions, in both languages: `user.role_changed {role: {old, new}}`, `user.disabled`, `user.enabled`, `user.signed_out_everywhere` and `user.password_reset {delivery}`. A write that changes nothing writes no row.
- T-R5.10 §15 `transferUserContent` (`POST /admin/users/:id/transfer-content`, `scope.all`, `{toUserId, notify}`) gives everything a disabled account owns to another teacher in one transaction: every class it teaches and every test, question, question group, media asset and assignment it owns, deleted and archived ones too, so a reader sees all of it with one owner or all of it with the other. Who made a row stays. The answer is `{moved {classes, tests, questions, questionGroups, media, assignments}, leftBehind {imports, students}}`, counted as `ownedContent` counts, with the Word imports not finished, which stay with their creator, and the students the account created whom the recipient does not reach after the move, who stay too (an Admin adds them to a class). The guards run in order: the account exists (`404`), the subset rule (`403 TARGET_ROLE_NOT_ALLOWED`), the account is disabled (`409 USER_NOT_DISABLED`), and the recipient is another account, active and holding `workspace.teacher` (`422 INVALID_RECIPIENT`); a race lost three times is `409 STALE_WRITE`. Two new error codes, `USER_NOT_DISABLED` and `INVALID_RECIPIENT`; 10 a minute per signed-in user.
- T-R5.10 §15 The audit log gains `user.content_transferred` (the owner change as both account ids, never a name, and the counts), in both languages, and the teacher's bell a thirteenth kind, `content.transferred {teacherName, count}`, which has no switch, opens Classes and is sent only with `notify` and when something moved.
- T-R5.11 §15 Three operations for the Admin console's Classes, all `scope.all`. `listAllClasses` (`GET /admin/classes`, `?tab=active|archived`, `q`, `teacher=disabled`, `page`, `limit` 10, 20 or 50, default 20) lists every teacher's classes newest first as `{id, name, scheduleLabel, room, teacher {id, name, avatarUrl, disabled} | null, studentCount, joinCode {code, expiresAt, maxUses, usesCount} | null, createdAt}`, with `facets {active, archived}` for the search and filter and `disabledTeacherClasses`, the centre's live classes whose teacher is disabled. `q` matches the class's name or its teacher's, without case or accents; `joinCode` is `null` when the class has none or it cannot be read back. It shows full codes, so it is never cached and is limited per signed-in user to 60 a minute and 600 an hour. `createClassForTeacher` (`POST /admin/classes`, `{name, teacherId, scheduleLabel?, room?}`) answers `201 Class` with self-join on and, while the centre lets students join with a code, a new code issued with `rotateJoinCode`'s defaults in the same transaction (none while joining is off). `changeClassTeacher` (`PUT /admin/classes/:id/teacher`, `{teacherId, notify}`) answers `Class`; the class keeps its members, code and assignments, the new teacher reaches them through the class and the previous one no longer does. On both writes the teacher must exist, be active and hold `workspace.teacher` (`422 INVALID_RECIPIENT`); naming the class's current teacher changes nothing. Editing, rotating, archiving, restoring and adding members stay the teacher workspace's operations, which `scope.all` opens on any class.
- T-R5.11 §15 `class.created` gains `onBehalfOf` (the teacher's id) when an Admin creates the class, and the audit log gains `class.teacher_changed {teacher {old, new}}`, in both languages. The teacher's bell gains a fourteenth kind, `class.teacher_changed`, with no switch, opening Classes and sent only with `notify`: the new teacher's item carries `className`, the previous teacher's `className` and `teacherName` (who teaches it now), and a disabled previous teacher is not told.
- T-R5.11 §5.4 `GET` and `POST /admin/classes` leave the v0.7.0 alias (D-053): they reach the new operations, so a teacher's token gets `403` there instead of its own list. Every other alias path still rewrites until T-R5.36.
- T-R5.36 §5.4 The v0.7.0 alias is gone (T-R3.3): a former teaching path under `/admin/` answers the same `404 NOT_FOUND` as any path the contract does not declare, and the server no longer logs `legacy_admin_path`. Production logged no such line in the seven days before the change.
- T-R5.14 §15 Three operations import accounts from a CSV or XLSX file, all `people.users.manage`, the first two `multipart/form-data` (5 MiB): `previewUserImport` (`POST /admin/user-imports/preview`, `{file, defaultRole: student | teacher, delivery: email_link | sheet}`) answers the counts and writes nothing, `createUserImport` (`POST /admin/user-imports`, the same plus the caller's `requestId`) re-reads and re-judges the file and stores the job with its accepted rows in one transaction, `202 UserImportJob`, and `getUserImport` (`GET /admin/user-imports/:id`) reports the caller's own job; another user's is `404`. The same `requestId` of the same caller returns the first job and creates no second. The columns are `full_name`, `email`, `role` and `class`; a cell is refused with `REQUIRED`, `TOO_LONG`, `INVALID`, `DUPLICATE_IN_FILE`, `FORMULA_LIKE` (an address a spreadsheet would run as a formula, such as one starting with `+` or `=`, which the hand-out sheet could not carry as the address that signs in), `UNKNOWN_ROLE`, `AMBIGUOUS_ROLE`, `ROLE_NOT_ALLOWED` (beyond the importer's permissions), `ROLE_NOT_GIVABLE` (the Assistant), `UNKNOWN_CLASS`, `AMBIGUOUS_CLASS` or `CLASS_NOT_ALLOWED`, an address that already has an account is skipped and never changed, and the file's text is not stored. Eleven error codes: `USER_IMPORT_FILE_TOO_LARGE` (`413`), `USER_IMPORT_FILE_UNREADABLE`, `USER_IMPORT_FILE_EMPTY`, `USER_IMPORT_TOO_MANY_ROWS`, `USER_IMPORT_COLUMNS`, `USER_IMPORT_NOTHING_TO_CREATE`, `CSV_NOT_UTF8`, `XLSX_MACROS` and `XLSX_ENCRYPTED` (`422`), each worded in both languages with the way out, and none carries text of the file. Without the import worker or `SECRETS_KEY` the three answer `501`. Limits per signed-in user: 10 previews a minute and 5 imports an hour.
- T-R5.14 §13.3 `app.user_import_jobs` (`00136_create_user_import_jobs.sql`) and `app.user_import_rows` (`00137_create_user_import_rows.sql`), `docs/plan/20-data-model.md` D-56, D-57, §54.
- T-R5.14 §15 The audit action `user_import.requested {format, delivery, defaultRoleId, rows, existing, invalid}`, in both languages, under Imports (the audit log's Imports tab holds Word and user imports; the accounts a job creates are written as `user.created` under Accounts).
- T-R5.14 §15 The import worker creates the accounts. It takes the oldest queued job (or one still running 30 minutes after its claim) and settles its rows 25 to a transaction; each account is created by the importer, enrolled in its class when the row names one, given an invite when the job is delivered by email link or a temporary password when it is delivered by sheet, and audited as `user.created {via: import, jobId}`. An address that came to belong to an account after the file was read is skipped. The importer's rights are read again at the start of every batch, from the database and not from the API's cache: a disabled account, a lost `people.users.manage`, a role the importer may no longer give or a class without `scope.all` fails the job `IMPORTER_NOT_ALLOWED`, and password sign-in turned off before a sheet job finishes fails it `DELIVERY_UNAVAILABLE`. A job claimed three times without finishing is `WORKER_INTERRUPTED`. The accounts made before a failure stay, `UserImportJob.errorCode` names the reason and carries no text of the file.
- T-R5.14 §15 `downloadUserImportSheet` (`POST /admin/user-imports/{id}/sheet`, `people.users.manage`, the importer only) gives the temporary passwords of a sheet job once: a UTF-8 CSV with a byte-order mark, `no-store`, one line for each account the job created (`full_name`, `email`, `role`, `class`, `temporary_password`), a cell that a spreadsheet would run as a formula starting with `'` (an address of that kind was refused when the file was read, so the email and password cells reach the reader as they sign in), the content type `text/csv; charset=utf-8` and the file's name readable by a page on another origin. A student the worker could not place in the class (it was archived after the file was read) has the class cell blank. The same transaction erases the passwords, so a second request, a job that is not done, was sent by email, created no account or finished more than 24 hours ago answers `410 SHEET_UNAVAILABLE` (new error code), and another user's job is `404`. Audited as `user_import.sheet_downloaded {rows}` without a password. Limited to 5 a minute per signed-in user; `501` without the import worker or `SECRETS_KEY`. The passwords of a failed job are erased, so its accounts need a password reset.
- T-R5.14 §15 The audit action `user_import.sheet_downloaded` is added under Imports, in both languages.
- T-R5.14 §15 The sealed passwords of a sheet nobody downloaded are erased when its 24 hours end, by the daily housekeeping (`import_sheets`), which leaves the job and its rows as they are; the daily housekeeping (`import_jobs`) removes a job and its rows 30 days after it finished.
- T-R5.14 §15 Add user, Add student, Edit student and the user import refuse an address that holds a space, a control, a format or an invisible filler character, by one rule (`domain.HiddenInEmail`); the import reads `Name <a@b>`, `<a@b>` and `a@b (comment)` as Add user does and stores the bare address, and the student forms refuse the names Add user refuses. Sign-in and `validation.ParseEmail` are unchanged.
- T-R5.14 §15 The address rule also refuses the combining marks that draw nothing (the combining grapheme joiner, the variation selectors) and keeps accents; Edit student judges an address only when it differs from the stored one, so a student made before the rule can still be renamed; the address refusal is worded in both languages (QC-AD-1 to AD-3).
- T-R5.14 §15 The address rule also refuses U+17B4 and U+17B5; the Edit student form no longer refuses a student's stored address before the server sees it; the full-name refusals of the three account writers are worded in both languages (QC-AD-9 to AD-12).
- T-R5.9a §13 `users_search_trgm_idx` (`00138_index_users_search.sql`, `docs/plan/20-data-model.md` D-58): a gin trigram index on `app.immutable_unaccent(lower(full_name || ' ' || email))`, the expression the Users search compares with. It serves a search of three characters or more; a shorter one still reads the table. The migration ends with `ANALYZE app.users`, so the planner has statistics for the expression from the first request. No contract change.
- T-R5.24 §12 The Roles & permissions screen (`/admin/roles`, `people.roles.manage`) is a carousel with a card for each role (the Assistant's included), the permission matrix and an unsaved-changes bar. The matrix is an ARIA grid with one tab stop: the arrows move between cells, Home and End to the ends of a row, with Control to the ends of the table. A role header, or "Sửa quyền" on a card, frames that role's column (`?role=<id>`). The bar counts the cells that differ from what the server holds, so a cell turned back is not counted, and says how many test attempts are in progress right now when a role loses Take tests; Save sends one `setRolePermissions` with the revisions read, and a stale save reloads the roles and keeps the unsaved cells marked.
- T-R5.24 §12 A cell the caller cannot change stays focusable and answers `aria-disabled`, with its reason as title and description and its colours, never the element, at half strength. The reasons follow the server's order: the Admin's cells but Take tests, the Student's Take tests, the caller's own role (the Admin's Take tests apart), then the subset rule. The Student's and the caller's own are the two the deck does not draw; a cell the Admin has turned is marked with a ring.
- T-R5.24 §12 New role starts with the permissions of the role chosen under "Sao chép quyền từ", none by default: the Teacher, the Student or a custom role the caller may act on, never the Admin or the Assistant (segments up to four choices, else a list). A name another role goes by, stored or shown, in any letter case, is refused before the request and again when the server answers `ROLE_NAME_TAKEN`. Edit role sends only the fields changed against the card, with the latest revision, so a built-in role's name is stored only when the Admin renames it, and a save that changes nothing sends nothing. A role the subset rule keeps from the caller has its pencil `aria-disabled`. Neither dialog nor card offers Delete (DG-52). `FormDialog` gains the field kinds `icons` and `colors`.
- T-R5.8 §15 (third QC follow-up on the roles API, QC-X-15) A role's description is stored with CR LF and a lone CR as LF, so a client that sends Windows line endings is not refused for them; a tab is still refused, and the contract says so. The name and description rules (NFC, hidden and blank characters, the glyph rule) moved to `server/internal/shared/validation` (`Tidy`, `FirstHidden`, `HasGlyph`, `HiddenMessage`) so another module's names can use them.
- T-R5.22a §12 The Admin console's Users list (`/admin/users`, `people.users.manage`) is the first half of the screen: a segmented control (All · Teachers · Students · Admins · Disabled, each with the count `facets` gives under the same search), a search box and the table, with the Overview's `status` as one removable chip. Tab, `q`, `status`, page and size live in the URL (`?tab=&q=&status=&page=&size=`); a change of tab, search, state or size returns to page 1, and Clear filters keeps the size. Rows per page are 10, 20 or 50 (10 by default). The list is read with `placeholderData: keepPreviousData`, so the table stays on the screen while the next page loads. Bulk actions, the row menu, opening a user, Add user and Import users arrive with T-R5.22b, T-R5.23 and the second half of this task, and draw no control until then.
- T-R5.22a §12 A search of fewer than three characters (counted in NFC code points, after trimming) is not sent and the list shows its last answer with a line saying so (QC-N-15), because the server's trigram index serves three characters or more; the typed text stays in the box and the URL holds only what was sent, after a 300 ms pause. The box keeps its own text while the Admin types, so a navigation never takes a keystroke back; a change of the URL the page did not make (Clear filters, Back, a link) replaces the text. What is sent and written is the text in NFC, trimmed, cut to the contract's 200 characters, which the box also takes at most; one or two characters write nothing, so the page stays where it was.
- T-R5.22a §12 The page asked for is held to the contract's 1,000,000. A page past the end of the list goes to the last page behind the skeleton, never the empty state, and a page of an empty list stays the empty state. After Clear filters or removing the state chip, focus returns to the search box, and a visually hidden `role="status"` line, mounted before the first answer, says how many people the list holds ("Tìm thấy 7 người dùng.", "7 users found.") each time the answer changes. The role badge is in the foreground colour, and the remove button of a `ChipBox` chip has a hit area of at least 24px (24px on the small chip, 30px on the medium one).
- T-R5.22a §12 The table folds by the width of `<main>`'s content, not the window: the status column appears at 560, the role at 640, last active at 820, classes at 960 and sign-in at 1080; a column that is not shown folds into the user's sub-line (email · role · last active), and the status pill shortens ("Đổi mật khẩu") when last active is folded. Below 560 each user is a card in one joined frame. `DataTable` gains `cards`, which overrides the window-width choice between table and cards when a page decides by its own width; a table without a `card` stays a table.
- T-R5.22a §12 A status is drawn as the server decides it (DG-54): disabled, then on a temporary password, then never signed in, then active; a value this build does not know draws as active, or never signed in when the account has no last activity. Last active is a short relative time (D-017, `formatRelativeShort`: "vừa xong", "5 phút trước", "3 ngày trước", "2 tuần trước", then the date after four weeks; "now", "5m ago", "3d ago", "2w ago" in English) whose `<time>` carries the exact moment as its title. A user's initials follow DG-22; the Google mark in Sign-in is the one data indicator AGENTS.md allows.
- T-R5.22a §12 The Users list's rows carry checkboxes, and the selection holds across pages until the tab, the search or the state changes. The bulk bar offers Reset password and Disable, each one call for at most 100 accounts. Reset confirms with the delivery choice (a link by default) and refuses more than 40 temporary passwords before it calls; the passwords are shown once, with Copy all and Print, and every account a call did not reach is named with its reason and stays selected. Disable is a danger confirmation ("Vô hiệu hoá {n} tài khoản?"). With `scope.all` and `teaching.classes.write`, Add to class ("Thêm {n} người vào một lớp") picks one class from a search of the centre's active classes by class or teacher name (`GET /admin/classes`) and adds each account with `addClassMember`; one already in the class stays as it is, and one that is not an active student is named with "Chỉ thêm được học viên đang hoạt động." and stays selected. The rows have no menu, as the deck draws none. The search box shows at most 200 characters, counted in code points, whatever a link carries.
- T-R5.22a §12 Below 560px each user card carries its own checkbox under a "Chọn trang" row (`DataTable`'s `selectCards`), so the bulk bar is reachable at every width. A bulk call that reaches some accounts and not all says how many it reached above the list of the rest; Add to class counts its progress ("Đang thêm {done}/{total} người…") and cannot be cancelled while it runs, and a 429 or a 403 on one account reads as the product's sentence. The class picker, in Add to class and in Add user, has a loading line, an error with Retry and the three-character rule of the list's search (DG-221).
- T-R5.22b §12 A row of the Admin's Users list opens the user sheet at `?user=<id>` (440px, the whole width on a phone; Esc and close clear the address): the avatar, name and email; the role, shown only with `people.roles.manage`, as the deck's segments while every assignable role is built in and a select once a custom role exists, changed through a confirmation ("Chuyển {name} thành quản trị viên?", with the Admin's own body); the facts Status, Sign-in, Classes, Last active and Created; the actions `getUser`'s `can` allows, each hidden otherwise (Reset password with the delivery choice, Sign out everywhere with no confirmation, Disable with a danger confirmation that adds the classes the account teaches and a test in progress, Enable); and the recent activity. A temporary password is shown once, in a dialog outside the sheet, so Back cannot lose it; while it is shown the app refuses to leave the page and the browser asks before a reload or a closed tab. Each of the sheet's dialogs gives focus back to the control that opened it.
- T-R5.22b §12 Transfer content is offered for a disabled account that owns something (DG-56): a picker of the active teachers and Admins searched by name or email, the counts that will move, "Báo cho giáo viên nhận" on by default, and a warning naming the kinds the chosen recipient's role cannot edit (D-052), read from `GET /admin/roles` for a caller with `people.roles.manage`. The result lists what moved, the unfinished Word imports left with the account and the students the recipient still does not reach (D-051).
- T-R5.22b §12 "Thêm người dùng" (480px) takes Full name, Email, Role (Student by default) and the delivery. Email says "Nhập đầy đủ địa chỉ email" for a partial address once the field is left, and "Email này đã có người dùng" after a 300 ms pause when `GET /admin/users?email=` finds an account, or when the server answers `EMAIL_TAKEN`. Create is `aria-disabled` until the form is valid; an emailed link then opens the new account at once, a temporary password after its one showing. For a student role and a caller with `scope.all`, "Thêm vào lớp (không bắt buộc)" picks a class from the same search as Add to class, "Chưa vào lớp nào" by default; a class archived meanwhile says so and clears the choice.
- T-R5.22a (F-39) §12 The teacher cells follow the same rule: the question bank's and the question groups' Updated, the student list's Last active and the test card's "Edited …" use `formatRelativeShort`, and a cell's `<time>` carries the exact moment as its title. Sentences keep `formatRelative`, and the rule is in §12 as "Relative times, two forms".
- T-R5.20 §5 (D-022.2) `ai.credits.manage` opens the Admin console: a role holding it alone has the `admin` workspace, so it signs in to `/admin` (Overview and AI credits) instead of a 403 at `/app`. `workspace.admin` is now met by `people.users.manage`, `people.roles.manage`, `system.audit.read`, `system.settings.write`, `ai.credits.manage` or `scope.all`. No operation, permission or contract change; the web already reads `workspaces` from the server.
- T-R5.23 §12 The Users page's "Nhập CSV" opens the Import users dialog (520px): a CSV or XLSX file of at most 5 MB, the role for rows that name none and the email-or-sheet switch (DG-05). Each change reads `previewUserImport` again: new accounts, skipped addresses with up to five of them, the classes, and the refused rows under a disclosure of row, column and reason, every row code with a `vi` and `en` reason (D-039); a budget line when links outrun today's sending. "Nhập {n} người" stays paused with nothing to create, and its `requestId` is kept while the file is the same. The job is read every two seconds while the Admin is there, also with the dialog closed; when it settles the Users list is read again. The sheet's button stands under a warning that it downloads once and when it is erased; the dialog says it was downloaded only once the file has arrived, and a download lost after the server erased the sheet, a sheet taken elsewhere, a `410` and a failed sheet job each say to reset those accounts' passwords. While a sheet job runs or its sheet waits, the dialog asks the Admin to stay on the page and the tab asks before it closes. A file over 5 MB is refused before it is sent, with the CSV UTF-8 way out (D-013). §15 `previewUserImport`'s `classes` names only the classes a new account joins.
- T-R5.26 §12 The Admin console's audit log is at `/admin/audit` (`system.audit.read`), ten entries a page, newest first, with its category, search, date range (a preset or two custom days) and page in the address. The categories are the segmented control with the count each holds from `facets`, grouped for the language and shown at zero, which follow the search and the range and not the category. A row shows When (without its year, in the viewer's zone), Who (the system for an entry with no actor), Action (the `audit.action` sentence, humanised when the client has none) with a dot for its category, Entity, IP and a chevron, folding When, Entity and IP into the first two columns as the content narrows (700, 860 and 1040 px); it opens to show what it changed, as the old value struck through and the new one, any other detail the entry recorded, and the device. "Reset" clears the search and the range and keeps the category. An entry about a role, a question, a data export or an import reads as its type alone, because the server names only the rows of the kinds `AuditEntity.label` lists, and "deleted" is said only of those. A search is at most 200 characters, and a page past the last is replaced by the last.
- T-R5.26 §12 Export opens a dialog: a period (7 days, 30 days, this year, each ending today, opened on the shortest that reaches back to the first day of the range in force, or on this year, with a line saying the file leaves older entries out when the period chosen does not reach that day), a format (CSV or JSON) and, while a category or a search is set, "current filters only" (on at first), which narrows the file by those two. The range of the list is not sent; the period is the export's own. A period of more than 100,000 entries asks for a shorter one. One export runs at a time; while it runs the submit says so, and closing the dialog by any means cancels it. `DataTable` gains an `expansion` (a row opens a panel under itself) and a `hideHeader` column, `Segmented` groups the thousands of a count for the language, `Pager` draws no size control for one size, and the dropdown menu gains a radio item.
- T-R5.27 §12 The Admin console's API reference is at `/admin/api` (`system.api_reference`): the contract's OpenAPI and `info.version` and its endpoint count from `getApiReferenceSummary`, a card for each tag of the contract with its name and blurb in both languages (a tag the client has no words for is drawn by its name, and `api-groups.test.ts` fails when the contract has one), the base URL with Copy, the contract as `openapi.json` (the document the API serves, not the deck's `openapi.yaml`) and a button that makes the docs session and opens `/docs` in a new tab, opened in the click and cut off from the page. A group's card opens the reference at `#tag/{tag}`. The note says what is true: the session reads the documentation and does not call the API for the person (DG-10).
- T-R5.27 §12 R4's Settings no longer lists API reference. `/teacher/settings/api` goes to `/admin/api` for who holds `system.api_reference` and to Profile for anyone else.
- T-R5.24 §12 (QC-RP-3, -4, -6, -7, -8) The matrix's label column stays in view wherever the matrix scrolls sideways, which is from 8 roles at 1440 and 6 at 1024, and at any number at 360: 15rem wide, 10rem below a content width of 768px, with the group headings' text pinned beside it, so a cell is never toggled with its permission scrolled out of sight, and a focused cell scrolls clear of the column. A role description wraps at any character, so a long address stays inside its card. The carousel's dots wrap to a second row where one row would leave the screen. When the role chosen under "Sao chép quyền từ" is no longer offered after a refused New role, the dialog says so and holds Create until another choice is made, so what is drawn is what is sent. On the Admin card, whose surface inverts, the focus ring takes the card's foreground colour, which holds 3:1 in both themes.
- T-R5.25 §12 The Admin Classes screen (`/admin/classes`, `scope.all`) lists every teacher's classes from `listAllClasses`: Active and Archived with their counts, a search of the class's or the teacher's name, and `?teacher=disabled` as a removable chip. Class and Students always show; Teacher joins from a content width of 600, the join code from 760 and Created ("Th6 2026") from 900, and a folded teacher joins the sub-line. Rows open nothing. A code reads in full with Copy and Rotate beside it, Create code on a class without one; an archived class's code is not rotated (the server refuses it, `ErrClassArchived`), and an archived class admits no student, so the Archived tab draws its code as "—" with nothing to copy and its menu is Edit, Change teacher and Restore (DG-220). While joining by code is off, Copy, Rotate and Create stay, paused with the centre's sentence (D-028). New class picks the teacher from every active account of the Users table's Teachers and Admins tabs, a shared name followed by the email, the server's `INVALID_RECIPIENT` deciding; Edit class shows the teacher read-only with Change teacher beside it, and Change teacher tells both teachers unless switched off. Edit, rotate, archive and restore are the teacher workspace's operations.
- T-R5.25 §12 Every select's list is at most the viewport less 2rem wide, and an option or a chosen value too long for it is cut with an ellipsis; the full text stays the option's accessible name (D-056).
- T-R5.35 §8 The Admin's AI credits page is built at `/admin/ai` (`ai.credits.manage`, lazy): the month's pool (the figure at 28px; a 10px bar that turns warning from 75% and danger from 90%; a projection tick at the server's `onPace`, never one computed in the browser), the requests waiting, the teachers by the share of their allowance used, and the rules, docked through `StickyAside` from a content width of 900. One query, `["admin","ai-credits"]`, feeds the page and the sidebar's count of requests, so a request decided elsewhere leaves both on the next read. A `501 AI_OFF` reads as one sentence, draws no card and is not retried.
- T-R5.35 §8 A rule saves as it is chosen, one request at a time: the chosen option shows at once, a refusal puts the one in force back, and a figure the maintenance command set that the buttons do not offer is shown as an option too. The allowance dialog sends only what the Admin changed (a custom figure of 1,000 to 10,000,000 sends `custom: true` with `credits`, the default sends `custom: false`, the switch alone sends `paused`), a dialog closed without a change sends nothing, and a figure below what the teacher has used is the server's refusal, shown in the dialog. A custom teacher opens on their own figure, their allowance less what approved requests added.
- T-R5.35 §12 Where the page departs from the deck: "Add credits" is the deck's outline button, not the primary one the plan named; the pace reads "~156,100" because Be Vietnam Pro has no "≈" (`font-coverage.test.ts`); the Vietnamese "Near limit" is "Gần hạn mức" so the status column stays 124px beside "Chạm hạn mức"; a teacher's status pill and pencil wrap together, so the pencil is never alone on a line as the deck's own row leaves it between 560 and 640px; and `SettingsCard` takes `headerClassName` for the 14px 16px header the deck gives these two cards.
- D-055 §12 Assignment detail › Questions is the item analysis and its AI insights alone, as on main since v0.11.9 (#727). Settings › Test & timing's Test row links the test once its versions are read and, under the version's facts, says that students get the pinned version, or took it once the assignment is closed.
- T-R5.32 §5, §6, §8, §9, §13, §15, §16 The sections caught up with what R5 merged: eleven open operations and `PASSWORD_CHANGE_REQUIRED` (§5); the R5 guards and the new §5.7, Admin user management, with activity and statuses; Data & privacy and Plan & usage in §5.6; joining by code switched off in §6.2 and the per-user limits of the Admin's credential operations in §6.5; the Admin console and `/admin/exports/:id` in §8, without the "Availability: R5" line; the front door's policy in §9; the R5 tables, columns, the retention sweep, the maintenance role and its grants in §13; the Admin's classes, audit log, transfer, retention impact and API reference operations, the error codes and the removed answer in §15; and in §16 what R5 has built and what is still open. A second pass covers T-R5.1, T-R5.21, T-R5.30 and T-R5.36: the web's redirect of an old `/admin/*` bookmark stays with no release planned to remove it, independent of the server alias v0.12.0 removes (§5.4); no lookup of a pre-v0.8.0 code (§6.5, §13.3, with `class_join_codes_live_encrypted` in the table sketch); `join_codes.rotated` kept and no longer written (§15); the Overview and the working Users badge (§8); every console, the Admin's included, on the deck's geometry and the theme (§12); `getJoinCode`'s `legacy` always false and `getDashboard`'s dropped fields (§15); and §16 with only T-R5.34 open once T-R5.33 merged.
- H-04b §9 A tab that learns its session was taken over (a 409 on a save or a play, or a read that answers `superseded`) sends the events it holds once, under that session, and records nothing until it holds a session again. "Tiếp tục làm bài" keeps the tab's held session until the resume succeeds. §10.6 The pagehide beacon carries at most about 60 kB and leaves what it could not take buffered; submitting sends every waiting event; a reload is not an away episode.
- H-05 §7 An option or a blank keeps its id when its question is saved. In a write, one sent with an id the question holds is updated in place (ordinal, text, correctness and formatting, or a blank's accepted answers replaced under the same id); one sent without an id, or with an id the question does not hold, is created with a new one; one not sent is deleted. A held AI check finding therefore still names the same option or blank after the teacher saves the question, and the check's "Apply fix" no longer refuses for that reason alone.
- H-05 §15 `POST` and `PATCH /teacher/questions`, and the group member writes, follow the same rule for `options[].id` and `blanks[].id`. A create ignores every id it is sent. An id sent twice in one write updates once and creates the second. No migration, no new operation, no new permission, and no change to the contract's shape.
- T-R5.8 §15 Five operations under `/admin/roles`: `listRoles` and `createRole`, `updateRole` (`PATCH /admin/roles/:id`), `setRolePermissions` (`PUT /admin/roles/permissions`), all `people.roles.manage`, and `listAssignableRoles` (`people.users.manage`). A role is never deleted (DG-52). Seven new error codes: `ROLE_NAME_TAKEN`, `ROLE_NOT_ASSIGNABLE`, `ROLE_LOCKED`, `STUDENT_NEEDS_TAKE_TESTS`, `KEY_NOT_GRANTABLE`, `CANNOT_ACT_ON_SELF` and `TARGET_ROLE_NOT_ALLOWED`.
- T-R5.8 §5 Every role write is held to the subset rule (`access.CanActOn`): a caller acts only on a role whose permissions, `learning.take_tests` apart, are their own, grants or revokes only keys they hold, and never changes their own role's permissions, except the Admin role's `learning.take_tests` cell. A matrix save is one transaction and refused whole. It and `updateRole` make every cached principal on the machine that served them be read again on its next request.
- T-R5.8 §13.5 The app role may now insert roles, update the columns a role command changes and add and remove grants (`00129_grant_role_writes.sql`). It still cannot delete a role or write `app.permissions`.
- T-R5.8 §15 `createRole` and `updateRole` store a name and a description in Unicode NFC, so the composed and decomposed forms of one name are one name, and refuse a name that holds a line break or a control, format, line- or paragraph-separator character. At most 200 roles exist, the built-in four included; `createRole` past that answers `422 ROLE_LIMIT_REACHED`. `AssignableRole.studentTarget` says a custom role with no permission is a student target. The role operations promise propagation to another machine "within about ten seconds".
- T-R5.8 §13 Advisory lock `(73819, 44)` serialises role creation against the limit (`docs/plan/20-data-model.md` §28).
- T-R5.8 §15 `createRole` and `updateRole` refuse a name that has no letter, digit, punctuation mark or symbol (a lone combining accent, a variation selector), and, in a name or a description, any character that is not graphic: a control, format, line- or paragraph-separator, private-use or unassigned code point, and the blank fillers the Hangul filler, its two jamo forms, the halfwidth filler and the Braille blank. A description may still hold line breaks, as the Edit role dialog's text area sends them. The refusal names the first offending code point in `details`.
- T-R5.8 §15 The 60 characters of a name and the 300 of a description count the text after NFC. The schema's own bound on the text as sent is four times that (240 and 1200), so a name typed decomposed is no longer refused before it is composed.

**Changes since v0.114**

v0.11.11 is a patch release that finishes the owner's change request CR-001 (2026-10-19) to the design team's answer (`docs/design/deck/page-width-proposal/AI Generate Sections.dc.html`). No schema, no new operation, no new permission; `count` on `AiGenerateRequest` becomes any whole number from 1 to 8.

- §8 Generate in the builder has a **scope**: *Một phần* / *One section* (the form of v0.11.10, redrawn) or *Cả đề* / *Whole test*. The question style is two radio cards, each with a line under it, and starts from a passage only when the open section holds one. A standalone run names the section new questions join on a card with "Đổi" / "Change" and the switch "Hợp với phần này" / "Fit this section"; with the switch off the section is not read, the questions still land there and the topic is required. The count is a stepper from 1 to 8 (5). The footer names the ceiling: "Tối đa 200 tín dụng · còn {left} trong tháng này"; with less left than the ceiling it says so and the run does not start.
- §8 *Whole test* is a plan, one row per saved section in the builder's order: a count from 0 to 8, and for a section with passages "Theo từng bài đọc" / "Per passage" (the count per passage, into each passage's group) or standalone; its types (preset from the section's own) and its level (the section's commonest, or the shared level). A section with no title, instructions or questions cannot be planned. The plan is at most 40 questions and 5 calls. Each section, or each passage of a per-passage section, is **its own call** reserving its own ceiling, so the run states "Tối đa {200 × calls}"; the calls run together, the panel shows each section writing, done or failed, and a failed section is tried again alone, for its own ceiling, while the others stay. Results are grouped by section, with select-all per section; "Thêm {n} câu vào {k} phần" saves each section's picks in order, and when one save is refused the earlier ones stand, those picks leave the list and the panel names the section that failed.
- §8 A section removed while its questions wait is named, and the panel asks for another section instead of failing the save (DG-223).

**Changes since v0.113**

v0.11.10 is a patch release after the owner's request (2026-10-19, change request CR-001): "Generate questions" wrote only from a shared text, so a section of standalone grammar or vocabulary questions could not be filled from it. A topic was refused as too short, a pasted text gave questions that said "according to the passage" and landed without it, and nothing of the section reached the provider. No schema, no new operation, no new permission; the request gains two optional fields.

- §8 Generate has a **Question style**: *Standalone* ("Câu độc lập") or *From a passage* ("Theo bài đọc"). It starts from a passage where the page offers one (the builder with a shared-context group, "Explain results with AI") and is standalone otherwise (the bank, a test with no group). From a passage is unchanged. Standalone takes a **Topic or notes** of 3 characters or more, and every question carries what it needs to be answered and names no passage, recording or other question. In the builder, "Fit {section}" (on by default) sends a section: the one new questions join, or another saved section of the test chosen under it, an empty one included. It sends the section's title, its instructions and the type and prompt of every question in it, group members included, never a key; the topic is then optional, unless the section has no title, instructions or questions. The kept questions land in the section that was read; if that section was removed meanwhile, the panel says so and adds nothing (DG-222).
- §15 `AiGenerateRequest` gains `standalone` and `sectionId` (with `testId`, resolved only inside that test; another teacher's test or a section the test does not hold is `404`). `source` is 3 characters or more in the schema; a source read from a passage still needs 40. One call, the same ceiling and limits. A draft whose prompt repeats, word for word, a question of the section or an earlier draft of the same answer is dropped, and so is a standalone draft that points at material it does not have ("according to the passage", "in the recording", "the conversation").

**Changes since v0.112**

v0.11.9 is a patch release of two hotfixes after the owner's report (2026-10-19). The first: "Make a variant" did not work on a real test. The owner's test had all its questions inside shared-context groups, and a variant read only the standalone questions, so it answered "There is nothing for the assistant to read yet." (`422`), the limit v0.11.4 stated. A long test of standalone questions failed another way: one call for the whole draft, with room for 6,000 tokens of answer, could not come back inside the 60 seconds a call has, the proxy's idle timeout, so the teacher saw `503 AI_UNAVAILABLE`. No schema, no new operation, no new permission and no change to a request or a response.

- §8, §15 "Make a variant" covers the members of a test's groups as well as its standalone questions, in the builder's order and numbering, each with its group's passage. A member's changes are written to the copy's own group (a copied test's groups are its own), a standalone question's to a duplicate of it, as before. A member whose group fixes the order of its options is not reordered, and a member that answers a gap of its group's passage is not reworded. The v0.11.4 limit below is lifted.
- §15 One `makeTestVariant` request is a bounded pass, like the bank clean-up: it reserves its 300 credits once, asks about 8 questions per call, at most five calls at the same time inside 45 seconds, and ends with one settlement of what the calls were billed. The changes of every call that answered usably come back in paper order; a call that failed or ran out of time leaves its questions out of the answer, so the variant copies them as they are. Only a pass in which no call gave a usable change is `503 AI_UNAVAILABLE`.

The second (#727, web only): the Questions tab of Assignment detail drew more than the deck.

- §12 Assignment detail > Questions is the item analysis and its AI insights alone, as the deck draws it; the version card and the read-only paper below it are gone, and the version's facts stay in Settings > Test & timing.

**Changes since v0.111**

v0.11.8, the other two hotfixes, from the email round-trip review (D-032, D-034): a quoted address could be stored and then not printed back, and one account's login budget could be sidestepped by spelling its address differently on each try. No schema, no new operation, no new permission and no change to a response. The AI panel hotfix of the same release is in the entry below.

- §15 Every contract `email` field (login, `createStudent`, `updateStudent` and any other `format: email` parameter) admits a value only if the bare address it yields parses again to the same address. `"qc tp"@example.com` is refused with `400 VALIDATION_FAILED` naming `email`, and no row is written; `Name <addr>` and a quoted atom that needs no quotes (`"a"@x.co`, stored as `a@x.co`) are unchanged. Rows already stored are not repaired; `docs/setup/operations.md`, "Stored emails the API cannot print", has the read-only query to run before and after the release.
- §6.5 `POST /auth/login` counts one account once, however its address is written: the 10-a-minute per-address-and-email and the 20-an-hour per-email budgets key on the lower-cased bare address, the one the sign-in looks up, so `N <a@x.co>`, `"a"@x.co`, `a@x.co (note)`, `A@X.CO` and ` a@x.co ` spend one budget. The limits do not change. A value that does not parse keeps its own key and is refused `400` as before.

**Changes since v0.110**

v0.11.8 is a patch release of three hotfixes. This entry is the first, after a teacher's report (2026-10-14): closing an AI panel threw its results away, and getting them back meant running the assistant, and paying for it, again. The other two, from the email round-trip review, are in the entry above.

- §8 An AI panel keeps its session while the page that opened it stays open. Closing the drawer by Esc, the backdrop, Close, Cancel or "Open question" does not end it: the setup fields, a run still in flight and the suggestions a run answered are there when the entry point is pressed again, and a run that finishes while the drawer is closed is waiting in it, and says so in a toast ("Finished. Open it to see the results.", or "It didn’t finish. Open it to see why.") whose Open reopens that drawer; a run the teacher stopped, or whose page was left, says nothing, and the toast goes once the drawer is open again, and when the page is left. While another drawer is showing it waits for that one to close. Done, a primary's successful write and Start over end it, and so does leaving the page or opening another test, which also aborts a run that has not answered. The bank's "Open" on a near-duplicate still leaves the page and so ends the clean-up.
- §8 A check's finding whose question is no longer in the test is left out of the list and its count. Generate's "Add {n} to {section}" names, and writes to, the section the builder is on when the questions are kept, not the one it was on when they were made; a group the passage came from stays the destination.
- §8 A check's one-click fix names an option or a blank by id, and the server gives a question's options new ids whenever it is saved, so a finding held across a save can no longer be applied. "Apply fix" then fails in the panel with a sentence ("This fix no longer matches the question ..."), writes nothing, keeps the finding and does not report success; "Open question" and "Dismiss" are still there. The bank clean-up's "Tags added to {n} questions" counts the questions the write changed, and says so when it changed none.

**Changes since v0.109**

A clarification, no behaviour change (ledger F-33).

- §7 The `true_false` answer form is legacy input. The engine writes `choice` for a true/false question, and the server grades both.

**Changes since v0.108**

v0.11.7, a hotfix after the owner's report (2026-10-14): dragging a question into a group and out again left a second bank question each time (`docs/plan/74e-e1-group-move.md`, "After release").

- §7.3 A member copy remembers the bank question it was made from. Dragged out of its group with its content as it was copied, it goes back as that original: the copy is removed, the original takes its place in the section at the drop position, and no bank question is added. A copy that was edited since stays a new bank question, as before, and the builder says it was saved as a new question because it had been edited. A copy whose original is deleted, is another teacher's or is already in the test leaves as a bank question without a word. A move between groups or within one keeps the memory.
- §15 `POST /teacher/tests/:id/questions/move` answers `restored` and `editedCopy` beside `copied`. No new operation or permission. One nullable column, `questions.copied_from_id`, and its index (`docs/plan/20-data-model.md` D-50, §48).

**Changes since v0.107**

E1: v0.11.6, after a teacher's escalation the owner decided on 2026-10-14 that a question can be dragged into a shared-context group in the builder and out of one (`docs/plan/74e-e1-group-move.md`). It reverses D4's default, which kept a bank question out of a shared group (`docs/plan/74d-d4-deck-update.md` Q8, DG-186).

- §7.3 A standalone question dragged into a section's group becomes a member copy and the bank question stays. A member dragged out keeps its id and becomes a bank question and a unit of its section. A member moves between a test's groups, or within its own, in place. A member that a material gap is bound to does not leave its group. The test revision and the revision of each touched group guard the move. The next publish freezes the new structure, and a version diff against the draft reads a copy into a group as one question removed and one added.
- §8 The builder's outline: a grip on each member row, the group's header as a drop target, and a menu and a keyboard path for every move.
- §15 `POST /teacher/tests/:id/questions/move`, the only operation added. No migration, no new permission, and no change to a published version, a deal or an attempt.

**Changes since v0.106**

v0.11.4, a hotfix after the owner's report (2026-10-14).

- §8, §15 "AI check" reads the members of a test's shared-context groups as well as its standalone questions, in the builder's order and each with its group's passage; a question's number is the builder's, one per question counting across the sections. It answered "There is nothing for the assistant to read yet." for a test whose questions were all members of a group, because it read only the standalone questions of a section.
- §8, §15 "Make a variant" still covers standalone questions only. A variant duplicates bank questions and writes each change to the duplicate, and a group's members cannot be duplicated that way: the members are copied as they are, and a test whose questions are all members answers the same message.

**Changes since v0.105**

v0.11.3, a hotfix after a teacher's report (2026-10-14).

- §12 The builder's Generate adds its questions where their source belongs: from a passage a shared-context group holds, to that group as new members; from pasted text, a topic or nothing, to the section, as before. The builder used to append every generated question to the section, so questions written from a group's passage landed outside the group that shows it.

**Changes since v0.104**

D4, T-D4.18: the release review of listening (#602).

- §11.3 Leaving the test page forgets every remembered place, as a reload does, so coming back to the same attempt or starting another spends a play. The text said "cleared with the attempt"; the player restored a place after the page had cleared it, and a new attempt in the same tab could resume one for free.

**Changes since v0.103**

D4, T-D4.12: the engine and the teacher's AI surfaces described as D4 built them. No behaviour changed in this version; the text caught up with T-D4.4 to T-D4.10a, T-D4.22 and T-D4.36 to T-D4.38.

- §9 The engine shows one question at a time, except a run of a cloze's gaps, which is one screen with its own line, chips and gap card, stepped over as a whole; every gap keeps its number, square, flag and points (T-D4.10a). A section's title and instructions stand above each of its questions, not only the first (T-D4.5). The stimulus pane's kicker and heading and the question pane's surface and widths are stated. "Navigation" replaces "Footer": the sections rail from 900px, or 1180px beside shared content, with the key hint in the footer; the grid button and the question sheet everywhere else, a bottom sheet below 768 and a 560px card from it; three square states; no strip (T-D4.4). The arrows move by screen, and Esc also closes the drawer.
- §12 "One breakpoint, 768px" is the shell's and the engine's chrome; a new bullet records the engine's other thresholds (420, 900, 1180, the drawer's 88% up to 420px, and the 1024px sizes) and their one width source. The touch-target bullet names the rail's 34px squares, the drawer's handle and close button and the sheet's 44px and 42px squares in place of the strip; the engine's question column is 720px alone. The recording card's lime track is the audio player rule's one exception.
- §10.4 The assignment's Flagged count leaves out voided attempts, as T-D4.22 built it.
- §8 The grading card and Assignment detail › Questions draw a line, not nothing, while "Let AI read student answers" is off; Settings › AI assistant says the date the allowance resets and shows a waiting request. No "Availability: D4" marker is left in §8 or §12.

**Changes since v0.102**

D4, T-D4.21b: Grading when nothing is left to mark, and papers ready to finish.

- §8 The grading page's empty states and its "Sẵn sàng hoàn tất" list: "Đã chấm xong tất cả" only after a complete check of the papers, each paper's check read fresh before Finish, the next paper's check after a Finish, and the list folded below the panes while answers wait. Finish stays explicit.

**Changes since v0.101**

D4, T-D4.16: the teacher's three previews draw the take-test engine in their frames.

- §7.3 and §12 The builder's preview, Test detail and the import's "Preview and create" hold the take-test engine, answerable, with what is chosen kept only while the preview is open and nothing saved, recorded for integrity or counted as a play. The header has the "Student view" chip in Submit's place and no leave button; the timer's place holds a pill reading "––:––", named "The time limit is set when the test is assigned"; the save line reads "Answers here are not saved."; Finish says "This is a preview. Students submit here." (DG-188).
- §12 The engine's 1024px sizes and its 44px floor follow a preview frame's width, so the phone frame on a wide window draws a phone's controls.

**Changes since v0.100**

The bank clean-up is a bounded pass, not one call (T-D4.32 follow-up 1).

- §15 One `cleanUpQuestionBank` request reserves its 200 credits once, makes at most five calls to the provider at the same time inside 45 seconds, and ends with one settlement of what the calls were billed. Tags are suggested for the first 200 questions without any, 50 to a call; duplicates are looked for by comparing every pair of the questions read by their words, and one call judges the closest pairs, cut to the best that fit 100,000 bytes, at most 20 returned. The 300,000-character cap and the first-60 cap are gone; `truncated` also covers a part of the pass that failed or ran out of time, a duplicates call cut to fit its size, and a search for look-alikes that stopped at its work limit. The shapes of the request and the response did not change.

**Changes since v0.99**

D4 follow-ups: the grading leave guard counts a filled score, and the phone's shared content is described as T-D4.7 built it.

- §12 On the grading card, leaving the page with a score filled from the suggestion and not yet saved asks first ("Rời trang khi điểm chưa lưu?"), as a typed comment already did.
- §7.3, §9 and §12 Below 768px a group's shared content is a drawer from the left over the question, opened from a handle at the screen's edge or by a swipe, not the "Ngữ liệu | Câu n" switcher T-D4.7 removed. The Panes bullet says how it opens, closes, nudges the first time and keeps its place; nothing it describes changed in the product.

**Changes since v0.98**

D4, T-D4.40: the AI assistant (D19 to D22, decided by Thuong on 2026-10-10). The server side is built (T-D4.30 to T-D4.33); the web surfaces are T-D4.34 to T-D4.39, and all have shipped: T-D4.34, the panel and the builder, bank and Test detail entry points; T-D4.35, the question editor's "Write with AI" and "Suggest wrong options"; T-D4.36, the grading card's "Suggest a score"; T-D4.37, Explain results; T-D4.38, Settings › AI assistant; and T-D4.39, the import card.

- §1.3 The assistant suggests and never decides, and its credits are a budget, not a payment.
- §2 The provider is Anthropic's API, called through `platform/anthropic` behind the ai module's `Completer` port. Two tiers, their models and their prices are configuration, and no model identifier is committed. With `ANTHROPIC_API_KEY` unset the assistant is off.
- §8 The teacher's AI surfaces, Settings › AI assistant, and the Admin "AI credits" page (Availability: R5; until then `cmd/maintenance ai-credits`).
- §12 The panels' rules: the acceptance rule, the disabled-with-reason rule, the credit note and the failure states.
- §13.10 The six AI tables, the two constraints that make the pool a hard stop, and the append-only `ai_usage_ledger`.
- §15 Sixteen operations under `/teacher/ai/*` and `/admin/ai/*`, `PublicStatus.ai`, `UserPreferences.ai`, `readWithAi` on the import, three notification kinds (twelve in all), the AI error codes and the rate limits.
- §16 "Read with AI": a scanned PDF is read by the assistant when the teacher's import asks for it, and is refused as before when it does not. The "no OCR" and "text layer only" sentences say so.
- §17 Decision 4: cloud AI processing is on for the assistant's features (D19), with per-feature minimisation (D20) and a pool-constrained budget (D21).
- "Changes since v0.7" and "Changes since v0.41": the sentences that kept cloud processing a candidate and ruled out OCR are marked superseded for these features.

**Changes since v0.97**

D4, T-D4.9: a recording that cannot be paused (DG-183).

- §11.3 With `allowPause` false the card's button is inert while the recording plays (`aria-disabled`, 45% opacity) and the status says the recording can't be paused, before the first play and while it plays. A pause from elsewhere (a headset button, another recording, leaving the question or the group, a lock) still happens, reads "Paused", and Resume continues it for no play; nothing new is recorded.

**Changes since v0.96**

D4, T-D4.8: the recording card in the stimulus pane, and what spends a play (DG-193).

- §9 A shared recording's card stands at its audio node in the stimulus pane, the drawer below 768px, and no longer in the question pane; with several recordings each card is headed by its node's label.
- §11.3 The engine's player is the deck's recording card: a 52px button (Play, Pause, Resume, Play again), the track, the time and a play counter, and a status line. A play in progress keeps its place for the tab's life when its question or group is left, and starting one player pauses the others.
- §11.4 A play is spent when playback starts with no play in progress; a resume spends none and sends no `audio_play`. A place that cannot be put back counts as a play.

**Changes since v0.95**

The import workspace of the approved page-width design (DG-207, Decided).

- §8 Upload and setup and Processing are one page per import: the Sources pane beside the status pane, stacked below 960px of content. `/teacher/imports/new` is the draft and starting it replaces the address with `/teacher/imports/:id`, which stays the same through every state; a committing or committed import redirects to its confirm page. Pasted text is read as it is typed in the status pane, listing only what needs checking.

**Changes since v0.94**

The page frame's follow-up (DG-205): the lists' columns follow the approved sketch, and Settings caps its columns.

- §12 The lists follow the design's sketch: Assignments shows Assigned to from 1240px of content, Submitted from 760 and a To grade column from 900; the Imports history adds Source from 1240. Settings' fields take at most three columns.

**Changes since v0.93**

R4, F-68 web part: the media library says what becomes of a replaced or deleted file, before and after.

- §11.2 The Replace and Delete dialogs say, before the action, that the old file is kept for the published tests that use it (each test counted once) and deleted seven days after none does, or, when none does, deleted for good seven days later and not restorable, and offer the file's download. The toast after it names the date from `previous.deleteAt` or `deleteAt`, or that the file is kept for the tests that hold it. The Storage card counts `heldBytes` in what is used and lists the held and the pending files with the earliest date. A replacement refused for room while published tests hold the file says the library needs room for both files, and a 429 says how long to wait. No bell, no restore (DG-206).

**Changes since v0.92**

R4, F-68 hardening: the sweep can be switched off, and its last step survives the end of its time.

- §11.2 `MEDIA_RETENTION_SWEEP` (`on`, the default, or `off`) stops the media sweep on the machines that read it. Once the sweep has deleted an object it finishes the mark, the audit row and the commit under their own time, and logs the file at ERROR if it still cannot. A bank question's write that names a removed file in that instant answers as a missing file, not a 500.

**Changes since v0.91**

The design team's page-width design, approved by the owner on 2026-10-12 (DG-205, Decided). Numbered v0.92 to stay clear of v0.90, the deck update on `work/deck-d4`.

- §8, §12 Every route in `TeacherLayout` renders in one page frame: the full content width up to `--page-max` (1600px), centred beyond it at every width, 2560 included, inside gutters of 14, 28 and 40px. A route's handle no longer declares a width (it was 1320 by default, 1080, 860, 720 or full); the import review alone keeps `width: "full"`. Containers fill the frame; a field is at most 480px wide and prose at most 72ch. The student app's columns are unchanged.

**Changes since v0.90**

R4, F-68 (v0.90 is the deck update on `work/deck-d4`): a replaced or deleted media file is kept for the tests that use it, then removed.

- §11.1 The quota counts the library and the replaced or deleted files that something still uses, so a replacement that published versions hold needs room for both files. `replaceMedia` answers `previous` (the old file, the versions that hold it, a URL to download it, and when its object goes), declares its 429, and `deleteMedia` answers 200 with the same shape where it answered 204. `usage` gains `heldBytes`, `pendingBytes` and `pendingDeleteAt`.
- §11.2 A file that left the library stays in storage until seven days after nothing names it, then the API's sweep deletes its object and marks the row; nothing restores it and nothing notifies the teacher.
- §13.3 `media_assets` gains `unreferenced_at` and `purged_at`; a trigger on the six tables that name a file refuses a purged one and stops the wait of a retired one (migrations 00111 to 00113, `docs/plan/20-data-model.md` §45).
- §15 The media lines.

**Changes since v0.89**

D4, T-D4.13 (DG-183): a teacher can stop students pausing a recording.

- §7 `AudioPolicy` gains `allowPause: boolean`, default true. A student receives `StudentAudioPolicy`, the same four fields all present, for a question's audio and for a group's recording.
- §11.1 The audio controls are four: `maxPlays`, `allowSeek`, `showTranscriptAfterSubmit` and `allowPause` ("Students can pause", default **true**), on a question's audio and on a group's recording. A create that leaves it out stores true. An update that leaves it out keeps the stored value, of the same question by its id, of a group's member question by its id in the bundle and of a recording by its id, so a tab loaded before the release or a recovery draft from the device cannot switch pausing back on; an audio policy or a recording that is new in the request is a create. Publish, restore as a draft, duplicate and group copy carry the value, and a version freezes it.
- §13 `questions.audio_allow_pause` and `test_version_questions.audio_allow_pause` are nullable and read as true when NULL; `group_recordings.allow_pause` and `test_version_group_recordings.allow_pause` are `boolean NOT NULL DEFAULT true` (migrations 00114 to 00117).
- §15 `createQuestion`, `updateQuestion`, `createQuestionGroup` and `updateQuestionGroup` accept `allowPause` and answer with it; the student's paper, the preview and the result send `StudentAudioPolicy`.

**Changes since v0.88**

R4, M1 of the v0.10.0 release review: a device's choices from v0.9.0 move to the account once.

- §5.4 After sign-in or a session restore, a theme, language or "Larger text in tests" the account does not hold, and that this browser stores as a choice made there (`quizzivy.theme`, `quizzivy.locale`, `quizzivy.testText`), is applied and saved to the account once, through the same writes Settings uses. A value the account holds always wins; nothing is written when no valid choice is stored, nor for a value the app copied there from an account; a failed save keeps the device's choice on screen, says nothing, and is tried again at the next sign-in.

**Changes since v0.87**

R4, F-67: a replaced legacy join code keeps its use count.

- §6.1 The sealed code `jobs.RotateLegacyJoinCodes` issues keeps the old code's use count with its expiry, use cap and creator, and no longer starts at 0 uses. A class whose legacy code had reached its cap gets a code that is used up (`JOIN_CODE_EXHAUSTED` on the next join), not one that admits `max_uses` more students; its teacher issues a new code when they want to admit more. A code below its cap keeps what was left of it, and a stored NULL cap stays NULL with its count carried.

**Changes since v0.86**

R4, F-66: a sign-out finishes when the client has gone.

- §5.4 `POST /auth/logout` revokes the refresh family under its own ten-second budget, which the end of the request does not cancel, so a tab closed during sign-out still ends the session. A refresh keeps running on the request's own context; the window it leaves (a rotation committed whose answer never arrives) is recorded under R-06 in `docs/plan/30-risks.md`.

**Changes since v0.85**

R4, the sections brought level with the release (T-R4.50, the Tech Lead's half). No behaviour changes: each line below is a body section that still described the console before R4.

- §2, §3, §5.4 The teacher's tree is `/teacher/*` in `TeacherLayout`; `TeacherWorkspace` holds it, `StudentArea` and `homePathFor` send staff to `/teacher`, and a `/admin/*` address redirects to the same path under `/teacher` until R5 builds the Admin console at `/admin`. `AdminLayout` is gone.
- §7.1 Prompts and explanations are written in the rich editor for every teacher; the opt-in `VITE_RICH_QUESTION_EDITOR` is gone. Options stay plain inputs unless `VITE_RICH_OPTION_EDITOR` is on.
- §8 The teacher's routes and screens as R4 built them, with the shell: the sidebar, its stored state, the 768px drawer and the content-width thresholds.
- §9, §12 The teacher console follows the theme; nothing forces light any more.
- §10.4 The teacher's integrity view (D8): the roster's focus-loss count and flagged rows, the attempt sheet's compact timeline, the attempt page's Integrity tab, one danger tone for "Flagged".

**Changes since v0.84**

R4, the sections brought level with the release (T-R4.50, server half). No behaviour changes: each line below is a body section that still described an earlier state or never described an R4 change.

- §6.1, §6.4, §6.5, §13.3, §13.5 The legacy rotation is done, not planned. The text now says what `jobs.RotateLegacyJoinCodes` does at start-up (per-class transaction under advisory lock `(73819, 41)`, the two-minute budget, what the new code keeps, the audit, the teacher's notice) and what stays until R5 (the scheme-1 lookup for a revoked or expired row). The class screen shows a code in full, at `/teacher/classes/:id`.
- §11.1 A question's media is one audio file or one image; an image carries `mediaAlt` (1 to 1000 characters), which belongs to the question, is frozen at publish, reaches students beside `media`, and is refused for any other media. Replacing a file with one of the other kind is `415 MEDIA_KIND_MISMATCH`.
- §13.3 The media library's columns and the size limit by kind (D-29), the question and frozen level and skill (D-31), `test_versions.change_note` (D-32), the assignment's review options and note (D-34, D-35), the rule that an attempt in progress follows its window and an attempt starts under the window as it stands when it commits, the notification tables (D-28) and the import draft counters and text source columns (D-40, D-41). §13.7 records a data-only migration with a Down that does nothing (00103, D-38).
- §15 The test versions' operations and fields (`changeNote`, `testUpdatedAt`, `assignmentCount`, the diff), `MonitorRow.extendedTo`, the Word import operations including `pasteImportSource`, and the notifications' kinds, switches and producers. The teacher's lists are offset-paginated by `page` and `limit`; the `cursor` parameter the tests, questions and media lines named does not exist, and only `GET /me/notifications` is keyset.
- §16 The pasted-text source as built: the paste mode of the upload page, plain text only with `TEXT_MARKS_UNAVAILABLE`, the 100,000 code-point and 20,000-line bounds, the conventions `rules-v3` reads for text sources, and the one-line answer key read in Word and PDF files too (#233). Recognition is `rules-v3`, no longer `rules-v2`.

**Changes since v0.83**

R4, an archived class takes no new join code (F-64):

- §6.4, §15 `rotateJoinCode` (`POST /teacher/classes/:id/join-code`) on an archived class is
  `409 CLASS_ARCHIVED`, a new `ErrorCode`, and writes nothing: the class's current code, if it has
  one, stays as it was. Nobody can join an archived class (its code answers as an unknown code, in
  the preview and in both joins), so a code issued for one was a dead secret that read as live. The
  class is found for the caller first and checked for archiving after, inside the transaction that
  holds the class row, so another teacher's archived class still answers `404` as a missing class
  does, and an archive racing a rotation is ordered with it by the row lock: one that committed
  first is seen and refused, one that arrives later waits for the rotation. An Admin with
  `scope.all` reaches the class and is refused with `409`. `revokeJoinCode` stays allowed on an
  archived class, and restoring the class (`archived: false`) lets it rotate again. The web app
  already hid the action (PR #509); the server now refuses it too.

**Changes since v0.82**

R4, a NUL character in a request (F-24):

- §15 The character U+0000 is refused with `400 VALIDATION_FAILED`, wherever the request carries
  text: a string or an object member name anywhere in a JSON body (the JSON a `text/plain`
  beacon carries too), a query parameter's name or value, and a decoded path segment. PostgreSQL
  stores it in no `text` or `jsonb` value, so every free-text field, every free-form `meta` and every
  `q` or `tag` search answered `500` before. The refusal names the field by its dotted path
  (`options.1.text`, `tags.0`; for a member name, the object that holds it) or the parameter, in
  the message, as the validator's other refusals do, and in `details` as `{ field: message }`. It is decided in the one
  place the contract is enforced: it covers the nine open operations too, after the rate limiter
  has counted the request. A backslash followed by the characters `u0000` (JSON `\\u0000`) is ordinary
  text and is not refused. The file name of a media upload or replacement is refused the same way
  when it holds U+0000 (`400 VALIDATION_FAILED` naming `filename`; an RFC 2231 `filename*` could
  carry one past the multipart parser, and `POST /teacher/media` answered `500`). A Word import's
  file name with any control character was already `415 IMPORT_SOURCE_UNSUPPORTED`.

**Changes since v0.81**

R4, `closeNow` before the window has opened (F-63):

- §15 `closeNow` closes an assignment now, so it needs a window that has opened. A request with
  `closeNow` and `window.opensAt` still ahead of now is `400 VALIDATION_FAILED` naming `closeNow`,
  whatever the assignment's status: a scheduled assignment closed now, an open one given an
  opening ahead, a closed one given an opening ahead. All three answered `500` before, because the
  schema requires `closed_at >= opens_at`. On a closed assignment this takes the case "closed now
  beside a window that opens later" away from `409 ASSIGNMENT_CLOSED` (v0.81); a window that opens
  after an early close the assignment already keeps, with no `closeNow`, stays `409`.
- §15 `closeNow` is a field of a PATCH. A `POST /teacher/assignments` ignores it, as the contract
  said ("PATCH only"): a new assignment is never closed, and a create with `closeNow` and an
  opening ahead answered `500` before.

**Changes since v0.80**

R4, a closed assignment is opened again only by `reopenAssignment` (DG-160):

- §15 `PATCH /teacher/assignments/:id` no longer reopens a closed assignment. Judged at the request's
  clock, an assignment that is closed, by its window or by an early close, stays closed: a window
  that would make it `scheduled` or `open` again, or start after the early close it keeps, answers
  `409 ASSIGNMENT_CLOSED`, the code `extendAssignment` and the student overrides already answer
  for a closed assignment. Reopening it goes through `POST /teacher/assignments/:id/reopen`, which
  requires a reason and writes `assignment.reopened` to the audit log; a save that moved the close
  made it open again through `assignment.updated`, with neither. Nothing else about a closed
  assignment changes: the stored window, an earlier close, `closeNow` and every other field are
  saved as before, and so is a later close on an assignment closed early, which stays closed
  because a save never lifts an early close.

**Changes since v0.79**

R4, a bell counts, lists and clears only its own console's notifications (DG-170):

- §15 `getTeacherSummary` (`GET /teacher/summary`), `getMySummary` (`GET /me/summary`) and
  `listNotifications` take an optional `audience` query parameter, and `markNotificationsRead`
  an optional `audience` in its body, each `teacher` or `student`. With one, the unread count,
  the page and the marking cover only the kinds that console shows. The teacher's are
  `attempt.submitted`, `attempt.flagged`, `assignment.closing`, `class.joined` and
  `join_codes.rotated`; the student's are `assignment.opened`, `assignment.due_soon`,
  `assignment.extended` and `result.ready`. Every kind belongs to one of the two. The audience
  narrows a marking by ids as it narrows "mark all": an id of the other console's kind is
  skipped, as another user's id is, and answers 204 all the same. Without an audience every
  kind is covered, as before. Any other value is 400 `VALIDATION_FAILED`.
- §15 An account that holds both consoles (an Admin with "Take tests") has two bells that neither
  light nor clear each other. Both bells passing `audience` is the web's part of DG-170.

**Changes since v0.78**

R4, ownership is validated (T-R4.49, T-R3.2):

- §13.3 Migration 00106 validated the `NOT NULL` of `classes.teacher_id` and of `owner_id` on
  `tests`, `questions`, `question_groups` and `media_assets`, and dropped the triggers and
  functions that filled an owner for the v0.7.0 binary's inserts. An insert that omits an owner now
  fails with `23502`. The previous binary (v0.9.0) names the owner in every insert.

**Changes since v0.77**

R4, the legacy role goes (T-R4.49, T-R3.1):

- §5.2 An access token carries the user, its times and the session epoch, and no role. A token
  minted before this release still names one, and it is ignored.
- §7 `Role`, `User.role` and `CurrentUser.role` are gone. A caller's authority was already
  its permissions; a client that wants to know whether the signed-in user only learns reads
  `workspaces`.
- §13.2, §13.3 `app.user_role`, `users.role`, its index and the trigger `users_sync_legacy_role`
  are dropped by 00105; `users.role_id` is `NOT NULL`, validated. The previous binary (v0.9.0)
  never names the column.

**Changes since v0.76**

R4, the bulk password reset and the student filters (T-R4.20):

- §5.4 and §15 `POST /teacher/students/reset-passwords` (`people.students.reset_password`)
  takes `studentIds` (1 to 40, no repeat) and answers `200` with `items` (`studentId`,
  `fullName`, `email`, `temporaryPassword`) for the students it reset and `failed` (`studentId`,
  `code`) for the others, each list in the order asked, with `Cache-Control: no-store`. A
  failure is `NOT_FOUND` (another teacher's student, an account that is not a student, a
  disabled student and a missing id are one answer), `FORBIDDEN` (the subset rule),
  `STUDENT_SHARED` (someone else also reaches the student; a holder of `people.users.manage`
  resets them) or `INTERNAL` (a fault, logged with the student's id and the cause, never the
  password). The call answers `200` even when every student failed, and never fails once a
  student is reset, because its answer is the only place the passwords exist; a lost answer
  is recovered by listing `mustChangePassword=true` and resetting again.
- §5.4 Each student is reset by the single reset's own write, after the same guards in the same
  order, in a transaction of its own: the hash, `must_change_password`, the session epoch, every
  refresh family and the audit row `student.password_reset` change together, and the student's
  cached principal is forgotten after the commit. Two students are worked on at a time, inside
  `MAX_CONCURRENT_PASSWORD_HASHES`. A cancelled request starts no further student and keeps
  those already reset.
- §5.4 A temporary password, from `createStudent`, `resetStudentPassword` and
  `resetStudentsPasswords` alike, is three words and a two-digit number, `word-word-word-NN`,
  about 24.4 bits (it was `word-word-NN`, 18.45), so that guessing it at §6.5's sign-in limit
  (20 an hour per email) takes about 560,000 hours on average, where it took about 8,900. Nothing
  else about it changes.
- §6.5 `resetStudentsPasswords` 2/min and 10/h per signed-in user.
- §15 `GET /teacher/students` takes `classId` more than once (a student in any of those
  classes, counted once; a single value works as before) and `mustChangePassword`; its facets
  count the same students as its list.

**Changes since v0.75**

R4, the class schedule and room, the end-of-day expiry, class averages and the codes in the class
list (T-R4.18):

- §6.1 A code issued with `expiresInDays` n works through 23:59:59 on the day n days after today
  in the issuer's calendar zone: the profile preference, or `Asia/Ho_Chi_Minh` when there is none
  or it cannot be read. The day is counted on the wall clock of that zone, so a daylight-saving
  change cannot move it, and a code made at any hour of a day expires at the end of the same day.
  An Admin who rotates a teacher's class is the issuer, and the Admin's zone counts.
- §6.4, §15 `listClasses` rows are `ClassListItem`s, which repeat `Class` with `joinCode` read in
  full. `withCodes=true` opens each row's code, and only for a holder of `teaching.classes.write`;
  a code opens in the list exactly when `getJoinCode` would open it for the same caller and class
  (through the same read, so a legacy code, or one sealed under a key the server no longer holds,
  shows `null`, and a code that does not authenticate shows `null` and is logged by class without
  the code). A caller without the permission who asks gets `null` codes and no error. Every
  `listClasses` answer is `Cache-Control: no-store`, and the operation is limited to 60 a minute
  and 600 an hour per user, as `getJoinCode` is. Pickers do not ask for codes.
- §7, §15 `Class` gains `scheduleLabel` (1 to 120 characters) and `room` (1 to 60), both nullable,
  and on teacher responses `averageScore`, an `AttemptScore`: the sum of earned over the sum of
  total points of the best graded attempt (the highest share, the later attempt on a tie) of each
  live member on each assignment that targets the class, with the unmarked manual answers of those
  attempts as `pendingManual`. A student who left, a disabled student, a voided attempt and an
  attempt not yet graded count for nothing; `null` when nothing is graded. `createClass` and
  `updateClass` take `scheduleLabel` and `room`: trimmed, blank is none, and on update an omitted
  field keeps the value while `null` or blank clears it.
- §9, §15 A student's class (`GET /app/classes`) gains `scheduleLabel`, `room` and
  `teacherAvatarUrl`, each `null` when there is nothing to show, and still no count, member list,
  code or average. The class a student joins carries the schedule and room but never an average
  or a code.
- §13.3 `classes.schedule_label` and `classes.room`, nullable, migration 00104.

**Changes since v0.74**

Composed text on the server (F-37, FONT-1):

- §12 Typography: the server stores the text a person types composed to NFC, so "stored as
  typed" (v0.67) no longer holds for it. A write composes the plain fields (titles,
  descriptions, names, notes, reasons, tags, accepted answers, transcripts, alt text, file
  names), the `text`, `label` and `alt` of a prose document and the Markdown of a legacy one,
  and the text a student types in a text or fill-in answer when it is saved. A document and
  the plain text kept beside it are composed together, so the text still equals the
  document's projection. Emails, passwords, tokens, join codes, ids, links and the published
  versions are never composed. NFC shortens Vietnamese, but a few scripts grow when composed:
  a value that composing leaves over its limit is answered as any other invalid value, 400
  `VALIDATION_FAILED` naming the field (an import commit answers a refused question the same
  way; a group answers 422 `group_content`), never as a server error. A name or a file name
  that comes from a provider or a file is kept as it came, and a student's save is never
  refused over it.
- §13 Migration 00103 composes the rows written before, in the same plain fields, without moving
  `updated_at`. It leaves the published versions, a student's saved answers and every prose
  document, with the plain text beside it, as they are: those are composed when next saved.
  A view still composes what it draws, because those rows can stay decomposed.

**Changes since v0.73**

R4, the starter questions (T-R4.31b, T-R4.34):

- §7.1 The builder's and the group composer's starter prompt is created as rich text, so a new
  question in either opens in Rich text; while its text is still the starter it opens empty
  under the placeholder, and the starter stays stored until the first edit.

**Changes since v0.72**

R4, the next version number (F-46):

- §7 and §15 `Test` gains a required `nextVersion`: the number the next publish takes, one more
  than the highest version ever published, deleted or not (`tests.last_published_version + 1`),
  so it is 1 for a test never published. Deleting the newest version, which is allowed while
  it is not the default, does not lower it. The publish command and every read of a `Test`
  (`getTest`, `listTests`, the answer of a write) take it from the same function, so they
  cannot disagree. The test detail's draft banner and publish dialog name it in place of the
  highest listed version + 1, which named 3 where the server assigned 4 (VER-30).

**Changes since v0.71**

R4, profile photo (T-R4.8):

- §15 `PUT /me/avatar` (`self`, multipart, a file of at most 2 MiB in a request of at most
  2 MiB + 16 KiB) stores the caller's photo as a 256×256 PNG made from the centred square of a
  PNG or JPEG whose sides are each 200 to 2048 pixels, EXIF orientation applied and every
  other metadatum dropped, and answers `CurrentUser`; `DELETE /me/avatar` clears it and
  answers the same. `CurrentUser.avatarUrl` is a presigned GET valid 24 hours. A new
  `ErrorCode`, `IMAGE_DIMENSIONS` (415), answers sides out of range, an image that would need
  more memory to decode than the server allows (48 MiB) and a JPEG of more than 32 scans;
  `MEDIA_TOO_LARGE`, `MEDIA_TYPE_UNSUPPORTED` and `MEDIA_UNREADABLE` keep their meaning.
  `PUT` is limited to 10 an hour per user. `User` (someone else) carries no photo yet.

**Changes since v0.70**

R4, signed-in devices (T-R4.9):

- §5.2 Signed-in devices. `GET /auth/sessions` lists the caller's live sessions, and `DELETE
  /auth/sessions/{familyId}` and `POST /auth/sessions/revoke-others` end one or all but the
  caller's. The location shown is where the device last signed in or last refreshed, not where
  it first signed in. Both writes move the caller's session epoch, so the caller's own next
  request answers 401 and recovers through the single-flight refresh. A request whose refresh
  cookie names no live session of the caller is answered 401 by both writes; the client's normal
  refresh then fails and the sign-in overlay shows.
- §6.5 `DELETE /auth/sessions/{familyId}` 10/min and 60/h and `POST /auth/sessions/revoke-others`
  5/min and 30/h, per signed-in user.
- §13.5 `refresh_tokens.geo_label` (1 to 80 characters, nullable), migration 00102.
- §15 The three operations, `Session`, and the error code `SESSION_IS_CURRENT`.

**Changes since v0.69**

R4, the skills of a published version (F-43):

- §15 `TestVersion` (`publishTest`, `listTestVersions`) gains a required `skills`: the sorted
  distinct skills of the questions the version froze, a group's members included, from the same
  six values as `Test.skills`. A version whose questions carry none, which is every version
  published before T-R4.15, answers `[]`. It is read from the version's own rows, so editing the
  draft or the bank after the publish does not change it.

**Changes since v0.68**

R4, notification producers and due-time items (T-R4.10b):

- §15 Who is told, and when. A notification is written after the change that caused it has
  committed, under a budget of its own that the end of the request does not cancel; a
  failure is logged and never fails the request. The teachers are the assignment's creator
  and the teachers of a target class the student belongs to (`visibility.PaperReaders`, the
  rule that lets a teacher see a paper, read the other way), each once, so a teacher of
  another class is told nothing about this student. `attempt.submitted` merges the papers
  handed in on one assignment into one notification per fifteen minutes, a timed-out paper
  being a hand-in; `attempt.flagged` is written once, when the integrity policy flags a
  paper, and never for a teacher's own flag or under `warn`; `class.joined`, which has no
  switch, on a join by code. The student is told `assignment.extended` when `notify` is
  true on an extension (everyone whose close it moved) or on an override that moves a
  close (those it gave time past the assignment's own close), and `result.ready` when a
  teacher finishes grading and the review policy shows the score at that moment. A
  `result.ready` notification carries the title and the attempt, never a score.
- §15 Due-time items. `GET /me/summary` and `GET /me/notifications` first write what the
  passing of time has earned the caller, at most once in five minutes per caller in the
  serving process; there is no timer and no job. A moment older than seven days is not made
  up, a row the caller already holds is left as it is, read or not, and a switch that is
  off writes nothing. For a student: `assignment.opened` (when the assignment opened or was
  published, whichever is later), `assignment.due_soon` a day and an hour before the
  student's own close, override and early close included, while they have handed nothing in
  and have an attempt left and the test was available at that moment, the day's only while
  the hour's is not yet due (a student who first reads inside the last hour gets the
  hour's alone), and `result.ready`
  at the close of an `after_close` release for a paper with nothing waiting for a mark. For
  a teacher: `assignment.closing` an hour before the assignment's close, with the number of
  students they reach who have not handed in and whose own close is the assignment's. A
  close that moves earns its reminders again.
- §9 The Test intro says "We will notify you when it opens." under a test that has not
  opened for a student whose "Test due soon" switch is on, and "You can start once it
  opens." otherwise.

**Changes since v0.67**

R4, duplicate, item analysis and the results export (T-R4.13):

- §15 `POST /teacher/assignments/:id/duplicate` (`teaching.assignments.write`) takes
  `{classIds}` and creates a draft that pins the same version and keeps the original's
  time limit, attempts, shuffle flags, review options, integrity policy and note to
  students. Its window opens now and lasts as long as the original's; it is assigned to
  the classes named and to no student by name, and is owned by the caller. An original the
  caller does not reach answers `404`, one whose version the caller may not assign answers
  `409 TEST_NOT_PUBLISHED`, and a class the caller does not teach answers `400` on
  `classIds`.
- §15 `GET /teacher/assignments/:id/item-analysis` (`teaching.grading`) answers
  `{handedIn, items}`: for each question of the pinned version, hardest first, how many
  papers answered it and the share that earned its full points. The papers are, for each
  student the caller reaches, the latest attempt that is handed in and not voided. A
  question left unanswered counts against it, a manually marked answer not yet marked
  counts for neither side, and a question no paper has a mark for has a null rate and
  comes last.
- §15 `GET /teacher/assignments/results.csv?ids=` (`teaching.grading`, 1 to 50 unique ids)
  downloads a UTF-8 CSV with a byte-order mark: a row for every student of each assignment
  whom the caller reaches, a student who has not started included, with the attempt the
  monitor shows for them. Its times are in the caller's own time zone, and its headers and
  status words follow `Accept-Language`. A cell a spreadsheet would run as a formula is
  written with a leading `'`. An assignment the caller does not reach answers `404` for the
  whole request, and more than 20000 rows answer `422 VALIDATION_FAILED`. A caller may
  download 10 files a minute and 60 an hour.
- §15 `GET /teacher/assignments` takes `q` (the test's title or the name of a target class
  the caller reaches, ignoring accents) and `classId` more than once (any of the classes),
  and its facets follow both. Every assignment carries `questionCount`.

**Changes since v0.66**

Characters the brand font draws (FONT-1, DG-141):

- §12 Typography: the italic faces are loaded for every upright weight. Every character
  the UI draws is in the loaded font faces; a symbol the font lacks (arrows, ⌘, ⏎, ⇧, ≤,
  ≥) is an icon, or a character it has, such as the en dash for a range.
  `font-coverage.test.ts` holds the source and the locales to it.
- §12 Typography: content is shown in NFC. Be Vietnam Pro's subsets lack the combining
  circumflex, breve and horn, so decomposed Vietnamese would draw in a fallback font. The
  rich content editor composes what it writes; a plain field, the Markdown source and a
  student's answer are stored as typed and composed where they are drawn (F-37 proposes
  composing stored text on the server).

**Changes since v0.65**

R4, extensions and per-student overrides, second half (T-R4.12b):

- §13 An attempt in progress follows a change to its window. `POST
  /teacher/assignments/:id/extend`, `PATCH /teacher/assignments/:id` (a later close),
  `POST /teacher/assignments/:id/reopen` and `PUT
  /teacher/assignments/:id/student-overrides` set the deadline of each attempt in
  progress to the earlier of its start plus its student's time limit and its student's
  close, in the transaction that changed the window, and only where that is later than
  the deadline it has. A deadline never moves earlier: removing an override (`DELETE`),
  setting a shorter time limit or a shorter close, and closing early leave a running
  attempt where it is, and so does an attempt whose deadline has already passed (judged on
  the database's clock), which is over whether or not it has been swept and is not revived.
  Each attempt moved is audited as `attempt.extended` with the old and new deadline and the
  cause. An override moves only the attempts of the students it
  names.
- §13 An attempt starts under the window as it stands when it commits. A start that is
  racing an extension stores the extended deadline, or is itself lengthened by the
  extension, whichever commits first; it is never left on the close it read before.
- §15 `closesAt` of an override must be ahead of the database's clock, not the API
  server's.
- §15 `MonitorRow.extendedTo` carries the time a student's own override closes when that
  is later than the assignment's effective close, and is absent otherwise. An override
  that closes sooner than the assignment says nothing. Closing an assignment early does
  not take an override away: a student whose override reaches past the close stays open.
- §13.9 The maintenance window's extension also moves the close of each student override of
  a published assignment that falls inside the window, by the window's length, and writes
  an `assignment.override_extended` audit entry per override. The operator's role needs
  `SELECT, UPDATE (closes_at)` on `assignment_student_overrides` (release checklist).
  `extendAssignment` and the two override writes take the same advisory lock (73819, 40)
  shared, as a start does.

**Changes since v0.64**

R4, extensions and per-student overrides, first half (T-R4.12a):

- §13 New table `assignment_student_overrides`, one row per assignment and student, that
  gives one student a later close, a longer time limit (1 to 600 minutes) and up to 10
  more attempts, with a required reason (1 to 500 characters). It cascades with the
  assignment and with the student, and a row must change something. Migration 00101.
  A missing row is the assignment as everyone has it.
- §15 `POST /teacher/assignments/:id/extend` moves the close later for everyone
  (`teaching.assignments.write`) and answers `409 ASSIGNMENT_CLOSED` for a closed
  assignment, which is reopened instead. `PUT`, `GET` and `DELETE` on
  `/teacher/assignments/:id/student-overrides[/:studentId]`
  (`teaching.attempts.intervene`) set, list and remove one student's override. A request
  names only students of the assignment the caller reaches; a student who is not one
  answers `422 VALIDATION_FAILED` for the whole request. A field the request names
  replaces the stored one and a field it leaves out keeps it. Every write is audited with
  the old and new values.
- §9 The student's card, intro, start and result read the student's own window: the later
  of the assignment's close and their override's (which lifts an early close), their time
  limit, and the attempts they were given. An assignment that closed for everyone else
  reads open to a student whose override is still ahead. A result released `after_close`
  is withheld until that student's own close; the class average still waits for the
  assignment's. Nothing in a student's payload says an override exists or why.
- An attempt already in progress kept its deadline in this version; v0.66 (T-R4.12b) recomputes it.

**Changes since v0.63**

R4, assignment review options, the note to students and the live lock (T-R4.11):

- §13 `assignments` gains `review_release` (`on_submit` or `after_close`, default
  `on_submit`), `review_show_class_average` (default false) and a nullable
  `student_note` (1 to 500 characters once trimmed). Migrations 00099 and 00100; every
  default is a constant, so nothing is rewritten.
- §14 `Assignment.review` carries `release` and `showClassAverage`, and `Assignment`
  carries `studentNote`. On a write the three are partial: omitted, they keep what is
  stored, and `studentNote: null` clears the note.
- §15 While an assignment is `open`, a PATCH that changes `testVersionId`,
  `durationMinutes` or `maxAttempts` answers `409 ASSIGNMENT_LOCKED`; nothing else locks.
- §9 A result released `after_close` is withheld until the assignment's effective close
  (score, marks, answer key, explanations and the grader's comments) and carries
  `releasesAt`. With the teacher's switch on, a released result of a closed assignment
  carries `classAverage` once at least 3 students qualify. The Test intro draws the
  teacher's note and says in its score sentence when the score comes.

**Changes since v0.62**

R4, the content editor's Rich text and Markdown modes (T-R4.64, DG-110):

- §7.1: rich prose is how a prompt and an explanation are written, no longer
  an opt-in behind `VITE_RICH_QUESTION_EDITOR`, which is removed. A field opens
  in the form it is stored in, and a field with no text opens as rich text;
  the builder's and the group composer's starter prompt was stored as Markdown
  until T-R4.31b and T-R4.34 created it as rich text (see v0.74).
  "Switch to Markdown" and "Apply conversion" are the only ways the stored form
  changes, each behind its confirmation; Markdown is refused while a
  fill-in-the-blank prompt holds a gap. Markdown gains GitHub's tables and
  `~~strikethrough~~`, for the teacher and for the student, and no other GFM
  syntax. Default, not yet confirmed by Thuong.

**Changes since v0.61**

R4, alt text for a question's image (T-R4.62a):

- A bank question whose media is an image carries optional alt text of 1 to 1000
  characters, returned to teachers as `mediaAlt` and frozen into the published
  version with the rest of the question, so a later bank edit never reaches a
  version. Students receive it beside `media` in the paper and in the result; it
  is a description for a screen reader, not part of the answer key.
- A value for a question whose media is not an image is refused with a field
  error on `mediaAlt` (400 `VALIDATION_FAILED`). A write replaces the stored
  value, so an update that leaves it out clears it. Restore as draft and a
  duplicated group carry it, and the version diff counts a changed alt text as a
  change to the question's media. Migrations 00097/00098 add nullable columns
  without backfill (`docs/plan/20-data-model.md` D-33, §37).

**Changes since v0.60**

R4, content editor frame (T-R4.63, DG-115):

- §7.1: a formatted paste leaves the images inside copied content out, unloaded,
  and counts them in its preview, instead of refusing the whole paste. Every
  other refusal stays; a paste holding only images, and a pasted or dropped
  file, are refused with a notice. Default, not yet confirmed by Thuong.

**Changes since v0.59**

R4, question metadata and authoring compatibility (T-R4.15):

- Teacher question reads and authoring carry nullable level and skill; draft test
  lists expose distinct sorted skills. Published metadata stays frozen through
  later bank edits and draft restoration.
- New authoring accepts at most eight choice options. Stored reads, bodyless
  copies, publication and restoration preserve legacy longer arrays. Migrations
  00087/00088 add nullable metadata without backfill. Local PG18 up/down/up,
  isolated app/migrate behavior and unchanged critical canaries pass. A separate read-only copy of the previous database reports zero oversized
  questions among 64 bank and 23 frozen rows; no cloud DDL was executed.

**Changes since v0.58**

R4, import processing presentation (T-R4.37):

- The teacher processing page follows the deck for file and pasted-text sources,
  preserving real run stages, revision guards, cancellation, retention and review
  states. Text failure titles and recovery copy do not guess which source failed.
  Paste intake editing remains T-R4.57; run-event history remains unavailable.

**Changes since v0.57**

R4, account preference adoption (T-R4.7):

- Server-authoritative account preferences, reactive date displays and same-page
  actor/cookie/cleanup ordering are complete. Teacher wall-clock inputs remain
  fixed-HCM until T-R4.43; full profile controls and photo operations remain
  T-R4.43 and T-R4.8. This task completion is not a production release.

**Changes since v0.56**

R4, private caller profile and preferences (T-R4.7, staged):

- §7, §15 Public users gain optional display name/avatar; only the caller gains
  phone, locale, zone and preferences. Self profile PATCH preserves omitted keys
  and supports explicit clearing of display name/phone. Preferences merge top-level
  keys with bounded, closed payloads and atomic audits.
- §8 The Dashboard zone port now reads the caller's stored valid zone, defaulting
  only a stored NULL to Vietnam time. §13 records migrations00085/00086.
- Frontend account preference adoption, actor/cookie ordering and reactive date
  display remain the staged companion's acceptance gates. Existing datetime
  input parsing stays fixed to Vietnam time; full profile controls/photo follow
  T-R4.43/T-R4.8. No completed frontend or release is claimed by this record.

R4, private pasted-text sources (T-R4.55):

- §16 Adds plaintext exam intake, source character counts and text evidence using
  the existing private upload lifecycle. Recognition conventions and paste editing
  remain separate T-R4.56 and T-R4.57.

**Changes since v0.55**

R4, import history read model (T-R4.21):

- §16 History adds search-scoped status facets and nullable counts from the
  current review body. Repeated statuses are OR-ed; Processing includes all
  four active statuses. Legacy uncomputed counts remain unknown, and a pending
  machine candidate never replaces the counts of the teacher's current edits.

**Changes since v0.54**

R4, import history and source upload presentation (T-R4.36):

- §16 History uses one responsive card/grid with URL-backed filters and real
  pagination. File intake keeps selected files and the title across Source mode
  changes. Facets, text metadata and paste intake follow in T-R4.21, T-R4.55 and
  T-R4.57; their data and operations are not synthesized by the presentation.

**Changes since v0.53**

R4, read-only grading queue (T-R4.14):

- §8, §15 Teachers can read pending manual answers grouped by student or frozen
  question, with complete counts and a deterministic first200-item prefix.
  Historical paper reach and the existing explicit Finish operation are preserved.

**Changes since v0.52**

R4, teacher home and shell counts (T-R4.19):

- §5 Both home operations use the caller's own teaching scope, admins included;
  repository-wide reads and the attempt list retain their existing scope.
- §8, §15 The dashboard adds live taking counts, range-bound calendar submissions,
  today's assignment events and recent activity; the nav gets its own summary.
  Grading is permission-aware, calendar queries use the actor-zone port and
  application clock, and nullable graded scores retain their existing meaning.

**Changes since v0.51**

Round 5, the merged fixes and their limits:

- §9, §15 A tab names its held session on each attempt read; a superseded
  answer stays read-only and preserves another session's local draft (#337).
- §9 A deadline lock rearms automatic submission without replacing a closed
  or superseded lock (#353, #337).
- §10.1, §10.6 A question's blocked seek records `audio_seek` (#339).
- §10.4, §10.6 Sequence numbers use a server-calibrated offset and local
  increments; cross-tab order and uniqueness are not guaranteed. The timeline
  follows its session and sequence comparator (#338).
- §10.6 A shared recording reports its end and block; duration is elapsed
  device wall time since the latest start, with pairing limits (#340).
- §11.3 A blocked play keeps its player, and an aborted start shows no
  expired-link card (#339).
- §15 The body-limit reader answers `408 REQUEST_INCOMPLETE`; the earlier
  body-key reader can still hide an incomplete request (#342).
- §15 Every JSON-body operation declares the validator's 400 response (#346).
- §5.2 Own sign-out removes `next` in that tab's guard; the second-tab expired
  card remains open work (#355, #375).

**Changes since v0.50**

R4, "Teacher workspace" (v0.10.0, `docs/plan/74-r4.md`):

- §11.1 Audio may be 50 MB; an image stays at 10 MB, and the length stays at
  five minutes (DG-63). A teacher's media library has a quota, 5 GB by
  default. A file can be renamed in the library, audio can carry a default
  play limit, and an image's size in pixels is recorded at upload. §15 lists
  the search, the "not used" filter and `PATCH /teacher/media/:id`
  (T-R4.17a).

**Changes since v0.49**

R4, "Teacher workspace" (v0.10.0, `docs/plan/74-r4.md`):

- §6.1 At each start-up the API replaces every join code held only as its
  SHA-256, and neither revoked nor expired, with a sealed one that keeps its
  expiry and use cap, and tells the class's teacher once in the app. The old
  code then answers as any replaced code does (T-R4.22).

**Changes since v0.48**

A code nothing sent leaves the contract, and the sections are brought level
with six fixes to the web app:

- §15 `ALREADY_ENROLLED` is removed from `ErrorCode`: no server version ever
  sent it (#315).
- §15 A path outside the contract answers `404 NOT_FOUND` and a path under a
  method it does not serve answers `405 METHOD_NOT_ALLOWED` with `Allow`, both
  in the envelope. `HEAD` is answered as `GET` without a body on the operations
  that need no token (#308).
- §9 A draft a closed tab left behind is sent under the session that wrote it
  before "Tiếp tục làm bài" gives the student a new one. A refusal that can
  never become a save drops it; any other failure keeps it, and the attempt is
  not resumed (#330).
- §10.6 Leaving the engine while the attempt goes on sends the buffered events
  through the beacon and keeps the sequence (#331).
- §10.6 A question's audio player records `audio_ended` and `audio_blocked`
  beside `audio_play`. §10.4 A play with no recorded end shows no duration and
  is not called ongoing (#314).
- §10.1, §11.4 A question's play is counted by
  `POST /app/attempts/:id/audio-play`; the three audio events report it and
  change no count.
- §11.3 The total a player shows is the server's probed length when it is
  known (#321).
- §11.3 The player's file is
  `web/src/features/media/components/AudioPlayer.tsx`.
- §9 Once the server has said the time is up, the timer and the Submit
  dialog's time left read 00:00 (#329).
- §5.2 A sign-out closes the "Vui lòng đăng nhập lại" overlay if it was raised
  while the sign-out was on its way (#328).

R4, "Teacher workspace" (v0.10.0, `docs/plan/74-r4.md`):

- §5 In the teacher workspace the six content lists (tests, questions,
  question groups, media, imports, assignments) hold the caller's own rows for
  every caller, the Admin included: `scope.all` no longer widens them. It
  still reads and edits by id, and still widens the lists of classes, students
  and attempts and the dashboard. §16 says the same of the import history
  (DG-53, T-R4.54).

**Changes since v0.47**

The contract's descriptions, brought level with four fixes:

- §15 An error's `message` follows `Accept-Language` on every operation; the
  field sentences and publish violations the rules word do not yet (#284).
- §15 `publishTest` reports a question whose media file was deleted as a
  violation, not a 500 (#287).
- §15 A JSON body that repeats a member name is refused, unless the server
  filled a default into it (#288).
- §15 `createDraftFromTestVersion` answers `RESOURCE_REFERENCED` when a
  question of the draft's groups is still used elsewhere (#296).

R4, "Teacher workspace" (v0.10.0, `docs/plan/74-r4.md`):

- §6.5 The signed-in operations that hand out a credential are limited per
  signed-in user, after the permission check, and no longer per address: staff
  behind one address stop sharing a budget. §5.5 says the same of
  `openDocsSession` (T-R4.53).

**Changes since v0.46**

R3, "Student console" (v0.9.0, `docs/plan/73-r3.md`), the screens and the engine
as built (T-R3.5 to T-R3.11):

- §5.2 A refusal ends only the session its request was sent under, and a 401
  at app load keeps a sign-in that finished while the request was out (#317).
- §6.2 A signed-in student joins from the Join dialog on Classes and Home. A
  member is told so from the preview's `classId`; a member's join answers 200,
  and nothing sends `ALREADY_ENROLLED`. A lookup's answer is remembered for 30
  seconds.
- §6.5 The preview returns three fields, `classId` among them.
- §9 The student shell branches at 768px, with bottom tabs below it. The
  `/app` rows describe Home, the intro, the result, Classes (cards that are not
  links) and Settings (Profile, Sign-in, Appearance) as built. The engine has
  panes, a number strip or a question sheet, and the Submit dialog in place of
  the review page. Keys are A–E, F and the arrows, which stop at either end.
  §7.3's sentence on learner material says the same: one pane at a time on a
  phone, with no collapse state.
- §10.1 The clipboard listeners are on `document`.
- §10.2 The focus dialog's body is the deck's, without the seconds away or
  "the timer keeps running". The intro's start or resume click enters
  fullscreen; Home's resume card does not, and the engine's bar offers it. The
  engine leaves fullscreen once the attempt is submitted and records no
  fullscreen change after that. A blocked copy or paste raises a toast. The
  timer turns red under five minutes.
- §10.6 The monitor owns every listener that records or stops a signal. Other
  hooks listen to the same events and do neither: `useClipboardNotice` for the
  toast, `useSaveStatus` for the save line, `useVersionWatch` for a newer build.
  A question's audio player records `audio_play` through `recordAudioEvent`.
- §12 The student rules: one breakpoint, the page widths, the 44px floor and
  the controls that keep the deck's size, the dialog frame, the timer's digit
  cells, larger text in tests. The integrity UI follows the deck on the
  student side. The teacher console is the only one that still forces light.
- §7, §13.3, §15 v0.9.0 ships without R2's contract steps. The legacy `role`,
  the `NOT VALID` owner constraints with their fill triggers and the `/admin`
  alias stay until v0.9.1 (T-R3.1 to T-R3.3), no earlier than 2026-10-10.

**Changes since v0.45**

R3, "Student console" (v0.9.0, `docs/plan/73-r3.md`), the contract (T-R3.4 and
three fixes):

- §15 A student's assignment card carries `liveAnsweredCount`, and the result
  carries the paper's `sections` with a `sectionId` on every question
  (T-R3.4).
- §15 `startOrResumeAttempt` accepts `resume`; a Continue never starts an
  attempt (#237).
- §15 The monitor's `answeredCount` counts by the same rule as
  `liveAnsweredCount` (#234).
- §15 A student's assignment card carries `classIds` (#240).
- §15 A logout the maintenance gate or the limiter refuses, or whose revoke
  fails, still clears the session cookies (#188, #256).
- §5.2 A sign-in stores its refresh token under the user's lock and is refused
  if the account changed meanwhile; the rotations, reuse detections and
  logouts of one user run one at a time (#248, #279).
- §5.4 An individual target who is already on an assignment stays on it when
  disabled (#210).
- §15 `deleteQuestionGroup` answers `RESOURCE_REFERENCED` (#213).

**Changes since v0.44**

R2, "Access" (v0.8.0, `docs/plan/72-r2.md`):

- §1.1 Roles are data, one per user. The personas are the Admin (the owner),
  Teachers and Students; the Assistant role exists with no class staff yet.
- §1.3 One organization with several teachers. Every class, test, question,
  question group and media asset has an owner, and every Word import its
  creator.
- §5 Every operation that requires the bearer token declares `x-permission`,
  which `RequirePermission` enforces on every request from a 10-second
  principal cache; the nine open operations declare none. Another teacher's
  id answers as a missing one does.
- §5.2 The session epoch: disabling a student or resetting their password ends
  their live sessions at once, and a disabled user is refused on the next
  request.
- §5.3 Sign-in returns `CurrentUser`.
- §5.4 The web guards read the user's workspaces, not the role. The guards
  that are not permissions: strict student targets, the subset rule,
  disabling, shared students (`403 STUDENT_SHARED`) and the last Admin.
- §5.5 The API reference needs `system.api_reference`, and its cookie carries
  the session epoch.
- §6.1 New join codes are stored encrypted under `JOIN_CODE_KEY` and read back
  for their teacher. Codes issued before v0.8.0 stay hashed until R4. The key
  and its rotation are described.
- §6.4 The controls belong to the class's teacher, and to an Admin through
  `scope.all`.
- §6.5 Limits are sized for a classroom: 120/min and 600/h per address, 200/h
  per code, and the login, refresh and logout budgets. Keyed bodies take at
  most 8 KiB (`413`). Lookup is by a keyed hash.
- §7 Adds `CurrentUser`, `PermissionKey` and `Workspace`; `Role` is legacy.
- §13.2 `roles` is a table, not an enum. §13.3 adds `permissions`, `roles`,
  `role_permissions`, `users.role_id`, `session_epoch` and `created_by`, the
  owner columns and the join-code columns. §13.5 describes sealed join codes
  and the read-only access tables. §13.7 allows reference data in a migration.
- §15 Teaching operations move to `/teacher/*`, and the v0.7.0 `/admin/*`
  paths answer through an alias until R3 (v0.9.1, since v0.47). `/admin/*` keeps `deleteUser` and
  the docs session. Adds `PATCH /auth/me`, `getJoinCode`, the guards' 403s
  and `RESOURCE_REFERENCED`'s `details.referencedBy`.
- Word import: an import, its sources, review and commit belong to its
  creator, and `scope.all` reaches every import.

**Changes since v0.43**

R1, "Foundations and front door" (v0.7.0, `docs/plan/71-r1.md`):

- §4 The organisation's name and front-desk details come from build-time config.
- §5.2 A refused session keeps a signed-in user's page under a "sign in again"
  overlay. A refresh that fails without refusing is not a lost session.
- §5.4 New passwords need 8 characters and a number or symbol, and must differ
  from the current one (`PASSWORD_UNCHANGED`). `/forgot-password` exists.
- §6.1 The alphabet prose now matches the alphabet, which contains `L`.
- §6.2 Join previews the class inline on `/join/:code`, and ends on a Joined
  state. `/join/:code/confirm` redirects.
- §9 Covers `/forgot-password`, the system pages, the boot splash and the
  overlays (maintenance, sign in again, a newer build).
- §10.2 Integrity pauses under the maintenance and sign-in overlays. The
  engine adopts the server's deadline from every autosave.
- §12 Records the deck's foundations as built: tokens, Be Vietnam Pro, dark
  mode, `data-scale="deck"`, the accessibility tokens and the motion list.
- §13.9 Adds maintenance windows.
- §15 Adds `GET /public/status` and the 503 during a window, plus
  `MAINTENANCE_SCHEDULED`, `DEADLINE_NOT_REACHED`, `PASSWORD_UNCHANGED` and
  `saveAnswers.deadlineAt`.

**Changes since v0.42**

- §16 Word and PDF import run in production (O-24, decided 2026-09-25). The
  image ships the import worker, and the previous host's config ran it as its own
  process group on a 1 GB machine, which the API woke over that host's private
  network. (The previous host and database were retired on 2026-11-16;
  production moved to a VPS on 2026-11-12, where the worker is its own 1 GB
  container.)

**Changes since v0.41**

- §16 Word import also takes PDF (D-10, decided 2026-09-25):
  - Only a PDF with a text layer can be read. A scan fails with `PDF_NO_TEXT`;
    there is no OCR. (Superseded in v0.99 for an import that asks for "Read with
    AI": the assistant reads the scan's pages, §16. There is still no local OCR.)
  - Underline, bold and colour are not read from a PDF, and every PDF draft says
    so. Keys come from a key file or explicit `1. A` lines.
  - PDFium reads the file inside a WebAssembly sandbox in the worker. No
    conversion runs.
  - `ImportSource.format` and `ImportLimits.formats` gain `pdf`.

**Changes since v0.40**

- §16 Word import has a retention policy (D-08, approved 2026-09-25):
  - Original files and the review draft are kept 30 days after the test is
    created and 7 days after cancellation.
  - An import untouched for 60 days is closed and its files removed.
  - History rows stay.
  - The API applies the policy at start-up and then daily. It exists wherever
    import storage does, with or without a worker.
  - `WordImport.filesRemovedAt` records the removal. The source download, the
    source view and the review then answer 410 `IMPORT_FILES_REMOVED`.
  - `GET /admin/imports/capabilities` states the three periods.

**Changes since v0.39**

- §16 Word import states whether it can run on this deployment:
  - `GET /admin/imports/capabilities` reports `intakeEnabled` and
    `processingEnabled`.
  - Processing requires `IMPORT_PROCESSING_ENABLED`, set beside a worker. Without
    it, `processWordImport` answers 503 `IMPORT_PROCESSING_UNAVAILABLE` and
    queues nothing.
  - The client hides or explains whatever cannot run.
  - Production keeps import off until O-24 is decided (#138).

**Changes since v0.38**

- §5.5 adds a docs session: the API reference (`/docs`, `/docs/openapi.json`)
  opens only with a fifteen-minute, docs-only cookie that an admin gets from
  `POST /admin/docs-session`. Its token is signed with its own key for its own
  audience and is never an access token. Local development may opt out with
  `DOCS_PUBLIC`, which production refuses. The page loads Scalar by SRI under a
  CSP that admits only that bundle and its own inline script (#135).

**Changes since v0.37**

- W-11b connects private storage, isolated conversion, chunked source extraction
  and deterministic recognition in a separate worker process. Completed stages
  survive retries; source/artifact checksums are verified before parsing. Run
  envelopes contain lineage IDs, with source and answer content in private artifacts.
  Public processing controls and full review/domain validation remain subsequent work.

**Changes since v0.34**

- W-13a adds an internal isolated legacy Word converter and private source-page
  rendition. One physical container slot, offline safe document loading, resource
  limits, cancellation and independent timeout protect processing capacity. Outputs
  retain conversion lineage and require review. Public legacy intake and durable
  processing integration remain disabled pending the complete pipeline.

**Changes since v0.33**

- W-12a adds ordered, source-bound extraction with Unicode fragment locations,
  nested/merged table evidence and explicit review reasons for private/ambiguous
  content. Bounded raster normalization retains images privately. These internal
  tools do not yet enable recognition, review or draft creation; original evidence
  is never a learner payload.

**Changes since v0.32**

- W-11 adds an internal durable processing queue with immutable source/pipeline
  identity, bounded attempts, leases, fenced writes and append-only run events.
  Cancellation and completion serialize on the import. A context-aware runner
  records safe operational metadata and preserves retryable work after shutdown.
  The production processor, supervisor and public processing controls are not
  wired yet; this checkpoint does not enable recognition or review.

**Changes since v0.31**

- W-10a adds disabled-by-default private native DOCX intake, teacher-only history,
  immutable source sets and retry identities. Storage writes have durable reservations,
  quota accounting and revision guards. Original downloads require teacher access and
  short-lived attachment URLs from a separate private bucket. Legacy conversion,
  processing, review, commit, retention and production acceptance remain later work.

**Changes since v0.30**

- W-07h integrates section → group → question authoring into the test builder.
  Outline and group writes share a serialized enclosing-test revision; acknowledged
  moves update only the editor's own revision baseline. Whole-group bank insertion,
  independent bank copies, complete learner preview and local recovery are available.
  The import pipeline and pilot acceptance remain release gates.

**Changes since v0.29**

- W-07g adds the independent group bank and a complete-group editor: shared
  materials, authorized image/audio insertion, stable gap links, learner preview,
  revision-checked autosave and explicit local recovery. Archived groups support
  bulk restoration/deletion; copies remain on the list with an indicator.
  Mixed builder editing and the import pipeline remain release gates.

**Changes since v0.28**

- W-07f saves complete mixed outlines under the test revision, moving whole owned
  groups between sections while retaining every existing group exactly once.
  Group removal remains explicit. Legacy saves clear obsolete unit rows after
  the last group is removed. Builder integration remains a release gate.

**Changes since v0.27**

- W-07e exposes teacher-only complete-group read/write/copy/archive operations,
  bounded bank summaries and ordered draft units. Writes check aggregate and
  enclosing-test revisions. Media-link outages return a retryable asset state
  without obscuring committed content. Builder integration remains a release gate.

**Changes since v0.26**

- Draft totals/tag filters include group members. Legacy question-only outline
  writes refuse grouped drafts atomically. Archived tests must be restored before
  draft restoration/default-version changes. Assignment introductions include
  shared recording policies from the assigned version and explain their scope.

**Changes since v0.25**

- W-09f supplies frozen shared context in learner results and both teacher
  grading modes. Transcript release follows each recording's policy independently
  of score/key/explanation flags. Review playback does not add attempt plays.

**Changes since v0.24**

- W-09e renders shared learner materials beside the question on wide screens and
  above it on phones with remembered collapse state. Stable recording players and
  idempotent gesture recovery preserve shared counts across member navigation,
  reload and takeover. Result/review context and authoring remain gated.

**Changes since v0.23**

- W-09d freezes the delivery algorithm on each published version. Historical
  standalone papers keep `section_v1`; group-aware snapshots use `group_v1`.
  Attempt reload, takeover and results select the frozen marker, never the
  current test default. Unsupported formats fail closed.

**Changes since v0.22**

- W-09c persists shared-recording counters and gesture receipts, deduplicates
  retries atomically with timeline events, and includes shared excess plays in
  teacher monitoring. Group authoring/player/result UI remain gated.

**Changes since v0.21**

- W-09b adds learner-safe shared context to start/resume/read attempt responses.
  Frozen media bindings require an attempt owned by the learner. Shared playback,
  result/review context and group authoring remain gated.

**Changes since v0.20**

- W-08c previews frozen group context and authorized assets without grading keys,
  follows the selected default version, and offers a 320px learner preview inside
  the supported admin shell. Group authoring and live learner delivery stay gated.

**Changes since v0.19**

- W-08b restores and duplicates complete independent context graphs, preserves
  mixed unit order and removes owned draft graphs when an unreferenced archived
  test is deleted. Grouped preview/draft UI and delivery remain gated.

**Changes since v0.18**

- W-08 defines independent frozen group membership, materials, gap targets and
  recording policies alongside existing version questions. Historical snapshots
  are not backfilled; group authoring stays unavailable until readers are ready.

**Changes since v0.17**

- W-07d adds revision-checked full-group editing, independent copy materialization,
  bank archive/restore/delete and section removal. These remain internal operations
  until complete draft, snapshot and learner readers are available.

**Changes since v0.16**

- W-07c adds atomic internal group persistence, owned-member barriers and protected
  media references. No group endpoint or authoring affordance is enabled yet.

**Changes since v0.15**

- W-07b adds relational group ownership, ordered units, stable cloze targets and
  protected material/recording bindings. Existing question ownership remains
  null; new group authoring is still unavailable until lifecycle and readers ship.

**Changes since v0.14**

- W-07a defines the bounded, independent group graph: ordered members, rich
  materials, explicit choice/blank gap targets and shared recording identities.
  Validation and detached copying precede persistence and delivery; group writes
  remain unavailable until snapshots, protected references and readers are ready.

**Changes since v0.13**

- Rich authoring supports bounded structured clipboard conversion with an explicit
  preview, atomic insertion and undo. Unsupported source content is refused in full;
  it is never silently reduced to plain text. Original clipboard HTML stays local.

**Changes since v0.12**

- Rich fill-blank prompts bind stable gap identities to answer rows. Moving gaps
  keeps answers attached; copies remap both ends; published versions preserve the
  frozen graph. Legacy Markdown and answer payloads remain compatible.

**Changes since v0.11**

- Manual/internal question writes and publication share interaction validation.
  Single-choice and true/false require one key; true/false requires two options.
  Question points are positive exact hundredths within numeric(8,2); publication
  sums exact hundredths and rejects empty exams or an overflowing total.

**Changes since v0.10**

- W-05b adds bounded semantic prompts and explanations with exact plain projections,
  immutable snapshots and policy-gated explanation delivery. Legacy Markdown remains
  on its existing reader; no old content is rewritten. Fill-blank prompts retain
  Markdown until stable gap binding is integrated.

**Changes since v0.9**

- Inline option formatting now has additive storage, snapshot/restore and learner
  readers (§7.1, §13.3). New authoring is a pilot opt-in; legacy options remain
  literal text and existing published rows are not backfilled.
- Option documents contain only marked text and line breaks; their plain text
  must match the stored `text`. Missing rich content in a legacy write cannot
  silently erase formatting. See `docs/plan/19-content-contract.md`.

**Changes since v0.8**

- The Word foundation defines an additive `ContentDocument` contract (§7.1).
  Existing question writes, stored Markdown and published versions are unchanged.
- Thuong approved independent copies of groups/materials and per-account local
  recovery for unsent edits, with seven-day expiry and logout clearing (§16).
- New grouped exams will shuffle whole groups within their section, retain member
  order, and share a recording's play allowance across its group (§7.2, §11.5).

**Changes since v0.7**

- The Word exam import milestone is accepted for implementation (§16). Its full
  scope includes semantic content, shared materials and groups, durable review,
  safe publication/delivery and operational release gates. It is not yet released.
- Both cloud and private AI processing remain candidates for measured evaluation;
  provider selection and external exam-data processing are not enabled by default.
  **Superseded by D19 (v0.99) for the AI assistant's features:** cloud processing is
  on, with the provider chosen and the data each feature sends decided (§2, §17).
  Private inference is still a candidate (`docs/plan/17-word-import.md` §8).

**Changes since v0.6**

- Dashboard work cards lead into a full-width assignment table and compact activity below.
- Student discovery has counted status filters and prominent resume cards.
- Teacher and student settings share Profile, Security and Preferences routes,
  persistent forms, section navigation and separated form rows.
- Subtle shadows, hover feedback and 150ms section transitions respect reduced motion.

**Changes since v0.5**

- Admin lists retain filters, support bulk removal and duplicate in place. The
  question bank exposes attached outlines in a nested table (§8).
- Version history supports safe draft restoration, default selection and unused
  version deletion without changing assigned snapshots or reusing version numbers.
- Assignment limits support custom durations, attempt counts and immediate
  integrity submission with retained answers and recorded violations (§10).

**Changes since v0.4**

- The approved independent UX review replaces the student mockup's sparse right
  panels with fluid discovery pages and centred reading/form pages (§9, §12).
- All live attempts remain discoverable; class/status filters, result empties,
  explicit selection/audio/save states and direct submitted-paper navigation are
  part of the student flow. Responsive changes preserve local form/filter state.
- Phone actions use 44px touch targets, including navigation and dialog controls;
  the final-question footer must fit at 320px in Vietnamese and English.

**Changes since v0.3**

- Pending student answers survive a failed save/reload within the same session;
  manual submission waits for the final save. Keyboard editing/navigation rules
  are explicit in §9.
- §12 pins the mockup type scale and phone input/touch exceptions.
- Approved O-23 defines thirteen-month integrity retention, retained audit logs
  and manual structured-identity anonymization in §13.3.

**Changes since v0.2**
- **OQ-2 answered: yes** — students self-join with a class code. New §6, new `/join` flow, join-code lifecycle in the schema. This adds a public, unauthenticated surface that did not exist before; read §6.5 on the security consequences.
- **OQ-3 answered: yes** — audio (listening) questions ship in v1, with upload and a custom player. New §11, new `media_assets` table, object storage added to the stack.
- **OQ-4 answered: yes** — `sample_answer` on `short_answer` questions, visible to the admin during grading only.
- All open questions are now closed. §17 lists the decisions that were made *inside* these answers and are worth a second look.

---

## 1. Product context

Quizzivy is a web app for a private English-teaching centre. Its teachers build tests, assign them to their classes, watch attempts, grade the open answers and read the results; they keep word lists, courses, a timetable, attendance, a gradebook and messages beside them. Its students join a class with a code, take its tests and see how they did. Its Admin runs the centre: accounts, roles, settings, usage and the log of what was done.

**This document describes v1.0 as it runs.** The product began as test-taking alone (phases 0 to 4) and grew by releases (§16). What may come after 1.0 is `docs/plan/82-after-v1.md`, and is no part of this document until it ships.

### 1.1 Personas

| Persona | Built-in role | Description |
|---|---|---|
| Owner | Admin | Runs the practice and teaches in it. Holds every permission ("Take tests" only when turned on) and reaches every teacher's data (`scope.all`). Works in the teacher console and in the Admin console. Designed for a desktop or a tablet. |
| Teacher | Teacher | Builds tests, manages students and classes, grades, reads results, over the classes and content they own. Designed for a desktop or a tablet; data-dense UI is fine. |
| Student | Student | Joins a class with a code, takes assigned tests, sees own results. Often on a phone. Needs a calm, focused UI. |

Every page of the two staff consoles also opens on a phone, from 360px, without scrolling sideways (T-R11.15); the work they are made for is done on a wider screen.

Roles are data (`app.roles`), one per user (`users.role_id`). The four built-in roles are Admin, Teacher, Assistant and Student; their grants from the permission catalogue are in `docs/plan/70-redesign-overview.md` §4.1, and §5 says how they are enforced. The Assistant role exists with the deck's grants, but v1.0 has no class staff: no class has an assistant and no role picker offers the role (D14, 70 §1; `docs/plan/82-after-v1.md`, T-V12.8).

**Sharing between teachers** (D4, R7). Every piece of content has one owner, and an owner can share a test or a question set with other teachers, each recipient getting **Can use** (read it, preview it, assign it to their own classes, make a copy) or **Can edit** (also change the draft and publish). A recipient finds it under Shared with me. Grantees see what the owner sees, the draft and every version; the owner stays the author, and a co-editor's publish is recorded as theirs. A co-editor's edit never silently changes another test: an edit to a bank question its owner uses elsewhere becomes a copy for this test (§8). Stop sharing ends the grant and nothing else, so classes keep the assignments and results they made with it. Media is not shared on its own.

**Messages** (D17, R7, F2). Each class has one announcement channel, and a staff member and a student, or two staff members, have a direct thread. Any teacher or admin may write to any student, in a class or in none, and to any colleague; a student writes first only to their own teachers and replies in any thread a staff member started. A direct thread is private to its two participants, the Admin included; the centre sees counts, never contents.

### 1.2 Goals (v1)

1. A student can join a class and complete an assigned test on a phone without losing work on refresh, tab close, or brief network loss.
2. A teacher can author a test with mixed question types — including listening — in under 15 minutes without reading docs.
3. Every attempt is reviewable: answers, timing, score breakdown, and an integrity timeline.
4. Codebase is structured so the next feature is a new folder under `features/`, not a rewrite, as word lists and courses were in R10.

### 1.3 Non-goals (v1)

- **Payments and subscriptions.** The AI assistant's credits (§13.10) are a budget that stops the assistant, not a payment: the product bills nobody and takes no card. What the centre spends with the provider is paid for outside Quizzivy.
- **An AI that decides.** The assistant suggests; a teacher accepts, edits or drops. Nothing it returns is saved as a grade, a question or a comment by itself, and no AI response reaches a student.
- **Open public sign-up.** Self-signup exists but is gated behind a class join code (§6). There is no "create an account" entry point without one; the landing site's form asks for a call back and creates no account (§5.9).
- **Multi-tenant / multiple schools.** One organization with several teachers. Each class, test, question, question group and media asset has an owning teacher, and each Word import its creator (§5); the Admin reaches them all. No org/tenant scoping in the schema: a second centre is a second installation, if one ever asks (`docs/plan/82-after-v1.md`, T-DEC.1).
- **Hard proctoring** — webcam, screen recording, screen-lock, remote inspection. §10 covers browser-signal monitoring only; see §10.5 on its limits.
- **Audio transcoding, trimming, or waveform editing.** Upload, validate, serve. Nothing more (§11.2).
- **Speaking/recording questions.** Students listen in v1; they do not record. That is a separate feature with its own storage, consent, and grading model.
- **Custom dashboards.** The Home pages, an assignment's Questions tab, the gradebook and Reports (§8) are what there is; nobody builds a chart of their own.
- **Native mobile apps.** Responsive web only, with no installable app and no push notifications in v1.0.
- **Real-time collaborative authoring.** Two teachers can edit one shared test (R7), but not live: a save based on a revision someone else replaced is refused and names who saved and when (§8, §15), and nothing merges edits or shows another editor's cursor.

---

## 2. Tech stack

Fixed unless Thuong approves a change. Do not swap libraries silently.

| Concern | Choice | Notes |
|---|---|---|
| Build | Vite + React 19 + TypeScript (strict) | `pnpm` |
| Routing | React Router v7 (SPA mode) | Route-level code splitting via `lazy` |
| Server state | TanStack Query v5 | All API reads/writes go through query/mutation hooks |
| Client state | Zustand (minimal) | Auth session, test-taking engine, UI prefs only |
| Forms | react-hook-form + zod | Zod schemas are the single source of validation and TS types |
| Styling | Tailwind CSS v4 + shadcn/ui (neutral/zinc base) | See §12 |
| Icons | lucide-react | One icon set only |
| i18n | i18next + react-i18next | `vi` default, `en` secondary. All strings via `t()` from day one. The strings are split by surface (`common`, `auth`, `student`, `teacher`, `admin`): only the Vietnamese `common` is bundled, each route tree fetches its surface before it renders, and English is fetched on first use. |
| Dates | date-fns + date-fns-tz | `Asia/Ho_Chi_Minh` default |
| HTTP | native `fetch` wrapped in `src/lib/api/client.ts` | No axios |
| Google auth | Google Identity Services | Authorization Code + PKCE, exchanged server-side (§5.3) |
| AI assistant | Anthropic's API, through the official Go SDK in `platform/anthropic` | Reached only through the ai module's `Completer` port, wired in `core`. Two tiers, fast and capable (the capable one reads images and PDF pages); each tier's model and its three prices are configuration (`AI_TIER_*`), and no model identifier is written in the code or the documents. Off unless `ANTHROPIC_API_KEY` is set. §8, §15, §16, §17 |
| Audio | native `<audio>` element + custom React controls | No wavesurfer.js, no howler. See §11.3 |
| Object storage | Cloudflare R2 (S3-compatible) | Audio, images, lessons' videos, message files, Word imports and data exports, in private buckets. `aws-sdk-go-v2/s3` on the backend |
| Email | Resend, through an outbox in the database | `platform/email`. Off unless `RESEND_API_KEY` is set. Set-password links, notifications, the data export and consultation requests (§5.4, §5.6, §15) |
| Markdown | react-markdown + rehype-sanitize | Never `dangerouslySetInnerHTML` with server content |
| Drag & drop | `@dnd-kit/core` + `@dnd-kit/sortable` | Builder reordering only; lazy-loaded |
| Testing | Vitest + Testing Library; Playwright e2e; MSW mocks | See §14 |
| Lint/format | ESLint (typescript-eslint, react-hooks, jsx-a11y) + Prettier | CI fails on lint errors |

**Two builds, three web addresses.** The app is one build, served on `my.quizzivy.com` for students and `portal.quizzivy.com` for staff (§5.8). The landing site on `quizzivy.com` is a second build with none of the app in it (§5.9). Both ask the API at `api.quizzivy.com`. What a route may download is capped: `web/bundle-budgets.json` holds each route's JavaScript in gzip, its size when it was measured plus a tenth, and CI fails above it; the Landing may never pass 200 KB (§14).

**Single SPA, four route trees.** `/teacher/*`, `/admin/*`, the student's at the root (`/`, `/classes`, `/assignments/*`, `/settings/*`, `/attempts/*`), and a small public tree (`/login`, `/join/*`, `/set-password`). One build serves them on two hosts, the student's and the staff's, and each host's router holds only its own trees (§5.8). Split at the route level so a student never downloads teacher or Admin code and an anonymous visitor downloads none of them. A pre-R4 teacher address under `/admin/*` redirects to the same path under `/teacher`; the console's own addresses (`/admin`, `/admin/users`, `/admin/roles`, `/admin/classes`, `/admin/leads`, `/admin/ai`, `/admin/audit`, `/admin/api`, `/admin/settings/:section?` and `/admin/exports/:id`) stay for a user with the `admin` workspace. Anyone else gets the 403 page at them, except at `/admin` and `/admin/classes`, which are also pages of the teacher's tree and redirect there.

---

## 3. Repository layout

Four public repositories: `Quizzivy/sdk` holds the contract and publishes `@quizzivy/sdk` from it, `Quizzivy/api` the server and its migrations, `Quizzivy/web` the app and the landing site, and `Quizzivy/docs` this document, the plan and the design deck. `AGENTS.md` maps the server's modules. The web:

```
web/src/
├─ app/                      # providers, router, error boundary, guards/, boot/, pages/ (system pages),
│                            # host.ts (which console a host serves), modules.ts
├─ features/
│  ├─ auth/ join/ organization/                       # the front door
│  ├─ dashboard/ tests/ question-bank/ question-groups/ imports/ assignments/ attempts/ integrity/
│  │  classes/ students/ calendar/ attendance/ gradebook/ reports/ courses/ vocabulary/ media/
│  │  sharing/ search/ ai/                            # the teacher's
│  ├─ admin-overview/ users/ roles/ audit/ ai-credits/ api-reference/ exports/ leads/   # the Admin's
│  ├─ take-test/ results/ learn/                      # the student's; take-test is the engine
│  ├─ messages/ notifications/ settings/ learning/    # used by more than one console
│  └─ landing/                                        # quizzivy.com: its own entry, strings and build (§5.9)
├─ components/
│  ├─ ui/                    # primitives
│  └─ shared/
├─ layouts/                  # TeacherLayout and AdminLayout (over shell/), StudentLayout, FocusLayout
├─ lib/                      # api/, i18n/, drafts/, config.ts
├─ hooks/  stores/  index.css  main.tsx
```

**Feature folder convention** (`src/features/<name>/`): `api.ts`, `schemas.ts`, `components/`, `pages/`, `store.ts` (optional), `index.ts` (public exports only). Features import each other only via `index.ts`. `components/shared` never imports from `features/`.

---

## 4. Naming and branding

Display name **Quizzivy**, sentence case. Package `quizzivy-web`; Go module `quizzivy`. DB `quizzivy`, schema `app` (not `public`, §13.2). R2 bucket `quizzivy-media`. The literal string appears once, in `.env`; everything else reads `config.appName`.

The addresses are `quizzivy.com` (the landing site), `my.quizzivy.com` (students), `portal.quizzivy.com` (staff) and `api.quizzivy.com`; `www.quizzivy.com` leads to the first.

The organisation's own details are build-time config: `VITE_ORG_NAME`, `VITE_ORG_FRONT_DESK_PHONE` and `VITE_ORG_FRONT_DESK_HOURS`, and for the landing site also `VITE_ORG_EMAIL`, `VITE_ORG_ADDRESS` and `VITE_ORG_ADDRESS_EN`. An unset value hides what would show it, such as the front-desk row on `/forgot-password`. In the app the Admin's organization settings (§5.6) take precedence and these values are the fallback. The landing site reads the build values alone, so a change in System settings does not reach it until they are changed too and the site is built again (`docs/plan/82-after-v1.md`, T-V11.6).

---

## 5. Auth

Signing in (§5.1–§5.3) says who a user is; the user's role (§1.1) says what they may do. The permission catalogue, the built-in grants, the Admin wildcard, the hidden keys and the pseudo-keys (`self`, `workspace.teacher`, `workspace.admin`) are in `docs/plan/70-redesign-overview.md` §4.1. A role opens the Admin console (`workspace.admin`) when it holds `people.users.manage`, `people.roles.manage`, `system.audit.read`, `system.settings.write`, `ai.credits.manage` or `scope.all`. `PermissionKey` in `api/openapi.yaml` equals the rows of `app.permissions`, and the server refuses to start when the database lacks a key it was built with.

- **Enforcement.** Every operation that requires the bearer token declares `x-permission` in `api/openapi.yaml`: a key, a pseudo-key, or a list met by any one of its keys (70 §4.2). `httpx.RequirePermission` enforces it on every request, after `RequireAuth`; the path is not the gate. The server refuses to start when an operation declares nothing, declares a value outside the catalogue, or declares one that does not belong to its path tree (`/teacher/*`, `/admin/*`, `/app/*`, `/auth/*`, `/me/*`).
- **Open operations** do not require the bearer token, declare no permission and pass untouched. There are thirteen: login, Google sign-in, refresh, logout, the two set-password operations (`POST /auth/set-password/check` and `POST /auth/set-password`, §5.4), `POST /join/preview`, `GET /public/status`, `GET /public/organization`, `GET /public/organization/logo`, the integrity beacon (`POST /app/attempts/:id/events`), the landing site's consultation form (`POST /public/leads`, R11) and Resend's signed webhook (`POST /public/email-events`, R7, §15). `theOpenThirteen` in `core/router/tests/auth_middleware_test.go` pins the list.
- **Refusals.** No valid token, an unknown or disabled user, or a token older than the user's session epoch (§5.2) → `401 UNAUTHORIZED` with `WWW-Authenticate`, which the single-flight refresh settles. An account still on a temporary password (`mustChangePassword`) → `403 PASSWORD_CHANGE_REQUIRED` from every operation but `getCurrentUser` and `changePassword`, the two that declare `x-allows-temporary-password: true`, before its permissions are weighed and whatever the console (T-R5.9b). An unmet permission → `403 FORBIDDEN`, with no detail. These are decided before any part of the request is checked: a path or query parameter that does not bind (a malformed id, a missing required parameter) answers `400 VALIDATION_FAILED` naming it only to a caller who would otherwise be let through, as a body that fails the contract does.
- **The principal.** Each gated request resolves the caller's role, permissions, `disabled_at` and session epoch through an in-process cache that keeps a user for 10 seconds. A write on the same machine forgets the entry at once, so the change applies on that machine's next request and on any other within 10 seconds. Polling does not query the database on every request.
- **Scope is separate from permission.** Repositories filter by `access.Scope`: another teacher's id answers as a missing one does, and their rows never appear in a list or a count. A student is visible to every teacher who reaches them: a member of a class the teacher teaches, an account the teacher created, or an individual target of an assignment the teacher created. `scope.all`, which only the Admin holds, lifts the filter for a read or a write by id. It does not lift it in any list or aggregate of the teacher workspace: the classes, students and attempts, the grading queue across assignments, the gradebook's class picker, Reports and the gradebook export across classes, the calendar and Attendance across classes, the class channels in Messages and the recipients' "Students in my classes" hold the classes the caller teaches, the Admin's too, while one class or assignment named by id keeps the wide scope (O-R5.5, decided 2026-12-16, Quizzivy/api#127). Nor does it lift it in the teacher workspace's six content lists (`listTests`, `listQuestions`, `listQuestionGroups`, `listMedia`, `listWordImports`, `listAssignments`, with their facets, tags and counts): those hold the caller's own rows for every caller, the Admin included, and for assignments that is those the caller created or that target a class the caller teaches (DG-53, T-R4.54). Both teacher home operations, `getDashboard` and `getTeacherSummary`, pass `.Own()`, so their figures cover only the caller's teaching, admins included; the repository retains its wide `scope.all` reading, which the Admin console does not use (its readings are its own, §13.8). The Admin reaches another teacher's content by id and, since R5, in the Admin console (§5.7, §8).

### 5.1 Methods

Two, both landing on the same `users` row keyed by verified email:

1. **Email + password** — student accounts created by staff (`people.students.create`), and staff sign-in.
2. **Google Sign-In** — the primary path for students, and the **only** path for self-join (§6.3).

A user may have both. Linking rule: a Google sign-in whose ID token carries `email_verified: true` matching an existing user links to that user. An **unverified** email is rejected outright — no link, no create. This closes an account-takeover path.

### 5.2 Session model

- Access token: JWT, ~15 min, held **in memory** (Zustand). Never localStorage, never sessionStorage. It carries the user, its times, the session epoch (`sep`), the host of its session when that is the student or the staff host (`aud`, §5.8) and no role; a token minted before v0.10.0 also names one, which is ignored.
- Refresh token: opaque, rotating, `httpOnly; Secure; SameSite=Lax; Path=/auth` cookie, one per web host (§5.8). Stored server-side as a hash (§13.5), with the audience of its session.
- On 401 the client calls `POST /auth/refresh` once and retries. The refresh is single-flight.
- A **refused** refresh (401 or 403), or a second 401, ends the session.
  - A refusal ends only the session its request was sent under. When the store's access token is no longer the one the refused request carried (a sign-in or a refresh replaced it, or the user signed out), nothing is expired or cleared, and the 401 returns to its caller.
  - A user who was signed in keeps the page: the access token is dropped, the user stays, and the "Vui lòng đăng nhập lại" overlay covers the page (§9).
    - A sign-out closes that overlay if it was raised while the sign-out was on its way.
    - After the user's own sign-out, that tab's guard sends a visitor to
      `/login` without `next` until its next sign-in. The marker is in memory,
      so a reload does not preserve it. An expired session keeps its return
      path.
    - The browser's other tabs of that host sign out with it (Quizzivy/web#4):
      a `BroadcastChannel` message carries the user's id once the server has
      answered the sign-out, whatever it answered. A tab that holds that user
      goes to `/login` without `next`, says why, and removes what it wrote for
      that user in the browser; a tab that holds nobody or somebody else does
      nothing. Text typed there and not saved goes with the page, as that
      user's drafts in the browser do at any sign-out. Another student's unsent
      answers stay (§9). A sign-out the server never answered (no connection) tells
      nobody: the session is still alive, and a tab with a paper open may hold
      answers waiting to be sent. A tab reloaded, or restored by the browser,
      after the sign-out still offers `next`.
  - "Đăng nhập" clears the session, keeps the answer drafts, and goes to `/login?next=<path>`.
  - While that overlay is up, a 401 returns to its caller without another refresh.
- A refresh that **fails without refusing** (a network failure, a 408, a 503 or another 5xx) is not a lost session. Waiting requests fail retryably and nobody is signed out.
- App load: `GET /auth/me`, under the boot splash (§9).
  - 401 → signed out, unless a sign-in finished while the request was out.
  - A network failure (no HTTP response at all, on `/auth/me` or on the refresh it triggers) → the splash's offline state, which retries.
  - Any other failure (a 5xx, a 503 other than `MAINTENANCE`, or a 4xx other than 401 and 403) → on `/` and the signed-in routes, the unexpected-error page with the server's `requestId`; on the public routes the splash fades out and the page renders as usual.
  - 503 `MAINTENANCE` → the maintenance overlay.
- Every request sends `Accept-Language` set to the app's locale, so server messages match the UI rather than the browser.
- Reuse detection: presenting an already-rotated token revokes the whole family and forces re-login.
- **Races.** A sign-in stores its refresh token under a lock on the user and compares the account with what it read: if the password, the session epoch or the disabled state changed meanwhile, a password sign-in answers `INVALID_CREDENTIALS` and a Google sign-in reads the account again. A rotation and a logout take the lock an update of the user takes, so one user's rotations, reuse detections and logouts run one at a time and none overlaps a reset, a disable or a password change: a session never survives the event that should have ended it.
- **Session epoch.** `users.session_epoch` ends live sessions at once. Sign-in, Google sign-in and refresh put the user's current epoch in the access token (claim `sep`; a token without it reads as 0), and a token older than the user's epoch is refused (§5). In R2 two writes move it, each in the same transaction that revokes every refresh family the student has: disabling a student (`updateStudent` with `disabled: true`) and resetting a student's password (`resetStudentPassword`, and each student of `resetStudentsPasswords`). Enabling the account again does not bring those sessions back. R5's sign-out-everywhere, role changes, disables and resets move it too (T-R5.9b), and so do set-password links: using a link does, and so does issuing a reset to an account whose owner did not ask for it (70 §4.2).
- **Signed-in devices.** A session is a refresh-token family that is neither revoked nor expired. `GET /auth/sessions` returns the caller's own, at most 100, the one the request's refresh cookie names first with `current: true`: a handle (`familyId`), a `device` label ("Mac · Chrome", built at read time from closed lists of systems and browsers and never from the user agent's own text, or null), a `deviceKind` for the icon, a `location` ("City, CC", or null) and `lastUsedAt`. The location and the time are those of the latest sign-in or refresh, so the list shows where a device last refreshed, not where it first signed in: a rotation takes the label of its own request, and copies its predecessor's only when the request has none. The label is built from `CF-IPCity` and `CF-IPCountry` only when `CLIENT_IP_HEADER` is `CF-Connecting-IP` and the request carries that header; under any other configuration it is null. It reaches no log and no audit row. `DELETE /auth/sessions/{familyId}` ends one session, and `POST /auth/sessions/revoke-others` every one but the caller's. Each is one command: it takes the lock a rotation takes, revokes the family, moves the caller's session epoch, audits it and, after the commit, forgets the cached principal. A revoked device's access token stops working at once on that machine and within 10 seconds on any other; the caller's own next request answers 401 and recovers through the single-flight refresh, because the caller's family stays live and a refresh does not read the epoch. The caller's session is the one the refresh cookie names. A request whose cookie names no live session of the caller, such as one cleared by a sign-out in another tab or a bearer token alone, is answered `401 UNAUTHORIZED` by both writes, which write nothing; in the client that is a refresh that fails, and the sign-in overlay shows. An id that is another user's, revoked, expired or unknown answers `404`; the caller's own answers `409 SESSION_IS_CURRENT` (signing out is `POST /auth/logout`). A `revoke-others` that ends nothing writes nothing and moves no epoch.
- **A disabled user is refused on the next request.** Every gated request reads `disabled_at` through the principal cache (§5): at once on the machine that made the change, within 10 seconds on any other. Refresh refuses a disabled user and revokes the family, so the client's refresh ends the session.

### 5.3 Google flow

1. Frontend loads GIS and requests an **authorization code** (not implicit ID-token) with PKCE.
2. `POST /auth/google` `{ code, codeVerifier, redirectUri, joinCode? }`.
3. Backend exchanges with Google, verifies the ID token (`iss`, `aud`, `exp`, signature via JWKS), reads `sub`, `email`, `email_verified`, `name`, `picture`.
4. Resolution order:
   - identity exists → log in;
   - verified email matches a user → link identity, log in;
   - no match **and** a valid `joinCode` is present → create account + enroll (§6.3);
   - no match, no join code → `403 ACCOUNT_NOT_PROVISIONED`.
5. Returns `{ accessToken, user }`, where `user` is the `CurrentUser` (§7), and sets the refresh cookie.

`VITE_GOOGLE_CLIENT_ID` is public config. The client secret lives only in the backend.

### 5.4 Guards and edge cases

- `RequireSession` → `/login?next=<path>` when unauthenticated, and `/login` alone from the bare root, which says nothing about where the visitor was going. Someone already signed in who opens `/login` goes where a sign-in would take them: the remembered class, `next`, else their home (T-R11.23).
- The web guards read the signed-in user's `workspaces` and `permissions` (`CurrentUser`, §7), never the `role` record (it names the user's role on screen and decides nothing), through `features/auth/permissions.ts` (`can` and `useCan`, `hasWorkspace` and `useWorkspace`). They decide what the SPA shows; the server enforces the permissions on every request (§5).
  - `TeacherWorkspace` holds `/teacher/*`, the teacher console since R4, for the `teacher` workspace. Anyone else gets a **403 page**, not a redirect (a redirect hides the misconfiguration).
  - `AdminWorkspace` holds `/admin/*`, the Admin console since R5, for the `admin` workspace. A path under it that is not a console route is a teacher address from before R4 and goes to the redirect below. A console route for a user without the workspace answers the 403 page, except `/admin` and `/admin/classes`, which are also pages of the teacher's tree and redirect to `/teacher` and `/teacher/classes`.
  - `RequirePermission` sits inside it and above `AdminLayout`. It reads `handle.permission` of the leaf route (a key, a pseudo-key or a list met by any one of its keys, as `x-permission` is) and renders the 403 page when the user lacks it; a console route that declares none is refused too.
  - `StudentArea` holds the student's pages, at the root of their host (§5.8), for the `app` workspace. Where one host serves every page, a user without it who has the `teacher` or `admin` workspace is redirected to their own console (`homePathFor`); a user with neither, and anyone without it at the student host, gets the 403 page.
  - `homePathFor` sends a built-in Admin (`scope.all`) who holds both consoles to `preferences.workspace`, `/admin` when it is unset; any other holder of the `teacher` workspace to `/teacher`; a user with only the `admin` workspace to `/admin`; and anyone else to the student's home, `/`. At the student host it sends everyone to `/`, and at the staff host a user with neither console to the 403 page (§5.8). The switcher and the account menu write `preferences.workspace` when the user crosses to the other console. Any holder of `learning.take_tests` who also has the `admin` workspace (an Admin with "Take tests" turned on, or a custom role holding `ai.credits.manage` and "Take tests") lands in a console and may also open `/app`; the switcher and the account menu draw only the two consoles, so the student app is reached by address (DG-218).
  - A v0.9.x address under `/admin/*` that is not a console route redirects to the same path under `/teacher`, in any letter case, keeping its query and hash (`/admin/classes/:id` to `/teacher/classes/:id`, `/admin/settings/profile` to `/teacher/settings/profile`); `/admin/assignments/:id/attempts` and `/teacher/assignments/:id/attempts` go to the assignment's Students tab. The redirect is the web's and stays, for the teacher's own bookmarks: it does not depend on the server's v0.7.0 alias, which v0.12.0 removes (T-R5.36), and no release is planned to remove it.
  - `learnsOnly` (the student app is the user's only workspace) keeps v0.7.0's rules on `/join` and the Settings role label (§6.2).
- `mustChangePassword: true` → all routes redirect to `/change-password`. Google-only users never hit this.
- Logout: `POST /auth/logout` (revokes refresh token), clear store, `queryClient.clear()`, → `/login`, and the browser's other tabs follow (§5.2). The server revokes the family under a budget of its own, ten seconds, that the end of the request does not cancel: a tab closed or a connection lost during sign-out still ends the session, whose cookie stays in a browser that never saw the answer. A refresh does the opposite and runs on the request's own context (`docs/plan/30-risks.md` R-06).
- The frontend applies accepted server locale/theme/display zone/larger
  text over browser mirrors, with omitted defaults `vi`/`light`/`Asia/Ho_Chi_Minh`/false
  and no default-materialization PATCH. Anonymous choices remain local until a sign-in
  whose account lacks that key: a valid device choice (one made on this browser, not a
  value copied from an account) is then applied and saved to the account once, and a
  failed save retries silently at the next sign-in. Authenticated
  controls preview pending changes, restore acknowledged presentation on failure and
  retain an explicit Retry. A browser-unsupported account zone retains its exact
  server value, reports compatibility and temporarily presents Vietnam time without
  saving that fallback. Actor departure invalidates stale asynchronous effects.
- The frontend orders refresh/login/Google-login/logout cookie sends and global
  draft cleanup before replacement admission. Refresh remains single-flight. A20s
  transport/admission UI deadline and10s cleanup deadline show pending status without
  abandoning raw ownership; late timed-out login never auto-admits. Permanent hangs
  may keep admission closed. Cross-tab ordering is not promised by this design.
- Password reset in v1: a holder of `people.students.reset_password` sets a temporary password (`word-word-word-NN`, three words and two digits, about 24.4 bits) from the student detail page, under the shared-student rule below, or for up to 40 students at once from the student list. From R5 an emailed set-password link (below) is another way to set a password: the Admin console issues it (`createUser` and the two Admin resets with `delivery: email_link`, and a user import delivered by email, §5.7), and a Google-only account can ask for its own from Settings. A teacher's reset of a student still sets a temporary password. There is still no reset form for an account to ask for one while signed out (§17.1).
- New passwords have three rules:
  - at least 8 characters;
  - at least one number or symbol (`[\p{N}\p{P}\p{S}]`);
  - different from the current password (the temporary one, while `mustChangePassword` is set).

  The contract enforces the first two (`400 VALIDATION_FAILED`) and the server the third (`400 PASSWORD_UNCHANGED`). Existing passwords are never re-validated. `/change-password` shows the rules and a strength meter.
- `/forgot-password` makes no request of its own; it reads the centre's public answer (§5.6) like the sign-in page. It tells a Google user that no password is needed, and everyone else to ask the front desk (the centre's phone and hours, else §4's build values, when configured; the number is a `tel:` link) or their teacher, or on the staff host an administrator, whom the brand panel's help line names there too; while password sign-in is off it goes to `/login`.
- **Set-password links** (R5, T-R5.3). A link carries a 256-bit token in the URL fragment (`/set-password#token=…`), which the page removes from the address before it sends anything, so the token reaches neither a server log nor a `Referer`. Only the token's SHA-256 is stored; the token itself waits, sealed, in the email outbox until the message is sent (`docs/plan/20-data-model.md` §49). Issuing a link revokes the account's earlier unused links, so one is live at a time, and it lasts 24 hours and works once. `POST /auth/set-password/check` names the account (`email`, `fullName`, `purpose`, `expiresAt`). `POST /auth/set-password` sets the password under the rules above (a weak one is `400 VALIDATION_FAILED` and spends the token's budget, not the token), clears `mustChangePassword`, stamps `passwordChangedAt`, revokes the account's other links and every refresh family, moves `session_epoch`, forgets the cached permissions and signs the account in, and audits `user.password_set` with the link's purpose. Two submits of one link set the password once; the other is `410`. An unknown, used, expired or revoked link and the link of a disabled account all answer the same `410 SET_PASSWORD_LINK_INVALID` with the same body, so a link says nothing about why it fails. Disabling an account revokes its unused links in the same transaction that revokes its refresh families, and enabling it again restores none: what was out in the world when access ended stays ended, and an Admin who wants the person back sends a new link through Reset. A token is refused before any password is hashed. While the centre has password sign-in off, using a link is `422 PASSWORD_SIGN_IN_DISABLED` before the token is looked at, an invite sends a sign-in invite and no link, and a reset is refused. A reset issued for someone else ends the account's sessions as every reset does; `POST /auth/set-password/request`, the signed-in account's own request from Settings, keeps the session it is made from, and using the link ends the others. A `purpose: invite` link is an account's first password; `reset` is any later one. A Google link is never removed by setting a password. The set-password page and Settings read the centre's public answer, asking the browser to revalidate it and keeping it for thirty seconds, so the page shows no form and Settings offers no link for a password the centre no longer accepts. The page waits for the answer three seconds and never changes its mind once it has decided; Settings draws the control until the answer says off. When the answer is late, fails or was stale, the form or the control shows and the server's `422` is the backstop.
- **Guards that are not permissions** (70 §4.3), enforced by the server. A guard on a student runs after the student is found in the caller's scope, so another teacher's student answers `404`, never `403`.
  - **Strict student targets.** Every student read and write (the Students list and record, update, reset, bulk reset and delete, class membership, individual assignment targets, and the dashboard's counts) accepts only a role in `app.student_like_roles`: the built-in Student, or a custom role granted nothing but `learning.take_tests`. An Admin with "Take tests" turned on is never a student target. For an assignment's individual targets the rule applies to a target being added: a student who is already a target stays on the assignment when they are disabled or their role stops being student-like, so the teacher can still publish, edit and close it (#210).
  - **The subset rule.** `updateStudent`, `resetStudentPassword`, `resetStudentsPasswords` (for each student in it) and `deleteUser` need the target's permissions, without `learning.take_tests`, to be a subset of the caller's (`access.CanActOn`); otherwise `403 FORBIDDEN`. Since R5 it also covers every Admin write to an account (§5.7: create, role change, disable, enable, sign-out, resets, transfer and every user-import row, refused with `403 TARGET_ROLE_NOT_ALLOWED`), every role write (§15) and the AI credit writes that name a teacher.
  - **Disabling.** `updateStudent` with `disabled`, either value, also needs `people.users.manage`; otherwise `403 FORBIDDEN`.
  - **Shared students.** A reset, single or bulk, or a new `email`, by a caller without `people.users.manage` needs a student no one else reaches: every class they are in, archived ones included, is the caller's; no other account created them; no other account's assignment targets them individually; and a student in no class was created by the caller. Otherwise `403 STUDENT_SHARED`, and nothing is written. Sending the address the student already has is not a change. A new address could take the account over through Google sign-in, which links by email (§5.1).
  - **The last Admin.** The `users_last_admin` trigger refuses any demotion, disable or delete that would leave no active Admin, whatever the path. Since R5 a role change or a disable that would do so answers `409 LAST_ADMIN` (§5.7): the command locks every active Admin in id order first, so two Admins ending each other's access at once leave one, and the trigger stays behind it.
  - **Not oneself.** A role change, a disable and a reset of the caller's own account answer `422 CANNOT_ACT_ON_SELF`; one's own password changes through Change password, and one's own sign-out everywhere is allowed.
  - The built-in Student role cannot lose `learning.take_tests`.

### 5.5 API reference session

- `/docs` and `/docs/openapi.json` are served by the API beside the contract and open only to a holder of `system.api_reference`, a hidden key only the Admin holds (70 §4.1). A browser navigating there sends no bearer token, so they check a separate cookie instead.
- `POST /admin/docs-session` (`openDocsSession`, `x-permission: system.api_reference`, rate-limited per signed-in user, §6.5) sets `quizzivy_docs`: `Path=/docs; HttpOnly; Secure; SameSite=Strict; Max-Age=900`. Its value is a JWT for the `docs` audience that carries the caller's session epoch, signed with a key derived from the access-token key: a docs token is never accepted as an access token, and an access token never opens the docs.
- `GET /admin/api-reference` (`getApiReferenceSummary`) and `GET /admin/api-reference/openapi.json` (`downloadOpenApi`), both `x-permission: system.api_reference`, rate-limited per signed-in user and reached with the bearer token, not the docs session, back the console's API reference page. The first reports the embedded contract's OpenAPI and document versions, its operation count and the count under each tag, read once per process; the second downloads `api/openapi.yaml` converted to JSON unchanged (`server/gen/contract/openapi.json`, written by `make gen`: the operation ids and descriptions as authored, not the PascalCased embedded spec the docs page renders) as `quizzivy-openapi.json` with `Cache-Control: no-store`. The body is declared as a byte stream so the generated server writes the JSON as it is.
- The gate resolves the cookie's user through the same principal cache as the API (§5). A missing, tampered or expired cookie, an unknown or disabled user, or a cookie older than the user's session epoch → `401`; a role without `system.api_reference` → `403`, both in the error envelope with no page or contract leaked. `POST /auth/logout` clears `quizzivy_docs` together with the refresh cookie, so signing out also ends an open docs session.
- The SPA's admin settings open the reference: the new tab is opened synchronously in the click, `opener` is cleared, and only then is the session requested and the tab pointed at `/docs`.
- `DOCS_PUBLIC=true` skips only the cookie check, for local development. The server refuses to start with it when `APP_ENV=production`; SRI, the page's CSP and the rate limit apply everywhere.

### 5.6 Organization settings and the sign-in policy

- One settings document for the installation (`app.organization_settings`, `docs/plan/20-data-model.md` §51): **profile** (`name` 1 to 120, `shortName`, `website`, `contactEmail`, `frontDeskPhone`, `frontDeskHours`, `address`; an optional text empty after trimming is `null`), **logos** (light and dark), **sign-in** (`google`, `password`, `forcePasswordChange`, `joinCodes`, `allowedGoogleDomains`) **retention** (`keepAnswersMonths`, `keepFocusEventsMonths`, `anonymiseDisabledAfterMonths`) and the usage **limits** (CR-002, below). `GET /admin/settings` reads it and `PUT /admin/settings` replaces it, both `system.settings.write`, Admin only. A save names the `expectedRevision` it read and answers `409 STALE_WRITE` when someone saved since; it writes an `organization.updated` audit row in the same transaction, naming the changed fields, and for each changed usage limit its value before and after (`null` for the default); no other value is recorded. A save that changes nothing writes nothing: the revision stays and no audit row is added.
- **Field rules.** The name and short name hold no line break, other control character or invisible (format) character. A website is a domain (`quizzivy.com`) or an `https` address, with no spaces and no credentials; `http`, other schemes and a bare word are refused. A contact email is a local part and a domain with a dot, as an address and nothing wrapped around it.
- **The front door.** `GET /public/organization` (open, `Cache-Control: public, max-age=300`, 120 a minute and 2,000 an hour per address) returns only what the sign-in page prints: name, short name, website, contact, hours, address, the logo URLs, which of Google and password sign-in are on, and whether joining by code is on. It carries no counts, plan, domain list, retention value or revision.
- **Logos.** `POST /admin/settings/logo` (multipart `{file, variant}`, 1 MiB, 20 an hour per signed-in user) checks and stores a logo content-addressed at `branding/{sha256}.png`; it applies only when a `PUT` references it. The server accepts a PNG and nothing else: it is square within 2%, 256 to 2048 px a side, decoded under the shared image gate and encoded afresh, which drops its metadata. An SVG answers `415 MEDIA_TYPE_UNSUPPORTED`, because proving an SVG cheap to draw means resolving its references as three browsers do; the settings page instead draws the Admin's SVG to a 1024 x 1024 canvas in their browser and uploads the PNG (D-019). `GET /public/organization/logo` serves the bytes as an attachment under `nosniff`, immutable when `v` is the current hash. A logo object that no setting names is removed by the daily housekeeping (`branding_objects`) once it is 24 hours old, so the save that names a fresh upload still finds it; identical bytes are one object. The database still admits the type `image/svg+xml`, a value the application never writes and reads as no logo.
- **The switches.** Password off answers `403 PASSWORD_SIGN_IN_DISABLED` to every password sign-in alike; Google off answers `403 GOOGLE_SIGN_IN_DISABLED` to sign-in and linking; a non-empty domain list refuses a Google email outside it with `403 GOOGLE_DOMAIN_NOT_ALLOWED`; unlinking the last way in answers `409 LAST_LOGIN_METHOD`. "Force password change" decides `mustChangePassword` for every temporary password issued afterwards, and leaves existing flags alone. Joining by code off makes `/join/preview`, `POST /app/classes/join` and Google-with-a-code answer exactly as an unknown code does.
- **Lockout.** A save that would leave the Admin saving it, or every active built-in Admin, with no way in is refused with `422 SIGN_IN_POLICY_LOCKOUT`, judged inside the save's transaction. `POST /admin/settings/sign-in-impact` previews the judgement and writes nothing.
- **Propagation.** Each server keeps the document for at most 30 seconds and replaces it at once when it saved, so another server serves the old policy for up to 30 seconds after a change.
- **The settings page.** System settings is `/admin/settings/:section` in the Admin console: Organization (also the bare address), Sign-in, Data & privacy (`data`) and Plan & usage (`plan`); an address for any other section is replaced by the bare one. The sections edit one form over the whole document and share one unsaved-changes bar; they stay mounted, so an edit survives a visit to another, and leaving the page with unsaved changes asks first. Save changes sends the whole document at the revision the form was last reset from, never a newer one that a background read has seen, so a save made elsewhere answers `409 STALE_WRITE`: the bar shows the server's message with Reload, which reads the document again and replaces the form. A rule the server refuses (`400 VALIDATION_FAILED`) is shown on its field and opens the section that holds the first such field. Once a save succeeds the front door is read again past the browser's five minutes (`GET /public/organization` with `cache: no-cache`, then every query under its key is invalidated), so the sign-in page and the teacher join-code callout follow the setting at once.
- **The Sign-in section.** The four switches and the Google domains, typed as chips: Enter, a comma or a space adds one, which is kept lower-case, without a leading `@`, once; Backspace in the empty input removes the last. While the edited policy differs from the saved one, and has a method on and only valid domains, the page asks `POST /admin/settings/sign-in-impact` a moment after the last edit and warns "{n} người sẽ không đăng nhập được nữa." (with the Admins among them). A policy with no method, or one the server counts as locking out the caller or every Admin, pauses Save changes, which stays focusable and says why in the bar and under the card; a `422 SIGN_IN_POLICY_LOCKOUT` from a save is shown the same way until the policy changes.
- **The logo dialog.** "Thay logo" takes a required logo for a light ground and an optional one for a dark ground, each a PNG of at most 1 MiB or an SVG, square within 2% and at least 256 x 256. A file the browser can tell is unusable is refused on its field before anything is sent; an SVG is drawn to a 1024 x 1024 canvas and sent as the PNG it exports (D-019); a refusal from the server shows its message on the field until another file is chosen. A stored logo shows in the Organization tile at once and applies when the settings are saved.
- **Data & privacy** (T-R5.28b). The three retention choices join the one form: answers kept 1 year, 2 years or for ever; focus-loss events 6 months, 1 year, 13 months (the default) or 2 years; disabled accounts anonymised never, after 1 year or after 2. The nightly sweep applies them (§13.3). Saving a retention that keeps anything for less time first asks `POST /admin/settings/retention-impact` what tonight's sweep would remove and lists it in a confirmation; a retention that keeps everything as long or longer saves without asking. "Export all data", beside the form and not part of it, asks (under `system.data_export`, which only the Admin holds) for a ZIP of the centre's data with or without the attempt answers (§15); the email that says it is ready links to `/admin/exports/:id` (§8). A fourth row, read-only and with no control, says how messages are kept (R7, DG-96): kept, and anonymising an account deletes its direct messages.
- **Plan & usage** is the centre's usage limits (CR-002, D-060), part of the one form: People (accounts not disabled, and teachers), File storage (every stored file, one teacher's media library, the documents of the open imports for the centre and for one teacher), Email (per day and per month in `APP_TIMEZONE`) and Database and warnings (the approximate database size, which only warns, and the share of a limit at which the Overview warns). A row names the limit, what it bounds and what is in use now (from `GET /admin/usage`, left out when that cannot be read), and holds the value: a whole number, or a size in MB or GB rounded to whole megabytes. An empty field is `null` and takes the default the row names with its source: the deploy's variable when one is set, else the hosting plan's figure (R2 free 10 GB, Resend free 100 a day and 3,000 a month, a 10 GB warning line for the database on the server's 50 GB disk), else the app's own (5 GB per media library, 1 GB and 256 MB of import documents, warn at 80%), and for accounts and teachers no limit. Use default empties a typed field. A limit below what is in use is saved and the row says what it will refuse; nothing is disabled or deleted. The month's AI credits are one line with a link to the AI credits page while the server reports them. The meters are the Overview's.

### 5.7 Admin user management (R5)

The Admin console's Users screen (§8) reaches every account whatever its role, under `people.users.manage`; a role change also needs `people.roles.manage` and a transfer `scope.all`. The operations are in §15.

- **Reading.** `listUsers` is the table: every account, newest first, in five tabs (All; Teachers, everyone who is neither the built-in Admin nor a strict student target; Students, the strict student targets of §5.4; Admins, the built-in Admin role; Disabled), a search over the name and the email together without case or accents (`users_search_trgm_idx`, from three characters), an exact `email`, and the status chip. `getUser` adds who created the account, up to 20 classes, what it owns, the tests it is taking, up to 8 recent events and `can`, the guards' answer for this caller and this account, which the screen follows to show or hide each action.
- **Creating.** `createUser` adds an account of any role the caller may give (the subset rule, §5.4; never the Assistant, `422 ROLE_NOT_ASSIGNABLE`), with `delivery`: `email_link` creates it with no password and queues an `invite` link in the same transaction; `temporary_password` shows the password once and marks it for change unless the centre allows keeping it (§5.6). A student can be enrolled in a class at once, by a caller with `scope.all`. An address in use in any letter case is `409 EMAIL_TAKEN`. Names are read as NFC, trimmed, with white space collapsed, and refused when empty, over 200 characters or holding a control, format or filler character; an address that holds a space or an invisible character is refused by one rule in Add user, the student forms and the import.
- **Ending access.** A role change, a disable, a sign-out everywhere and each kind of reset revoke the account's refresh families and move its `session_epoch` in the transaction of the change, and forget its cached principal after it, so its next request is refused, or authorised by the new role, at once on this machine and within ten seconds on another. A disable also revokes its unused set-password links and fails the messages still queued for it; enabling it again restores none of them. A reset either sets a temporary password or clears the password and queues a `reset` link, and ends the account's older links. The guards run in this order: the account exists (`404`), the subset rule (`403 TARGET_ROLE_NOT_ALLOWED`), not oneself (§5.4), the last Admin (`409 LAST_ADMIN`); a reset of a disabled account is `409 ACCOUNT_DISABLED`, and a reset or a temporary password while password sign-in is off `422 PASSWORD_SIGN_IN_DISABLED`. A role change to a role that opens no teacher workspace, for an account that owns classes, tests, questions, media or assignments, is `409 USER_OWNS_CONTENT` with the counts. A write whose account or role kept changing under it is `409 STALE_WRITE` after three tries, with nothing written. The bulk disable and reset (up to 100 accounts; 40 for temporary passwords) run one transaction per account and answer what was done and, per account refused, its code. Each write is audited (`user.role_changed`, `user.disabled`, `user.enabled`, `user.signed_out_everywhere`, `user.password_reset`), and a write that changes nothing writes no row.
- **Transfer content** (DG-56). `transferUserContent` gives everything a disabled account owns, every class it teaches and every test, question, question group, media asset and assignment, deleted and archived ones too, to another active holder of `workspace.teacher`, in one transaction; who made each row stays. Unfinished Word imports stay with their creator, and the students the account created whom the recipient does not reach are reported as left behind. A live account is `409 USER_NOT_DISABLED`, a recipient that cannot take it `422 INVALID_RECIPIENT`. With `notify` the recipient is told (`content.transferred`).
- **Importing users** (T-R5.14). A CSV or XLSX file of at most 5 MiB and 2,000 rows (`full_name`, `email`, `role`, `class`) is previewed, then stored as a job with its accepted rows; the import worker creates the accounts 25 to a transaction, each audited as `user.created`, re-reading the importer's rights from the database at every batch. An address that already has an account is skipped and never changed, and the file's text is not stored. Delivery is by `email_link` (one invite per created account) or by `sheet`: the temporary passwords, sealed under `SECRETS_KEY`, are handed to the importer once as a CSV within 24 hours and erased in the same transaction, and erased unread when the 24 hours end. Every cell a spreadsheet would run as a formula is written with a leading `'`, and an address of that kind is refused when the file is read.
- **Activity and statuses** (DG-54, T-R5.4). An account is active on a day when it makes an authenticated request that day: the principal resolver stamps `users.last_active_at` and a row of `user_activity_days`, at most once per user every five minutes per instance and again at the first request of a new local day in `APP_TIMEZONE`, written in batches every 30 seconds or at 200 entries, so an idle API writes nothing. A sign-in stamps `last_sign_in_at` and its method (`password`, `google` or `set_password_link`), and a change of one's own password `password_changed_at`, which Settings shows as "Changed …". An account's status is the first of `disabled`, `must_change_password`, `never_signed_in` (`last_sign_in_at` is null) and `active`; the Users table and the teacher's Students list (`accountStatus`, `neverSignedIn`) read it from the server, and `getAdminOverview` counts by the same order.

### 5.8 Two web hosts and their sessions

Decided by the owner on 2026-11-13 (web#51). The web is one build on two hosts, and a sign-in session belongs to the host it was opened at.

- **The hosts.** The student host (`my.quizzivy.com`) serves the student's pages at its root, `/join` and the sign-in pages. The staff host (`portal.quizzivy.com`) serves `/teacher/*`, `/admin/*` and the sign-in pages, and answers `/` with the user's console. A path of the other host is a 404 there; there is no redirect between hosts, and none from `app.quizzivy.com`, which is gone. The build reads its own origin against two build inputs (`VITE_STUDENT_APP_URL`, `VITE_STAFF_APP_URL`): at any other origin, or when the two are one, it serves every page from one host (`routesFor`, `src/app/host.ts`), which is how local development, the E2E suites' default origin and a preview run.
- **The audience of a request.** The API reads the `Origin` header, which a page cannot forge, against `STUDENT_APP_URL` and `STAFF_APP_URL`: `student`, `staff`, or `any` for every other origin, for none, and while the two settings name one origin. Both settings are origins, set together, each listed in `CORS_ALLOWED_ORIGINS`, and required in production.
- **A cookie per audience.** `quizzivy_refresh_student`, `quizzivy_refresh_staff`, and `quizzivy_refresh` for `any`, each with the attributes of §5.2 and host-only on the API's host. Every operation that reads or sets the refresh cookie uses the one of its request's audience and never another, so one browser holds a student session and a staff session side by side.
- **A session keeps its audience.** `refresh_tokens.audience` is copied to each successor. A token presented under another audience's cookie is `401 REFRESH_TOKEN_INVALID`, and is neither rotated nor treated as reuse.
- **A token belongs to its host.** The access token names the audience of its session. A `student` session is answered `403 FORBIDDEN` by every operation under `/teacher` and `/admin`, and a `staff` session by every operation under `/app`, whatever the account's permissions. `any` has no such limit.
- **Admission.** The staff host admits an account that `workspaces` gives `teacher` or `admin`. The student host admits one it gives `app`, and one it gives no staff workspace, so every account has a host. `any` admits every account. An account with both sides is admitted at both, with a session at each. Admission is decided each time a session is opened: at password sign-in after the password is verified, at Google sign-in after Google has confirmed the identity, at a set-password link before the password is set, and at every refresh.
  - A refused sign-in answers `403 FORBIDDEN` with a message that names the other host, opens no session and changes nothing; a wrong password is `401` at either host, so the answer tells an account's kind only to someone who holds its password. The web shows the message with a link to the other host's sign-in page.
  - A refused refresh revokes the session and answers `401`: a role that changed ends the session at the host the account left.
  - A Google sign-in that carries a join code is refused at the staff host before Google is asked: a code makes a student.
- **Signing out and the session list.** `logout` ends the session of the request's host and clears that host's cookie; at the student host it leaves the docs cookie (§5.5), which is the Admin console's. `listSessions`, `revokeSession` and `revokeOtherSessions` see the sessions of the request's host only. A password change, a set-password link, an Admin's reset or sign-out and disabling an account end the account's sessions at both hosts (§5.7).
- **Links.** A class's join link and QR name the student host, whatever page the teacher has open (§6.4). An email's link points into its recipient's host, chosen as the message is sent: the staff host when the recipient's role opens the teacher workspace or the Admin console, and for the data-export message whoever receives it; the student host otherwise.
- **Google.** Each host has its own callback, `<origin>/auth/google/callback`, registered on the OAuth client and listed in `GOOGLE_REDIRECT_URI`.

---

### 5.9 The landing site

Decided by the owner on 2026-11-14 (web#66, web#77): the Landing of `quizzivy.com` opens before v1.0 and says only what the product has.

- **A site, not a host of the app.** `quizzivy.com` serves the Landing at `/`, the privacy notice at `/privacy`, the status page at `/status`, and a not-found page for any other path. It has no sign-in page and no session, and reads no cookie: a signed-in visitor sees it like anyone.
- **A build of its own.** The site is `web/dist-landing`, built from `src/features/landing` with the app's tokens and public files and none of the app's entry, and deployed to a Pages project of its own (owner, 2026-11-15). Its first load is held under 200 KB of JavaScript, gzip. It serves `/version.json` as the app does, and any path it has no file for answers its `index.html`, so a direct visit to `/privacy` or `/status` opens that page.
- **Nothing is asked when it opens.** The centre's name, phone, email and address are build values (`VITE_ORG_NAME`, `VITE_ORG_FRONT_DESK_PHONE`, `VITE_ORG_EMAIL`, `VITE_ORG_ADDRESS` and its English form `VITE_ORG_ADDRESS_EN`), and a line that is unset is hidden. The site makes two calls to the API, each on an action: the consultation form (`POST /public/leads`) and the status page (`GET /public/status`), without credentials.
- **What the API admits from it.** `LANDING_URL` names the site's origin, or several separated by commas: production holds `https://quizzivy.com` alone, and a second origin is there only for the length of a test. The API answers a listed origin CORS for those two operations, preflight included, without `Access-Control-Allow-Credentials`, and for nothing else. Such an origin is not a web host of §5.8: it is never in `CORS_ALLOWED_ORIGINS`, has no refresh cookie, and is not in the Google client.
- **One address.** The site is published at `https://quizzivy.com` (`VITE_LANDING_URL` in its build). The Landing and the notice name that address as their own, and so do the site's `robots.txt` and `sitemap.xml`. Its Pages project's own hosts, `pages.dev` and one per deployment, serve the same pages with `X-Robots-Tag: noindex`, and the app's two hosts send that header on every page, so a search finds the Landing and nothing behind a sign-in. A shared link shows the site's own picture (`share.png`, `og:image`).
- **Links into the app carry their host.** "Đăng nhập" offers the student host's and the staff host's sign-in page; a class code typed on the Landing, checked by §6.1's rules, opens `/join/<code>` on the student host. Class links and QR codes name the student host, as before.
- **Consent.** The form sends only after its box is ticked. The request carries `consent: true` and the version of the notice it linked to, and the server stores both with the time. A changed notice is a new version.

## 6. Class join codes (self-signup)

### 6.1 Model

A join code belongs to a class and is a **bearer secret**: whoever holds it can enrol. Treat it accordingly.

- Format: 8 characters from an unambiguous alphabet `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no `0/O`, `1/I`). Displayed grouped `XXXX-XXXX`; accepted with or without the dash, case-insensitive.
- Generated from a CSPRNG. Never sequential, never derived from the class ID.
- Per-code controls: `expires_at` (default 30 days, counted to 23:59:59 of the last day in the issuer's calendar zone), `max_uses` (default null = unlimited), `uses_count`, `revoked_at`.
- One **active** code per class at a time. Rotating issues a new code and revokes the old one; previously enrolled students are unaffected.
- Stored encrypted, so it can be read back for its teacher and for admins (D5), and found by a keyed hash (§6.5). A code issued from v0.8.0 on is sealed under the server's `JOIN_CODE_KEY`, which the database never holds (§13.3). A code issued before v0.8.0 was held only as its SHA-256: it redeemed but could not be read back. v0.10.0 replaced every such code that was neither revoked nor expired, once, when the API started: `jobs.RotateLegacyJoinCodes`, which `Serve` runs beside the prunes and nothing else runs, under a two-minute budget and never on a timer. Each class is its own transaction, taking advisory lock `(73819, 41)`, then the class row, then re-reading the class's active code, so machines that start together rotate a class once and a second run finds nothing; a class that lost a deadlock is tried once more after the others, and a class the run could not reach waits for the next start-up. The sealed code keeps the old one's expiry, use cap (a stored NULL stays NULL), use count and creator, so a code that had reached its cap is used up again and the rotation admits no student the old code refused (F-67); it leaves the class's self-join setting as it is, and is audited as the System (`class.join_code_rotated`, reason `legacy_rotation`, hints only, never a code). Archived classes are rotated too. Each class's teacher is told once in the app (`join_codes.rotated`, with how many of their classes and the first five names); the old code then answers as any replaced code does, "revoked" where self-join is open and as an unknown code where it is closed or the class archived. R5 removed the job and the scheme-1 lookup (T-R5.1): a code is found only by its keyed hash, a revoked or expired scheme-1 row answers as an unknown code, and the database refuses a code that is neither revoked nor sealed (`class_join_codes_live_encrypted`; `docs/setup/operations.md`, "Legacy join codes").
- The key is standard base64 of exactly 32 random bytes, kept in the server's secrets file (`app.secrets.env` on the VPS) with an offline copy. The API refuses to start without it and never logs it. HKDF-SHA256 derives three values from it, each under its own label: the AES-256-GCM key, the HMAC-SHA256 lookup key and a 16-bit key id; a key whose id derives to 0 is refused.
- Rotating the key: one deploy sets `JOIN_CODE_KEY_PREVIOUS` to the old key and `JOIN_CODE_KEY` to the new one, and codes under either key redeem and read back. `maintenance rekey-join-codes -apply` then re-seals every code under the old key with the new one, and the old key is unset (`docs/setup/operations.md`, "Join-code key"). A lost key leaves every code sealed under it unreadable and unredeemable: rotate every class's code.

### 6.2 Student flow

```
/join                → enter code; at 8 valid characters the class is previewed inline
/join/:code          → deep link (QR / message): code prefilled and previewed
                     → preview card: class name, its schedule and room (R8), teacher,
                       "Tham gia {class}"
                     → signed out: sign in (Google → POST /auth/google {code, joinCode};
                       or password → POST /app/classes/join after sign-in)
                     → signed in: POST /app/classes/join at once
                     → Joined: "Bạn đã vào lớp {class}", "Đến lớp của tôi" → /classes
/join/:code/confirm  → redirects to /join/:code
/, /classes          → "Tham gia lớp" opens the Join dialog for a signed-in student:
                       the same field and preview, then POST /app/classes/join
```

The preview exists so the student sees **which class they are joining** before authenticating. Never create an account and enrol in one blind tap.

- **Typing.** The field uppercases, drops spaces and dashes, and shows a dash after four characters. A character the alphabet never uses (`0`, `O`, `1`, `I`) marks the field invalid and sends nothing.
- **Lookup.** One lookup runs per complete code, after a 250 ms debounce. Every failure (invalid, expired, exhausted, revoked) shows the same message, and nothing about any class reaches the page. An answer is remembered for 30 seconds, a refusal as much as a class, so retyping a code sends nothing. An edit does not abandon a lookup already out, which the server has counted. A lookup that could not be made is sent again only when the code is retyped.
- **Signed out.** The join context (code, class name, teacher) is kept for 30 minutes in `sessionStorage` across sign-in. While a class is remembered the sign-in page says under "Tiếp tục với Google" that it creates the account of someone who has none, and its last line offers "Nhập mã khác" (`/join`) in place of joining a class. A must-change-password account goes through `/change-password` first, and the join then continues.
- **In the app.** A signed-in student joins without leaving the page. "Tham gia lớp" on Classes, and on Home for a student in no class with nothing assigned, opens the Join dialog: the same field and lookup, the class found (name, and "{teacher} · {schedule} · {room}" since R8) and "Tham gia", which calls `POST /app/classes/join`. On success the class and assignment lists refetch, a toast says "Bạn đã vào lớp {class}" and the dialog closes; it waits for the class list first, for at most three seconds. A 429 shows the server's message with the wait from `Retry-After`. The typed code and the state of a join are forgotten when the dialog closes. `/join` and `/join/:code` stay for links and QR codes.
- **Already a member.** The dialog compares the preview's `classId` with the student's own classes (`GET /app/classes`): a member reads "Bạn đã ở trong lớp này rồi." and cannot join. The server checks the code's state before membership, so a member who types a dead code reads the failure message. The enrolment is idempotent: a member's join answers 200 with the class and counts no use of the code, so on `/join` it reads as joined.
- **Joining by code switched off.** While the centre has joining by code off (§5.6), `POST /join/preview`, `POST /app/classes/join` and Google sign-in with a `joinCode` answer exactly as an unknown code does, so nothing says whether a code exists. `/join` says that joining with a code is off in place of the form and forgets the remembered class, and the sign-in page neither links "Have a class code?" nor names a remembered class (T-R5.29). The teacher's side is §6.4.
- **Outcomes.** On `/join` an enrolment failure shows its message on the Joined page, with "Thử lại" (T-R11.23): it joins again at once when the request may now go through (no answer, a rate limit, a server error), and otherwise goes back to the form with the code in it. In the dialog a code that died after the preview shows the failure message, and any other failure "Không thể tham gia lớp. Vui lòng thử lại." An account that is not a student is told that joining is for student accounts.

### 6.3 Why Google-only for self-join

Self-signup with email + password requires a verified email: a message sent, a link opened, and an answer for the address that bounced or was mistyped. Google hands us a verified email for free and is one tap on a phone, which is exactly the self-join case.

So: **self-join requires Google.** Password accounts are made by staff, one at a time or by import (§5.7). When this was decided the product sent no email; it does since R5, so what password self-signup still lacks is the verification itself, an `email_verifications` table and its page. The join flow would not change. This is a scoping decision, not a permanent constraint (§17.1).

### 6.4 Teacher controls

A class's code and members are managed by its teacher (`classes.teacher_id`), and by an Admin through `scope.all` (plan 70 §4.1). Another teacher's class answers 404, as a missing class does. The code operations and member changes need `teaching.classes.write`; the member list needs `people.students.read`.

On `/teacher/classes/:id` (the v0.7.0 path `/admin/classes/:id` redirects to it):
- The join link, its label and the line under the QR name the **student host**, not the host of the page the teacher has open (§5.8): `/join` is the student host's, and a link to the staff host would be a 404.
- Show the active code in full, with copy button, QR code, expiry, and uses count. `getJoinCode` reads the code back (§6.1), so the screen shows it whenever the teacher opens it, not only once when issued. The class cards show every code from one call, `listClasses` with `withCodes=true`, which opens a code exactly when `getJoinCode` would.
- **Rotate code** (confirm dialog: "Mã cũ sẽ ngừng hoạt động ngay").
- An **archived** class takes no new code: Rotate answers `409 CLASS_ARCHIVED` and leaves its current code as it is, because nobody can join an archived class (the code answers as an unknown one). Revoking stays allowed; restoring the class lets it rotate again.
- **Disable self-join** toggle — revokes the code without issuing a new one.
- Member list shows `joined_via` (`admin` / `join_code`) and `joined_at`, so the teacher can spot unexpected enrolments.
- Remove member (revokes access; attempts are retained, not deleted).
- **While the centre has turned joining by code off (§5.6, D-023)** the card does not hide: the "Students can join" switch and New code (Create code on a class without one) stay but are disabled, with "Trung tâm đang tắt tham gia bằng mã." / "Your centre has turned off joining with a code." as their reason; an existing code stays visible and is marked inactive; Stop stays. The Classes list does the same on its cards and menu, and its page lead says teachers add students instead of promoting the code. The callout above them is a row of its own, and names the way forward: a link to `/admin/settings/sign-in` for a holder of `system.settings.write`, "Hãy hỏi quản trị viên." / "Ask your admin." for anyone else. The server's writes stay allowed, because the per-class switch is the teacher's own state under the centre's rule and the redeem paths already answer as an unknown code. The rule reaches what hands the code on (D-028): Copy code, Copy link, Download QR and the QR on the card, and Copy link and Show QR on the list's cards and in their menu, are disabled with the same reason (the code stays visible, and Stop still works); New class creates the class, still open to joining, without a code, and its toast says the centre has joining off; its hint, the empty list and a class's empty Members text speak of adding students, not of a code. While the answer has not arrived, or failed, a screen behaves as if joining were on.

### 6.5 Security requirements — non-optional

A leaked code lets a stranger into the class. Mitigations, all required:

- **Rate limit** the open operations and those that hand out a credential, and return `429` with `Retry-After`, in whole seconds rounded up, so a client that waits as long as it is told to is let in. Without this, an 8-char code space is still worth probing at scale. The budgets let a class of 40 behind one school address make three tries at each step (T-R2.15):
  - `POST /join/preview`, `POST /app/classes/join` and `POST /auth/google`: 120/min and 600/h per address; 200/h per code, from any address. Google sign-in counts a code only when the body carries a `joinCode`.
  - `POST /auth/login`: 120/min and 600/h per address; 10/min per address and email; 20/h per email. The email is the address as the sign-in finds it (D-034): the lower-cased bare address, so every spelling of one account spends one budget.
  - `POST /auth/refresh` and `POST /auth/logout`: 120/min and 1,200/h per address.
  - `POST /auth/set-password/check`: 120/min and 1,000/h per address; 20/h per token. `POST /auth/set-password`: 60/min and 600/h per address; 10/h per token. A token is counted as sent, so a wrong guess spends the budget of the string it guessed and a password that fails the rules spends the token's. A class of 40 behind one address opens its links together without meeting either limit.
  - `POST /public/leads`, the landing site's form: 3/min and 10/h per address, and a body of at most 4 KiB. A request that fills the field no person sees, or whose phone number already has two stored requests from the last 24 hours, is dropped and still answered `202 {received: true}`: a refusal there would say that the number was used before.
  - `POST /public/email-events`, Resend's webhook: 120/min per address. It answers `204` to a delivery whose signature it can check and `401` to any other, and nothing else.
  - `GET /public/status` and `GET /public/organization`: 120/min and 2,000/h per address; the logo's bytes 300/min.
  - `DELETE /auth/sessions/{familyId}`: 10/min and 60/h, and `POST /auth/sessions/revoke-others`: 5/min and 30/h, per signed-in user. Neither hands out a credential; each moves the user's session epoch and so makes every device of the user refresh (T-R4.9).
  - A code is counted after normalization, so respelling it buys no fresh allowance. Guessing stays at 600 codes an hour per address on each operation that checks one.
  - The signed-in operations that hand out a credential are limited per signed-in user, after the permission check and wherever the user connects from, so staff behind one address do not share a budget (T-R4.53): `resetStudentPassword` 5/min and 30/h, `resetStudentsPasswords` 2/min and 10/h, `createStudent` 30/min and 300/h, `createUser` 30/min and 300/h (T-R5.9a), `resetUserPassword` 5/min and 30/h, `resetUsersPasswords` 2/min and 10/h, `changeUserRole` and `disableUser` 30/min, `disableUsers` 10/min (T-R5.9b), `transferUserContent` 10/min (T-R5.10), `previewUserImport` 10/min, `createUserImport` 5/h and `downloadUserImportSheet` 5/min (T-R5.14), `rotateJoinCode` 10/min and 60/h, `getJoinCode` 60/min and 600/h, `listClasses` 60/min and 600/h (it can open every code of a page), `listAllClasses` 60/min and 600/h (the Admin's Classes, every code in full, T-R5.11), `openDocsSession` 5/min and 30/h, `requestSetPasswordLink` 3/min and 10/h. A caller with no session or without the permission is answered `401` or `403` and spends no budget.
- **Bounded bodies.** The six operations with a bucket keyed on a body field (login, Google sign-in, the preview, the in-app join and the two set-password operations) accept at most 8 KiB and answer `413` before any handler, so padding cannot hide the key from its bucket.
- **Every limit is tested, and so is every open answer.** One test drives each operation with a limit through the whole router past each of its windows, and asks again after the wait it was told; another compares every status, header and field of the thirteen open operations with `testdata/public_responses.golden`, so a field added later is seen in review (T-R11.10).
- **Constant-time comparison** on code lookup; look up by a keyed hash (HMAC-SHA256) of the normalized code, not by plaintext equality. A live code issued before v0.8.0 was found by its SHA-256 until v0.10.0's start-up rotation replaced it (§6.1); since R5 (T-R5.1) nothing is found that way, and a revoked or expired one answers `JOIN_CODE_INVALID` as an unknown code does.
- No audit row or log line carries a code, its ciphertext or its hash.
- `POST /join/preview` returns exactly five fields: the class's id, its name, the teacher's display name, its weekly `schedule` and its `room` (R8, D5). Never student names, counts, a member list or assignment titles. The id is a uuidv7: it reveals only when the class was created and grants nothing by itself. The Join dialog uses it to tell a student who is already a member (§6.2). It is an unauthenticated endpoint.
  - `schedule` and `room` are the facts a teacher prints on a flyer: the weekly pattern (`{slots: [{weekday, startTime, durationMinutes}], label}`, the class's free-text label beside slots from its active series) and the room (the class's own, else the one room its active series share), both null when the class has neither. They come from the series alone, never from `class_sessions`, so no session date, note, move or cancellation reaches the preview, and no member, session or attempt count does (DG-02).
  - They are read only after the code has passed every check. A refused code answers exactly as before, with no class text, and reads no series. The rate limits are unchanged. `TestTheSuccessBodyHasExactlyFiveKeys` (Go) and `web/tests/units/contract/openapi-contract.test.ts` (the web, which also pins `ClassSchedule` and `ScheduleSlot` to the weekly pattern) pin the five keys; the leak review is in Quizzivy/api#86, which filled them after api#80 moved that pin from three keys to five.
- Log every enrolment (`class_id`, `user_id`, `ip`, `user_agent`, `at`) to the audit table.
- Expiry defaults to 30 days precisely so an abandoned code stops working on its own.

**Deliberately not built:** an approval queue. For a small practice, rotate-and-remove is sufficient and one less state machine. Revisit if enrolment volume grows (§17.2).

---

## 7. Domain model (frontend types)

Mirrors §13. IDs are UUID strings; timestamps ISO 8601 UTC.

```ts
interface User {
  id; email; fullName;
  displayName?: string;
  avatarUrl?: string;
  hasPassword: boolean;                 // false for Google-only accounts
  linkedProviders: ('google')[];
  mustChangePassword: boolean;
  createdAt;
}

type PermissionKey = 'content.tests.write' | /* … */ 'system.leads';  // the 22 keys of 70 §4.1, in catalogue order
type Workspace = 'teacher' | 'admin' | 'app';

interface CurrentUser extends User {    // the signed-in user only; a payload about anyone else carries User
  role?: CurrentUserRole;               // the role the user holds, for display; never read to decide what the user may do
  permissions: PermissionKey[];         // the role's effective keys, in catalogue order
  workspaces: Workspace[];              // derived from permissions; the web guards read these (§5.4)
  phone?: string;
  locale?: 'vi' | 'en';
  timeZone?: string;
  preferences?: UserPreferences;
}

interface CurrentUserRole {             // on the caller's own document only; the server always sends it
  id: UUID;
  builtinKey: 'admin' | 'teacher' | 'assistant' | 'student' | null;   // null for a custom role
  name: string;                         // the stored name, 1 to 60 characters
}

interface UserPreferences {
  theme?: 'light' | 'dark' | 'system';
  workspace?: 'teacher' | 'admin';      // the console the user last switched to; a built-in Admin opens it after sign-in
  compactTables?: boolean;
  largerTestText?: boolean;
  assignmentDefaults?: {
    mode?: AssignmentMode;              // F1: the mode a new assignment starts from
    durationMinutes?: number;
    shuffleQuestions?: boolean;
    showScore?: boolean;
    blockCopyPaste?: boolean;
    requireFullscreen?: boolean;
  };
}

interface Class {
  id; name; description?;
  scheduleLabel?: string | null;        // 1 to 120 characters
  room?: string | null;                 // 1 to 60
  studentCount: number;
  selfJoinEnabled: boolean;
  joinCode?: { hint: string; expiresAt: string; maxUses: number | null; usesCount: number } | null; // teacher responses only; the code itself comes from getJoinCode, or from listClasses with withCodes (§6.4)
  averageScore?: AttemptScore | null;   // teacher responses only (T-R4.18)
  createdAt;
}

interface MediaAsset {
  id; kind: 'image' | 'audio';
  url: string;                          // short-lived signed URL
  mimeType: string; bytes: number;
  durationMs?: number;                  // audio only
  originalFilename: string;
}

type QuestionType =
  | 'single_choice' | 'multiple_choice' | 'true_false'
  | 'fill_blank' | 'short_answer'
  | 'tfng' | 'matching' | 'essay';

type QuestionLevel = 'pre_a1' | 'a1' | 'a2' | 'b1' | 'b2' | 'c1' | 'c2';
type QuestionSkill = 'grammar' | 'vocabulary' | 'reading' | 'listening' | 'writing' | 'speaking';

interface AudioPolicy {
  maxPlays: number | null;              // null = unlimited
  allowSeek: boolean;                   // default false for listening
  showTranscriptAfterSubmit: boolean;
  allowPause?: boolean;                 // default true; the server always sends it (§11.1)
}

// What a student receives: the same four fields, all present.
interface StudentAudioPolicy extends Required<AudioPolicy> {}

interface Question {
  id; type: QuestionType;
  level: QuestionLevel | null;
  skill: QuestionSkill | null;
  prompt: string;                       // Markdown, rendered sanitized
  media?: MediaAsset;
  mediaAlt?: string;                    // image only; frozen at publish; read to students by a screen reader
  audio?: AudioPolicy;                  // present iff media.kind === 'audio'
  transcript?: string;                  // admin-authored; student sees it only per policy
  options?: { id; text; isCorrect: boolean }[];
  blanks?: { id; ordinal: number; acceptedAnswers: string[]; caseSensitive: boolean }[];
  points: number;
  explanation?: string;
  sampleAnswer?: string;                // short_answer and essay; ADMIN ONLY, never in a student payload
  selectCount?: number | null;          // multiple_choice: "choose exactly N", 2..7
  maxWords?: number | null;             // short_answer: word limit, 1..100; advice, never truncation
  matchAllowReuse?: boolean | null;     // matching only, where it is required
  matchItems?: { id; ordinal: number; key: string; text: string; correctOptionId: string }[];  // matching; the choices are options
  rubric?: { id; ordinal: number; label: string }[];   // essay; at most six criteria
  tags: string[];
}

interface Section { id; title; instructions?; questionIds: string[] }

interface Test {
  id; title; description?;
  sections: Section[];
  totalPoints: number;                  // server-computed
  status: 'draft' | 'published' | 'archived';
  currentVersion: number;
  nextVersion: number;                  // server-computed: the number the next publish takes (last published + 1), whatever was deleted
  createdAt; updatedAt;
}

interface IntegrityPolicy {
  requireFullscreen: boolean;
  blockCopyPaste: boolean;
  maxFocusLoss: number;                 // -1 = none allowed; 0 = unlimited; stored, not applied under flexible
  onLimitExceeded: 'warn' | 'flag' | 'auto_submit';   // stored, not applied under flexible
}

// F1. strict: the deadline is the earlier of the start plus the time limit and
// the student's close, and the leaving rule acts. flexible: the deadline is the
// student's close, and no absence submits or locks the paper (§10.2).
type AssignmentMode = 'strict' | 'flexible';

// R9. How an assignment counts in the gradebook (§8). The weight is the source
// of truth: a category's share of a term is derived from the weights of the
// term's assignments, never stored. A weight of 0 keeps the column visible and
// out of the Final. Every assignment made before R9 reads test, 10.
interface GradebookSettings {
  category: 'test' | 'homework';
  weight: number;                       // whole number, 0 to 100
}

interface Assignment {
  id; testId; testVersionId; testVersion: number;
  targets: { classIds: string[]; studentIds: string[] };
  window: { opensAt: string; closesAt: string };
  mode: AssignmentMode;                 // omitted on a write: strict on a create, the stored mode on an update
  durationMinutes: number;              // server-enforced under strict; stored, not applied under flexible
  maxAttempts: number;
  shuffleQuestions: boolean; shuffleOptions: boolean;
  review: {
    showScore: boolean; showCorrectAnswers: boolean; showExplanations: boolean;
    release: 'on_submit' | 'after_close';   // when a result is released; on a write, omitted keeps the stored value
    showClassAverage: boolean;              // whether the result may carry classAverage; omitted on a write keeps the stored value
  };
  integrity: IntegrityPolicy;
  studentNote: string | null;           // the teacher's note on the Test intro; plain text, trimmed, at most 500 characters (counted before trimming on a write); null clears
  gradebook: GradebookSettings;         // R9; omitted on a write: test, 10 on a create, the stored values on an update; never locked
  status: 'scheduled' | 'open' | 'closed';
}

type AttemptStatus = 'in_progress' | 'submitted' | 'timed_out' | 'graded' | 'voided';

interface Attempt {
  id; assignmentId; studentId; testVersionId; attemptNo: number;
  status: AttemptStatus;
  startedAt; deadlineAt; submittedAt?; gradedAt?;
  answers: Record<string, Answer>;
  audioPlays: Record<string /*questionId*/, number>;   // server-authoritative (§11.4)
  score?: { earned: number; total: number; pendingManual: number; band?: number };  // band: only when every scored question is a graded essay
  integrity?: { focusLossCount: number; flagged: boolean };
}

type Answer =
  | { type: 'choice'; optionIds: string[] }
  | { type: 'true_false'; value: boolean }
  | { type: 'fill_blank'; values: Record<string, string> }
  | { type: 'text'; value: string }
  | { type: 'matching'; pairs: Record<string /*itemId*/, string /*optionId*/> };
```

An option or a blank keeps its id across saves of its question: a write that sends an id the question holds updates that row, one that omits the id or sends an id the question does not hold creates a new one, and one that leaves a row out deletes it. An id read from a question therefore stays valid until its option or blank is removed.

The engine writes a true/false answer as `choice`, with the id of the option the student chose. `{ type: 'true_false'; value: boolean }` is the legacy form: the server still accepts and grades it (`true` is the first option), but no screen sends it.

**Question types, answers and marking.** Each type, the answer the engine sends and how it is marked when the attempt is submitted:

| Type | What the teacher authors | Answer | Marked |
|---|---|---|---|
| `single_choice` | 2 to 8 options, one correct | `choice`, one id | all or nothing |
| `multiple_choice` | 2 to 8 options, at least one correct | `choice`, the ids picked | all or nothing: every correct option and no other |
| `multiple_choice` with `selectCount` N ("Choose N", 2 to 7, at most the options less one) | exactly N options correct | `choice`; the engine keeps at most N, the (N+1)th pick replacing the oldest | `round(points × correct picks ÷ N, 2)`; more than N distinct picks scores 0 |
| `true_false` | the options `True` and `False`, one correct | `choice`, one id (`true_false` `{value}` is the legacy form) | all or nothing |
| `tfng` | three options in fixed order, `True`, `False`, `Not given`, one correct; never shuffled, labelled in the reader's language by position | `choice`, one id | all or nothing, as a single choice |
| `fill_blank` | gaps, each with accepted answers and a case rule | `fill_blank`, a value per blank | `round(points × blanks matched ÷ blanks, 2)`; a value matches after Unicode NFC, collapsing white space and, unless the blank is case-sensitive, lower-casing |
| `short_answer` | an optional sample answer and an optional `maxWords` (1 to 100) | `text` | by hand, in points |
| `essay` | an optional sample answer and up to six rubric criteria; default 9 points | `text` | by hand, on a band |
| `matching` | 2 to 12 choices (the options, keyed i, ii, iii …, none marked correct) and 2 to 20 items (keyed A, B, C …), each naming its correct choice; with `matchAllowReuse` false a choice answers at most one item | `matching`, `pairs` from item id to option id | `round(points × items matched ÷ items, 2)` |

An unanswered question scores 0. A word limit is advice, never truncation: the engine counts words as it is typed (a whitespace-separated token, a hyphenated word or a number counting once) and flags "too many", the server stores whatever was typed, and the grader sees the over-limit badge and decides.

**The band rule.** An essay is graded on a band from 3 to 9 in half steps. Without criteria the teacher picks the band; with criteria the teacher picks a band for each, and the essay's band is their mean rounded half up to 0.5, `floor(mean × 2 + 0.5) ÷ 2` (6.25 → 6.5, 6.75 → 7.0). The band becomes points as `manual_score = round(band × points ÷ 9, 2)`, so at the default 9 points the points equal the band, and `final_score`, Finish grading and every total stay in points. `AttemptScore.band` is the essays' points-weighted mean band rounded to 0.5, present only when every scored question on the paper is a graded essay. A student sees bands, criteria and correct matches only on the result, behind the review policy (§9, §15), never while taking the test.

**Invariant:** an attempt references `testVersionId`. Editing a published test creates a new version; in-flight attempts keep rendering the version they started with. In the student flow, test content is fetched **only** via `GET /app/attempts/:id`.

**Learn (R10).** A word list and a course belong to one teacher, as a test does.

```ts
type PartOfSpeech = 'noun' | 'verb' | 'adjective' | 'adverb' | 'phrasal_verb';

interface WordList {
  id; name: string; level: QuestionLevel | null; description: string | null;
  wordCount: number; access: ContentAccess; owner: PersonRef; sharedWith: number; createdAt; updatedAt;
}

interface Word {
  id; term: string; partOfSpeech: PartOfSpeech | null; meaning: string | null; example: string | null;
  audioAssetId: string | null; audio: MediaAsset | null;   // null: the browser's voice reads the word
}

type LessonKind = 'reading' | 'video' | 'listening' | 'flashcards' | 'test';

interface CourseUnit {
  id; title: string;
  releaseRule: 'open' | 'after_previous' | 'on_date';
  releaseOn: LocalDate | null;                             // set exactly when on_date
  lessons: CourseLessonRow[];
}

interface CourseLesson {
  id; kind: LessonKind; title: string; status: 'draft' | 'published';
  missing: 'body' | 'media' | 'word_list' | 'test' | null; // what its kind still needs before it can be published
  minutes: number | null; estimatedMinutes: number | null; // what the teacher set, and the estimate
  body: SemanticContent | null;                            // the text of a reading, the notes of a video or a listening
  media: MediaAsset | null; wordList: LessonWordList | null; test: LessonTest | null;
  course: PersonRef; unit: PersonRef; access: ContentAccess; updatedAt;
}
```

What a student reads is typed apart (`Flashcard`, `FlashcardsHome`, `StudentCourse`, `StudentLesson`), so a field added for teachers cannot reach a student.

---

### 7.1 Question content

Every question write and publication uses the same interaction invariants:
nonempty prompt and option text, supported type, choice/key cardinality,
nonempty accepted blank answers, unique blank ordinals matching the prompt,
media/audio consistency and content projection validity. Single-choice and
true/false require exactly one correct option; true/false has exactly two options.
Points must be greater than zero, no greater than 999999.99 and have no more than
two decimal places. Do not silently round source or teacher-entered points.
Publication requires a nonempty exam and an exact total within numeric(8,2).

Teacher question metadata is nullable: level is `pre_a1`, `a1`, `a2`, `b1`,
`b2`, `c1` or `c2`; skill is grammar, vocabulary, reading, listening, writing
or speaking. Bank and shared-group authoring requests cap choice arrays at eight;
existing stored arrays remain readable, copyable, publishable and restorable.
The stored editable contract is separate from the capped request contract.
Import assessment also refuses an included question above the authoring cap;
excluded questions do not prevent commit. Publishing freezes both metadata
fields, including grouped questions, and restoring a version preserves them.
Draft test-list skills are distinct, sorted and omit null values.

Question-bank filtering is OR within level or skill and AND across dimensions.
`tagMatch=any|all` preserves today's any default. Each metadata facet omits only
its own dimension while retaining the other filters and normal owner scope;
tag enumeration omits tag filtering. These reads do not promise a new atomic
cross-query snapshot or measured performance.

`ContentDocument` is an application-owned discriminated union: `legacy_markdown_v1`
retains the exact historical Markdown string; `semantic_v1` contains typed
paragraphs, three heading levels, lists, tables, asset references and inline
text/marks, safe links, line breaks and stable gaps. Its normative structural
schema is in `api/openapi.yaml`; aggregate and cross-node rules are described in
[the content contract](plan/19-content-contract.md) and enforced by both domain
validators. Unknown fields, answer metadata, raw HTML nodes and editor-specific
JSON are refused. Text is not rewritten or Unicode-normalized during validation.

The general content components and value object are what the option and prose
profiles below are cut from. A new profile needs matching persistence, publication,
restoration and delivery before its writes are enabled. The renderer never resolves
an asset ID without an authorized media binding. The question payloads above are the
contract; the options and the prose below add to them.

**Formatted options (W-05a).** Choice options may carry optional `content`
using the `OptionContent` subset: exactly one semantic paragraph of text marks
and line breaks. Existing option text is literal, not Markdown, and stays exact.
`text` is the deterministic plain projection when `content` is present. Preserve
both fields in bank copies, version snapshots, restored drafts, previews,
attempts, results and teacher review. The document cannot contain links, gaps,
assets, source metadata or answer keys; grading remains in normalized columns.
An omitted document on update may retain existing formatting only when the
current option ID and text match. Stale or changed legacy writes fail atomically;
explicit `content: null` removes formatting. Options are plain inputs, as the
deck draws them; `VITE_RICH_OPTION_EDITOR=true` (off in production) adds the
control that formats a plain option. An option that already carries formatting, as
an imported one may, is drawn and edited with it either way.

**Question prose (W-05b).** Since R4 (v0.10.0) a prompt and an
explanation are written in the rich editor by every teacher, in the builder, the
bank's question editor, the group composer and the import review; the opt-in
`VITE_RICH_QUESTION_EDITOR` is gone. Optional `promptContent` and
`explanationContent` support semantic paragraphs, headings, lists and tables with
text marks, breaks and safe links. `QuestionContent`, which a group's instructions
use as it is, excludes assets and gaps; `QuestionPromptContent` adds bound gaps for
fill-blank questions and, since R6, images and the marker that places the question's
own audio; `QuestionExplanationContent` adds images and audio (DG-109). `prompt`/`explanation`
are exact plain projections when their document exists; otherwise they retain
legacy Markdown semantics. Rich fill-blank prompts require a bijection between gap node IDs and blank
`gapId` values. Labels never bind answers. Legacy `{{n}}` prompts retain ordinal
binding; every question type takes a rich explanation.
Snapshots, restoration, bank duplication and all relevant readers preserve these
fields. Active attempts and learner previews never contain explanations; results
release both explanation fields only when `review.showExplanations` permits it.
Legacy writes omitting a rich field must leave its companion string unchanged;
otherwise the update fails atomically. Explicit null clears a document. A
field is written in the form it is stored in: a document in the rich editor, a
Markdown string in the Markdown editor; a field with no text is rich text, and
so is the builder's and the group composer's starter prompt, which opens empty
under the placeholder while its text is still the starter. The
form changes only through "Switch to Markdown" (which keeps text, bold, italic,
strikethrough, headings, lists, tables and links, and drops underline,
superscript and subscript) and "Apply conversion", each after its confirmation.
"Markdown" is unavailable while a fill-in-the-blank prompt holds a gap, because
the gaps bind the accepted answers. Markdown, for the teacher and the student,
reads GitHub's tables and `~~strikethrough~~` and no other GFM syntax.
Conversion from Markdown is explicit, validates the supported subset
and refuses unsupported structures (for example a table's column alignment,
raw HTML, code, images, quotations and links that are not HTTPS) without
changing the original.

Formatted clipboard content follows the same principle: parse locally into the
allowlisted semantic vocabulary, preview the complete resulting field, and apply
only after confirmation. Preserve supported marks, list starts, table spans and
safe links; adapt fonts, colors and spacing to the application's design. Reject
files, active/hidden content, unbound gaps, unsupported styles or incomplete
structure as one paste. The one exception is an image inside copied content
(`img`, `picture`, `svg`, `video`, `canvas`): it is left out without being
loaded, and the preview says how many were left out; a paste holding nothing
else is refused like a file. No fallback to text without the teacher explicitly using
plain-text paste. The converter cannot infer answer keys from visual formatting.
Cancel/stale preview leaves current edits unchanged; one undo reverses insertion.
Field profiles and aggregate budgets apply to the whole resulting document.

### 7.2 The order of a test with groups

In the group-aware delivery version, `shuffleQuestions` shuffles complete
question groups and standalone questions as units within each section. Sections
retain their authored order. Members of a shared passage/listening/cloze group
retain their authored order even when the groups move. With shuffle disabled,
all units retain authored order. These rules were approved by Thuong as D-03.

Snapshot group membership and member order at publication. Persist the delivery
algorithm version with the assigned snapshot/attempt so reload, takeover and
restoration cannot choose a new deal; preserve stable answer IDs. Historical
versions/attempts continue using their existing section-scoped algorithm and
seeds. `test_versions.delivery_version` stores this marker: existing standalone
versions default to `section_v1`; group snapshots published before the marker
existed are classified as `group_v1` without changing their content or identities.
Every publication writes `group_v1`, whose standalone ordering matches `section_v1`.
Rollback refuses to remove the marker while group-aware snapshots exist.
A choice member with semantic references to its option labels declares
`optionOrder: fixed`; assignment with option shuffling is rejected for that member.
Other members use `shuffle`; this never changes the member order inside a group.

### 7.3 Question groups

`QuestionGroup` owns ordered members and materials, optional rich instructions,
and explicit recording bindings. A material's gap targets either a choice member
or the stable `blankGapId` of a rich fill-blank member. Printed labels and mutable
answer-row IDs cannot bind responses. Each material gap has exactly one target;
a response appears only once across that group's material gaps. Gap names are
local to their material or question. Empty groups are valid drafts but cannot
publish; existing sections are not reinterpreted as groups.

What a material's gap prints to a reader (the student's test, the preview, the
result and the teacher's reviews of an attempt): a gap bound to a choice member
prints that question's number. So does a gap bound to a blank when it is the
only gap of the group that its question answers: it stands for the whole
question, which is how the builder's pane draws it (DG-231). Where several gaps
are answered by blanks of one question, each prints its own label, which is what
tells them apart. The grading queue's answer card knows the number of the answer
being marked only, and prints the other gaps' labels.

The complete resolved context is bounded to 200 members, 16 materials, 16 shared
recordings and 4 MiB, with per-document content limits still enforced. Materials
may repeat an audio asset but resolve it to one recording binding in the group;
the same asset cannot also grant a per-question allowance inside that group.
Distinct member recordings can keep their existing per-question policy. Asset
kind, existence, authorization and deletion locks remain required at persistence.

Copying remaps group, question, material, answer, gap and recording identities,
preserving all grading data, labels, order and content. Immutable media IDs are
reused through new protected bindings. The group API is the teacher's alone
(`/teacher/question-groups`, §15); a group is edited in the bank's group editor or,
inside a test, in the builder. Relational ownership uses a nullable section owner for each group
(null means an independent bank group) and explicit ownership/order on its member questions.
Section units distinguish standalone questions from groups. Material gaps and
media references have relational bindings; cross-group response/playback links
are rejected. Owned children cannot be archived separately. Restrictive owner
foreign keys require explicit whole-graph cleanup; existing section deletion
cannot leave questions detached from their context. Internal graph creation and
copy materialization are atomic with their audits. Legacy question operations
hide or refuse owned children; active and archived groups protect referenced
media under the same asset lock used by deletion. Full-group editing checks an
aggregate revision; section groups also check the enclosing test revision. Edits
replace content and member order atomically. Bank archive/restore/delete checks
the same revision; permanent deletion requires archival and keeps audit history.
Removing a section-owned group deletes its complete draft graph and compacts unit
order. Copy materialization checks an observed source revision and creates new
editable identities. Draft/snapshot/delivery readers preserve the complete graph.
The builder inserts bank groups as complete independent copies into an explicitly
chosen section, and can save the current group graph as an independent bank copy.

A question crosses a group's boundary without leaving its test's draft. A standalone
question dragged into a section's group, or moved there from its menu, becomes a
member copy: the group gets a new question with new option and blank ids and shuffled
options, and the section's reference to the bank question is dropped. The bank
question is not touched, because other drafts may still reference it; the builder says
so after the drop. A member dragged out of its group becomes a unit of the section at
the drop position. Normally it keeps its id and becomes an ordinary question of the
bank, owned by the test's owner and so listed, editable and protected by the usual
reference check. A member that is an unedited copy of a bank question that is still in
the bank goes back as that original instead: the copy remembers the question it was
made from, it is removed, and the original takes the drop position, so a round trip
leaves one bank question, not two. A copy edited since stays a new bank question, and
the builder says so; one whose original is deleted, belongs to another teacher or is in
the test already is not restored. A member also moves to another group of the same
test, or to another place in its own, in place and under its own id, and keeps the
memory of its original. A member that a gap of its group's shared
material is bound to does not leave its group until the teacher unbinds it in Shared
content. A group left with no member stays as an empty draft and cannot publish. A
bank group is neither a source nor a destination. One transaction does the move under
the test's revision and the revision of every group it touches, so a stale tab meets
`STALE_WRITE`; it is not optimistic, and the builder goes on from the revisions in the
answer. No published version, deal or attempt is touched. The next publish freezes the
new structure, and a version diff against the draft reads a copy into a group as one
question removed and one added, not as a move.

Draft totals and tag filters include owned members alongside standalone questions.
Listening counts count each question once when it has its own audio or a shared
group recording. Independent bank groups are not part of a test's totals. The
legacy question-only whole-outline writer refuses a draft containing groups with
`GROUP_OUTLINE_REQUIRED` before changing metadata or structure; metadata-only
updates remain supported. The group-aware writer accepts complete mixed units and
moves whole groups transactionally. The builder keeps new section client identities
until server IDs arrive, preserving edits and order during acknowledgement. The
outline distinguishes group and standalone IDs, moves empty groups as units and
keeps continuous learner numbering across member questions. Group and outline
writes share a serialized enclosing-test revision. Only acknowledged own moves
advance the active group's revision baseline; external conflicts remain visible.
Preview and publication flush pending content and outline writes. Group findings
open the owning group editor instead of the standalone question endpoint.

The independent group bank supports search, remembered URL filters, newest-first
updates, inline/menu duplication and bulk archive/restore/permanent deletion.
Copies keep the teacher on the list with a small indicator. The group editor has
one active rich editor, ordered materials/members, explicit gap-target selectors,
authorized image/audio picking and upload, HTTPS links and shared recording policy.
Historical Markdown material remains editable. Material preview preserves undo
history; full desktop/phone preview uses the learner renderer without answer keys,
explanations or transcripts. Archived groups must be restored before editing.

Full-group autosave serializes writes with the observed revision, keeps newer
keystrokes when an earlier write is acknowledged, and flushes before route exit.
Incomplete edits remain locally recoverable. Quota/storage errors are visible;
only a server acknowledgement marks the matching revision saved. Recovery from a
stale revision never overwrites current data: the teacher can edit the recovered
content and save a fully remapped independent bank copy.

Publication freezes the entire group into version-owned rows, including ordered
units, member order, materials, stable gap targets and explicit recording policy.
Frozen context points only to frozen question/blank identities and immutable media;
editing or deleting a source group cannot alter it. The app role cannot update
these new snapshot graph rows. Deleting an unreferenced version removes its owned
graph together. Restoring a version replaces the current owned draft graph with
fresh editable copies and remaps both ends of material/blank gap links. Duplicating
a draft preserves mixed unit order and independently copies every group; standalone
bank references retain their existing duplication semantics. Permanent test deletion
removes its owned draft groups after the assigned-version reference checks pass.
Published previews resolve the selected default when no version is specified,
read one coherent frozen version, and expose ordered sections/groups plus safe
material bindings. Their projection never selects answer keys or transcripts;
media URLs come only from relational bindings on that version. Group material
appears before its first member, and material gaps link to the corresponding
question. Teacher playback consumes no student allowance. The builder's preview,
Test detail and the import's "Preview and create" draw the take-test engine in a
frame, Computer or a 390px phone, laid out by the frame's width rather than the
window's (T-D4.16, DG-188): the paper can be answered, and what is chosen is kept
only while the preview is open; nothing is saved, recorded for integrity or
counted as a play, no time is shown, because a time limit is the assignment's,
and Finish says that students submit there. The question group's preview dialog
keeps the read-only paper. Assignment detail › Questions draws no paper and no
test card: as the deck draws it, the tab is the item analysis and its AI insights
alone. Settings › Test & timing names the test, as a link to it once its versions
are read, with the pinned version's facts and the sentence that students get that
version, or took it once the assignment is closed (D-055).
Existing version questions and historical attempts are unchanged.

Archived tests must be restored before creating a draft from a version or changing
their default version. Both flat and grouped tests return `TEST_ARCHIVED` without
rewriting content. An unused, non-current version may still be deleted while its
parent is archived; existing reference checks continue protecting assigned history.

Start, resume and read-attempt responses include the same safe frozen group
projection. Membership comes from the attempt's version, regardless of the test's
current default. The tests module owns the reader, invoked through an application
port after attempt authorization. Shared media is reachable only through protected
relational bindings on a version the learner has an attempt on; assignment
targeting alone grants no media access. A missing context reader fails explicitly
instead of serving grouped questions without their materials. Learner material
is drawn by the renderer the teacher's preview shares: in a passage pane beside
the question from 768px, and below 768px in a drawer from the left that lies
over the question and opens from a handle at the screen's edge or by a swipe
(§9). A shared recording's card is drawn at its audio node in the stimulus pane,
in reading order, the drawer below 768px; with several recordings each card is
headed by its node's label, and a recording no node names is drawn after the
materials. The pane stays
mounted while the student moves between the group's questions and across 768px,
so a recording plays on behind a closed drawer. Stable gap targets navigate to the
question or blank input without losing pending answers. Group players stay mounted
across child navigation.

Learner results retain the frozen material when filtering questions and expose
only transcripts released by each recording's `showTranscriptAfterSubmit` flag.
The score, answer-key and explanation flags do not override that release policy.
Teacher paper review includes the complete shared transcript and that attempt's
recording counts. Grading by question includes only the selected question's
group, without an aggregate playback count across students. Material links focus
the matching question where navigation is available. Review playback is unlimited
and does not append attempt playback events or change recorded counts. Legacy
flat results/reviews keep their existing payload and require no group reader.

### 7.4 Reviewing words (R10)

- **The schedule is an SM-2 variant, worked out by the server.** A new word, or one whose last grade was Again: Again comes back in 1 minute, Hard in 1 day, Good in 3, Easy in 7. After that, with interval I and ease E: Hard `max(1, round(I × 1.2))`, Good `max(3, round(I × E))`, Easy `max(7, round(I × E × 1.3))`, at most 365 days. E starts at 2.5, stays from 1.3 to 3.0 and moves by −0.20, −0.15, 0 and +0.15. A grade button shows the interval it will give.
- **A word is known** when its interval is at least 7 days and its last grade was not Again. Every "known" and "mastered" figure uses this rule.
- **How a word is going** has one of four names, over the students of the reader's classes that have the list, tested in this order: *not started*, nobody has graded it; *mastered*, 70 % or more know it; *hard*, at least three have graded it and half or more of their last grades are Again or Hard; *learning*, the rest.
- **New words** come in list order, up to the class's daily number (5, 10, 15 or 20). A student of two classes with one list gets the larger number, not the sum. Words that are due have no limit, and a flashcards lesson offers its whole list.
- **A day counts** once the student grades a word in it, in their own time zone. The days in a row end today or yesterday.

### 7.5 Courses and lessons (R10)

- **A unit is open** when its rule holds (open now; every published lesson of the unit before is done; its date has come), the course has started for the student's class and, at one unit a week, when its week has come. Inside an open unit a lesson opens once the one before it is done. Nothing is stored and no timer runs: the server works it out at each read, in the student's time zone.
- **What has opened stays open.** A lesson published late locks nothing a student had reached, and a start day moved later closes no unit.
- **The earliest class decides** for a student whose classes share a course. Archived classes are left out.
- **Done** is pressed for a reading, a video and a listening lesson, reached for flashcards when every word of the list has been graded once, and read from the attempts for a test: handed in.
- **A test lesson is an ordinary assignment**, one per teacher who gives the course, made from that teacher's defaults and open for 365 days at a time, extended while a class has the course. Its window does not hold the order: the lesson gate does. `startOrResumeAttempt` answers `409 LESSON_LOCKED` for a lesson that is not open, and never refuses to resume a live attempt. Such an assignment is in Grading and the Assignments list, and nowhere that describes a class's schedule or its grades.
- **Who needs a look**: *not started*, no lesson done three days after the student could begin; *stuck*, the same lesson for three days or more; *behind the pace*, the class's pace is in a later unit than the student.
- **A course points only at its owner's** word lists and tests. Deleting a list or a file that a lesson uses, or a course a class that is not archived has, is refused.

---

## 8. Screens & routes — teacher (`/teacher/*`)

`TeacherLayout` (R4, `layouts/TeacherLayout.tsx` and `layouts/shell/`): a sidebar, a top bar with the breadcrumb trail, the search, the bell and the theme toggle, and the page. It follows the theme. A route declares `handle: { crumb, width?, sidebar? }`: the whole breadcrumb trail, whose last crumb titles the document; `width: "full"`, the page frame's one exception (the import review); and a collapsed start for the visit (the import review asks for one). Every other route renders in the one page frame of §12.

- **The sidebar** groups the destinations as the deck does (Home, Calendar, Messages; Teaching: Assignments, Grading, Classes, Students, Attendance; Content: Tests, Shared with me, Question bank, Media, Vocabulary and Courses (R10); Insights: Gradebook, Reports, since R9), each shown only to a user with the permission its list operation declares. Messages carries a lime count of unread messages and Shared with me a muted count of what is shared with the caller, both from `GET /teacher/summary` (99+ above 99); Attendance carries a lime count of the sessions before today with no register, read by its own page's operation (T-R11.21), for a holder of `teaching.attendance`; the collapsed sidebar draws no count. From 768px it is in the page's flow, 248px expanded or 60px collapsed (icons, the label as the name, no badge), as the user last chose; the choice is kept in `localStorage` under `quizzivy.sidebar` and the sidebar never collapses by itself. Below 768px it is a 272px drawer over the page that traps focus and closes on every navigation.
- **Layout by content width, not viewport.** `<main>` is the scroller; a page lays itself out by the width of its content area (`useContentWidthAtLeast`, `useContentBand`), so collapsing the sidebar can widen a page into its next layout. The only viewport breakpoint is the shell's 768.
- **One outlet at every width**, so a page keeps its state across 768. A route change returns `<main>` to the top and moves focus to it; a change of a parameter alone does neither. Back and Forward return to the place the page was left at, once its list has its height again (T-R11.17).

| Route | Screen | Key behaviour |
|---|---|---|
| `/teacher` | Dashboard | Figures, submissions over 7, 14 or 30 days, today's sessions, openings and closings, recent activity with the Flagged marker, live taking counts; the teacher home API below. Today's card lists the three newest sessions with no register, each with the button that opens it, and leads to Attendance for the rest (T-R11.21); where the page has one column the card stands above the chart; it draws nothing for a caller without `teaching.attendance`, or when they cannot be read. Below 768px Today comes before the chart. Polls while the user is active. |
| `/teacher/calendar` | Calendar | The week (`?week=2026-W39`, Monday first) of the caller's class sessions and the opens and closes of the tests they reach, as a grid, or an agenda from today where the content is too narrow for one; New session with `teaching.classes.write`; a session opens its popover (R8, below). `workspace.teacher`. |
| `/teacher/tests` | Tests list | Cards: title, status, skills, #questions, total points, updated. Filter by status. Create / duplicate / archive; permanent delete for unreferenced archived tests. A new test opens in the builder, and one left as it was made is deleted when its teacher goes to another page: its first name, no question or section, no setting changed, shared with no one (T-R11.19). |
| `/teacher/tests/:id/edit` | Test builder | Left: outline with drag-to-reorder. A question also drags into a shared-context group, out of one and between two (§7.3): each member row has a grip, the group's header takes a drop while it is tinted, and every move has a menu entry and a keyboard path. Right: the editor of what the outline has open. A question on its own opens the question editor, incl. **question media** (§11.1). A passage, a cloze or a recording (a shared-context group) opens one pane: its heading (kind, section, title, instructions, its count and points, and the first unfinished question), its material in the left half (a recording's card above a text; a word selected in the text becomes a gap and the gap's question), and its questions in the right half as a stack of cards, one open and the rest a line each, numbered as in the test, with a row that adds a question by type or from the question bank. Below 560px of the pane's own width the two halves are tabs. The group's title, instructions and material are edited in the pane; no dialog edits them. A test with no question opens with "Phần 1" and, in the pane, the ways to begin: a question, shared material, the bank, a file or pasted text (T-R11.19); stacked, that pane stands above the outline. Autosave debounced 1.5s. **Publish** validates: `points > 0`; choice questions have ≥1 correct option; `fill_blank` has ≥1 accepted answer per blank; audio questions have a processed asset; no empty sections. Publishing takes an optional change note. |
| `/teacher/tests/:id` | Test detail | Student-eye preview of any version, with its history, the unpublished changes and the diff between versions. Restore a snapshot into a draft, select the default for future assignments, or delete an unused non-default version. |
| `/teacher/imports`, `/teacher/imports/new`, `/teacher/imports/:id`, `…/review`, `…/confirm` | Word import | History; one workspace per import for upload or paste and processing, its Sources pane beside its status pane (DG-207); the review workspace; preview and create (§16, `docs/plan/18-word-import-ux.md`). Shown only while `GET /teacher/imports/capabilities` reports intake enabled. The Sources pane says what leaves Quizzivy when an import is read with AI (§16). |
| `/teacher/question-bank`, `/teacher/question-bank/new`, `/teacher/question-bank/:id` | Question bank and editor | Type, level, skill and tag filters + full-text search. CRUD. Media badge + inline preview. |
| `/teacher/question-bank/sets/:id` | Question set | A set's questions in set order with the bank's filters (R7, DG-90). The owner renames, adds from the bank, removes, shares, makes a copy and deletes; Can edit renames, edits and removes but never adds (O-R7.4); Can use reads and makes a copy. Sets are listed in the bank's filter aside (the Sets group, above Type) and made from its bulk bar ("Add to set", "Share…"). |
| `/teacher/shared-with-me` | Shared with me | The tests, question sets, word lists and courses shared with the caller, newest grant first, under All, Tests, Question sets, Word lists and Courses (R10) with counts, a search on the name and the owner, the owner (marked "Account disabled" when it is), the access pill and the date. Open, Make a copy (for a holder of the kind's write permission) and Remove from my list, which leaves the owner's grant list (R7). |
| `/teacher/messages`, `/teacher/messages/class/:classId`, `/teacher/messages/student/:studentId`, `/teacher/messages/colleagues/:colleagueId` (F2) | Messages | The thread list (All, Classes, Direct and, since F2, Colleagues, with a search that also offers students and colleagues to write to first, and New message) beside one open thread (R7 and F2, below). |
| `/teacher/question-bank/groups`, `/teacher/question-bank/groups/:id` | Group bank/editor | Independent complete-group copies, materials and member editing, shared recording policies, revision-safe autosave and account-scoped local recovery. |
| `/teacher/vocabulary`, `/teacher/vocabulary/:id` | Vocabulary (R10) | `content.questions.write`. The caller's word lists as cards; a list has its words (how each is going, its recording, a bulk move, progress reset and delete) and its classes with their students. Words come one at a time, from pasted text or a CSV or XLSX file with a preview that writes nothing, or from a text through the AI assistant. A class that has the list cannot be ticked again in the assign dialog, so its settings change only where they are edited. Figures about students need `people.students.read`. |
| `/teacher/courses`, `/teacher/courses/:id` | Courses (R10) | `content.tests.write`. The caller's courses as cards under All, Published and Drafts. A course has two tabs. Units: each unit with its release rule and its lessons, each lesson with its kind, its length, a Draft chip and, for a reader of student records, how many students finished it ("33/58"); units and lessons are reordered by dragging or by the keyboard, saved at once and put back with a message when refused. Classes and progress: the classes that have the course with their start day and pace, then one class's students, where each is and why they need a look (`?class=`, `?show=attention`, `?q=`). From a content width of 800 a side column holds the progress. Publish puts out the course and its finished drafts in one press and names what each unfinished lesson lacks; Assign asks for a start day and a pace; "Xem như học viên" shows the published lessons in order. Can use reads, assigns and makes a copy; Can edit also edits, but neither shares nor deletes. |
| `/teacher/courses/:id/lessons/:lessonId` | Lesson editor (R10) | The fields of the lesson's kind: a text, a video or a recording with notes, a word list, or a test. The title is renamed in place. Save sends only what changed; Publish saves and publishes in one request and first asks for what the lesson lacks; "Dừng phát hành" returns it to draft. A video is refused in the browser above 95 MB, and a busy server's `429` can be retried with the same file. Leaving with changes, or during an upload, asks first. "Xem như học viên" shows the lesson as it stands on the screen. Under Can edit the test and the word list are shown and cannot be changed, since a lesson may name only the owner's. |
| `/teacher/media` | Media library | Uploaded audio, images and lessons' videos (§11.6), with a tab per kind: name, duration, size, where used; a video plays in its card. Rename, replace with the same kind, set an audio file's default play limit (§11.1). Delete blocked if referenced by any published version. |
| `/teacher/assignments` | Assignments list | Test, targets, window, status, `submitted/total`, flagged count. A flexible assignment carries a "Linh hoạt" chip (F1). The test of a course's lesson (§7.5) names its course and lesson; in its Settings tab "Đề và thời gian" and "Thời gian mở" are locked with the reason, because the course manages them. |
| `/teacher/assignments/new`, `/teacher/assignments/:id/edit` | Assignment wizard | Test, students, schedule, rules: the mode, duration, attempts, shuffle, review options, integrity policy (§10.3) and the note to students. Starts from the teacher's assignment defaults. The Schedule step asks the mode (F1, "Kiểu làm bài": "Nghiêm ngặt", the default, or "Linh hoạt"). Under flexible it does not ask the time limit, and the Rules step draws "Rời khỏi bài" as one sentence on what is recorded and who is told, with no limit and no "Khi vượt giới hạn"; fullscreen, copy and paste and the seconds an absence needs stay, and the draft keeps and sends the time limit and the leaving rule it holds, unapplied. Since R9 the Schedule step ends with the Gradebook group (DG-93): "Tính là", Bài kiểm tra (the default) or Bài tập, and "Trọng số", 0 to 100 in steps of 5 (default 10), whose hint says that 0 keeps it out of the final grade; the aside's last row is Sổ điểm, "Bài kiểm tra · 10%". When the recordings of the test, each counted once, run longer in total than a strict time limit, a warning says both lengths under the limit, and in the aside on the other steps; it stops nothing (T-V11.8). |
| `/teacher/assignments/:id` | Assignment detail | Stats and the Students, Questions and Settings tabs. The roster is per student: not started / in progress (live remaining, live focus-loss) / submitted / graded; it polls every 15s while the assignment is `open` and the user is active. Extend, per-student overrides, reset, void, duplicate, reopen and close early, each with confirm. The v0.9.x `…/attempts` address opens the Students tab. A flexible assignment (F1) carries the "Linh hoạt" chip beside its title; its Settings tab shows the mode in "Đề và thời gian", locked with that group while the assignment is open and, once any attempt exists, whatever its status. Under flexible, close early says that students mid-test carry on until the planned close, and a student's extension that their deadline moves at once and can pass the close. The Settings tab's Gradebook card (R9) opens the same group in a dialog, saved while the assignment is open or has attempts, since no student's test changes and no student sees a weight. The Window dialog says how many students who have not handed in will be told of the new dates (T-V11.14). The "Đề và thời gian" dialog warns, as the wizard does, when the recordings outlast the limit. |
| `/teacher/attempts/:id` | Review & grading | Per question; auto-graded shown; a written answer is graded on the queue's card (below): the sample answer, the score, the comment. Audio questions show plays used vs allowed. **Integrity tab** (§10.4). "Finish grading" → `graded`. **Answers that arrived late** (T-V11.2) stand in a card above the paper, with what the server recorded (the last sign of the paper before its time ran out, the deadline, when they arrived, whether the student could already read something of the result by then) apart from what the student's device says and nothing checks (when they were typed), and under each question beside the answer that counts. Whoever may grade accepts them together, after a dialog that names the questions; the card then says who accepted them and when, and the answer each replaced can still be read. |
| `/teacher/grading` | Grading queue | Unmarked manual answers across the caller's assignments, by student or by question (below). `teaching.grading`. |
| `/teacher/gradebook` | Gradebook | One class's weighted grades for a term, with the term menu and Export (R9, below). `teaching.grading`. |
| `/teacher/reports` | Reports | Four KPIs, the weekly average, skills and the students to check in with, over one class or all of them and a range (R9, below). `people.students.read`. |
| `/teacher/students` | Students | Table with search, class and account (Google or password) filters; create into one's own classes; edit; reset one password or up to 40 (§5.4). For a holder of `teaching.grading`, a row's "View results" opens the Gradebook of the student's first class on the page that holds their row, tinted (`?student=`, R9); a student in no class has no such item. |
| `/teacher/attendance` | Attendance | Today's started sessions, the past sessions with no register and the last seven days' saved ones, across the caller's classes; a row opens the class's Attendance tab on that session (R8, below). `teaching.attendance`. |
| `/teacher/classes`, `/teacher/classes/:id` | Classes | Cards with their codes; CRUD, schedule and room, members, **join-code card** (§6.4). Overview leads to the class's work (T-R11.22): its next session in the Calendar ("Chưa có lịch" when none is ahead in twelve weeks), its gradebook, its announcements and its report, each shown to a caller who may open it. Class detail has the tabs Overview and Attendance (`?tab=attendance&session=`), the second with a count of the class's sessions not marked (R8). A card's schedule line is derived from the class's weekly sessions (R8): "T2 · T4, 18:00; T7, 09:00 · Phòng 2", else the label, else "Chưa có lịch học". While the class has slots, Edit class (the card's menu and the class's own card) shows Schedule read-only with "Đổi trong Lịch", which opens the Calendar at the week of its next session, and sends no label; Room is prefilled from `ownRoom`, never the derived room. |
| `/teacher/settings/:section?` | Settings | Profile, Sign-in & security (password, Google, signed-in devices), Notifications, Assignment defaults (the mode among them since F1), Appearance, AI assistant (`ai.use`) and the API reference for its holders. Notifications is a grid, Update by In app and Email (R7): A student submits, An attempt is flagged, New message, An assignment is about to close and Weekly summary, each with a switch per channel; by default a teacher gets email for a flag, a new message, work with colleagues and the weekly summary. Work with colleagues ("Làm việc với đồng nghiệp", T-V11.5) is a share, a collaborator's publish, content or a class given to the reader, and a change somebody else made to the sessions of the reader's class. |

**Sharing and access modes** (R7, D4; DG-90). The share dialog opens from a test's card ("Share", or "Shared · {n}") and its detail header, from a question set's page and from the bank's "Share…", for the content's owner holding `content.share` (the API also lets `scope.all` share). It searches colleagues whose role opens the teacher workspace, by name or email without accents (never the caller, a student or an anonymised account; a disabled colleague is marked), lists People with access with a level select each and Stop sharing, and shares with Can use or Can edit, with "Send a notification" and an optional message of at most 500 characters. A recipient skipped as already sharing, not a teacher, disabled or the owner is named in the toast. Every screen of shared content reads the caller's `access`:

- **Can use**: the builder opens read-only (an outline with no grips, menus or add buttons, each question as the bank's read view, a group's material and its listening settings in words), with Preview, Make a copy and Assign; test detail has no publish band and no version actions; the question editor is a read view with Make a copy. The wizard's test step lists shared tests with "Được chia sẻ bởi {name}".
- **Can edit**: the builder and the question editor work as for the owner, under a band that says so. Publish needs `content.tests.publish`; versions keep Restore as draft and Make default, not Delete. A new question, a duplicate or one added from the caller's own bank lands in the owner's bank (`forTestId`, `copyQuestionsForTest`). Editing a bank question goes through `editTestQuestion`: when the owner uses it elsewhere the edit becomes a copy for this test, the outline swaps to the copy and a toast says so. No AI entry point is drawn for a recipient (an Admin on another teacher's test keeps it).
- **Both**: an owner line (initials, name and the pill) under the title. A save refused with `STALE_WRITE` names who saved first and when, with Reload; the owner gets this too. When sharing stops while the builder is open, the next save's 404 replaces the builder with a notice and no further write is sent.

Make a copy (a test, a set, or one question of a set) makes the caller's own independent copy of the current draft and opens it.

**Messages** (R7, D17; DG-91). The page (tabs All, Classes and Direct) lists the class channels of every class in the caller's scope that is not archived, posted in or not, and the caller's direct threads, newest first, each with its unread count and a one-line preview; a former student's row reads "Học viên cũ". An open thread polls every 10 seconds while the user is active and stops after ten idle minutes; a message is marked read once the newest has been in view for a second. Sending is optimistic under a client id, and a refused send keeps the message with Retry. A direct thread opens from Students (the row menu's Send message, and Message in the bulk bar), from class detail's member menu, from the list's search and from New message, for a student whose row carries `canMessage`: since F2 every enabled student, in one of the caller's classes, another teacher's or none, for every staff member alike. A thread that exists stays open after the student leaves the class; the composer is replaced only when the other account is disabled or no longer a student. A staff member's direct thread also shows the student's flagged attempts on assignments the reader sees, from a day before the thread began, as cards that never count as unread. A class channel takes announcements from a holder of `teaching.classes.write` on a class that is not archived, shows "Seen by {n} of {m}" (a count, no names), and in it Enter makes a new line and only the button posts. Staff attach one file per message (PDF, Word, PNG, JPEG, MP3 or M4A, at most 20 MiB) through the Attach dialog; the file waits in the composer as a chip, and Download opens a five-minute link. A sent file is shown by its kind (DG-234): a picture as its server-made preview in the bubble, at most 280 × 320 (232 × 280 on a phone), its box reserved from `preview`'s size before it loads, one bubble per picture; a PDF as its first page above its name and size; an audio file as the inline player of §11.3; a Word file, or a picture with no preview, as the chip. A bubble that holds a file is as wide as the file. Pressing a picture opens the viewer, near-black in both themes: fit to the screen, zoom by the buttons, the wheel, a pinch or a double press, pan while zoomed, the previous and next picture of the thread by the arrows and the arrow keys, Download, and Esc or a press outside closes it and returns focus to the picture. Pressing a PDF opens it in the in-app viewer, page by page, with Download. A preview that does not load shows a box with Download. Thread details open as a popover, a sheet on a phone. Admin › Data & privacy states, in a read-only row, that messages are kept and that anonymising an account deletes its direct messages.

**New message and Colleagues** (F2, DG-233; the approved proposal `F2 Messaging.dc.html`). New message ("Tin nhắn mới"), before New announcement in the page head and open to everyone who opens Messages, opens a picker (a dialog, 520 wide) with Students and Colleagues ("Học viên | Đồng nghiệp"), a search by name, and for students a filter: all students, "Học viên lớp của tôi", one of the caller's classes, or "Chưa vào lớp nào". Rows come a page at a time as the list scrolls (`listMessageRecipients`); a student row shows the photo or initials, the name and every current class, the caller's first, or "Chưa vào lớp nào", a colleague row the role, and a row with a thread carries "Đã có cuộc trò chuyện". The search field drives the list (↑/↓, Enter, Esc); choosing a row opens that thread, or the empty one, with the composer focused. A student's sub-line reads "Học viên cũ" for a former student, else the caller's classes, else the student's other current classes by name (`otherClassNames`), else "Chưa vào lớp nào"; Details for a student the caller does not teach lists their classes as text and says "Không học lớp nào của bạn.", and links nothing out of the caller's scope. The Colleagues tab ("Đồng nghiệp") lists the caller's threads with other staff members, each with its unread count, and All merges them with the channels and student threads by their last message; the list's search also offers colleagues with no thread ("Đồng nghiệp chưa nhắn tin"). A colleague thread (`/teacher/messages/colleagues/:colleagueId`) polls, pages, sends, retries and attaches as a student's thread does, with the colleague's role under the name, no attempt cards and no "Seen by"; either side attaches a file. Its composer follows `canPost`, so a colleague who is disabled or no longer opens the workspace gets R7's sentence in its place and the thread stays readable. Details shows the name, the role and "Tệp đã chia sẻ", the files of the messages loaded, as text. A colleague's message counts in the sidebar and the bell, and its bell item opens the thread.

**Calendar and sessions** (R8, DG-92; the deck's `r.calendar` and the approved proposals `R8 Week and Class Schedule.dc.html` and `R8 Session Popover.dc.html`). A class meets in weekly series, one-off sessions and per-date changes (§13.3). The Calendar's h1 is the week ("22 – 28 tháng 9"), with previous, Today and next, and "+ Buổi học" (New session) for a holder of `teaching.classes.write`; the legend names Class session, Test closes and Test opens. The grid is a card at most 600px high that scrolls, with a 56px hour gutter, seven day columns under a sticky header, 44px hours from 08:00 to 22:00 that grow to whole hours for any earlier or later event, the weekend on `--sidebar`, today's header tinted and the now-line on today's column, static under reduced motion. The grid needs a window of at least 768px and a content area of at least 600px; elsewhere the week is an agenda from today, grouped by day. A test's open or close links to the assignment; a cancelled session stays, struck through and reading "Đã huỷ". The page reads the week once (`getCalendar`, Monday to the next Monday), again on focus and after a change, and never polls; it has a skeleton, an empty week ("No sessions this week." with New session, DG-83) and a failed read with Retry.

- **New session** asks the class (prefilled room from its `ownRoom`), the date (today), the start (18:00), the length (60, 90 or 120 minutes, 90), the room and "Lặp lại mỗi tuần" (Repeat every week, on), whose hint is "Đến hết {term end}" from the term holding the date, else "Đến khi bạn dừng lặp lại". A repeating session runs to the end of that term, or until the teacher stops it, at most two years.
- **The session popover** (a bottom sheet wherever the week is the agenda) shows the class, the date, the time range, the room, "Mỗi thứ Sáu" or "Không lặp lại", the note and a cancelled or changed badge, then the actions that apply: Take attendance once the session has started, for `teaching.attendance` (it opens the class's Attendance tab on that session); Edit this date; Cancel this date, or Restore; Edit repeating session and Stop repeating for a series; Delete for a one-off with no attendance. Arrow keys, Home and End move through the actions, and Esc closes it and returns focus to the session (DG-36).
- **Edit this date** sends only what changed; on a series date an emptied room gives the series' room back. **Edit repeating session** changes the weekday, start, length and room from a date on, by default the series' next date: earlier sessions stay as they are, the change starts tomorrow when today's session already has attendance, and the toast counts the one-off changes it cleared. **Stop repeating** takes the last date, from yesterday on. Delete answers a session with attendance with "Buổi này đã điểm danh nên chỉ có thể huỷ.", and a series date with the Cancel confirm.
- **Telling the class** (T-V11.4). Every one of these dialogs, New session among them, ends with "Báo cho lớp" (Tell the class), ticked when the dialog opens, which says how many students are told and that the email follows ten minutes later, and with a note of at most 200 characters while it is ticked. Restore asks first, to offer the same. A session that is over both as it was and as it would be shows no box, and neither does a class with no students. What the class gets is in §15.

**Attendance** (R8, DG-92, DG-198; v2's V-15, V-17 and V-18, and the approved proposal `R8 Attendance States.dc.html`). The page's three cards come from `listAttendanceSessions`: "Hôm nay · {date}", the sessions that have started today ("Hôm nay chưa có lớp nào bắt đầu." when none, O-R8.6); "Cần điểm danh", the earlier sessions with no register; and "Gần đây", the last seven days' saved ones. A row shows the time over the day, the class, the room and the students, or the counts once saved, and a chip (Not taken yet, Not taken, Saved). The register is the class's Attendance tab, on `?session=` or, without it, the class's latest session:

- a session picker (its menu lists the class's sessions, with Load more), a chip, a search and "Mark all present" ("Mark the rest present" once some are marked);
- a progress row, "{k} of {n} marked", with a bar in three parts and legend filters that are toggle buttons with counts (DG-17); a selection bar to mark many at once;
- a row per student: the rate, in danger ink under 80%, under "Học kỳ này" or "Toàn bộ" by `rateScope`; a `radiogroup` of Present, Late and Absent, where choosing the marked option clears it; and a note, "Only you and co-teachers see it.", up to 500 characters, enabled once the student has a status;
- the footer "Late counts as present in the attendance rate." The deck's "Students see their own attendance." is not taken: no student operation reads attendance (DG-198);
- a sticky bar while anything changed, with Discard and "Lưu điểm danh". A save with students not marked first asks, saying they stay unmarked and are left out of the rate; leaving the page, the tab or the session with changes asks too. A session that has not started, or was cancelled, is read-only and says which.

The roster is the class's active student members and anyone already marked on that session. A save sends only the marks that changed.

**Terms** (R8, DG-93; the approved proposal `R8 Terms.dc.html`). Admin › System settings › Terms (`/admin/settings/terms`, after Organization) lists the centre's terms, newest first, with Starts, Ends and a Current, Upcoming or Past pill, and adds, edits and deletes them each in its own dialog, outside the settings form's unsaved-changes bar. An overlap shows "Trùng với {name}" under the two dates; deleting asks first, saying the term's attendance rates then cover every session. A term holds the attendance rate's window and the end of a repeating session made inside it, and is read by R9's gradebook.

**Gradebook** (R9, DG-93, DG-83; the deck's `r.gradebook` and the approved proposals `R9 Gradebook Weights.dc.html` and `R9 Gradebook Screen.dc.html`). `/teacher/gradebook?class=&term=&page=&student=` is one class's weighted grades for one term, read from the results (`getGradebook`) and never written through. It reads again on focus and after a weight changes, and never polls.

- **Columns and rows.** A column is a published assignment that targets the class and whose `closesAt` falls in the term, read in the teacher's zone, ordered by close: an assignment given to students by name is no column, and a draft none at all. A row is a current, enabled student member of the class, by name, 25 to a page under the product's Pager. A student removed from the class leaves its gradebook, and their results stay on the assignment detail. An archived class still answers, read-only: it is not among the picker's classes, but opened by its address it is named there, marked and listed last.
- **The counted attempt** is the student's best graded attempt, by `score_earned / score_total`; a voided attempt never counts, and one in progress counts as not handed in. A cell is graded (the percentage, one decimal), Pending ("Chờ chấm": nothing graded yet and a handed-in attempt waiting for grading) or missing ("—": nothing handed in). A graded cell beside a later attempt still waiting keeps its number, and its tooltip adds "1 lượt đang chờ chấm".
- **The Final** is the weighted mean of the row's graded cells, renormalised over their own weights and rounded to one decimal. Missing and pending cells are left out (O-R9.1: a skipped test surfaces on the Reports watch list instead), and so is a graded cell whose weight is 0, which keeps its column visible. The Final is empty when no graded cell weighs above 0. Weights are renormalised per term, so a term's Final never depends on another term's work.
- **The term.** Without `?term=` the page opens the term that holds today, else the latest past term, else every assignment. The term name in the header is a menu button (DG-93) listing the centre's terms, newest first, the current one marked, and "Tất cả học kỳ", which makes every published assignment of the class a column, whatever term holds its close, with the Final renormalised over all of them (`allTerms`). With no term set, every assignment is shown and no menu is drawn.
- **The header** reads "{term} · điểm tổng kết gồm bài kiểm tra {t}%, bài tập {h}%.", each category's share of the shown assignments' total weight, one decimal, both 0 when every weight is 0. Below the header is the class picker (Quizzivy/web#208, the approved proposal `R9 One Class Picker.dc.html`), the same on Reports: one class is its name beside the graduation cap, with nothing to press; two or more are one outline button with the cap, the whole name (wrapping, never cut) and a chevron, up to 480px wide and the full width below 768px. Its list opens under the button with a check on the shown class; from eight classes it starts with "Tìm lớp", which matches names whatever their accents and case and says "Không có lớp nào khớp “{query}”." when nothing does, Esc first emptying the search. Rows are 34px, 44px below 768px. A class opened by its address that the list does not hold (an archived one) is named on the button with "Đã lưu trữ" and listed last under that heading, and leaves the list once another class is picked.
- **Cells and bands.** A cell is a 56×28 chip. Bands are the web's, never the server's: 80% and above in success, under 60% in danger, plain between, so 79.9 is plain and 59.9 low; Pending is in the warning tone and missing is "—" in a dashed ring. Colour is never the only signal: the value and the tooltip carry it ("{score} / {max} · nộp {date}", "Chờ chấm", "Chưa nộp"). The legend has the deck's four entries. A graded or pending cell links to its attempt on the assignment detail. With `teaching.assignments.write` a column's heading opens that assignment's Gradebook dialog (T-R9.6), and the save reads the gradebook again.
- **Export** (secondary, beside the term menu) asks Format (CSV or Excel), Classes ("Lớp này" or "Tất cả lớp") and "Kèm nhận xét của giáo viên" (off), and downloads the term shown, or every term under "Tất cả học kỳ", through the API client with the bearer token, never a URL that carries one; the toast names the file saved, under the server's name (for example "Đã xuất gradebook-ielts-6-5-evening-term-3.csv"), or "gradebook.csv" (`.zip` or `.xlsx` for the others) when the server gives none. A refusal, such as `422 EXPORT_TOO_LARGE`, keeps the dialog open with the server's message. The file's columns are Student, Email, then each assignment as "{title} ({category} · {weight}%)", then Final; with comments each assignment gains a "· comment" column holding the counted attempt's teacher note. A cell is the graded percentage, "Pending" or empty, as on the screen, and the headings follow the caller's language. Every text cell that a spreadsheet would run as a formula (one starting with `=`, `+`, `-`, `@`, a tab or a carriage return) is escaped, in CSV and Excel alike, and an Excel percentage is a number, never text.
- **States** (DG-83): a skeleton table; no class ("Tạo lớp để xem điểm." with Lớp mới); nothing assigned to the class in the term ("Chưa giao bài nào cho lớp này trong {term}." with Giao bài); a failed read with Thử lại.

**Reports** (R9, DG-70, DG-83; the deck's `r.reports` and the approved proposal `R9 Reports and Grades.dc.html`). `/teacher/reports?class=&range=` reads one class, or every class in the caller's scope that is not archived ("Tất cả lớp"), over a range (`getReports`). The class picker, below the title and the Gradebook's own (Quizzivy/web#208), with "Tất cả lớp" as its first choice (left out while searching), and the range menu write the address, and the address drives the read (DG-70); a class the caller cannot report on, or This term while none is running, falls back to every class and the default range. The range is 4, 8 or 12 weeks (8 by default), that many ISO weeks ending with the current one, through today, compared with the same number of whole weeks before; or "Học kỳ này", the term holding today, through today, compared with the whole term before it, offered disabled with "Chưa có học kỳ nào đang diễn ra." while no term holds today. Days and weeks are the teacher's zone. Disabled students leave every figure, and only the classes' current members count. One read fills every card; nothing polls.

- **Four KPIs**, each with its change against the previous period, an arrow only when the change is neither zero nor missing:
  - *Average score*: the mean percentage of the counted attempts (the best graded, per student and assignment) handed in during the range; the change is in points.
  - *Completion rate*: of the (student, assignment) pairs whose effective close, the student's own override included, fell in the range and has passed, the share handed in by that close.
  - *Active students*: the students with an activity day (R5) in the last seven days, over all the classes' active students. It ignores the range, as the deck's hint "Đăng nhập trong tuần này" says, and its change is against the seven days before.
  - *Attendance*: present and late over marked (R8), on the classes' uncancelled sessions in the range, with the number of sessions as the hint; "—" when no attendance was taken.
- **"Điểm trung bình theo tuần"**: one bar per ISO week of the range, named by its Monday, the mean of the counted attempts handed in that week; an empty week has no bar and "—", and the current week's bar is lime.
- **"Theo kỹ năng"**: earned over possible for each skill frozen on the counted attempts' questions (R4's `skill`), in the bank's order; a skill with no answers is left out. A bar is in the warning tone below 65%.
- **"Học viên cần quan tâm"**, the watch list: at most ten students, one reason each, the most urgent first, then the larger value, then the name. The reasons, in order: the average dropped by 10 points or more against the previous period, with at least two counted attempts in each; two or more flagged attempts handed in during the range (D8); two or more assignments whose close fell in the range and passed with nothing handed in; and never signed in. A row shows the student, their first class by name among those reported, the reason as a chip and, for a reader who opens Messages, "Nhắn tin", which opens R7's direct thread. With no one to list it reads "Hiện chưa có ai cần quan tâm."
- **States** (DG-83): every card waits in its own shape; no class ("Tạo lớp để xem báo cáo."); no results in the range ("Chưa có kết quả nào trong khoảng này."); a failed read is one sentence with Thử lại where the cards were, the heading and the menus kept.

The command palette lists Gradebook among its pages and, as the deck's palette does, not Reports, Attendance or Shared with me (O-R9.4, DG-97).

**The AI assistant's surfaces** (D19 to D22; V-06 to V-14 of the v2 deck, `docs/plan/74d-d4-deck-update.md` section G). Every row is built: the first three in T-D4.34, the question editor's in T-D4.35, the grading card in T-D4.36, Assignment detail › Questions in T-D4.37 and the import workspace's in T-D4.39; Settings › AI assistant is T-D4.38's. The operations behind every one are built (§15). A panel is a dialog, so none adds a route.

Every entry point is drawn only while `GET /public/status` says `ai` and the caller holds `ai.use`. For a teacher who is paused, or whose allowance or the centre's pool is used up, it is drawn disabled with the reason, not hidden (§12).

| Where | Entry point | Operation |
|---|---|---|
| Test builder, title bar | "AI check" and "Generate" before Preview; both flush pending edits first, as Preview does | `checkTestWithAi`, `generateAiQuestions` |
| Question bank, header | "Clean up" and "Generate" | `cleanUpQuestionBank`, `generateAiQuestions` |
| Test detail | "Make a variant", disabled without a published version | `makeTestVariant`, then `duplicateTest`, `duplicateQuestion` and `updateQuestion` |
| Question editor, in the bank and in the builder | "Write with AI" on the Explanation, on every type (an essay needs its sample answer, N-04); "Suggest wrong options" on a single or multiple choice question | `writeAiExplanation`, `suggestAiDistractors` |
| A gap's card, in the builder's pane for a passage, a cloze or a recording | "Suggest wrong options" for the gap, typed or chosen; "Add" writes a suggestion on the card's first empty row, which makes a typed gap a choice (DG-231) | `suggestAiGapDistractors`, then `updateQuestionGroup` |
| Grading card | "Suggest a score" on a short answer while "Let AI read student answers" is on; with it off, one line that says so and links to Settings › AI assistant | `suggestAiScore` |
| Assignment detail › Questions | "Explain results with AI", under the same switch (with it off, the same kind of line); "Make a practice set" opens Generate and saves a new draft test "{title} · Practice" | `explainAssignmentResults`, then `createQuestion`, `createTest` and `updateTest` |
| Import workspace, Sources pane | the "Read with AI" card, which mirrors the preference "Read imports with AI" | `createWordImport` with `readWithAi` |

The builder's Generate adds the kept questions where its source belongs: from a passage that a shared-context group holds, to that group, as new members after its existing ones, through the group's own update under its revision ("Add {n} to {group}"); from pasted text, a topic or nothing, to the open question's section as new questions ("Add {n} to {section}"); from a standalone run fitted to a section, to that section, wherever the builder is when they are kept. Either way the first new question opens.

A panel is a session that belongs to its page, not to the drawer: it ends with Done, a primary's write or Start over, and with the page, never with the drawer closing (the deck's prototype resets on every open, and ours does not, because each run spends the teacher's credits). In the builder, "Open question" on a finding closes the drawer and opens the question beside it; the same "AI check" button brings the findings back.

A variant is a new draft test named "{title} · Variant", never a version of the open one. A copied draft names the same bank questions as the test it copies, so each changed question is duplicated and the change is written to the duplicate: the test and its questions are untouched. A copied draft's groups are its own, so a member's change is written to the copy's group, at the same place in the outline and in the group. A member whose group fixes its options' order is not reordered, and one that answers a gap of the group's passage is not reworded. The bank clean-up merges nothing: a near-duplicate offers "Open" for each question and "Keep both", and tag suggestions apply through the bulk tag write (DG-197).

**Settings › AI assistant** (`/teacher/settings/ai`, `ai.use`) holds the month's usage from `getAiUsage` (used of the allowance, what is left, a bar and the five rows generation, grading, explanations, imports and checks, with the date the allowance resets, the first of the next month in `APP_TIMEZONE`: "It resets on 1 November"), the preferences (`UserPreferences.ai`: the language the assistant writes in, tagging what it drafts as "AI draft", letting it read student answers, reading imports with it), and "Ask for more credits" (1,000 to 100,000 and a reason of at most 500 characters) while the centre's rule is to take requests and none is waiting, and the request waiting, with its date, until an Admin decides it (DG-200). With the assistant off the section says "AI is not turned on for this school." (DG-201).

**Admin › AI credits** (`/admin/ai`, T-R5.35, in the Admin console below) is the pool, the requests waiting, the teachers with their month and the rules, on D4's operations (§15); `cmd/maintenance ai-credits` (`docs/setup/operations.md`) still runs the same handlers as System. The rule for a pool that runs out has one value, pause everyone; "Add credits" is the Admin's approval, and the product bills nobody (DG-196).

No student screen mentions the assistant. The Test intro's sentence about cloud processing waits for Thuong's wording (§17).

The teacher home API (`getDashboard`) accepts `range=7d|14d|30d`, defaulting
to `14d`. Only `submissions` depends on this range: one zero-padded calendar day
per entry in the actor's zone, oldest first with today last, counting `submitted`,
`timed_out` and `graded` papers by `submitted_at`. The total is their sum. The
integer mean percentage rounds half up over graded papers with a valid score;
graded papers without scores still count, and the mean is null when none has a
score. The existing nullable score columns and historical rows are unchanged.

`takingNow` counts distinct students and assignments with an `in_progress` paper
whose deadline is strictly in the future. `today` holds up to 40 items of the
actor's calendar day, earliest first: published assignment openings and
effective closings (`kind: opens | closes`), where an early close uses the earlier
of `closed_at` and `closes_at`, and since R8 the sessions of the classes the
actor teaches (`kind: session`, with `sessionId`, the class and the room),
cancelled ones left out, read through the timetable's own query; an assignment
item comes before a session at the same instant. The web's Today draws a
session with its time, the brand bar, the class and the room (the item has no
length); from 15 minutes before its start, the save's grace, it links to the
class's Attendance tab on that session for a holder of `teaching.attendance`.
With nothing today it reads "Hôm nay không có buổi học, bài mở hay bài đóng
nào."
`notSubmitted` counts distinct enabled targets the caller reaches without a
handed-in paper; a former target's submission does not subtract from that roster.
`recentActivity` holds the ten newest events: one state per non-voided attempt
(started while in progress, submitted once handed in), and student-like joins
through a taught class's code. Attempt flags carry through; joins are unflagged.
These new readings contain no score, band or answer.

`getTeacherSummary` supplies live assignments matching the caller's open list,
unmarked manual answers in reachable handed-in papers, and the caller's unread
notifications. The grading count is null and its query is not run without
`teaching.grading`; live assignments is currently always a number. Both home
operations use `.Own()` even for an Admin, while `listAttempts` keeps its wider
scope. The application supplies the new queries' clock and resolves the IANA
calendar zone through `ports.Zones`; T-R4.7 wires the identity effective-zone
query. Only a stored NULL defaults to `Asia/Ho_Chi_Minh`; an invalid stored zone
or ineligible account propagates an error. A nil port retains the default for
existing callers. Frontend date displays react to the caller's accepted display
zone; existing local datetime inputs and their rules preview remain fixed-HCM
until T-R4.43. Legacy readings retain their
SQL clocks. An absent notifications summary port returns 501.

The grading queue requires `teaching.grading` and preserves the existing assignment
and paper scope. It includes saved, unmarked manual answers in submitted or timed-out
papers; a manual score of zero is marked. Student groups use student IDs; question
groups use the assignment and frozen question IDs together. Counts cover the complete
filtered set before the deterministic first200 items, with oldest submissions first
and null times last. Optional assignment and student filters apply to counts and items.
Group labels use current names or the global one-based frozen question number;
assignment titles are current, while question keys, rich content and group context
come from the published version. The aggregate, groups and item prefix share one SQL
statement snapshot; later immutable enrichment does not claim a whole-request
repeatable-read snapshot. Reading or exhausting the queue never finishes grading;
the teacher still invokes Finish explicitly. The rebuilt web queue is T-R4.28.

An answer is graded on one card, in the queue and on the paper's page (T-R11.20). A digit is
the score, and Shift with it the half point above; a key that is not a score of the question does
nothing. Scores have buttons up to 9 points, in halves up to 4 and whole above; past 9 points the
card has the box alone, focused when the answer opens. K and J move to the answer before and after
without saving. Enter saves and opens the next one, and in the comment Ctrl+Enter does. An essay's
band keeps the same rule on its 0 to 9 scale, one criterion after another. The queue saves a chosen
score at once. The paper's page, which also opens graded papers, saves when the teacher goes on, and
asks before a mark that is not saved is left. The AI's score box is the queue's.

When nothing is left to mark (T-D4.21b) the header reads "Không còn câu trả lời nào cần
chấm." and the page checks for papers that are marked but not finished: every submitted and
timed-out paper the caller reaches with nothing waiting for a mark (`listAttempts`,
`pendingGrading=false`, read to the end), under the queue's filters. "Đã chấm xong tất cả" shows
only after that check completes and finds none; while it runs, or after it fails, the page says only
that no answers are left to mark. The papers it finds are listed under "Sẵn sàng hoàn tất", below
the panes, grouped by assignment with the oldest hand-in first, five to a group before "Show
more". A row's Review opens its check, read fresh from `getAttemptForReview`: the score, the
answers given, whether the teacher marked it, it was marked automatically or it was left blank, and
any flag. Finish grading there is enabled only while that read's `pendingManual` is 0, and the paper
is read again before the request; after a Finish the next paper's check opens with focus on its
Finish. While answers wait the list folds to one line and the header links to it. Nothing finishes
on its own, and there is no Finish for a whole assignment.

Teacher list behaviour (approved change request, 2026-09-22):

- Tests, questions, media, classes, students and assignments support explicit multi-selection and confirmed bulk removal. Class rosters support bulk membership removal. Failed items remain selected with an individual explanation; successful items are not retried. Attempt history, grading records and integrity/audit events remain retained.
- Tests and questions expose duplication beside the row menu and inside it. A duplicate leaves the teacher on the list and marks the source and newly created row until navigation.
- List search, filters and pagination survive navigation to a child and back for the signed-in session. Explicit shared URLs take precedence. The question bank shows updated time and orders newest-created questions first.
- The question bank's usage count expands a nested table of currently attached test outlines, fetched on demand, with links to their builders. Frozen published snapshots are excluded from this count and remain unaffected by bank edits.
- Archive tests/classes or disable student accounts before permanent deletion. Assignment deletion requires a draft or closed assignment without attempts. Foreign-key references to assigned work block deletion. Student actor references in retained audit history also block deletion; the existing manual anonymization policy remains separate.
- Published snapshots are never edited in place. Editing an old version copies its frozen content into new bank questions and replaces the editable draft after confirmation. Existing assignments retain their version. Switching the default does not reset the monotonically increasing publication counter. Only unused, non-default versions can be deleted.
- Empty builder groups accept question drops; double-clicking a group title opens rename. Switching questions flushes the current editor and uses the returned saved record. Fresh starter text disappears on focus without scheduling an invalid empty save. Tags suggest recent and matching existing names.
- Assignment duration offers 30, 45 and 60 minutes plus a custom minute input. Attempt count is a number input defaulting to 1. Focus loss offers unlimited, none allowed, or a custom positive count.

**The Admin console** (`/admin/*`, R5). `AdminWorkspace` holds it for the `admin` workspace and `RequirePermission` checks each route's `handle.permission` (§5.4). `AdminLayout` is the teacher console's shell (`ConsoleShell`) with the Admin's destinations: Overview; People: Users, Roles & permissions, Consultation requests; Teaching: Classes; System: AI credits, Audit log, API reference, System settings. Each is shown only to a user who holds what its first read declares (`adminNav.ts`). AI credits carries the count of requests waiting and Consultation requests the count of new ones (`newLeads`, null without `system.leads`), each hidden at zero; the Users badge is the number of people on a temporary password (`GET /admin/summary`'s `mustChangePassword`), read every 60 seconds while the user is there, in the warning tone and hidden at zero. Its top bar has no search, bell or language switch, and a holder of the `teacher` workspace gets a button to the teacher view. The sidebar footer names the user's role (`CurrentUser.role`). Every route renders in the teacher workspace's page frame (§12, DG-205): the full content width up to 1600px, centred beyond it; no Admin route declares a width.

| Route | Screen | Key behaviour |
|---|---|---|
| `/admin` | Overview | `workspace.admin`. `getAdminOverview` (§13.8) as cards fed by one read, each drawing its own skeleton and error, whose Retry reads the whole page again: four KPI tiles (four columns from a content width of 900, else two), the daily-active stacked bars, Needs attention, Recent changes and Storage. A section the caller's keys do not open is left out; with none the page holds the header and Needs attention. Needs attention has a row for the addresses whose newest email of the last seven days failed for good, bounced, or was not sent because an earlier one had; it opens the account, or the recipients in Settings for an address that only gets the consultation requests. A row whose kind the page does not know is left out. |
| `/admin/users` | Users | `people.users.manage`. The table of §5.7 with its tabs, search and status chip in the address (`?tab=&q=&status=&page=&size=`), a search sent only from three characters; row selection across pages with bulk Reset password (a link by default; at most 40 temporary passwords, shown once with Copy all and Print), Disable and, with `scope.all` and `teaching.classes.write`, Add to class. A row opens the user sheet (`?user=<id>`): role (with `people.roles.manage`), facts and the actions `getUser`'s `can` allows, Transfer content for a disabled account that owns something. "Thêm người dùng" adds one account; "Nhập CSV" opens Import users (preview, then the job's progress and, for a sheet, its one download). |
| `/admin/roles` | Roles & permissions | `people.roles.manage`. A card per role, the permission matrix (an ARIA grid with one tab stop) with one unsaved-changes bar; a cell the caller cannot change stays focusable with its reason. New role copies another's permissions; a role is never deleted (DG-52). |
| `/admin/classes` | Classes | `scope.all`. Every teacher's classes from `listAllClasses`, Active and Archived, each with the derived schedule line and room (R8), a search of the class's or teacher's name and `?teacher=disabled`; each code in full with Copy. New class creates a class for a teacher; a row's menu edits it, changes its teacher, rotates its code and archives or restores it, the edits through the teacher workspace's own operations. A user without the console is sent to `/teacher/classes`. |
| `/admin/leads`, `/admin/leads/:id` | Consultation requests | `system.leads`, a hidden key only the Admin holds. What the landing site's form stored (§9.1), newest first: name, phone, what they are interested in, for whom, the best time and when it came; the tabs New, Contacted, Closed and All, a search of the name or the number, and the page, all in the address. A row, or the address the email links to, opens a sheet with the consent (which notice, agreed when), who handled it, the status and a note; Delete asks first and is for a person who asks to be removed. Nobody edits the name or the number. |
| `/admin/ai` | AI credits | `ai.credits.manage`. The month's pool with the server's projection, the requests waiting, the teachers by the share of their allowance used and the rules; a rule saves as it is chosen. `501 AI_OFF` reads as one sentence. |
| `/admin/audit` | Audit log | `system.audit.read`. Ten entries a page, newest first; the six categories with their counts, search and a date range in the address; a row opens its changes or details. Export: 7 days, 30 days or this year, CSV or JSON, optionally narrowed by the category and search (§13.4). |
| `/admin/api` | API reference | `system.api_reference`. The contract's versions and operation count, a card per tag, the base URL, `openapi.json` and the interactive reference opened through the docs session (§5.5). `/teacher/settings/api` redirects here, or to Profile for anyone else. |
| `/admin/settings/:section?` | System settings | `system.settings.write`. Organization, with who receives new consultation requests by email (`leadRecipients`, at most five addresses), Terms (R8, below), Sign-in, Data & privacy and Plan & usage (§5.6). |
| `/admin/exports/:id` | Data export | `system.data_export`. Where the export email lands after sign-in. A queued or running export is read again every five seconds; a ready one shows its size and expiry and offers Download until it has been signed three times (D-024); failed, expired and another user's (404) each say so. In no sidebar destination. |

A path under `/admin/*` that is none of these is a teacher address from before R4 and redirects to `/teacher` (§5.4).

## 9. Screens & routes — student and public

`StudentLayout` is the deck's student shell: a 60px top bar, no sidebar,
safe-area padding, and one route outlet that stays mounted at every width. It
branches at 768px. From 768 the bar holds the destinations beside the logo
(Home, Classes, Learn since R10 and Grades since R9). Below 768 they are a bottom tab bar
(the same four, and Me, which opens Settings), and a
detail screen (the intro, the result, Settings) swaps the logo for a back arrow
and its title and hides the tabs. A destination whose module is off in
`app/modules.ts` is absent; v1.0 ships with every module on. Home's item carries a
badge, the papers still to do that close within seven days (DG-82). Since R7
the bar has a Messages button before the bell, lit while Messages is open, with
the count of unread messages from `GET /me/summary` (`unreadMessages`); the
shell polls the summary while notifications or messages is on. The avatar
button opens the account menu: Settings, the light or dark theme, Sign out.
Each page is one centred column with its own maximum width (§12). The focus
engine has no navigator column and no stored width. `AuthLayout` is the brand frame for sign-in, forgot password, set password, the Google callback, change password and join. The brand panel shows from 900px, except on join and its Joined state, which stay one column at every width. The system pages use `SystemFrame`.

The student's routes are at the root of the student host, and of an origin that serves every page (§5.8); the staff host serves the sign-in pages of this table and none of the rest. `quizzivy.com` is not the app: its pages are §9.1's. Every page names the browser's tab after itself.

| Route | Layout | Key behaviour |
|---|---|---|
| `/join`, `/join/:code` | Auth (one column) | §6.2: inline preview, then Joined. Every failed lookup shows one plain message, with no hint about which classes exist. `/join/:code/confirm` redirects to `/join/:code`. While the centre has joining by code off, it says so in place of the form (§6.2). |
| `/login` | Auth | Password form + "Tiếp tục với Google". One message for an unknown email, a wrong password and a disabled account; a 429 shows the server's message. In a join context the subtitle names the class and a successful sign-in continues the join. The page follows the centre's answer (`GET /public/organization`, §5.6): the password form only while password sign-in is on, the Google button only while Google is on and configured, a line saying no way in is available when neither is, and the class-code link only while joining by code is on. |
| `/auth/google/callback` | Auth | Where Google sends the browser back (§5.3), on each host. It finishes the sign-in, the join or the linking that started it and goes on; a refusal says so with a way back to `/login`. |
| `/forgot-password` | Auth | Static help (§5.4). |
| `/set-password` | Auth | §5.4: the page an emailed link opens. It reads `#token=` from the address, removes it with `history.replaceState` before any request, then asks `checkSetPasswordLink`. Checking is a skeleton; a valid link names the account ("Đặt mật khẩu cho {email}") above a new and a confirm password with the §5.4 rules; an invalid one shows one message, whatever the reason, and a way to the sign-in page; while password sign-in is off it says to sign in with Google. Success enters the session and goes to the account's home. |
| `/` | Student | Home. A greeting for the time of day and one line about what is next. The resume card for the attempt in progress that closes soonest; "Tiếp tục làm bài" resumes it at once. "Hôm nay" (T-R11.21), from `getStudentWeek`: today's classes, a cancelled one struck through, and the tests that close today, which are then not repeated under Coming up; it is absent on a day with neither and when the week cannot be read, a test that has closed since leaves it unless it is still being taken, and the line under the greeting counts both. A flexible attempt's card (F1) says it is in progress and counts minutes only in the last hour before its close. Coming up: every other paper still to do, each row a link to its intro, with a pill (in progress, due today or tomorrow inside 24 hours, open now, opens …). Recent results, newest first: the score if allowed, "being graded" or "submitted", each a link to its result; since R9 the newest three, since Grades lists them all. No filters. Only the intro starts the clock. A student in no class with nothing assigned is offered the Join dialog (§6.2). |
| `/assignments/:id` | Student | Intro: class and title, three facts (time limit, questions, attempts used of allowed), and "Trước khi bắt đầu": **the rules stated plainly**, generated from the stored policy and dates (availability, the timer, fullscreen, copy and paste, leaving, the audio plays per §11.4, what the result shows). "Bắt đầu làm bài" asks "Bắt đầu ngay?" first; "Tiếp tục làm bài" resumes at once. A test not yet open, closed or with no attempts left says so in the button's place. A start the server refuses says why above the button: `409 MAINTENANCE_SCHEDULED`, for a strict start that would run into a maintenance window, or a flexible one while a window is under way (§13.9), with the server's message. When the teacher wrote a note for the students, it is drawn between "Trước khi bắt đầu" and the button: the teacher's initials, "Ghi chú từ {name}" and the text, as plain text with its line breaks; with no note nothing is drawn. The score sentence says "sau khi nộp bài" for a result released on submit and "sau khi bài đóng" for one released after the close. Under a flexible assignment (F1) the time-limit fact reads "Không tính giờ", the timer's rule says the student may stop and come back, on another device too, before the close, and that a paper not handed in is handed in then (§10.2), and the start dialog and the line under the button name the close. |
| `/attempts/:id` | Focus | The engine (below). §10, §11.3. |
| `/attempts/:id/result` | Student | The summary card (the score ring if allowed, the class, the title, one sentence on where grading stands), tiles, then every answer honoring `review.*`, with the transcript if `showTranscriptAfterSubmit`. While answers wait for the teacher the ring shows the score so far and the tiles say what waits. Once every answer is marked, a paper whose essays all carry a band (`score.band`) reads "6.0 · band" on the ring, an arc of the band out of 9, and the sentence names the grader ("Graded by {name}." from `score.gradedBy`, else "Graded by your teacher.") and names the criterion with the highest band when one leads alone. Tiles follow one rule behind `showScore`, the first match winning: a paper made of one essay with a rubric shows a tile per criterion with its band; else two or more parts show a tile per part; else questions naming two or more skills show a tile per skill, counting the questions that name one; else no tiles (topic tiles have no model, DG-85). When the paper's only hand-graded answer has a comment, the comment shows in a callout under the summary, titled with the grader's name when sent, and leaves its answer (DG-84); otherwise comments stay on their answers. A banded essay reads its band in place of its points, with each criterion's band under the answer unless the tiles show them; a matching lists each item with the choice given, and with `showCorrectAnswers` strikes the wrong ones and gives the right choice of each item missed. Home's Recent results show a banded paper's band, "6.0". A line names what the policy hides. A result released after the close is withheld until then: the ring is a lock, no score, mark, answer key, explanation or grader's comment is sent, and the line and the summary say when it is released (`releasesAt`). When the server sends `classAverage`, one muted line under the summary sentence reads "Điểm trung bình của lớp: {n}%." Filters All / Wrong / Waiting: Wrong only when scores are shown, Waiting only when something waits; an empty filter says so and offers all questions. The phone header reads "Kết quả". |
| `/classes` | Student | The classes joined, as cards: name, teacher (with photo), its timetable line (R8: "T2 · T4 · T6, 18:00 · Phòng 2" from its weekly sessions, else its label, then its room; no line when it has none of them), and "Next", the paper that comes next in that class. Beside the teacher, a message button ("Nhắn cho {name}") opens the direct thread with them (R7). A card is not a link, and nothing here leaves a class. Two actions: "Tuần này" (This week, R8) and "Tham gia lớp", which opens the Join dialog (§6.2). |
| `/week` | Student (detail) | This week (R8, DG-81): the student's week from `getStudentWeek`, at most 820px, with "← Lớp" back to Classes (the bar's back arrow below 768). One row per day, the date in a circle filled for today: sessions with the room and length or the date's note, a cancelled one struck through reading "Đã huỷ" and then its note (T-V11.4); due tests tinted amber, opening the intro; "Không có lịch" on an empty day. No week navigation; `?start=` is honoured and an invalid one ignored. A skeleton, "Tuần này không có lịch." for an empty week, and a failed read with Retry. |
| `/grades` | Student | Grades (R9, DG-81, DG-97): every result the student handed in, by class, with the average and a tile per skill, from `getStudentGrades` (below). A root destination, at most 960px. |
| `/learn` | Student | Learn (R10): the courses of the student's classes with what comes next, the word lists with what is known, today's words and the days practised. A part with nothing in it is not drawn. |
| `/learn/courses/:id` | Student (detail) | A course (R10): its units, what a closed one waits for, and its lessons. A closed lesson is text and cannot be pressed. |
| `/learn/lessons/:id` | Student (detail) | A lesson (R10) of any of the five kinds, with "Mark as done" where §7.5 asks for it, and the next lesson. A closed lesson says what comes first and shows none of its content. |
| `/learn/flashcards` | Student (detail) | Flashcards (R10, §7.4): the front, then the back with four grades. Space turns the card, 1 to 4 grade it, Z takes the last grade back, R reads the word. Grades are held until the next one and sent in order. |
| `/messages`, `/messages/class/:classId`, `/messages/teacher/:teacherId` | Student (detail) | Messages (R7, D17): the student's direct threads and the announcement channels of their current classes that are not archived and have a post, newest first, with unread counts. A direct row and the thread's header read "Your teacher · {classes}", "Former teacher" for a teacher whose classes with the student are all left or archived, or "Teacher at the centre" ("Giáo viên của trung tâm", F2) for a staff member who does not teach them and never did, an Admin included, with no role shown. A student writes first only to the teacher of a class they are in now that is not archived, and replies in any thread a staff member started, whoever that is; a thread that exists stays open after the student leaves the class or it is archived. Text only: a student attaches nothing, and Enter sends. A class channel is read-only, with its teacher named; announcements from the teacher show their files as staff see them (§8, DG-234): pictures, PDFs and audio in the bubble, the viewer, Download. The thread polls every 10 seconds while the student is active and stops after ten idle minutes. The back arrow goes home. |
| `/settings/:section?` | Student | Profile (default: name, email read-only, language), Sign-in (password, Google), Notifications and Appearance (theme, "Chữ lớn hơn khi làm bài"), under a segmented switcher. Notifications has one switch per update: New tests and changes, Test due soon, Result ready, Class sessions, Messages from teachers and the practice reminder. Each covers the app and email (DG-82), but for Class sessions, which stops the email alone, and the practice reminder, which has none. One sentence under the card says that each update that is on also reaches the student by email at their address, except the practice reminder and a new course, and that at most three such emails come in a day, the rest in one the next morning (T-V11.14). Every section stays mounted, so a form survives a change of section or of width. The old slugs redirect: `security` to `sign-in`, `preferences` and any unknown slug to Profile. |

**The student's week and the timetable line** (R8, DG-81, DG-83). The API serves both: `getStudentWeek` (`GET /app/week?start=`) is the student's ISO week, Monday to Sunday in their zone, seven days each with its items in time order. A session item is a class the student is a member of now, archived classes left out, with its start, length, room, the date's note and whether it is cancelled (a cancelled session stays, flagged); a due item is an assignment that closes in the week for that student, from their open and upcoming lists (a missed, closed one is not listed), with its close, whether an attempt is under way and its time limit, null under flexible. The week carries no count, member, attendance or other student. `MyClass` gains the class's derived `schedule` and `room` (§15): slots, label and room, with no date, note or count. The page is `/week` (above): DG-81's `/app/week` predates the two hosts, and the student's pages sit at the student host's root, while the operation keeps the API's `/app/*` prefix. A card's line and the page's labels are formatted by `lib/i18n/schedule.ts` ("T2 · T4 · T6, 18:00" / "Mon · Wed · Fri, 18:00").

**Grades and the review policy** (R9, DG-81, DG-83, DG-97; the deck's `grades` and the approved proposal `R9 Reports and Grades.dc.html`). `/grades?class=` is "Điểm số" over "Mọi kết quả, theo từng lớp.", read from `getStudentGrades` (`GET /app/grades`), again on focus and never on a timer. From two classes with results it has tabs, "Tất cả lớp" and each of them, scrolling sideways on a phone; a class the student is no longer in falls back to all of them. Then the tiles: the average, then one tile per skill with a shown score, in the bank's order, four across and two below 760px, and none when no score shows. Skills are shown separately here as on Reports, never the deck's combined "Grammar & vocab" tile (O-R9.3, DG-97). Then one row per assignment handed in, newest first, each a link to its result page: the title over "{class} · {day}", then the score ("8 / 10", or R6's band) over a bar at its percentage, "Chờ chấm" (warning, hourglass) while an answer waits for the teacher, or "Đã nộp" when the score is not shown; neither has a bar. "Xem thêm" loads the next 20. States (DG-83): a skeleton in the page's shapes; "Chưa có kết quả nào. Kết quả sẽ hiện ở đây sau khi bạn nộp bài."; a failed read with Thử lại.

**Grades never carries a score the review policy withholds.** An item shows its score (`display: score`) only when the student's result page would show it now: the assignment shows scores (`review_show_score`), and one released after the close (`review_release = after_close`) only once the student's own close has passed. It then holds the best graded attempt. Otherwise it holds the latest handed-in attempt, never the best graded one, so the attempt chosen cannot reveal which scored higher; `display` is `pending` while a manual answer waits and `submitted` after, and `score`, `max`, `percent` and `band` are absent from the JSON, not null. The average and the skills are computed over the items that show a score only, so a withheld score cannot be found by subtraction. Voided attempts never count. The operation takes no student id and reads the caller's own results; a `classId` the student is not a member of answers 404, as an unknown class does. Its types are its own (`StudentGrades`, `StudentGradeItem`), shared with nothing the teacher reads, so a field added for teachers cannot reach a student.

Shared:

- `/change-password` (§5.4).
- `/403`, and the 404 page for any unknown route.
- Something removed (T-R11.18). A page that opens one thing by its address answers a 404, or an id that could not be one, with a card inside the app, the bar and the tabs in place: it is not there, or not the reader's to see, with the way back to its list and no retry.
- A page whose code did not load (T-R11.16). The card that says Quizzivy was updated shows only when `/version.json` names another build. Otherwise the page says that it could not be loaded, inside the app, with "Thử lại", and opens by itself when the connection is back.
- The unexpected-error page, with a copyable error ID (the server's `requestId` when there is one).
- The maintenance page.

"Home" on these pages is the caller's console, or `/login` when signed out. The system pages (403, the 404 page, the unexpected-error page and the maintenance page) ship in the entry chunk, so they render when a lazy chunk cannot load; `/change-password` is a lazy route.

**Boot splash.** The app starts behind the deck's splash. Before the bundle runs, `index.html` paints the mark, the track with the first step's 12% fill and the version line; the step label stays empty until the bundle writes it.

- It shows three steps, and the bar moves only when a step is done, with no minimum duration:
  1. "Đang kiểm tra phiên đăng nhập…" — refresh and `/auth/me`.
  2. "Đang tải lớp học của bạn…" — the first route's code.
  3. "Sắp xong rồi…" — the hand-over.
- **Slow:** eight seconds without a step shows "Tải lâu hơn bình thường" and "Tải lại".
- **Offline:** a session restore that got no HTTP response shows "Mất kết nối" and retries after a ten-second countdown, or as soon as the browser is back online.

**Overlays** stand over a mounted page, which becomes inert; focus moves into the overlay. They follow the theme over every console.

- **Maintenance** closes when `GET /public/status` reports no window under way. It checks on "Kiểm tra lại", and every minute while the user is active. Closing refetches everything.
- **Sign in again** (§5.2).
- **A newer build.** `/version.json` is checked when the tab becomes visible and every ten minutes while the user is active. A different build shows "Quizzivy vừa được cập nhật" at the next navigation, never on the engine's route. A route whose code cannot load shows it at once.
- **Precedence:** maintenance, then sign in again, then a newer build.

---

**The engine** shows one question at a time, except that a run of a cloze's gaps
is one screen ("A cloze" below).

- **Header.** The × ("Thoát khỏi bài làm"; "Tạm nghỉ" under a flexible
  assignment), from 768 the title over the save
  line, the timer, and "Nộp bài". The × asks first, except on a locked paper,
  which it leaves at once and without saving. Leaving saves what is
  unsaved and goes to `/`; a save that fails keeps the student on the paper.
  Below 768 the header has no save line. A strip under it carries one only when
  a save has failed or the device is offline with an answer unsaved, never for
  a save on its way, and carries the strike count where a strict assignment
  sets a limit, or under a flexible one (F1) the line that the teacher has been
  told, once an absence has been counted (§10.2). A locked paper (taken over, out of time, ended) says why in a
  bar under the header at every width. Once the server has said the time is
  up, the timer and the Submit dialog's time left read 00:00. A deadline lock
  rearms automatic submission at the device's recorded deadline, whichever
  request was refused and even after a second refusal. Submission can still
  fail and retry. A deadline refusal never replaces a closed or superseded lock.
- **A flexible paper** (F1). Its deadline is the student's close, which can be
  days away. Until the last hour the timer's pill shows when the paper closes,
  with a calendar icon and no seconds ("Đóng 22:00, 26/09", "Đóng 22:00 hôm
  nay" on the day; below 768 without the word), and nothing in it ticks; from
  the last hour it is the countdown, in the danger tones under five minutes as
  under strict, and the paper is submitted as `timer_expired` at the close. A
  close further away than a day is waited for a day at a time. The Submit
  dialog names the close in place of the time left. The × is a break: it asks
  "Tạm nghỉ?", says the answers are saved and the paper can be carried on, on
  another device too, before the close, and offers "Tạm nghỉ"; once the answers
  are saved it records `paper_left` (§10.1) and goes to `/`. The student comes
  back by "Tiếp tục làm bài" on Home or the intro, as after any leaving; a
  return in the same tab records `paper_returned` (§10.1). There
  is no paused state: the attempt stays `in_progress` until it is handed in or
  its deadline passes. Under strict the × records nothing of its own.
- **Section head.** Above every question the question column states its
  section's title over its instructions, so a part's instructions are read on
  each of its questions, not only on the first. A paper of one section with no
  instructions has no head, nor has a section with neither a title nor
  instructions. A group's own instructions stay in the stimulus pane, under its
  heading.
- **Panes.** A question whose group has shared content (a material or a
  recording) shows the stimulus pane beside the question pane from 768, each
  scrolling by itself. The question pane is then on the sidebar's surface with
  its column at most 600px wide; alone, or on a phone, it is on the page's
  background at most 720px wide. The stimulus pane leads with the group's title
  as a kicker over the heading of its first material with something to read; a
  material that is only a recording has no heading, and a shared recording's
  card stands at its audio node (§11.3). Below 768 the
  question fills the screen and the shared content is a drawer from the left
  over it, 88% of the width and at most 420px, above a darkened backdrop. A
  handle at the left edge ("Mở ngữ liệu", or "Mở bài nghe" for a recording,
  with a dot while the group's recording plays) or a swipe to the right opens
  it; a swipe back, Esc, the backdrop or its close button closes it and returns
  focus to the handle. Until the student has opened a group's drawer once in
  the attempt, the handle nudges (not under reduced motion) and a tip beside it
  says what is there. A closed drawer stays mounted and inert, so the place in
  the passage and a playing recording survive. Every move to another question
  closes it, and so does a gap tapped inside it, which lands on its question or
  blank; while it is open the keys that answer or flag do nothing. Crossing 768
  with it open shows both panes, with nothing remounted.
- **Navigation.** Under the question pane: Previous, a middle, and Next, which
  is "Hoàn tất" on the last screen. The sections rail ("Các phần"), a 236px
  column before the panes, shows when the engine is at least 900px wide on a
  question with no shared content and at least 1180px wide on one with it, and
  never below 768, so from 900 to 1179px it comes and goes between questions.
  It holds one block per section, the section's title beside "n / m" answered
  over a five-column grid of squares, and the legend at its foot. While it
  shows, the footer's middle is the key hint ("← → để chuyển câu · A–D để chọn
  đáp án"; "để chuyển · A–D để chọn" beside shared content; "để chuyển câu" on
  a question with no options). Otherwise, at every width, the middle is the
  grid button, "Câu 4 · đã làm 3 trên 8" ("4 · 3/8" beside shared content from
  768 and below 420px), which opens the question sheet: a bottom sheet below
  768 and a 560px card from 768, with the same blocks in six columns and the
  legend; its name and the answered total are for a screen reader only. It opens on
  the open question's square, keeps focus inside, closes on Esc, the backdrop
  or a square, and closes when the engine grows past the rail's threshold.
  A square is answered (filled), partly answered (a fill-in with some of its
  blanks typed, which still counts as unanswered) or empty; the open question's
  square is ringed in lime and a flag is an amber dot. There is no strip of
  numbered squares.
- **A cloze.** Two or more consecutive single-choice members of a group, each
  bound by a gap of one material and none with an image or audio of its own, are
  one screen: "Câu 23–27 trên 34 · Điền từ vào đoạn văn · 5 chỗ trống". It
  prints their shared plain prompt once (or each member's own prompt in the gap
  card), a chip per gap, and the open gap's card with its options and its worth;
  a choice opens the next gap with no answer, going round. Previous, Next and
  the arrows step over the whole run. Every gap stays a question with its own
  number, square, flag, points and result row: the squares are tied within a
  row ("Cùng màn hình" in the legend) and all ringed while the run is open. A
  member with media, or a gap left alone, is a question of its own whose line
  says "Điền từ vào đoạn văn · 1 trong 5 chỗ trống".
- **Submitting.** "Nộp bài" in the header and "Hoàn tất" open the Submit
  dialog, the only way a student hands a paper in: answered, flagged, time left, and a
  "Đến câu" chip for each unanswered question. There is no review page.
  Submitting saves what is unsaved first. A submission that fails says so in
  the dialog, which stays open. The submitted screen offers Home and the
  submitted paper.
- **An unknown type.** A question of a type the page has no renderer for shows
  a block that names it and offers a reload, and takes no answer.
- **Local drafts.** Student answers awaiting server confirmation are cached
  locally per student, attempt and session until saved or closed. They may be
  restored before the server deadline after a reload. A draft a closed tab left
  behind is sent under the session that wrote it before the student is given a
  new session by "Tiếp tục làm bài" on Home or the intro. The server saves it
  if that session is still the attempt's. If it is refused with one of the
  attempt's own codes for a paper whose time is up (`DEADLINE_PASSED`,
  `ATTEMPT_CLOSED`), its answers are handed over as late (below). If it is
  refused as superseded (`SESSION_SUPERSEDED`) or as a body that can never be
  accepted (`VALIDATION_FAILED`), it is dropped: a superseded session must not
  overwrite a newer session's answers. The student is told which answers a
  superseded draft held (below). On any other failure the draft is kept
  and the attempt is not resumed.
- **A computer that students share** (Quizzivy/web#313). A sign-out removes that
  student's own unsent answers and unconfirmed plays from the browser, and the
  sessions the tab holds. What another student left stays until that student is
  back, and no one else's page reads it. It does not stay for ever: when somebody
  else signs in or out in that browser, the answers whose last one was typed seven
  days ago or more are removed, and so are the plays of a paper whose time is up.
  A student's own answers are never too old for that student: they are sent when
  the student is back. A draft from before v1.1, which does not say when it was
  typed, counts from its deadline.
- **Answers that miss the deadline** (T-V11.2). Nothing is typed into a paper
  whose time is up on the tab's own reckoning of the server's clock, online or
  not. Answers the server does not have by then stay on the device and go to it
  as late (`sendLateAnswers`, §15): before the paper is handed in at its
  deadline, at once when the server ended the paper earlier than the tab
  expected, when the paper is opened again, on "Tiếp tục làm bài", and
  whenever the student's app opens or the device is back online, and when the
  time runs out while the student is on another page of the app. While the
  server cannot be asked, the paper and the student's app both try again,
  waiting longer each time up to a limit. Each answer carries the time this
  device says it was typed.
  - *The student reads* how many answers are still on the device, and not to
    sign out before they are sent; then, by question number, which answers came
    after the time ran out, do not count and can be read by the teacher, and
    which were not kept at all. The first is a line under the header, the
    second also on the submitted screen; the result page names the late ones,
    which the server keeps, and not the ones that were not kept. Answers another
    page of the app sent are told in a notice with a way to the paper. What is
    to be told is kept until the paper could be read, or the student goes back
    to another page, so a failed load does not lose it.
  - *The server decides.* If the time is not up after all
    (`DEADLINE_NOT_REACHED`), because the deadline moved later meanwhile or the
    device's clock was set forward, the paper opens again on the server's
    clock, which the refusal carries, and the answers are saved the ordinary
    way. A lock the tab set by its own clock, while the server could not be
    asked, is lifted once that clock says there is time left. A paper handed in
    before its deadline takes none, and only the answers it was not handed in
    with are named as not kept. A voided one takes none either, and the notice
    of the void says so: nothing on it counts.
  - *A paper that went on elsewhere.* Unsaved answers on the old tab or device
    are not sent on. Whether the student typed them again is not known there,
    so the page names them as answers that may not have been saved and asks the
    student to check; the old tab still shows them, read-only. A paper opened
    again under a newer session than the draft's says the same in a notice, by
    question number, while the answers can still be checked. Once the paper has
    ended there, the old tab is told that it is over, as for any paper handed in
    before its deadline, with the answers that do not count.
  - *Two tabs, one session.* A tab removes a draft only if it is the one it
    wrote or took over itself. Two tabs that both type offline still write to
    one place, and the later write stays.
- **Held session.** A tab names the session it holds each time it reads an
  attempt. An in-progress paper taken over elsewhere is answered as
  `superseded`: it stays read-only after a reload or refetch, reads no local
  draft, and removes a draft only if its own session wrote it. It writes
  again only when the student continues the attempt there. A tab that holds
  no session is given the current one. Such a read still replaces the
  attempt's beacon token, and two tabs of one browser can share a session.
  "Tiếp tục làm bài" in a tab that holds a session for the attempt reads it
  with that session and starts no resume, so the tab never takes over from
  itself. When that read answers `superseded`, another tab or device has
  taken the attempt, and Continue then resumes, which takes it back and
  records the takeover, and the tab keeps its session if that resume fails.
  A tab that holds none resumes. A tab that learns it was superseded, by a
  `409 SESSION_SUPERSEDED` on a save or a play or by a read that answers
  `superseded`, sends the events it holds once, under its own session,
  through the bearer events request, drops them whatever the answer, and
  records nothing until it holds a session again.
  An attempt that has ended releases the tab's held session, and a paper
  sealed as ended or superseded stops its deadline timer.
- **Keys.** A–E choose an option, on a cloze for the open gap; a sixth has no
  key, because F flags the question. The arrows move between screens, as
  Previous and Next do, and stop at either end. Esc closes a dialog, the sheet
  or the drawer. None acts in a text field or another control
  that owns the key, with Ctrl, Alt or the command key held, while a dialog or
  the question sheet is open, or on a locked paper.

### 9.1 The landing site's pages

`quizzivy.com`, a site of its own (§5.9), drawn in `docs/design/deck/proposals/R11 Landing.dc.html` and `R11 Privacy and Status.dc.html`. It reads its page from the address, without a router. Vietnamese comes with the page and English on the first switch, from strings of its own (`features/landing/locales/`); the language and the theme are kept on the device, for this site alone. Its words say what the product has, and nothing it promises is missing from the product.

| Address | Page |
|---|---|
| `/` | The Landing. The header (three links into the page, EN and VI, the theme, "Đăng nhập" with the student's and the staff's host, "Đăng ký tư vấn"); below 960px a menu holds what the header has no room for. The hero with a photo and the join box, which follows §6.1's rules and opens `/join/<code>` on the student host. How it works in four steps, three rows on what it does, the band on fair tests, the consultation form, five questions, and the footer with the centre's lines. A quote of a student or a parent needs that person's recorded consent; there is none yet, so there is no such section (O-R11.2). |
| `/privacy` | The privacy notice, version `2026-11`: what the form asks for and why, where it is kept, for how long (12 months) and how to have it removed. It can be printed. |
| `/status` | Whether the service is up, from `GET /public/status`: checking, all normal, an update planned, being updated, or could not check. It asks once on opening and again only on "Kiểm tra lại". |
| any other | A not-found page with the way back to `/`. |

- **The form** asks for a name, a phone number, what the person is interested in, for whom, and the best time to call, and a box to tick that links to the notice. It names one mistake at a time. It sends `POST /public/leads` and then thanks the person whatever became of the request (§6.5); being told to wait and a failure each have words of their own, and what was typed stays.
- **Who is told.** Each address in `leadRecipients` (§5.6) gets an email with the given name, the interests, for whom and the best time, and a link to `/admin/leads/:id`. It never carries the phone number: the person agreed to a call, not to their number in several inboxes.

## 10. Integrity monitoring (proctoring-lite)

First-class requirement. Lives in `src/features/integrity/`, consumed by `take-test` (capture) and `attempts` (review).

### 10.1 Signals

Every signal produces an append-only event `{ kind, occurredAt, clientSeq, questionId?, meta? }`.

| Kind | Source | Notes |
|---|---|---|
| `tab_hidden` / `tab_visible` | `document.visibilitychange` | Primary tab-switch signal; pair to compute away-duration. |
| `window_blur` / `window_focus` | `window` blur/focus | Catches alt-tab to another **application** — the Visibility API alone misses this. |
| `fullscreen_enter` / `fullscreen_exit` | Fullscreen API | Only when `requireFullscreen` is on. |
| `copy` / `cut` / `paste` | listeners on `document` | Always recorded; **blocked** only when `blockCopyPaste` is on. |
| `context_menu` | `contextmenu` | Recorded; blocking off by default (it breaks assistive tooling). |
| `network_offline` / `network_online` | `navigator.onLine` + fetch failures | Distinguishes cheating from bad wifi. Matters for fairness. |
| `audio_play` / `audio_ended` / `audio_blocked` / `audio_seek` | player (§11.4) | Gives the teacher listening behaviour. `audio_seek` is a jump the player put back on a recording that may not be skipped. The events only report: a question's play is counted by `POST /app/attempts/:id/audio-play`. |
| `start` | server-side | The attempt began. Written once, under the first session, at `startedAt`; it only gives that session a first row, so a flush it makes later is known to the server. It is no evidence that the tab is open. |
| `resume` | server-side | Re-entry into an `in_progress` attempt: reload, crash, device change. |
| `session_takeover` | server-side | Attempt opened in another tab/device. The teacher's timeline reads "Resumed in another tab or device". A tab that still holds the attempt's session never causes one: Continue in it reads the attempt with that session and resumes nothing (§9). |
| `page_hide` | `pagehide` | Best-effort final flush via `navigator.sendBeacon`. |
| `paper_left` | the header's × | A flexible paper left by its × (a break, F1), recorded once the answers are saved, with the question on screen, and sent with the buffer (§10.6). Not recorded under strict, nor for the browser's back button or any other way out. It carries no `awayMs`, so it is never a counted absence. |
| `paper_returned` | the engine | A flexible paper opened again in the tab and session its `paper_left` was recorded in (F1), with the question on screen, recorded once. Such a return writes no `resume`, since the tab still holds its session; this ends the break instead (§10.4). A return in another session records none, because the server's `resume` ends the break there. No `awayMs`, and not a resume in the summary's count. |

**Deliberately excluded:** devtools-detection heuristics (window-size deltas, `debugger` timing). They false-positive on zoom, split-screen, and extensions, and are bypassed in seconds. Do not implement them.

**Away-duration over count.** A 2-second blur is a notification; a 90-second blur is a search. Store both endpoints so duration is visible, and only count a strike when an away episode exceeds `minAwayMs` (default 3000ms).

### 10.2 Student-facing behaviour

Announced, visible, never silent.

- The intro page states the active rules in plain Vietnamese before starting, generated from the stored policy (§9). Under a flexible assignment (F1) the rules say the student may stop partway and come back, on another device too, before the close, that a paper not yet handed in is handed in at the close, and that switching to another tab or application while the paper is open is recorded and the teacher told, while a break by the × or a closed page does not count. If `requireFullscreen` is on, the intro's click that starts or resumes the attempt is what enters fullscreen (browsers require a gesture): "Bắt đầu" in the "Bắt đầu ngay?" dialog, or the intro's "Tiếp tục làm bài". Home's "Tiếp tục làm bài" (§9) goes straight to the paper and enters fullscreen once the resume answers, when the paper asks for it: the card does not carry the policy, so its click's activation is spent on the request, and a browser that has let it lapse refuses; the engine then opens outside fullscreen and shows the fullscreen bar described below. A start or resume the server refuses leaves the fullscreen its click entered. A browser with no fullscreen is told so and takes the test as normal.
- Each counted absence opens the deck's `alertdialog` when the student returns: "Bạn vừa rời trang làm bài", one body and one button, "Quay lại bài làm". The body says where the student stands and what happens next, and only what the server does:
  - within the allowance, "Lần này được tính là lần n trong m lần được phép…";
  - past it under `flag`, that the teacher has been told and the answers are safe (D8);
  - past it under `warn`, the count and that the answers are safe, never naming the teacher;
  - with no absence allowed (`-1`), that leaving is not allowed, with no number;
  - under `auto_submit`, that the test is submitted after the allowance, and at the last one that the next absence submits it;
  - with no limit, that leaving is recorded, once a sitting;
  - under a flexible assignment (F1), that the absence is recorded, the teacher told and the answers safe, with no count, and that the × ("Tạm nghỉ") at the top left saves the paper for later. It opens on every counted absence.

  The body does not state the seconds away or that the timer keeps running: the timer is on screen. The dialog does not close from the backdrop and has no close button; the button and `Esc` acknowledge it.
- A small persistent indicator shows remaining strikes when a limit is set: after the save line from 768, in the strip under the header below it (§9). Past the allowance it reads "Giáo viên đã được báo" under `flag`. `maxFocusLoss = 0` retains the unlimited default; `-1` permits no counted departure; positive values permit that many departures. Under a flexible assignment (F1) it shows no count: it reads "Giáo viên đã được báo" once an absence has been counted, and nothing before.
- Under a flexible assignment (F1) neither `maxFocusLoss` nor `onLimitExceeded` is applied, whatever is stored: the first counted absence flags the attempt and tells the teacher (§10.4), and no absence submits or locks the paper, on the server or in the engine.
- Under strict, `onLimitExceeded`: `warn` = dialog only; `flag` = attempt marked for the admin, student told; `auto_submit` = immediate submission on exceeding the count, retaining answers for grading and recording the violation. There is no cancellation or extra strike. The final answer/event batch is saved before the server grades and closes. While offline, the attempt is locked locally, pending answers are retained and submission is retried with a visible notice.
- Fullscreen exit shows a bar under the header with a "Quay lại toàn màn hình" button, or one sentence on a browser with no fullscreen. It is a bar, never a dialog. Never trap the student: `Esc` always works and there is always a visible way to leave and submit.
- Once the attempt is submitted on an assignment that requires fullscreen, by the student, the timer or an auto-submit, the engine leaves fullscreen itself. That exit is the app's, so from then on no `fullscreen_enter` or `fullscreen_exit` is recorded, the student's own on the submitted screen included. A paper that is locked without a submit (taken over, already ended) stays as it is while it is on screen.
- Leaving the paper by any way out, the ×, the browser's back button or any other navigation, leaves the fullscreen the engine asked for, once the engine has unmounted and none is mounted a tick later (so React's development remount keeps it). The monitor's listeners are gone by then, so that exit is not recorded. A fullscreen the assignment did not ask for is left alone.
- Under `blockCopyPaste`, a copy, cut or paste is stopped and recorded, and a danger toast says "Sao chép và dán đã bị tắt trong bài này": one toast, however often.
- Under five minutes the timer takes the danger tones (D8); a flexible paper's timer counts down only in its last hour (§9). A polite live region says the time left once when it passes 5:00 and once when it passes 1:00.
- While the maintenance or sign-in-again overlay (§9) covers the engine, no focus change is recorded. An away episode already open when one appears is dropped, so time on an overlay never counts against the student.
- The engine adopts the server's deadline from every autosave (`deadlineAt`). It also adopts it from a timer submit that came too early (`409 DEADLINE_NOT_REACHED`; the server allows 5 s of grace). So a teacher's extension, or a maintenance window's, reaches an open attempt on its next autosave.

### 10.3 Policy defaults (per assignment)

`requireFullscreen: false`, `blockCopyPaste: true`, `maxFocusLoss: 0`, `onLimitExceeded: 'flag'`. Conservative on purpose — the teacher opts into stricter modes per test.

The assignment's mode is `strict` unless the teacher's assignment defaults store `flexible` (F1). A flexible assignment stores the policy whole and applies `requireFullscreen`, `blockCopyPaste` and `minAwayMs`; `maxFocusLoss` and `onLimitExceeded` wait, unapplied, for a switch back to strict before the open.

### 10.4 Teacher review

What the teacher sees, by D8 (R4). One tone marks "Flagged" everywhere, the danger tokens (`features/integrity/tones.ts`): the dashboard's figure and its Recent activity marker, the assignment's Flagged count, the roster's row, the attempt sheet and the attempt page, and the flagged notification.

- **The Flagged count** on Assignment detail's progress card (T-D4.22) counts the flagged attempts that are not voided: exactly the rows its filter shows, over the whole roster whatever the search. A flagged attempt that is later voided leaves the count.

- **Under a flexible assignment** (F1) the first counted absence flags the attempt, which then reads "Flagged" in the same tone, and tells the teacher (`attempt.flagged`, §15). Each later counted absence tells them again with the new count: a teacher holds one such item per attempt for each quarter of an hour on the clock, which each later absence in that quarter updates and marks unread again, and its email, where the teacher's switch sends one, goes at most once per attempt in each quarter of an hour. Nothing is done to the paper: the events are information.
- **Two times** (F1). The roster and the attempt sheet show time on the paper ("Thời gian trên bài"), the visible time the engine reported over every sitting (§10.6), in minutes, and under it the time from start to hand-in when that comes to a different number of minutes ("trong 2 ngày 1 giờ"). An attempt started before F1 has no time on the paper and shows the elapsed time as before; the roster's column is named for both times once any of its rows reports time on the paper.

- **The roster** (the assignment's Students tab) shows Focus lost as "—" or "{n}×", in danger ink after a flag icon once the attempt is flagged, on a row in the danger's soft tone. Where the column is hidden, the same mark sits under the student's name.
- **The attempt sheet** draws a compact timeline from the start (info) to "Submitted" (success, once handed in). Leaving the test and an automatic submission are danger, with the time away on the label ("Left fullscreen · 14 s"); every other kind keeps a neutral dot.
- **The rules** keep §10.5's honest limits beside the integrity policy in the assignment wizard.

`/teacher/attempts/:id` → **Integrity** tab: ordered timeline with event kind, wall-clock time, offset from attempt start, duration for paired events, and the question on screen. Summary strip: total away-time, away episodes ≥ `minAwayMs`, paste count, resume count, audio replays. Neutral text — no red banners, no "CHEATING DETECTED". The teacher judges; the app reports. Once an attempt's events fall on more than one day (F1), the first event shown of each day carries its date ("Thứ 2, 22/09 · 19:02:10") and an offset past a day reads "1 ngày 01:29:30". A break (`paper_left`) reads "Tạm nghỉ" in the neutral weight, its length running to the next `resume`, `session_takeover` or `paper_returned`. A return in the same tab writes no `resume`, since the tab still holds its session (§10.1, §10.6) and "Tiếp tục làm bài" only reads the attempt with it, so the engine records `paper_returned` there: the break ends at it, the timeline draws no row for it, and a later move to another device no longer draws the break across the same-tab sitting. An audio play with no recorded end shows no duration and is not called ongoing.

Sessions are ordered by their earliest `receivedAt`, with `sessionId` breaking
ties. Within a session, `start` and `resume` come first and `session_takeover` last.
Within each priority, two events with different non-null `clientSeq` values
compare by `clientSeq`; otherwise by `occurredAt` and then event id. This order
is not a guarantee of wall-clock chronology across tabs or sessions.

The timeline draws no row for `start`: the synthetic "Started" row already
marks it, and an attempt whose only recorded event is `start` shows the empty
state.

### 10.5 Honest limits — say this in the UI help text

Browser monitoring detects *this tab* losing focus. It cannot see a second device, a phone beside the laptop, a person in the room, or a printed sheet. The signals are **evidence for a conversation**, not proof. Do not build auto-zero or auto-ban features that assume otherwise.

### 10.6 Client implementation

- One `useIntegrityMonitor` hook owns every DOM listener that records a
  signal or stops one, registered and torn down in a single `useEffect`.
  Four signals are recorded outside it, by a question's audio player through
  `recordAudioEvent` (§11.4): `audio_play` from its play callback,
  `audio_ended` when playback reaches the end, `audio_blocked` when the browser
  refuses to start it, and `audio_seek` when the player puts a jump back.
  None changes a play count. A shared recording's play is written by the
  server (§11.5); the browser records its end and block with `scope: group`
  and `recordingId` in `meta`, without a question id. A known end duration is
  elapsed device wall time since the latest start, clamped to zero if the
  clock moved backwards; it is not total listening time. A resume overwrites
  that start; an end or block clears it. The timeline pairs the latest open
  play once, by question id first or otherwise by recording id. It accepts
  numeric `durationMs` from 0 through 86,400,000, truncating fractions to
  whole milliseconds; missing, malformed or out-of-range durations fall back to the
  nonnegative span between event clocks. Delayed play counts or clock skew
  can leave events unpaired. Overlapping sessions have no play-id matching.
  Other hooks listen to some of the same events and record and stop nothing:
  `useClipboardNotice` has its own `copy`, `cut` and `paste` listeners on
  `document`, only to show §10.2's toast; `useSaveStatus` listens to `online`
  and `offline` on `window`, only for the save line (§9); `useVersionWatch`
  listens to `visibilitychange` on `document`, only to look for a newer build
  (§9). The monitor records and stops whether or not they run.
- Events buffer in memory + `sessionStorage`, flush with the autosave batch, and immediately on `pagehide` via `sendBeacon`. Leaving the engine while the attempt goes on sends what is buffered through the same beacon and keeps the sequence in `sessionStorage`, so a return in the same session numbers on from it; once a tab learns that the attempt has ended or was taken over, what is buffered goes out once through the bearer endpoint, nothing more is recorded, and the buffer is forgotten (T-V11.2), so the events of a tab that was offline until after the deadline are not lost. Under flexible the × also marks the stored buffer as on a break (F1); the monitor beginning the same session again clears the mark and records `paper_returned` (§10.1), and a buffer begun for another session drops it. When `sessionStorage` throws, the buffer, its numbering and the mark are kept in memory by attempt and outlast the engine's unmount, as the held session does, but not a reload. A tab that begins a new session on an attempt whose stored buffer belongs to another session still holding events sends those events first, through the bearer `POST /app/attempts/:id/events` under their own session id, which the server accepts as one the attempt has recorded events under, in slices of at most 500, one after another; a refusal or a failure drops the rest quietly, and the new session is not held back. No request carries more than the contract's 500 events: an autosave or the pagehide beacon takes the oldest 500 and leaves the rest buffered, and an autosave that leaves events schedules the next one. The pagehide beacon takes the oldest events that fit about 60 kB, because `sendBeacon` refuses a body above 64 KiB, and removes them from the buffer only when the browser took them. Submitting, manually or by `auto_submit`, flushes again while events wait, so none is dropped when the attempt ends. A page that is unloading, not one that may return from the back/forward cache, records nothing after `page_hide`, so a reload leaves no open away episode.
- **Time on the paper** (F1, both modes). The engine adds up, on the device's
  clock, the time the paper is loaded, not locked and not being submitted while
  the document is visible and no maintenance or sign-in-again overlay covers it.
  Each save sends what the server has not acknowledged yet as `activeMs`, at
  most 600,000; the pagehide beacon carries it too, and it is settled once the
  browser takes the beacon, so a page restored from the back/forward cache does
  not send it again. A save goes at least once a minute while time has accrued
  and nothing else is on its way, and a manual hand-in reports before it
  submits. The server adds at most the time since that session's previous
  report plus 5 seconds, only while the attempt is in progress, before its
  deadline and from its current session; a superseded session's report is
  dropped, and an attempt started before F1 stays unmeasured. A lost beacon
  under-reports; the server's clock caps the rest.
- `clientSeq` uses an attempt-relative millisecond offset, calibrated by
  `getAttempt` from `startedAt` and `serverTime`, and is never below the tab's
  stored next sequence. It increases within a tab. The offset component caps
  at 2,000,000,000; subsequent local increments can exceed that value.
  Response latency, clock changes and local increments can cause reordering
  or collisions across tabs, even for events in different milliseconds.
  Cross-tab chronology and uniqueness are not guaranteed. Older builds still
  send counters from zero, which the server accepts. The append-only dedup
  key remains `(attempt, session, clientSeq)`; a repeated key is treated as a
  retry and not stored. A `clientSeq` above 2,147,483,647 or below 0 answers
  `400` on every path that takes events, the beacon included, and writes nothing.
- A flush names the session it was written under. The server accepts the
  attempt's current session, or one that began with a `start` or `resume` and
  so has a row of its own (a superseded tab finishing its flush), and answers `403 FORBIDDEN`
  for any other id without writing. A flush never changes which session is
  current.
- Failed background event flushes do not block answering or manual submission.
  The immediate `auto_submit` policy retries its final answer/event batch before
  confirming submission so the violation is retained with the answers.
- An event transport failure alone does not block input. The explicit `auto_submit` policy locks further answering once exceeded, while preserving and retrying the pending answers.

---

## 11. Audio / listening questions

### 11.1 Upload and attach

- In the question editor, an audio question has: file upload, transcript textarea (written by the teacher, optional), and the `AudioPolicy` controls (`maxPlays` default 2, `allowSeek` default **false**, `showTranscriptAfterSubmit` default true, `allowPause` default **true**).
- `allowPause` is "Students can pause" (T-D4.13, DG-183). It is a rule a student is meant to read, not a key, and it applies to a question's audio and to a group's recording alike. A create that leaves it out stores true. **An update that leaves it out keeps the stored value**, for a question by its id, for a member question of a group by its id in the bundle and for a recording by its id; an audio policy that is new in the request (the question had none, or an image) and a recording under a new id are creates and read true. The rule exists because `updateQuestion` and `updateQuestionGroup` replace the whole object, and a tab loaded before this release, or a recovery draft saved on the device, sends none. Publish freezes the value in both snapshots; restoring a version as a draft, duplicating a test and copying a group carry it; the teacher's preview, the student's paper and the teacher's review read it. A question or version from before the control reads true.
- Accepted: `audio/mpeg` (.mp3) and `audio/mp4` / `audio/aac` (.m4a). **Reject everything else** with a plain message. These two cover every current browser without transcoding; supporting `.ogg`/`.wav`/`.webm` means either transcoding or a Safari support matrix, and neither is worth it in v1.
- Limits: audio 95 MB and 45 minutes, a whole IELTS or TOEIC listening section in one file (T-V11.8; 50 MB and 5 minutes until v1.0, DG-63); an image (PNG, JPEG or WebP) 10 MB. MB here is 1024 × 1024 bytes, and 95 of them is the most that passes under the 100 MB request body Cloudflare lets through. A file over the limit is refused with one sentence for audio and video, "The file is larger than 95 MB", since an MP4 of either begins alike. Validate **server-side** by sniffing magic bytes and probing duration — never trust the `Content-Type` header or the file extension. The file is streamed to disk, never held in memory, and an image's size in pixels is read from its header.
- A teacher's library holds at most 5 GB unless an Admin sets another limit in Plan & usage (§5.6) or the deployment sets `MEDIA_OWNER_QUOTA_MIB`; the centre's total file storage bounds it too. An upload that would take it past the quota is refused with `MEDIA_QUOTA_EXCEEDED`, and one past the total file storage with `STORAGE_LIMIT`. A file that is deleted or replaced leaves the library at once and counts toward the quota only while something still names it: a published version, another owner's content, or a question that attaches it outside any group. `GET /teacher/media` reports those bytes as `usage.heldBytes`, so a replacement needs room for the new file and, while a published version holds the old one, for the old one too. The files nothing names are `usage.pendingBytes`, and count toward nothing (§11.2).
- In the library a file can be renamed, and audio can be given a default play limit: unlimited, or 1 to 3. The stored file and its original filename never change. The limit is stored with the file for the editor to start a question's own limit from; it changes no question by itself.
- Upload goes **through the Go backend** in v1 (low volume, and the backend must validate anyway). Presigned direct-to-R2 upload is the P1 optimisation; design the API so switching does not change the client contract beyond the upload call.
- Assets are **immutable**. Re-uploading creates a new `media_assets` row; it never overwrites an existing key. This is what lets `test_version_questions` reference an asset without copying the file.
- A library file can be replaced only by the same kind (`415 MEDIA_KIND_MISMATCH` otherwise). Replacement creates a new
  immutable asset owned by the old file's owner, with its current display name and default
  play limit. In one database transaction, the retained current graph of live editable
  questions and bank or draft-owned group media of that owner points to the new asset;
  each changed group gains one revision.
  Published versions, import review drafts and other owners' bindings retain the old
  readable asset. The response counts distinct changed questions/groups and other owners'
  live editable questions/groups left on the old asset; historical versions and imports
  are excluded. Late same-owner bindings may retain the old asset and are excluded from
  the left counts. The old file leaves the library, and its owner's quota once nothing names it, but remains available to existing
  bindings and later publication/import materialization. The answer's `previous` names the published versions that still
  use it, a URL to download it and the time its object goes. An internal error can follow a
  commit, or its outcome can be unknown; both retain the new object. A retry against the
  replaced old library ID can answer 404. Replacement does not promise idempotent retries
  or an atomic transaction with object storage.
- Client-side pre-check before upload: read duration via an `<audio>` element and reject early, so a teacher does not wait for 95 MB to be told no.
- **A question's media is one audio file or one image**, attached from the library ("From Media") or uploaded in the question editor, which shows the limits above before it uploads. The audio policy and the transcript exist only for audio. An image carries optional **alt text** of 1 to 1000 characters, `mediaAlt`, that the editor asks for as a description for screen readers. It belongs to the question and not to the file, so two questions that share one image describe it in their own words, and a file replacement (which never changes the kind) keeps it. A write replaces the stored value, so an update that leaves it out clears it. The server refuses a value for a question whose media is not an image with `400 VALIDATION_FAILED` naming `mediaAlt`, and clears it when the media is removed or changed to audio. Publish copies it into the version with the rest of the question, so a later edit of the bank question never reaches a version; restoring a version as a draft and duplicating a group carry it, and the version diff counts a changed alt text as a change to the question's media. Students receive it as `mediaAlt` beside `media` in the paper, the session and the result. It is a description of the picture, not part of the answer key, and the engine, the result and the builder's preview draw the image with it as `alt` or, when there is none, a generic label.

### 11.2 Storage and delivery

- Bucket `quizzivy-media`, key `audio/{asset_id}.{ext}`. Bucket is **private**; no public listing, no public read.
- Served via **short-lived signed URLs**, minted per request by the backend. An image's lasts 10 minutes (`SIGNED_URL_TTL`), and a recording's or a video's those 10 minutes and its own length, so storage does not refuse the rest of a file part way. The files of a paper being taken are signed until the attempt's deadline, at most 12 hours, so a recording started late or played twice does not meet a link that ran out (T-V11.8). The frontend treats `MediaAsset.url` as expiring and refetches on `403`.
- `Cache-Control: private, max-age=600` — long enough to survive a replay, short enough that the signed URL does not outlive its cache entry.
- **A file that left the library is kept, then removed (F-68).** The object of a deleted or replaced file stays in storage until seven days after nothing names it: no question, group, material or published version, whoever owns it. The sweep then deletes the object and marks the row `purged_at`. The row stays, the file cannot be restored, and no notification follows: the teacher is told when they act, by the answers of `replaceMedia` and `deleteMedia` (`previous` and `deleteAt`, with a URL to download the file) and by `usage` (`heldBytes`, `pendingBytes`, `pendingDeleteAt`). The API runs the sweep at start-up and every hour on every machine (`jobs.SweepRetiredMedia`). It dates the files nothing names yet, cancels the wait of a file something names again, and removes the due ones one at a time under the row's lock. A row that a second sweep or a writer holds is skipped, so no object is deleted twice, and a publish that freezes a file again before the sweep takes it keeps it. A delete that fails leaves the row for the next run, ten minutes later. A purged file can be named by nothing: `LockForVersionUse` and `Readable` answer not found, and the database refuses the row. An import review that still names a file the sweep removed fails at its commit as one that is gone. `MEDIA_RETENTION_SWEEP=off` stops the sweep on the machines that read it; the quota and the dating by replace and delete go on.
- **The library says it before the action and after it (F-68, DG-206).** The Replace dialog says what becomes of the old file: kept for the N published tests that use it, each test counted once however many versions hold the file, and deleted seven days after none does; or, when none does, deleted for good seven days after the replacement. The Delete dialog says the file is deleted for good seven days later and cannot be restored; a file a published version uses is still refused. Both offer the file's download from the row's URL. After the action the toast names the date the file goes (`previous.deleteAt`, `deleteAt`), or that it is kept for the tests that hold it. The Storage card counts `heldBytes` in the bytes used and lists the held and the pending files, with `pendingDeleteAt` as the earliest day. A replacement refused for room (409) while published tests hold the file says the library needs room for both files, and a 429 says how long to wait from `Retry-After`, which the upload transport reads. Nothing is announced by the bell and nothing restores a file.
- Honest note: `controlsList="nodownload"` and hiding the URL are **not** protection. A determined student can save the file. Signed short-lived URLs raise the cost slightly; do not invest further. If a listening file must never leak, do not put it online.

### 11.3 Player component

`web/src/features/media/components/AudioPlayer.tsx`. Custom controls over a native `<audio>`; no third-party audio library.

- Controls: play/pause, elapsed/total time, a progress bar that is **display-only when `allowSeek` is false**, and a plays-remaining indicator. The total shown is the server's probed length when it is known; the file's own length drives the track and the seek.
- The engine draws it as the deck's recording card (`layout="card"`), for a question's own audio and for a shared recording alike: a 52px round button named Play, Pause, Resume (a paused play in progress) or Play again (after an end), a 6px track in the brand accent with the seek control over it when `allowSeek` is on, the time and a counter under it ("Play 1 of 2", which reads 1 before the first play; "Play n" with no limit; "Played n/N times" at and past the limit), and a status line: "Press play when you are ready.", "Playing", "Paused", "Finished · 1 play left" (or "Finished" with no limit) and, at the limit, "You have used all N plays." with "You can keep listening. Additional plays are recorded for your teacher to review." The button stays live at the limit (§11.4). A refused play's sentence takes the status line's place.
- `preload="metadata"` so duration renders without downloading the file.
- **Autoplay is impossible** — browsers block audio without a user gesture. The first play is always a tap. Do not attempt to auto-start; do not treat the block as an error state.
  A play refused with `NotAllowedError` says so under the player, which stays
  in place. `AbortError`, including a pause before playback started, says
  nothing. Other playback rejections or a file-load failure show the
  expired-link card.
- iOS Safari: only one audio element plays at a time, and playback must originate from a gesture handler (not an async continuation). Call `.play()` synchronously in the click handler; do not `await` anything before it.
- `allowPause: false` (§11.1): while the recording plays the button is inert, marked `aria-disabled` (never the native `disabled`, so it keeps its focus and its name), its fill at 55% rather than the element faded, so its focus ring stays whole, and a press does nothing; the status reads "Playing · this recording can’t be paused", and before the first play "Press play when you are ready. It can’t be paused once it starts." It cannot stop playback stopping: a headset or OS media button, another recording starting, leaving the question or the group, or a lock still pauses it. The card then reads "Paused", and Resume continues the play in progress without spending a play. Nothing new is recorded: the product reports what it can see and does not pretend the pause could not happen. A payload without the field, from an API older than the tab, pauses freely.
- `allowSeek: false` implementation: no `<input type="range">`, and an `onSeeking` handler that resets `currentTime` to the last known position. Note that OS-level media controls can still seek in some browsers — record an `audio_seek` event rather than pretending it cannot happen.
- Accessibility: real `<button>` elements, `aria-label` on each, keyboard-operable, `aria-live` announcement of plays remaining. When `showTranscriptAfterSubmit` is on, the transcript appears on the result page — this is also the accessibility fallback for hard-of-hearing students.
- One player instance per question, and one per shared recording, which stays mounted while the student moves between its group's questions. Leaving the question or the group, by any means, pauses and releases it. A play in progress and its position are remembered in memory, per question or recording (`media/playback.ts`), so coming back to the question or the group resumes there without spending a play. Leaving the test page, by any means, forgets every place, as a reload does: coming back to the same attempt, or starting another, spends a play. Starting one player pauses any other that is playing.
- Each play that starts the recording sends an `audio_play` event; resuming a paused play sends none.
- **A renewed link keeps the play** (T-V11.8). Reading the attempt again mints new links. A player with a play in progress keeps the link it has; one that has none, or whose link failed, takes the new one. When the link fails in the middle of a play, the player goes on from the same second with a newer link if the page holds one, and otherwise shows the expired-link card, whose "Thử lại" reads the attempt once and does the same. Neither spends a play.

### 11.4 `maxPlays` — server-authoritative

The obvious client-side counter resets on reload, which makes the limit meaningless. So:

- A play is spent when playback starts and no play is in progress: from 0:00, or after the recording ended. A resume after a pause spends none. With seeking allowed, moving inside a play in progress spends nothing. A remembered place (§11.3) is put back once the element has its metadata, and the no-seek guard is told the new position first, so a restore is never reported as a blocked seek. If playback then runs more than 0.5s short of the remembered point (the browser refused the seek, or the metadata never came), the start is counted as a play after all and the place forgotten: a place that cannot be put back is never free.
- A play is counted once `play()` resolves, not when the button is pressed: the call itself still runs in the click's own tick (§11.3), and the count, the `audio_play` event and the request wait for it. A play the browser refuses (`NotAllowedError`) or that is paused before it starts (`AbortError`) spends nothing, here or on the server.
- Each play calls `POST /app/attempts/:id/audio-play`; the server increments `attempt_audio_plays (attempt_id, question_id, plays)` and the count is returned in `GET /app/attempts/:id` as `audioPlays`. The `audio_play` event the player records beside it (§10.6) only reports the play and changes no count.
- A play is written like an answer: it is counted only while the attempt is in progress, before its deadline, and from its current session. The request names the `sessionId` it was started under, and a play from a session another tab has replaced answers `409 SESSION_SUPERSEDED`, one on a closed attempt `409 ATTEMPT_CLOSED`, and one past the deadline `409 DEADLINE_PASSED`; none is counted, and the client neither counts nor retries on them: it takes back the optimistic decrement and seals the paper the way a refused save does. `sessionId` is optional for one release, and a play without it is checked for status and deadline only. Review playback after submit stays unlimited and uncounted.
- Client renders remaining plays from the server value, optimistically decrements on play, and reconciles on the next fetch.
- Playback is **optimistic**: a failed event POST does not block the audio. A student who goes offline to farm replays will show a gap in the event log, which is exactly what the integrity timeline is for. Blocking playback on a network round-trip would punish bad wifi far more often than it would catch anyone.
- On submit, the server rejects nothing based on play count. Over-limit plays are reported to the teacher, not enforced retroactively.

### 11.5 Shared recordings

D-03 extends the existing audio contract to a recording shared by a group. All
child questions consume the same configured play allowance. Navigating between
children, reloading or resuming the same attempt on another device never grants
a fresh allowance. Two groups may reference the same immutable file and still
have independent counters. The counter identity therefore includes the versioned
group recording binding; the asset ID alone is insufficient.

Freeze that binding and its audio policy in the published version, and keep its
counter scoped to the attempt. Preserve synchronous gesture playback, optimistic
accounting, retry deduplication, teacher reporting and transcript visibility rules
from §11.3–11.4. The shared player uses this scope in navigation, event writes and
state reconciliation. A question's own audio keeps its own counter (§11.4).

A shared play has its own endpoint, `POST /app/attempts/:id/group-audio-play`
(W-09c), with `recordingId`, current `sessionId` and a stable per-gesture `playId`. It follows the existing autosave writable-session
checks and verifies the recording's material binding belongs to the attempt's
version before writing. Retrying the same gesture/recording returns its current
counter; reusing the gesture ID for another recording is a conflict. The counter,
append-only receipt and server `audio_play` event commit together. Counts survive
reload/takeover and are returned as `groupAudioPlays`, keyed by recording ID.
Teacher monitor and timeline excess-play totals include this ledger. New attempts
start with their own allowance. Network acknowledgements and `maxPlays` never gate
the actual browser play call. The browser persists unconfirmed gesture IDs per
learner/attempt until the attempt deadline, clears them on logout and serializes
bounded retries. Confirmed extensions update the recovery deadline. A pending
sync label is distinct from answer save state. A response lost after commit does
not consume a second allowance on retry; late responses cannot mutate another
session. Counts remain monotonic during refetch. Submission attempts a bounded
three-second telemetry flush but remains available during network accounting
failure. Closed/expired attempts reject late telemetry; offline closure cannot
guarantee complete listening evidence. Results and teacher paper review report
the confirmed counts without creating new playback receipts.

The assignment introduction derives listening presence, transcript permission and
the strictest finite allowance from both question audio and shared recordings on
the assigned version. A newer default does not change these facts. The displayed
minimum is not presented as every recording's allowance; individual players show
their own limits. A shared-audio notice explains that member navigation and reload
do not grant a new allowance.

---

### 11.6 Video (R10)

- A video is a file of a lesson, never of a question. Accepted: MP4 alone, at most 95 MiB and 30 minutes. A file is a video when its `ftyp` brand may be one and it holds a picture track, so a voice memo stays audio. It is stored as it came, never transcoded.
- The size comes from the edge: Cloudflare's Free plan refuses a request body over 100 MB (O-R10.1).
- One upload past 50 MB, audio or video, runs at a time on an API process; another answers `429`. The read deadline of an upload of either is 15 minutes and its write deadline 17 (audio since T-V11.8).
- It plays in the browser's own player from a signed URL (§11.2), which the page renews when it runs out, going on from where the video stopped.
- Besides the files of their tests, a student's signed URLs reach those of the lessons open to them and the recordings of the lists they practise. Any other file answers `403`.

---

## 12. Design guidelines

Deliberate. Do not "improve" them with trendy defaults.

**As built in R1 (v0.7.0).** The deck (`docs/design/deck/`) is the source. The organization logo is stored and served as a PNG (§5.6).

- **Tokens.** `web/src/index.css` carries the deck's light and dark sets. `tokens.test.ts` measures them rather than pinning values:
  - every themed token has a dark value;
  - the neutrals stay under 0.03 chroma and `--primary` stays charcoal;
  - each colour family stays in its hue band, with only info allowed to be blue;
  - text pairs reach 4.5:1, and the focus ring and input borders 3:1, in both themes;
  - `@theme` routes every utility colour through a variable.

  `no-raw-colours.test.ts` refuses a Tailwind palette class, or a literal hex, `rgb()`/`rgba()` or `oklch()` colour, in the `.ts`/`.tsx` files under `src/` (except `GoogleMark.tsx`); the literal values live only in `src/index.css`.
- **Accessibility tokens beyond the deck** (DG-30, DG-31), each measured in both themes:
  - `--focus`, the 2px `:focus-visible` ring on every control, 3:1 or more on `--bg`, `--card`, `--sidebar` and `--muted`; a control paused with `aria-disabled` stays focusable and fades its colours, never the element's opacity, which halves the ring; `Button` and `Switch` draw that look for every variant with the label at 3:1 or more on its faded fill, and under forced colours a paused control takes `GrayText` (`paused-opacity.test.ts` holds the sites that still dim the element to an exact baseline);
  - `--input`, input borders, 3:1 or more;
  - `--danger-solid` / `--danger-solid-fg`, danger buttons, 4.5:1 or more.
- **Accessible to WCAG 2.2 A and AA** (T-R11.11). Every page is scanned with axe in both themes and a finding of any weight fails the build (§14). Every control is reached and used by keyboard with a ring that shows it, an icon-only button has a name, a decorative icon is hidden from a screen reader, and colour is never the only sign of anything. What no scan can say, how a page reads to a person with a screen reader and how it behaves in Safari, is not covered yet (`docs/plan/82-after-v1.md`, T-V11.3).
- **The deck's geometry is the primitives' only geometry** since T-R5.30: control heights, `--radius` at 8px with sm 6, md 8 and lg 10, and the badge and card shapes apply everywhere, and no root sets a scale attribute. The deck's type steps are global tokens, and the pre-R1 steps keep their values.
- **Every console follows the theme.** The teacher's `TeacherLayout` is a deck surface since R4, the student and focus layouts since R3, and the Admin console's `AdminLayout` since R5; nothing forces light (`useForcedLightTheme` is gone).

**The consoles' page frame** (DG-205, the Admin console's routes too since v0.12.1; Decided: the design team's page-width design, `docs/design/deck/page-width-proposal/`, approved by the owner on 2026-10-12; the v2 deck drew 1320px on most screens and 1080, 860 and 720 on some, each centred).

- **One frame, up to 1600px.** `TeacherLayout` and `AdminLayout` put every route in the same frame: the full content width up to `--page-max` (1600px), then centred, at every width, 2560 included. So every page, its loading, empty, error and not-found states included, starts at one left edge and has one width at each viewport and sidebar state. The one named exception is the import review, full-bleed with the sidebar collapsed (`handle.width: "full"`). The values are tokens in `src/index.css`; no other route or page sets a maximum, and `page-frame.test.ts` refuses a teacher or Admin page that centres itself in a narrower box, and an Admin route that declares a width.
- **Gutters by width:** `--page-gutter` 14px below 768, 28px from 768 and 40px from 1920; top padding 16 / 24px.
- **Size the content, not the page.** The page head (title, description, actions, the wizard's stepper) spans the frame, and cards, lists, tables and steppers fill it. Only text is capped: a field is at most `--field-max` (480px) wide, prose at most `--prose-max` (72ch). There are no form columns: New assignment's summary docks on the right at 300px beside a form that fills, and Settings' fields flow into at most three columns, each field at most 480px. Assignments shows Assigned to from 1240px of content, Submitted from 760 and To grade from 900; the Imports history adds Source from 1240. Inner reflows follow the content-width bands of §8 or a container query, never a new viewport breakpoint.

**The AI assistant's panels** (D4; DG-201). Built in T-D4.34 (the panel), T-D4.35 (the question editor's suggestions), T-D4.36 (the grading card) and T-D4.37 (Explain results). The server enforces what it can (§15); these are the rules the web draws.

- **The acceptance rule.** What the assistant returns is a suggestion, never a record. A panel's primary button saves only the items the teacher kept, through the writes that already exist (the section and bank question writes, `updateQuestion`, `duplicateTest`, the bulk tag write), and `features/ai/` itself calls nothing but `/teacher/ai/*`. "Use this" and "Use score and comment" fill a field and save nothing; the teacher's own Save does. On the grading card the filled score and comment are the answer's draft, unlike a score button, which saves at once: Save & next writes them, and so does moving to another answer, as it writes a typed comment; leaving the page with a filled score unsaved asks first, as it does for a typed comment. A question the assistant drafted carries the tag "AI draft" while the preference for tagging is on, until a teacher edits or approves it. No sample output is ever drawn.
- **The disabled-with-reason rule.** An entry point is hidden only when the server has no assistant (`PublicStatus.ai` is false) or the caller lacks `ai.use`. For a teacher who is paused or out of credits it stays visible and disabled, with the reason as its tooltip and in the panel's footer: "AI is paused for your account.", "Your allowance is used up. Ask for more in Settings." or "The school's AI pool is used up this month." (`AI_PAUSED`, `AI_CREDITS_EXHAUSTED` with `details.scope`). The two features that send a student's answer text are not offered while the teacher's "Let AI read student answers" is off: in place of "Explain results with AI" the Questions card says in one line that it needs the switch, with a link to Settings › AI assistant, and the grading card says in one line that suggestions are off in Settings › AI assistant.
- **The question editor's suggestions** (V-10), in the bank's editor and the builder's pane, which share the editor (DG-108). "Write with AI" sits in the Explanation's label row and "Suggest wrong options" beside Add option on a single or multiple choice question; each opens an inline panel under its field, not a drawer. Before asking, the editor checks the deck's two guards as toasts ("Write the question first", "Mark the correct answer first"). Both operations read the stored question, so the builder saves its pending edit first, and the bank, whose Save is explicit, asks for a save ("Save the question first") while what the assistant reads (the type, prompt, written options, accepted answers and sample answer) differs from what is stored; an empty option is not read and does not count. The explanation is written in the teacher's preferred language; "Shorter" keeps the language of the one shown and "In Vietnamese" / "In English" asks for the other. "Use this" replaces the field's text in the form it holds (rich content, or Markdown) and "Add" fills the first empty option that is not marked correct, or adds one while there are fewer than eight (DG-63); neither saves, so the builder's autosave or the bank's Save writes them. A panel that answered ends with the call's credit note. A failure, or an answer with no suggestion, is a line in the panel; the button is the way to try again.
- **The credit note.** A panel's footer says what the call cost and what is left, from the answer's `usage` and in credits, never in money. The deck's costs are placeholders: the product shows no figure it has not metered.
- **Failure.** A provider that did not answer, refused, or answered something that fails the schema is the warning callout "AI didn't respond. Try again in a minute." with "Try again" (`AI_UNAVAILABLE`, which asks for 30 seconds). A panel closes on Esc, keeps focus inside while open and returns it to the button that opened it (DG-36).

**The student app and the engine, as built in R3 (v0.9.0) and D4.** The source is `Quizzivy Student.dc.html`. What the deck does not draw, and where the product departs from it, is in `docs/design/gaps.md` (DG-80 to DG-89, DG-102 to DG-107, DG-119, DG-182 to DG-194).

- **One breakpoint for the shell, 768px.** The student shell changes its chrome there and nowhere else (destinations in the top bar or bottom tabs), and so does the engine's: side-by-side panes or the drawer over the question, and the sheet as a card or a bottom sheet. A page keeps its state across it.
- **The engine's other thresholds** are its own, read through one width source (`useEngineWidthAtLeast`): the window's width, or a preview frame's (§7.3). The sections rail shows from 900px on a question with no shared content and from 1180px on one with it, and the grid button with its sheet stands in for it everywhere else; the grid button's label takes its short form below 420px (and beside shared content from 768); the drawer is 88% of the width, at most 420px; the engine's 1024px sizes (`engine-lg:`, below) follow the same source. Crossing any of them remounts nothing and keeps what is typed.
- **One centred column per page:** Home and Classes at most 960px, the test intro 720px, the result 820px, Settings 760px. No page has a side panel. In the engine the passage column is at most 640px and the question column 600px beside shared content, 720px alone.
- **Classes** are cards in a grid that fills the row, with 280px as a card's least width. A card is not a link.
- **Touch targets.** Below 1024px the student surfaces put a 44px floor on buttons, and so does the engine in a teacher's preview frame narrower than 1024px, whatever the window's width. A control the deck draws keeps the deck's size: the header's 36px ×, the 32px flag toggle, the rail's 34px squares (never below 900px), the drawer's 30 × 84px handle and 34px close button, the dialogs' 42px buttons (46px for the one button of the "you left the test" alert). The engine's Previous and Next and the grid button are 44px, and the question sheet's squares 44px below 1024px and 42px from it. An option row is at least 52px high; a cloze card's option row is 48px.
- **Dialogs** use the deck's frame: 440px (420px for the "you left the test" alert) or the width less 24px, no close button, the actions at the right; the alert has one button, as wide as the dialog. A dialog with a field sits 12% from the top below 768, so the keyboard does not cover it (DG-103).
- **The timer** is a pill centred in the header's free space. Each digit sits in a cell one zero wide, because Be Vietnam Pro has no tabular figures and the pill would otherwise change width every second. Under five minutes it takes the danger tones.
- **Text in a test.** The passage is 16px on a 1.75 line and cannot be selected, the prompt 17px, an option 15px. "Chữ lớn hơn khi làm bài" raises them to 18, 19 and 17px; the signed-in choice is an account preference mirrored in this browser; anonymous choices remain local.
- **Content keeps a light paper surface in dark mode** (DG-35): images and rich tables in the engine and on the result.

The rules below carry over from v0.43, restated in the deck's tokens, except that the shadow and radius limits follow the deck. Typography, motion, the front door, dark mode and the lime accent came with R1.

- **Neutral by default.** The deck's teal-grey scale (`--bg`, `--card`, `--muted`, `--border`, `--fg`, `--muted-fg`) and 1px borders. Cards use the deck's shadows (`shadow-card` at rest); floating surfaces go up to `shadow-lg`.
- **Primary action: the deck's charcoal `--primary` with `--primary-fg`.** Not blue, not purple, not indigo. The lime `--accent-c` (with its soft and ink tones) marks progress, counts and current states, never a primary button.
- **Semantic color only where it carries meaning:** green = correct/success, red = incorrect/error/destructive, amber = warning/time-low. Never decorative.
- **Forbidden:** decorative gradients, glassmorphism/backdrop blur, pulsing rings, glow effects, radii beyond the deck's, emoji in UI chrome.
- **Typography:** Be Vietnam Pro, self-hosted (latin, latin-ext and vietnamese subsets, 400–700, upright and italic; the CSP allows no font host). Every character the UI draws is in the loaded font faces; a symbol the font lacks is an icon (`KeyGlyph` for ⌘, ↵, ↑ and ↓), or a character it has, such as the en dash for a range. Content is shown in NFC: the server composes the text a person types before it stores it, the rich content editor composes what it writes, and a view composes what it draws, because a row saved before the server did can still be decomposed. The deck's scale: 3xs 10.5, 2xs 11, caption 11.5, xs 12, meta 12.5, sm 13, ui 13.5, base 14, body 14.5, md 15, title 16, lg 17, stat-sm 18, xl 20, stat 22, h1 24, h1-student 26, kpi-sm 28, kpi 30, display 34px. Phone text inputs stay at 16px to avoid input zoom; student touch targets follow the R3 rule above; seek tracks have a 44px hit area. `leading-relaxed` in the test view.
- **Icons:** lucide-react, 16px dense / 20px nav, consistent stroke, `aria-hidden` unless standalone.
- **Density:** admin tables dense (~40px rows). Student pages are the centred columns of the R3 rules above. The teacher's pages follow the deck's tables and cards inside the content-width rules of §8. The student test view stays spacious: one question at a time (a cloze's run is one screen), beside its shared content from 768px when it has some.
- **Action hierarchy:** resume is primary; opening an assignment's intro is secondary. Deadline pills turn amber only within 24 hours. The 320px test footer has previous as an icon, the grid button that opens the question sheet, and Next or Finish. In the Submit dialog the two buttons stay in reach while a long list of unanswered questions scrolls. Submission confirmation offers the submitted paper directly.
- **Explicit states:** single- and multiple-choice instructions identify selection behaviour without revealing the key. The save line says saved, saving, offline or failed; exhausted audio allowances explain continued playback is recorded. Login exposes class joining and a reversible password visibility toggle. Signed-in join screens identify the current account and provide a way back.
- **Motion.** The deck's keyframes, and what the shared primitives bring:
  - 150ms control feedback.
  - A 2px hover lift on cards, on pointer devices (ours; the deck changes the border instead).
  - The splash's .35s fade and its bar.
  - `qz-breath`, `qz-indet` and `qz-shimmer`: the splash and the skeletons. `qz-indet` is also the thin line under a console's bar while the next page is on its way (T-R11.17): it shows after 150ms, and stands still at full width under reduced motion. A few small placeholders keep shadcn's `animate-pulse`; spinners use Tailwind's `animate-spin` (`qz-spin` is defined and not yet used).
  - `qz-pulse`, for the live dot.
  - `qz-marquee`, only when a title overflows, paused on hover and focus.
  - The vendored primitives' enter and exit (dialog, popover, select, dropdown menu), standing in for the deck's popover entrance.
  - The test builder outline's drag-and-drop reorder slide (dnd-kit); the deck draws a drop line instead.

  Under `prefers-reduced-motion` the marquee, live dot, breath, shimmer and indeterminate bar each have a static state, not a shorter one: an ellipsis, a solid dot, a still mark, flat `--muted`, a fixed 40% bar. Everything else is cut to 0.01ms by the global reduced-motion block. Exam inputs remain stationary. No animation goes on for ever for a reader who asked for less motion, on the Landing or on a page still loading.
- **Audio player:** monochrome. A filled `--primary` play button, a thin `--secondary` track with a `--primary` fill. The engine's recording card (§11.3) is the one exception, as the deck draws it: its 6px track on `--muted` fills with the lime `--accent-c`, which marks progress. No waveform visualisation, no equaliser animation, no other colored accents.
- **Front door:** sign-in, forgot password, join and change password share the brand frame, with the brand panel from 900px, except join, which stays one column. On join, the class name is large and there is one primary button. This is the first thing a new student sees — it should look calm and legitimate, not like a marketing page, which is what the Landing is for (below).
- **Dark mode:** in scope from R1.
  - The preference is light, dark or system, stored in `localStorage['quizzivy.theme']`.
  - `web/public/boot.js` applies it before paint, since the CSP allows no inline script.
  - Components read colour tokens rather than hard-coding colours. The exceptions: the brand art, which shows its on-dark files in dark because an image cannot read a token; `GoogleMark`, in Google's own colours; and the vendored primitives in `components/ui/`, which keep their `dark:` variants.
  - Content surfaces keep a light `--paper` surface in dark mode (DG-35). The images and tables of a test and its result, a picture sent in a message and the class's QR code use it.
- **Empty states:** one short sentence + one primary action. No illustrations.
- **Vietnamese first.** Design for longer Vietnamese strings; avoid fixed-width labels.
- **Dates name their year when they need it.** A date in another year more than half a year away is written with its year ("25/11/2027"), so a close next autumn does not read as last month (T-R11.15).
- **Relative times, two forms** (D-017). A sentence (a page header, the dashboard, a notification, a card that stands alone) says when with `formatRelative` ("2 giờ trước", "hôm qua", then the date after six days). A table cell or a dense list, whose column header already names the moment, holds the bare value from `formatRelativeShort`: "vừa xong" under a minute, then minutes, hours, days to six and weeks to four ("3 ngày trước", "2 tuần trước"; "now", "3d ago", "2w ago" in English), then the date with its year. Such a cell does not wrap, is sized for "2 tuần trước", and its `<time>` carries the exact moment as its title. The test list's cards are a dense list in this sense: their "Sửa …" meta line takes the short form, with the exact moment as its title.
- **Integrity UI follows the deck** (D8, decided 2026-09-26). On the student side since R3: the red timer under five minutes, the "Bạn vừa rời trang làm bài" dialog with its eye-off tile, "Giáo viên đã được báo" past the allowance under `flag`, and the danger toast for a blocked copy or paste (§10.2). The words stay plain: no sentence a student reads says "violation" or "cheating", and the product never concludes that a student cheated. The teacher's side follows it since R4: one danger tone marks "Flagged" everywhere, and the words are as plain (§10.4).

**The landing site** (R11, §9.1). It takes the app's tokens, font and icons, and has a scale and three breakpoints of its own, because it is a page to read and not a tool.

- **Breakpoints:** 720, 960 and 1100px of the window. From 720 two columns stand side by side and the side padding goes from 18 to 28px; from 960 the header shows its links and actions in place of the menu; from 1100 the hero takes its largest title. The page is at most 1200px wide and centred, the questions and the notice 720px.
- **Type,** in pixels, from the narrow width to the wide: the hero's title 36, 48 from 720 and 56 from 1100; the notice's title 30 and 40; a section's title 28 and 38; a row's title 23 and 30; a small heading 19 and 22; the lead 16 and 18; body text 16, 15 and 14.5; notes 13.5 and 12.5. The sizes are written where they are used, in `features/landing`, and are not tokens: no page of the app may use them.
- **Controls** are 48px high in the hero, the form and the menu, and 44px on the system pages below 1024.
- **The drawn shapes and the soft tints** behind the pictures belong to the Landing alone. The tile under a drawing keeps its light tint in dark mode, because the drawing's colours are in the file. All of them are decorative: a screen reader does not meet them.

---

## 13. Database design (PostgreSQL 18)

### 13.1 Binding references

Two authorities govern all schema and query work. Where they conflict, the PostgreSQL docs win.

1. **`postgres-best-practices` agent skill** — <https://github.com/neondatabase/postgres-skills>. Install before writing any DDL:
   ```
   npx skills add neondatabase/postgres-skills
   ```
   An Agent Skill package (`skills/postgres-best-practices/SKILL.md` + `references/schema-design.md`), curated by Postgres practitioners including a PostgreSQL Core Team member. Its schema-design, indexing, and migration guidance is binding for this project.
2. **PostgreSQL 18 official documentation** — <https://www.postgresql.org/docs/18/index.html>. Version-specific behaviour is checked here, not against training-data recollection. Target **PostgreSQL 18**; do not write DDL that silently degrades on 16/17.

**Rule for the agent:** load the skill before proposing DDL or non-trivial SQL, and cite the specific docs section for any PG18-specific construct used.

### 13.2 Conventions

- Schema `app`, not `public`. `REVOKE CREATE ON SCHEMA public FROM PUBLIC`.
- Tables plural snake_case; columns snake_case; no Hungarian prefixes.
- PKs: `uuid PRIMARY KEY DEFAULT uuidv7()` — PG18's built-in time-ordered UUID avoids the B-tree fragmentation random v4 causes on insert-heavy tables. Use `uuidv4()` only where hiding creation time genuinely matters.
- `timestamptz` everywhere; never bare `timestamp`. Store UTC, render `Asia/Ho_Chi_Minh`.
- `text` over `varchar(n)` unless a real business constraint exists; enforce with `CHECK` when it does.
- Scores: `numeric(8,2)`. Never `float`.
- PG enums where the set is genuinely closed (`attempt_status`); lookup tables otherwise, such as `roles` (R2), which custom roles keep open. Adding an enum value is easy, removing one is not.
- Every FK has an explicit `ON DELETE`. Default `RESTRICT`; `CASCADE` only for true owned children.
- Every FK column used in a join or filter gets an index — Postgres does not index FKs automatically.
- `created_at timestamptz NOT NULL DEFAULT now()`; `updated_at` via trigger, not application code.
- Soft delete only where history matters (`questions`, `tests`, `media_assets`); everything else deletes for real.

### 13.3 Core tables

Sketches, not the DDL: the migrations in `Quizzivy/api` are the authority and `docs/plan/20-data-model.md` explains every table. Named only there, by its sections: a test's sections and units (§8, §19), a published version's frozen groups (§20), what a group's material binds (§18, §19), the counters of a shared recording (§21), who an assignment is for (§9), refresh tokens (§3), and the Word import's sources, runs and artifacts (§23 to §26).

```sql
CREATE SCHEMA app;

CREATE TYPE app.test_status    AS ENUM ('draft','published','archived');
CREATE TYPE app.question_type  AS ENUM ('single_choice','multiple_choice','true_false','fill_blank','short_answer');
CREATE TYPE app.attempt_status AS ENUM ('in_progress','submitted','timed_out','graded','voided');
CREATE TYPE app.media_kind     AS ENUM ('image','audio');
CREATE TYPE app.join_source    AS ENUM ('admin','join_code');

CREATE TABLE app.users (
  id            uuid PRIMARY KEY DEFAULT uuidv7(),
  email         text NOT NULL,
  full_name     text NOT NULL,
  role_id       uuid NOT NULL REFERENCES app.roles(id) ON DELETE RESTRICT,
  password_hash text,                              -- NULL = Google-only account
  must_change_password boolean NOT NULL DEFAULT false,
  disabled_at   timestamptz,
  session_epoch integer NOT NULL DEFAULT 0 CHECK (session_epoch >= 0),
  created_by    uuid REFERENCES app.users(id) ON DELETE SET NULL,  -- NULL = unknown or self-joined
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX users_email_lower_key ON app.users (lower(email));

ALTER TABLE app.users
  ADD COLUMN display_name text CHECK (char_length(btrim(display_name)) BETWEEN 1 AND 80),
  ADD COLUMN phone text CHECK (phone ~ '^[0-9+ ]{6,20}$'),
  ADD COLUMN avatar_key text,
  ADD COLUMN locale text CHECK (locale IN ('vi', 'en')),
  ADD COLUMN time_zone text CHECK (char_length(time_zone) BETWEEN 1 AND 64),
  ADD COLUMN preferences jsonb NOT NULL DEFAULT '{}'::jsonb
    CHECK (jsonb_typeof(preferences) = 'object')
    CHECK (octet_length(preferences::text) <= 8192);

CREATE TABLE app.user_identities (
  id               uuid PRIMARY KEY DEFAULT uuidv7(),
  user_id          uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  provider         text NOT NULL CHECK (provider IN ('google')),
  provider_user_id text NOT NULL,                  -- Google `sub`, immutable
  email_at_link    text NOT NULL,
  created_at       timestamptz NOT NULL DEFAULT now(),
  UNIQUE (provider, provider_user_id)
);
CREATE INDEX ON app.user_identities (user_id);
```

**Set-password links** (§5.4), from R5 (`00135_create_set_password_tokens.sql`, `docs/plan/20-data-model.md` D-55, §53):

```sql
CREATE TABLE app.set_password_tokens (
  id         uuid PRIMARY KEY DEFAULT uuidv7(),
  user_id    uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  token_hash bytea NOT NULL,                       -- SHA-256 of a 256-bit token
  purpose    text NOT NULL CHECK (purpose IN ('invite', 'reset')),
  created_by uuid REFERENCES app.users(id) ON DELETE SET NULL,
  expires_at timestamptz NOT NULL,
  used_at    timestamptz,
  revoked_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT set_password_tokens_token_hash_key UNIQUE (token_hash),
  CHECK (length(token_hash) = 32),
  CHECK (expires_at <= created_at + interval '24 hours')
);
CREATE INDEX set_password_tokens_user_idx ON app.set_password_tokens (user_id);
```

A link is used by one `UPDATE … SET used_at` that names the hash and finds it unused, unrevoked and unexpired, so two submits of one link set the password once. `used_at`, `revoked_at` and expiry read alike to the lookup. The app role may read, insert and update a link, and the table stores no secret a reader could present.

**Activity** (§5.7, DG-54), from R5. `00131_add_users_activity.sql` adds four nullable columns to `users`: `last_active_at`, `last_sign_in_at`, `last_sign_in_method` (`CHECK IN ('password','google','set_password_link')`) and `password_changed_at`. It backfills `last_sign_in_at` and `last_active_at` from the newest refresh token, attempt start and audit entry as actor, with the `updated_at` trigger off, so an account used before R5 does not read as never signed in. `00132_create_user_activity_days.sql` adds `user_activity_days(user_id, day)`, primary key `(user_id, day)`, `user_id` cascading with the user and an index on `day`: one row for each local day in `APP_TIMEZONE` on which the user made an authenticated request, which the Admin's chart counts (§13.8). `00138_index_users_search.sql` adds `users_search_trgm_idx`, a gin trigram index on `app.immutable_unaccent(lower(full_name || ' ' || email))`, the expression the Users search compares, and ends with `ANALYZE app.users`.

**Email** (R5, `00128_create_email_outbox.sql`, `docs/plan/20-data-model.md` §49). `email_outbox` holds every message the app sends: the recipient (`to_user_id`, set NULL with the user, and `to_address`), a `template` key, the `locale`, `params` (an object of at most 4096 bytes), an optional `secret_ciphertext`, a unique `dedupe_key`, `deliver_after`, `attempts` (at most 10), the last error's code, the provider's id and `sent_at` or `failed_at`, never both. The template list is the code's, not a check, so a new template needs no migration. A secret, a set-password token, is sealed with AES-256-GCM under a key derived from `SECRETS_KEY` with the row id as additional data, and is erased in the statement that marks the row sent or failed. A message is written in the transaction of the change that causes it; the dispatcher, in the API and in the worker, claims rows `FOR UPDATE SKIP LOCKED` under advisory lock `(73819, 43)` and keeps to the emails-per-day and emails-per-month limits (§5.6) of the local day and month, holding the rest until the next one; a student's fourth notification email of one of their own days is held as `digest` (`00209`, T-V11.14) and closed by the one email of the next morning that lists it; a row whose `expires_at` (`00143`) has passed is failed with code `expired` and its secret erased instead of sent. A dispatcher runs a pass at start-up, when its own process queues a message, when the earliest pending row falls due, and at least once a minute (R7), so a row another process queued, such as the maintenance console's decision email, waits a minute at most.

**User imports** (§5.7, R5; `00136_create_user_import_jobs.sql`, `00137_create_user_import_rows.sql`, `docs/plan/20-data-model.md` §54). `user_import_jobs` is one row per import: its creator (cascading), the caller's `request_id` (unique per creator, so a repeated request finds the first job), the file's name and format (`csv` or `xlsx`, the text never stored), the default role, the delivery (`email_link` or `sheet`), the status (`queued`, `running`, `done`, `failed` with an `error_code`), 1 to 2,000 rows with their counts, at most three claims, and for a sheet its expiry and the moment it was downloaded. `user_import_rows` holds the accepted rows, `(job_id, ordinal)`, with the name, address, role, class (set NULL with the class), the outcome (`pending`, `created`, `skipped_exists`), the account made and, for a sheet, the sealed temporary password, which only a `created` row may hold.

**Data exports** (§15, R5; `00134_create_data_exports.sql`). `data_exports` is one row per request: the requester (cascading), `include_answers`, the status (`queued`, `running`, `ready`, `failed`, `expired`), at most three claims, the object's key and size, an error code for a failed one, the times, and `downloaded_at` with `downloads` (0 to 3). A partial unique index on `(true) WHERE status IN ('queued','running')` allows one export in progress in the whole centre. The ZIP lies in the private import bucket for 24 hours; the daily housekeeping then deletes it and marks the row `expired`, which stays.

**Avatar sweeps** (R5, `00140_create_avatar_sweeps.sql`, D-050). `avatar_sweeps(user_id, swept_at)` records the anonymised accounts whose profile photo objects the daily housekeeping removed, once the prefix is empty; the app role may read and add rows and has no `UPDATE` or `DELETE`.

**Retention** (R5, D16, `docs/plan/20-data-model.md` §55). The centre's three choices (§5.6) are applied every night by `cmd/maintenance retention-sweep`, run under its own role (§13.5) by a timer on the server at 03:00 in Ho Chi Minh City. It removes something only while the server's `RETENTION_SWEEP_ENABLED` is `true` and is a dry run otherwise, and a run that fails sends the operator an email. With `keep_answers_months` set, an attempt that has ended and whose assignment closed for that student before the cutoff has each answer's `payload` replaced by `{"removed": true}`: its scores, comments and grader stay, its late answers (T-V11.2) are removed the same way, an attempt in progress is never touched, and the read paths show the answer as removed (`answerRemoved`, §15). Focus-loss events go once both their receipt and the student's close are older than `keep_focus_events_months`. With `anonymise_disabled_after_months` set, an account disabled before the cutoff is anonymised whatever its role, unless it owns a class or content or has an attempt in progress. Every comparison is a strict `<` on a UTC cutoff, every batch writes an audit entry with no actor, and under the defaults (answers kept for ever, focus-loss events 13 months, accounts never anonymised) it removes only focus-loss events. `getRetentionImpact` counts what tonight's run would do with the sweep's own queries (`shared/retention`). The same run deletes consultation requests 12 months after they were made, which is what the notice promises and not one of the three choices (below).

**Consultation requests** (R11, D18, D-71; `00156`, `00157`, `docs/plan/20-data-model.md` §61). `leads(id, full_name, phone_digits, interests, course_for, call_time, locale, privacy_notice_version, consented_at, status, note, handled_by, handled_at, created_at, updated_at)` holds what the landing site's form sent: personal data of a person with no account, given with consent for one purpose, a call back. It has no column for an IP address or a device, and a test pins the column list, so adding one takes a decision. The phone number is kept as its 9 to 15 digits, so one number written two ways is one value. The request and one email per recipient are written in one transaction, under an advisory lock on the number that also counts its requests of the last 24 hours. `organization_settings.lead_recipients` holds at most five addresses. The sweep deletes a request 12 months after `created_at`, with one audit row per batch and nothing of the person in it, and an Admin deletes one sooner on request.

**Roles and permissions** (§5, plan 70 §4), from R2:

```sql
CREATE TABLE app.permissions (
  key       text PRIMARY KEY,                      -- 'content.tests.write', ...
  group_key text NOT NULL CHECK (group_key IN ('content','teaching','people','system')),
  ordinal   smallint NOT NULL CHECK (ordinal > 0),
  in_matrix boolean NOT NULL,                      -- false for the four hidden keys
  UNIQUE (group_key, ordinal)
);

CREATE TABLE app.roles (
  id          uuid PRIMARY KEY DEFAULT uuidv7(),
  builtin_key text UNIQUE CHECK (builtin_key IN ('admin','teacher','assistant','student')),
  name        text NOT NULL CHECK (length(btrim(name)) BETWEEN 1 AND 60),
  description text NOT NULL DEFAULT '' CHECK (length(description) <= 300),
  icon        text NOT NULL,                       -- one of the Edit role dialog's twelve
  color       text NOT NULL,                       -- one of its seven card colours
  copied_from uuid REFERENCES app.roles(id) ON DELETE SET NULL,
  revision    bigint NOT NULL DEFAULT 1 CHECK (revision > 0),
  created_by  uuid REFERENCES app.users(id) ON DELETE SET NULL,
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX roles_name_lower_key ON app.roles (lower(name));

CREATE TABLE app.role_permissions (
  role_id        uuid NOT NULL REFERENCES app.roles(id) ON DELETE CASCADE,
  permission_key text NOT NULL REFERENCES app.permissions(key) ON DELETE RESTRICT,
  PRIMARY KEY (role_id, permission_key)
);
```

`permissions` is plan 70 §4.1's catalogue. A migration writes the catalogue, the four built-in roles and their grants (`docs/plan/20-data-model.md` D-21). A custom role has no `builtin_key`, and no role's `builtin_key` changes. The Admin stores no grant but `learning.take_tests`: it holds every other key as the wildcard. Triggers refuse a hidden key for any role and keep `learning.take_tests` on the built-in Student, and every grant change bumps the role's `revision`. The view `app.student_like_roles` is the one definition of a strict student target (§5.4): the built-in Student, or a custom role holding nothing but `learning.take_tests`.

`users.role_id` replaced `users.role`. Migration 00105 (T-R3.1) validated its `NOT NULL` and dropped `role`, its index, `app.user_role` and the trigger that kept the two in step for the v0.7.0 binary. The trigger `users_last_admin` refuses a demotion, disable or delete that would leave no active Admin. An access token carries the user's `session_epoch`, and a token below the stored value is refused; a disable, a staff password reset and, since R5, every Admin write that ends access and the use of a set-password link bump it (§5.2, §5.7). `created_by` names the staff member who created the account; it is NULL for an account older than R2 and for a Google self-join. Details: `docs/plan/20-data-model.md` §29–§30.

**Classes and join codes** (§6):

```sql
CREATE TABLE app.classes (
  id                uuid PRIMARY KEY DEFAULT uuidv7(),
  name              text NOT NULL,
  description       text,
  schedule_label    text CHECK (char_length(schedule_label) BETWEEN 1 AND 120),
  room              text CHECK (char_length(room) BETWEEN 1 AND 60),
  self_join_enabled boolean NOT NULL DEFAULT true,
  teacher_id        uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE app.class_join_codes (
  id              uuid PRIMARY KEY DEFAULT uuidv7(),
  class_id        uuid NOT NULL REFERENCES app.classes(id) ON DELETE CASCADE,
  code_hash       bytea NOT NULL,                  -- 1: sha256(normalized code); 2: HMAC-SHA256
  code_ciphertext bytea CHECK (code_ciphertext IS NULL OR length(code_ciphertext) = 36),
  key_id          smallint CHECK (key_id IS NULL OR key_id <> 0),
  lookup_scheme   smallint NOT NULL DEFAULT 1 CHECK (lookup_scheme IN (1, 2)),
  code_hint       text NOT NULL,                   -- last 4 chars, for the teacher's display
  expires_at      timestamptz NOT NULL,
  max_uses        integer CHECK (max_uses IS NULL OR max_uses > 0),
  uses_count      integer NOT NULL DEFAULT 0,
  revoked_at      timestamptz,
  created_by      uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at      timestamptz NOT NULL DEFAULT now(),
  UNIQUE (code_hash),
  CHECK ((lookup_scheme = 2) = (code_ciphertext IS NOT NULL)
     AND (lookup_scheme = 2) = (key_id IS NOT NULL)),
  CONSTRAINT class_join_codes_live_encrypted       -- 00141, R5
    CHECK (revoked_at IS NOT NULL OR code_ciphertext IS NOT NULL)
);
-- one active code per class
CREATE UNIQUE INDEX class_join_codes_one_active
  ON app.class_join_codes (class_id)
  WHERE revoked_at IS NULL;

CREATE TABLE app.class_members (
  class_id   uuid NOT NULL REFERENCES app.classes(id) ON DELETE CASCADE,
  user_id    uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  joined_via app.join_source NOT NULL,
  joined_at  timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (class_id, user_id)
);
CREATE INDEX ON app.class_members (user_id);
```

The code is stored encrypted, so it can be read back for its teacher and for admins (D5). A code issued from v0.8.0 on is a scheme-2 row: `code_ciphertext` holds a 12-byte nonce, the 8-byte code and a 16-byte AES-256-GCM tag, sealed under `JOIN_CODE_KEY` with the class and code ids as additional data; `key_id` is the 16-bit id derived from that key; and `code_hash` is the HMAC-SHA256 of the normalized code under a lookup key derived from it. The key never reaches the database, so a dump does not hand over class access. A code issued before v0.8.0 is a scheme-1 row: its SHA-256 and no ciphertext. It redeemed and could not be read back; v0.10.0 replaced every live one at start-up with a scheme-2 code (§6.1, D5). R5 removed the scheme-1 lookup (T-R5.1): `00141_require_encrypted_join_codes.sql` refuses to run while a live scheme-1 row remains, revokes an expired one at its expiry, and adds `class_join_codes_live_encrypted`, so a code that is not revoked has a ciphertext. A revoked scheme-1 row stays as history and redeems nothing. `code_hash` under the keyed lookup is the only lookup path (§6.5). Key derivation and rotation: §6.1 and `docs/plan/20-data-model.md` §33.

**Media** (§11):

```sql
CREATE TABLE app.media_assets (
  id                uuid PRIMARY KEY DEFAULT uuidv7(),
  kind              app.media_kind NOT NULL,
  storage_key       text NOT NULL UNIQUE,          -- R2 object key; immutable
  mime_type         text NOT NULL,
  bytes             bigint NOT NULL,
  duration_ms       integer CHECK (duration_ms IS NULL OR duration_ms > 0),
  original_filename text NOT NULL,
  display_name      text CHECK (char_length(display_name) BETWEEN 1 AND 200 AND display_name ~ '\S'),  -- NULL: the library shows original_filename; D-29
  default_max_plays smallint CHECK (default_max_plays IS NULL
                      OR (default_max_plays BETWEEN 0 AND 3 AND kind = 'audio')),  -- 0 is unlimited; D-29
  replaced_by       uuid REFERENCES app.media_assets(id) ON DELETE SET NULL CHECK (replaced_by <> id),  -- the successor of a replaced file; D-29
  width             integer,                       -- an image's pixels, both or neither; D-29
  height            integer,
  checksum_sha256   bytea NOT NULL,                -- dedupe identical re-uploads
  uploaded_by       uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  owner_id          uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at        timestamptz NOT NULL DEFAULT now(),
  deleted_at        timestamptz,
  unreferenced_at   timestamptz,                   -- when a deleted or replaced file was last seen named by nothing; its object goes seven days on; F-68
  purged_at         timestamptz,                   -- when the sweep removed its object; the row stays; F-68
  CONSTRAINT media_assets_purged_check CHECK (purged_at IS NULL OR unreferenced_at IS NOT NULL),
  CHECK (kind <> 'audio' OR duration_ms IS NOT NULL),
  CONSTRAINT media_assets_bytes_by_kind
    CHECK (bytes > 0 AND bytes <= CASE WHEN kind = 'audio' THEN 52428800 ELSE 10485760 END),
  CONSTRAINT media_assets_dimensions_paired CHECK ((width IS NULL) = (height IS NULL)),
  CONSTRAINT media_assets_dimensions_positive CHECK (width > 0 AND height > 0),
  CONSTRAINT media_assets_dimensions_image_only CHECK (width IS NULL OR kind = 'image')
);
CREATE INDEX ON app.media_assets (kind, created_at DESC);
```

The library's fields are R4's (migrations 00082 to 00084, D-29). `display_name` is what the library shows and renaming changes it alone; `original_filename` and the stored object never change. `default_max_plays` is an audio file's default play limit, 0 to 3 with 0 unlimited, which the editor starts a question's own limit from and which changes no question. `replaced_by` is set on the old row when a file is replaced: that row stays, because published versions still reference it, and it leaves the library list and the owner's quota (§11.1). `width` and `height` are read from an image's header at upload, so a row stored before 00083 has none. The size limit depends on the kind, 50 MiB for audio and 10 MiB for an image. One owner's library may hold `MEDIA_OWNER_QUOTA_MIB` (5 GiB by default), counting the files in it and the deleted or replaced files that something still names; the writers of one library take advisory lock `(73820, hashtext(owner))` before they sum it (`docs/plan/20-data-model.md` §28). `unreferenced_at` and `purged_at` are the retention of a file that left the library (§11.2; migrations 00111 to 00113, `docs/plan/20-data-model.md` §45): a row that names a purged file is refused by a trigger on the six tables that name a file, and one that names a file waiting for its removal clears the date.

**Question bank** — normalize; do not stuff options into `jsonb`. Options and blanks are ordered, queried, and graded against.

Migration `00032_add_option_content.sql` adds nullable `content jsonb` to
`question_options` and `test_version_options` for the bounded inline AST only.
Option identity, order, text and correctness stay relational. No grading key is
placed in the AST, and no legacy row is rewritten. Read-compatible binaries are
the rollback floor after rich writes; rolling back the migration discards rich
formatting and is only a pre-rollout development operation.

Migration `00033_add_question_content.sql` adds nullable `prompt_content jsonb`
and `explanation_content jsonb` to `questions` and `test_version_questions`.
These columns hold the bounded prose AST from §7.1; companion strings remain
exact plain projections. Migration `00034_add_question_gap_bindings.sql` enables
rich fill-blank prompts and adds nullable, question-scoped unique `gap_id` to
`question_blanks` and `test_version_blanks`. Null identifies legacy Markdown.
Bank copies and restored drafts remap gap identities and answer bindings together;
snapshots freeze them. Answer submissions remain keyed by frozen blank UUID.
Down refuses existing rich fill-blank rows instead of silently discarding bindings.
No legacy rows are rewritten, no grading keys move, and the same read-compatible rollback floor
applies after prose writes.

Migrations `00114` to `00117` (D4, T-D4.13) add the pause rule of §11.1, one column each. `questions.audio_allow_pause` and `test_version_questions.audio_allow_pause` are nullable `boolean`s with no default, no backfill and `CHECK (audio_allow_pause IS NULL OR media_asset_kind IS NOT DISTINCT FROM 'audio')`, and every reader takes `COALESCE(…, true)`. They are nullable because the previous binary inserts these rows during a rolling deploy and writes no value, and because `questions_audio_policy_iff_audio` is a biconditional over the other two policy columns, which this column therefore stays out of. `group_recordings.allow_pause` and `test_version_group_recordings.allow_pause` are `boolean NOT NULL DEFAULT true`: a recording always has its whole policy, and a constant default is stored without a rewrite. None of the four rewrites or indexes a populated table.

**Question types (R6, `00145` to `00154`, `docs/plan/20-data-model.md` §58 to §60).** Every change is additive. `app.question_type` gains `tfng`, `matching` and `essay` (`00145`). `questions` and `test_version_questions` gain `select_count smallint` (a multiple choice only, 2 to 7; `00146`), `max_words smallint` (a short answer only, 1 to 100; `00147`) and `match_allow_reuse boolean` (set exactly on a matching question; `00152`); a sample answer is allowed on an essay too (`00148`), and a `tfng` or `matching` group member keeps its options in order (`fixed`, `00149`). New tables, each with a frozen copy whose `UPDATE` is revoked from the app role: `question_rubric_criteria` / `test_version_rubric_criteria` (an essay's criteria, ordinal and label of 1 to 80 characters; `00150`), `question_match_items` / `test_version_match_items` (an item's text and the option that answers it, by a composite FK onto the question's own options, `NO ACTION`; `00152`, after `00151` builds the unique `(question_id, id)` indexes on both option tables `CONCURRENTLY`), and `question_media_references` / `test_version_question_media_references` (each asset an image or audio block in a prompt or explanation names, by `field`; `00154`). `attempt_answers.band numeric(3,1)` holds an essay's band beside its `manual_score`, and `attempt_answer_criteria (attempt_id, question_id, criterion_id, band)` its criteria's bands, the criterion by a composite FK onto the frozen criterion of the same question (`00153`). Every Down refuses while a row needs what its Up added. The type rules (three `tfng` options, matching's bounds, at most six criteria) are the bank's validation and the publish check, not CHECKs.

```sql
CREATE TABLE app.questions (
  id              uuid PRIMARY KEY DEFAULT uuidv7(),
  type            app.question_type NOT NULL,
  prompt          text NOT NULL,
  media_asset_id  uuid REFERENCES app.media_assets(id) ON DELETE RESTRICT,
  media_alt       text CHECK (char_length(media_alt) BETWEEN 1 AND 1000),  -- image only; D-33
  audio_max_plays integer CHECK (audio_max_plays IS NULL OR audio_max_plays > 0),
  audio_allow_seek boolean NOT NULL DEFAULT false,
  audio_show_transcript_after boolean NOT NULL DEFAULT true,
  audio_allow_pause boolean,                       -- D4: NULL reads as true; audio only (00114)
  transcript      text,
  points          numeric(8,2) NOT NULL CHECK (points > 0),
  explanation     text,
  sample_answer   text,                            -- OQ-4; admin-only, never in a student payload
  tags            text[] NOT NULL DEFAULT '{}',
  level           text CHECK (level IN ('pre_a1','a1','a2','b1','b2','c1','c2')),  -- D-31
  skill           text CHECK (skill IN ('grammar','vocabulary','reading','listening','writing','speaking')),  -- D-31
  created_by      uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  owner_id        uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  deleted_at      timestamptz
);
CREATE INDEX ON app.questions USING gin (tags);
CREATE INDEX ON app.questions USING gin (to_tsvector('simple', prompt));
CREATE INDEX ON app.questions (media_asset_id) WHERE media_asset_id IS NOT NULL;

CREATE TABLE app.question_options (
  id          uuid PRIMARY KEY DEFAULT uuidv7(),
  question_id uuid NOT NULL REFERENCES app.questions(id) ON DELETE CASCADE,
  ordinal     smallint NOT NULL,
  text        text NOT NULL,
  is_correct  boolean NOT NULL DEFAULT false,
  UNIQUE (question_id, ordinal)
);
```

`question_blanks` and `question_blank_answers` mirror this for `fill_blank`.

**Tests and versioning** — the load-bearing decision. On publish, snapshot resolved content into version tables so editing a test can never mutate an in-flight or historical attempt:

```
tests(id, title, description, status, current_version, last_published_version, owner_id, ...)
test_versions(id, test_id, version, published_at, total_points, change_note, UNIQUE(test_id, version))
test_version_sections(id, test_version_id, ordinal, title, instructions)
test_version_questions(id, test_version_section_id, ordinal, source_question_id,
                       type, prompt, media_asset_id, media_alt, audio_max_plays, audio_allow_seek,
                       audio_show_transcript_after, audio_allow_pause, transcript, points, explanation,
                       sample_answer, level, skill)
test_version_options(id, test_version_question_id, ordinal, text, is_correct)
test_version_blanks / test_version_blank_answers
```

`test_versions.change_note` is the teacher's note at publish, 1 to 200 characters, NULL when none (the command stores NULL for a blank one; D-32). `level` and `skill` (R4, D-31) are a question's optional CEFR level and skill, closed sets with no backfill; publish freezes both with the question, so a later bank edit never changes a version. Authoring accepts at most eight options for a choice question, but a stored question, a copy, a publish and a restore keep a longer array exactly as it was.

Snapshotting into **normalized rows** rather than one `jsonb` blob keeps per-question analytics a plain SQL query later. `source_question_id` preserves the bank link without coupling to it. `media_asset_id` points at the same immutable asset — the file is never copied.

**Ownership** (D3), from R2. `tests`, `questions`, `question_groups` and `media_assets` carry `owner_id`, and `classes` carries `teacher_id`. Each is `NOT NULL REFERENCES app.users ON DELETE RESTRICT` and names the teacher the row belongs to. `created_by` (`uploaded_by` for media) stays the provenance, so a transfer moves the owner without rewriting who made the row (`docs/plan/20-data-model.md` D-22). `classes` has no `created_by`; the backfill gave every existing class the oldest active Admin, the teacher v0.7.0 showed (D-23). Assignments and Word imports belong to their `created_by`. Migration 00106 (T-R3.2) validated the `NOT NULL` of every owner column, which R2 had added `NOT VALID`, and dropped the triggers that filled them for the v0.7.0 binary's inserts, so an insert that omits an owner fails. Repositories scope every read and write to what the caller reaches, and another teacher's row answers as a missing one does (plan 70 §4.2). Details: `docs/plan/20-data-model.md` §31–§32.

**Per-student overrides** (R4). `assignment_student_overrides(assignment_id, student_id, closes_at, duration_minutes, extra_attempts, reason, created_by, created_at, updated_at)`, primary key `(assignment_id, student_id)`, both foreign keys `ON DELETE CASCADE`, `created_by` `ON DELETE SET NULL`. `closes_at` and `duration_minutes` are nullable and `extra_attempts` defaults to 0; a check requires at least one of the three to change something. A student's close is `greatest(least(closed_at, closes_at), override.closes_at)`: an override only ever lengthens, and one that reaches past an early close lifts it for that student alone. `shared/schedule` holds that rule as SQL and in Go, and the join that reads it. Under a flexible assignment (F1) an override's `duration_minutes` is stored and not applied; its later close is the student's deadline.

**Assignment options** (R4, D-34, D-35). `assignments` gains `review_release` (`on_submit` or `after_close`, default `on_submit`), `review_show_class_average` (default false) and a nullable `student_note`, 1 to 500 characters once trimmed of the whitespace JavaScript's `trim()` removes (the command stores NULL for a note that is blank by that rule, so the check never meets an empty string). The defaults are constants, so nothing is rewritten and the previous release's insert keeps its meaning. An assignment still has no `status` column: its status is a function of its window (D-18), and `shared/schedule` holds that rule once for every reader.

**An attempt in progress follows its window** (R4). `extendAssignment`, `updateAssignment` (a later close), `reopenAssignment` and `setStudentOverrides` set the deadline of each attempt in progress to the earlier of its start plus its student's time limit and its student's close (under a flexible assignment, F1, its student's close), in the transaction that changed the window, and only where that is later than the deadline the attempt has (`schedule.RecomputeDeadlines`). A deadline never moves earlier: removing an override, a shorter time limit or close, and closing early leave a running attempt where it is, and so does an attempt whose deadline has passed on the database's clock, which is over whether or not it has been swept and is not revived. A deadline a maintenance window pushed past the rule stays. So under flexible an early close never cuts an attempt in progress: it keeps the deadline it has: its student's close as it stood before the early close, after any extension, reopening or override, or later where a maintenance window or `extendAttempt` moved it. Each attempt moved is audited as `attempt.extended` with the old and new deadline and the cause, and an override moves only the attempts of the students it names. Under flexible (F1) the recompute then moves each attempt in progress it covers through every maintenance window already scheduled ahead, as scheduling that window would have (§13.9), each move audited apart with the reason `maintenance` and the window's id; the count it returns is of attempts moved, each once. The writers take the assignment row and then its attempts, each attempt locked as it is read, so a concurrent submit, expiry or resume of the same attempt finishes before the deadline moves or sees the new one. An attempt starts under the window as it stands when it commits: a start racing an extension stores the extended deadline, or is itself lengthened by the extension, whichever commits first.

**Assignment modes and time on the paper** (F1, `00174`, `docs/plan/20-data-model.md` §67, D-81). `assignments.mode` is `app.assignment_mode` (`strict`, `flexible`), `NOT NULL DEFAULT 'strict'`: the default is a constant, so no row is rewritten, and the v0.14.0 binary's insert, which names no mode, writes strict. `duration_minutes` and the integrity columns stay `NOT NULL` and are stored, unapplied, under flexible. A start's deadline is `schedule.Mode.Deadline`, the earlier of the start plus the student's time limit and the student's close under strict and the close under flexible, and `schedule.DeadlineOf` is the same rule in SQL. `attempts.active_ms bigint` (`CHECK (active_ms >= 0)`) and `attempts.active_reported_at timestamptz` hold time on the paper and the moment of the session's last report (§10.6), both NULL for a row from before F1 or one the v0.14.0 binary inserted, which stays unmeasured; a start writes `0` and its start time, and a resume moves `active_reported_at` to its time. The Down refuses while a flexible assignment exists.

**Gradebook settings** (R9, `00181`, `docs/plan/20-data-model.md` §70, D-87). `assignments.gradebook_category text NOT NULL DEFAULT 'test'` (`test` or `homework`) and `assignments.gradebook_weight smallint NOT NULL DEFAULT 10` (0 to 100), each check added `NOT VALID` and validated in the same file. The weight is the source of truth, and a category's share of a term is derived from the weights, never stored, so the two cannot disagree. The defaults are constants, so no row is rewritten, every assignment made before R9 reads "test, weight 10", and the v0.15.x binary's insert, which names neither column, writes them during the rolling deploy: no fill trigger. The Down drops both columns and refuses nothing. R9's reads (the gradebook, its export, Reports and Grades) add no table: the `gradebook` module reads the attempts, assignments, classes, terms, attendance marks and activity days other modules write, and writes nothing.

**Notifications** (R4, D-28). `notifications(id, user_id, kind, params, target, dedupe_key, created_at, updated_at, read_at)` holds what the app tells one user; `user_id` cascades with the user. `kind` is a dotted key of at most 64 characters, checked by pattern and not an enum, so a release adds a kind without a migration; `params` is a JSON object of at most 4096 bytes and `target` NULL or an object of at most 1024 bytes. No sentence is stored: the reader's console words the item from `kind` and `params`, and a name in `params` is a copy taken when the row was written. `UNIQUE (user_id, dedupe_key)` is how a second notice about the same thing merges into the row the user already holds. A row is kept 180 days from when it was first written; a daily job deletes older ones. `notification_preferences(user_id, event, in_app, email, updated_at)`, primary key `(user_id, event)`, holds the switches a user has saved for the governed events, eleven since v1.1 (`message.received` and `summary.weekly` joined R4's five in R7, `00162` and `00170`, `practice.reminder` in R10, `00198`, and `assignment.opened`, `session.changed` and `content.shared` in v1.1, `00206`, which gave a saved `assignment.due_soon` to `assignment.opened` too); a missing row is the default. Since R7 `email` sends email (`docs/plan/20-data-model.md` §64): a teacher's default is email for a flag, a new message and the weekly summary, and a student's `email` always equals `in_app`, one switch for both channels (DG-82). `00171` gave the rows saved before R7, which R4 had stored with `email = false`, the deck's email. A message item is one row per reader per thread (`msg:{conversation}`), rewritten with a new id and `created_at` at each new message while the thread stays unread, so it moves to the top and its 180 days start again.

**Sharing** (R7, D4; `00159` to `00161`, `docs/plan/20-data-model.md` §62). `question_sets(id, owner_id, name, description, created_by, updated_by, created_at, updated_at, deleted_at)` is a named selection of the owner's standalone bank questions, soft-deleted (the app role has no `DELETE`); `question_set_items(set_id, question_id, ordinal, added_by, added_at)`, primary key `(set_id, question_id)` and a deferrable unique ordinal, holds references, not copies, and a held question cannot be purged. `content_shares(id, kind, test_id, question_set_id, grantee_id, access, granted_by, message, created_at, updated_at)` is one grant: `kind` is `test` or `question_set` and exactly the matching nullable foreign key is set (each cascading with its resource), `access` is `use` or `edit`, unique per resource and grantee, and no owner is stored: the owner is the resource's current owner. `tests.updated_by` and `questions.updated_by` (nullable, set NULL with the user) record the last writer, which a stale-write answer names.

**Messages** (R7, D17; `00163` to `00169` and F2's `00180`, `docs/plan/20-data-model.md` §63 and §69). `conversations(id, kind, class_id, staff_id, student_id, colleague_low_id, colleague_high_id, created_at, last_message_at)` is a class channel (`class_id` alone), a direct thread (`staff_id` and `student_id`, two different accounts) or, since F2, a colleague thread (`kind = 'colleague'`, `colleague_low_id` and `colleague_high_id` alone, two staff accounts with the smaller uuid first), one per class and one per pair, created by the first post; each kind's columns are held by a check, and `00180`'s Down refuses while a colleague thread exists (D-86). `messages(id, conversation_id, sender_id, client_id, body, attachment_id, created_at)` holds a trimmed body of 1 to 4000 characters, a file or both; `(sender_id, client_id)` is unique, so a retried send is one message; the app role can neither update nor delete one. `message_attachments` holds a staff member's sniffed file (PDF, DOCX, DOC, PNG, JPEG, MP3, M4A; 1 B to 20 MiB; a name of at most 200 characters; its SHA-256), unsent until a message names it, and swept after 24 hours unsent with its preview. Since `00182` (DG-234, `docs/plan/20-data-model.md` §71, D-88) a PNG or JPEG also holds its preview: `preview_key` (unique, `messages/{id}-preview.jpg`), `preview_width` and `preview_height` (1 to 640, the three together) and `preview_tried`, set once the server has tried, by the upload or by the housekeeping's backfill; a picture it could not decode stays tried with no preview, and a file that is not a picture is never tried. `conversation_reads(conversation_id, user_id, last_read_message_id, read_at)` is each reader's pointer, which only moves forward. `messaging_ties(staff_id, student_id, since)` records who has taught whom, filled at migration from today's members and the enrolment audit rows, written by every enrolment and change of teacher in the same transaction (since `00179`, R8, by the binary alone: the deferred fill triggers `00167` added for the R6 binary are gone) and never removed when a student leaves; it tells a former student and a former teacher apart from someone the other never taught, and since F2 it no longer decides who may be written to. Every key from a conversation or a message is `RESTRICT`, so a class with posts or an account with a thread is not hard-deleted (`referencedBy: messages`).

**Email suppressions** (R7, `00172`, `docs/plan/20-data-model.md` §65). `email_suppressions(address, reason, provider_event_id, created_at)` lists the addresses no mail goes to: the address lower-cased and trimmed is the primary key, `reason` is `bounced` or `complained`, and the delivery's `svix-id` is unique, so a replayed event changes nothing. Only the signed webhook writes it, and only for an address an outbox row or an account holds. The dispatcher closes every due message to a listed address as failed with `SUPPRESSED` before it claims. Notification emails (R7) are outbox rows whose params hold ids only, read by the template's Preparer when the row is sent, which closes a row that is no longer true as `SKIPPED`.

**Timetable** (R8, DG-92, DG-93; `00175` to `00178`, `docs/plan/20-data-model.md` §68). `terms(id, name, starts_on, ends_on, created_by, created_at, updated_at)` is the centre's terms: a name of 1 to 60 characters and two inclusive dates, never overlapping, which `terms_no_overlap EXCLUDE USING gist (daterange(starts_on, ends_on, '[]') WITH &&)` holds in the database, so two admins saving at once cannot both win (D-84). `class_session_series(id, class_id, weekday, start_time, duration_minutes, room, starts_on, ends_on, time_zone, created_by, created_at, updated_at)` is a class's weekly session: an ISO weekday, a wall-clock start, 15 to 480 minutes, a room of 1 to 60 characters or none, a first date and a last one (none for open-ended, at most 731 days after the first), and the zone of the teacher who made it (O-R8.4). `class_sessions(id, class_id, series_id, series_date, starts_at, duration_minutes, room, note, cancelled_at, created_by, created_at, updated_at)` holds a one-off session (no `series_id`), a per-date change to an occurrence (moved, another room, a note of 1 to 200 characters, cancelled), or an occurrence that has attendance; `series_date` keeps the occurrence's scheduled date when it moves, `UNIQUE (series_id, series_date)` names it, and the composite key `(series_id, class_id)` keeps it in its series' class. **A series occurrence has no row until a write needs one** (D-82): occurrences are computed for the range a screen asks for, reads never write, and a write to an occurrence with no row creates it in the same transaction. Its id in the API is `{seriesId}.{yyyymmdd}`, a one-off's is its uuid (D-83). `attendance_marks(session_id, student_id, status, marked_by, marked_at, note)`, primary key `(session_id, student_id)`, is `present`, `late` or `absent`, with a note of 1 to 500 characters; unmarked is the absence of a row, and unmarking deletes it. A class's series and sessions cascade with it, and every key of a mark is `RESTRICT`, so a class with attendance and a user with a mark are not hard-deleted (`referencedBy: attendance`, D-85); on PostgreSQL 18 such a key refuses as `23001 restrict_violation`, not `23503`. A session of an archived class that starts at or after `archived_at` is left out of every read and write; nothing is deleted, so restoring the class brings it back. `class_session_notices(id, class_id, opened_at, entries, authors, created_at, updated_at)` (`00208`, T-V11.4) is what a class was told about its sessions: the changes of ten minutes, one entry for each session or series, with what the class knew before and what holds now. A row is written in the transaction of the change, under the class row's lock, goes with its class, and is deleted when the class's next notice opens.

**Learn** (R10, D-89 to D-93; `00183` to `00205`, `docs/plan/20-data-model.md` §62 and §72 to §74). `word_lists` and `words` are a teacher's lists, soft-deleted and deleted outright; a term is in a list once, whatever its case. `flashcard_assignments` gives a list to a class with its daily number of new words and its reminder. `word_reviews`, one row per student and word, holds the schedule (§7.4) and no history; `practice_days` holds one row per student and day. `courses`, `course_units` and `course_lessons` are a teacher's courses: a check per kind says what a lesson may hold, and what a published one must. `course_lesson_media_references` lists the files a lesson's text shows. `course_classes` gives a course to a class with its start day and pace, and `started_units` keeps open what had opened. `lesson_progress` holds the lessons finished, which the app role can only add to. `assignments.course_lesson_id` marks the assignment that delivers a test lesson, one per lesson and teacher. A class's deletion takes its assignments of lists and courses, and leaves what its students did.

**Word imports** (R4, D-40, D-41; the tables are `docs/plan/20-data-model.md` §23 to §26). `word_import_drafts` gains nullable `open_action_count` and `open_confirm_count` (integers, not negative), written with the review body in the same statement, which the import history reads without parsing the body; NULL is a draft not yet assessed, not zero. `word_import_sources.format` admits `text`, and `characters` (1 to 100000) is non-null exactly for a text source (§16).

**Assignments and attempts:**

```sql
CREATE TABLE app.attempts (
  id              uuid PRIMARY KEY DEFAULT uuidv7(),
  assignment_id   uuid NOT NULL REFERENCES app.assignments(id) ON DELETE RESTRICT,
  test_version_id uuid NOT NULL REFERENCES app.test_versions(id) ON DELETE RESTRICT,
  student_id      uuid NOT NULL REFERENCES app.users(id) ON DELETE RESTRICT,
  attempt_no      smallint NOT NULL CHECK (attempt_no > 0),
  status          app.attempt_status NOT NULL DEFAULT 'in_progress',
  session_id      uuid NOT NULL,                   -- takeover detection
  started_at      timestamptz NOT NULL DEFAULT now(),
  deadline_at     timestamptz NOT NULL,            -- authoritative, server-computed
  submitted_at    timestamptz,
  graded_at       timestamptz,
  score_earned    numeric(8,2),
  score_total     numeric(8,2),
  focus_loss_count integer NOT NULL DEFAULT 0,
  flagged         boolean NOT NULL DEFAULT false,
  UNIQUE (assignment_id, student_id, attempt_no),
  CHECK (deadline_at > started_at)
);
CREATE UNIQUE INDEX attempts_one_live
  ON app.attempts (assignment_id, student_id) WHERE status = 'in_progress';
CREATE INDEX ON app.attempts (assignment_id, status);
CREATE INDEX ON app.attempts (student_id, started_at DESC);

CREATE TABLE app.attempt_answers (
  attempt_id   uuid NOT NULL REFERENCES app.attempts(id) ON DELETE CASCADE,
  question_id  uuid NOT NULL REFERENCES app.test_version_questions(id) ON DELETE RESTRICT,
  payload      jsonb NOT NULL,
  auto_score   numeric(8,2),
  manual_score numeric(8,2),
  final_score  numeric(8,2) GENERATED ALWAYS AS (coalesce(manual_score, auto_score)) VIRTUAL,
  grader_comment text,
  updated_at   timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (attempt_id, question_id)
);

CREATE TABLE app.attempt_audio_plays (               -- §11.4
  attempt_id  uuid NOT NULL REFERENCES app.attempts(id) ON DELETE CASCADE,
  question_id uuid NOT NULL REFERENCES app.test_version_questions(id) ON DELETE RESTRICT,
  plays       integer NOT NULL DEFAULT 0 CHECK (plays >= 0),
  last_played_at timestamptz,
  PRIMARY KEY (attempt_id, question_id)
);

CREATE TABLE app.attempt_events (                    -- append-only, §10
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  attempt_id  uuid NOT NULL REFERENCES app.attempts(id) ON DELETE CASCADE,
  kind        text NOT NULL,
  occurred_at timestamptz NOT NULL,                  -- client time, offset-corrected
  received_at timestamptz NOT NULL DEFAULT now(),
  client_seq  integer NOT NULL,
  question_id uuid,
  meta        jsonb,
  UNIQUE (attempt_id, client_seq)
);
CREATE INDEX ON app.attempt_events (attempt_id, occurred_at);
```

`final_score` uses PG18 **virtual generated columns** — computed on read, no storage, never stale (the default for generated columns in 18). Grading precedence is a pure function of two columns and must never drift.

`attempt_events` uses `bigint IDENTITY` rather than a UUID: a high-volume append-only log read only by `attempt_id` is better served by a narrow sequential key. The application never updates or deletes it. Only the retention sweep (and `maintenance retain-integrity`, its focus-events step alone) deletes events, under the maintenance role (§13.5), once both the student's close of the assignment and server `received_at` are older than the centre's `keep_focus_events_months` (13 by default), using a UTC cutoff; each batch is audited (Retention, above). The audit log remains retained. A disabled account is anonymised automatically only when the centre sets `anonymise_disabled_after_months`. Anonymization, by the sweep or by `maintenance anonymize-user` on request, removes structured identity and credentials while preserving historical IDs and records; free text, old audit entries and backups require separate review (see `docs/setup/operations.md`).

### 13.4 Audit log

`audit_log(id, actor_user_id, action, entity, entity_id, occurred_at, ip, user_agent, diff jsonb)`. Required entries: class enrolment (§6.5), join-code generation and rotation, attempt reset/void/extend, password reset, media deletion, test publish.

Use PG18's `OLD`/`NEW` in `RETURNING` to capture the diff in the same statement as the update, rather than a read-then-write.

**Reading the log (R5).** `GET /admin/audit-log` and `GET /admin/audit-log/export` (`system.audit.read`, Admin only) read it through `modules/audit`; no other module reads `audit_log`. An entry's category comes from its `entity` (`domain/categories.go`: six tabs; organization, export, maintenance, retention and AI entries are listed under All only), and its sentence from its `action` (`domain/actions.go`, `vi` and `en`, matched by the same `q` that matches the actor's name or email and the name of the row the entry is about). The tab counts are one `GROUP BY entity` over the search and range, whichever tab is selected. The ranges are calendar days in the viewer's stored zone (`7d` is today and the six days before it). A diff shaped `{field: {old, new}}` is shown as `changes` and any other as `details`; a `code`, `joinCode` or `code_hash` value is shown as its last four characters and a key whose name contains `password`, `passcode`, `token`, `secret`, `authorization`, `credential`, `cookie`, `ciphertext` or the name of a key (`apiKey`, `privateKey`, `accessKey`, `signingKey`), or is exactly `otp` or `pin`, is dropped, whatever was stored. `audit_log_recent_idx` is `(occurred_at DESC, id DESC)`, built `CONCURRENTLY` by `00133_index_audit_log_recency.sql` after dropping any invalid index of that name, so a rerun after an interrupted build repairs it. The export streams CSV or JSON in keyset batches over it, refuses more than 100,000 entries with `422 EXPORT_TOO_LARGE`, reads the log as it stood when it began, and is itself audited as `audit.exported` before its first byte. A search runs with a 30-second statement timeout and `jit` off, because the planner's cost for its sub-selects otherwise starts JIT compilation that costs a second. A change to what the server writes (a new `action` or `entity`) fails `modules/audit/domain/tests/catalog_test.go` until `domain/actions.go` or `categories.go` and both locale files list it.

### 13.5 Security in the data layer

- Refresh tokens stored as SHA-256 hashes: `token_hash`, `family_id`, `user_id`, `expires_at`, `revoked_at`, `replaced_by`, `user_agent`, `ip`, `geo_label` (the place of the request that issued the token, "City, CC", or NULL; R4).
- Join codes sealed with AES-256-GCM under a key the database never holds, and found by an HMAC-SHA256 of the normalized code under a key derived from it (§13.3). Lookup by hash, compared in constant time. A code issued before v0.8.0 kept its SHA-256 hash until v0.10.0's start-up rotation replaced it (§6.1); a revoked one keeps it as history, and since R5 no lookup reads it.
- Passwords: Argon2id (bcrypt cost ≥ 12 if unavailable).
- `sample_answer`, `transcript`, `is_correct`, and `accepted_answers` must never reach a student response. Enforce with explicit column lists — **no `SELECT *` in student-facing paths.** Add a test that asserts these keys are absent from `GET /app/attempts/:id`.
- Least-privilege DB roles: the app connects with DML on `app` only, not as owner. Migrations run as a separate role. The app role only reads `permissions` and `student_like_roles`; on `roles` and `role_permissions` it holds only what the role commands write (`00129_grant_role_writes.sql`: insert roles, update their name, description, icon, colour, revision and `updated_at`, add and remove grants), never `DELETE` on `roles`. `users_last_admin` is the schema's first `SECURITY DEFINER` function: owned by the migrate role, with `search_path = pg_catalog, app, pg_temp` and EXECUTE revoked from PUBLIC (`docs/plan/20-data-model.md` §30).
- `app.organization_settings` is one row (`id boolean PRIMARY KEY DEFAULT true CHECK (id)`, migration `00130`): the app role may `SELECT` and `UPDATE` it and has no `INSERT` or `DELETE` (§5.6).
- **A third role, `quizzivy_maintenance`** (R5, D16), runs `cmd/maintenance`: `LOGIN`, `CONNECTION LIMIT 2`, owning nothing and with no `CREATE`, created by `scripts/provision-db.sh` (a migration cannot create a role) and granted by `00139_grant_maintenance_role.sql`, which fails when the role is missing. Its grants are column by column and only what the commands read and write: `INSERT` alone on `audit_log`, `DELETE` and a three-column `SELECT` on `attempt_events`, `UPDATE (payload)` on `attempt_answers`, the login columns of `users`, and nothing on `ai_usage_ledger`; `privileges_test.go` pins the list both ways. A trigger on `users` that fires for this role alone (`users_maintenance_guard`) refuses any update that does not leave the account anonymised, so a leaked credential can set no email or password hash and enable no account. The credential is held by the operator and by the server's maintenance container, never by the API.
- **`messages` is append-only for the app role**, beside `attempt_events` and `audit_log` (R7, D17): no `UPDATE` or `DELETE`. The maintenance role deletes an anonymised account's direct and colleague conversations and may read only the columns that find them (ids and participants), never a body, a file name or a storage key. The app role may update `conversations.last_message_at` and nothing else there, and holds no `UPDATE` on `email_suppressions` or on `message_attachments` beyond its four preview columns (`00182`, written once by the backfill) and no `DELETE` on `conversation_reads` or `messaging_ties`.
- Set-password tokens and import-sheet passwords are never stored in the clear: a link is stored as its SHA-256 (§13.3), and the token in the outbox and a sheet's passwords are sealed under keys derived from `SECRETS_KEY`, which the database never holds, and erased once sent, downloaded or expired.

### 13.6 PG18 features — use and skip

| Feature | Use? | Why |
|---|---|---|
| `uuidv7()` | **Yes**, all PKs | Time-ordered → index locality; avoids v4 fragmentation |
| Virtual generated columns | **Yes**, `final_score` | Computed on read, no storage, never stale |
| `OLD`/`NEW` in `RETURNING` | **Yes**, audit log | One statement instead of read-then-write |
| B-tree skip scan | Passive | One multicolumn index serves more shapes — do not add redundant prefix indexes preemptively |
| `NOT NULL NOT VALID` + `VALIDATE` | **Yes**, in migrations | Adds `NOT NULL` without a full-table lock |
| Async I/O | Passive | Server-side; no schema impact |
| Temporal constraints (`WITHOUT OVERLAPS`) | **No** | One rule needs periods that never overlap, the centre's terms (R8), and an `EXCLUDE` constraint over `daterange` says it: a term is no key of another table. |
| OAuth DB authentication | **No** | That is Postgres *connection* auth, unrelated to §5's application-level Google Sign-In. Do not confuse the two. |

### 13.7 Migrations

- **goose**, SQL, forward-only, one concern per migration.
- Expand-contract for anything breaking: add nullable → backfill → start writing → `NOT NULL` → drop old. Never in one migration.
- `CREATE INDEX CONCURRENTLY` runs outside a transaction — mark those `-- +goose NO TRANSACTION`.
- Test every migration against a copy of real data before production.
- Seed data in `seed/`, never in migrations. The exception is reference data the app cannot run without: the permission catalogue and the built-in roles (`docs/plan/20-data-model.md` D-21).
- A migration that only rewrites data has a Down that does nothing, and says so. `00103_compose_text_nfc.sql` composes the plain text columns a person types to NFC (§12) without moving `updated_at`; nothing records which rows were decomposed, so nothing can be restored, and NFC and NFD are the same text to a reader (`docs/plan/20-data-model.md` D-38).

### 13.8 Query discipline

- No `SELECT *` in application code.
- Keyset pagination for what grows without end and is read newest first: messages, notifications, grades, an attempt's events (`WHERE (created_at, id) < ($1,$2) ORDER BY created_at DESC, id DESC LIMIT $3`), not `OFFSET`. `uuidv7()` PKs make this natural. A console's list with numbered pages takes `page` and `limit`, over an indexed order and a bounded page size.
- `EXPLAIN (ANALYZE, BUFFERS)` any query touching `attempts`, `attempt_answers`, or `attempt_events` before merging.
- N+1 is the default failure mode of the grading and monitor screens — one query for an attempt's answers, one query for an assignment's monitor rows.

**The Admin's readings (R5).** `getAdminOverview`, `getAdminSummary` and `getUsage` (`modules/dashboard`, all read-only, no migration) count the whole centre under no scope: the caller's keys decide which sections are read at all, and a section a key does not open is `null` and costs no query. A day is a local date in `APP_TIMEZONE`: the chart is today and the thirteen days before it with a zero for a day with no row in `user_activity_days`, its average the mean of students plus staff rounded half up, and "this week" the seven days ending today. A student is a student target of `app.student_like_roles` and a teacher is every other account, an Admin and a custom role included; the chart's "staff" is the same partition. `people.teachers` and `usage.teachers` count the enabled teachers, `people.teachersDisabled` the disabled ones, and a seat is an account that is not disabled; `people.total` and `people.students` still count disabled accounts, as the Users tabs do. The enabled accounts fall into the first of must change password, never signed in (DG-54). The limits are the settings document's (§5.6, CR-002), each resolved as stored, else the deploy's variable, else the hosting plan's figure; seats and teachers are counted by the one function the guards use. A reading at or over `warnAtPercent` of its limit adds the Overview's storage row and is quoted in it, and mail a cap holds adds the `email_held` row with when the next message may go. `email_undelivered` counts addresses, not messages: of each, the newest message tried in the last seven days, when it failed for good, was sent to an address that bounced, or was not sent because an earlier one had bounced or been reported as spam. A message closed without a try is passed over. An account's address counts while the account is enabled and still has it; one that only receives the consultation requests counts for a caller who also holds `system.settings.write`. `database` is `pg_database_size`, which approximates the files it takes on the disk. The AI figures, the credit-request row and `aiCredits`, come through the AI module's own `AdminCredits` query for a holder of `ai.credits.manage` and are null while the assistant is off. `attention[].detail` carries the facts a row quotes, not a sentence, so the web words each row in the reader's language.

### 13.9 Maintenance windows

`app.maintenance_windows (id, starts_at, ends_at, created_at, created_by, cancelled_at)` (migration `00053`, `docs/plan/20-data-model.md` §27).

- A window runs at most 12 hours, and windows that are not cancelled may not overlap (an exclusion constraint).
- The app role only reads the table. The operator schedules, cancels and ends windows through `cmd/maintenance`.
- Scheduling extends by the window's length every in-progress strict attempt that would still be running when it starts, every published, open assignment that would close inside it, and every student override of a published assignment that would close inside it. A flexible attempt's deadline (F1) becomes the latest of three: itself, moved by the window's length when it falls inside the window, so a teacher's extension past the close is kept; the assignment's close; and the student's override's close, each of the two closes moved as the same statement moves it. So it moves by the window's length when it falls inside the window, by less when only the assignment's close does and an override's later close outside the window was the student's close, and not at all otherwise; it never moves earlier. Every extension is audited as System.
- The API reads the table into a snapshot at most every 30 s, and only while requests arrive. During an active window it answers 503 (§15), and it refuses a strict attempt start that would run into a window. A flexible start (F1) is refused only while a window is under way. Scheduling a window recomputes the deadlines of the flexible attempts in progress at that moment, from their students' close (above). A flexible attempt that starts after a window was scheduled goes through the same rule at its start (`schedule.ThroughWindows`): its deadline, the student's close, is moved through each window ahead that has not ended, the earliest first, so a close one window moves into a later window moves again, and it is stored with that deadline. A flexible attempt in progress whose deadline a writer moves after a window was scheduled goes through it too: the assignment's extension, update and reopening and the override writes (`schedule.RecomputeDeadlines`), and a teacher's extension of the one attempt (`extendAttempt`, `schedule.MoveAttemptThroughWindows`), each move through a window audited as `attempt.extended` with the reason `maintenance`, the window's id and the writer's cause, as the writer's actor. So a flexible attempt ends where it would have if it had been running when the window was scheduled, but for one corner: scheduling a window does not move a second time a close it moves into a window scheduled earlier, which a later start or writer does. The writers move no assignment or override close; only scheduling a window does. A strict start and a strict writer are as before.
- A start and a schedule take the same advisory lock (73819, 40), so a new attempt is either refused or extended. So do every other writer of an assignment's window or overrides: the teacher's extension, the assignment update, the reopening and the two override writes (shared, as a start does), so none of them runs between a window's scheduling and its extensions. A teacher's extension of one attempt (`extendAttempt`) takes it shared too, before the attempt row, in both modes (F1). The windows a flexible start or writer reads are read under that lock, so none is scheduled, cancelled or ended before it commits.

### 13.10 AI credits

The assistant's budget (D21) is six tables, migrations `00118` to `00123` (`docs/plan/20-data-model.md` §46). All are new and empty, so a previous binary is unaffected, and they exist whether or not `ANTHROPIC_API_KEY` is set. A credit is $0.001 of the provider's list price: a call costs `ceil(sum(tokens × price) / 1e9)` from the provider's reported usage and the tier's configured prices, held as integer millionths of a dollar per million tokens, so no call is rounded across a credit by floating point. The centre has a pool of 200,000 credits a month ($200) and every teacher an allowance under it, 20,000 by default.

| Table | Holds |
|---|---|
| `ai_settings` | One row, written by its migration: the pool the plan sets, the default allowance, the share of an allowance at which a teacher is told (80) and the rule for a teacher who runs out, `request` or `pause`. The pool has one rule for running out, pause everyone (DG-196). |
| `ai_credit_periods` | One row a month, created by the month's first use from `ai_settings`: `pool_credits`, `added_credits` (an Admin's approval, not carried over), `used_credits`, `reserved_credits`. |
| `ai_teacher_credits` | One row per teacher and month: `allowance_credits` (with the `granted_credits` that approved requests added), `custom`, `paused`, `used_credits`, `reserved_credits`, `warned_at`. `custom` and `paused` follow the person into the next month. |
| `ai_reservations` | The ceiling a call holds until it settles or is released. A leftover older than ten minutes is returned by `ReleaseStaleAiReservations` (hourly, and `maintenance ai-reservations-sweep`). |
| `ai_usage_ledger` | One row per settled call: the actor, the feature, the tier, the four token counts the provider reported, the credits charged and the provider's request id. |
| `ai_credit_requests` | A teacher's request for more credits, `pending`, `approved` or `declined`, with who decided and when. A partial unique index allows one pending request per teacher and month. |

- **The hard stop is two constraints.** `ai_credit_periods_within_pool` and `ai_teacher_credits_within_allowance` each say `used + reserved <= total`, and every credit moves in an `UPDATE` of those rows. The database refuses the call that would overspend, and no code path has to remember to. A reservation locks the month's row and then the teacher's, in that order everywhere, so two calls cannot deadlock. A settlement charges the least of the metered credits and what was reserved, so a call the provider has been paid for is never refused.
- **A month** is the calendar month in `APP_TIMEZONE` (`Asia/Ho_Chi_Minh` when unset). The pool, the allowances and the use start over on the 1st; credits an Admin adds do not carry over.
- **`ai_usage_ledger` is append-only**, as `audit_log` and `attempt_events` are: the application role has no `UPDATE` or `DELETE` on it, so no handler can rewrite what was spent. Its `user_id` is set to NULL by the foreign key when a person is deleted, so a row outlives its actor.
- **Every Admin write is one `audit_log` row**, from a data-modifying CTE, so the diff cannot disagree with the change. A write from `cmd/maintenance ai-credits` is System: no actor, `reason: "maintenance"` and the operator in `details`.
- **Two permission keys** (migration `00124`): `ai.use` in Content, granted to the Teacher role, and `ai.credits.manage` in System, granted to no built-in role; the Admin's wildcard holds both (`docs/plan/70-redesign-overview.md` §4.1). The import's `word_imports.read_with_ai` (migration `00125`, `boolean NOT NULL DEFAULT false`) is §16's.

---

## 14. Testing & definition of done

**Unit (Vitest):** zod schemas, utils, take-test store (timer math, resume merge, submit idempotency), integrity buffering and strike counting, join-code normalization, audio plays-remaining reconciliation.

**Component (Testing Library):** each form validates and submits; guards redirect correctly; a renderer test per `QuestionType`; integrity dialog states; audio player states (idle / playing / plays exhausted / seek blocked / load error).

**E2E (Playwright + MSW or a seeded backend):**
1. A teacher logs in → creates a test with one of each question type **including audio** → publishes → assigns. Since R6 the editor also authors True / False / Not given, "Choose N", a word limit, matching and an essay with the IELTS rubric, and the preview draws each.
2. Student logs in with **password** → starts → answers → reloads mid-test → answers persist → submits → sees result.
3. **Join flow:** anonymous visitor opens `/join/:code` → sees class name → Google sign-in (mocked GIS) → account created, enrolled, lands on `/`.
4. **Expired code** → plain error, no account created, nothing leaked about the class.
5. Timer expiry auto-submits.
6. Tab-switch fires `tab_hidden`, warning dialog appears, event lands on the teacher's integrity timeline.
7. Second tab on the same attempt supersedes the first; the first goes read-only.
8. **Audio `maxPlays`:** play twice → play button disabled → **reload** → still disabled (server-authoritative).
9. Student payload assertion: `GET /app/attempts/:id` contains no `isCorrect`, `sampleAnswer`, `transcript`, or `acceptedAnswers`, and none of the result-only keys `correctOptionIds`, `correctAnswers`, `correctMatches`, `correctOptionId`, `band` or `criteria`, nor an explanation, on a paper with every question type. A result read with the score, the answers and the explanations hidden carries none of those keys either.
10. **Word import:** a Word exam and its key go from the Imports page to a draft test with its answers (`import.live.spec.ts`).
11. A paper of every type (`seed/10-dev-question-types.sql`) from start to result: a student answers each type, a "Choose two" replacing its oldest pick and a word limit exceeded, and submits; the auto-marks follow §7; a teacher grades the essay by its criteria; the result shows the band, the criteria, the part tiles, the correct matches and the explanation's image (`question-types.live.spec.ts`).
12. **Accessibility:** axe with the WCAG 2.2 A and AA rules, in both themes, on the Landing, the front door, the engine, a result and the system pages (`a11y.spec.ts`) and, over the development seed, on the three consoles (`a11y.live.spec.ts`). Any finding fails. `keyboard.spec.ts` goes through a whole attempt, a flashcards session, the gradebook's cells and the Landing without the pointer, and fails on a stop that looks the same with the focus as without it.
13. **The landing site's build** on an origin of its own: its pages, the join box, the form's states and the status page (`landing.spec.ts`).

The suites that need a running API are `*.live.spec.ts` and are kept to what only it can show: that the two sides meet. Each release's own (sharing, messages, sessions, flexible papers, lessons, the Admin console) are among them.

**Guards that fail a build without a browser:**
- `bundle-budget.test.ts` builds the app and holds each route in `web/bundle-budgets.json` to its budget (gzip JavaScript); `landing-bundle.test.ts` holds the Landing under 200 KB and free of the app's code. Raising a budget is a reviewed change to that file.
- `ratelimit_walk_test.go` drives every limit past each of its windows, and `testdata/public_responses.golden` lists what each open operation answers (§6.5).
- The design guards of §12: tokens and contrast, no raw colours, the page frame, the strings of both languages.
- The contract checks: an operation declares its permission and its resources, and the two-teacher isolation suite reads both (§5).

**Definition of done for any task:**
- [ ] TypeScript strict passes; no `any` without a comment
- [ ] Lint clean
- [ ] Loading / error / empty states present
- [ ] All strings via `t()`, keys in both `vi` and `en`
- [ ] Keyboard-operable
- [ ] Tests added/updated per the levels above
- [ ] Any DDL reviewed against §13 and the `postgres-best-practices` skill
- [ ] Any new public (unauthenticated) endpoint is rate-limited and leaks nothing (§6.5)
- [ ] No new dependency without a stated reason in the PR description

---

## 15. API surface

Base `VITE_API_BASE_URL`, JSON, `Authorization: Bearer <access>`. The contract, `api/openapi.yaml` in `Quizzivy/sdk`, is the authority on every shape, permission and limit; this list says what each operation is for and what it refuses. A line may hold several operations of one path.

```
# public (unauthenticated — rate-limited, §6.5)
GET    /public/status                   → {maintenance: {startsAt, endsAt, active} | null, ai}
                                          same answer for everyone, Cache-Control public 30 s,
                                          120/min and 2,000/h per IP; ai is true when the AI
                                          assistant is configured, read from configuration and
                                          never from the provider
GET    /public/organization             -> {name, shortName, website, contactEmail, frontDeskPhone, frontDeskHours, address,
                                          logo {lightUrl, darkUrl}, signIn {google, password}, joinCodes}; same body for
                                          everyone, Cache-Control public 300 s, 120/min and 2,000/h per IP
GET    /public/organization/logo        ?variant=light|dark&v=<sha256> -> the logo bytes, nosniff, a PNG attachment; 404
                                          when there is none; 300/min per IP
POST   /public/leads                    the landing site's form (R11, §9.1): {fullName, phone, interests ⊆ ielts|toeic|
                                          communication|kids|business, courseFor self|child|company, callTime any|morning|
                                          afternoon|evening, locale, consent: true, privacyNoticeVersion, website?} → 202
                                          {received: true}, always the same; at most 4 KiB; 3/min and 10/h per IP;
                                          `website` is the field no person sees
POST   /join/preview                    {joinCode} → {classId, className, teacherName, schedule, room}, exactly
                                          these five keys (R8); schedule is ClassSchedule {slots, label} or null
                                          and room derived, read only for a usable code (§6.5)
POST   /auth/login                      {email,password} → {accessToken,user: CurrentUser}; 403 PASSWORD_SIGN_IN_DISABLED
                                          while the centre has password sign-in off (§5.6)
POST   /auth/google                     {code,codeVerifier,redirectUri,joinCode?} → {accessToken,user: CurrentUser}; 403
                                          GOOGLE_SIGN_IN_DISABLED | GOOGLE_DOMAIN_NOT_ALLOWED (§5.6)
POST   /auth/refresh                    (cookie) → {accessToken}
POST   /auth/set-password/check         {token} → {email,fullName,purpose: invite|reset,expiresAt}; 410
                                          SET_PASSWORD_LINK_INVALID for every link that cannot be used (§5.4);
                                          120/min and 1,000/h per address, 20/h per token
POST   /auth/set-password               {token,newPassword} → {accessToken,user: CurrentUser} and the refresh
                                          cookie; 410 SET_PASSWORD_LINK_INVALID, 422 PASSWORD_SIGN_IN_DISABLED,
                                          400 VALIDATION_FAILED on the password rules; 60/min and 600/h per
                                          address, 10/h per token
POST   /public/email-events             Resend's webhook (R7): svix-id, svix-timestamp, svix-signature headers and
                                          the event as sent → 204, or 401 for a delivery whose signature, over the
                                          body as it arrived with RESEND_WEBHOOK_SECRET, fails or is more than five
                                          minutes old; both empty, whatever the event says. A hard bounce or a
                                          complaint for an address Quizzivy holds lists it (§13.3); every other
                                          event is accepted and ignored. 501 without the secret; 413 over 64 KiB;
                                          120/min per IP, counted before the signature

# authenticated
POST   /auth/logout
GET    /auth/me                         → CurrentUser
PATCH  /auth/me                         {fullName?,displayName?|null,phone?|null,locale?,timeZone?}
                                          → CurrentUser; at least one supplied field;
                                          omitted fields unchanged; unknown zone400 VALIDATION_FAILED
PATCH  /me/preferences                 top-level UserPreferences merge → UserPreferences;
                                          nested assignmentDefaults and ai {language, tagDrafts,
                                          readStudentAnswers, readImports} replace their key, {} no-op;
                                          raw/stored UTF8 cap8192 bytes,400 on excess
GET    /me/notifications?before=&limit=&audience= → {items: [Notification], nextBefore}; the caller's own,
                                          newest first (20 by default, 50 at most), of one console's
                                          kinds when audience is teacher or student. Writes the caller's
                                          due-time notifications first, at most once in 5 minutes
POST   /me/notifications/read           {ids?, audience?} (1 to 100; absent means all; audience narrows
                                          both to that console's kinds) → 204 whatever matched
GET    /me/summary?audience=            → {unreadNotifications, unreadMessages}, the count of one console's kinds
                                          when audience is given; unreadMessages is the student's Messages (0 for
                                          staff); writes the due-time notifications first
GET    /me/notification-preferences     → the eleven switches [{event,inApp,email}] (R7: message.received and
                                          summary.weekly join R4's five; R10: practice.reminder; v1.1:
                                          assignment.opened, session.changed, content.shared)
PUT    /me/notification-preferences     the switches to store, each at most once; one left out keeps its value
                                          → every switch; a student's email is stored as their inApp
PUT    /me/avatar                      multipart file (PNG or JPEG, at most 2 MiB, each side 200–2048 px,
                                          a JPEG at most 32 scans) → CurrentUser; stored as a 256×256 PNG,
                                          EXIF orientation applied then dropped; 413 MEDIA_TOO_LARGE, 415
                                          MEDIA_TYPE_UNSUPPORTED | MEDIA_UNREADABLE | IMAGE_DIMENSIONS;
                                          10 an hour per user
DELETE /me/avatar                      → CurrentUser without avatarUrl
POST   /auth/change-password            400 VALIDATION_FAILED on the rules (§5.4), 400 PASSWORD_UNCHANGED
POST   /auth/set-password/request       → 204: emails the caller a set-password link and keeps their session;
                                          401 for a disabled account, 422 PASSWORD_SIGN_IN_DISABLED, 501 when
                                          the server cannot send one; 3/min and 10/h per user
POST   /auth/google/link                link Google to current account → CurrentUser; 403 GOOGLE_SIGN_IN_DISABLED |
                                          GOOGLE_DOMAIN_NOT_ALLOWED
DELETE /auth/google/link                409 LAST_LOGIN_METHOD if it would leave no login method, or password
                                          sign-in is off
GET    /auth/sessions                   → {items: [Session]}: the caller's live sessions, at most 100, the one the
                                          refresh cookie names first; {familyId, device|null, deviceKind, location|null,
                                          lastUsedAt, current}. Without a cookie that names one, none is current
DELETE /auth/sessions/{familyId}        → 204; 404 for another user's, revoked, expired or unknown id, 409 SESSION_IS_CURRENT
                                          for the calling session, 401 when no cookie names the caller's session;
                                          moves the session epoch; 10/min and 60/h per user
POST   /auth/sessions/revoke-others     → {revoked}; 401 as above; moves the epoch only when revoked > 0;
                                          5/min and 30/h per user

# teacher
GET    /teacher/dashboard?range=7d|14d|30d → Dashboard (default 14d; own teaching); since R5 without
                                          openAssignments, activeStudents, totalStudents, recentAttempts;
                                          today is at most 40 items, assignment opens and closes and (R8)
                                          {kind: session, at, sessionId, classId, className, room}
GET    /teacher/summary?audience=      → TeacherSummary {liveAssignments,answersToGrade,unreadNotifications,
                                          sharedWithMe,unreadMessages}; the notification count is of one console's
                                          kinds when audience is given; sharedWithMe counts live grants to the
                                          caller, unreadMessages the caller's own classes' channels and direct
                                          threads (an Admin's too), and colleague threads (F2)
GET    /teacher/tests?include=shared&status=&tag=&q=&page=&limit=
                                        include=shared adds the live tests shared with the caller, each with its
                                          access; without it the caller's own tests, an Admin's too
POST   /teacher/tests | GET /:id | PATCH /:id | DELETE /:id
                                        DELETE takes an archived test nothing references (content.tests.write; the owner's);
                                        every Test carries access (owner | edit | use; scope.all reads as owner),
                                          owner and sharedWith (0 for a reader who is neither its owner nor
                                          scope.all); 403 SHARE_READ_ONLY for a Can-use write, SHARE_OWNER_ONLY for
                                          an owner's action (archive, delete, duplicate, delete a version);
                                          STALE_WRITE names updatedBy and updatedAt in its details (R7)
POST   /teacher/tests/:id/copy          → 201 Test: the caller's own copy of the current draft, for any reader
POST   /teacher/tests/:id/question-copies {questionIds} → 201 {questionIds}: copies of questions the caller reads,
                                          into the test owner's bank, created by the caller, for a later autosave to
                                          name; Can edit, else 403 SHARE_READ_ONLY
PATCH  /teacher/tests/:id/questions/:questionId  the question body, expectedUpdatedAt? → {question, forked,
                                          testUpdatedAt}: a non-owner's edit in the test's context; a copy owned by
                                          the question's owner when anything else uses it (forked true, the test
                                          re-pointed to it), else in place; 409 STALE_WRITE
POST   /teacher/tests/:id/publish       {changeNote?} (at most 200 characters; blank or null is none) → 201 TestVersion;
                                          its number is the `nextVersion` the test reported, and the answer alone
                                          carries testUpdatedAt, the test's updatedAt after the publish, which a
                                          caller that goes on saving sends as expectedUpdatedAt or gets STALE_WRITE
GET    /teacher/tests/:id/versions      → the versions, newest first: {version, totalPoints, questionCount, audioCount,
                                          manualCount, skills, publishedAt, publishedBy, assignmentCount, changeNote}
GET    /teacher/tests/:id/versions/:version/diff?against=previous|draft|<n>
                                        → {from, to, changes}; reads only, 400 for the version itself, 404 for a missing
                                          version or another teacher's test, 422 when a group cannot be read back
POST   /teacher/tests/:id/versions/:version/current {expectedUpdatedAt} → Test: this version is the one new
                                          assignments take (content.tests.publish)
POST   /teacher/tests/:id/versions/:version/draft {expectedUpdatedAt} → Test: the draft becomes a copy of this version
                                          (content.tests.write)
DELETE /teacher/tests/:id/versions/:version  the owner's, when nothing uses it (content.tests.publish)
GET    /teacher/tests/:id/preview?version=  → the paper a student would receive, from a published version and never the
                                          draft; 409 TEST_NOT_PUBLISHED without one
POST   /teacher/tests/:id/duplicate
POST   /teacher/tests/:id/questions/move  {expectedUpdatedAt, questionId, to: {sectionId, groupId|null, index},
                                          expectedGroupRevisions: [{groupId, revision}]} (one or two, once each,
                                          exactly the groups the move touches) → {test, questionId, copied, restored, editedCopy,
                                          groups};
                                          content.tests.write, at most 4 KiB. index counts once the question has
                                          left its old place; past the end is the end. A standalone question to a
                                          group is copied (copied true, a new questionId, which remembers the bank
                                          question); a member out of a group goes back as the original when it is an
                                          unedited copy of a bank question still in the bank (restored true,
                                          questionId the original's), otherwise keeps its id (editedCopy true when it
                                          was an edited copy of a question still there); a member to another group or
                                          within one keeps its id. A move between two standalone
                                          places is updateTest's. 400 VALIDATION_FAILED with details.rule
                                          move_outline_only | move_group_section | move_revisions |
                                          move_source_ambiguous; 404 for a test, question, section or group the
                                          caller cannot reach or that is not of this test, an expectedGroupRevisions
                                          entry included, before any revision is compared; 409 STALE_WRITE (the test or
                                          a touched group is behind, or a touched group is missing from the list) |
                                          TEST_ARCHIVED | GROUP_CONFLICT; 413 over 4 KiB; 422 VALIDATION_FAILED with
                                          details.rule group_gap_bound (and stimulusId, gapId, questionId) |
                                          group_limits | group_audio_scope | group_asset | group_reference.
                                          Nothing is written on a refusal
GET    /teacher/questions?setId=&type=&tag=&tagMatch=any|all&level=&skill=&hasAudio=&q=&page=&limit=
                                        setId lists a set the caller reads, in set order, with its facets (R7;
                                          content.questions.write)
POST   /teacher/questions?forTestId= | GET /:id | PATCH /:id?setId= | DELETE /:id
                                        forTestId puts the question in the owner's bank of a test the caller may
                                          edit; setId edits in a set's context, forking as editTestQuestion does;
                                          PATCH takes expectedUpdatedAt (R7) and answers 409 STALE_WRITE naming the
                                          last writer; a reader's write outside a context is 403 SHARE_READ_ONLY
                                          or 422 EDIT_CONTEXT_REQUIRED; a question carries access and owner
                                        an audio policy carries allowPause (§11.1): optional in a request,
                                        where a create stores true and an update keeps the stored value;
                                        always sent in an answer. The group writes follow the same rule
                                        options[].id and blanks[].id: sent with an id the question holds, the row is
                                        updated in place; sent without one, or with a foreign id, it is created; not
                                        sent, it is deleted. A create ignores the ids it is sent
POST   /teacher/questions/:id/duplicate?forTestId= → 201 the copy, a new bank question no test references yet; with
                                          forTestId in the bank of that test's owner
POST   /teacher/questions/tags          {questionIds (1-200), tags (1-20)} → {updated}: adds the tags and removes none;
                                          a question that has them all is not counted
GET    /teacher/question-groups?q=&status=active|archived|all&tag=&page=&limit=   (workspace.teacher) → the bank's groups
                                          (§7.3), without members' keys or transcripts
POST   /teacher/question-groups         {bundle, ownerSectionId?, expectedTestUpdatedAt?} → 201: a group of the bank, or of a
                                          draft's section. A bank group's writes need content.questions.write and a
                                          section's content.tests.write; the other key alone is 403
GET    /teacher/question-groups/:id | PUT | DELETE   the whole group at once; a write names the revision it read (and a
                                          section's group the test's updatedAt), else 409 STALE_WRITE; a bank group is
                                          deleted only once archived
POST   /teacher/question-groups/:id/copy → an independent copy, with fresh ids, in the bank or a draft's section
PATCH  /teacher/question-groups/:id/archive {archived, expectedRevision}   a bank group only
POST   /teacher/media?defaultMaxPlays=  multipart → MediaAsset (validates mime, size, duration, quota)
GET    /teacher/media?kind=&unused=&q=&page=&limit=   rows, totalBytes, facets and usage (library, held and pending bytes) against the quota
PATCH  /teacher/media/:id               {displayName?, defaultMaxPlays?} → the library row
POST   /teacher/media/:id/replace       multipart → {asset, repointed: {questions, groups}, left: {questions, groups}, previous};
                                          415 MEDIA_KIND_MISMATCH for a file of the other kind (§11.1); 429 past ten a minute
DELETE /teacher/media/:id               409 if referenced by a published version; 409 MEDIA_IN_USE_ELSEWHERE {count} when
                                          another teacher's content uses it, naming none of it (R7); 200 → {id, bytes,
                                          url, usedIn, deleteAt}
GET    /teacher/assignments?status=&classId=&classId=&q=&page=&limit= | POST | GET /:id | PATCH /:id | DELETE /:id
                                        DELETE takes a draft, or a closed one nobody started;
                                        rows carry questionCount; classId repeats (any of them)
                                        PATCH 409 ASSIGNMENT_LOCKED while the assignment is open and the
                                        body changes testVersionId, durationMinutes or maxAttempts;
                                        PATCH 409 ASSIGNMENT_LOCKED for a change of mode while open or
                                        once any attempt exists (F1); an omitted mode is strict on a
                                        POST and the stored one on a PATCH;
                                        PATCH 409 ASSIGNMENT_CLOSED when the assignment is closed and
                                        the window would open it again (use /reopen);
                                        PATCH 400 VALIDATION_FAILED naming closeNow when closeNow is
                                        sent with opensAt still ahead (a POST ignores closeNow);
                                        gradebook {category test|homework, weight 0-100} (R9): omitted,
                                        test, 10 on a POST and the stored values on a PATCH; never locked
POST   /teacher/assignments/:id/extend  {minutes,notify?} → Assignment; 409 ASSIGNMENT_CLOSED when closed
POST   /teacher/assignments/:id/reopen  {closesAt, reason} → Assignment; 409 ASSIGNMENT_NOT_CLOSED while it is open
GET    /teacher/assignments/:id/answers?questionId=   (teaching.grading) → one question's answers from every attempt
                                          handed in, with its place on the paper and the ids of those graded by hand
POST   /teacher/assignments/:id/duplicate {classIds} → 201 Assignment, a draft (gradebook copied); 409 TEST_NOT_PUBLISHED
GET    /teacher/assignments/:id/item-analysis → {handedIn, items:[{questionId,number,type,promptExcerpt,
                                          answered,correctRate|null}]}, hardest first
GET    /teacher/assignments/results.csv?ids=  → text/csv, BOM; 404 for any id not reached; 422 over 20000 rows
GET    /teacher/assignments/:id/student-overrides   → {items}
PUT    /teacher/assignments/:id/student-overrides   {studentIds,extendBy?|closesAt?,durationMinutes?,
                                          extraAttempts?,reason,notify?} → {items}; 422 for a student
                                          who is not a target the caller reaches; 409 ASSIGNMENT_CLOSED
                                          for extendBy on a student whose close has passed
DELETE /teacher/assignments/:id/student-overrides/:studentId
GET    /teacher/assignments/:id/attempts  → rows incl. integrity + audio summary and activeSeconds (F1); a row carries extendedTo
                                          when the student's own override closes later than the assignment's
                                          effective close, and not otherwise
GET    /teacher/attempts?status=&flagged=&pendingGrading=&page=&limit=   (teaching.grading or
                                          teaching.attempts.intervene) → attempts across the caller's assignments
POST   /teacher/attempts/:id/flag       {flagged, reason?} → Attempt; audited; 409 ATTEMPT_VOIDED
PATCH  /teacher/attempts/:id/note       {note (≤ 2000)|null}: for the staff who grade, never on an /app/* answer
POST   /teacher/attempts/:id/extend     {minutes,reason}; a flexible attempt is then moved through
                                          each window scheduled ahead, and answered so (§13.9)
POST   /teacher/attempts/:id/reset      {reason}
POST   /teacher/attempts/:id/void       {reason}
GET    /teacher/attempts/:id | GET /teacher/attempts/:id/events
                                          the review carries activeSeconds, null before F1
POST   /teacher/attempts/:id/grade      {items:[{questionId,answerVersion?,points,comment}]}; 409 ANSWER_REMOVED
                                          {questionIds} for an answer the retention sweep removed (§13.3), or
                                          STALE_WRITE {questionIds} for one a late answer has replaced; nothing saved
POST   /teacher/attempts/:id/accept-late-answers
                                        {questionIds} → AttemptScore; `teaching.grading`; audited; 409 ATTEMPT_VOIDED |
                                          ANSWER_REMOVED (T-V11.2, below)
POST   /teacher/attempts/:id/finish-grading
GET    /teacher/grading/queue?mode=student|question&assignmentId=&studentId=
                                          → {groups,items,answersRemaining,studentsWaiting}; default student
GET    /teacher/students?q=&classId=&classId=&status=&mustChangePassword=&neverSignedIn=&accountStatus=&page=&limit=
                                          | POST | GET /:id; rows carry lastActiveAt and accountStatus (§5.7);
                                          accountStatus repeats (any of them)
PATCH  /teacher/students/:id            403 FORBIDDEN when disabled is sent without
                                          people.users.manage or the subset rule refuses; 403 STUDENT_SHARED
                                          for a new email when someone else also reaches the student (§5.4)
POST   /teacher/students/reset-passwords {studentIds (1-40)}
                                          → 200 {items:[{studentId,fullName,email,temporaryPassword}],
                                          failed:[{studentId,code}]}, each in the order asked, Cache-Control
                                          no-store; code NOT_FOUND | FORBIDDEN | STUDENT_SHARED | INTERNAL (§5.4)
POST   /teacher/students/:id/reset-password
                                          403 STUDENT_SHARED when someone else also reaches the student,
                                          403 FORBIDDEN when the subset rule refuses (§5.4)
GET    /teacher/classes?q=&page=&limit=&status=&withCodes=
                                          rows carry joinCode in full, its code opened only with
                                          withCodes=true for a holder of teaching.classes.write and
                                          only where getJoinCode would open it; Cache-Control no-store.
                                          Since R8 a Class and a row carry schedule {slots: [{weekday,
                                          startTime, durationMinutes}] (≤14), label} from the series active
                                          today or later, room derived (the class's own, else the one room
                                          every active series shares, else null) and ownRoom, the stored
                                          room an edit form reads; an archived class's schedule is its
                                          label and its own room
POST   /teacher/classes                 {name, description, scheduleLabel, room, selfJoinEnabled}
GET    /teacher/classes/:id
PATCH  /teacher/classes/:id             {name, description, scheduleLabel, room, selfJoinEnabled, archived};
                                          an omitted scheduleLabel or room keeps its value, null or blank clears it
DELETE /teacher/classes/:id             archived only, else 409 RESOURCE_NOT_ARCHIVED;
                                          409 RESOURCE_REFERENCED {referencedBy}, attendance for a class
                                          with a mark (R8); its series and sessions go with it
GET    /teacher/classes/:id/members?q=&page=&limit=   (people.students.read) → members with joinedVia and joinedAt
POST   /teacher/classes/:id/members     {userId} | DELETE /teacher/classes/:id/members/:userId
GET    /teacher/classes/:id/join-code   → {code, hint, legacy, expiresAt, maxUses, usesCount}
                                          Cache-Control no-store; code null for one sealed under a key
                                          the server no longer holds; legacy always false (R5);
                                          404 without an active code
POST   /teacher/classes/:id/join-code   rotate {expiresInDays, maxUses} → {code, expiresAt, maxUses};
                                          expiresAt is 23:59:59 of the last day in the caller's zone (§6.1);
                                          409 CLASS_ARCHIVED for an archived class, nothing written (§6.4)
DELETE /teacher/classes/:id/join-code   revoke, disable self-join

# teacher: timetable (R8, DG-92; writes teaching.classes.write; every write locks the class row, and
# a session of an archived class from its archiving on answers 404; every write takes notify, false when
# absent, a query parameter on DELETE, which tells the class: session.changed, T-V11.4)
POST   /teacher/classes/:id/sessions    {date, startTime "HH:MM", durationMinutes 15-480, room?|null, repeatWeekly,
                                          endsOn?, note?, notify?} → 201 ClassSession, the first; repeatWeekly makes a series on
                                          the date's weekday to endsOn, else the end of the term holding the
                                          date (at most 731 days), else open-ended, in the caller's zone; room
                                          left out is the class's own; 400 naming endsOn (without repeatWeekly,
                                          before date, past two years) or date (more than two years ahead);
                                          409 CLASS_ARCHIVED
PATCH  /teacher/sessions/:sessionId     {date?, startTime?, durationMinutes?, room?|null, note?|null, cancelled?,
                                          notify?}
                                          → ClassSession; on an occurrence it writes the date's row, keeping its
                                          scheduled date, and room null gives the series' room back; an
                                          occurrence edited back to its series keeps no row
DELETE /teacher/sessions/:sessionId?notify= a one-off → 204; 409 SESSION_IN_SERIES for an occurrence (cancel it
                                          instead), 409 SESSION_HAS_ATTENDANCE
PATCH  /teacher/session-series/:seriesId {fromDate, weekday?, startTime?, durationMinutes?, room?|null, note?,
                                          notify?}
                                          → {series, droppedChanges}; the old series ends before the change and a
                                          new one starts, never rewriting the past: fromDate is today or later in
                                          the series' zone, and the change starts after any later date the old
                                          series keeps (one with attendance, or moved earlier), so tomorrow when
                                          today's has attendance; the date rows it drops are counted; a series
                                          that has not begun changes in place; 400 naming fromDate
POST   /teacher/session-series/:seriesId/end {lastDate, note?, notify?} → SessionSeries, or 204 when it was removed (it had not
                                          begun and lastDate is before its first date); 400 naming lastDate
                                          before yesterday, after the current last date or past two years;
                                          409 SESSION_HAS_ATTENDANCE when a later occurrence has attendance;
                                          later date rows without attendance go
GET    /teacher/calendar?from=&to=&classId= → {sessions, assignmentEvents [{kind opens|closes, at, assignmentId,
                                          title, classNames}], terms}; workspace.teacher; dates in the caller's
                                          zone, to exclusive, 1 to 42 days (else 400 naming to); sessions of the
                                          classes in scope, cancelled included; events of the published
                                          assignments the caller reaches, on each assignment's own window (an
                                          early close is the close), without per-student overrides; terms that
                                          end on or after from; a classId outside scope 404
GET    /teacher/attendance/sessions?classId=&before=&since=&marked=&limit= → {items [{id, classId, className,
                                          room, startsAt, marked, studentCount, counts|null}], nextBefore,
                                          notMarked}; teaching.attendance; started (startsAt ≤ now), uncancelled
                                          sessions in scope, newest first, 20 a page, never splitting sessions
                                          that start at one instant; notMarked counts every started session
                                          without attendance in scope (and classId), whatever the page
GET    /teacher/sessions/:sessionId/attendance → {session, term|null, rateScope term|overall, counts {present,
                                          late, absent, unmarked}, students [{studentId, fullName, avatarUrl,
                                          status|null, note|null, rate|null}]}; teaching.attendance; the roster
                                          is the class's active student-role members plus anyone marked on the
                                          session; rate is a whole percent rounded half up, (present + late) over
                                          the marked, uncancelled sessions of the term holding today in the
                                          caller's zone, or of every session, null when none counts
PUT    /teacher/sessions/:sessionId/attendance {marks [{studentId, status|null, note?|null}] (1-200)} → the GET
                                          shape; status null unmarks and drops the note; note absent keeps, null
                                          or blank clears, 1-500; 422 SESSION_NOT_STARTED more than 15 minutes
                                          before the start, 409 SESSION_CANCELLED, 422 VALIDATION_FAILED naming
                                          the students off the roster or with a note and no status; one
                                          attendance.saved audit row, none when nothing changed

# teacher: gradebook and reports (R9; read models over the results, never written through; nothing
# polls; a classId outside the caller's class scope answers 404, as an unknown one does)
GET    /teacher/gradebook?classId=&termId=&allTerms=&page=&limit= → Gradebook {classes, class {id, name,
                                          archived}|null, term {id, name, startsOn, endsOn}|null, terms [{id,
                                          name}], categoryShares {test, homework}, columns [{assignmentId, title,
                                          category, weight, closesAt}], items [{student, cells, final}], page,
                                          pageSize, total}; teaching.grading. classes are the caller's classes
                                          by name, archived left out, and an archived classId still answers;
                                          without classId the first of them, class null when there is none.
                                          Without termId the term holding today in the caller's zone, else the
                                          latest past one, else every assignment (term null); allTerms=true
                                          ignores termId and makes every published assignment of the class a
                                          column, the Final renormalised over all of them; an unknown termId
                                          404. Columns are the published assignments targeting the class whose
                                          closesAt falls in the term, by closesAt; items the class's current,
                                          enabled members by name, limit 25 (at most 100); a cell is {assignmentId,
                                          state graded|pending|missing, percent, score, max, attemptId,
                                          submittedAt, awaitingGrading}, numbers null unless graded; final and
                                          categoryShares as §8, one decimal
GET    /teacher/gradebook/export?format=csv|xlsx&scope=class|all&classId=&termId=&allTerms=&comments=
                                        → the file, Content-Disposition attachment, Cache-Control no-store;
                                          teaching.grading. csv and class: UTF-8 CSV with a BOM; csv and all: a
                                          ZIP of one CSV per class; xlsx: one sheet per class, percentages as
                                          numbers. Named gradebook-{class or all}-{term}.{csv|zip|xlsx} in
                                          ASCII. scope=class takes classId or the first class, as the gradebook
                                          does; the term is chosen as the gradebook chooses it. Formula-like text
                                          escaped (§8); sheet names cut to 31 characters without []:*?/\;
                                          422 EXPORT_TOO_LARGE past 40 classes, 200 columns or 20,000 cells in a
                                          class, its message pointing to the per-class export; 10/min per user
GET    /teacher/reports?classId=&range=4w|8w|12w|term → TeacherReport {range {from, to}, previous {from,
                                          to}|null, kpis {averageScore {value, delta}, completionRate {value,
                                          delta}, activeStudents {active, total, delta}, attendance {rate,
                                          sessions, delta}|null}, weekly [{isoWeek, from, average|null}], skills
                                          [{skill, percent, answers}], watchList [{student, class, reason
                                          average_dropped|flagged_attempts|missed_assignments|never_signed_in,
                                          value}] (at most 10)}; people.students.read; range 8w by default; one
                                          class, or without classId every class in scope that is not archived;
                                          days in the caller's zone; definitions and the watch list's order as
                                          §8; value is the points dropped, the flagged attempts or the missed
                                          assignments, 0 for never_signed_in; 422 NO_CURRENT_TERM for range=term
                                          when no term holds today

# teacher: question sets (content.questions.write; R7)
GET    /teacher/question-sets           → {items}: the caller's own sets
POST   /teacher/question-sets           {name, description?, questionIds} → 201 QuestionSet; 404 for a question that
                                          is not the caller's own live standalone question
GET    /teacher/question-sets/:id | PATCH /:id {name?, description?} (owner or Can edit) | DELETE /:id (owner;
                                          soft, with its grants)
POST   /teacher/question-sets/:id/items {questionIds} → QuestionSet (owner; appended in order, held ones ignored;
                                          422 past 500)
POST   /teacher/question-sets/:id/items/remove {questionIds} → QuestionSet (owner or Can edit)
POST   /teacher/question-sets/:id/copy  {questionIds?} → 201 {setId, questionIds}: the caller's own copy of the set,
                                          or of the named questions, in set order

# teacher: vocabulary (content.questions.write; figures null without people.students.read; R10)
GET    /teacher/word-lists | POST       {name, level, description} → 201 WordList
GET    /teacher/word-lists/:id | PATCH | DELETE (owner; soft; 409 while a class that is not archived has it or a
                                          lesson uses it)
POST   /teacher/word-lists/:id/copy     → 201 WordList, the caller's own, with no class and no progress
POST   /teacher/word-lists/import | /teacher/word-lists/:id/import   pasted text, CSV or XLSX (2 MB, 2,000 rows) →
                                          {listId, added, skipped, rejected, rows}; with preview nothing is written
GET    /teacher/word-lists/:id/words?band= | POST → 201 Word; 409 for a term the list has
PATCH  /teacher/words/:id | DELETE      a deleted word takes its review state with it
POST   /teacher/word-lists/:id/words/bulk {action: move | reset_progress | delete, wordIds, targetListId?} → {done,
                                          failed}; a reset reaches the students of the caller's classes only
GET    /teacher/word-lists/:id/stats?classId=   (people.students.read) → the four bands and the hardest word
GET    /teacher/word-lists/:id/classes  → the caller's classes that have it, archived ones last
POST   /teacher/word-lists/:id/classes  (teaching.assignments.write) {classIds, newWordsPerDay, dailyReminder}; a
                                          class that has it is left as it is; 409 CLASS_ARCHIVED for the whole request
PATCH  /teacher/word-lists/:id/classes/:classId | DELETE   (teaching.assignments.write)
GET    /teacher/word-lists/:id/classes/:classId/students?practised=&q=   (people.students.read)
POST   /teacher/ai/words/generate       (ai.use) {text (40-8,000 characters), count: 8 | 12 | 20, level, meaningLanguage}
                                          → {items, usage}; a suggestion only, nothing is saved

# teacher: courses (content.tests.write; R10)
GET    /teacher/courses?status= | POST  {title, level, description} → 201 Course, a draft
GET    /teacher/courses/:id | PATCH | DELETE (owner; soft; 409 while a class that is not archived has it)
PUT    /teacher/courses/:id/outline     the units and lessons in their new order
POST   /teacher/courses/:id/publish     {withFinishedDrafts} → Course
POST   /teacher/courses/:id/copy        → 201 Course, the caller's own, with a copy of each list and test it uses
POST   /teacher/courses/:id/units       409 COURSE_FULL past 60 units (500 lessons)
PATCH  /teacher/units/:id | DELETE
POST   /teacher/units/:id/lessons | GET /teacher/lessons/:id | PATCH | DELETE   422 LESSON_INCOMPLETE {missing} for a
                                          published lesson without what its kind needs; 409 TEST_NOT_PUBLISHED
GET    /teacher/courses/:id/preview     → the published lessons, all open, as a student reads them
GET    /teacher/courses/:id/classes     → the caller's classes that have it, with their figures
POST   /teacher/courses/:id/classes     (teaching.assignments.write) {classIds, startsOn, pace: self_paced |
                                          unit_per_week}; 409 COURSE_NOT_PUBLISHED | CLASS_ARCHIVED
PATCH  /teacher/courses/:id/classes/:classId | DELETE   (teaching.assignments.write)
GET    /teacher/courses/:id/progress?classId=   (people.students.read) → {students, averageCompletion,
                                          currentUnitForMost, lastActivityAt, needAttention, lessons: [{id, done}]}
GET    /teacher/courses/:id/classes/:classId/students?attention=&q=   (people.students.read) → each student's lesson
                                          and why they need a look (§7.5), those who do first

# teacher: sharing (content.share, except Shared with me: workspace.teacher; R7)
GET    /teacher/directory/teachers?q=&limit= → {teachers}: at most 10 colleagues whose role opens the teacher
                                          workspace, disabled ones flagged, never the caller, a student or an
                                          anonymised account; q matches name and email without accents; 60/min
                                          per user
GET    /teacher/shares?kind=&resourceId= → {owner, grants}; owner or scope.all, else 403 SHARE_OWNER_ONLY (a
                                          grantee) or 404
POST   /teacher/shares                  {kind, resourceId, granteeIds (1-20), access, notify, message?} → 201 {grants,
                                          skipped: [{userId, code: SELF | NOT_A_TEACHER | ALREADY_SHARED | DISABLED}]};
                                          owner or scope.all; 30/h per user
PATCH  /teacher/shares/:shareId          {access} → ShareGrant | DELETE /teacher/shares/:shareId (Stop sharing) → 204
GET    /teacher/shared-with-me?kind=&q=&page=&limit= → {items, counts, page…}, newest grant first; a deleted
                                          resource left out
DELETE /teacher/shared-with-me/:shareId  → 204, the grantee only (Remove from my list)

# teacher: messages (workspace.teacher; announcements teaching.classes.write; R7, F2)
GET    /teacher/messages/threads?tab=all|direct|classes&q= → {threads}: channels of every non-archived class in
                                          scope and the caller's direct threads, newest first; with q, up to 20
                                          enabled students with no thread whose names or current class names
                                          match (candidate true); each direct row carries otherClassNames (F2)
GET    /teacher/messages/recipients?audience=students|colleagues&q=&classId=|mine=|inNoClass=&cursor=&limit=
                                          → {recipients, nextCursor} (F2): the New message picker; at most one
                                          students' filter, none for colleagues, else 400; by name, then id;
                                          30 by default, 50 at most; 60/min per user
GET    /teacher/messages/students/:studentId?before=|after=&limit= → {student, messages, contextEvents, nextBefore,
                                          latestId}; 30 by default, 50 at most; 404 for anyone who is not the
                                          caller's peer (since F2: a thread, or any student account), scope.all
                                          included
POST   /teacher/messages/students/:studentId {clientId, body?, attachmentId?} → 201 StaffMessage, or 200 with the
                                          message a repeated clientId made; 409 MESSAGING_NOT_ALLOWED when the
                                          student's account is disabled or no longer a student; 422 for a clientId
                                          used in another thread
GET    /teacher/messages/classes/:classId?before=|after=&limit= → {class, messages, nextBefore, latestId}; each
                                          post carries seenBy {seen, of}
POST   /teacher/messages/classes/:classId {clientId, body?, attachmentId?} → 201 StaffMessage; 409 CLASS_ARCHIVED;
                                          shares one budget with the direct posts: 30/min and 500/day per user
POST   /teacher/messages/students/:studentId/read | /classes/:classId/read {lastReadMessageId} → 204; the pointer
                                          only moves forward; 422 for a message of another thread
POST   /teacher/messages/attachments    multipart file → 201 {id, filename, bytes, mimeType, preview}, unsent until a
                                          post names it; a PNG or JPEG is decoded once for its preview
                                          ({width, height}, at most 640, or null past the decode budget);
                                          415 MEDIA_TYPE_UNSUPPORTED | IMAGE_DIMENSIONS | ATTACHMENT_HAS_MACROS;
                                          413 over 20 MiB; 20/h per user
GET    /teacher/messages/attachments/:id?variant=original|preview → {url, expiresAt}: a five-minute presigned GET,
                                          Cache-Control private, no-store; the thread's participants (a channel's
                                          readers, a colleague thread's two members), or the uploader while unsent,
                                          else 404; variant=preview signs the preview JPEG as {name}-preview.jpg,
                                          404 when there is none; 400 for another variant
GET    /teacher/messages/colleagues?q=  → {threads} (F2): the caller's colleague threads, newest first; with q, up to
                                          20 colleagues with no thread (candidate true); 60/min per user
GET    /teacher/messages/colleagues/:colleagueId?before=|after=&limit= → {colleague {id, name, avatarUrl, roleName,
                                          roleBuiltinKey, disabled, canPost}, messages, nextBefore, latestId};
                                          404 for a student, the caller, an account that opens only the Admin
                                          console, or a disabled colleague with no thread; 60/min per user
POST   /teacher/messages/colleagues/:colleagueId {clientId, body?, attachmentId?} → 201 StaffMessage, or 200 with
                                          the message a repeated clientId made; 409 MESSAGING_NOT_ALLOWED; 422;
                                          30/min and 500/day per user, apart from the other posts
POST   /teacher/messages/colleagues/:colleagueId/read {lastReadMessageId} → 204; 422 for a message of another
                                          thread

# teacher: Word imports (content.tests.write; the caller's own imports, §16)
GET    /teacher/imports/capabilities    → {intakeEnabled, processingEnabled, retention}
GET    /teacher/imports/limits          → {maxBytes, formats, pasteMaxCharacters}
POST   /teacher/imports                 {requestId, title, readWithAi?} → 201 WordImport, idempotent on requestId;
                                          422 VALIDATION_FAILED naming readWithAi when it is true and the server
                                          has no assistant or the caller lacks ai.use (§16)
GET    /teacher/imports?status=&status=&q=&page=&limit= → {items: [WordImportHistoryItem], facets}; every item
                                          carries reviewCounts {needsAction, toConfirm} or null
GET    /teacher/imports/:id             → WordImport with its current sources
POST   /teacher/imports/:id/sources     multipart .docx | .doc | .pdf → 201 ImportUploadReceipt
POST   /teacher/imports/:id/sources/text {uploadId, expectedRevision, text} → 201 ImportUploadReceipt (§16);
                                          400 over 100000 code points as sent, 413 over 100000 after NFC or 20000
                                          non-blank lines, 415 for a NUL or invalid UTF-8, 409 IMPORT_CONFLICT
GET    /teacher/imports/:id/sources/:sourceId/download → a 60-second URL; 410 IMPORT_FILES_REMOVED
POST   /teacher/imports/:id/process     → 202; 503 IMPORT_PROCESSING_UNAVAILABLE without a worker
POST   /teacher/imports/:id/cancel
GET    /teacher/imports/:id/review | PUT | POST /:id/review/adopt   the draft, the teacher's save, a newer machine draft
GET    /teacher/imports/:id/source?role= → one source's extracted blocks
POST   /teacher/imports/:id/commit      → one draft test

# teacher: AI assistant (ai.use; a suggestion only, nothing is saved; 501 AI_OFF without a provider)
POST   /teacher/ai/questions/generate   {source | testId + stimulusId, types (the five stored), count 1..8,
                                          level b1|b2|c1, explanations, language}
                                          → {items: [{type, prompt, options?, answerKey, explanation}], usage}
POST   /teacher/ai/tests/:id/check      {checks ⊆ key|clarity|giveaway|language, language?} → {findings: [{severity,
                                          questionId, number, type, title, issue, fix: {kind, description, label?,
                                          payload?}}], usage}; 422 for a draft with no question or over 120,000 characters
POST   /teacher/ai/tests/:id/variant    {changes ⊆ reword|reorder|distract, difficulty same|easier|harder} → {changes:
                                          [{questionId, number, kind, title, before, after, payload}], usage}; 422 as check
POST   /teacher/ai/questions/:id/explanation {language, length?} → {text, usage}; 422 without an answer key
POST   /teacher/ai/questions/:id/distractors → {items: [{text, why}] (up to 4), usage}; 422 unless a single or
                                          multiple choice question with a key
POST   /teacher/ai/gaps/distractors     {before, after, answers, options?} → {items: [{text, why}] (up to 4), usage};
                                          for a gap in a group's material as the builder holds it, saved or not: its
                                          sentence on either side of the gap, the answers it accepts (the word first)
                                          and its wrong options; reads nothing stored; 422 when the first answer holds
                                          no word
POST   /teacher/ai/attempts/:attemptId/answers/:questionId/score-suggestion
                                        → {score (0 to the points, steps of 0.5), confidence, reasons, comment, usage};
                                          also needs teaching.grading and the caller's readStudentAnswers (403
                                          AI_READ_OFF); 409 ATTEMPT_IN_PROGRESS | ATTEMPT_VOIDED; 422 for an answer the
                                          grader marked itself or the student left empty
POST   /teacher/ai/assignments/:id/insights → {basis, items: [{kind, title, body, action, questionNumbers, types}]
                                          (up to 4), usage}; the same gates; 422 when no paper is handed in
POST   /teacher/ai/bank/cleanup         {checks ⊆ duplicates|tags, language?} → {scanned, truncated, duplicates, tags,
                                          usage} over the caller's own questions only, even for scope.all; 3 an hour
GET    /teacher/ai/usage                → {month, used, allowance, left, paused, requests, pending, categories}
POST   /teacher/ai/credit-requests      {amount 1,000..100,000, reason} → 201 AiCreditRequest; 409 AI_REQUESTS_OFF |
                                          AI_REQUEST_PENDING; 5 an hour

# admin: roles (people.roles.manage unless noted)
GET    /admin/roles                     → {roles: [{id, builtinKey|null, name, description, icon, color, custom, userCount,
                                          permissions (without the hidden keys), revision, editable, inProgressAttempts}],
                                          catalogue: [{key, group, adminLocked}]}
POST   /admin/roles                     {name 1..60, description ≤300, copyFromRoleId?} → 201 RoleSummary (icon key-round,
                                          colour gray); 403 TARGET_ROLE_NOT_ALLOWED, 409 ROLE_NAME_TAKEN,
                                          422 ROLE_NOT_ASSIGNABLE (the Assistant as the source) | ROLE_LIMIT_REACHED (200 roles)
PATCH  /admin/roles/:id                 {name?, description?, icon?, color?, expectedRevision} → RoleSummary; 403
                                          TARGET_ROLE_NOT_ALLOWED, 409 STALE_WRITE | ROLE_NAME_TAKEN
PUT    /admin/roles/permissions         {changes: [{roleId, key, granted}] (1..200), expectedRevisions} → {roles}; one
                                          transaction, refused whole: 403 TARGET_ROLE_NOT_ALLOWED, 409 STALE_WRITE,
                                          422 ROLE_LOCKED | STUDENT_NEEDS_TAKE_TESTS | KEY_NOT_GRANTABLE | CANNOT_ACT_ON_SELF
GET    /admin/roles/assignable          (people.users.manage) → [{id, builtinKey|null, name, icon, color, studentTarget}]:
                                          roles within the caller's own permissions, without the Assistant

# admin: data export (system.data_export, Admin only; 501 EXPORT_OFF without import storage and the worker)
POST   /admin/data-exports              {includeAnswers} → 202 DataExport {id, status queued|running|ready|failed|expired,
                                          includeAnswers, bytes, createdAt, completedAt, expiresAt, downloadedAt, downloads 0..3}; 409
                                          EXPORT_IN_PROGRESS while any export is queued or running; 429
                                          RATE_LIMITED + Retry-After while the caller has an export from the last hour that
                                          has not failed (a failed export and a refused request do not count); 10 a minute per actor
GET    /admin/data-exports/:id          → DataExport; another admin's export is 404; a ready export past expiresAt reads expired
POST   /admin/data-exports/:id/download → {url, expiresInSeconds: 60}: a presigned attachment, `quizzivy-export-YYYYMMDD.zip`,
                                          up to three times, by the requester (each signing audited, DataExport.downloads
                                          counts them); 404 for another admin's export, 410 EXPORT_UNAVAILABLE unless it is
                                          ready, unexpired and signed fewer than three times; 10 an hour per actor

# admin
GET    /admin/users                     (people.users.manage) ?tab=all|teachers|students|admins|disabled
                                          &status=must_change_password|never_signed_in &q &email (exact)
                                          &page &limit (10, 20 or 50) → {items: AdminUserRow[], page, facets}
GET    /admin/users/:id                 (people.users.manage) → {user, createdBy|null, classes (≤ 20), ownedContent,
                                          inProgressAttempts, activity (≤ 8), can}; 404
POST   /admin/users                     (people.users.manage) {fullName, email, roleId, classId?, delivery: email_link |
                                          temporary_password} → 201 {user: AdminUserRow, temporaryPassword?} with
                                          Cache-Control: no-store; 403 TARGET_ROLE_NOT_ALLOWED, 404, 409 EMAIL_TAKEN,
                                          422 ROLE_NOT_ASSIGNABLE | PASSWORD_SIGN_IN_DISABLED
PUT    /admin/users/:id/role            (people.roles.manage) {roleId} → AdminUserRow; 403 TARGET_ROLE_NOT_ALLOWED, 404,
                                          409 LAST_ADMIN | USER_OWNS_CONTENT {classes, tests, questions, media, assignments}
                                          | STALE_WRITE, 422 CANNOT_ACT_ON_SELF | ROLE_NOT_ASSIGNABLE
POST   /admin/users/:id/disable         (people.users.manage) → AdminUserRow; 403 TARGET_ROLE_NOT_ALLOWED, 404, 409
                                          LAST_ADMIN | STALE_WRITE, 422 CANNOT_ACT_ON_SELF
POST   /admin/users/disable             (people.users.manage) {userIds 1..100} → {disabled: [id], failed: [{userId, code}]}
POST   /admin/users/:id/enable          (people.users.manage) → AdminUserRow; 403, 404, 409 STALE_WRITE
POST   /admin/users/:id/sign-out        (people.users.manage) → 204; 403, 404, 409 STALE_WRITE
POST   /admin/users/:id/reset-password  (people.users.manage) {delivery: email_link | temporary_password} →
                                          {temporaryPassword?} with Cache-Control: no-store; 403, 404, 409
                                          ACCOUNT_DISABLED | STALE_WRITE, 422 CANNOT_ACT_ON_SELF | PASSWORD_SIGN_IN_DISABLED,
                                          501 without sending
POST   /admin/users/reset-passwords     (people.users.manage) {userIds 1..100 (1..40 for temporary_password), delivery}
                                          → {items: [{userId, fullName, email, temporaryPassword?}], failed: [{userId,
                                          code}]}, no-store; 422 PASSWORD_SIGN_IN_DISABLED, 501
POST   /admin/users/:id/transfer-content (scope.all) {toUserId, notify?} → {moved {classes, tests, questions,
                                          questionGroups, media, assignments}, leftBehind {imports, students}}; 403
                                          TARGET_ROLE_NOT_ALLOWED, 404, 409 USER_NOT_DISABLED | STALE_WRITE, 422
                                          INVALID_RECIPIENT; 10 a minute per actor (§5.7)
DELETE /admin/users/:id                 (people.users.manage) a disabled student only, else 409 RESOURCE_NOT_ARCHIVED;
                                          403 FORBIDDEN when the subset rule refuses,
                                          409 RESOURCE_REFERENCED {referencedBy}
POST   /admin/docs-session              (system.api_reference) opens the API reference for fifteen minutes (§5.5)
GET    /admin/api-reference             (system.api_reference) → {openapi, version, endpointCount, groups [{tag, count}]}, read once per
                                          process; 60/min and 600/h per actor
GET    /admin/api-reference/openapi.json (system.api_reference) → api/openapi.yaml as JSON, an attachment, no-store;
                                          10/min and 60/h per actor
POST   /admin/user-imports/preview      (people.users.manage) multipart {file, defaultRole: student | teacher,
                                          delivery: email_link | sheet} → {rows, newAccounts, existingEmails {count,
                                          sample ≤ 5}, invalid [{row, field, code}] ≤ 50, invalidCount, classes
                                          [{id, name}], emailBudget {remainingToday, limit} | null}; writes nothing;
                                          10 a minute per actor; 403 TARGET_ROLE_NOT_ALLOWED, 413
                                          USER_IMPORT_FILE_TOO_LARGE, 422 USER_IMPORT_* | CSV_NOT_UTF8 | XLSX_MACROS |
                                          XLSX_ENCRYPTED | PASSWORD_SIGN_IN_DISABLED, 501
POST   /admin/user-imports              (people.users.manage) the same plus requestId → 202 UserImportJob {id, status,
                                          total, processed, created, skipped, invalid, delivery, sheet | null, errorCode?};
                                          the same requestId returns the same job; 5 an hour per actor; 422
                                          USER_IMPORT_NOTHING_TO_CREATE besides the preview's codes
GET    /admin/user-imports/:id          (people.users.manage) → UserImportJob; another user's job is 404
POST   /admin/user-imports/:id/sheet    (people.users.manage) the importer only → text/csv attachment, no-store,
                                          full_name,email,role,class,temporary_password; once: 410 SHEET_UNAVAILABLE
                                          afterwards, for an email job, before the job is done and after 24 hours;
                                          404 for another user's job; 5 a minute per actor; 501

# admin: classes across teachers (scope.all; T-R5.11)
GET    /admin/classes                   ?tab=active|archived&q&teacher=disabled&page&limit (10, 20 or 50) → {items: [{id,
                                          name, scheduleLabel, room (derived, R8), schedule, teacher {id, name, avatarUrl, disabled} | null,
                                          studentCount, joinCode {code, expiresAt, maxUses, usesCount} | null, createdAt}],
                                          page, facets {active, archived}, disabledTeacherClasses}; every code in full, so
                                          no-store and 60/min and 600/h per actor
POST   /admin/classes                   {name, teacherId, scheduleLabel?, room?} → 201 Class, self-join on, with a code
                                          issued as rotateJoinCode's defaults while joining by code is on; 422
                                          INVALID_RECIPIENT for a teacher who is not active or lacks workspace.teacher
PUT    /admin/classes/:id/teacher       {teacherId, notify?} → Class; members, code and assignments stay; 404, 422
                                          INVALID_RECIPIENT; naming the current teacher writes nothing

# admin: organization settings (system.settings.write)
GET    /admin/settings                  -> OrganizationSettings {organization, signIn, retention, limits, limitDefaults, revision,
                                          updatedAt, updatedBy}
PUT    /admin/settings                  {organization, signIn, retention, limits?, expectedRevision} -> OrganizationSettings; 400
                                          VALIDATION_FAILED per field | 409 STALE_WRITE | 422 SIGN_IN_POLICY_LOCKOUT; a save
                                          that changes nothing keeps the revision and writes no audit row
POST   /admin/settings/sign-in-impact   {signIn} -> {affectedUsers, affectedAdmins, activeAdmins, actorLocked}; writes nothing
POST   /admin/settings/retention-impact {retention} -> {answers {attempts, answers} | null, focusEvents, accounts {anonymise,
                                          skippedOwners} | null}: what tonight's sweep would do under it (§13.3); writes nothing
POST   /admin/settings/logo             multipart {file, variant light|dark} -> {sha256, type, width, height}; 413 | 415
                                          MEDIA_TYPE_UNSUPPORTED (not a PNG) | MEDIA_UNREADABLE | IMAGE_DIMENSIONS; 20 an hour

# admin: terms (system.settings.write; R8, DG-93)
GET    /admin/settings/terms            → {items [{id, name, startsOn, endsOn, state current|upcoming|past}]}, newest
                                          first, state on today in the caller's zone
POST   /admin/settings/terms            {name, startsOn, endsOn} → 201 Term | PATCH /:id {name?, startsOn?, endsOn?}
                                          → Term | DELETE /:id → 204; dates inclusive; 400 naming endsOn before
                                          startsOn, or a blank name; 409 TERM_OVERLAPS {termId, name}, from the
                                          exclusion constraint; audited term.created, term.updated, term.deleted

# admin: audit log (system.audit.read; §13.4)
GET    /admin/audit-log                 ?category=accounts|classes|attempts|tests|media|imports&q&range=today|7d|30d|all|custom
                                          &from&to&page&limit (default 10) → {items: [AuditEntry], page, pageSize, total, facets},
                                          newest first; 60/min and 600/h per actor
GET    /admin/audit-log/export          ?period=7d|30d|year&format=csv|json&category&q → an attachment, no-store, streamed;
                                          422 EXPORT_TOO_LARGE over 100,000 entries; audited as audit.exported; 5/min and
                                          30/h per actor

# admin: readings (R5, T-R5.18); a section is null without its key
GET    /admin/overview                  (workspace.admin) → {organizationName, people|null, classes|null, dailyActive|null,
                                          attention, recentChanges|null, storage|null}: people and dailyActive need
                                          people.users.manage, classes scope.all, recentChanges system.audit.read, storage
                                          system.settings.write; attention rows with a count of zero are left out
GET    /admin/summary                   (workspace.admin) → {mustChangePassword|null, newLeads|null}: null without
                                          people.users.manage and system.leads
GET    /admin/usage                     (system.settings.write) → {seats, teachers, storage, media, imports, email, database,
                                          attemptsKept, aiCredits|null, warnAtPercent}: each limit resolved as §5.6 says,
                                          null where there is none

# admin: consultation requests (system.leads, Admin only; R11, §9.1)
GET    /admin/leads?status=new|contacted|closed&q=&page=&limit=   → the requests, newest first; q matches the name without
                                          case or accents, or the number by its digits
GET    /admin/leads/:id                 → Lead
PATCH  /admin/leads/:id                 {status?, note? (≤ 1000)|null} → Lead; a new status records who and when. Audited as
                                          lead.updated: the status before and after and whether the note changed, never
                                          the note, the name or the number
DELETE /admin/leads/:id                 → 204, for good; audited as lead.deleted, without the person

# admin: AI credits (ai.credits.manage)
GET    /admin/ai/credits                → {month, pool, daysToGo, onPace, withinPool, allowances, active, idle,
                                          teachers, requests, rules}
PATCH  /admin/ai/rules                  {defaultAllowance?, warnPercent? 50..99, onTeacherLimit? pause|request}
                                          → {rules, rewritten}
POST   /admin/ai/credits/additions      {credits} → 201 AiPool; the approval to spend beyond the plan
PUT    /admin/ai/teachers/:userId/allowance {custom?, credits?, paused?} → AiTeacherMonth; 409
                                          AI_ALLOWANCE_BELOW_USE; the subset rule applies (FORBIDDEN)
POST   /admin/ai/credit-requests/:id/approve | /decline → {request, allowance}; 409 AI_REQUEST_DECIDED |
                                          AI_REQUEST_EXPIRED; the subset rule applies

# student
POST   /app/classes/join                {joinCode} → Class      (already-authed path)
GET    /app/classes                     → MyClass rows; since R8 each carries schedule and room, derived as
                                          the teacher's are, and no date, note or count
GET    /app/week?start=YYYY-MM-DD       → {start, end, days [{date, items}] (7)}; learning.take_tests (R8): start is
                                          moved to its ISO week's Monday in the student's zone, today's week by
                                          default; items are {kind: session, classId, className, startsAt,
                                          durationMinutes, room, note, cancelled} for the classes the student is
                                          a member of now, not archived, and {kind: due, assignmentId, title,
                                          closesAt, state not_started|in_progress, durationMinutes|null} for
                                          the assignments that close for them in the week, not handed in
GET    /app/grades?classId=&before=&limit= → StudentGrades {classes [{id, name}], average|null, skills [{skill,
                                          percent}], items, nextBefore|null}; learning.take_tests (R9): the
                                          caller's own results, one item per assignment handed in, newest
                                          first, before an instant (exclusive), limit 20 (at most 50); classes
                                          are the student's classes with results; an item is {assignmentId,
                                          attemptId, title, class|null, submittedAt, display score|pending|
                                          submitted} with score, max, percent and band present only with
                                          display score (§9); average and skills over those items only; a
                                          classId the student is not a member of 404
GET    /app/assignments                 → {dueNow,upcoming,completed}; a card with a live attempt
                                          carries liveAnsweredCount
GET    /app/assignments/:id
POST   /app/assignments/:id/attempts    → create or resume → Attempt + ordered questions + sessionId
                                          409 MAINTENANCE_SCHEDULED {startsAt, endsAt} for a strict
                                          start that would run into a window; a flexible start
                                          only while one is under way, and moved through each
                                          window scheduled ahead (§13.9)
                                          startOrResumeAttempt accepts resume; a Continue never
                                          starts an attempt (#237)
GET    /app/attempts/:id                → Attempt + questions + serverTime + audioPlays
                                       a question's audio and a group recording's policy are
                                       StudentAudioPolicy: maxPlays, allowSeek, showTranscriptAfterSubmit
                                       and allowPause, all present
                                       optional session names the tab's held session;
                                       a different session on a live attempt answers
                                       200 with superseded:true, that held session id,
                                       and an empty beacon token, without a write
PATCH  /app/attempts/:id/answers        {sessionId,answers:[...],events:[...],activeMs?} → {savedAt, serverTime, deadlineAt}
POST   /app/attempts/:id/late-answers   {sessionId, answers: {questionId: {answer, typedAt?}}} → {receivedAt, late, notKept};
                                          answers that missed the deadline (T-V11.2, below)
POST   /app/attempts/:id/events         standalone flush (sendBeacon path); takes activeMs? as a save does (F1)
POST   /app/attempts/:id/audio-play     {questionId,sessionId?} → {plays, maxPlays}; 409 SESSION_SUPERSEDED | ATTEMPT_CLOSED | DEADLINE_PASSED
POST   /app/attempts/:id/group-audio-play {recordingId, playId, sessionId} → the count of a recording a group shares
                                          (§11.5); a playId sent again counts once, and for another recording is 409
                                          PLAY_ID_CONFLICT; else as audio-play
POST   /app/attempts/:id/submit         idempotent; 409 if already closed; 409 DEADLINE_NOT_REACHED
                                          {deadlineAt} for timer_expired more than 5 s early
GET    /app/attempts/:id/result         → Attempt + review policy + sections + questions,
                                          each question naming its sectionId
GET    /app/media/:assetId/url          → short-lived signed URL
GET    /app/flashcards                  → {dueToday, minutes, nextDue, lists, streak} (R10)
GET    /app/flashcards/session?listId=|lessonId= → {cards (50 at most), remaining}; due words first, then new ones
POST   /app/flashcards/reviews          {reviewId, wordId, grade: again | hard | good | easy, lessonId?} → {dueAt,
                                          intervalDays, known}; a reviewId sent again changes nothing
GET    /app/courses                     → the courses of the student's classes, with what comes next (R10)
GET    /app/courses/:id                 → StudentCourse: units and lessons with their state, and what a closed unit
                                          waits for
GET    /app/lessons/:id                 → StudentLesson; 409 LESSON_LOCKED names what comes first and holds none of
                                          the lesson
POST   /app/lessons/:id/complete        → {done, total, next}; a reading, a video or a listening lesson, else 400
GET    /app/messages/threads            → {threads}: the student's direct threads and the channels of their current,
                                          non-archived classes that have a post (R7, learning.take_tests)
GET    /app/messages/teachers/:teacherId?before=|after=&limit= → {teacher {id, name, avatarUrl, classNames, former,
                                          canPost}, messages, nextBefore, latestId}; 404 for a teacher the student
                                          has no thread with and no current, non-archived class of
POST   /app/messages/teachers/:teacherId {clientId, body} → 201 StudentMessage (text only); 409
                                          MESSAGING_NOT_ALLOWED; 422; 10/min and 200/day per user
GET    /app/messages/classes/:classId?before=|after=&limit= → {readOnly: true, class, teacher, messages, nextBefore,
                                          latestId}; a POST to the path answers 405 with Allow: GET
POST   /app/messages/teachers/:teacherId/read | /classes/:classId/read {lastReadMessageId} → 204
GET    /app/messages/attachments/:id?variant=original|preview → {url, expiresAt}, for a file in a thread the
                                          student reads; variant as for staff
```

**Prefixes.** `/teacher/*` holds the teaching operations, `/admin/*` the platform's, `/app/*` the student's (the API keeps the prefix the web's addresses dropped, §5.8) and `/auth/*` the caller's own session and account; `/me/*` accepts only the `self` requirement. Every operation that requires a bearer token declares its permission as `x-permission` (§5). Under `/teacher/*` and `/app/*`, an id the caller does not reach answers exactly as a missing one does. The v0.7.0 paths under `/admin/*` that moved no longer answer (T-R5.36, T-R3.3): each gets the same `404` as any path the contract does not declare. `GET` and `POST /admin/classes` are the Admin's `listAllClasses` and `createClassForTeacher` (D-053), so a teacher's token gets `403` there.

**`User`** adds only optional `displayName` and `avatarUrl`; it never carries
phone, locale, timeZone or preferences. Student class/intro/join-preview teacher
names use the chosen display name, falling back to full name, without a new
private field. `CurrentUser.avatarUrl` is the caller's photo as a presigned GET valid 24 hours, set by `PUT /me/avatar` and cleared by `DELETE /me/avatar` (T-R4.8); `User` leaves it unset until a list that shows other people's photos has its own task.

**`CurrentUser`** adds optional private `phone`, `locale`, `timeZone` and
`preferences` to `User`'s fields, plus `permissions`, the keys the user's role holds in catalogue order, and `workspaces`, the consoles the user may open (`teacher`, `admin`, `app`). Only a response about the caller carries it: login, Google sign-in, `GET` and `PATCH /auth/me`, and `POST /auth/google/link`. A payload about someone else, such as the student on an attempt under review, carries `User`, so one user's permissions never reach another user's payload.

`deleteClass` and `deleteUser` answer `RESOURCE_REFERENCED` with `details.referencedBy`, which names what still references the row: `assignments`, `attempts`, `audit`, `members`, `owned_content` or `other`. Later releases add values, and a client treats one it does not know as `other`. The other permanent deletes (`deleteAssignment`, `deleteTest`, `deleteTestVersion`, `deleteQuestionGroup`) answer `RESOURCE_REFERENCED` without details.

**During a maintenance window**, every route answers `503 MAINTENANCE`, with `details {startsAt, endsAt}`, `Retry-After` (seconds until the end) and a vi/en message. The exceptions are `GET`/`HEAD` `/livez`, `/healthz` and `/public/status`. The 503 comes before authentication and rate limiting, so an expired token also gets it. A `POST /auth/logout` refused this way still clears the refresh and docs cookies when it carried the refresh cookie. The family is not revoked: the device is signed out, but a copy of the token held elsewhere stays usable for as long as it is rotated, because each rotation renews the lifetime and the cleared cookie can no longer trigger reuse detection; only a password reset, a disable or a password change ends it. The same holds for a logout the limiter refuses (429) and one whose revoke fails (500).

**A request the contract does not describe** is answered in the envelope, in the caller's language and with the request id. A path nothing serves answers `404 NOT_FOUND`, without the maintenance window being read. A path the router cleans (`//auth/me`, `/a/../b`) is first redirected to the cleaned path with 307, as before. A path under a method it does not serve answers `405 METHOD_NOT_ALLOWED` with an `Allow` header naming the methods it does serve; during a window it answers the 503 as every request to that path does. `HEAD` is answered as `GET` without a body on the operations that need no token (`GET /public/status`), and on `/livez` and `/healthz` as before; on a `GET` that needs a token it answers the same 405, with or without a token. Neither answer reaches a handler or spends a rate-limit bucket.

**Body readers and refusals.** The rate limiter's body key reads first on
login, Google sign-in, join preview and in-app join; the body-limit middleware
reads next, and the contract validator reads the buffered body last. A
non-streamed body the limit middleware cannot finish reading answers
`408 REQUEST_INCOMPLETE`: the request may be sent again. The earlier body-key
reader can swallow a read error on those four operations, so a declared body
that ends early can still answer 400 instead of 408. Streamed uploads have
separate handling. Every operation taking a JSON body declares the
validator's 400 response; malformed or schema-invalid bodies are
`400 VALIDATION_FAILED`, and so is a request that carries the character U+0000 in
a body string, a body member name, a query parameter or a path segment (v0.83).

**The AI assistant** (D4). With no provider (`ANTHROPIC_API_KEY` unset, so `Assembly.AI` is nil) every `/teacher/ai/*` and `/admin/ai/*` operation answers `501 NOT_IMPLEMENTED` with the code `AI_OFF`, before it reads anything, and `PublicStatus.ai` is false. Otherwise a suggestion operation, which needs `ai.use`, goes in this order: it reads what it will send through the caller's own scope (another teacher's id answers as a missing one), reserves its feature's ceiling in credits (generate 200, check 300, variant 300, explanation 20, wrong options 20, score 30, insights 60, bank clean-up 200), calls the provider, and ends the reservation with `Finish`, the one place that settles or releases. `Finish` settles what the provider billed, including the tokens of a refusal or of an answer that could not be used, and releases the rest, also when the handler panics or the caller goes away. The answer carries `usage {credits, left}`.

- **Refusals.** A paused teacher is refused before any lock: `403 AI_PAUSED`. An allowance or a pool that cannot cover the ceiling is `402 AI_CREDITS_EXHAUSTED` with `details.scope` `teacher` or `pool`, and nothing is held. `403 AI_READ_OFF` is a teacher whose `readStudentAnswers` is off asking for a feature that sends a student's answer. A provider that stays down after three retries, refuses, answers something no decoder can use, or rejects the request (a bad key or account, logged at ERROR for an operator) is `503 AI_UNAVAILABLE` with `Retry-After: 30`, and nothing is written. The other codes are `AI_REQUESTS_OFF`, `AI_REQUEST_PENDING`, `AI_REQUEST_DECIDED`, `AI_REQUEST_EXPIRED` and `AI_ALLOWANCE_BELOW_USE`.
- **The bank clean-up is one pass.** It reserves its 200 credits once, before the first call, and plans only the calls whose worst case at the configured prices fits that reservation. It makes at most five calls at the same time (up to four of 50 questions to tag, and one that judges the closest pairs of prompts) inside 45 seconds, which with the 10 seconds allowed to settle keeps it under the proxy's 60-second idle timeout, and ends with one `Finish` of the usage of every call the provider billed, on success, on a failed call, when the caller goes away and when a call panics. A call that fails, a call cut off by the time and a call the reservation could not cover leave what the other calls found in the answer with `truncated` true, and what was billed is settled; only a pass in which no call gave a usable answer is `503 AI_UNAVAILABLE`. A rewording that shares few words with the original is not found, and neither is a prompt typed without its diacritics next to its accented twin, because pairs are chosen by the words their prompts share, as typed; a duplicates call too long for its cap is cut to the best pairs that fit and the answer is `truncated`, never refused.
- **A variant is one pass.** It reserves its 300 credits once and asks about the questions 8 to a call, at most five calls at the same time inside the clean-up's 45 seconds, ending with one `Finish` of what every call was billed. The changes of the calls that answered usably are returned in paper order, and a question whose call failed or was cut off by the time gets no change; only a pass in which no call gave a usable change is `503 AI_UNAVAILABLE`.
- **What a suggestion is checked against.** A score is moved to the nearest multiple of 0.5 up to the question's points; a wrong option that repeats an option is dropped; a clean-up tag for a question the call did not ask about, and a duplicate pair the call did not offer, are dropped; a formatted question is read for its words and never rewritten.
- **What leaves the system (D20).** Each prompt carries only what its feature needs. Generate: the pasted or chosen passage, or a standalone run's topic (its first 8,000 characters), the types, count, level and language; a run fitted to a section also sends the section's title, instructions and the type and prompt of each of its questions, group members included (at most 8,000 characters, no key). Check and variant: the draft's prompts, options, keys, explanations and passages, up to 120,000 characters; a check and a variant read the members of the test's groups with their groups' passages. Explanation and wrong options: the one question. Bank clean-up: the prompts, types and tags of the caller's own questions, newest first, at most 2,000 read, named q1 to qN in every call so that no id is sent; no call carries more than 50 questions to tag (the first 200 that have no tags, with the tags the bank already uses so a suggestion reuses them) or more than the questions of the 100 closest pairs of prompts, and a question without a pair is never sent for duplicates. Score: the question, its accepted or sample answers and the student's answer text. Insights: per question the correct rate and the eight most frequent wrong answer texts with their counts. No operation sends a student's name, email, id or class, an attempt id, or who wrote what; `operations_test.go` and `ai_flow_test.go` assert it with a fixture whose student is named in every other field. The two features that carry a student's words also need `teaching.grading`, and the score suggestion only for a short answer waiting for a mark by hand. No AI response reaches a student payload.
- **The subset rule.** The three Admin writes that name one teacher (`setAiAllowance`, which also pauses and resumes, and the two credit-request decisions) call `access.CanActOn`; a target outside the subset answers `403 FORBIDDEN`. `cmd/maintenance ai-credits` runs the same handlers as System and is not asked.
- **Limits per signed-in user.** The seven suggestions and the console writes 10 a minute and 100 an hour, the bank clean-up 3 an hour, the credit request 5 an hour, and the two reads (`getAiUsage`, `getAiCredits`) 60 a minute and 600 an hour.
- **Notifications.** Three kinds join the nine, all for the teacher's bell and none with a switch: `ai.allowance_warning` (once a month, when use crosses the warning share), `ai.credit_request` (to every holder of `ai.credits.manage`) and `ai.credit_request.decided`. Their params are `used`, `allowance`, `credits`, `teacherName` and `decision`.

**Notifications** (R4). `GET /me/notifications`, `POST /me/notifications/read`, `GET /me/summary` and the switches (five in R4, seven since R7, eight since R10) are the caller's own and need only `self`. A notification is a `kind` and its `params`; the server sends no sentence and the reader's console words it. Fourteen kinds exist: for a teacher `attempt.submitted`, `attempt.flagged`, `assignment.closing`, `class.joined`, `join_codes.rotated`, the three AI kinds above, `content.transferred` (T-R5.10) and `class.teacher_changed` (T-R5.11), and for a student `assignment.opened`, `assignment.due_soon`, `assignment.extended` and `result.ready`. Five switches govern seven of them: `attempt.submitted`, `attempt.flagged`, `assignment.closing` and `result.ready` each their own kind, and `assignment.due_soon` the student kinds `assignment.opened`, `assignment.due_soon` and `assignment.extended`. `class.joined`, `join_codes.rotated`, the three AI kinds, `content.transferred` and `class.teacher_changed` have none. A switch that is off writes nothing. A list is newest first, 20 by default and 50 at most, and is the only keyset list in the contract (`before`); every other list is offset-paginated (O-20). `audience` (v0.79) narrows a list, a count and a marking to one console's kinds.

*Who is told, and when.* A notification is written after the change that caused it has committed, under a budget of its own that the end of the request does not cancel; a failure is logged and never fails the request. The teachers are the assignment's creator and the teachers of a target class the student belongs to (`visibility.PaperReaders`, the rule that lets a teacher see a paper, read the other way), each once, so a teacher of another class is told nothing about this student. `attempt.submitted` merges the papers handed in on one assignment into one notification per fifteen minutes, a timed-out paper being a hand-in; `attempt.flagged` is written once, when the integrity policy flags a paper, and never for a teacher's own flag or under `warn`; under a flexible assignment (F1) the first counted absence flags the paper, and each later counted absence on a flagged flexible paper writes the notice again with the new `focusLost`, under a key of its own for each quarter of an hour on the clock (`flagged:<attemptId>:<bucket>`), so a teacher holds at most one such notice per attempt for each quarter of an hour, which each later absence in it updates and marks unread again; `class.joined`, which has no switch, on a join by code; `join_codes.rotated` by the start-up rotation (§6.1), which R5 removed (T-R5.1): the kind stays so that what it wrote still reads, and nothing writes it now. The student is told `assignment.extended` when `notify` is true on an extension (everyone whose close it moved) or on an override that moves a close (those it gave time past the assignment's own close), and `result.ready` when a teacher finishes grading and the review policy shows the score at that moment; a `result.ready` notification carries the title and the attempt, never a score. *Due-time items.* `GET /me/summary` and `GET /me/notifications` first write what the passing of time has earned the caller, at most once in five minutes per caller in the serving process; there is no timer and no job. A moment older than seven days is not made up, a row the caller already holds is left as it is, read or not, and a switch that is off writes nothing. For a student: `assignment.opened` (when the assignment opened or was published, whichever is later), `assignment.due_soon` a day and an hour before the student's own close (an override and an early close included) while they have handed nothing in and have an attempt left and the test was available at that moment, and `result.ready` at the close of an `after_close` release for a paper with nothing waiting for a mark. For a teacher: `assignment.closing` an hour before the assignment's close, with the number of students they reach who have not handed in and whose own close is the assignment's. A close that moves earns its reminders again.

**Notifications and email in R7.** Five kinds join the fourteen: `content.shared` (to each new recipient of a share sent with "Send a notification": the sharer, the kind, the name, the access and the message) and `test.published_by_collaborator` (to a test's owner when a Can-edit recipient publishes), neither with a switch; `message.received` (a staff member's, per direct thread, a colleague thread's too since F2, with `colleagueId` in its target and no class) and `message.from_teacher` (a student's, per thread or channel, with the class's name for an announcement), both under the `message.received` switch; and `summary.weekly`, the teacher's Monday summary of the week before, under its own switch, off in the app by default. A message item is one per reader per thread: while the thread stays unread each new message adds to its count, changes its excerpt and gives it a new id and `createdAt`, so a client must not key it by id across polls; it is marked read when the reader's pointer leaves nothing unread. Each switch's `email` sends that event's email, and a student's one switch covers both channels (DG-82). The emails are the flagged attempt (under flexible, one more for each quarter of an hour that writes a repeat, F1), the announced extension, the immediate result, the share, the change of teacher (to both teachers), the 15-minute submissions digest, the new message (ten minutes after it, only while the thread is unread, at most once per thread per 30 minutes), the due-soon reminders a day and an hour before the student's close, the teacher's closing warning, the after-close result for a graded paper, the weekly summary, and the AI assistant's three, which have no switch. An email names the sender and the class and links to the page on its recipient's host; it never carries a message body, a code, a password or a score, and it ends with a link to the recipient's notification settings. Times are in the centre's zone (`APP_TIMEZONE`). `NOTIFY_EMAIL_EVENTS` turns any event's email off for everyone. An address on the suppression list gets nothing (`receiveEmailEvents`).

**Late answers** (T-V11.2, `docs/plan/20-data-model.md` §76). `sendLateAnswers` takes the answers a tab could not save before its paper's time ran out, from the session that holds the attempt, and keeps them in a table of their own that no mark, count or queue reads. A paper still open past its deadline is closed first, as the timer would have. `409` says why nothing was kept: `DEADLINE_NOT_REACHED {deadlineAt, serverTime}` when there is time left after all, because the deadline was extended meanwhile or the device's clock runs ahead; `ATTEMPT_CLOSED {questionIds}` for a paper handed in before its deadline, or that went on elsewhere and has ended there, naming the questions whose answer in the request is not the one that counts; `SESSION_SUPERSEDED` for one that went on elsewhere and is still open; `ATTEMPT_VOIDED`. The first answer to a question that arrives stands, so sending again changes nothing. An answer that is blank or equal to the one that counts is not kept, because nothing is missing. The reply names every other question of the request in one of two lists: `late` when this very answer is kept for the teacher and does not count, `notKept` when it neither counts nor is kept, because the device itself says it was typed after the deadline, another late answer to the question arrived first, or it does not fit the paper.

The teacher's review carries `lateAnswers` by question: the answer, `receivedAt`, `lastHeardAt` (the last sign of the paper before its deadline that the server still holds: an answer saved, time reported, an integrity event, or the start) and `resultReleased` (whether the student could already read something of this paper's result when it arrived: the score of each question, the correct answers, the explanations, or a recording's transcript; a result that was out counts even if the assignment was opened again since), which are the server's own, and `typedAt`, which is the device's word. `acceptLateAnswers` puts the late answers of the questions it names in the place of the ones that count and marks them as at hand-in; a mark given by hand to an answer that is replaced goes with it, a graded paper that now holds an answer waiting for a mark goes back to being graded, and what was replaced stays in `replaced`. A mark names the answer it is for: the teacher's three reads (the review, the grading queue and the answers to one question) carry `answerVersion`, 1 for the answer the paper closed with and 2 for a late one accepted in its place, and `gradeAttempt` takes it back with each item. When the answer that counts is another one by then, nothing of the request is saved and it is refused with `409 STALE_WRITE {questionIds}`. An item without `answerVersion`, as clients before v1.2.2 send it, is saved as before. The audit entry `attempt.late_answers_accepted` holds the questions and the score before and after, never the student's words. The student's result carries `lateAnswer` on a question, with `accepted`. The teachers of the paper get one `attempt.late_answers` per attempt, in the app only. The data export (T-R5.15) holds `late_answers.csv` beside `answers.csv`.

**Notifications in v1.1** (T-V11.4, T-V11.5, T-V11.14). Where the paragraphs above differ, this one holds.

*The switches* are eleven, and each governs the kind of its name and the kinds beside it:

| Switch | For | Also governs |
|---|---|---|
| `attempt.submitted` | a teacher | `attempt.late_answers` (T-V11.2) |
| `attempt.flagged`, `assignment.closing`, `summary.weekly` | a teacher | |
| `content.shared` | a teacher | `content.transferred`, `test.published_by_collaborator`, `class.teacher_changed`, `session.changed_by_colleague` |
| `assignment.opened` | a student | `assignment.extended`, `assignment.rescheduled`, `assignment.reopened`, `assignment.deleted`, `attempt.extended`, `course.assigned` |
| `assignment.due_soon` | a student | `assignment.missed` |
| `result.ready` | a student | `result.changed` |
| `session.changed` | a student | |
| `practice.reminder` | a student | |
| `message.received` | both | `message.from_teacher` |

`attempt.reset`, `attempt.voided`, `class.joined`, `class.enrolled`, `class.removed` and the three AI kinds have no switch. `session.changed` stops a student's email alone: the bell always has it. `practice.reminder`, `course.assigned` and `attempt.late_answers` have no email. `join_codes.rotated` is gone from the contract, since nothing wrote it.

*Due-time items* are written for every account by the scheduler that sends the email, at the moment they fall due; reading the bell still writes what is missing. `assignment.opened` is emailed. A due-soon moment that is the moment the test opens is dropped. A reminder that waited for the daily email limit is checked again when it is sent, says the time that is left then, and is not sent for a test that closed meanwhile.

*A class's sessions.* The first change sent with `notify` opens a notice for the class: `session.changed` goes to its enabled students at once, and one email ten minutes later says how things then stand. The changes of those ten minutes join it, one entry for each session or series with the time the class last knew and the time it is now, and one put back as it was leaves it; when none is left the item goes and no email is sent. A change without `notify` corrects an entry still waiting and tells nothing of its own. A repeating session is told once and never week by week, and a session that is over both as it was and as it would be is never told. The class's teacher gets the same as `session.changed_by_colleague` when somebody else made the change. The note is sent as written.

*A student's tests.* To the assignment's enabled students who have not handed in: `assignment.rescheduled` for a change of the window of a published assignment, compared to the minute, with the open and the close each student then has, at once in the bell and in one email ten minutes after the first change (not for `closeNow`, and not for a student whose own dates it does not change); `assignment.reopened`; `assignment.deleted`, only when it had opened; and `assignment.missed`, once, at 07:00 on the student's own morning after their close. A test of a course lesson is never `missed` or `rescheduled`. To the student of the attempt: `attempt.extended` with the minutes, `attempt.reset`, `attempt.voided`, and `result.changed`, the one kind that carries a score, with the old and the new mark, while the review policy shows them the score. A reason written for the activity log is never sent.

*Courses and classes.* `course.assigned` once for a student who is in several of the classes, and not for one who had the course; `class.enrolled` and `class.removed` when somebody other than the student does it, and not for an archived class. The units that the day itself opened are named in the evening's `practice.reminder`.

*Email to a student.* At most three of these emails on one of the student's own days. The rest wait for one email at 07:00 the next morning, which leaves out what was read in the app by then and counts as one of that day's three. One that would come too late there, for a session or a close before that morning, is sent at once.

**The review options and the note.** `review.release` is `on_submit` or `after_close`; `review.showClassAverage` and `studentNote` are the teacher's other two choices. On `createAssignment` an omitted field takes its default (`on_submit`, false, no note); on `updateAssignment` an omitted one keeps what is stored, every other field is replaced, and `studentNote: null` clears the note. The note is trimmed by the server and stored as NULL when nothing is left; the contract counts its 500 characters before trimming. It is plain text everywhere it is drawn and is carried to a student on the assignment's detail only.

**The live lock.** While the derived status is `open` (from `opensAt` up to, not including, `closesAt`, and before an early close), `updateAssignment` refuses a change to `testVersionId`, `durationMinutes` or `maxAttempts` with `409 ASSIGNMENT_LOCKED`, whether or not anyone has started; sending the stored value is not a change. A change of `mode` (F1) answers the same while the assignment is open and also, whatever its status, once any attempt exists, so an attempt never changes mode under a student. The check precedes the version check, so a scheduled or closed assignment that has attempts still answers `VERSION_LOCKED` for a changed version, and its timing stays editable.

**The closed rule.** An assignment that is closed (its window has ended, or it was closed early) stays closed under `updateAssignment`. A `window` that would make it scheduled or open again, or that opens after the early close it keeps, answers `409 ASSIGNMENT_CLOSED`: that is a reopening, and `reopenAssignment` does it with a reason and an audit row. The two operations take complementary sets, as `extendAssignment` and `reopenAssignment` do. A save that leaves it closed is unaffected: the stored window, an earlier close, `closeNow` (while the window has opened: with `opensAt` ahead of now it is `400 VALIDATION_FAILED` naming `closeNow`, for every status), any other field, and a later close on an assignment closed early (a save never lifts an early close).

**Release after the close.** The effective close of an assignment is the earlier of its early close and `closesAt`. Until `now` reaches it, a result whose assignment releases `after_close` is read as if the policy hid the score, the marks, the answer key and the explanations, and its grader's comments are not sent: the result's `review.showScore`, `showCorrectAnswers` and `showExplanations` are false, `review.release` and `review.showClassAverage` are as stored, and `releasesAt` is that close. A pending manual answer and a transcript keep their own gates. The student's assignment card shows no score before the same moment.

**`classAverage`** on a result is the mean, over the students who qualify, of each one's best graded attempt as earned over total, as a percent (0 to 100, rounded to two decimals). A student qualifies when they are targeted (through a class or by name) and enabled and have a graded attempt; voided, submitted-but-ungraded and timed-out-but-ungraded attempts count for nothing. It is present only when `review.showClassAverage` is on, this result is released, the assignment has closed and at least 3 students qualify, and no student is named.

**`liveAnsweredCount`** on a student's assignment card is the number of the live attempt's saved answers that say something, by the rule the engine's navigator applies (`web/src/features/take-test/answered.ts`): a choice with an option picked, a true/false with a value, a text that is not blank, and a fill-in with every blank of the frozen question filled. Blank means empty after removing the whitespace JavaScript's `trim()` removes. An answer that exists only in the browser's draft is not counted. The field is absent when there is no live attempt. The teacher's monitor applies the same rule to a row's `answeredCount`, so a saved answer the student has since cleared counts on neither screen.

**`classIds`** on a student's assignment card is every class the assignment targets that contains the student and is not archived, empty for a student targeted only by name, so a paper given to two of the student's classes can be next on both class cards; `classId` and `className` are set only when it holds exactly one class.

**The result's `sections`** are the paper's parts in test order, and every result question names its `sectionId`. Both are present under every review policy, because the attempt already showed the student its parts; the page sums a part's score from its questions' `earned`, which the policy still gates.

**A removed answer** (R5, T-R5.17b). An answer the retention sweep removed (§13.3) carries `answerRemoved: true` and no `answer` on a `ResultQuestion`, in `getAttemptForReview`'s answers and on a `QuestionAnswerRow`; its scores stand. One that never had a manual mark no longer waits for one, in the grading queue, the counts and the badges, and grading it is `409 ANSWER_REMOVED`.

**Question types (R6).** Every change is additive (D-062), so R6 adds no contract step for R7. `QuestionType` gains `tfng`, `matching` and `essay`. The bank's `QuestionInput` takes `selectCount` (a multiple choice), `maxWords` (a short answer), `matchAllowReuse` and `matchItems` (`{text, correctOption}`, the option by its index in the same request; matching) and `rubric` (`{label}`, at most six; an essay), and refuses each on any other type with `400 VALIDATION_FAILED`; the teacher reads them back with ids and, for an item, its `key` and `correctOptionId`. Keys are labels the server derives from the stored ordinal (`shared/matchkey`: choices i to xii, items A to T; D-063). The student projection (`StudentQuestion`) carries `selectCount`, `maxWords` and `matchAllowReuse` as rules, and `matchItems` as `{id, key, text}` only: no `correctOptionId` and no rubric before submission. `tfng` and `matching` options keep their authored order whatever `shuffleSeed` says. A matching answer is `{type: 'matching', pairs}`; the autosave refuses it on another type. `ResultQuestion` adds `correctMatches` (`{itemId, optionId}`, under `review.showCorrectAnswers`), and `band` and `criteria` (`{id, label, band}`, under `review.showScore`, once the essay is graded), each absent otherwise; `AttemptScore` adds `band` (every scored question a graded essay) and `gradedBy {name}` (the student's result only, D-072, D-074). `POST /teacher/attempts/{id}/grade` takes, for an essay, a `band` or `criteria` (`{criterionId, band}` for each criterion) and no `points`, and answers a mark that does not fit its question with `422` `GRADE_NEEDS_BAND`, `GRADE_CRITERIA_INCOMPLETE`, `GRADE_NEEDS_POINTS` or `GRADE_BAND_NOT_ALLOWED`. Images and audio inside a prompt or an explanation (DG-109, D-064): `StudentQuestion.promptAssets` and `ResultQuestion.promptAssets` sign a prompt's images, `ResultQuestion.explanationAssets` an explanation's media only under `review.showExplanations`, and no other student operation signs them. An engine older than R6 shows a question of a type it does not know as the reload block, so an old tab is asked to reload.

**Sharing (R7).** A grant is a `ShareGrant`, its grantee and access; a recipient sees the content's `access` and `owner` on `Test`, `QuestionSet`, `AdminQuestion` and `SharedWithMeItem`. Another teacher's content without a grant answers exactly as a missing id, on every operation and in every body slot the contract names (`resourceId`, `setId`, `forTestId`, `questionIds`). The actions by level: read (detail, builder, versions, preview, diff, the test's own groups, assign) for Can use; also autosave, questions and groups, restore as draft, make default and publish for Can edit; delete, archive and restore, duplicate by reference, delete a version and share for the owner and `scope.all` only. A Can-edit publish is recorded as the publisher's (`publishedBy`) and tells the owner. A revoked grant leaves every read that starts from an assignment working (monitor, grading, results, export, item analysis, the student's result), because an assignment reaches its version through its own scope. An AI operation answers a reader's shared test or question as missing. `transferUserContent` moves question sets with the questions (`moved.questionSets`) and deletes the grants whose grantee now owns what they name; `AdminUserDetail.ownedContent` names no set (O-R7.13).

**Sharing in R10.** `word_list` and `course` join the kinds of a grant. A grant on a course also lets the recipient read and assign what its published lessons use: its word lists, its files and the published versions of its tests. A test's draft stays a 404 through a course, and a write to a test or a list still needs a grant on it. Ending the grant changes no class that has the course. A copied course holds the drafts of its tests, so a copied test lesson is a draft until its test is published.

**The practice reminder (R10).** `practice.reminder` is an item in the student's app, with no email: from 19:00 in their time zone, when one of their classes has a list with the reminder on, the student keeps the switch on, words are due and none was graded that day. It is written when the student reads their notifications, and not by the scheduler, since the count is of that moment. Since v1.1 it is also written when a unit of a course given to one of their classes opened that day, and names it (`unitCount`, `unitName`).

**Messages (R7, F2).** A direct thread is addressed by its counterpart (`students/{studentId}` for staff, `teachers/{teacherId}` for a student, `colleagues/{colleagueId}` between two staff members, F2) and has no id of its own; its row is created by the first post. Since F2 a staff member may read a thread with a student they have a thread with, or with any account that passes the student predicate and is not anonymised, and write to one while it is enabled (`messaging-peer`); teaching the student, a tie and having created the account no longer decide it, `scope.all` plays no part, and anyone else (a disabled account or a staff account with no thread, an anonymised account, the caller) answers as a missing id. Naming a student opens the caller's own thread with them, never another staff member's, the Admin's included (D17). `StudentRow.canMessage` and `ClassMember.canMessage` give the same answer per row, true for every enabled student. `otherClassNames` on a staff thread row, its peer and a recipient names the student's current classes that are not archived and that the caller does not teach, never an id. A student may write first only to the teacher of a class they are in now that is not archived, and replies in any thread a staff member started. A thread that exists stays readable and open to both after the student leaves the class. A colleague (`messaging-colleague`) is a staff member the caller has a thread with, or any enabled account that opens the teacher workspace (`limits.TeacherRole`) and is not a student, an anonymised account or the caller; an account that opens only the Admin console is not one. A colleague thread is one per pair, readable by its two members only, with no attempt cards and no "Seen by"; a post needs the colleague enabled and still in the workspace, else `409 MESSAGING_NOT_ALLOWED`, and a colleague who left the workspace while enabled reads `disabled: false` with `canPost: false`. `listColleagueThreads` answers under `threads` and `getColleagueThread` under `messages`, as R7's list and thread do, not `items`: a thread is in both members' lists, so neither declares `x-resource-list`. The client merges the two lists in All. `listMessageRecipients` (the picker) lists the students a post would reach, or the colleagues, by name then id, with at most one students' filter; its cursor names a row and reads it again only while the audience lists it. A colleague row and a colleague's thread carry the name, the photo, `roleName` and `roleBuiltinKey` (so a built-in role is shown by its localised name, as `CurrentUserRole`'s is) and `disabled`; never an email, which is narrower than `searchTeacherDirectory`. The recipients finder and the colleague list and thread are limited to 60 reads a minute per user, and colleague posts to 30 a minute and 500 a day of their own. A class channel is readable by anyone whose class scope reaches the class and by its current members; only `postClassAnnouncement` posts there. Pages are keyset by message id (`before` for older, `after` for the poll, never both), returned oldest first; `latestId` is the thread's newest message whatever the page. A post locks its thread before its id is made, so a thread's ids follow commit order. A student's answers are their own schemas (`StudentMessage`, `MessageSender`): no `side`, `seenBy`, `contextEvents`, member count or email, which the web's and the API's contract tests assert. `StaffDirectThread.contextEvents` are the student's flagged attempts on assignments whose papers the reader sees, from 24 hours before the thread's first message. A file is named by the post that sends it (`attachmentId`, a file the sender uploaded and nobody has sent); its type comes from its content, a Word file with macros is refused, and an image over 10000 × 10000 pixels is refused before decoding. Either member of a colleague thread attaches a file as a staff member does in a student's thread; the staff download decides by the thread's kind, and the student download never opens a colleague thread's file. A colleague's message rings the other member as `message.received` (`msg:{conversation}`, target `colleagueId`) and emails them under the same switch, wait and dedupe, naming no class and linking to `/teacher/messages/colleagues/{colleagueId}`. Nothing in messaging writes an audit row. The data export's `messages_summary.csv` holds counts and dates per conversation (`staff_id`, `student_id` for a direct thread, `class_id` for a channel, and, appended at the end of the row since F2, `colleague_a_id` and `colleague_b_id` for a colleague thread), never a message. D16's anonymisation deletes an account's direct and colleague threads.

The teacher's lists return `{ items, page, pageSize, total }` with the list's own facets, and are offset-paginated by `page` and `limit` so a client can draw numbered pages (O-20 overrides §13.8's keyset rule for them); `GET /me/notifications` returns `{ items, nextBefore }` (keyset). Student payloads never include `isCorrect`, `sampleAnswer`, `acceptedAnswers`, or `transcript` (the last only per `showTranscriptAfterSubmit`, on the result endpoint).

---

## 16. How it was delivered

Each phase and each release ended deployable, and none started while the one before it was red. The plan files keep the tasks and what was built in place of what was planned.

**Phases 0 to 4** built v1's one capability, test-taking, from end to end:

| Phase | Deliverable | Exit criteria |
|---|---|---|
| **0: Scaffold** | Vite app, Tailwind, shadcn (neutral), router, i18n, API client, lint/test/CI. **PostgreSQL skill installed**; `app` schema + users/identities/classes migrations. R2 bucket + credentials. | `pnpm dev/test/build` green; `/login` renders; migrations clean |
| **1: Auth, join, shells** | Password login, Google login, refresh + rotation, **join-code flow end-to-end**, guards, both layouts, settings | E2E 2, 3, 4 pass |
| **2: Authoring** | Tests list, builder (all 5 types of the time), question bank, **media upload + validation**, publish + version snapshot | E2E 1 passes |
| **3: Assign & take** | Assignment create/list, student home, intro, **take-test engine**, **audio player**, **integrity capture** | E2E 5, 6, 7, 8 pass |
| **4: Grade & results** | Monitor, attempt review + integrity timeline, grading with sample answers, result page honoring review + transcript flags | Full E2E suite green, incl. 9 |

Phase 5, hardening, was never run as a phase. Its tasks were taken by the releases below, most of them by R9 and R11 (`docs/plan/15-phase-5.md` says where each went).

**The Word import** ([its specification](quizzivy-word-import-spec.md), [the delivery plan](plan/17-word-import.md), [the teacher's workflow](plan/18-word-import-ux.md)) came between the phases and the redesign, and runs in production with its worker since 2026-09. Existing free-form `.docx` documents, explicit answer evidence, shared context, semantic formatting, recoverable review and atomic draft creation are what it is held to. Imported and manually authored exams share rendering, publication and grading contracts. Missing answers remain unknown; OCR, answer generation and automatic publication are excluded. PDF input is limited to a text layer (D-10) unless the teacher asks for "Read with AI" (below), and a test pasted as plain text is accepted as an exam source too (D-11). A `.doc` file is accepted only where `IMPORT_LEGACY_DOC` is set, and production does not set it.

**Phase R, the redesign**, rebuilt every screen to the deck and added the rest of the product (`docs/plan/70-redesign-overview.md`):

| Release | Version | What it brought | Plan |
|---|---|---|---|
| R1 | v0.7.0 | The deck's foundations and the front door; dark mode | `71-r1.md` |
| R2 | v0.8.0 | Permissions, ownership, `/teacher`, encrypted join codes | `72-r2.md` |
| R3 | v0.9.0 | The student's console and the engine | `73-r3.md` |
| R4 | v0.10.0 | The teacher's workspace, notifications in the app, item analysis, overrides per student | `74-r4.md` |
| D4 | v0.11.0 | The deck's second version; the AI assistant | `74d-d4-deck-update.md` |
| E1 | v0.11.6 | A question dragged into and out of a group | `74e-e1-group-move.md` |
| R5 | v0.12.0 | The Admin console, email, set-password links, user import, data export, retention | `75-r5.md` |
| R6 | v0.13.0 | Eight question types, bands and rubrics, media in a prompt | `76-r6.md` |
| R7 | v0.14.0 | Sharing between teachers, messages, notifications by email | `77-r7.md` |
| F1 | v0.14.1 | Strict and flexible assignments | `77f-f1-assignment-modes.md` |
| R8 | v0.15.0 | The timetable, the calendar, attendance, terms | `78-r8.md` |
| F2 | v0.15.1 | Messages to any student and between colleagues | `77g-f2-messaging.md` |
| R9 | v0.16.0 | The gradebook, Reports, the student's grades | `79-r9.md` |
| R10 | v0.17.0 | Word lists, flashcards, courses, lessons and video | `80-r10.md` |
| R11 | v1.0.0 | The landing site and consultation requests (opened early, in v0.13.9 and v0.13.10), limits, accessibility, budgets and the reconciliation for 1.0 | `81-r11.md` |

**After 1.0** the order is the pilot with one real class, then what the owner and the parents need, with the running of the service beside them (`docs/plan/82-after-v1.md`). Still not built from the list first set aside for after v1: uploads straight to R2 and self-signup with a password. Time accommodations per student, an analysis per question, dark mode and the import of students from a file have shipped.

**D4, the deck update and the AI assistant** (v0.11.0; `docs/plan/74d-d4-deck-update.md`) rebuilt the take-test engine, the builder's shared content and the three previews to the v2 deck, and added the AI assistant (D19 to D22): the provider adapter and its tiers, the credits, the sixteen operations, "Read with AI" in the import, the teacher's surfaces and Settings › AI assistant. With the key unset, every AI operation answers 501 and no entry point is drawn; a reservation that would overspend the pool is refused by its constraint. The Admin's AI credits page came with R5 (T-R5.35), on D4's operations.

The native source intake checkpoint is configured separately from learner media.
`IMPORT_S3_BUCKET` names a separate private bucket; `IMPORT_WORK_DIR` is an absolute,
private disk directory. Both are required to enable intake. The existing S3 endpoint
and credentials are reused, with no public bucket or CDN fallback. An import, its
sources, its review and its commit belong to its creator. `scope.all` reaches every
import by id, the history lists only the caller's own (§5), and another creator's
import answers as a missing one does. The test a
commit creates, with its questions and groups, belongs to the import's creator; the
committer stays their `created_by`, the audit actor and `committed_by` (T-R2.12f).
Creator and modifying actors are retained.

Availability is reported, not assumed. `GET /teacher/imports/capabilities` answers on
every deployment:

- `intakeEnabled` is true when the import store is configured.
- `processingEnabled` is true when `IMPORT_PROCESSING_ENABLED` states that a
  worker runs beside the API. The API refuses that setting without import storage.

Without processing, `processWordImport` answers 503 `IMPORT_PROCESSING_UNAVAILABLE`
and queues nothing, so no new run waits for a worker that does not exist. A run
queued before processing was switched off waits until a worker returns or the
teacher cancels it.
Finished imports stay reviewable and committable. The client hides the feature
where intake is off. Where processing is off, it withholds new imports, retries
and reprocessing, and says why. Production runs both: O-24 was decided on 2026-09-25, and the
import worker runs there as its own container beside the API.

The R4 history presents the existing list contract as one card/grid that changes
at 960px of its outer container. Six ordered filter controls, search, page and
page size use the URL; active-import polling pauses while idle and refreshes on
resume. History returns six facets under the caller's own scope and search,
ignoring the selected status. Repeated status values are OR-ed, with a single
value still valid; Processing selects `awaiting_sources`, `queued`, `processing`
and `committing`. Each history item carries `reviewCounts {needsAction,
toConfirm}|null`, derived from the exact current review body. Machine completion,
review save and candidate adoption update counts with that body; an unadopted
candidate leaves current counts intact. An untouched historical draft remains
unknown, while computed zero is an exact zero. Facets, pagination and hydrated
items share one repeatable-read snapshot. Text sources carry their normalized
character count; filename search excludes only their stored `pasted-text.txt` name,
while title and companion-file search remain available.

The R4 upload page keeps one source-intake instance mounted across
`?source=paste` changes, preserving selected files, the pasted text and the typed
title. File mode retains automatic recognition, actual limits and retention, the
privacy notice and a sticky Cancel/Start footer. Leaving during upload quietly
stops intake, as before. Neither page infers provider policy from capability data.
Paste mode is a plain textarea with a counter against `pasteMaxCharacters`
(code points of the text as it will be sent, composed to NFC), no answer-key slot,
and a "Found so far" count of sections, questions and answers. That count follows
the server's recognition rules for text sources, not a rule of its own, and
`api/testdata/pasted-text-counts.json` holds both to the same numbers; it is a
hint, and the review is the authority. Start processing is disabled for an empty
box, a text over the limit and a text with no numbered question, and runs the file
flow's steps with the text in place of the exam file: create, paste, process.
Pasted text that has not started asks before the teacher leaves.

The R4 processing page uses the deck's 720px frame and five presentation rows
mapped to the actual run stage. It retains elapsed time, attempts and retry waiting,
shows completed receipts only after their stages, and exposes no invented run-event
history. The actual exam source's role and format select the pasted-text header,
character receipt and plain-text/no-formatting receipt, independently of filename
or title. Failed text imports keep the actual error code and stage; source-invalid
and size titles and recovery instructions remain neutral about the pasted text or
its companion file. Restart opens the paste mode. Cancellation and closed states use configured retention and finality; Ready
uses the current review's real counts, severity and conflict rules. The active-stage
spinner pauses on hover and keyboard focus and stays static under reduced motion;
retry waiting has no active spinner. This page's source title is static.

`POST /teacher/imports/{id}/sources/text` accepts a closed JSON body with
`uploadId`, `expectedRevision` and plaintext `text`, under `content.tests.write`.
It normalizes NFC and stores a private `pasted-text.txt` exam source using the
file upload's ownership, replay, revision, quota, intake-capacity and retention
rules. `ImportLimits.pasteMaxCharacters` is 100000; file `formats` stay unchanged.
The request schema rejects more than 100000 sent code points with 400. The command
rejects NUL or invalid UTF-8 with 415, and more than 100000 normalized code points
or 20000 nonblank lines with 413. Invalid UTF-8 is a command boundary assertion;
JSON decoding can replace malformed wire bytes. The default raw-body limit still
applies. A multipart `.txt` file remains unsupported.

Text extraction removes an initial BOM, normalizes line breaks and NFC, and emits
plain paragraph blocks with original line-number IDs, no formatting spans and
`TEXT_MARKS_UNAVAILABLE`. The private original and existing download, source view
and retention operations remain available. `word-pipeline-v3` fences these runs
from v2 workers, and a run still queued under v2 when v3 is deployed fails after ten
minutes with `PIPELINE_RETIRED`, so its teacher processes it again. A companion
answer-key file uses the existing upload operation. A text source is never normalised
or converted, so a worker needs no converter to read one (`docs/setup/word-import-worker.md`).

**A pasted text is plain text.** Whatever the clipboard held, only its text is stored:
the page reads no HTML, so no bold, underline or colour exists to read, as with a PDF.
Every pasted draft says so in an informational finding, `TEXT_MARKS_UNAVAILABLE`.
Images and audio are not pasted; the page says so and the test builder adds them. A
question that depends on an underline is marked by the teacher in review. The source
view shows the one source as pasted, "Download original" returns the stored `.txt`, and
the history names the source "Pasted text" with its character count, never by the stored
file name.

**Recognition is `rules-v3`.** For an exam whose evidence version is `text-lines-v1` the
recognizer also reads the forms the paste page tells the teacher to type, and no others:
`*` as the first or last non-space character of an option marks it correct (several
starred options of one question are one answer, and a `*` anywhere else is content); an
answer line under a question, `Answer: B`, `Ans: B`, `Answer - B`, `Key: B` or
`Đáp án: B`; lower-case option letters; a bare `1:` as a question label; a bare roman
numeral on its own line, and a named part such as `Part A` or `Bài tập 1`, as headings
and never as the title; and a run of three or more underscores as a gap. `Answer: Not
given` is the key of a True / False / Not given question where the part's instruction
names the three values (R6, T-R6.13), and elsewhere gives a short answer the teacher
fixes in review. **A one-line answer key is read for every format, Word
and PDF files too** (#233): `Answer key: 1-B 2-C`, also `Answers:`, `Key:` and `Đáp án:`
before the pairs, whose separator is `-`, `:`, `.` or `)`, is the key's entries when it
holds at least two pairs, so `Đáp án: 1-B 2-C` is no longer attached to the last question
as one value. A line with fewer than two pairs keeps its old meaning. Formatting is never
evidence of correctness; these conventions are text. `docs/plan/17-word-import.md` §1.41
records the scope and what is measured.

`/teacher/imports` creates an empty record idempotently and lists history by status,
title or current filename. A source upload accepts exactly one native `.docx`, with
bounded package/content inspection, a maximum 25 MiB compressed body and the Word
inspector's expansion/XML limits. `.doc` is accepted where `IMPORT_LEGACY_DOC` is
set. Operators set it only beside a worker that has the isolated converter; a run
without one fails with `LEGACY_CONVERSION_UNAVAILABLE`. A successful upload only
acknowledges stored source bytes.

A `.pdf` is accepted by its `%PDF-` signature. The worker reads it with PDFium
inside a WebAssembly sandbox: no filesystem, no network, 256 MiB of memory, one
minute, 60 pages. It never converts a PDF. It reads only the text layer, one
line per block. Page numbers are kept out of the exam. Lines repeated at the top
or bottom of the pages are kept out too, and the teacher confirms them, since a
repeated instruction may belong to the exam. A line holding two questions side
by side, as a two-column page produces, needs review. A PDF carries no underline,
bold or colour marks for recognition, and the draft says so in an informational
finding. A scan, a locked
file, a broken file or one over the limits fails with `PDF_NO_TEXT`,
`PDF_PROTECTED`, `PDF_INVALID` or `PDF_TOO_LARGE`, and the teacher needs another
file; a scan is read instead when the import asked for "Read with AI".

**Read with AI** (D4, T-D4.33; `docs/plan/17-word-import.md` §1.42). `createWordImport` takes `readWithAi` (default false), stored on the import in `word_imports.read_with_ai` and fixed from then on. It is refused with `422 VALIDATION_FAILED` naming `readWithAi` when the server has no assistant or the caller lacks `ai.use`. It matters only to a PDF that fails the text-layer check: a `.docx`, a pasted text and a PDF with a text layer take the path they always took, send nothing and spend nothing. The worker draws up to 40 pages in the PDFium sandbox (a longer file fails `PDF_TOO_LONG_FOR_AI` before anything is held or sent; a scan over the general 60-page limit stays `PDF_TOO_LARGE`), reserves 60 credits a page for the whole file before the first call (a shortfall is `AI_CREDITS_EXHAUSTED` or `AI_PAUSED` with nothing sent), and sends the pages to the capable tier four at a time. The teacher who started the run pays, in one ledger row for the file. What comes back is each page's printed lines, not questions: they become `pdf-lines-v1` evidence, and the recognizer, its source links, review and the transactional commit are the text layer's, so the provider is an untrusted reader and writes no field of a draft. A page the service cannot read is a review-required finding on that page, never a silent gap; every page read counts toward one informational finding, "{n} pages were read by an AI service outside Quizzivy", which is the import's record of what left the system; a file with no readable page fails `AI_UNREADABLE`, and a provider that stays down fails `PROVIDER_UNAVAILABLE`, which is terminal because a retry would pay for the pages again. An import whose scan was read keeps the extraction, so processing it again spends nothing. The Sources pane says that scanned pages are read by an AI service outside Quizzivy and that pages with selectable text are not sent. No check refuses a file that names a student: it would be a false sense of safety, and the teacher carries the responsibility for the file.

Each accepted exam/key addition or replacement creates an immutable source set,
retaining its unchanged companion and prior originals. Uploads require the current
import revision while `awaiting_sources`. Exact retries reuse their upload identity;
changed input conflicts. A durable reservation precedes each object write, and both
pending and completed bytes count towards actor/global quotas. No database transaction
is held during upload or inspection. The API admits one expanded inspection per
process. Interrupted reservations remain observable until retention removes the
import's files. Only completed sources can receive a 60-second download
URL, forced to attachment/octet-stream. Source identifiers are never media asset IDs.

Retention keeps an import's original files, artifacts and review draft as follows:

- **After commit:** 30 days, counted from the commit.
- **After cancellation:** 7 days.
- **Idle imports:** an import waiting on a teacher (`awaiting_sources`, `failed`,
  `needs_review`) that nobody has touched for 60 days, draft saves included, is
  closed as `cancelled`, flagged `closedIdle`, and its files are removed at once.
  An upload, a reservation or a draft save counts as a touch.

The API sweeps at start-up and then daily, and retries a failed sweep after an
hour. It exists wherever import storage does, with or without a worker. Each
sweep works through everything due, a batch at a time, within a five-minute
budget. An import whose removal fails is passed over for the rest of that sweep.

For each import the sweep deletes the objects first, then the draft, then sets
`files_removed_at`, and it audits the closure and the removal. Removal applies
only to committed or cancelled imports, which can never be processed again.

The history row, the source metadata, the runs and the commit record remain.
Downloads, the source view and the review answer 410 `IMPORT_FILES_REMOVED`, and
the client says the files were removed under the policy.

Native extraction retains XML order and source-bound identities for paragraph,
container, object and unassigned-content blocks. Source fragment offsets use
Unicode code points and exclude generated labels. Hidden/revised text, fields,
ancillary parts and unsupported objects remain review evidence. No formatting is
interpreted as correctness without a confirmed convention. Nested table coordinates
retain merge evidence; ambiguous grids are flagged. Selected PNG/JPEG assets may
be normalized under bounded decoding limits, but remain private until explicitly
reviewed and bound to learner content. Source blocks are separate from machine
candidate JSON and must not be exposed on student endpoints.

An internal offline converter can normalize binary DOC and render private source
pages under fixed development resource limits. Native originals remain unchanged;
converted DOCX and raster output are revalidated. Source, renderer, immutable image
and artifact identities accompany the rendition. Layout and legacy conversion
require explicit review; visual source pages do not imply a question-coordinate map.
A single Docker slot prevents orphan/retry overlap, and the container's independent
deadline remains active after worker failure. Production runs its worker without this
converter, so it takes no `.doc` file (O-24).

Private stage artifacts have a durable reservation before object storage, pinned
by source revision, role, run, claim and component configuration. Pending bytes
count towards separate actor/global limits. A set becomes readable only when all
its declared files are stored; completed files and sets are immutable. Current
claims may reuse completed evidence for the same source, pipeline and component,
including after an explicit retry. Incomplete evidence from an older claim is
retained for accounting but cannot be adopted by a newer worker. Conditional,
checksum-verified writes prevent changed replay from replacing stored bytes.
Source blocks and page files stay outside the bounded run-result JSON. There is
no learner access through these objects; they are removed with the import's other
files under the retention policy.

Processing requests retain their source-set revision, pipeline version and replay
identity. One queued/running request per import is permitted, with at most 50
retained requests per import and 1–10 automatic attempts per request. Claims and
heartbeats serialize capacity accounting across worker processes. Live leases
expire after a configured 1 second–5 minutes; every state/result write checks the
worker identity, fencing token, lease and source revision. Exhausted crashes become
failed runs. Retrying a failed import creates a new immutable run identity.

The offline deterministic recognizer produces `word-candidate-v1` proposals from
source-linked text, never bank questions. It distinguishes unknown, known and
conflicting choice keys; explicit option IDs survive reordering. Numbering,
sections/papers, same-line options, continuation paragraphs and explicit inline,
final or companion choice keys retain Unicode source ranges. Restarted labels and
ambiguous table associations do not authorize a guessed match. Bold/underline only
become answer evidence under an explicitly teacher-confirmed convention; key-only
marks are removed from the proposed learner prose.

Every meaningful block remains in the coverage ledger. Unassigned ranges, private
branches, uncertain structure, default points and unresolved fidelity are findings.
Source comments, hidden/revised text and fields are never automatically copied into
learner prose. What it reads, form by form, is `docs/plan/17-word-import.md`'s list. A
proposal is not a reviewed draft or approval to commit an assessment.

An internal runner stops cooperating processors on timeout, lease loss or shutdown.
Processing runs outside transactions. Only a current claim can store a bounded
private JSON object and transition to `needs_review`. Terminal runs cannot be
changed. Run events retain actor/worker/stage/failure codes without document contents.
The standalone `import-worker` assembles source verification, private rendition,
chunked raw extraction and deterministic recognition. It verifies object lengths
and SHA-256 before parsing, reuses completed stages pinned to source/configuration,
and stores candidate content privately. Its bounded result contains only lineage
and artifact-set identities. The API does not start this worker or require Docker.
One synchronous job per process, database lease limits, a 512 MiB Go soft-memory
target, a five-minute job deadline and the converter's separate hard limits are
conservative defaults, and production runs on them: what the import should be sized
for waits for figures from real use (D-07, O-24).

Thuong approved two ownership/recovery policies for the import and the groups:

- Groups and shared materials belong to independent editable copies. Saving a
  dependent group to the bank or copying it into another test carries every
  required member/material and remaps identities; subsequent source edits or
  deletion cannot affect the copy. Relational asset references protect reused
  immutable files from deletion; reuse of bytes is not shared editable content.
- Unsent edits may be stored locally, isolated by account, for at most seven days
  from the unsent revision's creation, and cleared on logout. Recovery is explicit
  and revision-aware; local-only changes never display as server-saved. Local
  storage failure or quota exhaustion must remain visible and cannot silently
  discard unsent changes. Source/answer files are not stored in this recovery
  outbox. The group editor implements this through IndexedDB, with expiry checked
  before recovery, explicit restore/discard and a global logout fence that rejects
  older writers in other tabs. Opening a newer editor of the same item fences the
  previous local writer; it cannot overwrite or clear the newer editor's outbox.
  Section-owned group editing uses the same recovery gate and outbox. An explicit
  route exit first confirms local persistence; save-and-leave flushes both content
  and outline. Test title/outline and standalone questions are not stored locally.
  The import's review and a standalone question's editor have no such recovery: they
  rely on their saves and on the question asked before leaving.

---

## 17. Decisions taken inside the answers — worth a second look

All original open questions are closed. These sub-decisions were made while implementing the answers, and are the ones most likely to want changing.

1. **Self-join is Google-only** (§6.3). Password self-signup needs a verified email. The product sends email since R5, so what is left is the verification: an `email_verifications` table, its message and its page. *Non-blocking; the pilot will say whether a first class includes children with no email address, which is another question (`docs/plan/82-after-v1.md`, T-V11.11).*
2. **No admin approval queue for self-join** (§6.5). Rotate-and-remove is judged sufficient for a small practice. If enrolments become high-volume or a code leaks in practice, add a `pending` membership state. *Non-blocking.*
3. **mp3 and m4a only** (§11.1). Covers every current browser with no transcoding. Adding `.ogg`/`.wav` means a transcoding pipeline or a Safari support matrix. *Kept through v1.0; nobody has asked.*
4. **Cloud AI processing is on for the assistant's features** (D19), **with per-feature minimisation** (D20) **and a pool-constrained budget** (D21), decided by Thuong on 2026-10-10. The provider is Anthropic's API. Each feature sends only what it needs and none sends a student's name, email or id (§15). The centre's $200 a month is a hard stop that only credits an Admin adds can lift, and the product bills nobody (§13.10). Removing `ANTHROPIC_API_KEY` turns the assistant off and changes nothing else. *Two pieces stay open and block nothing: the student-facing sentence about cloud processing on the Test intro waits for Thuong's wording and is not built, and the provider account's data-retention setting is his to confirm (`docs/plan/70-redesign-overview.md` §10). Both belong to the work on learners' data (T-V11.10).*

---

## 18. Working agreement for the AI agent

- Read the sections a task touches, and §1, before starting it. Where §5, §6, §7, §10, §11, §12, or §13 is ambiguous, ask **one** precise question rather than guessing.
- Install and consult the `postgres-best-practices` skill before writing any DDL or non-trivial SQL. Cite the PG18 docs section for any version-specific construct.
- Propose before adding a dependency or deviating from §2, §12, or §13.
- Any endpoint reachable without a session gets a rate limit and a leak review in the same PR.
- Small, reviewable PRs scoped to one feature folder.
- Write the `vi` string first, then `en`. Never leave English-only user-facing text.
- When touching `features/take-test/`, `features/integrity/`, or `features/media/`, run their unit tests before and after every change.
- Never remove a failing test to make CI green; fix it or flag it.
- Keep this document current: when a decision changes, edit the section and record it in the changelog at the top.
- The version is numbered at release, not per PR. On an integration branch (`develop`, `work/**`) a task PR never edits the version line: it adds its bullets under the one heading `**Changes pending (R<k>, v<version>)**` (R5's was `(R5, v0.12.0)`), each starting with its task id (`T-R5.15 §15 …`). The release PR sets the version line to the next free number (1.0 is v1.0.0's; 1.1 follows) and renames that heading `**Changes since v0.NNN**`, where NNN is the version the release replaces. A hotfix off `main` numbers itself, and its back-merge carries the number down.
