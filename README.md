# The Holy Bible: King James Version (KJV)

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, searchable Markdown edition of the **King James Version (KJV)**—also known as the Authorized Version—the landmark Early Modern English Bible translation originally published in 1611 and standardized by Benjamin Blayney at Oxford University Press in 1769. Renowned for its poetic prose and 400-year legacy, this repository provides the complete 66-book Protestant canon (`1,189` chapters, `31,102` verses) together with the original 1611 Epistle Dedicatory and *The Translators to the Reader* preface ([`preface.md`](./preface.md)), organized verse-by-verse in UTF-8 Markdown with Hugo-compatible YAML front matter for reading, study, software integration, and digital publishing.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Church of England Translators (rev. Benjamin Blayney, 1769) |
| **Composition Date** | 1611 (1769 Oxford Standard Edition) |
| **Original Language** | Early Modern English (translated from Hebrew, Aramaic, and Greek) |
| **Edition / Translator** | 1769 Oxford Standard Edition (66-book Protestant canon; Markdown digital edition) |
| **Repository Type** | Primary Text |

## File Structure

The 66 books of the Protestant canon are organized as lowercase hyphenated directories at the repository root (`1,257` Markdown content files excluding `README.md`: `67` `_index.md` files—root plus 66 books—[`preface.md`](./preface.md), and `1,189` chapter files comprising `1,039` `chapter-<N>.md` files and `150` `psalms/psalm-<N>.md` files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── preface.md                   # 1611 Epistle Dedicatory & The Translators to the Reader
├── genesis/                     # Old Testament (39 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-50.md)
├── ...
├── psalms/                      # 150 Psalms named psalm-<N>.md
│   ├── _index.md
│   ├── psalm-1.md
│   └── ... (psalm-150.md)
├── ...
├── matthew/                     # New Testament (27 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-28.md)
├── ...
└── revelation/
    ├── _index.md
    ├── chapter-1.md
    └── ... (chapter-22.md)
```

## Original Sources

* **Primary Source Edition:** *The Holy Bible, Conteyning the Old Testament, and the New* (1st ed., London: Robert Barker, 1611), following the standardized Oxford revision by Benjamin Blayney (Oxford: Oxford University Press, 1769; 66-book Protestant canon, excluding the Apocrypha; CCEL LCCN `BS185`). Root [`preface.md`](./preface.md) reproduces the 1611 Epistle Dedicatory and *The Translators to the Reader* from *The Holy Bible, an Exact Reprint Page for Page of the Authorized Version Published in the Year 1611* (Oxford, 1833).
* **Digital Facsimile / Upstream Corpus:**
  * [eBible.org — King James (Authorized) Version (`eng-kjv2006`)](https://ebible.org/details.php?id=eng-kjv2006) (combined USFM, VPL/SQL, and plain-text distributions).
  * [Christian Classics Ethereal Library (CCEL) — KJV](https://www.ccel.org/ccel/b/bible/kjv/cache/kjv.txt) (bibliographic reference).

## Editorial & Transcription Methodology

* **Digitization Method:** Compiled into structured UTF-8 Markdown from the eBible.org `eng-kjv2006` USFM, VPL/SQL, and plain-text distributions of the standardized 1769 protocanonical KJV text (with Strong's numbers removed).
* **Spelling & Punctuation:** Preserves the traditional British/Early Modern English orthography of the 1769 Oxford standard (e.g., *honour*, *favour*, *shew*, *saviour*, *labour*, *armour*, *colour*, *judgment*, *for ever*) and renders the divine name primarily as `LORD` (`6,562` occurrences; `Jehovah` appears `3` times). Root [`preface.md`](./preface.md) uses modernized spelling as noted in its header.
* **Pagination & Line Numbers:** Original print page numbers are not retained; Scripture is indexed by book directory, chapter file (`chapter-<N>.md` / `psalm-<N>.md`), and verse number.
* **Omissions & Alterations:** Contains the 66-book Protestant canon only (omitting the Apocrypha). Strong's numbers are stripped from the upstream `eng-kjv2006` text. In [`preface.md`](./preface.md), italics are removed, marginal subject headings are moved inline, marginal Scripture references are placed in `[...]`, and marginal references to the Church Fathers are omitted.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `toc` on `preface.md` and `meta`, `year`, `cascade`, `group`, and `listStyle` on `_index.md` files).
* **Reference System:**
  * Each chapter file opens with a level-1 heading (`# <Book> <Chapter>`, e.g., `# Psalm 23`, `# John 1`).
  * Verses are placed one per paragraph and prefixed with **bold Unicode superscript verse numbers** (`**¹**`, `**²**`, ..., `**³¹**`), e.g. from `psalms/psalm-23.md`:

    ```markdown
    # Psalm 23

    **¹** The LORD *is* my shepherd; I shall not want.

    **²** He maketh me to lie down in green pastures: he leadeth me beside the still waters.
    ```

* **Annotations & Apparatus:**
  * `*...*` italics mark translator-supplied words throughout `1,188` chapters (e.g., `*is*`, `*art*`).
  * `¶` traditional pilcrow paragraph marks appear `2,970` times across the chapter files.
  * `[...]` square brackets appear once in the canon (`1-john/chapter-2.md` v. 23: `*[but]*`) and in [`preface.md`](./preface.md) for marginal Scripture references.
  * No Markdown footnotes (`[^1]`), blockquotes (`>`), raw HTML tags, HTML entities, or hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). The Holy Bible: King James Version (Digital Edition). GitHub.
https://github.com/lyteword/kjv
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The King James Version (1611; 1769 Oxford Standard Edition) is in the **Public Domain** in the United States and worldwide (note: in the United Kingdom, Crown copyright letters patent apply to certain printed editions outside general digital reproduction).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
