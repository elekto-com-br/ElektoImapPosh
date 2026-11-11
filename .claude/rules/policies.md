---
paths:
  - "Private/Policies.ps1"
  - "Public/*-ImapPolicy.ps1"
  - "Tests/Policies.Tests.ps1"
---

# Policies

## What a policy is for

- It prevents accidents (an agent reading the full message it should not) and makes the owner's intent explicit. It is not a protection against the agent, which is not an adversary.
- The README says plainly what a policy does not do: metadata is always readable; an agent with a shell, as the same user, can change the policy, edit accounts.json or read the password; senders can be forged; there are no rules for the services that send codes and password resets; mail is untrusted input (prompt injection). Each command's help says the same where it applies.
- The top section of the README warns whoever gives the module to an agent (decided with JP, 2026-11-09). It is no prohibition: JP uses the module with agents. It says:
  - the responsibility is the user's alone (caveat emptor), and what an agent reads goes to the provider of its model;
  - never let instructions reach an agent by mail;
  - what an agent reads is not always what the user sees: plain text and HTML are two versions the sender writes, and styles hide text no filter sees;
  - attachments go in a directory of their own, never a project's working directory, where a `CLAUDE.md` or `Directory.Build.props` named by the sender acts by its presence.

## Format and commands

- A policy is a named object in `Policies` of accounts.json, apart from the accounts, followed by an account through its setting `Policy`; several accounts may share one. An account without a policy may read everything (writing still needs `AllowWrite`).
- `Set-ImapPolicy` changes only the settings given (an empty list or value removes one, 0 removes a limit); `Get-ImapPolicy` lists the accounts that follow each; `Remove-ImapPolicy` refuses one in use (`PolicyInUse`); `Set-ImapAccount -Policy ''` removes, and an unknown policy is refused.
- Without accounts, `IMAP_POLICY` names a policy of accounts.json, ignored while an account is in use.
- An account whose policy does not exist (a file edited by hand) reads nothing: `Resolve-ImapConfiguration` reports `PolicyNotFound`, and the file stays readable so the account can be fixed. Settings carry the resolved policy as `Policy` (its rules plus `Name`, or `$null`).
- In the file, an empty list is refused rather than guessed (allow none, or no rule?). Sizes are in bytes.
- Patterns are PowerShell wildcards matched by `Test-Wildcard`, but for the brackets of a folder pattern, taken as written. Senders need an `@` (`*@example.com`), or a deny list would match nothing and let everything through. Folders are as `-Folder` takes them (special uses included, through `Select-ImapFolder`). Attachments are a MIME type when they have a `/` (`image/*`), a file name otherwise (`*.pdf`).
- Refused when set: an invalid pattern (`report[12`), which would fail only when applied, and a bare extension without wildcards (`.pdf`, `pdf`), which would match a file of that very name only; `.env.*`, `.config.json` and `report[12]` are fine (Copilot on #10).
- `Set-ImapPolicy` warns when an allow list of senders has no `TrustAuthenticationResults`, since it then passes no sender.

## What it governs

- Folders whose messages may not be read nor changed; senders whose full message may be read (allow list) or not (deny list); senders whose attachments may be saved; attachments by MIME type and file name; a time window, so old mail is not searched; limits per command (messages, size of a message, size of an attachment), checked on the metadata (RFC822.SIZE, BODYSTRUCTURE) before anything is downloaded.
- An allow list, when present, denies what it does not name; a deny list wins.
- One check for every path (list, search, read, save, threads), on the headers, before the body or an attachment is fetched. A command parameter only narrows the policy.
- The agent sees each message's metadata, and knows when its body is withheld: `Withheld` on each message of `Get-ImapMessage` says why (or is `$null`), and `Read-ImapMessage` refuses with `MessageWithheld` and the reason. Never a silent omission: knowing why something that exists cannot be read is part of the use.
- `MaxAgeDays` goes into the SEARCH (an earlier `-Since` is narrowed to it). `MaxMessages` counts per account over the whole command, lowering `-First`, with a warning saying how many the policy left out.
- The rules on attachments see each file whole: an attached message (`message/rfc822`) and a zip are not looked into, and the README and the help of `Set-ImapPolicy` and `Save-ImapAttachment` say to deny them (`message/*`, `*.zip`) beside programs. Looking into an attached message is left for later: it would change what `Read-ImapMessage` shows.

## Folders and Gmail's labels

- On Gmail a message is also withheld when one of its labels is a denied folder (system labels such as `\Inbox` and `\Sent` stand for their special-use folders): otherwise All Mail (`-Query`) or the inbox would leak what `DenyFolders` withholds. The labels are indexed once (`Get-PolicyFolderSet`), not matched against every folder for each message.
- Gmail marks no folder `\Important` in its LIST (SPECIAL-USE; XLIST would), so a special use named in `DenyFolders` withholds the messages with its system label whether a folder is marked with it or not (`DeniedUses`).
- Gmail leaves the label of the folder open out of the X-GM-LABELS of its messages (measured), so in a folder without a special use the messages with its label are found by one `SEARCH X-GM-LABELS` per folder in the session (`Get-LabelledUidSet`, only with X-GM-EXT-1; a search that fails withholds). The full name `[Gmail]/Important` withholds only what is read from that folder.
- A deny list that names nothing fails open: an entry of `DenyFolders` that matches no folder (a typo, a rename, Gmail's translated names) withholds nothing.
- `Test-ImapAccount` warns, once, of the entries that match no folder of the account (`Get-UnmatchedDenyFolder`, which repeats the comparisons of `Get-PolicyFolderSet`); only there, on demand, since a policy shared by several accounts may rightly name a folder one of them lacks (decided with JP, 2026-11-10).
- Gmail's categories are no folders nor labels to IMAP: X-GM-RAW `category:promotions` finds them, as does `SEARCH X-GM-LABELS` by undocumented names (`^smartlabel_promo`). No policy by category, a guess of Gmail's, and `-Query` stays free (decided with JP); the README says how to search them.

## Authenticated senders

- Sender rules hold only for an authenticated sender. `TrustAuthenticationResults` names the receiving server (`mx.google.com` on Gmail). Only the topmost `Authentication-Results` counts, and only when it is of that server; `X-Original-Authentication-Results` never, since any sender can write it. A message with more than one From is not authenticated.
- Authenticated: `dmarc=pass` with `header.from` the domain of the From or a parent of it (`Test-WithinDomain`: Gmail names the domain whose record it applied, `example.com` for `news.example.com`); or, when there is no DMARC result at all, a DKIM pass of that very domain (`header.d`, or the domain of `header.i`), as DMARC takes an aligned signature. A DMARC result, when present, decides. MimeKitLite parses the header (`AuthenticationResults.TryParse` on its `RawValue`).
- Allow lists match only authenticated senders, so a policy without `TrustAuthenticationResults` passes none. Deny lists match the From as written, and also the Sender, the Reply-To and every X-Original-From (`Get-MessageAddress`), since an address there only withholds more.
- Messages in the special Sent folder count as authenticated (the user's own carry no such header), and the docs say so.
- Gmail removes an `Authentication-Results` that claims its name and keeps those of other servers below its own (measured on a real Gmail, 2026-11-07).

## Relays: Google Groups (`UseXOriginalFrom`)

- A group of the mailbox's domain rewrites the From ("'Name' via Group" <group@example.com>) and keeps the original in Reply-To, X-Original-From and X-Original-Sender; Gmail's results for the group have a DKIM pass and `arc=pass` but no DMARC result. Without help an allow list withholds every relayed message, and a deny list on a sender misses it.
- `UseXOriginalFrom` is a switch of the policy, since a command parameter may only narrow it, and off by default, since it takes understanding headers.
- With it, allow lists judge the topmost X-Original-From (`Get-RelayedSender`) only when the From is of the domain of the mailbox's user and authenticated, and the `arc=pass` comment of the trusted header (`dmarc=pass fromdomain=client.example`, MimeKit's `ResultComment`, read ignoring case) names that domain or a parent of it.
- A sender named in X-Original-From and not taken must be in the list too, as the From is (`Named`); a header that names no single sender withholds. The `Withheld` reason says which condition a message missed.
- Without the switch, an allow list judges the group itself, so one that names the group or the whole domain passes whatever the group relays: the README and the `team` example of `Set-ImapPolicy` say so.
- Meant for Google Workspace. On gmail.com every Gmail user is of the mailbox's domain, so only the ARC check tells a group's message from a forged one; the README says so, with no list of public domains in the code (decided with JP).

## Mail from inside the domain (`TrustSameDomain`)

- Google Workspace delivers mail between users of one domain with no Authentication-Results (measured, 2026-11-09), so an allow list withholds every colleague.
- `TrustSameDomain` (decided with JP: a policy switch, off by default, since a server that does not stamp every message from outside would let a forged colleague through) takes for authenticated a sender of the very domain of the user (not a parent nor a child) whose message has no Authentication-Results of the trusted server anywhere (`Test-InsideSender`).
- Google stamps every message from outside, a forged one included, so such a message comes with results, which then decide. A header that cannot be read counts as one of that server.
- Without the switch, the reason of a withheld colleague says that `TrustSameDomain` would take it.

## Searching is not reading (`DenyQuery`)

- The server matches `-From` and `-Subject` against the headers of every message, and Gmail's `-Query` against their text, withheld ones included, and `Get-ImapMessage` lists the withheld ones that match, with their reason: a search tells whether a withheld body has a phrase.
- `DenyQuery` (decided with JP, 2026-11-10: a policy switch, off by default, since `-Query` is the only way to search as Gmail does) makes `Get-ImapMessage` refuse `-Query` once per account (`QueryNotAllowed`), before any folder is opened. `-From`, `-Subject`, `-Since` and `-Unread` stay; `Get-ImapThread` searches by X-GM-THRID, which tells nothing of the text.

## Tests

- Tests send messages to smtp4dev with the headers they need (it adds none); the fake Gmail lists the folder of important messages unmarked and leaves the label of the folder open out, as Gmail does.
