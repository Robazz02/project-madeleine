# Project Madeleine — Petite Dégustation

A small, mobile-first two-person pastry tasting app.

## Files
- `index.html`: the complete static website.
- `Code.gs`: Google Apps Script API that reads/writes the `Ratings` sheet.

## Before publishing
1. In `Code.gs`, replace `REPLACE_WITH_THE_SAME_SHARED_CODE_YOU_CHOSE` with the exact access code you chose in your original Apps Script project.
2. Copy the full contents of `Code.gs` into your Google Apps Script editor, replacing the old code.
3. Save, then Deploy > Manage deployments > Edit (pencil) > Version: New version > Deploy.
4. Keep the existing web app URL. It should not change when you update the deployment.
5. The website's `index.html` already contains the deployed web app URL. If Google gives you a different URL, update the `API_URL` constant near the top of the script in `index.html`.

## Google Sheet
The `Ratings` tab should have these headers in row 1:
`Crawl ID | Participant | Shop | Taste | Presentation | Creativity | Overall Experience | Submitted At | Participant Submitted At`

The script adds the ninth header automatically if needed.

## GitHub
Upload `index.html` to the root of your private GitHub repository. You can upload `Code.gs` too for safekeeping, but it is not served by Vercel.

## Vercel
Import the GitHub repository in Vercel. No build command is needed. The site is a static HTML page.

## How to use
- Both participants open the same Vercel URL.
- Both enter the shared crawl code.
- One selects `You`, the other selects `Guest`.
- Each rates all three stops and submits their scorecard.
- Results are revealed only after both scorecards are submitted.

## Notes
This is a lightweight event app, not an authentication system. Anyone who knows the shared crawl code and participant labels can submit a scorecard. Do not use it for sensitive information.
