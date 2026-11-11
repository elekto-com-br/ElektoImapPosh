---
paths:
  - "Private/Folders.ps1"
  - "Private/Messages.ps1"
  - "Public/Get-ImapFolder.ps1"
  - "Public/Get-ImapMessage.ps1"
  - "Public/Read-ImapMessage.ps1"
  - "Public/Get-ImapThread.ps1"
  - "Tests/Folders.Tests.ps1"
  - "Tests/Messages.Tests.ps1"
  - "ElektoImapPosh.Format.ps1xml"
---

# Folders, messages and threads

## Folders

- The folders a command can open are those of the personal namespaces (`Get-ImapFolderList`), and the inbox. On a server whose personal namespace is `INBOX.` (Courier, Cyrus, the Dovecot of cPanel), MailKit lists by `LIST "" "INBOX.*"`, which INBOX does not match (RFC 3501), so the inbox MailKit holds since the login (`$client.Inbox`) goes first when the listing left it out. Shared namespaces and those of other users are not listed, and the README says so.
- `Get-ImapFolder` takes the counts with the listing only from a server with LIST-STATUS (`Test-ListStatus`; Gmail has it). From one without it, it asks STATUS of each folder it shows, one request each (decided with JP, 2026-11-10: the counts stay at that cost, which the help and the README state); a folder that refuses is one `FolderStatusFailed`.
- Never ask MailKit for the counts with the listing of a server without LIST-STATUS: it asks STATUS of every folder listed, the `\Noselect` ones too, and the first refusal failed the whole listing (Proton Mail Bridge).
- `Find-ImapFolder` keeps the folders of each name for the session: searching them all for each message of a pipeline took 3 ms a message with 500 labels.

## Listing messages

- Every object of `Get-ImapMessage` has the same shape: `ThreadId` and `Labels` are `$null` off Gmail. Addresses as `Name <address>`, at most 100 of a list (`Format-ImapAddress`).
- `Date` is INTERNALDATE, when the server received it: what `-Since` and `MaxAgeDays` filter on, and what the sender cannot forge. The day compared is `InternalDate.Date`, the day as the server keeps it, which IMAP's SINCE compares, not `LocalDateTime`.
- `-First` (default 50) is per folder, newest first. `MaxMessages` counts per account over the whole command; its warning says how many the policy left out, and none comes when `-First` cuts.
- MailKit's `FetchAsync` may return summaries of messages not asked for, when another client changes the folder: `Get-ImapMessageSummary` keeps only the UIDs asked for (Copilot on #11).
- MailKit sends X-GM-RAW as an atom when the search has no space, quoted otherwise. A label `NIL` in X-GM-LABELS is a label named "NIL" (MailKit issue #244), which MailKit returns as that text: keep it.
- Gmail's `has:attachment` counts images shown in a body, which `HasAttachments` does not; the README says so.

## Reading a message

- `Read-ImapMessage` fetches only the text parts (BODY.PEEK of each), never the whole message, so attachments are not downloaded. A `UidValidity` that differs from the folder's is `UidValidityChanged`.
- The parts come from BODYSTRUCTURE (`Get-ImapTextPart`): of a multipart/alternative the last version with a text of the kind, as MailKit takes it; of a related its root (the `start` parameter, else the first part); of any other multipart every text, joined with an empty line in the line ends of the platform; never a part that `Get-ImapFilePart` takes for an attachment (a named text).
- Not MailKit's `TextBody` and `HtmlBody`: they take a named text for the text of the message, so a file the policy kept from being saved was read whole, and they stop at the first text of a multipart/mixed, so the text after an attachment was left out unsaid (Apple Mail puts a file where it was dragged).
- `Text` holds the text/plain parts, or the HTML when there is none, and `Format` says which; `-Html` asks for the HTML. A message whose only text is a file has none (`Text` and `Format` `$null`, the file in `Attachments`).
- From the pipeline, messages are read in batches of `$script:ReadBatchSize` (100) UIDs (`Read-ImapMessageBatch`): the summaries of each folder of a batch in one FETCH, then each text in the order the messages came, reopening a folder when another was opened since.
- The policy of each message is checked when the summaries of its folder come, while that folder is the one open, and the answer is kept for the texts: on Gmail the check may search the folder for a label (`Get-LabelledUidSet`), which MailKit refuses on a folder not open (a regression of #28).
- The texts stay one round trip each: MailKit fetches a part of one message at a time (`GetStreamsAsync` takes no section, `FetchRequest` no part). Once `MaxMessages` is spent, a batch not yet fetched is left out without fetching anything.

## Threads (Gmail)

- `Get-ImapThread` is Gmail only (`ThreadNotSupported`, once per account): `UID SEARCH X-GM-THRID` in All Mail (`Open-NamedImapFolder 'All'`), oldest first by UID, as Gmail shows a conversation, each message as `Get-ImapMessage` returns it.
- `-ThreadId` takes `$null` (`[AllowNull()]`), which a message of another server carries, so that the error says why: PowerShell only said it was null, in an error `-ErrorVariable` missed (measured).
- A thread given more than once is listed once (a `HashSet` of the session); one with no message is `ThreadNotFound`, which says when `MaxAgeDays` may be why. `MaxMessages` keeps the newest of a thread. No `-First`: Gmail keeps a conversation to 100 messages. The trash and the spam are not in All Mail.
