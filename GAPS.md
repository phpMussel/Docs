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

## 4. Check UI label references against the l10n data

In the translated readmes, instructions that tell users to click a particular button or select a particular option (e.g., "Click Update to save the configuration") quote the label by name. Those quoted labels should match the labels actually shown by the corresponding l10n data (`phpMussel/FrontEnd/l10n/<language>.yml`), but spelling and grammar corrections, tone changes, and original machine translations might have caused mismatches. Once all the spelling and grammar checks (section 2) and tone audits (section 1) are complete, all the translated readmes (and the English one) should be checked for such mismatches, correcting either the readme or the l10n data, whichever is most correct.

## 5. Look for new `GAPS.md` tasks.

Comparing what's actually mentioned in the authoritative source (`readme.en.md`) against what's revealed by recent conversation contexts, recent changes and commits (at `phpMussel/Core`), changelogs, etc may reveal potential `GAPS.md` tasks which aren't yet listed in this file, and comparing what's actually mentioned against an analysis of the codebase may likewise reveal such potential tasks, or at least may reveal unanswered questions worth discussing which may in turn reveal such potential tasks. This would be worth doing.

## 6. Update the lists of supported formats

The "Supported:" lists in the `check_archives`, `chameleon_to_archive` and `chameleon_to_doc` directive descriptions (whose source text is in `phpMussel/FrontEnd/l10n/<language>.yml`, from which the readmes are generated) have fallen behind what `phpMussel/Core` actually supports.

- Archive and compressed formats which the Core handlers can read but which aren't listed: TAR, ISO 9660 (including Joliet, Rock Ridge and zisofs), PHAR, Z (LZW) and LZMA (legacy `.lzma`).
- Office formats handled by the chameleon attack detection (`CHAMELEON_OFFICE_OLE`, `CHAMELEON_OFFICE_OOXML` and `CHAMELEON_OFFICE_ODF` in `Scanner.php`) but which aren't listed for `chameleon_to_doc`: macro-enabled and template variants (e.g., DOCM, DOTM, XLSM, XLSB, XLTX, PPTM, POTX, PPSX, SLDX) and the other OpenDocument types (ODG, ODF, OTT, OTS, OTP, OTG), among others.
- The reverse should also be checked: whether every format listed is actually supported (e.g., LZF and LZIP are listed for `chameleon_to_archive`, whereas the `CHAMELEON_ARCHIVES` table in `Scanner.php` contains no LZF entry).

Because the English strings are the source for every translation, the English string should be corrected first, and the other languages then updated to match.

## 7. Update the `max_decompressed_entry_size` and `max_decompressed_total_size` descriptions

The descriptions of these directives only mention GZ, BZ and LZF (and, for the entry size, PDF documents and OLE compound files). In `phpMussel/Core`, both limits are now applied across many more handlers (e.g., 7z, XZ, Zstandard, CAB, ISO and LHA). The wording should be revised so that it correctly describes where the limits apply, preferably without a hard-coded list that would become outdated again.

## 8. Document the signature offset syntax

Section 6 of the readme ("Signature format") describes `FROM` and `TO` only as "positions in the source data". `Scanner::dataConfineByOffsets()` in `phpMussel/Core` accepts several forms, including plain numeric offsets, `*` (no limit), `A` and `Z` (anchors), `SE<n>`, `SL`, `S<n>` and the `+offset` forms (e.g., `SL+100`, `S1+50`). None of these are documented. Should document: the accepted forms, what each means (relative to what), the units (bytes), how they interact with plain and regex signatures, and that anything after a comma in a `+offset` form (e.g., the "maximum shift" in `SL+0,4000`, as used by some ClamAV signatures) is ignored. The behaviour should be verified against the code and tests before writing.

## 9. Document the limits of regular expression signatures

The "REGEX (REGULAR EXPRESSIONS)" part of section 6 says that any regex understood by PHP should work in signatures. It doesn't mention:

- The size limit that PCRE places on compiled patterns, which large counted repeats such as `(?:..){11060,}` can exceed (a pattern that fails to compile never matches).
- The safeguard in `phpMussel/Core` which rewrites such repeats into an equivalent, smaller form, and the cases where it can't (e.g., repeat counts above 32767, or repeated groups other than `(?:..)`).
- Differences between PCRE versions (PHP 7.2 uses the older PCRE; PHP 7.3 and above use PCRE2), if they're considered worth documenting (the Core tests for large patterns fail on 7.2, cause not yet established).

## 10. Document the archive handler safeguards

The readme doesn't explain the protections that the archive and compressed file handling provides against hostile input, beyond the individual configuration directives. Candidates for a short subsection: quine detection (an archive containing a copy of itself), the recursion depth limit, decompression limits and how they interact with available memory (`memoryHeadroom()`), and which handlers are implemented natively rather than via PHP extensions.

## 11. Document partial scan results

`phpMussel/Core` now tracks content that couldn't be fully scanned (e.g., limit cut-offs, and encrypted content marked as partial) in `ScanResultsPartial`, and provides a message hook for it. The plugin and hook documentation in the readme doesn't mention it. To check against the code: the hook name and parameters, when results are marked partial, and how this appears in the scan results given to users.

## 12. Check how encrypted content is described

`block_encrypted_archives` is applied in several places in `Scanner.php`, and the detection of encrypted legacy Office documents (OLE) was added recently. The directive's description only mentions archives. To check against the code which kinds of encrypted content the directive covers (archives, OLE compound files, PDF), and revise the description if needed.

## 13. Refresh the anti-virus compatibility notice

Section 7 of the readme ("Known compatibility problems") says the most recent check was on 2022.05.12, while also saying that checks happen "every few months". Either perform a new check and update the date, or reword the notice so that it doesn't imply regular checks that aren't happening.

## 14. Check what's documented about PDF and OLE scanning

The PDF handler was rewritten (including exposing object streams and embedded files), and the OLE handler exposes embedded objects. To check: whether the readme adequately describes what is scanned inside PDF documents and OLE compound files, and what happens when limits are reached.
