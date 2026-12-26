# GAPS.md

The purpose of this file is to document gaps within the documentation, providing a guide for tasks which need doing, whether that be by outside contributors, by users simply wanting to lend a helping hand, by the maintainer/author themself, by AI assistance or whatever else.

When a task has been completed, its corresponding entry here (if it has one) should be removed. When a new gap or potential task has been identified without being worked upon (e.g., the one which identifies the task doesn't want to, doesn't know how to, or doesn't have time to do the task themselves), a corresponding entry (if one doesn't yet exist) should be added.

## 1. Tone audit

The intended tone of the documentation should be polite (avoid any potentially rude, impolite, or obnoxious phrasing), formal (the audience is public and we don't know who'll be reading the documentation, so relevant formality should be applied wherever applicable), concise (avoid excessive, needless verbosity wherever possible; when simple words/phrasing and complex words/phrasing are equally capable of conveying the exact same intended meaning, the simpler option is generally preferred to maximise intelligibility for all potential readers; more complex words/phrasing can sometimes be useful to provide greater emphasis, clarification, nuance, or contrast to a point being conveyed, and in those cases, using the more complex words/phrasing could sometimes be justified and preferred, but in cases where the added complexity provides zero benefit, the simpler option would be preferred and the more complex option should be avoided; very highly localised idioms which are difficult to translate should likewise be avoided wherever possible in order to assist future translators, e.g., instead of "on-the-fly", writing "simultaneously", "at the same time", or "on demand" depending on context, because "on-the-fly" doesn't really translate well into any language outside English), instructional (people tend to read documentation when they want to understand or learn about something), and I.T.-oriented (given the purpose of the package which the documentation documents, we can assume that most people reading will have at least some experience in I.T. and in running their own websites, so terminology and phrasing geared toward an I.T. audience would be appropriate).

Because the documentation has been written slowly over numerous years, the tastes and writing style of the author might've changed or diverged over that time, or there may be multiple writers involved with differing tastes and styles, so an audit could be worthwhile, against both the authoritative source (the English version) as well as the various other language versions.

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

## 2. Basic spellchecking and grammar checking

The English version of the documentation is the original, authoritative source. The other language versions are translations. Many parts of those translations were machine translated and are anticipated to contain numerous spelling and grammar errors, so checking for and correcting those errors remains an ongoing task. The documentation is lengthy and there are multiple supported languages, so this task would be performed in small, well-targeted stages.

*Note for zh-Hans/zh-Hant: the section 6 offsets text added during task 4 uses 节 for PE "section", while the existing PE sectional signature headings use 部分. Reconcile this terminology when performing this task.*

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

## 3. Check UI label references against the l10n data (GATED)

In the translated readmes, instructions that tell users to click a particular button or select a particular option (e.g., "Click Update to save the configuration") quote the label by name. Those quoted labels should match the labels actually shown by the corresponding l10n data (`phpMussel/FrontEnd/l10n/<language>.yml`), but spelling and grammar corrections, tone changes, and original machine translations might have caused mismatches. Once all the spelling and grammar checks (task 2) and tone audits (task 1) are complete, all the translated readmes (and the English one) should be checked for such mismatches, correcting either the readme or the l10n data, whichever is most correct.

## 4. Sync the new information in `readme.en.md` under "EVERYTHING ELSE" and "REGEX (REGULAR EXPRESSIONS)" to the other READMEs.

Specifically, this:
```
Offsets are counted in bytes of the data that the signature file works with (as per the types listed above, whether that's the file content, the ANSI-normalised file content, or the HTML-normalised file content). The following values are accepted for FROM and TO:

Value | Valid for | Description
---|---|---
`*` | FROM, TO | No restriction.
`N` (a whole number) | FROM | Skip the first N bytes.
`N` (a whole number) | TO | Check only N bytes, starting from wherever FROM puts the start (so TO is a number of bytes to check after FROM, not a position counted from the start of the data).
`A` | FROM | The signature must match at the very start of the data.
`Z` | TO | The signature must match at the very end of the data (`A` and `Z` can be combined).
`SEn` | FROM | Check only the section numbered n (counting from 0) of the file, ignoring TO.
`Sn` | FROM | Start from the beginning of the section numbered n (counting from 0).
`Sn+N` | FROM | Start N bytes after the beginning of the section numbered n.
`SL` | FROM | Start from the beginning of the last section.
`SL+N` | FROM | Start N bytes after the beginning of the last section.

Notes:

- Sections exist only for Portable Executable (PE) files. When the file has no section that the signature refers to, the signature is checked against all of the data.
- When a `+N` value is followed by something other than a number (e.g., `SL+0,4000`, where other scanners would use the second number as a "maximum shift"), only the first number is used, and the rest is ignored (the signature is checked from that start position onwards, without a maximum shift).
- Section values refer to the file as it is on disk, so they're meaningful mainly in signature files which work directly with the file content.
- Anything else that can't be read as a number is treated as zero.
- For signatures which contain regular expressions, `A` and `Z` are applied as start-of-data (`\A`) and end-of-data (`$`) anchors.
```

And this:
```
Because patterns are hexadecimally encoded, long runs of "any byte" are written as pairs of any characters, e.g., `(?:..){11060,}` for "at least 11060 bytes". PCRE (the regular expression engine used by PHP) compiles every repetition of a group separately and limits the compiled size of a pattern, so a pattern which repeats a group thousands of times can fail to compile ("regular expression is too large"). A signature which can't be compiled can never match anything, and PHP won't tell you.

To avoid this, phpMussel automatically rewrites such repeats when loading regular expression signatures for file content, normalised data and HTML-normalised data. Repeats written exactly as `(?:..){N}`, `(?:..){N,}` or `(?:..){N,M}` are rewritten into equivalent forms which compile to a much smaller size (e.g., `(?:..){11060,}` becomes `.{22120}(?:..)*`, and `(?:..){400,500}` becomes `.{800}(?:..){0,100}`), whenever N is 256 or more. Some limits apply:

- Only repeats of exactly `(?:..)` are rewritten, and only when 2N doesn't exceed 65535 (otherwise, the pattern is left as it is, and may still fail to compile).
- Only the required part of a repeat (N) is made smaller. The optional part of a range (M minus N) isn't, so a range which allows several thousand optional bytes can still fail to compile.
- Filename signatures, and any other regular expressions, aren't rewritten.
- When writing new signatures, use `.{2N}` (rather than `(?:..){N}`) to match a run of N bytes, and `(?:..)*` for a run of any length.
- This behaviour has only been tested on PHP 7.3 and above (PHP 7.2 uses an older version of PCRE).
```

Needs to be translated into the other READMEs at the appropriate locations (the same relative locations at the corresponding source in the English README).

*Progress (line removed when done):*
- readme.ar.md
- readme.de.md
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

## 5. Sync the new FAQ entries `PDF_OLE_SCANNING` and `ARCHIVE_SAFEGUARDS` to the other READMEs.

Need to translate those FAQ entries into the other READMEs at the appropriate locations (the same relative locations at the corresponding source in the English README; both the entries in the FAQ list and the FAQ entries themselves).

*Progress (line removed when done):*
- readme.ar.md
- readme.de.md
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

## 6. Sync section 3.5's new sub-section "Partial scans" to the other READMEs.

Need to translate that sub-section into the other READMEs at the appropriate locations (the same relative location at the corresponding source in the English README).

*Progress (line removed when done):*
- readme.ar.md
- readme.de.md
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

## 7. Sync translations of the revised directive descriptions

The English descriptions of the `max_decompressed_entry_size` and `max_decompressed_total_size` directives (`phpMussel/FrontEnd/l10n/en.yml` and `readme.en.md`) were revised to cover all the archive and compressed formats that these limits now apply to, and to note that the limits are reduced automatically when PHP has little memory available. The translations (in the FrontEnd l10n files and in the other readmes) still contain the earlier wording, and should be updated to match.
