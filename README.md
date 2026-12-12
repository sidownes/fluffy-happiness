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
- **Coverage**: maps your stories against ten areas senior data leaders are judged on and flags areas with no measured result.
- **Practice**: standard or job-specific interview questions, a suggested story for each, a timer and dictation, quick checks
  (length, I vs we, numbers, ends on the result) and Claude feedback with likely follow-ups.
- **Tracker**: applications by stage with the stories, CV and letter used. Warns before reusing a story with the same
  company and shows which stories got you to interview. "Save to tracker" in the CV builder records them.
- **Log a quick win**: three questions to capture an achievement while it's fresh, with a monthly reminder.
- **Story lengths**: 30-second and 2-minute spoken versions for each story.
- **Exports**: Word (.docx) as well as text, Markdown and HTML; "Check evidence" maps the advert's real needs to your stories.
- **Profile**: name, contacts, summary, core skills, education and employment history for the CV header.
  Includes JSON backup/restore (download a file for iCloud/Dropbox, or send to Google Drive) and LinkedIn About/experience text.

Data is stored in the browser's localStorage. When hosted as a Claude artifact it is saved privately to
your Claude account, and "Tailor wording with Claude" / "Write with Claude" rewrite the CV or letter for the
job using only facts from your stories.
