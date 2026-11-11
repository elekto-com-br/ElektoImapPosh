---
paths:
  - ".github/workflows/**"
  - "ElektoImapPosh.psd1"
---

# Releases

- A release starts with the version in the manifest and its `## <version>` section in `ReleaseNotes` (the build fails without it), pushed to main. The tag `v<version>` goes on the last commit of that push, once its CI is green: the CI runs only on the last commit of a push, and a tag on another commit stops the release. Pushing the tag runs `publish.yml`:
  - `ci` stops unless both checks of the CI of the tagged commit (`Build & Test (ubuntu-latest)` and `(windows-latest)`) passed, since the build of the release runs on Linux only and a publish cannot be undone (decided with JP, 2026-11-10). A CI still running stops it too: run the workflow again once it is green.
  - `build` runs `Build.ps1 -ExpectedVersion`, with smtp4dev.
  - `publish` sends the package to the PowerShell Gallery, unless that version is there already (a run again after the release job failed), with the secret `PSGALLERY_API_KEY`, which only that job reads.
  - `release` makes the GitHub release with the zip and the notes, or replaces them in one that a failed run left, so that "Re-run failed jobs" mends it.
- The Gallery key is of the account that publishes ElektoMailPosh, for the package ElektoImapPosh only, and expires in a year at most: a new one goes in the same secret (`gh secret set PSGALLERY_API_KEY --repo elekto-com-br/ElektoImapPosh`, which asks for it), and "Re-run failed jobs" then publishes.
- GitHub shows each line break of the notes of a release as a break, so each paragraph of the notes is one line, and so is each item of `ReleaseNotes` in the manifest.
- The notes tell Windows users to run `Unblock-File` on the zip: the files are not signed (no certificate will be paid for, JP, 2026-11-10), and Explorer passes the Mark of the Web of the download on to every file it extracts, which the default execution policy then refuses.
- Actions are pinned by commit and tools by exact version (Pester, PSScriptAnalyzer and smtp4dev by hand; Dependabot proposes the actions and the mail libraries).
