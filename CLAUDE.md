# CLAUDE.md

Guidance for Claude Code in this repository. What matters to one part of the code is in `.claude/rules/`, each file loaded when a session reads or edits a file of its part; read the rule of an area before changing how it behaves from another file.

## What this is

- ElektoImapPosh is a PowerShell module that reads mail by IMAP from several accounts, Gmail and Google Workspace first.
- It is the reading companion of ElektoMailPosh (github.com/elekto-com-br/ElektoMailPosh), which only sends and sets the standard here: structure, coding and comment style, README sections, CI, release. Read its counterpart before writing something new.
- The repository is public, this file and `.claude/rules/` included. Decisions and their reasons go here or in a rule; a reason that matters to one piece of code goes in a comment beside it; how a bug was found goes in its commit; what users need goes in the README and the help.

## Commands

- `./Build.ps1`: restores MailKitLite and MimeKitLite into `lib/` (needs the .NET SDK 10), parses every script, validates the manifest, runs PSScriptAnalyzer and Pester, stages `out/ElektoImapPosh` (one merged `.psm1` plus `lib`) and imports it in a clean process. Run it once before importing from the source: without `lib/` the module refuses to load.
- The build fails on any PSScriptAnalyzer error or warning, in the tests too (0 and 0, asked by JP), and when the `ReleaseNotes` of the manifest have no `## <version>` section with text for its version.
- `-SkipTests` skips Pester. `-ExpectedVersion` is for the publish workflow, and fails when smtp4dev is not on the PATH, so a release never skips the tests against it. The build says how many tests were skipped.
- `-StageOnly` only restores the libraries, checks the syntax and the manifest, and stages: `publish.yml` builds so the package it publishes, in a job without the tools of the tests.
- The tests run in a `pwsh` of their own, with `IMAP_CONFIG_DIR` (and `HOME` on Linux and macOS) in a temporary folder; the build fails if the accounts of the machine changed or a test left accounts behind (`Get-AccountState`: files, and the `ElektoImapPosh:*` credentials on Windows, by name, size and time, never what they hold).
- One file or one test, in a fresh process, since the module loads assemblies that cannot be unloaded: `pwsh -NoProfile -Command "Invoke-Pester ./Tests/Module.Tests.ps1 -Output Detailed"`, adding `-FullNameFilter '*refuses*'` for one test. CI pins Pester 6.2.0 and PSScriptAnalyzer 1.25.0.
- `./Tests/Container/Invoke-ContainerBuild.ps1`: runs `Build.ps1` in a container (Podman or Docker), without network, as a user that is not root, the repository mounted read-only. No account, password or `IMAP_*` variable of the machine reaches it, so the tests that write accounts and passwords run there rather than on a machine with real accounts.
- After changing the parameters of a public command on purpose: `./Tests/Get-PublicInterface.ps1 | Set-Content ./Tests/PublicInterface.txt`, committed with the change (`PublicInterface.Tests.ps1` fails until then).
- Updating the mail libraries (Dependabot proposes them, grouped): change the versions in `Dependencies/Dependencies.csproj`, run `dotnet restore Dependencies --force-evaluate` to rewrite `packages.lock.json` (the build restores with `--locked-mode`), and commit both.
- Then check the years in `THIRD-PARTY-NOTICES.md` against the upstream LICENSE files, and the sources the Lite projects compile for other copyright holders (at 4.18.1, only `MailKit/Security/Ntlm/MD4.cs`, whose notices are there).

## Conventions

- Code, comments, docs and commit messages are in English. Comments say why, in full sentences, as the code around them does; a claim that was measured says so ("measured"), and a fix that came from a review names it ("Copilot on #13").
- Source files are ASCII, with CRLF in the working tree (`core.autocrlf` is on; the index keeps LF). A character outside ASCII goes in as an escape (`` "`u{F3}" `` in a PowerShell string, a regex escape in a regex) or is built (`[char]0x131`).
- Claude Code's tools turn a backslash, a `u` and four hex digits into the character itself, and a doubled backslash before a `u` may arrive single (it did in Bash, 2026-11-06). Copy text with such escapes from its file or build it by concatenation, never type it again; afterwards check that no byte is above 127 (`grep -P '[^\x00-\x7F]'`) and that the count of escapes is unchanged.
- For many escapes, type each as the placeholder `\U{XXXX}` (a capital U and braces, which no tool turns), then turn the placeholders into escapes with a script in the scratchpad that builds the backslash with `chr(92)` and reads and writes bytes, so CRLF stays. Python that edits files goes in a file written by the Write tool, never in a Bash heredoc.
- Scale: a mailbox has hundreds of thousands of messages and Gmail hundreds of labels. No scan of a list inside a loop over messages, folders or labels: index once (hashtable, `HashSet`, `Dictionary`), and sort big arrays with `[Array]::Sort` (0.04 s for 300,000 UIDs, against 1.6 s for `Sort-Object`).
- Costs measured in PowerShell 7.6: a function call 20 to 80 us (a typed parameter costs more), a `Where-Object` predicate some 4 us. Measure with realistic sizes before proposing a commit. A test of cost compares by ratio (10 against 1000 folders), measured after any cache is filled, so that a slow CI does not fail it.
- Mutation testing: before a commit, undo each part of the change in a copy of the module and run the tests there. A part that no test catches gets a test, or the commit message says why no test can catch it; it also says how many mutations ran.
- Environment variables in the tests: clear one with `Remove-Item -LiteralPath "env:$name" -ErrorAction Ignore`, and put one back with `Set-Item -LiteralPath "env:$name" -Value $saved`, which removes it when `$saved` is `$null`.
- Since .NET 9, `[Environment]::SetEnvironmentVariable($name, $null)`, `$env:NAME = ''` and `Set-Item -Value ''` leave it defined and empty; a test of `Tests/Module.Tests.ps1` keeps `SetEnvironmentVariable` out of the tests.
- Text: every comparison that the culture changes, every match of a wildcard pattern, and all that a sender writes and the module returns or shows go through `Private/Text.ps1` (`Test-Wildcard`, `Test-SameText`, `Format-ShownText`, `Format-ShownBody`).
- Elsewhere only `-cmatch`, `-creplace`, `-csplit`, `[regex]` with `'IgnoreCase, CultureInvariant'`, and `ValidatePattern` with `Options = 'None'`; `Tests/Text.Tests.ps1` fails on any other form.

## Architecture

- `ElektoImapPosh.psm1` loads `lib/MimeKitLite.dll` and `lib/MailKitLite.dll`, then dot-sources `Private/*.ps1` and `Public/*.ps1` inside `#region Functions`, which `Build.ps1` replaces with the functions themselves in the package: keep the marker.
- The full MailKit and MimeKit share the namespaces of the Lite ones, and a type literal resolves to whichever assembly loaded first, so the import stops when the full ones (Mailozaurr loads them) or another file version of a Lite one are already in the session. In exchange, the code uses plain literals (`[MailKit.Net.Imap.ImapClient]`).
- `Public/<Name>.ps1`, one command each, listed in `FunctionsToExport`. `Tests/Module.Tests.ps1` checks the exports, and that each command has a synopsis, a description, examples and every parameter documented.
- `Private/`: `Accounts.ps1` and `PasswordStore.ps1` (accounts.json, passwords, the settings resolved), `Connection.ps1` (connecting, sessions, `Wait-ImapTask`), `Errors.ps1`, `Folders.ps1` (listing, special uses, `Select-ImapFolder`, `Open-ImapFolder`), `Messages.ps1` (search, summaries, texts, threads), `Attachments.ps1` (parts, file names, writing files), `Policies.ps1`, `Text.ps1`.
- `Tests/`: a `*.Tests.ps1` for each area; the servers to test against in `Smtp4dev.ps1`, `FakeGmail.ps1` and `TlsProxy.ps1`; accounts in `TestAccounts.ps1`; the container in `Container/`.
- `Dependencies/` is a project that is only restored, never built: it is there for Dependabot and for the NuGet audit (`NuGetAuditMode` all, NU1901 to NU1904 as errors), which fails the build on a known vulnerability.

## How the code works, everywhere

- Errors: a failure the user must see is reported once, by `Write-ImapError $Cmdlet ...` (a public command passes its `$PSCmdlet` to the helpers), with an ErrorId and a category, and the helper returns `$null` or `$false`.
- Never throw and catch on the way: each exception caught lands in `$Error` and `-ErrorVariable`, and one failure reads as five (measured). A configuration that cannot be read (accounts.json, `IMAP_PORT`) is still thrown.
- An exception of .NET (a method that throws) ends only its own statement, and the function goes on, unless a try/catch or `$ErrorActionPreference = 'Stop'` is up the stack. Code that must stop at the first failure (writing accounts and passwords) sets `'Stop'`.
- MailKit runs by its `...Async` methods through `Wait-ImapTask`, which waits in 200 ms steps, so that Ctrl+C ends the command at once, and returns the text of a failure, nothing for success (a missing task or an empty message is a failure too). Never a synchronous call: `Connect` held a stopped pipeline for 120 s.
- A command that reads keeps a session per account from `begin` (`Get-ImapSession`), opens it the first time `process` needs it, logs out in `end`, and only disposes in `clean`. An account that fails is one non-terminating error, and the other accounts go on. Details in `.claude/rules/connections.md`.
- Commands take the pipeline by property name (Account, Folder, Uid). A name from the pipeline is literal, a typed one may be a pattern or a special use: tell them apart in `begin` (`$folderFromPipeline = -not $PSBoundParameters.ContainsKey('Folder')`, then `Select-ImapFolder -Literal`), since a typed parameter is never replaced by the pipeline.
- Output objects carry a `PSTypeName` (`ElektoImapPosh.Folder`), with a table view in `ElektoImapPosh.Format.ps1xml`. A folder's full name is the property `Folder`, not `Name`, so it binds to `-Folder` of the next command; `-Account` takes the alias `Name` from `Get-ImapAccount`.
- Every path that reads (list, search, read, save) goes through the policy check, made on the headers before a body or an attachment is fetched; a command parameter only narrows the policy, never widens it. See `.claude/rules/policies.md`.

## Pitfalls of PowerShell with MailKit and MimeKit

- `IMailFolder` is `IEnumerable<MimeMessage>`: a folder written to the pipeline is enumerated, downloading every message. Return folders in an array (`return , $folders`), and assign such a list before piping it (`$parts = Get-ImapPartList ...`), since one that starts a pipeline is one object.
- `$folder.Fetch(0, -1, [MailKit.MessageSummaryItems]'...')` binds the `IFetchRequest` overload and fails: pass `[MailKit.FetchRequest]::new($items)`.
- `[MimeKit.HeaderId]::Subject` fails (the enum has both `Autosubmitted` and `AutoSubmitted`): cast a name (`[MimeKit.HeaderId]'Subject'`) or find a header by its `Field`.
- `$E::New(...)` on `[System.Linq.Expressions.Expression]` is read as its constructor, not the factory `Expression.New`: call a static method instead. Code that runs on a thread of MailKit or of a task (the certificate callback, the write of a file) is such a compiled delegate, since a script block has no runspace there.
- Variable names ignore case and a `foreach` makes no scope, so `foreach ($domain in ...)` in a function with a parameter `$Domain` overwrites it. `Tests/Module.Tests.ps1` fails on that, and on an assignment to a parameter in another spelling.
- PowerShell unwraps a `Nullable`: MailKit's `InternalDate` and a `[Nullable[datetime]]` parameter arrive as the value, so use `.LocalDateTime` or `.Date`, not `.Value`.

## Invariants

- Read-only by construction, since Gmail has no read-only credential: folders opened with `FolderAccess.ReadOnly` (EXAMINE), bodies fetched with BODY.PEEK, so reading never sets `\Seen`.
- Writing needs the account's permission for its kind of change (`AllowWrite`: `Flags`, `Move`, `Labels`, `All` or `None`, the default; `IMAP_ALLOW_WRITE` without accounts).
- Every command that changes the mailbox calls `Test-ImapWriteAllowed` with its kind first (or `Open-ImapFolder -ForWrite <kind>`), and refuses with `WriteNotAllowed`: EXAMINE does not stop COPY, CREATE, RENAME, DELETE or APPEND (Copilot on #5).
- Never delete a message; at most, move it to the trash. Commands that write use ShouldProcess and ConfirmImpact, as ElektoMailPosh's `Remove-MailAccount`.
- Never read the `ElektoMailPosh:<account>` credential: each tool has its own app password.
- TLS always (implicit on 993, STARTTLS required elsewhere), never MailKit's `Auto`, which falls back to plain text; only the account setting `NoTls` turns it off.
- A policy prevents accidents and makes the owner's intent explicit; it is no barrier against the agent, which is not an adversary. Metadata (headers, subject, labels, attachment names and sizes) is always readable, and what a policy does not do is said plainly in the README, whose top section warns whoever gives the module to an agent.
- Never fetch remote content nor follow links. Reading by IMAP sends no read receipt.

## Decisions taken with JP (ask before revisiting)

These, and every one marked "decided with JP" in `.claude/rules/`.

- PowerShell 7.6 or later and the `net10.0` assemblies: .NET 8 is out of support.
- Standard IMAP first: Gmail's quirks are supported, but nothing depends on what only Gmail has. An extension is used when the server announces it (X-GM-EXT-1), never required; `-Query` (X-GM-RAW) is the one exception, documented as Gmail only.
- Accounts are not shared with ElektoMailPosh: `accounts.json` in `IMAP_CONFIG_DIR`, else `ElektoImapPosh` under `%APPDATA%` (elsewhere `$XDG_CONFIG_HOME` when absolute, else `~/.config`). Passwords from `IMAP_PASS_<ACCOUNT>`, then the Credential Manager (`ElektoImapPosh:<account>`) or an owner-only `secrets/<account>` on Linux and macOS.
- Without accounts, `IMAP_USER` and `IMAP_PASS` (required), `IMAP_SERVER` and `IMAP_PORT` (default `imap.gmail.com:993`), ignored while an account is in use. No fallback to the `SMTP_*` variables of ElektoMailPosh: a mailbox opened with credentials meant for sending is a mistake better reported than made.
- App passwords (PLAIN) only; OAuth2 (XOAUTH2) when a Microsoft 365 mailbox needs it.
- No test-only code path: a tool for power users gets public, documented settings, not hidden hooks nor restrictions for the user's own good. So `NoTls` (smtp4dev has no TLS on IMAP) and `SkipCertificateCheck` are account settings, with `IMAP_NO_TLS` and `IMAP_SKIP_CERTIFICATE_CHECK`, used by the tests as by anyone; not switches of each command, which a pipeline would repeat.
- No error points at `SkipCertificateCheck` (2026-11-10): the module cannot tell a server with a certificate of its own from something answering in the place of a public server (a proxy that inspects traffic, a hotel's portal), and an agent acts on what an error says. `Test-ImapAccount` says whether the certificate was checked (`CertificateChecked`).
- `-Folder` takes the special uses `Inbox`, `Sent`, `All`, `Drafts`, `Trash` and `Junk` (Gmail translates the names), besides a name. In a folder pattern only `*` and `?` are wildcards, and brackets are literal (`[Gmail]/*`).
- No HTML to text: MimeKitLite has no `HtmlToText`, an agent reads HTML as it is, and whoever wants plain text pipes it to a converter.
- No redaction of the text (CPF, card numbers), and no hiding by recipient: the tool is for getting information. Taking out what drives a terminal or hides text is no redaction, since no reader sees it.
- Big tools for building and testing are fine while CI stays free; what ships stays light.

## Workflow

- Nothing needs a pull request. Small work goes straight on main; larger work goes in a local branch (`feat/...`, `fix/...`, `docs/...`), brought to main with `git merge --ff-only` once done (rebase it on main first when main moved).
- Commit, and bring a branch to main, only when JP asks; push is another step, also only when asked. Ask before anything else that others see (an issue, a comment, a release).
- A pull request only when JP asks for one, for example for a review by Copilot while there is credit. Never request a Copilot review on your own: each one bills JP's budget.
- Dependabot still proposes the actions and the mail libraries in pull requests, where the CI tests them.
- main has a ruleset that requires the two checks of the CI; JP, an owner of the organization, bypasses it, so a push goes straight. Another, which nobody bypasses, refuses a force push to main and its deletion. The CI runs on every push to main, on its last commit only.
- Work that must outlive a machine is pushed, as main or as a branch, not kept in a stash.
- What is planned is in the GitHub issues labelled `planned` (`gh issue list --label planned`); a new plan goes there, not in this file.
- Commit messages as in ElektoMailPosh: `feat:`, `fix:`, `ci:`, `docs:`, `test:`, `deps:`, with the new version at the end when it changes (`...; 0.9.1`), or `chore:` for a commit that only makes a release.
- A release: when JP says so, a round of review first (in Claude Code with Fable, as for 0.9.0). Then the version and its `## <version>` notes in the manifest (one line for each change, written for whoever uses the module), pushed to main.
- Then the tag `v<version>` on the last commit of that push, once its CI is green: `publish.yml` stops unless both checks of the CI passed on the tagged commit, and a commit in the middle of a push has none. A tag `v*` can be neither moved nor deleted afterwards, so run `publish.yml` by hand on main first, a rehearsal that publishes nothing. Details in `.claude/rules/release.md`.
