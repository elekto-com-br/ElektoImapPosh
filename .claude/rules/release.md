---
paths:
  - ".github/workflows/**"
  - "ElektoImapPosh.psd1"
---

# Releases

- A release starts with the version in the manifest and its `## <version>` section in `ReleaseNotes` (the build fails without it), pushed to main. The tag `v<version>` goes on the last commit of that push, once its CI is green: the CI runs only on the last commit of a push, and a tag on another commit stops the release. Pushing the tag runs `publish.yml`:
  - `verify` stops unless the tagged commit is in main and both checks of its CI (`Build & Test (ubuntu-latest)` and `(windows-latest)`) passed, since the release is tested and built on Linux only and a publish cannot be undone (decided with JP, 2026-11-10). A CI still running stops it too: run the workflow again once it is green.
  - `test` runs `Build.ps1 -ExpectedVersion`, with smtp4dev. Nothing it makes goes on.
  - `package` runs `Build.ps1 -StageOnly`, with no tool installed, and makes the `.nupkg` and the zip. The mail libraries are restored again, by the hashes of their lock file.
  - `publish` waits for JP's approval, whose comment must carry the six digits that the authenticator app shows at that moment; then it attests the package and sends it to the PowerShell Gallery, unless that version is there already (a run again after the release job failed).
  - `release` makes the GitHub release with the zip and the notes. Releases are immutable: nothing in one is replaced afterwards.
- Run by hand on main (`gh workflow run publish.yml --ref main`), the workflow is a rehearsal: everything up to `package`, no publication and no release. Do it before the tag, since a tag `v*` can be neither moved nor deleted, and only an administrator of the organization creates one.
- The approval is JP's, in the browser. Never approve a publication by the API: that a token can is why the code exists (JP, 2026-12-19). A wrong or late code fails the job: "Re-run failed jobs", and approve with a new one.
- The secrets `PSGALLERY_API_KEY` and `APPROVAL_TOTP_SECRET` belong to the environment `gallery`, which lets in only tags `v*.*.*`, never to the repository, where a workflow on any branch could read them. JP types the Gallery key for each publication, valid for a day, for the package ElektoImapPosh only: `gh secret set PSGALLERY_API_KEY --repo elekto-com-br/ElektoImapPosh --env gallery`.
- GitHub shows each line break of the notes of a release as a break, so each paragraph of the notes is one line, and so is each item of `ReleaseNotes` in the manifest.
- The notes tell Windows users to run `Unblock-File` on the zip: the files are not signed (no certificate will be paid for, JP, 2026-11-10), and Explorer passes the Mark of the Web of the download on to every file it extracts, which the default execution policy then refuses.
- Actions are pinned by commit (the repository refuses others, and any that is not GitHub's) and tools by exact version (Pester, PSScriptAnalyzer and smtp4dev by hand; Dependabot proposes the actions and the mail libraries).
