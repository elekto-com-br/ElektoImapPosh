---
paths:
  - "Private/Accounts.ps1"
  - "Private/PasswordStore.ps1"
  - "Public/*-ImapAccount.ps1"
  - "Tests/Accounts.Tests.ps1"
  - "Tests/TestAccounts.ps1"
---

# Accounts and passwords

## The file

- `accounts.json` is read ignoring case. `AllowWrite` is a list there, with `true` and `false` read as all and none.
- It is written beside itself and renamed into place (#4). When it is a link, as GNU stow makes one into a dotfiles repository, the file it finally points to is written (`[IO.File]::ResolveLinkTarget($path, $true)`): the rename over the link would put a regular file in its place and leave the file in the repository behind (#22).
- `$XDG_CONFIG_HOME` counts only when it is an absolute path, as the XDG specification and .NET take it.

## Stopping at the first failure

- `Write-AccountFile`, `Save-StoredPassword` and `Clear-StoredPassword` set `$ErrorActionPreference = 'Stop'`, so a failure stops `Set-ImapAccount` and `Remove-ImapAccount` before a password and the file stop matching (#23: a password file that could not be deleted was reported deleted, and its account removed).
- The password file is deleted by `[IO.File]::Delete`, as the Credential Manager deletes, so that the test on Linux covers the stop that Windows relies on.
- Such a test runs the command in a process of its own (`Invoke-AsUserScript` in `Tests/Accounts.Tests.ps1`, with `-OutputFormat text`): Pester runs each test inside a try/catch, where the exception stops the command with the fix or without it, and a child `pwsh` given a script block answers in XML, which stops it too (both measured). The test then checks what the command did before it stopped.

## Reading a password throws nothing

- `Read-StoredPassword` reads the file by a task (`Wait-ImapTask`), and the module's Credential Manager wrapper gives a failure in an out parameter, so a store that cannot be read is one `PasswordUnreadable` for its account, and the other accounts go on. `Get-ImapAccount` shows it `Unusable`, with a warning; `Set-ImapAccount` warns rather than call the password missing.
- A password file that others can read is refused the same way. It was thrown before: a command over several accounts ended at it, and under `-ErrorAction SilentlyContinue` PowerShell skipped the `throw` and the password was used all the same (measured on Linux).

## Tests

- `Set-TestAccount` (`Tests/TestAccounts.ps1`) takes `-SavedEnvironment`, and a `Port` for an account (a second fake server for a test with two accounts).
- The tests that need an ordinary user skip themselves as root (WSL runs as root by default).
