# GAPS.md

The purpose of this file is to document gaps within the documentation, providing a guide for tasks which need doing, whether that be by outside contributors, by users simply wanting to lend a helping hand, by the maintainer/author themself, by AI assistance or whatever else.

When a task has been completed, its corresponding entry here (if it has one) should be removed. When a new gap or potential task has been identified without being worked upon (e.g., the one which identifies the task doesn't want to, doesn't know how to, or doesn't have time to do the task themselves), a corresponding entry (if one doesn't yet exist) should be added.

## 1. Tone audit

The intended tone of the documentation should be polite (avoid any potentially rude, impolite, or obnoxious phrasing), formal (the audience is public and we don't know who'll be reading the documentation, so relevant formality should be applied wherever applicable), concise (avoid excessive, needless verbosity wherever possible; when simple words/phrasing and complex words/phrasing are equally capable of conveying the exact same intended meaning, the simpler option is generally preferred to maximise intelligibility for all potential readers; more complex words/phrasing can sometimes be useful to provide greater emphasis, clarification, nuance, or contrast to a point being conveyed, and in those cases, using the more complex words/phrasing could sometimes be justified and preferred, but in cases where the added complexity provides zero benefit, the simpler option would be preferred and the more complex option should be avoided; very highly localised idioms which are difficult to translate should likewise be avoided wherever possible in order to assist future translators, e.g., instead of "on-the-fly", writing "simultaneously", "at the same time", or "on demand" depending on context, because "on-the-fly" doesn't really translate well into any language outside English), instructional (people tend to read documentation when they want to understand or learn about something), and I.T.-oriented (given the purpose of the package which the documentation documents, we can assume that most people reading will have at least some experience in I.T. and in running their own websites, so terminology and phrasing geared toward an I.T. audience would be appropriate).

Because the documentation has been written slowly over numerous years, the tastes and writing style of the author might've changed or diverged over that time, or there may be multiple writers involved with differing tastes and styles, so an audit could be worthwhile, against both the authoritative source (the English version) as well as the various other language versions.

*Progress (line removed when done):*
- readme.ar.md
- readme.de.md
- readme.en.md <- Because it's the authoritative source, when doing this task, English should be done first, before any of the other languages (because changes here could affect what is "correct" everywhere else).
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

## 2. Basic spellchecking and grammar checking

The English version of the documentation is the original, authoritative source. The other language versions are translations. Many parts of those translations were machine translated and are anticipated to contain numerous spelling and grammar errors, so checking for and correcting those errors remains an ongoing task. The documentation is lengthy and there are multiple supported languages, so this task would be performed in small, well-targeted stages.

*Note for zh-Hans/zh-Hant: the section 6 offsets text added during task 4 uses 节 for PE "section", while the existing PE sectional signature headings use 部分. Reconcile this terminology when performing this task. Be careful to ensure correct spacing around words (e.g., where English loanwords or I.T. terms are inserted within Chinese text) when correcting (many previous machine translations implemented wrong spacing).*
*Note for ar/ur: Beware of "RTL traps". Beware of lexical interference: It's not unsual for words, particles, or characters exclusive to one of these languages to accidentally end up in translations for the other (this can happen both with machine translation and human translation alike). E.g., Arabic-only in Urdu, Urdu-only in Arabic, Persian-only in Urdu or Arabic, Urdi-only or Arabic-only in Persian, etc. We might be able to grep for this if a sufficiently-reliable list can be formulated. Some unclosed hyperlinks were found in the Urdu translation a few days ago, which the owner has since fixed. There may be others which weren't found before; Worth briefly checking before beginning anything else.*
*Note for ru: Although English is meant to be the authoritative source, the owner notes some evidence which suggests a previous human translator might've used German as the authoritative source for some parts of the Russian translation (e.g., German-style capitalisation of some pronouns like "Если Вы хотите" instead of "Если вы хотите"). The owner has attempted to manually correct those capitalisations, but some things might've been missed, and it might also explain some other quirks encountered during subsequent spellchecking and grammar checking rounds.*
*Note for ko: Although English is meant to be the authoritative source, the owner notes some evidence which suggests a previous human translator might've used Japanese as the authoritative source for some parts of the Korean translation (e.g., lingering traces of kana/katakana/hiragana where only hangul is expected to appear). The owner has attempted to manually correct where those traces appear, but some might've been missed, and it might also explain some other quirks encountered during subsequent spellchecking and grammar checking rounds.*

*When correcting any specific, well-defined I.T. terminology (this applies to all languages): Check to ensure the same corrections are applied thoroughout the file (other than where there's a strong grammatical reason to do otherwise), so that the intended meaning throughout the file where the term occurs is clear to readers. If different terms are used in a translation where the authoritative source would use the same term, when possible, attempt to normalise, accepting what would be most correct and natural to a native reader and rejecting what would not be most correct or natural. If anomalies are detected in a file, attempt to resolve them and report the result. Try to avoid awkward and/or unnatural phrasing.*
*If spellchecking for a particular language is done over multiple rounds, aim to do section 5 ("CONFIGURATION OPTIONS") last. The configuration strings are mirrored at `phpMussel/Core`, `phpMussel/FrontEnd`, `phpMussel/Web`, and `phpMussel/Plugin-PHPMailer` under the `l10n` directories at those repositories. The `DocGen` script attached to this repository is capable of automatically syncing the configuration strings at those repositories to the READMEs at the repository here (for syncing purposes, the repository here is the downstream, and the aforementioned four containing `l10n` directories are the upstream). If possible, try to replicate any changes made to configuration strings here at the upstream, so that nothing will be lost when `DocGen` next runs (or if you're unable to, report as such).*

*Progress (line removed when done):*
- readme.ar.md
- readme.de.md
- readme.en.md <- Because it's the authoritative source, when doing this task, English should be done first, before any of the other languages (because changes here could affect what is "correct" everywhere else).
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

## 3. Check UI label references against the l10n data (GATED)

In the translated readmes, instructions that tell users to click a particular button or select a particular option (e.g., "Click Update to save the configuration") quote the label by name. Those quoted labels should match the labels actually shown by the corresponding l10n data (`phpMussel/FrontEnd/l10n/<language>.yml`), but spelling and grammar corrections, tone changes, and original machine translations might have caused mismatches. Once all the spelling and grammar checks (task 2) and tone audits (task 1) are complete, all the translated readmes (and the English one) should be checked for such mismatches, correcting either the readme or the l10n data, whichever is most correct.
