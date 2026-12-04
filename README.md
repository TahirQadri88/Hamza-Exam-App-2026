# Hamza Exam App

Revision and exam tracker for Hamza Ahmed Qadri (Grade V, AIMS Cambridge System Campus II) — Mid Term 2026–27.

**Live:** https://tahirqadri88.github.io/Hamza-Exam-App-2026/

## Features
- Exam schedule with countdown, OFF/study-leave days and exam rules
- Syllabus checklist per subject (book / copy / worksheet / oral)
- Progress synced across devices via Supabase, with localStorage as offline fallback
- Share progress report, JSON backup/restore, A5 print layout
- Installable PWA (Add to Home Screen)

## Structure
Single file: `index.html` (HTML + CSS + JS, Tailwind via CDN). Edit the `EXAMS`, `SYLLABUS` and `STUDENT` constants for each new exam period.

## Supabase
Progress is stored in table `progress` (row id `hamza_2026`). The `anon` role needs RLS policies and `grant select, insert, update, delete on table progress to anon;`.
