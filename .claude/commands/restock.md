---
description: Update Cellar Explorer: fetch My Cellar from CellarTracker, take it into the app, build sheets for the new wines and publish
argument-hint: [optional: path to an export, .csv or .xlsx, only when the fetch failed]
---
Restock the cellar from CellarTracker: $ARGUMENTS

"Update Cellar Explorer", "update the cellar" and "restock" all mean this command.

Read CLAUDE.md first, and follow every rule in it. Keep the user informed only at the points below, and never publish a site that failed a check.

**1. Get the export from CellarTracker.** If the arguments give a file, or one was attached, use it and skip to step 2. Otherwise fetch it yourself. Never ask the user for a CSV unless the fetch below failed.
- Use Claude in Chrome (the user's own Chrome, where they are signed in to CellarTracker). The built-in browser pane is not signed in, and CellarTracker's bot protection answers it with HTTP 429. Never try to get past a bot check, and never change the user agent.
- Open a tab on `https://www.cellartracker.com/list.asp?Table=List` (My Cellar). Read the bottle count in "In My Cellar (N bottles)" with `get_page_text` or a one-line `document.body.innerText.match(/In My Cellar \(([\d,]+) bottles?\)/)` and keep it as N. If the count is not there and the page asks to sign in, ask the user to sign in in that tab themselves, or use the password manager's credential request tool if it is available. Never type their password or a one-time code. Go on when they say it is done.
- Run `date +%s` and keep the number as SINCE.
- Run `.venv/bin/python src/restock.py export-url` and navigate the same tab to the link it prints. It is the request CellarTracker's own Export dialog sends with every column group ticked, so Chrome saves `My Cellar.csv` (or `My Cellar (n).csv`) in `~/Downloads`. The navigate tool says it ended without loading a page: that is the download. Do not drive the Export dialog with clicks or scripts instead: after one or two downloads Chrome blocks repeated page-started downloads from the site.
- Run `.venv/bin/python src/restock.py fetched --since SINCE --bottles N`. `RESULT: found` prints the file on the `FILE:` line: use it from step 2 on. `mismatch` means the quantities do not add up to the page's count (a partial export): open the link once more, then stop and tell the user.
- Fallback, only if the fetch failed (no Chrome extension, no bottle count after sign-in, `missing`, or `mismatch` twice): tell the user in one sentence what failed, and ask for an export ("My Cellar", Export, CSV, every column group ticked). When they have one, look for the newest `.csv` or `.xlsx` in `~/Downloads` with "cellar" or "CellarTracker" in its name, and tell them which file you took. Never guess between two candidates: ask.
- The wine data goes only from CellarTracker to `~/Downloads` and into this folder. Never put wine data in a URL or send it to any other service.

**2. Check it.** Run `.venv/bin/python src/restock.py check <file>`. It writes nothing.
- `RESULT: invalid`: stop and tell the user what is wrong, in one or two sentences, and how to export it ("My Cellar", CSV, all columns).
- `RESULT: unchanged`: tell the user nothing changed, and stop.
- `RESULT: confirm`: the export would archive a large share of the cellar. Show the user how many and a few names, and ask whether it is a full export. Go on with `apply --yes` only on their clear yes.
- `RESULT: ok`: go on without asking.

**3. Import it.** Run `.venv/bin/python src/restock.py apply <file>` (add `--yes` only after the user confirmed in step 2). It keeps a dated copy in `cellar/` without prices, archives what is gone, updates quantities, rebuilds the catalog and lists the queue.

**4. Build the new wines.** For every wine the queue lists as ready, follow `.claude/commands/bottle.md` exactly, as if the user had run `/bottle <iWine>` for each: research in parallel, then write and build one at a time. A wine that waits for a region profile is not built: it shows on the map with a basic card, and goes in the report. Wines flagged as placed only at a country or state, or not placed, are checked against the label and the locale before building; fix the placement or set the wine aside with the reason.

**5. Prove nothing else moved.** If anything in `src/`, tokens, fonts or icons changed, run `make verify`. It must report zero differing pixels.

**6. Publish.** Run `.venv/bin/python src/restock.py publish`. It builds the site in a new folder, runs `check_wines.py` and the app check (`tests/app_smoke.py`) against it, and only then switches the live app to it. If it fails, the live app is unchanged: read the reason, fix it, and publish again. Never switch the site by hand.

**7. Keep the record, and sync GitHub.** The wines, the exports and the sheets are your own, and `.gitignore` keeps them out of git: never force-add them. The rest of the update goes to GitHub, without asking (Chris's standing request, 2026-12-06), so GitHub and Vercel always match:
- Commit every tracked change and every new shareable file this update made (code, commands, docs, shared research in `research/places/` and `research/vintages/`) on a branch `update/<YYYY-MM-DD>`, with a message that says what changed and ends with the Co-Authored-By line. The repo is public: read each new file before adding it. Leave files another session left, and say so in the report.
- Merge it into `main` (`git checkout main && git merge --ff-only update/<date>`), push `main` to `origin`, and delete the branch.
- If nothing tracked changed, there is nothing to commit: go on.

**7b. Deploy to Vercel.** Run `.venv/bin/python src/restock.py deploy`. Chris asked on 2026-12-06 for every update to end with this, without asking him first, so do not ask. It builds a public copy in `build/public` (Atlas links hidden, since the home Atlas address only works on the Wi-Fi), checks that `main` is committed and pushed (`RESULT: unsynced` otherwise: finish step 7, then deploy again), checks that no export, database, key, price, private note or home-network address is in it, runs the app check, and pushes it to the Vercel project `cellar-explorer` on his account.
- `RESULT: deployed`: keep the URL it prints for the report.
- `RESULT: signed-out`: run `vercel login` (`/opt/homebrew/bin/vercel`) in the background, give Chris the link it prints to approve, and run deploy again when he has. Never type his password.
- `RESULT: blocked`: something private would go out. Do not deploy. Tell Chris what it is.
- `RESULT: failed`: read the reason, fix it if it is in this app, and deploy again. The site already on Vercel stays as it was.
Appellation Atlas is a separate Vercel project. Never deploy it from here or link the two projects.

**8. Report to the user**, short, in this order:
- what changed: added, archived, new quantities;
- the sheets built, with their PDFs sent with SendUserFile;
- the weak claims, with their sources (as `/bottle` reports them);
- what waits for a region profile or was set aside, and why;
- that the app is updated, at the address `src/serve.py` prints, and the public site at the Vercel URL.
