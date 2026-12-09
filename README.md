# Field Report Prompt Builder

A single-file, offline web page that builds a ready-to-paste prompt for Claude to write a construction field report.

- Open `index.html` in Chrome, or host it with GitHub Pages.
- Pick the job, enter the date, weather, attendees and notes, load the photo zip, and optionally dictate notes per photo or for the whole notes box.
- Press **Copy brief**, paste it into Claude, and attach the photo zip and the previous report.
- **Move session** copies everything you entered so you can paste it into another browser. Photos are not included.

## Make it yours

The page starts blank. Pick **+ Add new project** in the Project dropdown and enter the project name, project code or number, and a short airport-style code (used in photo names). Projects, rosters and last report numbers are remembered in your browser, and the next report number is suggested from the last one you copied.

The **Precedent file** is required: choose the previous report Claude should copy, and attach the same file in the chat.

Open **Settings** to edit the standing rules that are sent with every prompt.
