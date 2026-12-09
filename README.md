# Field Report Prompt Builder

A single-file, offline web page that builds a ready-to-paste prompt for Claude to write a construction field report.

- Open `index.html` in Chrome, or host it with GitHub Pages.
- Pick the job, enter the date, weather, attendees and notes, load the photo zip, and optionally dictate notes per photo or for the whole notes box.
- Press **Copy brief**, paste it into Claude, and attach the photo zip and the previous report.
- **Move session** copies everything you entered so you can paste it into another browser. Photos are not included.

## Make it yours

The page starts blank. Pick **+ Add new project** in the Project dropdown and enter the project name, project code or number, and a short airport-style code (used in photo names). Projects, rosters and last report numbers are remembered in your browser, and the next report number is suggested from the last one you copied.

Drop the **Precedent file** (the previous report Claude should copy). If it is a Word report from this house format, the page reads the project name, airport code, last report number and the attendee list straight from it, in your browser, so a new project is nearly filled in for you. Nothing is uploaded anywhere.

Drop the photo zip and the precedent file in, add your notes (type or dictate), and press **Prepare package (zip)**. You get one zip with the brief, the precedent file and the renamed photos. Drop it into Claude and answer its follow-up questions. Your photo notes count as report notes: Claude turns them into report lines with your written notes, sends you the full list to cut, and only builds once you reply. The standing rules include a Writing the observations section with before-and-after examples.

Open **Settings** to set the firm name (default UNION) and edit the standing rules sent with every prompt.
