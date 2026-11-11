---
paths:
  - "Private/Connection.ps1"
  - "Private/Errors.ps1"
  - "Public/Test-ImapAccount.ps1"
  - "Tests/Connection.Tests.ps1"
---

# Connections

## Waiting on MailKit

- `Wait-ImapTask` returns the text of a failure and nothing for success, so a failure is never nothing: a missing task (the method threw instead) is a failure, and so is an exception with an empty message, which MailKit gives a login refused with a code and no text (`NO [AUTHENTICATIONFAILED]` was taken for accepted). Tested by `Start-FakeImapServer -LoginAnswer`.
- Ctrl+C stops the wait, not the task: a task that changes files must not go on after the command ends (see `.claude/rules/files.md`).

## A connection lost in the middle

- MailKit's `OpenAsync` and `GetFoldersAsync` check the connection before they give a task, and throw (`ServiceNotConnectedException`), which ends only their statement: the folder was taken for open and the listing for empty, and each message left gave an error with a false cause (495 errors for 250 messages). The other methods the module calls fail by their task (read in the decompiled MailKitLite).
- So `Open-ImapFolder` (which every message goes through), `Get-ImapFolderList`, and the loops that would fail once per item (STATUS of each folder in `Get-ImapFolder`, each part in `Save-AttachmentFile`) call `Test-ImapConnection` first.
- A lost connection is reported once for the session (`ConnectionLost`, after the error of the operation it cut short: two errors), and the account is given up for the rest of the command, as one that could not connect. No reconnection, which would cost a login and could loop on a server that keeps dropping (both decided with JP, 2026-11-10). Tests: the key `DropOn` of the fake Gmail.

## Ending a connection

- `Disconnect-ImapClient` logs out for 2 s at most (`$script:LogoutTimeout`) and disposes in a `finally`; with `-Abort` it only disposes.
- A command passes `-Abort` unless it got to its end, by a flag set after its last output (`$ended` in `Test-ImapAccount`, `$answered` in `Connect-ImapClient`), never by `$PSCmdlet.Stopping`: after Ctrl+C down the pipeline (the command waiting in its own output), its `finally` runs with `Stopping` still false and is not interrupted (tested).
- While a login waits, MailKit refuses any other command ("busy"), so no LOGOUT can go out then. Tests: `Start-FakeImapServer`, a fake server that stays silent at LOGIN or LOGOUT; and "stops at once on Ctrl+C", which catches a synchronous call.

## Sessions

- `Resolve-ImapAccountName` expands `-Account`: wildcards, names as given, `''` for the default account or the `IMAP_*` variables.
- A session is kept under the name given and under the account's name, so `''` and the default account's name share one connection and one count of `MaxMessages` (Copilot on #11); `Close-ImapSession` closes it once.
- A failure to connect is reported once, then that account is skipped for the rest of the command.

## Certificates and `Test-ImapAccount`

- MailKitLite never consults `ServicePointManager`, so only the account setting `SkipCertificateCheck` makes the module accept a certificate that does not validate. Its callback is a delegate compiled from an expression tree (`$script:AcceptAnyCertificate`), since MailKit calls it on a thread with no runspace.
- `Test-ImapAccount` connects, authenticates, and shows how the connection was secured, whether the certificate was checked (`CertificateChecked`, a boolean so that a script tests it, false also with `NoTls`; decided with JP, 2026-11-10), and the capabilities. For a policy with `DenyFolders` it lists the folders and warns of the entries that match none.
