THE MATERIALIST - Edition 1.0
Standalone website folder
==========================

WHAT THIS IS
This folder is THE MATERIALIST (Edition 1.0) as a complete, self contained
static website: the same page that runs in the Muse Space, extracted exactly
as built. It contains the front page, all 50 articles with the Original /
Plain Language toggle on each one, the Sources view, the Research Desk, and
the Edition Archive (added 2026-12-09, seeded with Edition 1.0). Sources and
Research Desk are also permanent buttons at the top of every view. It also
contains the Protocol 2.0 Test Supplement (added 2026-12-09): 20 further
stories in two new sections, Culture and Technology & AI, 10 in each, each
with the same Original / Plain Language toggle.

STRUCTURE
  index.html    The entire site in one page (all views are inside it).
  assets/       Every image the page uses (75 files). The page already
                references them with relative paths (assets/...), so the
                folder works unchanged wherever it is put.
  README.txt    This file.

HOW TO VIEW IT
Open index.html in any web browser. No server, no build step, no install.
It works from a local disk, a USB stick, or any file share. One note: the
headline and body fonts (Playfair Display, Newsreader, Libre Franklin) load
from Google Fonts when the computer is online; offline, the page falls back
to the browser's serif and sans fonts and everything still reads and works.

HOW TO HOST IT
Upload the CONTENTS of this folder (index.html, assets/, README.txt),
keeping the same structure, to any static web host: Netlify Drop, Cloudflare
Pages, GitHub Pages, Vercel, an S3 bucket, or a plain web server directory.
index.html must sit at the site root with the assets folder beside it.
No database, no server side code, nothing to configure.

Extracted 2026-12-08 from the THE MATERIALIST Muse Space (slug:
the-materialist), current build, unmodified. Refreshed 2026-12-09 from the
updated Space build (Research Desk figures from the works dataset and the
Previous Editions archive), same method.
Refreshed again 2026-12-09 from the Space build carrying the Protocol 2.0
Test Supplement (two new sections, Culture and Technology & AI, 20 stories
with 20 new thumbnails, and the permanent Sources and Research Desk top
buttons), same method.
Refreshed again 2026-12-09 from the current Space build, same method.
Refreshed again 2026-12-09 from the current Space build, same method.
Refreshed again 2026-12-09 from the current Space build, same method.

GITHUB PAGES
This site is also published at https://coolade38jp.github.io/the-materialist/
(repository coolade38jp/the-materialist, published from branch main, root
folder, HTTPS enforced). Future builds propagate there the same way as the
Drive copy: whenever this folder is refreshed to a new build, the GitHub
repository is updated to the same build, so every public copy carries the
same edition.

Refresh, December 9, 2026: the edition is renamed throughout to Vol. I, No. 1, at the owner's direction. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 9, 2026: the design refinement is propagated throughout: a three level front page with the lead story at lead size exactly once (and as a standard card inside its department), featured stories, big card article headers with desk attributions, reading times, pull quotes, references blocks, previous and next article links, publication wide search, department opening blocks with category descriptions, and sticky bars. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 9, 2026: sticky bar phone fix: the sticky bar no longer shows the department name below 560px width, where it truncated to fragments on phones. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 9, 2026: red buttons only: the giant headline style text link stack (Sources, Research Desk, Edition Archive, Search) is removed from every view header; the four destinations now appear only as the red buttons: the front page dateline bar, the sticky bar on article and listing views, and a compact red button row on the Sources, Research Desk, Edition Archive, and Search views. Index rebuilt from the current Space build; assets unchanged.
