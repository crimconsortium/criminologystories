# Abstracts and keywords

Three tables in `data/` describe what each interview is about. They were written from the transcripts in this repository in December 2026, with AI assistance, for the new OHCP site (in preview at https://criminologystories.crimconsortium.com/). The new site and the other OHCP tools read them from here, so this repository holds the one copy that gets corrected.

They are separate from the Keywords column in `data/ohcp_interviews.csv`, which records the keywords on each page of the official site, word for word.

| File | Rows | Contents |
|---|---|---|
| `data/ohcp_abstracts.csv` | 144, one per transcript page | Slug, Name, Type (interview or panel), Page URL, Interviewer(s), Year, Word Count, Abstract, To Confirm. |
| `data/ohcp_keywords.csv` | 144, one per transcript page | Slug, Name, Page URL, Keywords (separated by semicolons; official names keep their commas). |
| `data/ohcp_keyword_list.csv` | 981, one per keyword | Keyword, Type, Subject code, Subject, Broader keyword, Other wordings, Interviews, Subject agreement (coders), Broader agreement (coders). |

Slug is the last part of the Page URL and the name of the transcript file (`transcripts/<slug>.md`). The 144 pages are the 142 interviewee pages and the two panel pages. Jonathan Simon and Malcolm Feeley share one joint interview and one abstract.

## Abstracts

One paragraph of about 170 words per page (161 to 186), in plain language, describing what the conversation covers.

- Each was drafted from the transcript only, with no web search. A script checked that every name, number and title in it appears in the transcript. A different AI model from the one that drafted it then checked it against the transcript.
- The first versions were longer. The versions here were cut from those, keeping whole sentences where possible, and checked again by a different model; 42 were corrected at that stage.
- Private details (health, money, family, relationships), criticism of named people and allegations were left out.
- **To Confirm** (32 pages) notes two things: a name the transcript spells more than one way, in which case the abstract names the person by role, and a recording that cuts off or is only partly transcribed.
- Review: the project has read some of the abstracts, not all of them.

## Keywords

Each page has a median of 11 keywords (7 to 25): topics, theories, methods, people, institutions, places and named works.

- The starting point was the keywords on each page of the official site. Each was given one standard wording (capital punishment; Edwin H. Sutherland; University at Albany, State University of New York).
- The interview's main topics were then added, chosen by one AI reader and checked by a second on a different model. 506 keywords were added in all, a median of 3 per page.
- 39 keywords from the official pages were removed after two checkers on different models compared them with the transcripts: 19 the transcript does not back, 17 general terms that are only the setting (United States, criminology), and 3 that repeat another keyword on the same line.
- Five duplicate wordings were folded into one each: integrated theory into theoretical integration, statistics into statistical methods, deviant behavior into deviance, criminal punishment into punishment, graduate education into graduate training. The folded wording is kept in the Other wordings column of the keyword list.
- Review: no person has read the keyword lines in full.

## Keyword list

`data/ohcp_keyword_list.csv` is the controlled list behind the keyword lines: one agreed wording per keyword, each placed in a group, with links from narrower keywords to broader ones. Every keyword on a page is on the list, and the Interviews column counts the pages that carry it.

- **Type:** topic, theory, method, career, period, person, institution, organization, place, work or award.
- **Subject:** each concept keyword belongs to one of 22 subject areas (for example Policing; Prisons and corrections; Criminological theory). Each name belongs to one of 6 groups by kind: People; Universities and institutes; Organizations and projects; Places; Books and other works; Awards.
- **Broader keyword:** 308 keywords point to a wider keyword on the same list (police corruption, then police misconduct, then policing).
- **How it was coded:** three AI coders working separately placed each concept keyword in a subject area and proposed broader keywords. They coded 679 keywords (674 remain after the five duplicate wordings were folded). All three agreed on the subject area for 608 of the 679 (90%), and at least two agreed for 677; the last two were decided by hand. A broader keyword was kept only where at least two coders named the same one, plus one set by hand. The two agreement columns record this for each keyword.
- Review: no person has checked the subject areas or the broader keywords.

## Corrections

Report an error the same way as for a transcript (see `CORRECTIONS.md`). Corrections to these three tables are made here, and the new site is rebuilt from them.
