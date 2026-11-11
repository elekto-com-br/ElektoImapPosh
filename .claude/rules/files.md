---
paths:
  - "Private/Attachments.ps1"
  - "Public/Save-ImapAttachment.ps1"
  - "Public/Save-ImapMessage.ps1"
  - "Tests/Attachments.Tests.ps1"
---

# Attachments and saved files

## What an attachment is

- `Get-ImapFilePart` (also behind `HasAttachments`): a part with a disposition of attachment, or with a name and not an image, as Apple Mail sends a PDF inline or a client a CSV. A named text counts; a text without a name is the text of the message.
- `-Inline` also saves the other leaf parts that are not text nor message (pasted or embedded images, parts without a disposition, files without a name), opt-in since most messages carry logos and signatures. `Get-ImapPartList` lists attachments, then inline parts, each in the order of the structure; the same policy rules apply to both.
- The MIME type is read in lower case: a part without parameters keeps the server's case (Gmail sends BODYSTRUCTURE in upper case), one with parameters comes lowered by MimeKit. MimeKit maps `application/x-zip-compressed` to no extension, so a pattern by name (`*.zip`) is surer than one by type.
- Sizes declared in Content-Disposition are the sender's: `MaxAttachmentSize` goes by the server's.

## Writing a file

- `Test-FileTarget` and `Write-ImapFile` are shared by `Save-ImapAttachment` and `Save-ImapMessage`, with ErrorIds by kind (`AttachmentFileExists`, `MessageFileExists`). `-WhatIf` downloads nothing.
- `-Path` is a directory that must exist (thrown otherwise), of the FileSystem provider. Before the fetch: a file there is replaced only with `-Force`, a directory in its place never, nor a read-only file (`FileInfo.IsReadOnly`, which on Linux says whether the user may write it), nor a file this command saved, since UIDs are per folder.
- The final path is held to `-Path` whatever the name (`Get-ContainedPath`, `PathOutsideDirectory`): the directory resolved as that of a name surely in it, so a root or a share is no special case, and the leaf the name itself, which a name with `..`, a separator, a stream or a dot that Windows drops is not. Names are made safe before, so tests reach it by mocking `Get-MessageFileName` and `Get-AttachmentFileName`.
- Each file is written under a temporary name in the same directory, then renamed, so a watcher never sees half a file, in a task (`$script:SaveFileTask`, a delegate compiled from an expression tree), so that a failure is one `AttachmentWriteFailed` through `Wait-ImapTask` and the file that was there is never returned as if saved (an old file open with no sharing, as Excel keeps a workbook).
- Ctrl+C stops the wait, not the task: the task renames only once it takes a `TaskCompletionSource` (`$commit`), which the command, stopped, takes first in a `finally`; when the task took it first, the command waits for it (Copilot's ninth review on #13). A `finally` entered by Ctrl+C runs to its end; PowerShell notices Ctrl+C in a loop and at a call, not at an assignment (measured). The task starts inside the `try`, so as not to count on that.
- The FileInfo comes from `Get-Item -Force` (without it, a name that starts with a dot is not found on Linux), and falls back to a new `FileInfo` when the file is gone at once.

## The Mark of the Web (Windows)

- The task writes `[ZoneTransfer]`, `ZoneId=3` to the stream `Zone.Identifier` of the temporary file before the rename, which keeps it (measured on NTFS and ReFS), so the file is never in its place unmarked.
- A volume without streams refuses it (FAT32, exFAT) or writes it as a file of its own named with the `:` (the share of WSL, Samba mapping names); the task deletes such a file. Either way the file is saved, and one warning per directory says why (the task returns the reason, `Task<string>`), no error.
- No switch turns the mark off: `Unblock-File`, from the pipeline, takes it off. Tests: `Get-Content -Stream`, and `ElektoImapPoshTests.HeldSave.Unmark`, which sends the mark where no volume takes it.

## Fetching

- A `message/*` part that is not encoded is fetched as the server keeps it (`GetStreamAsync(uid, PartSpecifier)`, `BODY.PEEK[n]`), an .eml byte for byte: MimeKit, parsing it, wrote the line ends of the platform.
- A part that is the whole body of a message has an empty `PartSpecifier`, for which MailKit asks `BODY.PEEK[]`, so the fetch takes `TEXT` for it, or the .eml would carry the headers around it (Copilot's sixth review on #13).
- The decoded size is held to `MaxAttachmentSize` again after the fetch. MimeKit gives a part with an empty body no `Content`, which `Write-AttachmentContent` checks.

## File names (`Get-AttachmentFileName`), the same on every platform

- Only the last part of a path. Composed (NFC), since macOS takes a name and its NFD form for one file; a lone surrogate and U+FFFE, which `Normalize` refuses with an exception (U+FFFE the only code point, measured over all of them on .NET 10), become `_` first.
- The characters that only change how a text is shown are removed, and `_` replaces those Windows refuses and those that hide, reorder or drive (the classes of `Format-ShownText`). No dots or spaces at the end, again after the cut.
- At most 200 bytes of UTF-8 (Linux takes 255), cut after taking 200 characters at most (the byte loop took 36 s on 80,000 characters).
- `_` for the `~` of a name shaped as an 8.3 short name (`REPORT~1.PDF` can stand for another file, which `-Force` would replace), and before a device name (CON, NUL, COM and LPT with a superscript or any Unicode digit, CONIN$, CONOUT$, also followed by spaces).
- `attachment` plus the extension of its type (`MimeTypes.TryGetExtension`) when nothing is left.
- Last, `Get-ShellSafeFileName` (decided with JP, 2026-11-10: renamed, not only documented): `.download` after an extension Explorer hides even with extensions shown (`NeverShowExt`: .lnk, .url, .pif, .scf and others, `$script:ShellExtension`), after `.exe.local` (not `.env.local`) and after an extension `{CLSID}`; `_` before `desktop.ini` and `Thumbs.db`. Up to 209 bytes then.
- The policy holds the name before that change too (`-KeepShellName` in `Get-ImapPartList`), so that `DenyAttachmentTypes '*.url'` still withholds `Invoice.url`.
- A name repeated in a message is numbered, attachments first (`image.png`, `image (2).png`; `.env (2)`), keeping the next number of each name (2,000 copies took 24 s before). `-UniqueName` puts `<Uid>-` before each name.

## Selection, policy and copies

- `-Name` matches the name the message gives or the file's; `-ContentType` the declared MIME type; both validated by `ValidateScript({ Assert-WildcardPattern $_; $true })` (when the script throws, PowerShell ignores `ErrorMessage`).
- A message given twice is saved once; the messages seen are kept per session, not by user, since two servers may give the same user, folder, UIDVALIDITY and UID (Copilot's sixth review on #13).
- Per attachment, after the message check (`MessageWithheld`), all before the fetch: `AllowAttachmentsFrom` (as `AllowReadFrom`; the user's own messages count as authenticated), `DenyAttachmentTypes` over `AllowAttachmentTypes`, and `MaxAttachmentSize` on `Get-AttachmentSize` (an upper bound of the decoded size: base64 is 3/4 of the octets). `AttachmentWithheld` says why.
- The rules on names take the name the file gets (`x.exe.` is saved as `x.exe`), and also the name written when a number or `-UniqueName` changes it, both having to pass (Copilot on #13: a second `secret.pdf`, written as `secret (2).pdf`, escaped an exact deny).
- A part whose content (SHA-256) equals one saved from the same message is not written again, and a file that exists counts, so a rerun gives the same, with a warning naming it. Only a file written counts, and one that exists only when it can be read (`Get-FileHash -ErrorAction Ignore`, which otherwise adds a second error). Empty files are no copies: they all have one hash.

## `Save-ImapMessage`

- For evidence, a mail client, or the headers that tell how a message came; not the normal use. One message whole as the server keeps it (`GetStreamAsync(uid)`, `BODY.PEEK[]`), named `<Uid>-<subject>.eml` or `<Uid>.eml` (`Get-MessageFileName`: the subject through `Get-AttachmentFileName`, its slashes as `_`, so "Invoice 11/2026" is no "2026.eml", and its line breaks as a space).
- One and only one: what comes is kept in `process` and handled in `end`, in a script block of its own that a failing step leaves, so `end` still logs out. More than one saves nothing and connects to nothing (`MoreThanOneMessage`).
- By `-Uid`, or by `-MessageId` (`Find-ImapMessageById`): SEARCH HEADER Message-ID finds the messages whose Message-ID has the text, narrowed by `MaxAgeDays`; their envelopes are held to the whole Message-ID, ordinal, with or without angle brackets, so `abc@x` is not `xabc@x`. Two that have it save nothing, naming their UIDs. More than `$script:MessageIdCandidates` (100) found fetches no envelope (`gmail.com` is part of thousands).
- The policy, before the fetch: `Get-WithheldReason`, then every part of `Get-ImapPartList`, inline ones included, since the .eml carries them all; the first part withheld says why, with how many more. `MaxMessageSize` again on the message fetched. `MaxMessages` is not counted.

## Tests

- Against the fake Gmail, which serves several parts per message (a TEXT part needs its line count in BODYSTRUCTURE, or MailKit fails on the NIL after it; the key `Whole` makes a message whose whole body is one part), an empty part as nothing, and one client at a time.
- The write is held by a wrapper in C# (`ElektoImapPoshTests.HeldSave`) of `$script:SaveFileTask`, in a runspace that `BeginStop` stops (`Start-HeldSave`, which takes the command as text, since a script block keeps to the runspace it was made in).
- Mutations no test catches, kept on purpose: the mark written after the rename (same end, but a watcher would see the file unmarked); the task started just before the `try` (PowerShell notices Ctrl+C only at the call inside it).
- `MimeKit.Tnef.TnefPart.ExtractAttachments` is in MimeKitLite, should a winmail.dat ever need opening.
