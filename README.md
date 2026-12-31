# Oral History of Criminology Project: Interview Dataset

A structured, versioned dataset of interviews with 142 criminologists, plus two panel discussions, published on the Oral History of Criminology Project (OHCP) website, [criminologystories.com](https://www.criminologystories.com/). In the main table, each row is one interviewee (one page on the site), with the page, video link(s), length, interviewer(s), recording year(s), keywords and transcript word count. The few pages that hold more than one recording keep them all in that one row; the Videos file lists every recording on its own line.

- **Source:** first collected from https://www.criminologystories.com/ (the OHCP website, then hosted on PubPub), plus each video's YouTube watch page for length, channel and upload date.
- **Data as of:** 2026-11-29 for the tables in `data/`. The files in `transcripts/` are the master copy and are corrected here (see `CORRECTIONS.md`). The word counts in the tables matched the transcripts on 2026-12-29; between releases they can trail a corrected transcript.
- **Coverage:** interviews with 142 criminologists (rows, one per page), 144 recordings, 143 unique videos totalling 146:20:05 (about 146.3 hours), 1,239,960 transcript words (the joint interview with Jonathan Simon and Malcolm Feeley counts in both of their rows), recorded 1995-2026.
- **Abstracts and keywords:** added 2026-12-28, written from the transcripts with AI assistance and not yet fully reviewed by a person (see `ABSTRACTS_AND_KEYWORDS.md`). First included in release v2026-12-29.
- **Maintained by:** the CrimRxiv Consortium. Contact: consortium@crimrxiv.com
- **Transcripts and site archive:** every interview transcript is in `transcripts/` (one Markdown file per page, with a PDF copy in `transcripts/pdf/`), and an archived copy of every page on the site is in `site-archive/`. Video files are not copied; the videos are linked.

## Download everything

- **Easiest:** [download the whole repository as a zip](https://github.com/crimconsortium/criminologystories/archive/refs/heads/main.zip) (about 50 MB). Or click the green **Code** button above, then **Download ZIP**.
- **A fixed version to cite:** open the [latest release](https://github.com/crimconsortium/criminologystories/releases/latest) and click **Source code (zip)**.
- **With Git:** `git clone https://github.com/crimconsortium/criminologystories.git`, then `git pull` inside the folder to get updates.

## Files

| File | Contents |
|---|---|
| `data/ohcp_interviews.csv` | Main table, one row per interviewee page (UTF-8). |
| `data/ohcp_other_recordings.csv` | Panels and bonus videos that are not OHCP interviews per se, one row per recording, kept for reference. |
| `data/ohcp_videos.csv` | One row per recording with video ID, length in seconds, length source, channel, upload date, raw caption, caption year, recording year, year evidence, spoken and raw word counts, words per minute. |
| `data/ohcp_excluded_and_aliases.csv` | Every site URL that is not a row, with the reason or the canonical page it points to. |
| `data/ohcp_abstracts.csv` | A one-paragraph abstract of each transcript page (144 rows). See `ABSTRACTS_AND_KEYWORDS.md`. |
| `data/ohcp_keywords.csv` | Standardized keywords for each transcript page (144 rows), as shown on the new site. These differ from the Keywords column of the main table, which copies the official site. |
| `data/ohcp_keyword_list.csv` | Every keyword used in `ohcp_keywords.csv` (981 rows) with its type, subject area, broader keyword and the number of pages that carry it. |
| `data/changelog.csv` | Rows added, changed, unchanged or possibly removed since the previous release. |
| `data/ohcp_dataset.xlsx` | The main table, the videos, the other recordings, the excluded pages and the changelog as tabs, with the abstracts, keywords and keyword list (Interviews, Videos, Abstracts, Keywords, Keyword_List, Other_Recordings, Excluded_and_Aliases, QA_Report, Changelog). |
| `UPDATING.md` | How a change made here reaches the website and every tool. |
| `transcripts/<slug>.md` | The full page text of each interview (and the two panel pages) as readable Markdown: a header block with the name, page and video links, caption, interviewer(s), year, length and word count, then the keywords and the transcript, one paragraph per speaker turn. |
| `transcripts/pdf/<slug>.pdf` | A PDF copy of each transcript, for reading, printing and citing. The PDFs are generated from the Markdown files, which stay the version that gets corrected; every update rebuilds them. |
| `site-archive/html/` | The body of every page on criminologystories.com exactly as served on the archive date (site scripts, styles and embedded site data removed). |
| `site-archive/pages/` | Readable copies of the other pages: home (with the scholar list), About, Publications, the two publication pages and the University of Missouri-St. Louis page. |
| `site-archive/images/` | Scholar portraits and the site logos. |
| `site-archive/manifest.csv` | Every archived file with its source URL, archive date and SHA-256 checksum. |
| `ABSTRACTS_AND_KEYWORDS.md` | How the abstracts, keywords and keyword list were made, and what has and has not been reviewed. |
| `CORRECTIONS.md` | How transcript corrections are made, and the log of corrections. |
| `state/manifest.json` | Per page: slug, PubPub page id, updatedAt, content fingerprint, first seen, last checked. Used to detect changes on refresh. |

## Columns (`ohcp_interviews.csv`)

| # | Column | Definition |
|---|---|---|
| 1 | Name | The interviewee's name as written in the page title on the site, unchanged except that invisible characters (U+FEFF, non-breaking spaces, trailing spaces) are removed. Suspected typos are kept and flagged. |
| 2 | Recordings | Number of recorded interviews on the page (usually 1). Bonus videos are not counted (see below). |
| 3 | Page URL | Canonical page URL on criminologystories.com. |
| 4 | YouTube URL | `https://www.youtube.com/watch?v=ID` for the embedded video. The one self-hosted video has no YouTube URL (see the Videos file). |
| 5 | Video Length (H:MM:SS) | Total length of the page's recordings. Each length comes from the YouTube watch page's own metadata (`lengthSeconds`). Never estimated. |
| 6 | Interviewer(s) | Parsed from the caption under the video; several names in one recording are joined with "; ". |
| 7 | Year | The recording year (see rule below). |
| 8 | Keywords | The page's keywords paragraph on the official site, label removed, otherwise verbatim. Standardized keywords are in `data/ohcp_keywords.csv`. |
| 9 | Transcript Word Count | Spoken words only (see rule below), totalled across the page's recordings. Blank when the page has no transcript. |
| 10 | QA Status | OK (passes every check), REVIEW (one or more flags), or UNREACHABLE. |
| 11 | QA Notes | Flag codes separated by "; ". Definitions are in the QA_Report tab. |

**Pages with more than one recording** (Recordings above 1): YouTube URL, Interviewer(s), Year and Keywords list one value per recording, in the order they appear on the page, separated by " | "; "none" marks a recording without that value. Video Length and Transcript Word Count are totals. The Videos file has each recording separately, with the ID slug#number.

**Panels and bonus content are kept separate.** The Franco Ferracuti memorial panel, the Travis Hirschi student panel and the bonus videos on interview pages are not OHCP interviews per se, so they are not in the main table; they are listed in `data/ohcp_other_recordings.csv` (and the Other_Recordings sheet) for reference.

Missing values are left blank, never 0 or guessed. Rows are sorted by name (case-insensitive), then URL. Text cells that begin with `=`, `+`, `-` or `@` are prefixed with an apostrophe to prevent spreadsheet formula injection.

## Year rule

Year is when the interview was recorded. If the transcript's opening lines (or the YouTube description) state a recording date, for example "Today is July 20, 2022" or "at the 2019 ACJS meetings", that year is used; otherwise the year in the caption is used. The YouTube upload date is never used. Every row where the caption year and the stated recording year differ is flagged YEAR_MISMATCH. One row (Roland Chilton) uses a documented override because its stated date is internally inconsistent; the reason is recorded in the QA report.

## Word-count rule

Counting starts after the line "Note: This transcript has been professionally proofread..." (or at the first speaker turn if that note is missing). Only spoken words are counted: speaker labels at the start of turns, anything in [square brackets] (timestamps, [laughter], [inaudible]), section dividers such as "PART 2", "INTERVIEW WITH ..." and "Bonus Material", and editorial notes are removed. A word is a run of letters or digits, joined across internal apostrophes and hyphens (`don't` = 1, `life-course` = 1, `1997` = 1). Pages with several recordings are counted section by section. A raw count of all transcript text is kept in the Videos file for checking.

## How to cite

> CrimRxiv Consortium. (2026). *Oral History of Criminology Project: Interview Dataset* (Version v2026-12-30) [Data set]. https://github.com/crimconsortium/criminologystories

Please also credit the Oral History of Criminology Project (https://www.criminologystories.com/) as the source of the interviews.

## Browse

A view-only Google Sheet of the main table, for browsing: https://docs.google.com/spreadsheets/d/16GonuOX424ampQpwhTo7LO0kn2mITZDQ5JjFiJfkVYA

## License

Everything in this repository (the tables, the transcripts, the archived pages and images, and the documentation) is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0); see `LICENSE` or https://creativecommons.org/licenses/by-nc-sa/4.0/. You may share and adapt it for non-commercial purposes, with credit, if you share your adaptations under the same license. The transcripts and page text are © the Oral History of Criminology Project, which publishes them here under this license. The videos are not copied into this repository; they stay with their YouTube channels (mainly the American Society of Criminology and Criminologists without Borders) and, for one recording, the site itself.

## Contact

Corrections and questions: consortium@crimrxiv.com
