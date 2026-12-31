# Transcript corrections

The files in `transcripts/` are the master copy of the interview transcripts. Corrections are made here first. The [project website](https://www.criminologystories.com/), [OHCP Explorer](https://explorer.criminologystories.com/) and the other tools are rebuilt from these files by themselves.

The transcripts were first copied from the earlier version of the project website, and until 2026-12-29 corrections were made there. The website was replaced on 2026-12-30 and is now rebuilt from these files.

## Report an error

- **On GitHub:** open an issue with the [transcript correction form](https://github.com/crimconsortium/criminologystories/issues/new?template=transcript-correction.yml). Give the interviewee, quote the passage, and say what it should read.
- **By email:** write to consortium@crimrxiv.com.

## What happens next

1. The OHCP checks the correction against the recording and changes the file in `transcripts/`.
2. Within the hour, the PDF copy, the word count at the top of the file and every site and tool are rebuilt from it. A change that looks like a fault, such as a transcript that is suddenly much shorter, waits for a person. Old and new text can be compared line by line in the repository history, because each speaker turn sits on its own line.
3. The change is logged below and named in the next release's notes. Numbered releases are still made by hand, and a cited version never changes.

## Correction log

| Date | Interviewee | File | What changed | Reported by |
|---|---|---|---|---|
| 2026-12-01 | Freda Adler | [transcripts/fredaadler.md](transcripts/fredaadler.md) | Fixed a find-and-replace error that had turned "ten" into "10" (e.g. "sen10ce", "10ded", "writ10"), and one follow-up typo ("sentecing"). Fixed on the site before the first release. | Data Manager check |
| 2026-12-27 | Cassia Spohn | [transcripts/cassia-spohn.md](transcripts/cassia-spohn.md) | "Erin" became "Eryn". | Official site, brought in automatically |
| 2026-12-27 | Donal MacNamara | [transcripts/donalmacnamara.md](transcripts/donalmacnamara.md) | "departments)." became "departments)"; "McNamara," became "MacNamara,"; "McNamara:" became "MacNamara:". | Official site, brought in automatically |
| 2026-12-27 | Frank E. Hagan | [transcripts/frankehagan.md](transcripts/frankehagan.md) | The page's note or formatting only; no words of the interview changed. | Official site, brought in automatically |
| 2026-12-31 | Leon Radzinowicz | [transcripts/leonradzinowicz.md](transcripts/leonradzinowicz.md) | "(1985)](<https://assets.pubpub.org/dw6z5wde/Radzinowicz_1985(MastersInCriminology)-51764966905330.mp4>)" became "(1985)](<https://www.criminologystories.com/media/leonradzinowicz-1985.mp4>)". | Edited in this repository |
