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
- **Practice**: one question set per application. Pick the application under "Practising for" (or press
  "Practise for this application" in the Tracker); Claude can write questions from that job's description and notes,
  you can add the standard set or your own, and each set records your answers, scores and progress with the application.
  A general set of standard questions is kept for practice without a job. Each question has a suggested story,
  a timer and dictation, quick checks (length, I vs we, numbers, ends on the result) and Claude feedback,
  which takes the job description into account, with likely follow-ups.
  **Spoken interview** mode reads each question aloud, you answer out loud, and when you press "Finish answer"
  the assessment is shown and read back. "Practise this" turns a likely follow-up into the next question, and a
  session summary tracks your average score and the answer to rework.
- **Voice everywhere**: a Dictate button sits under every Situation, Task, Action and Result field and the quick win form.
  Coach **voice mode** reads each question aloud and sends your spoken answer when you stop.
  Where Claude's voice is not offered (Safari, Firefox, phones), questions and feedback are read aloud by the device's
  own voice, and you answer with the keyboard's dictation (Globe or Fn twice on a Mac, the keyboard microphone on
  iPhone and iPad, Windows + H on Windows), then press Finish answer.
- **Recent experience first**: Profile sets the period to focus on (default the last 10 years). CV and letter picks,
  practice story suggestions, the coach, coverage and Claude's feedback favour stories from that period, weighting the
  most recent highest. Older stories stay in the bank, can be ticked by hand, and their jobs appear under Earlier career.
- **Import and bulk edit** (Experiences → Import files): drop Word, Pages, PDF, text, CSV or backup JSON files, or paste text,
  and optionally give an instruction to apply across the bank. Claude proposes new stories and field-by-field
  improvements, shown old against new; nothing changes until you tick and apply, and the whole import can be undone.
  CSV (columns such as Title, Organisation, Situation, Action, Result, Skills) and JSON work without Claude.
- **Tracker**: applications by stage with the stories, CV and letter used. Warns before reusing a story with the same
  company and shows which stories got you to interview. "Save to tracker" in the CV builder records them.
  Each application shows its interview practice progress. Stage tiles (including Closed, for rejected or
  withdrawn) count applications and filter the list.
- **Log a quick win**: three questions to capture an achievement while it's fresh, with a monthly reminder.
- **Story lengths**: 30-second and 2-minute spoken versions for each story.
- **Exports**: Word (.docx) as well as text, Markdown and HTML; "Check evidence" maps the advert's real needs to your stories.
- **Profile**: name, contacts, summary, core skills, education and employment history for the CV header.
  Includes JSON backup/restore (download a file for iCloud/Dropbox, or send to Google Drive) and LinkedIn About/experience text.

Data is stored in the browser's localStorage. When hosted as a Claude artifact it is saved privately to
your Claude account, and "Tailor wording with Claude" / "Write with Claude" rewrite the CV or letter for the
job using only facts from your stories.

Claude's voice and dictation need the hosted artifact in Chrome or Edge, or the Claude desktop app's main window.
Elsewhere the device's own voice reads aloud and the keyboard's dictation takes spoken answers.

## Also in this repository
- [`fitness/`](fitness/README.md): **Fitness data hub**, which joins Strava (live), RENPHO and MyFitnessPal exports into one daily timeline of weight, body fat, energy balance and training.
