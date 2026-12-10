---
name: project-standards
description: Keeps the lhd-screening project (low-head dam map website + Python screening backend) professional and easy to follow. Use whenever writing, changing, cleaning up or reviewing code or docs in this repo — Python in backend/, HTML/CSS/JavaScript in frontend/, README files, docs/plans — or when the user asks about formatting, comments, documentation, project organization, or "doing it properly", even if they don't name this skill.
---

# Project standards for lhd-screening

The person working on this project is new to programming. Good habits here
matter twice: they keep ~15,000 dam results trustworthy, and they make the
code readable for whoever picks it up next. Apply these standards to the work
you do, and explain briefly, in plain language, which ones you applied and why.

## The project in one paragraph
- `backend/` (Python): the screening pipeline. It analyzes roughly 15,000
  low-head dams to estimate whether a dangerous (Type C) hydraulic jump forms.
  Entry point `backend/run_wsp_pipeline.py`; shared code in
  `backend/lhd_processor/` and `backend/screening/`.
- `frontend/` (HTML, CSS, JavaScript): the website map, hosted on GitHub Pages
  from the `main` branch. Main files `index.html`, `mapping-logic.js`,
  `hydraulics.js`, `css/`.
- `docs/plans/`: plans, findings (F-###) and future work (FW-###).
- `CLAUDE.md`: project rules. Those rules win over anything here.

## Code formatting

**Python (backend)**
- Follow PEP 8 (the standard Python style): 4-space indents, `snake_case`
  for functions and variables, `CapWords` for classes, lines around 88 characters.
- Each module starts with a docstring (a short text in triple quotes) saying
  what the file is for. Each function that isn't trivial gets one too:
  what it takes, what it returns, and units (feet vs. metres, cfs vs. cms).
  Units matter in this project: mixing them up has caused real bugs.
- Comments explain *why*, not just *what*. Good:
  `# Use the median flow because the danger check is for typical conditions`.
- Use clear names: `dam_height_ft`, not `h2`.
- Don't reformat whole files that you are not otherwise changing; it buries
  the real change in the history. Format only the code you touch.

**Frontend (HTML/CSS/JavaScript)**
- 2-space indents, `camelCase` names in JavaScript, double quotes in HTML.
- Every image needs `alt` text; keep text and colors readable (accessibility).
- Add a short comment above each JavaScript function saying what it does on
  the map.

## Documentation
- Every folder people work in should have a `README.md` saying what is in it
  and how to use it. Update the README when a change makes it out of date.
- Plans, findings and future work go in `docs/plans/` following
  `docs/plans/README.md`. Don't add new sections to documents unless asked.
- Name exact files and paths (e.g. `data\full_lhd_website.parquet`), never
  "the file".
- Write in plain language; define a technical term the first time it appears.

## Git and GitHub
- Small, focused commits, each with a clear message in the imperative:
  `Fix DEM units in wsp.py`, not `updates`.
- Work on a branch, not `main` (main publishes the website).
- Follow CLAUDE.md: give the user the `git` commands to run, don't run
  commits or pushes yourself.
- Never put passwords, API keys or tokens in code or commits. They belong
  in a `.env` file that `.gitignore` excludes.
- Large data and run outputs stay out of git unless the project already tracks them.

## Before calling the work finished
Check briefly and report:
1. Code follows the formatting rules above and has comments for its logic.
2. Any README or doc affected by the change is updated.
3. No secrets or large stray files are added.
4. Nothing launches a pipeline run (CLAUDE.md: give commands instead).
5. A suggested commit message is provided.

End with a short "What I did to keep this tidy" note in plain language so
the user learns the habit, not just the result.
