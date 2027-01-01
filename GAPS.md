# GAPS.md

The purpose of this file is to document gaps within the documentation, providing a guide for tasks which need doing, whether that be by outside contributors, by users simply wanting to lend a helping hand, by the maintainer/author themself, by AI assistance or whatever else.

When a task has been completed, its corresponding entry here (if it has one) should be removed. When a new gap or potential task has been identified without being worked upon (e.g., the one which identifies the task doesn't want to, doesn't know how to, or doesn't have time to do the task themselves), a corresponding entry (if one doesn't yet exist) should be added.

## 1. Tone audit

The intended tone of the documentation should be polite (avoid any potentially rude, impolite, or obnoxious phrasing), formal (the audience is public and we don't know who'll be reading the documentation, so relevant formality should be applied wherever applicable), concise (avoid excessive, needless verbosity wherever possible; when simple words/phrasing and complex words/phrasing are equally capable of conveying the exact same intended meaning, the simpler option is generally preferred to maximise intelligibility for all potential readers; more complex words/phrasing can sometimes be useful to provide greater emphasis, clarification, nuance, or contrast to a point being conveyed, and in those cases, using the more complex words/phrasing could sometimes be justified and preferred, but in cases where the added complexity provides zero benefit, the simpler option would be preferred and the more complex option should be avoided; very highly localised idioms which are difficult to translate should likewise be avoided wherever possible in order to assist future translators, e.g., instead of "on-the-fly", writing "simultaneously", "at the same time", or "on demand" depending on context, because "on-the-fly" doesn't really translate well into any language outside English), instructional (people tend to read documentation when they want to understand or learn about something), and I.T.-oriented (given the purpose of the package which the documentation documents, we can assume that most people reading will have at least some experience in I.T. and in running their own websites, so terminology and phrasing geared toward an I.T. audience would be appropriate).

Because the documentation has been written slowly over numerous years, the tastes and writing style of the author might've changed or diverged over that time, or there may be multiple writers involved with differing tastes and styles, so an audit could be worthwhile, against both the authoritative source (the English version) as well as the various other language versions.

*Progress (line removed when done):*
- readme.ar.md
- readme.fr.md
- readme.id.md
- readme.it.md
- readme.ja.md
- readme.nl.md
- readme.pt.md
- readme.ur.md
- readme.vi.md

## 2. Basic spellchecking and grammar checking

The English version of the documentation is the original, authoritative source. The other language versions are translations. Many parts of those translations were machine translated and are anticipated to contain numerous spelling and grammar errors, so checking for and correcting those errors remains an ongoing task. The documentation is lengthy and there are multiple supported languages, so this task would be performed in small, well-targeted stages.

*Note for ar/ur: Beware of "RTL traps". Beware of lexical interference: It's not unsual for words, particles, or characters exclusive to one of these languages to accidentally end up in translations for the other (this can happen both with machine translation and human translation alike). E.g., Arabic-only in Urdu, Urdu-only in Arabic, Persian-only in Urdu or Arabic, Urdu-only or Arabic-only in Persian, etc. We might be able to grep for this if a sufficiently-reliable list can be formulated. Some unclosed hyperlinks were found in the Urdu translation a few days ago, which the owner has since fixed. There may be others which weren't found before; Worth briefly checking before beginning anything else.*

*When correcting any specific, well-defined I.T. terminology (this applies to all languages): Check to ensure the same corrections are applied thoroughout the file (other than where there's a strong grammatical reason to do otherwise), so that the intended meaning throughout the file where the term occurs is clear to readers. If different terms are used in a translation where the authoritative source would use the same term, when possible, attempt to normalise, accepting what would be most correct and natural to a native reader and rejecting what would not be most correct or natural. If anomalies are detected in a file, attempt to resolve them and report the result. Try to avoid awkward and/or unnatural phrasing.*
*If spellchecking for a particular language is done over multiple rounds, aim to do section 5 ("CONFIGURATION OPTIONS") last. The configuration strings are mirrored at `phpMussel/FrontEnd`, `phpMussel/Web`, and `phpMussel/Plugin-PHPMailer` under the `l10n` directories at those repositories. The `DocGen` script attached to this repository is capable of automatically syncing the configuration strings at those repositories to the READMEs at the repository here (for syncing purposes, the repository here is the downstream, and the aforementioned three containing `l10n` directories are the upstream). If possible, try to replicate any changes made to configuration strings here at the upstream, so that nothing will be lost when `DocGen` next runs (or if you're unable to, report as such).*

*Progress (line removed when done):*
- readme.ar.md
- readme.fr.md
- readme.id.md
- readme.it.md
- readme.ja.md
- readme.nl.md
- readme.pt.md
- readme.ur.md
- readme.vi.md

## 3. Check UI label references against the l10n data (GATED)

In the translated readmes, instructions that tell users to click a particular button or select a particular option (e.g., "Click Update to save the configuration") quote the label by name. Those quoted labels should match the labels actually shown by the corresponding l10n data (`phpMussel/FrontEnd/l10n/<language>.yml`), but spelling and grammar corrections, tone changes, and original machine translations might have caused mismatches. Once all the spelling and grammar checks (task 2) and tone audits (task 1) are complete, all the translated readmes (and the English one) should be checked for such mismatches, correcting either the readme or the l10n data, whichever is most correct.

## 4. Check quotation marks against language (GATED)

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
