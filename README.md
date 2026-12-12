# STAR bank

A single-file web app for keeping a library of career experiences in **STAR** format
(Situation, Task, Action, Result) and turning them into a tailored CV and cover letter for each job application.

## Use it
Open `index.html` in any browser. No install, no server.

- **Experiences**: add each achievement as a STAR story with role, organisation, dates and skill tags.
  Results without a number get flagged so your stories stay measurable.
- **Coach**: ranks stories by what is missing (no result, no numbers, thin action, "we" instead of "I").
  Pick one and a coach interviews you one question at a time (type or dictate). "Draft the update" proposes
  new wording field by field; you edit, untick and apply, with undo. Hosted, Claude asks the questions and
  drafts using only your answers; opened locally, it falls back to built-in questions.
- **Build a CV**: paste a job description. Your stories are scored against its keywords, the best are
  picked automatically, and gaps (keywords none of your stories cover) are shown in red.
  Choose bullet style (Action → Result, full STAR, or your own CV bullet), edit the preview in place,
  then copy as text/Markdown, download HTML or print to PDF.
- **Cover letter**: uses the same job description and your top-ranked ticked stories. Set company,
  hiring manager, a reason for applying, tone (confident, warm, formal), number of stories and detail level.
  Each story becomes a paragraph linked to the advert's keywords; optionally adds an honest line about
  your biggest gap. Shows a word count against a 250–400 target.
- **Profile**: name, contacts, summary, core skills, education and employment history for the CV header.
  Includes JSON backup/restore.

Data is stored in the browser's localStorage. When hosted as a Claude artifact it is saved privately to
your Claude account, and "Tailor wording with Claude" / "Write with Claude" rewrite the CV or letter for the
job using only facts from your stories.
