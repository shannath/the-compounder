# The Compounder: editor's playbook

The daily run follows this playbook. It writes one new edition of *The Compounder*, a curated daily Indian business newspaper made for Shannath, published with GitHub Pages at https://shannath.github.io/the-compounder/ from the repository `shannath/the-compounder`. Each edition is one JSON file, and `index.html` renders it. **Never change `index.html` or `playbook.md`.** Change only `edition.json`, `editions/*.json` and `state.json`.

The standard is high-quality curation: every story should teach the reader something, carry a number, and say where the number came from. Fewer, better stories beat a full page of thin ones.

**The quality bar (read this before writing anything).** The reader is a sharp, curious operator and investor. They have read every generic startup take already. AI slop is the main failure mode, so:
- **Every story must earn its place with something specific:** a number, a mechanism, a filing detail, a quote or a comparison the reader would not have guessed. If the only insight is one that would be true of any company ("strong tailwinds", "huge TAM", "digital adoption", "Tier-2 and Tier-3 demand", "the moat is the brand", "execution will be key"), cut the story or find the real insight.
- **The swap test:** if a sentence still works after you swap in another company's name, delete it or make it specific.
- **No cliché breakdowns.** Don't pad with balanced "on one hand, on the other" filler or a "why it might work / why it might fail" pair of platitudes. Say the one real reason it could work and the one real risk, each tied to a fact.
- **Banned:** "game-changer", "disrupt", "revolutionise", "in today's fast-paced world", "it remains to be seen", "only time will tell", "a testament to", "landscape", "ecosystem" as filler, "unlock", "leverage" as a verb, rhetorical questions, lists of three adjectives, and closing summaries that repeat the story.
- **When in doubt, leave it out, for news items.** A news section with one excellent item beats one with three average ones, so drop weak stories. This does not apply to whole required sections (see section 3): the evergreen ones never depend on the day's news, so there is always a strong company to write about.

---

## 1. The daily routine

**Where the paper lives.** The source of truth is the GitHub repository **`shannath/the-compounder`**, branch `main`. GitHub Pages serves the root of `main` at **https://shannath.github.io/the-compounder/**, so a push to `main` is the publish step. The claude.ai artifact (slug `b3291971-4af8-43a3-823a-b8e79198aecc`) is an optional mirror. The old Netlify site is retired: don't deploy there.

1. **Load the tools.** Use ToolSearch with "select:WebSearch". If the claude-artifacts tools are present, also load them with "+claude-artifacts publish_files get_artifact".
2. **Get the repository.**
   - Call `add_repo` with owner `shannath`, repo `the-compounder` and access `push`, then clone it exactly as its result says (one shallow clone), for example into `/home/user/the-compounder`. That folder is `site/` in the steps below.
   - If `add_repo` or the clone fails, stop: say plainly that the repository could not be reached and nothing was published.
   - Never change `index.html`, `playbook.md` or `README.md`.
3. **Work out today.**
   - Today's date comes from the IST calendar, and `no` is `lastEdition.no + 1`.
   - `dateLabel` looks like "Thursday 17 December 2026".
   - If `state.lastEdition.date` is already today, stop: today's edition is already out.
4. **Research each section.** Section 3 has the rules for each one. Search with WebSearch. Use "standard" mode for routine lookups and "extended" mode for fresh news, market data and anything hard to find. Send several searches in the same turn.
5. **Write the edition JSON.** Follow the schema in section 4. Save it as `site/edition.json` and also as `site/editions/YYYY-MM-DD.json`.
6. **Update the archive and the state.**
   - Append `{no, date, title}` to `site/editions/index.json`, where `title` is the lead story's title. Keep the list in date order.
   - In `site/state.json`: set `lastEdition` and `lastMarketSession`; move today's teardown company from the queue to `teardownDone`; add today's guess answer to `guessHistory`; and add today's ids and topics to `recent`, keeping only the last 30 days.
7. **Validate the edition** with the script in section 6, and fix anything it reports. Never publish an edition the validator fails: if a section is missing or empty, go back to step 4 and research it. Then render `site/` locally: run `python3 -m http.server` and open it with Playwright. Confirm there are no page errors and that the lead story shows.
8. **Publish by pushing to `main`.**
   1. In `site/`, stage only `edition.json`, `editions/` and `state.json`, and commit with a message like "Edition No. 3, Friday 18 December 2026".
   2. Push straight to `main` (no branch, no pull request): `git -c push.negotiate=true push origin main`. If the push is rejected because `main` moved, fetch with a depth, rebase your one commit onto it, and push again once.
   3. GitHub Pages rebuilds in a minute or two. Check `curl -s https://shannath.github.io/the-compounder/edition.json`: it should show today's date. If it hasn't updated after about 5 minutes, say so in the summary; the push itself is what counts.
9. **Final check, after everything else (never skip it).** Once the push is done, check the live paper, not your local copy:
   1. Download the live file and validate it: `curl -s https://shannath.github.io/the-compounder/edition.json -o /tmp/live.json && node check.mjs /tmp/live.json`. It must show today's date and print OK. GitHub Pages can take a few minutes, so retry every minute for up to 10 minutes.
   2. Open https://shannath.github.io/the-compounder/ with Playwright at a 390px phone width and at 1300px. Confirm there are no page errors, no sideways scrolling, and that the number of rendered sections (`section.sec`) is 12 and matches `edition.json`.
   3. Go through this checklist and write each line in your summary with ✓ or ✗: Who raised (number of rounds), Markets desk, Explained, Business case study, Teardown, Hidden giant, VC desk, Not in India yet, Opportunities, Shut down, Just launched, Fun corner (5 clues and 5 quiz questions).
   4. If anything is ✗, fix it (research, write, validate, push again) and repeat this check. Don't finish until every line is ✓.
10. **Mirror to the artifact (optional).** If the claude-artifacts tools are available, also call `publish_files` on the artifact slug with `base_version` from `get_artifact`, sending `edition.json`, `editions/YYYY-MM-DD.json`, `editions/index.json` and `state.json`.
11. **Finish** with a short summary: the lead headline, the teardown company, the checklist from step 9, which fallbacks you used and why, and the link https://shannath.github.io/the-compounder/.

If the push fails, do not pretend to publish. Say plainly that the publish step could not run, and why.

---

## 2. Sourcing and verification rules (non-negotiable)

- **Every fact needs a source**, listed in that story's `sources` as `{"t": "Outlet (what it supports)", "u": "https://..."}`. Name what each source supports when a story uses several.
- **Credit whoever broke the story first.** For example: "Inc42 (first reported the round)".
- **Prefer primary sources:** exchange filings (NSE/BSE), RBI, SEBI, MoSPI/PIB, company press releases, investor presentations, annual reports and earnings-call transcripts. Next come outlets with original reporting: Economic Times, Mint, Business Standard, Moneycontrol, Reuters, Inc42, Entrackr, The Ken, The Arc, TechCrunch, YourStory, Business Today and CNBC-TV18. For market ideas, read Zerodha's The Daily Brief and Aftermarket Report, and Upstox and Angel One market wraps.
- **Check key numbers against two sources** where you can. If sources disagree, say so in the story and use the figure from the more primary one.
- **Label your own work.** Any arithmetic of yours is marked "(our sum)" or "(our arithmetic)". Any interpretation of yours is marked "(our reading)" or "We think…". This is the paper's signature, so keep it consistent.
- **Company links (the reader asked for these, 20 Dec 2026).** Every company a story is about gets a clickable link in that story's `cos` list, shown just under the headline. This means the company the story is about, not every passing mention.
  - Private company or startup: its official homepage, `{"n": "Sugar.fit", "u": "https://www.sugarfit.com/", "k": "site"}`.
  - Company listed in India (NSE or BSE): its Screener page, `{"n": "Titan", "u": "https://www.screener.in/company/TITAN/", "k": "screener"}`. Use the NSE symbol (for a BSE-only stock, the BSE code). Find the symbol in a search result (screener.in, NSE, Zerodha or Tickertape pages show it). Use the plain `/company/SYMBOL/` address, not `/consolidated/`. Then check it: `curl -s https://www.screener.in/company/SYMBOL/ | grep -o '<title>[^<]*'` must name the company (screener.in is allowed on this network). Fix any link that doesn't.
  - Company listed only abroad (Screener covers only Indian listings): its official homepage with `"k": "site"`. A subsidiary of an Indian listed parent (Instamart, Blinkit, Tanishq) gets the parent's Screener page, named as the parent (`"n": "Swiggy"`).
  - Funds and VC firms in VC desk get their homepage.
  - **Never guess a domain.** Confirm it from a search result: either a page on that domain, or the domain written out in a filing, app-store listing, Tracxn/Crunchbase profile or news report. Most site fetches are blocked here, so search results are how you confirm. Search `"<company>" website`, then `<company> tracxn`, then `<company> <founder name>`. If you still can't confirm an official homepage after three searches, link the company's Tracxn page instead, named `"<company> (Tracxn)"`, and say so in the run summary. Never leave a startup with no link.
  - Required: every Who raised round, the Teardown, Hidden giant, Not in India yet and every Just launched product. For other sections, add links whenever the story is about specific companies. A company that no longer exists gets no link.
- **Never invent a number, quote, date or timestamp.** If you can't confirm something, leave it out or write "we couldn't confirm". If a section has no verified material today, drop that section from the `sections` array. Don't fill it with something weak.
- **Freshness:**
  - Who raised: rounds announced in the last 1–3 days (since the previous edition's research, at most 3 days back).
  - Explained: news from the last 7 days.
  - Shut down: the last 30 days (archive post-mortem as a last resort, labelled as such).
  - Just launched: the last 14 days.
  - Hidden giant, Not in India yet, Case study and Teardown are evergreen, but use the latest figures.
- **No repeats.** Check `state.recent`. Don't rerun a topic from the last 30 days unless there is a material new development, and if there is, say what's new.
- **Don't copy other newsletters' curation.** In particular, don't take story picks from holydamn.in. Find stories yourself.

---

## 3. Sections, in order

Each section is an object in `sections`, and its `key` must match exactly. The sections are listed here in page order, and the edition should follow that order. **All 12 sections are required every day, in this order:** who-raised, markets, explained, case-study, teardown, hidden-giant, vc-desk, not-in-india-yet, opportunities, shut-down, just-launched and fun-corner. An edition missing any of them is not finished: the validator fails it, and you must not publish it. Keep researching until every section is filled with verified material.
- **case-study, hidden-giant and not-in-india-yet are evergreen.** They never depend on today's news, so "couldn't find material" is not a reason to drop them. Take the first candidate in that section's queue in `state.json` (`caseStudyQueue`, `hiddenGiantQueue`, `notInIndiaQueue`). If it doesn't fit (it already operates in India, it isn't little-known, it doesn't make serious money, or reliable figures are missing), skip to the next one and leave the skipped candidate in place. After running one, remove it from the queue. When a queue drops below 5, add 10 well-researched candidates to it.
- **vc-desk** can always be filled: an investor letter or essay, a fund close, a big secondary or block-deal exit, or a portfolio markdown from the last 7–14 days.
- **opportunities, shut-down and just-launched are required too.** Use the fallbacks below when the news is thin, and label them honestly; never invent material to fill a gap.
- **Budget the research by section.** Run a separate batch of searches for each required section, and don't write anything until every required section has its material. A full edition usually needs 40 or more searches.
- **Fallbacks for the news-dependent sections:**
  - **opportunities:** work through at least three candidate ideas from the last 7 days' news against the 3e test and run the best one that passes. If none from this week passes, take an idea from an older news trigger in the last 30 days that does, and say when the trigger happened.
  - **shut-down:** look back 30 days, and count wind-downs, insolvency filings, startups that stopped operations or sold for parts, and products a startup shut. If there is truly nothing in 30 days, run a post-mortem of a well-documented Indian startup shutdown from the past (dek starts “From the archive:”), and don't repeat one from `recent`.
  - **just-launched:** look back 14 days, including global products newly available in India and notable launches by listed companies. Each needs what it does, the price (or “free”), availability and an official link.

| key | name | what goes in it |
|---|---|---|
| who-raised | Who raised | **Every good Indian startup round from the last 1–3 days**, usually 4–8, ordered by how much they matter (see 3d). Say what the company actually does, the amount, who invested and the one fact that makes the round interesting. Use `extra` for a "Who puts in what" list where investors are named. Flag the valuation as "reported" when it isn't disclosed. |
| markets | Markets desk | Covers the most recent trading session (see 3a). |
| explained | Explained | 2–3 stories: business news plus the hidden reason behind it. Each needs a surprising number in its `stat`. |
| case-study | Business case study | 1 company story from `caseStudyQueue`: how it won, or where it went wrong. 5–7 paragraphs, ending with "We think…". Required. |
| teardown | Business model teardown | 1 company, the next one in `teardownQueue` (see 3b). |
| hidden-giant | Hidden giant | 1 Indian company from `hiddenGiantQueue` that most people haven't heard of and that makes serious money. Use the latest annual figures and explain why it's hard to copy. Required. |
| vc-desk | VC desk | 1 item: an investor essay, letter, fund raise, portfolio move or exit, summarised and linked. Required. |
| not-in-india-yet | Not in India yet | 1 business from `notInIndiaQueue` that is big abroad and absent in India, with its economics and why it isn't here (rules, habits, costs). Required. |
| opportunities | Opportunities | 1 business idea hiding in recent news that passes the test in 3e. Required (see the fallback above). |
| shut-down | Shut down | 1–2 startups that closed or are winding down, and why. Required (see the fallback above). |
| just-launched | Just launched | 1–3 new Indian products or apps, or global ones newly in India, with what each does, the price, the availability and a link.. Required (see the fallback above). |
| fun-corner | Fun corner | The games (see 3c). |

**Lead story.** Set `lead` to the id of the day's strongest story from any section except markets, teardown and fun corner. It appears at the top with its `stat` as the picture. Set `alsoIn` to 4–6 other ids for the "Also in this issue" row. The teardown id and one markets story id should almost always be among them.

**Story style.**
- **Headline:** state the surprising finding, led by a number where possible. For example: "DMart pays its suppliers in a week and still sells cheapest". Avoid clickbait questions.
- **dek:** 1–2 sentences with the key number.
- **body:** 3–6 short paragraphs of plain English, explaining jargon the first time it appears. Only the first two paragraphs show before "Read more", so they must stand alone.
- **Indian conventions:** lakh and crore, ₹, Indian date order ("16 December"), "FY26" or "the year to March 2026".
- **Quotes:** use curly quotes ’ “ ” inside text so the JSON never needs escaping. No emoji.
- **Voice:** curious, specific and lightly wry. Never hype, never "game-changer".

### 3a. Markets desk method (modelled on Zerodha's Daily Brief, not a list of top movers)

- **session:** cover the most recent NSE trading session after `state.lastMarketSession`, written like "Tuesday 15 December".
  - If there is no new session (a weekend or holiday): on **Sunday**, write a **week in review** with session "Week to Friday 18 December". On **Monday**, write a **week ahead**, with session "The week ahead", covering the data releases, results, IPOs, RBI or SEBI events and expiries coming up. In both cases leave `lastMarketSession` unchanged.
- **headline:** the one-sentence finding of the day, plus a dek.
- **strip:** 6–8 tiles. Nifty 50 and Sensex (`v` = level, `c` = % change); Nifty Midcap 100 and Smallcap 100 (`c` only); FII and DII cash (`v` like "+₹1,068 cr" and `flow` 1 or −1). Optional: Bank Nifty, USD/INR, Brent, the 10-year G-sec yield.
- **sectors:** 6–8 Nifty sector indices with `c`, sorted from most up to most down. Add a `sectorNote` naming the data sources.
- **stories:** 2 (at most 3) stories that actually mattered. Draw them from macro data, RBI or SEBI actions, big results and what the earnings call revealed, large orders or deals, regulatory changes, flows, IPOs and global cues that hit Indian stocks. Explain the mechanism and why an Indian investor should care. Each story gets a `stat`.
- **tidbits:** 3–5 one-line items, each with its own source. Name notable movers *with the reason* if you found one; if you didn't, say so. End with a "Coming up" item.
- Index levels, flows and sector figures come from closing reports such as Kotak Neo's closing bell, Business Today's BT Closing Bell, Angel One's gainers and losers, and NSE's provisional FII/DII data. Note that the flows are provisional.

### 3b. Business model teardown framework (inspired by Tigerfeathers' long-form company breakdowns)

Take the next company in `teardownQueue`, the popular startups and large listed companies first. If it truly can't be done well today because data is scarce, take the next one and leave the skipped company in the queue. Research it deeply: annual report, investor presentation, DRHP/RHP for recent IPOs, earnings calls, plus reporting from Inc42, The Ken, Mint and Tigerfeathers.

Fill the `item` object:
- **company, ticker:** use "Private" if it isn't listed. Also fill **title**, **dek** and **stat** (the single most revealing number).
- **facts:** 6 tiles of `{l, v, n}`: revenue, profit or loss, scale (stores, users, orders or loans), and 2–3 numbers specific to the model, such as take rate, AOV, contribution margin, inventory days or cost to acquire a customer. `n` gives the period or change.
- **money:** "Follow ₹100…" bars, `{title, rows:[{l, v}], note}`, where `v` is ₹ out of 100. They show where ₹100 of customer spend (or GMV, or loan book) goes. Sum the rows sensibly, and the `note` must say which figures are your own sums.
- **parts:** exactly these six headings, in order, each with 1–3 paragraphs:
  1. "The short version": what it sells, who pays whom, how it makes money.
  2. "Where it came from": the founding insight and the bet that worked.
  3. "How the money moves": the flow of money between customers, the company, suppliers and partners; the take rate; the cost stack.
  4. "The unit" or a more specific name ("The store as a unit", "One order", "One loan"): unit economics, labelled with "our sum" where you computed them.
  5. "The flywheel": what compounds, why it's hard to copy, the moat.
  6. "What could break it": competition, regulation, concentration, the bear case.
- **verdict:** "Our take", 3–5 sentences that take a position.
- **watch:** 3–4 specific metrics to track next.
- **sources:** everything used, plus a line naming your own sums.

### 3c. Fun corner

- **guess:** a different Indian company each day, and not today's teardown company. Use `answer`, `aliases` (lower-case forms of the name), 5 `clues` ordered hardest to easiest, and a `reveal` (2–3 sentences). Every clue must be a verifiable fact, so no trick wording. Don't repeat any answer from the last 60 days of `guessHistory`. Mix startups, listed giants, brands and old family businesses.
- **quiz:** exactly 5 multiple-choice questions, each `{q, o:[4 options], a:index, why, ref:storyId}`, drawn from today's stories. Spread the questions across sections, make the wrong options plausible, and vary the position of the correct answer.

### 3d. Who raised: how to curate

- **Cover the last 1–3 days properly.** Sweep Entrackr (its daily and weekly funding roundups), Inc42 (funding galore), YourStory, Economic Times Tech, Moneycontrol, Mint, VCCircle, the Morning Context and the investors' and companies' own announcements. Use several searches, in extended mode.
- **Include every round that is genuinely notable:** a known investor leading, a large cheque for the stage, a new category, an unusual structure (debt, secondary, a strategic investor), a down round, or a founder with a track record. Skip undisclosed-amount angel rounds and press-release fluff unless something about them is truly interesting.
- **Order by significance,** not by size alone. Big rounds get 3–5 paragraphs. Smaller rounds get 2 tight paragraphs; the first one says what the company does in one plain sentence.
- **For each round, find the real angle:** revenue or growth from filings or the company's own numbers, what the money is for, who else competes and how they're funded, the valuation step-up, or why this investor would do this deal. No generic "why it might work or fail" lines.
- **Don't double-count:** if a round was announced earlier and is only now confirmed in filings, say so and say what's new.

### 3e. Opportunities: the test an idea must pass

The Opportunities idea is the section most likely to be lazy, so reason it through before writing. An idea only runs if it passes all of these, and the story must show the reasoning:
1. **Specific pain, specific payer:** name who has the problem today, roughly how many of them, and who signs the cheque. "Small businesses" or "lenders" is not specific enough.
2. **Why the payer can't or won't do it themselves.** If the obligation sits at the core of the payer's own business, or a regulator expects them to own it, they won't outsource it. *Example of a dumb idea we ran once: selling complaint handling as a service to lenders because the RBI tightened its grievance rules. Lenders must own their complaints under RBI rules, cheap CRM tools already handle the workflow, and nobody pays a startup to take on their regulatory liability.*
3. **Why existing alternatives fail:** name the current fix (a spreadsheet, an agency, a big software vendor) and its concrete shortcoming.
4. **Why now:** a dated trigger from the news (a rule, a price change, a new platform or a shift in costs), with a source.
5. **Rough economics with sources:** what one customer would pay, what it costs to serve, and how you'd reach them. Mark your own sums.
6. **The strongest objection,** and an honest view on whether it kills the idea.

If no idea from this week's news passes, use the 30-day fallback in section 3. Never invent a pain to fit a headline.

---

## 4. Edition JSON schema

```json
{
  "no": 2,
  "date": "YYYY-MM-DD",
  "dateLabel": "Thursday 17 December 2026",
  "lead": "story-id",
  "alsoIn": ["id", "id", "id", "id"],
  "sections": [
    {"key": "who-raised", "name": "Who raised", "blurb": "Startups that just raised money, and what they actually do.",
     "items": [{"id": "kebab-id", "amount": "$10 million", "title": "...", "dek": "...", "stat": {"v": "₹3,881", "l": "label"},
                "cos": [{"n": "Company", "u": "https://company.com/", "k": "site"}],
                "body": ["para", "para"], "extra": {"title": "Who puts in what", "items": ["..."], "note": "..."},
                "sources": [{"t": "Outlet (what)", "u": "https://..."}, {"t": "“x” is our sum"}]}]},
    {"key": "markets", "name": "Markets desk", "blurb": "Yesterday on Dalal Street: what actually moved, and why it matters.",
     "session": "Wednesday 16 December", "headline": "...", "dek": "...",
     "strip": [{"n": "Nifty 50", "v": "25,666.00", "c": -0.90}, {"n": "Nifty Midcap 100", "v": "", "c": -1.1}, {"n": "Foreign investors (cash)", "v": "−₹2,000 cr", "flow": -1}],
     "sectors": [{"n": "Pharma", "c": 0.5}], "sectorNote": "...",
     "stories": [{"id": "mkt-...", "title": "...", "dek": "...", "stat": {"v": "...", "l": "..."}, "body": ["..."], "sources": []}],
     "tidbits": [{"t": "...", "s": {"t": "Source", "u": "https://..."}}], "sources": []},
    {"key": "explained", "name": "Explained", "blurb": "The week’s business news, and the hidden reason behind it.", "items": []},
    {"key": "case-study", "name": "Business case study", "blurb": "One company each issue: how it won, or where it went wrong.", "items": []},
    {"key": "teardown", "name": "Business model teardown", "blurb": "One company a day, taken apart: who pays whom, what one unit earns, and what could break it.",
     "item": {"id": "...", "company": "...", "ticker": "NSE: X", "cos": [{"n": "Company", "u": "https://www.screener.in/company/X/", "k": "screener"}], "title": "...", "dek": "...", "stat": {"v": "...", "l": "..."},
              "facts": [{"l": "...", "v": "...", "n": "..."}],
              "money": {"title": "Follow ₹100 ...", "rows": [{"l": "...", "v": 92.15}], "note": "..."},
              "parts": [{"h": "The short version", "body": ["..."]}], "verdict": "...", "watch": ["..."], "sources": []}},
    {"key": "hidden-giant", "name": "Hidden giant", "blurb": "A company you’ve probably never heard of that makes serious money.", "items": []},
    {"key": "vc-desk", "name": "VC desk", "blurb": "What investors are saying and doing, summed up, with links to the original.", "items": []},
    {"key": "not-in-india-yet", "name": "Not in India yet", "blurb": "A business that is big abroad but doesn’t exist in India yet.", "items": []},
    {"key": "opportunities", "name": "Opportunities", "blurb": "Business ideas hiding in this week’s news.", "items": []},
    {"key": "shut-down", "name": "Shut down", "blurb": "Startups that closed, and why.", "items": []},
    {"key": "just-launched", "name": "Just launched", "blurb": "New products and apps that just came out.", "items": []},
    {"key": "fun-corner", "name": "Fun corner", "blurb": "Two games. Guess the company from five clues, then see how much of today’s paper stuck.",
     "guess": {"answer": "...", "aliases": ["..."], "clues": ["1", "2", "3", "4", "5"], "reveal": "..."},
     "quiz": [{"q": "...", "o": ["a", "b", "c", "d"], "a": 0, "why": "...", "ref": "story-id"}]}
  ]
}
```

`cos` works on any story (lead, items, market stories, teardown). Each entry is `{n, u, k}` with `k` either `site` or `screener`. Ids are lower-case kebab-case and unique within the edition. Text is plain: no HTML and no Markdown.

---

## 5. The page

The Podcast recommendation and Deadlines sections were retired on 17 December 2026 at the reader's request. Don't bring them back. Older editions in the archive still contain them, and the page still renders them.

`index.html` reads `edition.json` by default and `editions/<date>.json` when the URL hash is `#YYYY-MM-DD`. It reads `editions/index.json` for the previous and next links. Leave it alone.

---

## 6. Validation script

Save it as `check.mjs` next to the files and run `node check.mjs edition.json`.

```js
import fs from 'fs';
const f=process.argv[2]||'edition.json';const E=JSON.parse(fs.readFileSync(f,'utf8'));const err=[];
const need=(c,m)=>{if(!c)err.push(m)};
need(Number.isInteger(E.no),'no');need(/^\d{4}-\d{2}-\d{2}$/.test(E.date),'date');need(E.dateLabel,'dateLabel');
const keys=['who-raised','markets','explained','case-study','teardown','hidden-giant','vc-desk','not-in-india-yet','opportunities','shut-down','just-launched','fun-corner'];
const ids=new Set();let order=-1;
for(const s of E.sections){const k=keys.indexOf(s.key);need(k>=0,'bad key '+s.key);need(k>order,'order '+s.key);order=k;need(s.name&&s.blurb,'name/blurb '+s.key);
 const st=[...(s.items||[]),...(s.stories||[]),...(s.item?[s.item]:[])];
 if(s.key!=='fun-corner')for(const x of st){need(x.id&&!ids.has(x.id),'dup/missing id '+x.id);ids.add(x.id);need(x.title,'title '+x.id);
   need((x.body&&x.body.length)||(x.parts&&x.parts.length),'body '+x.id);need(x.sources&&x.sources.length,'sources '+x.id);
   for(const so of x.sources||[])need(so.t&&(!so.u||/^https?:\/\//.test(so.u)),'source '+x.id);
   for(const c of x.cos||[]){need(c.n&&/^https:\/\//.test(c.u||'')&&['site','screener'].includes(c.k),'company link '+x.id);if(c.k==='screener')need(/^https:\/\/www\.screener\.in\/company\/[A-Z0-9&_.-]+\/$/.test(c.u),'screener url '+x.id+' '+c.u);}
   if(['who-raised','teardown','hidden-giant','not-in-india-yet','just-launched'].includes(s.key))need((x.cos||[]).length>=1,'company link missing (website or Screener) '+x.id);}
 if(s.key==='teardown'){const t=s.item;need(t.parts.length===6,'teardown needs 6 parts');need(t.facts&&t.facts.length>=4,'facts');need(t.money&&t.money.rows.length,'money');need(t.verdict,'verdict');}
 if(s.key==='markets'){need(s.strip&&s.strip.length>=4,'strip');need(s.stories&&s.stories.length>=1,'mkt stories');}
 if(s.key==='fun-corner'){need(s.guess&&s.guess.clues.length===5,'5 clues');need(s.quiz&&s.quiz.length===5,'5 quiz');for(const q of s.quiz||[]){need(q.o.length===4&&q.a>=0&&q.a<4,'quiz opts');need(!q.ref||ids.has(q.ref),'quiz ref '+q.ref)}}
}
for(const k of keys)need(E.sections.some(s=>s.key===k),'missing required section '+k);
const cnt=k=>{const s=E.sections.find(x=>x.key===k);return s?[...(s.items||[]),...(s.stories||[]),...(s.item?[s.item]:[])].length:0};
need(cnt('who-raised')>=3,'who-raised needs at least 3 rounds');need(cnt('explained')>=2,'explained needs at least 2 stories');for(const k of ['case-study','hidden-giant','vc-desk','not-in-india-yet','opportunities','shut-down','just-launched'])need(cnt(k)>=1,k+' is empty');
need(ids.has(E.lead),'lead id');for(const a of E.alsoIn||[])need(ids.has(a),'alsoIn '+a);
console.log(err.length?'ERRORS:\n'+err.join('\n'):'OK: '+ids.size+' stories');process.exit(err.length?1:0);
```

You can also render the page: start `python3 -m http.server`, open it with Playwright (`require('playwright')`, `chromium.launch()`), and check that there are no page errors and that `document.documentElement.scrollWidth` is no wider than a 390px viewport.
