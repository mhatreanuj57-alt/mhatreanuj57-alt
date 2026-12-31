# Review profile navigation and activity updates

## Trace the portfolio image link

Follow the anchor surrounding assets/nav-portfolio.svg in a rendered preview.

Confirm the destination opens the portfolio rather than the raw button image.

## Check the archive destination

Open the link around assets/nav-archive.svg while signed out.

Confirm the destination presents public material without depending on a private session.

## Inspect credential previews

Disable image loading for the preview and navigate to a certificate link by keyboard.

Its accessible name should identify the credential even when the external preview fails.

## Reconcile activity dates

Compare the newest entry in assets/activity.json with the last successful refresh workflow run.

Allow for UTC date boundaries. Investigate stale input separately from cached images.

## Review generated changes

After a local refresh inspect `git diff --stat -- assets README.md`.

Separate expected activity updates from unexpected edits to navigation or hand-authored profile text.
