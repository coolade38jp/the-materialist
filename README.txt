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
Refresh, December 10, 2026: full propagation of the current Space build, at the owner's direction. The official brand identity is integrated throughout: the wordmark masthead (compact wordmark on narrow screens), the M monogram in the view headers, the brand palette (burgundy #772B27, charcoal #211C19, ivory #F2EBDD, warm white #FFFDF8), the favicon set, and the black vault publication seal in the Edition Archive and the Research Desk (the former printing press seal is retired). The fonts are Newsreader and Inter, self hosted from this folder's own assets, so the site makes no external font requests; the earlier note about Google Fonts no longer applies. The approved mobile fixes are in: the featured row fits at tablet widths, the two oversized header photographs are right sized derivatives, and all controls meet the 44px touch standard. The load weight sweep's derivatives are in place (right sized card thumbnails and seal), and the pilot article "The State Is Not a Neutral Referee" joins Editorial & Theory as that section's third piece. The Research Desk figures reflect the library after the second author completeness sweep: 167 registered works, 6,512,511 stored words, search index of 472 documents. Index rebuilt from the current Space build; the assets folder now carries referenced files only, plus the brand archive files (favicon 192 and 512, the brand guide, and the unused logo variants); the unreferenced masters and full size originals stay in the project archive and are not part of this served folder.
Refresh, December 10, 2026: factual date correction at the owner's direction. Two Culture stories (the Spotify music money story and the Netflix Warner Bros. story) were dated "Monday, December 1, 2026"; December 1, 2026 was a Tuesday, and both stories now read "Tuesday, December 1, 2026" on their cards and article headers, and the search date filter no longer lists the Monday date. No other story's date changed. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: two owner directed text changes. The edition's stated coverage is widened from December 1 to 8 to December 1 to 9, 2026, in all six places the edition states its window (front page dateline bar, front page note, Latest Reporting folio, front page colophon, and two brief article headers); the Technology & AI story on Australia's teen ban keeps its true date of Wednesday, December 9, 2026, and the edition's own date stays Tuesday, December 8, 2026. The Research Desk intro no longer ends with the three standing notes about the edition; the Desk now reads purely as the about section for the Desk and the permanent library and how it works. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: owner directed removal. The Sources view's Sections Note no longer carries the paragraph of three standing notes about the edition (Portland's second agreement, the single newsroom strike story, and the walkout story's unsettled date); the note now states the edition's departments and the paper's sourcing practice only. The three stories keep their own in story flagging, and the Sources directory's entries and every story level citation are unchanged. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: the magazine edition is added as a free download, at the owner's direction. The complete Vol. I, No. 1 magazine (210 pages, THE_MATERIALIST_Volume_I_No_1_Digital.pdf) sits in the new downloads folder beside index.html, and the site offers it in two places: a Magazine Edition block in the front page's closing area, and the same download button with the edition's entry in the Edition Archive. Index rebuilt from the current Space build; assets unchanged apart from the added downloads folder.
Refresh, December 10, 2026: uniform illustrated article headers, at the owner's direction. The seven articles that opened with a plain text header (the Labor briefs roundup, the India central bank brief, the Technology & AI briefs T5 and T10, the Culture briefs C5 and C10, and the Editorial & Theory piece "The State Is Not a Neutral Referee") now open with the same big card header as every other article: their illustration above the story, assembled from each article's own card data with its desk attribution, date, and reading time. All 71 articles now open with a picture in identical form. No article text changed. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: top return buttons, at the owner's direction. Every article now carries its return row at the top of the page as well as the bottom: the same two buttons, "Return to [department]" and "Back to front page", sit above the article header, so a reader who opens a story and decides against it can leave without scrolling to the end (inside the site's view system the browser back button does not return to the department page). The top row's buttons are exact copies of each article's own bottom row buttons; the bottom rows are unchanged, and the single "Back to front page" button that previously stood alone at the top of each article is absorbed into the new row. No article text changed. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: figures panels, at the owner's direction, under Story Protocol 2.0, Section 4A. Forty one of the edition's seventy one articles now carry a "The Figures at a Glance" panel after the deck, outside the text versions so both readings show the identical panel: the story's own figures with their labels, lifted verbatim from its text (the website's spelled forms throughout: percent, dollars, spelled counts), with disputed, alleged, and one side's figures keeping their qualifications in the labels. Thirty articles carry no panel because their figures are thin, narrative, or deliberately unpublished; the sweep's article by article rulings are on file in the project records (Website Figures Panel Sweep, 2026-12-10). The Output story's prototype panel, previously set inside both text versions in symbol forms, is normalized to the same placement and spelled forms. At phone widths the figure column may wrap so no figure clips. No article text changed. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: return buttons side by side, at the owner's direction. In every article, the two return buttons ("Return to [department]" and "Back to front page") in both the top return row and the bottom return row now sit comfortably side by side as equal halves of their row, in a compact nav size with centred labels, instead of stacking full width like headlines; the longest department labels wrap to two lines inside their half, both buttons in a row keep equal height and stay at least 44px tall. The Previous and Next link buttons in the bottom rows keep their own full lines, so they can never squeeze the return pair. No article text changed; the change is two CSS rules only. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: two owner directed items. The vault seal in the Edition Archive is enlarged to a feature size: it now displays at about 220px on desktop, scaling proportionally on phones, and loads from a new sharper 512px WebP derivative of the master (the seal artwork itself is unaltered); the Research Desk seal stays at 120px from the existing 256px file. The magazine download blocks on the front page and in the Edition Archive now give the magazine's current length, 224 pages, in place of the stale 210. No article text changed. Index rebuilt from the current Space build; one asset added (the 512px seal derivative).
Refresh, December 10, 2026: search by edition, at the owner's direction. The Search view's filter dimension is now the volume edition instead of the date: the Date select is removed, and an Edition chip group (All Editions, Vol. I, No. 1) stands in its place, styled like the Department and Type groups. Every indexed record (all 71 stories, plus the Research Desk and Sources records) carries its edition, and the edition's names (Vol. I, No. 1, Volume I, Number 1, first edition, first full edition, founding edition) are part of the searchable text, so the whole edition can be pulled up by name. Story dates are unchanged everywhere they appear: cards, article headers, listings, and search result rows. No article text changed. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: search edition filter as a dropdown, at the owner's direction. The Search view's Edition filter is now a dropdown list (All Editions, Vol. I, No. 1) in place of the two edition chips, so future editions add one option to the list rather than another button in a row of chips; the options are generated from the editions present in the search index. Department and Type remain chip groups, and the edition filter behaves exactly as the chips did. No article text changed. Index rebuilt from the current Space build; assets unchanged.
Refresh, December 10, 2026: the Edition Archive vault seal is enlarged again, at the owner's direction, so readers can see detail in the seal: it now displays at 340px on desktop, scaling to about 82 percent of the screen width on phones, and loads from a new 768px WebP derivative of the master (the seal artwork itself is unaltered; the 512px derivative stays in the assets folder, now unreferenced by the page). The Research Desk seal stays at 120px. No article text changed. Index rebuilt from the current Space build; one asset added (the 768px seal derivative).
Refresh, December 10, 2026: search headlines restored, at the owner's direction. Search result rows show each story's title again: the search index now reads every article's headline from its big card header (falling back to the older headline element, then to the story's card headline), where before it read an element the articles no longer carry and so indexed every story with an empty title. All 71 stories now carry their real headline in the index. Ranking, matching, filters, and snippets are unchanged, and no article text changed. Index rebuilt from the current Space build; assets unchanged.
