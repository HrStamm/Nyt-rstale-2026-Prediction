# Agent brief: Nytårstalerne (the Danish monarch's New Year speeches)

You are building a small, reproducible data project for Valdemar. Read the whole file before writing code. Sections 2 and 3 are constraints and verified facts: do not improvise around them. Start with step 1 and do not touch visuals before the corpus test passes.

## 1. What we are making

An analysis of every New Year's Eve speech by the Danish monarch since the first televised one in 1958, plus a word-level prediction of the speech on 31 December 2026 that goes head to head with the bookmaker's odds (Danske Spil, Oddset) and is scored against the real speech afterwards. The analysis is the story, the duel with the market is the hook.

Purpose: two LinkedIn posts by Valdemar (CTO, AI and data student).

- Post 1, Tuesday 29 December 2026, morning Danish time: an 8 slide carousel. Five slides of history, then the AI against Oddset, then a bingo card of the AI's 9 picks.
- Post 2, after the speech: who was closer, the AI or the market.

Audience: Danish business people who are not technical, scrolling on a phone. Each slide gets about 3 seconds. What they should take away: an AI can read decades of documents in minutes and find patterns in them, and its work can be checked.

Deliverables:

1. `nytaar`, a Python package with a CLI that reproduces everything from raw sources to final graphics.
2. `outputs/post1/`: carousel PDF (8 pages, 1080 x 1350 px each) and one PNG per slide at 2x.
3. `outputs/post2/`: scorecard slides, built and tested before the speech with dry run data.
4. `predictions/2026.json`: the frozen prediction, including the odds snapshot it was compared to.
5a. `private/BETTING.md`: the model against the market word by word, the edge list and the paper portfolio (section 5). Private, for Valdemar only.
5. `FINDINGS.md`: 10 to 15 ranked findings with numbers Valdemar can quote, each traceable to a data file.
6. `README.md`: method, validation numbers, limitations.

Out of scope: writing the LinkedIn post text (Valdemar writes it himself), posting anything, an interactive website, and any generated speech in the King's voice.

## 2. Hard rules

1. Neutral and descriptive. Report what was said and how often. Never evaluate it. No opinions on politics, the monarchy, Greenland, defence, immigration or any other contested topic. Theme labels are plain nouns, for example "Krig og sikkerhed" or "Indvandring og integration".
2. Never put words in the King's mouth. No generated speech, no paraphrase presented as a quote, no invented quotes. Every quote is a verbatim substring of a transcript, shown with speaker and year. Predictions are about which topics are mentioned, never about the position he takes.
3. No statements that speculate about health, death or private matters of named people. Royal family items are limited to publicly announced events.
4. The speech texts are not ours. Rights notices on Danske Taler differ from page to page (section 3). Keep raw and cleaned texts out of git (`data/raw/`, `data/clean/` and `review/` go in .gitignore). URLs, hashes and derived numbers do go in git. Quotes in graphics: at most 15 words each and at most 8 quotes in total.
5. Be a polite scraper. Read robots.txt first and obey it. At most one request every 2 seconds, a descriptive User-Agent with a contact address from `NYTAAR_CONTACT`, and an on-disk cache so no URL is fetched twice. The whole corpus is about 70 pages from a small non-profit archive.
6. No royal crown, coat of arms, monogram, Kongehuset logo or photos of people. Typography and data only.
7. No number or quote is typed by hand into a template. Everything rendered comes from `outputs/claims.json` (section 8).
8. Language: code, comments, docs and commit messages in English. Every word in the graphics in Danish. No em dashes, no double hyphens and no emojis anywhere in copy.
9. No API keys. All LLM work is done by Claude Code subagents on Valdemar's subscription (section 4). The Python code never calls an LLM. Spread heavy subagent work over sessions if usage limits get close, and note it in PROGRESS.md.
10. If the data contradicts this brief, the data wins. Say so in PROGRESS.md and at the next checkpoint. Do not bend the data to fit a slide.
11. Betting. Never scrape or automate any bookmaker site, never log in anywhere, never place bets. Odds enter the project only as CSV files Valdemar fills in by hand. Graphics and copy may show odds as data with source and date, and nothing else: no links to bookmakers, no bonus offers, no "spil på", no tips, no stake amounts, no winnings in kroner. The paper portfolio lives only in private/BETTING.md. Never call it arbitrage, sure money or a system, anywhere. Slides that show odds carry the footer line "Odds vist som data, ikke som spilleråd. Kilde: Danske Spil, [dato]."
12. Stay inside the project folder. Do not install system services, cron jobs, launch agents or global packages, and do not read or write outside the project folder. If something needs that, stop and ask.
13. The repo will be made public on GitHub. Build it public-ready from the first commit:
   - Everything that must not be public lives under `private/` or in the paths in rule 4, and all of it is in .gitignore before the first commit: raw and cleaned speech texts, `review/`, subagent outputs under `llm/` (they contain speech passages), the odds snapshots `private/odds/`, `private/BETTING.md`, and the news leads (only headline, date, outlet and URL go in git).
   - No email address, name of a private person, local path or machine name in committed files. The User-Agent contact comes from the `NYTAAR_CONTACT` environment variable and is never written to a file. Use the git author identity already configured on the machine and do not change it.
   - README states that the speech texts come from Danske Taler and kongehuset.dk, that they are not included, and how to fetch them with the CLI. Add an MIT licence for the code only.
   - Before each checkpoint run a check that lists every tracked file and greps tracked content for email addresses, long verbatim speech passages (more than 15 consecutive words matching a transcript) and odds files. It must come back empty.
14. Commit regularly. Commit after every finished step and at least every hour of work, in small commits with clear English messages ("Add keyword families for climate and war"). Run tests and `git status` before each commit, never commit ignored files, never rewrite history. Do not create a remote or push. Valdemar does that himself.

## 3. Verified facts (checked 10 December 2026)

### Corpus definition

The monarch's New Year's Eve speeches from 31 December 1958 through 31 December 2025. Expected: 68 speeches, one per year.

- Frederik IX: 1958 to 1971, 14 speeches.
- Margrethe II: 1972 to 2023, 52 speeches.
- Frederik X: 2024 and 2025, 2 speeches.

Speeches before 31 December 1958 were given on 1 January and are out of scope. Television broadcasts of the speech began in 1958.

The year of a speech is the calendar year of the day it was held. Parse the date from the speech page, never from the slug. Traps:

- The Frederik IX page has two entries for 1958: 1 January 1958 (slug `kongens-nytaarstale-1958`, out of scope) and 31 December 1958 (slug `h-m-kong-frederik-ixs-nytaarstale-1958`, in scope).
- Slugs `kongens-nytaarstale-YYYY` up to and including 1958 are 1 January speeches. The same slug pattern for 1959 to 1971 is 31 December speeches.
- Some media call the 31 December 2024 speech "the 2025 speech". Here it is 2024.

The headline number in the graphics is the count of speeches in the manifest. If the corpus ends at 67, the headline says 67.

### Sources

Danske Taler speaker pages (these were fetchable):

- Frederik IX: https://www.dansketaler.dk/taler/frederik-9-hkh-kong
- Margrethe II: https://www.dansketaler.dk/taler/margrethe-2-hkh-dronning
- Frederik X: https://www.dansketaler.dk/taler/frederik-konge-x

Speech pages follow https://www.dansketaler.dk/tale/{slug}. A PDF exists at the same URL plus `.pdf`. Use the HTML: the PDF has line numbers (1, 5, 10 and so on) mixed into the text. Each speech page carries Taler, Dato, Sted, Kilde, Kildetype, Tags and an Ophavsret notice. Store all of it.

The search and tag listing under `/tale/soeg` was blocked by robots.txt when checked. Do not use it.

Slugs are inconsistent, so never construct them by year alone. Seen examples: `dronningens-nytaarstale-1972`, `dronningens-nytarstale-2012`, `dronningens-nytaartale-2016`, `h-m-dronningens-nytaarstale-2017`, `hendes-majestaet-dronningens-nytaarstale-2018`, `h-m-dronning-margrethe-iis-nytaarstale-2021-2`, `h-m-dronning-margrethe-ii-s-nytarstale` (this is 2023), `h-m-kong-frederik-x-s-nytarstale_2024`, `h-m-kong-frederik-x-s-nytarstale-2025`, `christian-9-palae-amalienborg` (this is 1979).

Known gaps and errors:

- Margrethe's speaker page listed 48 New Year speeches. 2005, 2006, 2007 and 2008 were not on the list.
- 2005 and 2008 do exist on the site under the standard slug `dronningens-nytaarstale-YYYY` (seen as PDFs under `/praedikener/tale/`). Try the standard slug for 2005 to 2008 before falling back to the second source.
- The 1976 entry is dated "31. januar 1976" on the listing. That is a typo for December.

Second source: https://www.kongehuset.dk/monarkiet-i-danmark/nytaarstaler/ indexes the speeches from 2001 to 2025. URL patterns vary (2001 to 2010 use `/monarkiet-i-danmark/nytaarstaler/nytaarstale-YYYY/`, later years mostly `/nyheder/laes-h-m-dronningens-nytaarstale-YYYY` and `/nyheder/laes-h-m-kongens-nytaarstale-YYYY`). Follow the links on the index page instead of building URLs.

Other facts:

- Rights notices differ. The 1971 page says "Materialet er beskyttet af ophavsret". The 2003 page says "Materialet er fri af ophavsret". Record the notice per speech in the manifest.
- Older transcripts contain OCR errors, for example "Ar" for "År" in 1963. Keep the source text as it is and make keyword matching tolerant instead.
- Length: roughly 1,200 words in 2003 and 1,500 in 2025 (estimates). The whole corpus is on the order of 100,000 words, so it fits comfortably in subagent context, one speech per subagent call.
- The 2026 speech: 31 December 2026 at 18:00 Danish time, broadcast live from Amalienborg. The text is expected on kongehuset.dk shortly after the broadcast, as in 2024 and 2025. The timing is not verified, so build the manual fallback.
- Danske Spil (Oddset) runs its traditional word market on the speech. It opened unusually early on 11 November 2026, after a Zelenskyj audience with the King, and the full word list was published on 9 December 2026. Danske Spil itself says "søens folk" has been the most played phrase in most years even though neither regent has said it recently. Other licensed bookmakers have offered similar markets in earlier years, and odds for earlier speeches appear in press releases (via.ritzau.dk) and odds articles.
- Frederik X's page on Danske Taler also lists his other speeches from 2026 (for example state banquets in Lithuania and Australia, the Red Cross 150 year anniversary and a state visit from Vietnam). Use that page and kongehuset.dk as the source for what the King himself did this year.

### Prior art, so we do not overclaim

- Videnskab.dk, 27 December 2022: three researchers trained a small text model on the 50 speeches from 1972 to 2021 and had ChatGPT write a speech. They did not track themes over time or predict a coming speech.
- A sentiment analysis of the speeches from 2017 exists on sandsynligvis.dk.
- Speech bingo is a folk tradition with many homemade cards online.

- Bookmakers have offered word markets for years, and media already read the odds as a forecast.

Never claim this is the first analysis of the speeches, that nobody has counted before, or that the market is stupid. What we add is a model built on the actual texts, a duel with the market on its own word list, and a public score afterwards.

## 4. Pipeline

Stack: Python 3.12, uv, src layout, type hints everywhere, Pydantic v2 models for every artifact, Typer CLI, httpx plus selectolax or BeautifulSoup for fetching, polars or pandas for analysis, pytest, ruff. Rendering with Jinja2 templates, hand built inline SVG and Playwright (Chromium) for PNG and PDF.

LLM work runs as Claude Code subagents, not through the API. Define them in `.claude/agents/`:

- `coder-main` on Opus: codebook, theme coding, 2026 adjustment.
- `coder-second` on Sonnet: the independent second coding in 3d. It never sees the main coder's output.
- `news-reader` on Haiku: turns fetched news items into neutral one line events with date and URL.

Each subagent reads its input from a file and writes JSON to a file. The Python code validates every file against a Pydantic model and rejects anything that does not parse or fails the evidence check. Store outputs under `llm/` keyed by agent, prompt version and input hash, so the Python pipeline reruns from those files with no LLM involved. A step whose output file exists is never rerun unless Valdemar asks. Prompts live as versioned files in `prompts/` and the subagent definitions reference them. Commit the subagent definitions and prompts, not the outputs that contain speech text.

The CLI commands `codebook`, `code`, `context` and `forecast` prepare inputs and validate outputs. The subagents do the reading in between. Document the exact sequence in README.

If the skills karpathy-guidelines, frontend-design, dataviz or ui-ux-pro-max exist in your environment, load the relevant one before coding and before the visual phase. Where a skill and this brief disagree on the look, this brief wins.

CLI commands, each idempotent: `fetch`, `clean`, `keywords`, `codebook`, `code`, `validate`, `analyze`, `context`, `statements`, `forecast`, `freeze`, `render`, `score`, `check`.

### Step 1: fetch and clean

- Build `data/manifest.json`: year, date held, monarch, source URLs, rights notice, sha256, word count, retrieval time.
- Cleaning removes navigation and metadata and keeps paragraph breaks. The paragraph is the unit of analysis.
- Acceptance: exactly one speech for every year from 1958 to 2025, and the test fails otherwise. For 2001 to 2025, fetch both sources and compare them (normalised similarity of at least 0.95) and report differences. Report any speech under 150 words or with page furniture left in.

### Step 2: keywords (no LLM)

Purpose: facts nobody can argue with, and a cross check on the LLM coding.

- Define about 25 keyword families as regex with Danish inflections. Starting list: Grønland, Færøerne, Sydslesvig and the Danish minority, seafarers ("søens folk", sømænd, fiskere), the armed forces and deployed soldiers, police, emergency services, climate, environment and pollution, war, peace, Europe (EF, EU), unemployment, refugees and immigrants (include period terms such as gæstearbejder), loneliness, young people, old people, faith and God, volunteers, sport, pandemic, technology (edb, computer, internet, mobil, sociale medier, kunstig intelligens, AI) and the closing formula "Gud bevare Danmark".
- Watch for false positives: "fred" inside Frederik and Fredensborg, "tro" as a verb, "unge" inside "tunge". Exclude the closing formula from the faith family. Write a test with 3 positive and 3 negative examples per family.
- Output per family and year: count and presence. Per family: first year, last year, longest gap.
- Per speech: word count, mean sentence length, share of "jeg" against "vi".

### Step 3: theme coding (LLM)

- 3a Codebook. The main model reads a stratified sample (every fourth year plus both Frederik X speeches) and proposes 18 to 24 themes. Each theme has a Danish label of at most 3 words, a one sentence definition, include and exclude rules, 2 example passages and a flag: ritual (greetings, thanks, family news, closing) or substantive. Freeze it as `codebook.json` after checkpoint A.
- 3b Coding. One call per speech with numbered paragraphs. For each paragraph: primary theme, optional secondary theme and an evidence span that must be an exact substring of the paragraph. Verify that in code, ask the subagent once more, otherwise mark the paragraph uncoded.
- 3c Measure. Theme share per speech is the words in paragraphs with that theme divided by all words. A paragraph with two themes counts half to each. Also keep plain presence.
- 3d Validation. All three are required:
  1. Code everything a second time with `coder-second` and shuffled theme order. Report Cohen's kappa per theme at paragraph level. A theme below 0.6 is redefined, merged or kept out of the graphics.
  2. For themes that have a keyword family, report the agreement between LLM presence and keyword presence per year.
  3. Export 40 random paragraphs, stratified by decade, to `review/sample.csv` with the assigned theme and its definition. Valdemar marks each as ok or wrong at checkpoint B. Report the share in README and on the method slide.

### Step 4: analyze

- Theme shares and presence per year, per decade and per monarch.
- Arrivals and departures for keyword families and themes: first year, last year, and whether it stuck (present in at least 3 of the following 10 years).
- Peaks: the top year per theme. An event may be named in an annotation only if the speech itself refers to it.
- Ritual stability: presence of each fixed element across all years, and the first year from which the closing formula is unbroken.
- Three monarchs: theme mix, length, pronouns. Always show n. Frederik X has n = 2 and that is printed wherever he is compared.
- Write FINDINGS.md: 10 to 15 findings ranked by how surprising they are to a general reader, each with the number, the years, one short quote and the source URL.

### Step 5: context for 2026

The speech mirrors the year, so history alone can only predict the ritual. Collect the year with your web tools. If you have none, stop and ask Valdemar.

- A. The King's own year: kongehuset.dk news and calendar for 2026 and his 2026 speeches on Danske Taler. Extract state visits, anniversaries, official family milestones, patronage events and travel within the realm.
- B. The year in Denmark and the world: at least 3 established Danish outlets (for example DR, TV 2, Altinget, Politiken, Berlingske, Jyllands-Posten), preferably their year in review pieces.
- Each event: date, one neutral sentence, category and at least one URL you actually fetched (two for anything contested). No adjectives, no evaluation, nothing from your own memory.
- C. News tracker about the King. Collect every news item from 2026 that mentions the King or the Royal House: kongehuset.dk news and press releases, Kongehuset's releases on via.ritzau.dk, and RSS feeds or sitemaps from at least 3 Danish outlets (also Google News RSS for "Kong Frederik" and "Kongehuset" if allowed). Prefer RSS and sitemaps over HTML scraping, obey robots.txt and the rate limit in section 2, store headline, date, outlet, URL and lead only (no full article text in git).
  - Per market word: count 2026 items that mention both the King and the word, and when. Late December mentions weigh more.
  - Backtest the signal as far as data allows: use kongehuset.dk's own news archive for earlier years, and test whether words that appeared in the Royal House's own year predicted that year's speech. Report how many years were testable. If the signal does not beat the word model in backtest, it gets no weight.
  - The tracker feeds the 5.4 adjustment as cited evidence. It never moves a probability on its own.
  - Run it once, covering 1 January 2026 until the day you run it. No scheduling, no cron jobs, no background processes. `uv run nytaar context --since <date>` adds newer items if Valdemar asks for a top up before the freeze.
- Save `context/2026_events.json` and `context/news_tracker.json`. They are frozen with the prediction. Only the market column may change after that.

## 5. Prediction: the AI against Oddset

The question we forecast is the market's question: will word X be said. Themes from step 3 are for the history slides only.

### 5.1 Odds data (manual)

- Blind forecast. Only the word list and the resolution rules go into the forecast. Neither the word model nor any subagent sees odds before `freeze` has run. Keep the odds files out of every subagent input and add a test that fails if they appear. The odds are used only after the freeze, for the comparison, the edge list and the slides.

- Provide `private/odds/TEMPLATE.csv` with columns: bookmaker, market label as written, word or phrase, side (ja/nej), decimal odds, snapshot timestamp, and a free text field for the resolution rule. Provide a validator command.
- Valdemar fills in snapshots: one as early as possible, one on 28 December, one on 31 December around 17:00 Danish time. The first snapshot sets the statement list.
- Resolution rules: Valdemar pastes the bookmaker's rules once. Encode them exactly: inflections, compounds, the spoken word against the manuscript. Anything ambiguous is listed in PROGRESS.md and asked about at checkpoint D. Our resolver must answer the bookmaker's question, not ours.
- Implied probability: 1/odds. Where both ja and nej are offered, divide by the sum to remove the margin and report the margin. Where only ja is offered, report the raw number and note that it overstates the true probability.

### 5.2 How good is the market? (historic odds)

- Search for published odds on earlier speeches (at least 2022 to 2025): bookmaker press releases, odds articles, news stories. Record word, odds, date and source URL in `data/odds_history.csv`. Only numbers you can see on a fetched page.
- Resolve each historic word against the speech of that year with the same resolver.
- Report: calibration of the market (implied probability against hit rate, in bands), and whether the market's misses follow a pattern. Hypotheses to test, not assume: sentimental crowd favourites are overpriced, boring structural words are underpriced, named people and fresh news are overpriced.
- With few data points this is suggestive at best. Say so in private/BETTING.md and in FINDINGS.md.

### 5.3 The word model (no LLM)

For every word on the market list, plus the 40 most frequent content words for the backtest:

- Features: present in 2024 and 2025 (Frederik X), share of the last 10 and last 25 speeches, all years, first year seen, and a word class: greeting or ritual, recurring theme, named place, named person, fresh 2026 event.
- Model: Beta-binomial. Prior from the Margrethe years with recency weighting, updated with the Frederik X speeches given extra weight because he has his own speechwriting template. The weight cannot be fitted on one change of monarch, so choose it by reasoning, state it, and show the sensitivity for k = 1, 3 and 5.
- Template check: compare the 2024 and 2025 speeches paragraph by paragraph, especially the greetings near the end. Words in the same slot both years get flagged as structural.
- Named people: count how often any living foreign head of state or government has been named in a New Year speech since 1958. This one base rate decides names like Zelenskyj, so compute it carefully and show the examples.
- Backtest from 1990 to 2025: predict each year from earlier years only. Report Brier score and a calibration table. This is the number that says whether the model deserves trust.

### 5.4 The 2026 adjustment (LLM)

- Input: the frozen 2026 context from step 5 and the King's own 2026 speeches. No web access in this call.
- For words with history, the model may move the word model's probability by at most 1.5 on the log-odds scale and only with a cited event from the context file. No citation, no move.
- For words without history (fresh names and events), the model gives the probability directly. Ask `coder-main` 5 separate times, take the median, then shrink 30 % toward 0.5 against overconfidence.
- Clip final probabilities to 0.03 and 0.97. Keep the word model probability, the adjustment and the reason side by side in the output.
- No LLM backtest is published, because the model has read the old speeches.

### 5.5 Edge and the paper portfolio

- Edge per word: our probability minus the market's. A value bet is a side where our probability times the odds is at least 1.15, and the word model and the LLM adjustment point the same way.
- Correlated words (Ukraine, Zelenskyj, Rusland, krig) count as one cluster. At most one bet per cluster.
- Paper portfolio in private/BETTING.md: quarter Kelly, capped at 5 % of a notional 100 units per bet. Report expected value per bet and in total.
- Comparison points after the speech: the paper portfolio, flat bets on every market favourite and flat bets on every word.
- Be explicit in private/BETTING.md: one speech cannot prove an edge, the bookmaker's margin is a real cost, and stake limits on novelty markets are low.

### 5.6 The bingo card

- 3 by 3 from the market list, the AI's own picks. The centre square is the safest structural word. The other 8: 2 safe (0.85 or more), 3 to 4 likely (0.5 to 0.85) and 2 to 3 bold (0.15 to 0.5), preferring words where the AI and the market disagree.
- Show the AI's probability large and the market's probability small in each square, rounded to the nearest 5 %.

### 5.7 Freeze

`freeze` writes `predictions/2026.json` with the word list, resolution rules, probabilities for the word model, the AI and the market (with snapshot timestamp), the dumb guess for README, model ids, prompt versions, hashes of corpus, context and odds snapshot, and a timestamp. Commit it locally. `score` refuses to run if the hash has changed. The LinkedIn post is the public timestamp. Re-freezing after the 31 December 17:00 snapshot is allowed only for the market column, never for our probabilities.

### 5.8 Scoring on 31 December

- `score` finds the 2026 text through the kongehuset.dk index page, polls every 10 minutes from 18:10 Danish time for up to 3 hours, and accepts a path to a manually saved text file as fallback. It must work as one command with no further input.
- If the bookmaker settles on the spoken word and the published manuscript differs, the bookmaker's settlement wins. Valdemar can enter it as an override file.
- Output to `outputs/post2/`, RESULTS.md and private/BETTING.md: card result (x of 9), Brier score for the AI, the market (last snapshot, margin removed where possible), the word model alone and the dumb guess, results by confidence band, the biggest disagreements with the market and who was right, the paper portfolio, and words in the speech that were not on the list.
- Misses are shown as clearly as hits. If the market wins, the slides say so.
- Build and test all of this before the speech with a dry run on 2025, using historic 2025 odds if 5.2 found them.

## 6. Visual system: two colour print

Valdemar chose a light newspaper style. Execute it as "tofarvetryk": black ink and one spot red on white paper, nothing else. The look comes from that constraint, from one repeated ruler and from the bingo card. Spend the boldness on the card and keep everything else quiet.

Tokens (starting values, tune for contrast but keep the logic):

- paper `#FFFFFF`
- ink `#111111`, with tints at 60, 35 and 12 percent
- spot red `#C8102E` (close to Dannebrog red), with tints at 35 and 12 percent
- No other hues. No gradients, shadows, rounded cards or background images.
- Red means "look here": the highlight in a chart, the year 2026, a hit. Never decoration. Categories are separated by tint and pattern (solid, hatched, outline), never by hue. Label text is always ink.

Type (open licences, bundle the font files locally, verify æ ø å before committing):

- Source Serif 4 for headlines, quotes and running text.
- Archivo for numbers, axis labels and the bingo card. Use Archivo Narrow or its condensed widths for large numerals.
- Minimum sizes on the 1080 px canvas: text 32 px, chart labels 26 px, footer 22 px. Headlines 64 to 96 px. Left aligned, sentence case.
- Tabular figures in charts. Danish formats: decimal comma, "85 %" with a non-breaking space, dates as "29. december 2026", quotes in »guillemets«, regents as "Frederik 9.", "Margrethe 2." and "Frederik 10.".

Avoid these, they make it look generated: letterspaced all caps labels above headings, middle dots between words, monospace for small labels, arrows after text, decorative hairlines, numbered section markers.

The ruler: one x axis used on every time chart. 69 equal slots: the 68 speeches from 1958 to 2025 plus one empty slot outlined in red for 2026. With 64 px side margins a slot is about 13.8 px wide. The reign changes at 1972 and 2024 are marked the same way everywhere, with tick labels 1958, 1972, 2000 and 2024. Readers learn the ruler on slide 1 and reuse it.

Chart rules:

- One bar or one dot per speech. Do not smooth. If you add a rolling mean, label it as one.
- One y scale per chart. Shared scales across small multiples.
- Direct labels where possible, a legend only when direct labels do not fit.
- The chart subtitle says exactly what is plotted and in which unit. Caveats go on the chart, not in the post text.
- Every slide has the same footer: "Kilde: Danske Taler og kongehuset.dk", the author name from config and the slide number.

## 7. Slides

Post 1, eight slides, 1080 x 1350 px:

1. Cover. Draft headline: "Jeg lod en AI læse alle 68 nytårstaler siden 1958. Her er dens gæt på Kongens tale i år." Below it the ruler with one bar per speech (height = word count) and the empty red slot for 2026. Regent names under the ruler.
2. Themes. Small multiples of 8 to 10 substantive themes in 2 columns, each on the ruler, one bar per speech showing the theme's share. Peak year in red with the year and a note of 3 to 6 words. Sorted by peak year.
3. Words that came and went. Dot matrix on the ruler: 8 to 10 rows of words or word families, one dot for each year the word occurs, the first mention labelled with its year. Choose rows that show both arrivals and departures.
4. The ritual. Same dot matrix form, one row per fixed element (Grønland, Færøerne, Sydslesvig, søens folk, Forsvaret, politi og beredskab, "Gud bevare Danmark"). The gaps are the story, so label 2 or 3 of them.
5. Three regents. Slope chart across Frederik 9., Margrethe 2. and Frederik 10. for 6 to 8 themes, plus speech length. "n = 2" is printed next to Frederik 10.
6. AI mod Oddset. 10 to 14 words from the market list, one row each, two dots on a shared 0 to 100 % axis: the market in ink, the AI in red, joined by a line. Sorted by disagreement. The two or three largest gaps get a note of at most 8 words saying why the AI disagrees. Subtitle names the odds snapshot date and that the margin is removed where possible. No betting language.
7. The bingo card. Styled like a printed Danish bankoplade: heavy outer frame, 3 by 3, a label in each square, the AI's percentage large, the market's small, tint by confidence band, and a date line "Gæt låst [dato]". This slide must also work as a standalone image.
8. Method and invitation. Four plain lines: number of speeches, how the word model scored in the backtest, how the market scored on earlier years, and when the guess was frozen. Then the ask, "Hvilket ord tror du, Kongen siger?", and when the result comes.

Post 2, templates and the video ready by 23 December, filled on the night with one command. This is the payoff, so it gets the most design attention:

- A. The stamped card. The bingo card from slide 7 with a red stamp ring on squares that happened and an ink cross on those that did not, slightly rotated like real stamps, plus "x af 9".
- B. Duellen. Only the words where the AI and Oddset disagreed by 20 points or more. One row per word: market dot in ink, AI dot in red, and a large mark on the side that was right. Above it a scoreboard set big in Archivo: "AI'en 5, Oddset 3" (real numbers from claims). Below it one line with the Brier score for both on the full list.
- C. Talen som strimmel. The 2026 speech drawn as one horizontal strip of paragraphs, width proportional to word count. Every market word that was said is pinned above the strip where it occurred. Words that were not said hang below the strip in grey, with the AI's probability next to them. Shows at a glance what the speech was about and where the guesses landed.
- D. What nobody had on the list: the largest themes or words in the speech that were neither on Oddset's list nor among our picks.
- E. Video, 20 to 30 seconds, 1080 x 1350, MP4 with H.264 and no sound. The strip from C fills paragraph by paragraph at reading pace, each market word lights up as it appears, the matching bingo square gets stamped and the scoreboard ticks. Ends on the final score held for 3 seconds. Built from the published manuscript only: no broadcast footage, audio or images of people. Render frames from the same SVG templates by stepping a clock, then encode once with ffmpeg.

Post 1 slide 6 uses the same duel layout as B without results, so post 2 visibly completes post 1.

All copy lives in `copy/da.yaml` with one key per text element, so Valdemar can rewrite every headline without touching a template. Your copy is a draft: plain Danish, short sentences, no sales tone, and no rhetorical questions other than the one ask on slide 7.

Rendering:

- One HTML file per slide from Jinja2 templates, with charts as inline SVG computed in Python from the analysis outputs.
- Playwright: PNG at device scale factor 2, and a vector PDF page of exactly 1080 x 1350 CSS px per slide, merged with pypdf. Assert the page count, identical page sizes, embedded fonts and a file size under 100 MB.
- No network access at render time.

Review loop, at least two rounds before each checkpoint:

- Open every PNG and look at it. Also render a 360 px wide thumbnail of each slide and check that the headline and the key numbers are still readable.
- Automated checks: no text below the minimum sizes, nothing overflowing the canvas or the margins, no overlapping label boxes, text contrast of at least 4.5 to 1.
- Produce `outputs/post1/contact_sheet.png` with all slides for Valdemar.

## 8. Integrity

- `outputs/claims.json` holds every number and quote that appears in a slide or in FINDINGS.md: an id, the value, the data file and the row or query that produces it.
- Templates reference claim ids only.
- `check` verifies that each claim recomputes to the same value, that each quote is an exact substring of the right transcript and at most 15 words long, that every theme shown passed validation, that the prediction hash is intact, that the copy contains no em dash, double hyphen or emoji, and that no slide or copy contains bookmaker links, stake amounts or betting calls to action.
- README lists the limitations in plain words: n = 2 for Frederik X, theme coding is a model judgement with the measured agreement, shares are word shares of paragraphs, older texts have OCR errors, the context selection is a choice, and one speech is a tiny sample for judging a forecast.

## 9. Checkpoints and schedule

All dates are Danish time. Work autonomously between checkpoints. At a checkpoint, post a short summary and what you need, then continue with work that is not blocked. Keep PROGRESS.md current. Each checkpoint should cost Valdemar 15 to 30 minutes.

- A, by Sunday 13 December: corpus report (68 of 68, or the exact gaps), keyword results, codebook draft, odds CSV template. Valdemar sends the first odds snapshot and the resolution rules.
- B, by Thursday 17 December: coding done, validation numbers, `review/sample.csv` for the hand check, FINDINGS.md, historic odds and market calibration, word model backtest.
- C, by Monday 21 December: carousel v1 with real data (the card with provisional numbers), contact sheet, dry run of `score` on 2025 including post 2 slides and the video.
- By Wednesday 23 December: v2 after feedback, post 2 templates done.
- D, Monday 28 December: odds snapshot 2, edge list for review, forecast, freeze, final render.
- Thursday 31 December around 17:00: odds snapshot 3, market column refreshed.
- Tuesday 29 December, morning: Valdemar posts.
- Thursday 31 December, 18:00: the speech. `score` runs. Valdemar decides when post 2 goes out.

## 10. Done means

- `uv run nytaar check` passes on a clean clone with only cached data present.
- The manifest has one speech per year from 1958 to 2025, or the gaps are documented and every number reflects them.
- Validation numbers are in README: kappa per theme, keyword agreement and the hand check share.
- The carousel PDF has 8 pages of 1080 x 1350 px, and every number and quote in it resolves to a claim.
- The word model backtest and the market calibration are in private/BETTING.md and README.
- The prediction is frozen and `score` has been proven on the 2025 dry run.
- Post 2 slides and the video render from dry run data without manual edits.
- No raw speech text, key or secret is in git.
