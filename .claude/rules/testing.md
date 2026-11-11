---
paths:
  - "Tests/**"
  - "Build.ps1"
---

# Testing against servers

## smtp4dev

- `dotnet tool install -g Rnwood.Smtp4dev --version 3.15.0`. `Tests/Smtp4dev.ps1` starts it on free ports of the loopback, in memory, with `--nousersettings --allowremoteconnections- --bindaddress=127.0.0.1`, and kills its process tree afterwards (the `.cmd` of the tool starts the server as a child). Its default package listens on every interface with no authentication: keep it on the loopback.
- Tests that need it skip where it is not installed. CI installs it (a pin Dependabot does not follow, also in `publish.yml` and `Tests/Container/Containerfile`) and stops when it is missing, and so does a release build (`-ExpectedVersion`).
- `--authenticationrequired --user=name=password` makes its LOGIN check the password; without them it takes any. `Send-Smtp4devMessage` delivers a message to its INBOX by SMTP, with the same login; it adds no headers, so a test writes those it needs.
- It has an INBOX and a `Sent` folder it does not mark `\Sent` (good for the fallback of `-Folder Sent` to the name), no LIST-STATUS, no SPECIAL-USE, no TLS on IMAP (its test accounts have `NoTls`), and its BODYSTRUCTURE leaves attachments out, so it cannot test `HasAttachments`.
- Its STORE takes `+FLAGS` (it does set `\Seen`), ignores `-FLAGS` and answers BAD to `FLAGS`: a test that marks a message needs a server of its own. A message fetched with BODY.PEEK from a folder opened read-only stays unread.

## The fake Gmail (`Tests/FakeGmail.ps1`)

- No emulator has the Gmail extensions (X-GM-RAW, X-GM-THRID, X-GM-LABELS, translated folders). The fake is a server in a runspace on the loopback, like `Start-FakeImapServer`, answering the commands MailKit sends from a list of messages, and keeping the commands it got (tests check the EXAMINE, the X-GM-RAW, the SINCE). It proves our reading of Gmail's answers, not Gmail's.
- Its SEARCH takes X-GM-RAW, X-GM-LABELS, X-GM-THRID, HEADER Message-ID (a part, ignoring case, as IMAP searches a header) and SINCE, and ignores any other term. Its FETCH leaves the label of the folder open out of X-GM-LABELS, as Gmail does. It answers STATUS with a folder's counts, and refuses it (`NO [NONEXISTENT]`) for a folder with no messages; with `LIST-STATUS` in `-Capabilities` it gives the counts after each LIST line (RFC 5819).
- Keys of its `State` for failures, each a regex of a whole command line: `DropOn` closes the connection at the first match, `RefuseOn` answers NO to each.
- With `-Folders`, `-Capabilities`, `-Namespace` and `-Delimiter` it stands for a server that is not Gmail, such as one whose personal namespace is `INBOX.`, and its LIST then matches its pattern as RFC 3501 says.
- Its answers follow Google's page (developers.google.com/workspace/gmail/imap/imap-extensions) and the real Gmail transcripts in MailKit's tests (`UnitTests/Net/Imap/Resources/gmail`, read with `gh api repos/jstedfast/MailKit/contents/...`): system labels quoted or as atoms, `[Gmail]` marked `\Noselect`. It announces less than Gmail (no ESEARCH, CONDSTORE, nor LIST-STATUS unless asked).

## TLS (`Tests/TlsProxy.ps1`)

- C# by Add-Type, only in the tests: implicit TLS or STARTTLS in front of smtp4dev, with a self-signed certificate made in memory and never put in a certificate store; the module accepts it only for an account with `SkipCertificateCheck`. Accept such a certificate only in the test process, never in the Windows store.
- On Windows its key sits in the user's key store while the proxy lives (a key only in memory fails the handshake there) and `Dispose` deletes it.
- Implicit TLS is used on port 993 only, which an ordinary user cannot open on Linux: that test runs on Windows and is skipped elsewhere.

## Other machines

- Linux natively: Pester and PSScriptAnalyzer by `Install-PSResource -Scope CurrentUser`, smtp4dev by `dotnet tool install -g`; `./Build.ps1` passes with 7 tests skipped (six for Windows, and the implicit TLS on 993). Without `core.autocrlf` the working tree keeps LF. A machine with real accounts runs the tests of accounts and passwords in the container.
- The container (`Tests/Container/`): an image of Ubuntu 24.04 with PowerShell, the .NET SDK, Pester, PSScriptAnalyzer, smtp4dev and the mail libraries restored at its build (the only step with network). The restore runs again at every build of the image (`AUDIT_STAMP`), since the offline NuGet audit takes vulnerability data from a cache only some hours old (it warned NU1900 a day later); `DOTNET_SKIP_WORKLOAD_INTEGRITY_CHECK` keeps the SDK quiet about workloads.
- Rootless Podman on Linux: the user of the container is a subordinate user with no right over the machine's files, so the repository must be readable by others, and so must a folder mounted for an experiment (the scratchpad, mode 700, is not).
- Podman on Windows (5.8.3, `winget install RedHat.Podman`, then `podman machine init` and `podman machine start`, again after a reboot): its machine is a WSL distribution, and `Invoke-ContainerBuild.ps1` runs from PowerShell as it is; the repository is mounted by 9p, every file mode 777, and `:ro` holds. The first run took some 4 min, with 7 tests skipped. A process started before the install finds no `podman` until it reads the PATH again.
- WSL (Debian): pwsh 7.6, .NET SDK 10, Pester 6.2.0, and smtp4dev by `--tool-path /opt/smtp4dev`, linked from `/usr/local/bin/smtp4dev`; the package leaves its program executable by root only, so `chmod a+x` its `Rnwood.Smtp4dev` (again after an update). WSL runs as root, which ignores permissions, so run as a user: `wsl.exe -u <user> -e pwsh -NoProfile -Command "Invoke-Pester /mnt/<drive>/<path>/Tests"`, from PowerShell (Git Bash rewrites `/mnt/...`).
- The share of WSL seen from Windows (`\\wsl.localhost\Debian\tmp\...`) is a volume without streams that takes `:` in a name, where the Mark of the Web can be checked by hand; a file named with `:` there is deleted from Windows by that name, not the one a listing gives.
- Dovecot whose personal namespace is `INBOX.` (run once, 2026-11-10, not in the build): Ubuntu 24.04 with `dovecot-imapd` 2.3.21, `namespace inbox { inbox = yes; prefix = INBOX.; separator = . }`, `ssl = no`, `disable_plaintext_auth = no`, a `passwd-file` and a static userdb, a Maildir++ made in the image; run with `-p 127.0.0.1:<port>:143`, read with an account that has `NoTls`.
- A correct BODYSTRUCTURE in CI (attachments) would need GreenMail or Dovecot as a service container, not yet evaluated.

## Real mailboxes

- Read only by a script in the scratchpad that prints counts, times and reasons, under a policy for the agent; no detail of a mailbox goes in the repository (JP asked for none).
- Gmail (2026-11-07) and a Google Workspace mailbox with more than a decade of mail (2026-11-09) were read so; their findings are in the README and in `.claude/rules/policies.md`. Integration tests against a real account, run only locally from environment variables and skipped without them, are still to come, never in the public CI.
- Where the time goes, from Brazil against Google Workspace: starting `pwsh` 0.2 s, importing 0.25 s, connecting 0.6 s, logging in 2.1 s, listing folders 0.4 s, each round trip some 0.4 s; a command in a process of its own some 5.5 s, the same work on a connection kept open 0.9 s.
