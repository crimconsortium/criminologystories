# One master, every copy in step

This repository is the master for the Oral History of Criminology Project's transcripts, abstracts and keywords. Change them here and nowhere else. Every site and tool is rebuilt from the same version of this repository.

| To change | Edit |
|---|---|
| A transcript | `transcripts/<slug>.md` |
| An abstract | `data/ohcp_abstracts.csv` |
| An interview's keywords | `data/ohcp_keywords.csv` |
| A keyword's wording, subject or broader keyword | `data/ohcp_keyword_list.csv` (and every line of `data/ohcp_keywords.csv` that uses it) |

Do not edit these by hand; they are made from the files above: `transcripts/pdf/`, `site-archive/manifest.csv`, the word counts at the top of a transcript, the Interviews column of the keyword list, and the correction log.

## What happens after a change

The workflow [Keep every copy in step](.github/workflows/sync.yml) runs on every change and once a day.

1. It checks that the files agree: every transcript has one abstract and one keyword line, and every keyword is on the keyword list with a subject. If not, nothing is published.
2. It updates the PDF, word count and correction log of each edited transcript.
3. It rebuilds each site and tool from that version and checks the result before publishing.

If any step stops, an issue titled "A change has not reached every copy" opens here and says which. It closes by itself when the next run succeeds. The other copies still go ahead, except when the first two steps fail.

A transcript that lost more than 15% of its spoken words, or more than 25 edited at once, waits for a person. To let it through, open Actions, "Keep every copy in step", Run workflow, and type the page name (or `all`) in the accept box.

GitHub switches off scheduled jobs after 60 days without activity in a public repository. If nothing has changed here for 40 days, the workflow adds an empty commit, which changes no file, to keep the daily check on.

## What does not happen by itself

- Numbered releases, the tables in `data/ohcp_interviews.csv` and `data/ohcp_videos.csv`, and the workbook.
- New interviews. Add the transcript, its rows in the tables, an abstract and keywords together.
