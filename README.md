# Paper Desk website

The public site for Paper Desk: a personal research desk that paper-trades NSE stocks with Indian charges and measures whether a rule still makes money after costs. Paper money only: no broker and no real orders.

Live at https://chuggu12-paper-desk.github.io

The site has five drawing sheets, in plain HTML and CSS with no scripts:

- `index.html`: sheet 1, the overview. What the desk does and what its tests found.
- `research.html`: sheet 2, how a change to the rules is tested (a walk-forward test of 15 versions).
- `weeks.html`: sheet 3, four rule sets week by week, the forward test of the proposed changes, and the last week.
- `days.html`: sheet 4, every session since 17 Nov 2026, replayed after the close, with the running total.
- `theories.html`: sheet 5, the finance measures the desk computes, each rated by its evidence.
- `site.css`: the styles. `design-dna/`: the design brief (Technical blueprint) and its tokens. To restore them exactly, run `node <design-dna>/scripts/dna.mjs --from design-dna/design-dna.json`.

It also has a copy of the desk's own dashboard:

- `dashboard/`: a snapshot of the dashboard the desk shows on its PC, with all 6 of its sheets (Desk, Stock charts & decisions, Theory lab, Research & tests, Last week, Today & tomorrow). The page is the desk's own with two additions: a note that it is a snapshot, and a small script that reads the saved answers in `dashboard/api/` instead of the desk's local server. It does not update by itself: a new snapshot replaces it. It is kept out of search results (`robots.txt` and a noindex tag).

Every figure comes from the desk's own records. Sheets 2 to 5 and the dashboard snapshot are made from them by scripts that, like the desk's code, are kept out of this repository. The five sheets show only results after the fact, with no stock names, prices, watch lists or portfolios. The dashboard snapshot shows them exactly as the desk drew them, including its forward-looking watch lists, rankings and model portfolios, and some of its results predate fixes that the five sheets carry.

Not investment advice: every number is a paper simulation, nothing here is a recommendation to buy, sell or hold any security, and past or simulated results do not predict future returns.

Made by Ankit Anand
