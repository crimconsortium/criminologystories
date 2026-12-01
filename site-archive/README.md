# Site archive

This folder is a copy of every page on [criminologystories.com](https://www.criminologystories.com/), taken on the date in `manifest.csv`. It is refreshed with each release.

- `html/`: the body of each page exactly as the site served it. PubPub's scripts, styles and embedded site data are left out, so these files are a record of the content, not a working copy of the website.
- `pages/`: readable Markdown copies of the pages that are not interviews: home (with the scholar list), About, Publications, the two publication pages and the University of Missouri-St. Louis page. The interview pages are in [`../transcripts/`](../transcripts/).
- `images/portraits/`: the portrait for each scholar page. `images/site/` holds the site logos.
- `manifest.csv`: every archived file, with its source URL, archive date and SHA-256 checksum.

Not included: the Legal page (PubPub's own terms of service, not OHCP content), the "...2" alias addresses and the old addresses that now show "Not Found" (both are listed in `data/ohcp_excluded_and_aliases.csv`), and the video files themselves, which are linked.

Licensed CC BY-NC-SA 4.0. Page text © Oral History of Criminology Project.
