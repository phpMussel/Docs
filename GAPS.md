# GAPS.md

The purpose of this file is to document gaps within the documentation, providing a guide for tasks which need doing, whether that be by outside contributors, by users simply wanting to lend a helping hand, by the maintainer/author themself, by AI assistance or whatever else.

When a task has been completed, its corresponding entry here (if it has one) should be removed. When a new gap or potential task has been identified without being worked upon (e.g., the one which identifies the task doesn't want to, doesn't know how to, or doesn't have time to do the task themselves), a corresponding entry (if one doesn't yet exist) should be added.

## 4. Check quotation marks against language

The translated readmes may use quotation marks which do not match the typographic conventions of their respective languages (e.g., straight quotes instead of «…» in Spanish, „…“ in German, or other language-specific quotation marks), as the original machine translations and later edits may have used mixed styles. Once all other tasks (including task 3) are complete, all documentation files should be checked to ensure that the quotation marks used in prose are the correct ones for the language represented by each file respectively, while leaving code blocks, inline code, HTML attributes, and other non-prose contexts unchanged. Upstream configuration l10n (i.e., the section 5 strings) should also be correctly wherever applicable.

*Note for straight quotes (`"`) and hashes (`#`) in l10n strings at the upstream: Straight quotes and hashes in l10n strings at the upstream (the l10n files) should be escaped exactly once (e.g., `\"` and `\#`). Beware of double-escaping: Double-escaped characters effectively escape the escape character (`\`) rather than the intended character to be escaped, potentially breaking the intended readout in some cases (so watch out for things like `\\"` and `\\#`, and try to normalise them back to `\"` and `\#` if detected). Note that escaping should apply to the content of strings, and not to the string boundaries themselves; escaping the string boundary could break strings in some cases. As an example:*

```
Example string: "When I said "Hi!" to program #1, it responded with "Hello world!""
```

*A correct fix:*

```
Example string: "When I said \"Hi!\" to program \#1, it responded with \"Hello world!\""
```

*All wrong fixes:*

```
Example string: "When I said \\"Hi!\\" to program \\#1, it responded with \\"Hello world!\\""
Example string: \"When I said "Hi!" to program #1, it responded with "Hello world!"\"
Example string: \"When I said \\"Hi!\\" to program \\#1, it responded with \\"Hello world!\\"\"
Example string: "When I said \"Hi!\" to program #1, it responded with "Hello world!""
```

*Other kinds of quotes like `«` and `»` don't need to be escaped.*

*Progress (line removed when done):*
- readme.ar.md
- readme.de.md
- readme.en.md
- readme.es.md
- readme.fr.md
- readme.id.md
- readme.it.md
- readme.ja.md
- readme.ko.md
- readme.nl.md
- readme.pt.md
- readme.ru.md
- readme.ur.md
- readme.vi.md
- readme.zh-Hans.md
- readme.zh-Hant.md
