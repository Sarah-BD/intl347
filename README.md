# INTL-I 347 — Global Economic Governance (Spring 2027)

Quarto source for the Spring 2027 course site and syllabus. Built 2026-10-28 from the 103/522 course-site template (see `503 - IPE/COURSE-BUILD-HANDOFF.md`), using the reading list in *Spring 2027 Course Sketches — IPE and GEG, v3*. Meets M/W, Jan 11 – Apr 28, 2027; finals May 3–7.

## What's here

| File | Purpose |
|------|---------|
| `347 - Global Economic Governance.Rproj` | RStudio project; open this, then Build → Render Website |
| `_quarto.yml` | Site config — navbar, theme, render list |
| `index.qmd` | Home page |
| `syllabus.qmd` | Syllabus: description, outcomes, grading, device and AI policies, IU statements |
| `schedule.qmd` | Session-by-session schedule and full reading list — the authoritative what's-due-when |
| `assignments.qmd` | Assignment details |
| `theme.scss`, `_extensions/` | IU crimson theme and Font Awesome (copied from 522) |
| `build-syllabus-pdf.py` | Builds the shareable PDF (`_print/INTL-I347_Spring2027_Syllabus.pdf` = syllabus + assignments + schedule, copied to `files/` for the site), the Canvas syllabus (`_print/INTL-I347_Spring2027_Syllabus_canvas.html`, inline styles, paste into Canvas's HTML view), and a .docx for line edits (`_edit/`) |
| `files/` | Public downloads served by the site (the syllabus PDF) |
| `.gitignore` | Keeps readings, handouts, slides, announcements, teaching notes, `_archive/`, `_edit/`, and `_print/` out of the public repo |
| `_print/` | Print CSS and the syllabus PDF (gitignored) |
| `_edit/` | Tracked-changes .docx drafts (gitignored) — edits get folded back into the .qmd files |
| `slides/` | Lecture decks (Quarto revealjs), `sXX-topic.qmd`; read `slides/SLIDE-CONVENTIONS.md` first. Shared R setup in `slides/_setup.qmd`. Unit I decks drafted 2026-11-07 for the **old** session order. Since the 2026-12-16 G20 redesign, slides are neither rendered nor linked; re-add `"slides/*.qmd"` to the render list in `_quarto.yml` once decks are reviewed, then link each deck from the schedule (see below) |
| `guides/` | Student-facing guides; `reading-scholarly-work.qmd` is the course reading guide (adapted from INTL-I 103), linked in the navbar under Guides |
| `announcements/` | Pre-class Canvas messages on how to approach each reading (template plus one per session); `.md` is canonical, `.docx` for line edits |
| `handouts/` | In-class activity handouts (.docx, Discussion Packet format) with instructor notes at the end; remove the notes before printing. Not rendered, gitignored |
| `teaching-notes/`, `_archive/` | Instructor-only notes; backups of earlier versions |

## Linking class materials

There are no separate pages for each class meeting. Slides, worksheets, and other materials are linked in the **In class · due** cell of that session's row in `schedule.qmd`, after the activity text:

```markdown
| Wed Jan 20 | **Cooperation under anarchy**<br>*Why do states…?* | Aggarwal & Dupont… | Cooperation games<br>[Slides](slides/s03-cooperation-under-anarchy.html) · [Worksheet](files/s03-cooperation-games.pdf) |
```

- **Slides:** link the rendered `.html` (the `slides/` folder must be back in the render list).
- **Worksheets/handouts:** save a student copy as PDF **with the instructor notes removed** into `files/` (it is published with the site) and link that. Never link the `.docx` in `handouts/`, which holds the notes and is not published.

## Building

```bash
quarto render                    # site -> _site/ (slides are currently excluded from the render list)
python3 build-syllabus-pdf.py    # PDF (+ copy in files/), Canvas HTML, and .docx (needs pandoc and python playwright)
```

If Playwright's own browser isn't installed, point it at Chrome: `CHROME_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" python3 build-syllabus-pdf.py`.

Line editing: open the .docx in `_edit/`, turn on Track Changes, and **save under a new name** (re-running the build script overwrites the original); then have the edits folded back into the .qmd files.

## Publishing (GitHub Pages, same setup as 103)

The site URL is set in `_quarto.yml` as `https://sarah-bd.github.io/intl347/`. One-time setup, in Terminal from this folder:

```bash
git init -b main
git add .
git commit -m "Spring 2027 GEG course site"
gh repo create Sarah-BD/intl347 --public --source=. --push
quarto publish gh-pages          # builds and pushes the site to the gh-pages branch
```

After any later change: `python3 build-syllabus-pdf.py`, then `quarto publish gh-pages`, then commit and push `main`. Then paste the new Canvas HTML into the Canvas syllabus.

## Open items before publishing

- See the planner sheet's "347 To-do" tab for the full checklist.
- Readings marked CHECK in `readings/READINGS-CHECKLIST.md` (page counts, open-access status of the linked readings).
