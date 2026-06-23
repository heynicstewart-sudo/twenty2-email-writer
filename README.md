# Twenty2 Collective — Email Automation

Automates Community Connect email production using Claude Routines, Google Drive, and Claude Design.

## How it works

1. Claude reads the "Twenty2 Email Queue" Google Sheet
2. Finds rows with Status = Pending
3. Writes email copy in Twenty2 voice
4. Prepares a Claude Design brief
5. Updates the sheet at each step
6. After you approve the design in Claude Design, run again to finalise

## Folder structure

```
/twenty2-email-writer/
  CLAUDE.md              ← system prompt for the Routine
  README.md              ← this file
  templates/             ← downloaded HTML templates (one per email row)
  screenshots/           ← screenshots of each template
  copy/                  ← generated copy files (auto-created)
  designs/               ← Claude Design briefs (auto-created)
  output/                ← finalised HTML emails (auto-created)
```

## Adding a new template

1. Download HTML from Really Good Emails
2. Save to `templates/template_XX.html`
3. Screenshot the full rendered email, save to `screenshots/template_XX.png`
4. Add filenames to the relevant row in the Google Sheet
5. Set "Recreate from Image?" to Yes if the HTML is incomplete

## Routine setup

- Go to claude.ai in browser (not desktop app)
- Code → Routines → New → Remote
- Point at this repo
- Add Google Drive and GitHub as connectors
- Set schedule as needed

## Google Sheet

"Twenty2 Email Queue" in Google Drive. See CLAUDE.md for column structure.
