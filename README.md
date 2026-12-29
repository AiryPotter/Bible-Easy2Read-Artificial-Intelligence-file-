# Open Bible Texts

Bible translations that are free to share, collected in one place and one simple format: **one verse per line, with the reference on every line.**

The aim is to make it easy for anyone to read, search and compare translations, by hand, with a script or with an AI tool. This repository is part of a wider project to research and better understand religion.

> **Status:** first release, with four translations in the [`data`](data) folder.

## Purpose

This collection is for **research, study and comparison**. It is not a new translation or a new edition of the Bible.

Scribes, scholars and translators have spent thousands of years copying, preserving and translating these texts with great care. This project aims to treat their work the same way:

- **The wording is not changed.** Each text is kept as its source published it. Only the file layout changes.
- **Translations are never blended.** Each one stays in its own file, under its own name.
- **Every text is traceable.** Its source, license and download date are recorded.
- **Differences are shown, not corrected.** Translations and ancient manuscripts sometimes differ. Those differences are part of what this project helps people study.

**Please do not use these files to assemble a new or altered edition of the Bible.** This is a request made out of respect for the texts. It is not a license condition, because public-domain works are legally free for any use.

## What is included

| File | Translation | Contents | Verse lines | License | Source |
|---|---|---|---:|---|---|
| [`KJV.csv`](data/KJV.csv) | King James Version (KJV) | Old and New Testament | 31,102 | Public domain* | [eBible.org](https://ebible.org/Scriptures/eng-kjv2006_vpl.zip) |
| [`BSB.csv`](data/BSB.csv) | Berean Standard Bible (BSB) | Old and New Testament | 31,102 | Public domain | [bereanbible.com](https://bereanbible.com/bsb.txt) |
| [`WEB.csv`](data/WEB.csv) | World English Bible (WEB) | Old and New Testament | 31,103 | Public domain | [eBible.org](https://ebible.org/Scriptures/engwebp_vpl.zip) |
| [`JPS1917.csv`](data/JPS1917.csv) | JPS 1917 | Hebrew Bible (Tanakh) | 23,145 | Public domain | [eBible.org](https://ebible.org/Scriptures/engjps_vpl.zip) |

Verse counts are the number of verse lines in each source file, checked December 2026.

- **Why the JPS 1917 has fewer verses:** it is a Jewish translation of the Hebrew Bible, so it has no New Testament. Nothing is missing.
- **Why the WEB has one more:** its source numbers the end of Romans differently and keeps a blank line at Romans 16:25.
- **Some verses are blank on purpose.** The sources leave the text empty for 16 New Testament verses in the BSB and 5 lines in the WEB. Most are verses that are missing from some ancient manuscripts, so translations treat them differently. The blank lines are kept:
  - **BSB:** Matthew 17:21, 18:11, 23:14; Mark 7:16, 9:44, 9:46, 11:26, 15:28; Luke 17:36, 23:17; John 5:4; Acts 8:37, 15:34, 24:7, 28:29; Romans 16:24
  - **WEB:** Luke 17:36; Acts 8:37, 15:34, 24:7; Romans 16:25

\* Printing the KJV in the United Kingdom may be restricted by Crown rights.

The long-term goal is to include every translation that may legally be shared.

## What cannot be included

The **NIV**, **ESV** and most other modern translations are under copyright. Their full text cannot be posted here, even for free research use. **Please do not upload them.**

They can still be read and compared through official channels:

| Translation | Copyright holder | Where to find the terms |
|---|---|---|
| New International Version (NIV) | Biblica | [Biblica permissions](https://www.biblica.com/permissions/) |
| English Standard Version (ESV) | Crossway | [Crossway permissions](https://www.crossway.org/support/esv-bible-permissions/) and the [ESV API](https://api.esv.org/) |

Both publishers allow limited quotation, up to 500 verses, with conditions. Read their current terms before quoting.

## Why one verse per line

Each translation is stored as a **CSV** file: a plain-text table that opens in any spreadsheet, text editor or programming language.

```csv
translation,book,chapter,verse,hebrew_ref,text
KJV,Deuteronomy,6,4,,"Hear, O Israel: The LORD our God [is] one LORD:"
BSB,Deuteronomy,6,4,,"Hear, O Israel: The LORD our God, the LORD is One."
WEB,Deuteronomy,6,4,,"Hear, Israel: The LORD is our God. The LORD is one."
JPS1917,Deuteronomy,6,4,,"HEAR, O ISRAEL: THE LORD OUR GOD, THE LORD IS ONE."
```

These rows are shown together to illustrate comparison. In the repository, each translation has its own file.

This layout matters because:

- **Every search result is complete.** A match shows the whole verse and where it comes from.
- **Translations are easy to compare.** The same book, chapter and verse can be looked up in each file.
- **AI tools make fewer mistakes.** A whole Bible is too long for many AI tools to read at once. With this layout they can pull the exact verses needed and quote them, instead of relying on memory.
- **Errors are easy to find.** A missing or changed verse shows up as a single line.
- **It will last.** Plain text does not depend on any one program.

PDF, Word and e-book files are good for reading, but they are harder to search and compare reliably.

### Verse numbers can differ

Hebrew and English Bibles number some verses differently. The verse numbered Deuteronomy 23:15 in the KJV is 23:16 in Hebrew Bibles. In `JPS1917.csv`, the `hebrew_ref` column gives the Hebrew number wherever the source supplies one. If it is empty, use the ordinary chapter and verse.

In 66 JPS 1917 lines, a Hebrew verse begins partway through. The source marks that point in the text, for example `(3-2)` in Psalm 3:1, and the marker is kept.

### Marks kept from the sources

- `¶` in the KJV marks the start of a paragraph.
- `[square brackets]` in the KJV mark words the translators added.

### What was changed in conversion

Only the layout. Book names were made the same in every file, and Hebrew verse numbers at the start of JPS 1917 verses were moved into `hebrew_ref`. Each file contains one translation, in the columns shown above.

## Using these files with AI

1. Give the AI the data file, or the verses you need, instead of asking it to quote from memory.
2. Ask it to give the translation and reference for every quotation.
3. Check important quotations against the file or a printed Bible.

AI can help find and compare passages. It does not replace careful study, qualified scholars or the guidance of a faith community.

## Accuracy

Every file should match its source, but mistakes can happen in any digital copy. If you find one, please open an issue with the translation, the reference, and a link or photo of the correct reading.

## Disclaimer: Project Gutenberg's King James Version

Project Gutenberg also publishes a free copy of the King James Version: **[The Bible, King James Version, Complete (eBook #30)](https://www.gutenberg.org/ebooks/30)**.

**That copy is not included in this repository, and it is not the source of [`KJV.csv`](data/KJV.csv).** It is linked for reference and comparison only. The two copies do not match exactly, so please do not treat them as interchangeable.

All 31,102 verses were compared by script in December 2026:

| Result | Verses |
|---|---:|
| Same text (ignoring paragraph marks, brackets, and apostrophe and æ style) | 29,737 |
| Only spacing, hyphens, punctuation or capitals differ | 1,106 |
| Psalm title is in `KJV.csv` but not in the Gutenberg copy | 116 |
| Other word or spelling differences | 143 |

- Most of the 143 differences are small, such as "cloke" and "cloak". A few change a word: in 2 Chronicles 19:10, `KJV.csv` has "their cities" and the Gutenberg copy has "your cities".
- These differences have not been checked against a printed King James Bible. A difference does not show which copy is correct.
- The Gutenberg copy does not mark the words the translators added, which `KJV.csv` shows in `[square brackets]`.

Project Gutenberg lists its copy as public domain in the USA. If you live elsewhere, check the law in your country. Copies that keep the Project Gutenberg name are also covered by the [Project Gutenberg License](https://www.gutenberg.org/policy/license.html). This repository is not affiliated with or endorsed by Project Gutenberg.

## Contributing

A new translation can be added if it:

1. is in the public domain, or has a license that allows it to be shared here;
2. comes from a source that can be named and linked;
3. is complete and unaltered; and
4. has one verse per line, in the columns shown above.

Corrections must bring a file closer to its source. Changes that "improve" or modernize the wording will not be accepted.

## Acknowledgements

**Text sources.** The files in this repository were made from texts published by:

- [eBible.org](https://ebible.org/): KJV, World English Bible and JPS 1917.
- [Berean Bible](https://berean.bible/): Berean Standard Bible.

**Projects that came before this one.** These two repositories already share Bible texts with one verse per line, and we gratefully credit their work:

- [AionianBible_DataFileStandard](https://github.com/Nainoia-Inc/AionianBible_DataFileStandard) by Nainoia Inc: a large collection of translations with the reference on every line. Aionian's edition is licensed CC BY 4.0, so credit is required if you reuse it.
- [ebible](https://github.com/BibleNLP/ebible) by BibleNLP: verse text in many languages, prepared for language research. Licenses vary by translation.

No files were copied from these two projects, and listing them does not mean that they took part in or endorse this one.

## Related project

- [613 Mitzvot Master Index](https://github.com/AiryPotter/613-mitzvot-master-index): this project's companion guide to the 613 commandments of the Torah.

## License

Each translation keeps its own license, listed in the table above. Check it before you reuse a text.
