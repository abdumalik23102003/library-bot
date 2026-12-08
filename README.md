# library-bot

**A Telegram bot for schools: a shared file library for teachers and students, with AI-powered homework grading.**

> 🇺🇿 O'zbekcha versiya: [README.uz.md](README.uz.md)

Teachers upload materials, students search and download them, and teachers send materials to their own students or classes. Teachers can also hand out homework and let AI check the submissions: the bot reads photos, PDFs, Word files and text, scores each student, explains their mistakes, and tells the teacher what the class struggled with.

<!-- Demo: add a link to the live bot, a short video and screenshots here. -->

## Highlights

- **AI homework grading (Google Gemini).** Multimodal input (photos, PDF, DOCX, text), structured JSON output with a strict schema, an optional answer key from the teacher.
- **Human in the loop.** When the AI cannot read a submission or is not confident, it does not guess: the work is flagged for the teacher, and the student gets no grade until the teacher has looked at it.
- **Class-level insight.** After grading, the AI summarizes the common mistakes (without student names) so the teacher knows what to repeat in the next lesson.
- **Role-based access.** Admin, moderator, teacher and student, with public / protected / private materials enforced in one place.
- **Built for real load.** Large broadcasts and grading run on queues, with retries and back-off for rate limits and a lock so one homework is never graded twice at once.
- **Large files without storage costs.** Uses the Local Telegram Bot API (files up to 2000 MB); only Telegram `file_id`s are stored, not the files.

## How AI grading works

```mermaid
flowchart LR
    S[Students submit<br/>photo / PDF / DOCX / text] --> Q[Teacher taps<br/>🤖 AI check]
    Q --> J[Queued job]
    J --> G[Gemini grades each student<br/>task + answer key + solution]
    G -->|confident| R[Score, feedback and<br/>mistakes sent to the student]
    G -->|unreadable / unsure| T[Card for the teacher<br/>to review]
    G --> A[Class summary:<br/>what to repeat next lesson]
    A --> TR[Report to the teacher]
```

- Each student is graded separately: one failure does not stop the others.
- Temporary API errors (429, 5xx) are retried with back-off; a pause between students keeps the bot within free-tier limits.
- Scores are clamped to the homework's maximum, and the model is told to rely only on what is actually in the solution.

Code: [`app/Services/HomeworkGrader.php`](app/Services/HomeworkGrader.php), [`app/Jobs/CheckHomework.php`](app/Jobs/CheckHomework.php).

## Roles

| Role | Can do |
|---|---|
| **Admin** (`ADMIN_TELEGRAM_ID`) | Everything: settings, audit log, broadcasts, moderators |
| **Moderator** | Users, public materials, default categories, teacher applications |
| **Teacher** (after approval) | Own materials and categories, students, classes, homework, sending materials |
| **Student** | Search, join a teacher, download, submit homework |

Material visibility:

- `public` — anyone can open it.
- `protected` — students see it in search (🔒) but need access from the teacher to open it.
- `private` — only the owner.

Sending a material to someone delivers it but never grants access to it.

## Tech stack

Laravel 13 · PHP 8.5 · PostgreSQL 18 · [Nutgram](https://nutgram.dev) (webhook only) · Local Telegram Bot API · Google Gemini API · Laravel queues · Laravel Sail (Docker)

## Architecture

- `app/Telegram/Navigation` — a small screen-based navigation core: each user has one "anchor" message that is edited in place instead of flooding the chat.
- `app/Telegram/Screens` — one class per screen, registered in `ScreenRegistry`.
- `app/Telegram/Support` — business rules (`TeacherLinks`, `UserAdmin`, `Messaging`, …), kept out of the screens.
- `app/Services` — AI (`HomeworkGrader`, `AiChat`) and DOCX text extraction.
- `app/Jobs` — queued work: broadcasts, material sharing, homework delivery and grading.
- `lang/uz` — all user-facing text.

## Running locally

```bash
cp .env.example .env
# set TELEGRAM_TOKEN, TELEGRAM_API_ID, TELEGRAM_API_HASH, ADMIN_TELEGRAM_ID
# and GEMINI_API_KEY to enable AI grading
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate --seed
```

The webhook endpoint is `POST /api/webhook`.

Run the queue worker in a separate terminal (needed for broadcasts and AI grading):

```bash
./vendor/bin/sail artisan queue:work --tries=1 -v
```

## Tests

```bash
./vendor/bin/sail artisan test
```

Feature tests cover access rules (who can see and open which material), messaging permissions, admin tools, broadcasts and the AI grading pipeline (with the Gemini API faked).
