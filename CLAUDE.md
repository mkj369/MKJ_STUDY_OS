# MKJ StudyOS: project brief for Claude Code

The owner (Jihan / MKJ) is a Bangladeshi HSC Science student. **Reply to him in Bangla (Bangla script).** Be honest, practical and push back on unrealistic plans. Teach step by step. Never invent facts: always separate what is done, in progress, and only an idea.

## Goal

A study app for **students worldwide** (Bangladesh first), shipped to the Google Play Store. Not a todo app: planner + syllabus tracker + study time + revision + exams in one fast, simple app. Quality matters more than speed of release.

## What the owner disliked in the current app

Design, too complex to use, too many features, slow. Fix all four.

## Measured baseline (branch `arena/31b61c32-mkj-study-os`, builds and typechecks fine)

- ~29,000 lines in `src/`, 26 feature folders, ~35 pages.
- Ionic UI chunk 1.26 MB (278 KB gzip). Supabase chunk 227 KB, loaded even in local mode.
- Domain logic (`src/domain`), tests, Postgres RLS migrations and the Android CI build are good. Keep them.

## Branch situation (do not blindly discard any branch's work)

- `main`: oldest baseline.
- `arena/78adb9f2-mkj-study-os`: one extra commit (`b83e586`) not in main. Clean to merge.
- `arena/31b61c32-mkj-study-os` (v2.0.0): **use as the base.** 5-section academics, 128 HSC reference chapters, skipped status, Android CI that built an APK.
- `arena/636aea11-mkj-study-os` (v1.0.0): Classes 1-12 curriculum data and migrations, release signing, durable local data, i18n. Merging it whole into 31b conflicts in ~28 files.

**Strategy:** work on `integration/v3` (created from 31b). Port from 636 selectively (curriculum data/migrations, signing, durable local data, i18n), not a blind full merge. Never force-push. Never push to `main` directly; open a PR.

## Scope for V1 (everything else is later)

Bottom navigation, 5 tabs: **Home** (today's tasks), **Planner**, **Study** (subject > paper > chapter > topic checklist, syllabus progress), **Progress**, **Profile**. Timer, revision and exam log live inside these. Light and dark mode. Bangla + English.

**Later, not V1:** Study Circle, AI assistant, Cozy Focus Room, reports/vault/practice screens.

- Study Circle, when built: invite-code groups, shared study time and streaks, **no chat** (child safety, moderation and Play UGC policy).
- AI: server-side only, never a key in the client; AI may suggest schedule changes but must never change the timetable without the user's approval.

## Rules

1. **Syllabus data is never invented.** Official NCTB content only; unverified rows stay `needs_verification`. Arts/Commerce chapters are not imported yet: say so, don't fill them. University: user-defined courses. Other countries: user-defined subjects for now.
2. Brand colours: Navy `#142D59`, Teal `#287D8E`, Ice `#E8F2F7`, Background `#F4F7FA`.
3. Performance: replace Ionic with a light UI layer, load Supabase only in cloud mode, report the new bundle sizes next to the baseline above.
4. Keep tests green (`npm run verify`). Add tests for any logic you change.
5. Report honestly what you actually ran (typecheck, unit, browser, APK build) vs. only wrote. Don't mark anything verified that wasn't run.
6. Secrets stay out of the client bundle (`tests/bundle/secrets.test.ts` guards this).
7. Owner's time is limited (HSC and BUET admission come first): keep decisions he must make few and small.
8. Ignore the nested `MKJ_STUDY_OS/` subfolder inside this repo: it is an old separate clone, excluded from git locally.

## Data to import (owner's Google Sheets)

Chapter checklist columns per subject: Main Book, Class/Lecture, Notes, Formula sheet, Practice sheet, Board question bank, Admission question bank, 1st/2nd Revision. Also a monthly chapter tracker, Self Exam Log and Coaching Exam Log, and a day-by-day plan (Dec 2026 to Apr 2027). `src/domain/import.ts` already has an import pipeline: reuse it. Sheet chapter names do not always match the official list (e.g. "Dynamics" vs "Newtonian Mechanics" in Physics 1st paper): verify before import.

## Play Store reality

New personal developer accounts need a closed test with at least 12 testers opted in for 14 continuous days before production access. The owner should open the account and recruit 12+ testers now, in parallel with the code.
