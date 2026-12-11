# AGENTS.md

## Resume

`resumes/resume.json` (JSON Resume format) is the origin of truth for James's resume. Everything else is built atop it:

- The generated `resumes/resume.html` and `resumes/resume.pdf` (rendered with the `short` theme via `resume/`, see `.github/workflows/deploy.yml`).
- Any tailored or role-specific resume variants, cover letters, or site copy.
- Anything quoting figures from the resume, whose raw numbers live in `resumes/data/`.

Rules:

- Make content changes (roles, dates, bullets, skills, summary) in `resumes/resume.json` first, then derive downstream artifacts from it. Never edit generated HTML/PDF by hand.
- Never regenerate the resume HTML/PDF locally. The deploy workflow builds them on push to `main`.
- Downstream material must not contradict the JSON. If a variant needs a different claim, update the JSON (or the data in `resumes/data/`) first.
- Back every quantified claim with data in `resumes/data/` or a clearly stated source. Prefer the conservative figure (e.g. median commits over lines added).
- `hjhart/resume` is deprecated. Do not sync from it.
- Never put an email address or phone number in `resumes/resume.json` or anywhere else in this public repo. The public resume shows a "Contact details available via LinkedIn" note instead. The deploy workflow builds a second copy with contact details from the `RESUME_EMAIL` and `RESUME_PHONE` secrets and publishes it at the unlisted path in the `RESUME_PRIVATE_PATH` secret (`index.html` and `resume.pdf`). Never link to that path from the site.
