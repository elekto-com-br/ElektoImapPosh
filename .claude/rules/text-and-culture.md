---
paths:
  - "Private/Text.ps1"
  - "Tests/Text.Tests.ps1"
---

# Text and culture

## Comparing text

- PowerShell compares strings linguistically: `-eq` and `-ceq` (so `Should -Be` and `-BeExactly`) take a name and its decomposed form (NFD) for equal, and they and `-contains` ignore format characters (`'client.example' -eq "cli<U+202E>ent.example"` is true, and so with a soft hyphen or a zero-width space; measured). The keys of a hashtable do not.
- So the names a policy goes by that a sender can write (a domain, the receiving server) are compared by `Test-SameText` (both composed, then `OrdinalIgnoreCase`), and a domain within another by `Test-WithinDomain`. Tests of normalization compare with `[string]::Equals($a, $b, 'Ordinal')`.
- Case is ignored as the culture of the thread does, and in Turkish `I` is not the capital of `i`: in tr-TR, `'X@CLIENT.EXAMPLE' -like '*@client.example'` is false, so a deny list let the sender through.
- Measured in tr-TR. These change with the culture: `-like`, `-match`, `-replace`, `-split`, `switch -Wildcard` and `-Regex`, `Where-Object -Like`, `Select-String`, `Sort-Object -Unique`, `Group-Object`, `ToLower()`, `CurrentCultureIgnoreCase`, and `ValidatePattern` without `Options`. These do not: `-eq`, `-in`, `-contains`, hashtable keys, a plain `switch`, `ValidateSet`, `OrdinalIgnoreCase`.
- `WildcardPattern` (under `-like`) compares a pattern without wildcards, or with only a trailing `*`, as the culture does (NFC and NFD equal), and any other pattern character by character, so a wildcard before an accented letter misses a name written decomposed, as macOS writes names.

## The one place

- This file holds the only ways of comparing text that the culture changes. Every match of a pattern goes through `Test-Wildcard` (`IgnoreCase, CultureInvariant`, text and pattern composed by `ConvertTo-ComposedText`, some 20 us more a match), and every check of a pattern through `Assert-WildcardPattern`, which keeps the message of `-like` itself (a .NET method would wrap it in 'Exception calling "IsMatch"') and checks the pattern composed, as `Test-Wildcard` applies it (Copilot on #14).
- `Tests/Text.Tests.ps1` parses the module and fails on any other form outside this file; a second test feeds it each form, so that it cannot pass by finding nothing.
- PowerShell keeps the regexes it built (for `-match`, `ValidatePattern`) with the culture they were built in, so a test of a regex in Turkish runs in a process that starts in it (`[Environment]::ProcessPath` given a script block, whose output comes back as objects). A test of a match by pattern sets the culture of the thread and puts it back in a `finally`.

## Showing what a sender writes

- A sender can put in text an escape sequence (it clears the screen, OSC 52 writes the clipboard, and PowerShell passes them to the terminal), an override of direction (`fdp.exe` shown as `exe.pdf`), text an AI reads and a person does not see (Unicode tags, U+E0000 to U+E007F; variation selectors in a row), and enough of it to flood an AI's context.
- `Format-ShownText` (one line: the subject, each address's name and address apart, Message-IDs, an attachment's name, the addresses in a policy reason):
  - removes what only changes how a text is shown (`$script:InvisibleCharacter`: soft hyphen, zero-width space, word joiner, BOM, and the marks ALM, LRM, RLM, which can turn the digits of an amount around);
  - shows each run of hidden characters as one U+FFFD (`$script:HiddenCharacter`: Cc and Cf but ZWNJ and ZWJ, which emoji and Persian need; the Cf outside the BMP, which a .NET pattern sees as two halves; a lone surrogate; two or more variation selectors);
  - turns a tab or line break into a space, and cuts at 1000 characters ending in U+2026.
- The name of an address is cut apart, to 200 (`$script:ShownNameLength`): cut with the address, a long name pushed the address out. `Format-ImapAddress` keeps the first 100 addresses of a list, then `... and N more` (decided with JP, 2026-11-06: a script that answers everyone fails on that entry, rather than leave people out unsaid).
- `Format-ShownBody` does the same to a message's text, keeping its tabs and line breaks, and never cuts it (decided with JP: it removes nothing a reader sees, so it is no redaction).
- `Get-AttachmentFileName` takes the same characters out of a file name, with `_` for the hidden ones.
- A test walks every code point .NET knows (in C#: a loop of 1.1 million in PowerShell took 20 s) and checks that the hidden ones are all taken and nothing else is touched.
- Cost: on 1,000 summaries, `ConvertTo-ImapMessage` went from 120 to some 390 us a message, almost all of it function calls (a typed parameter some 40 us, an untyped one 20 us), so `Format-ShownText` takes several texts in one call and looks at them all at once before doing anything.
- MailKit drops from an envelope an address with a control character in it, and keeps one with an override of direction (measured).
