# Paper Desk website

The public site for Paper Desk: a personal research desk that paper-trades NSE stocks with Indian charges and measures whether a rule still makes money after costs. Paper money only: no broker, no real orders and no stock picks.

Live at https://chuggu12-paper-desk.github.io

The site is a set of five drawing sheets. Plain HTML and CSS, with no scripts:

- `index.html`: sheet 1, the overview. What the desk does and what its tests found.
- `research.html`: sheet 2, how a change to the rules is tested (a walk-forward test of 15 versions).
- `weeks.html`: sheet 3, four rule sets week by week, the forward test of the proposed changes, and the last week.
- `days.html`: sheet 4, every session since 17 Nov 2026, replayed after the close, with the running total.
- `theories.html`: sheet 5, the finance measures the desk computes, each rated by its evidence.
- `site.css`: the styles. `design-dna/`: the design brief (Technical blueprint) and its tokens. To restore them exactly, run `node <design-dna>/scripts/dna.mjs --from design-dna/design-dna.json`.

Every figure comes from the desk's own records. Sheets 2 to 5 are generated from them by a script that, like the desk's code, is kept out of this repository. The sheets show only results after the fact: no stock names, prices, watch lists or portfolios.

Not investment advice: every number is a paper simulation, and past or simulated results do not predict future returns.

Made by Ankit Anand
