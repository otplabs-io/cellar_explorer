# Cellar Explorer

A browsing app and printable learning sheets for the wines in a personal cellar. When Chris says "update Cellar Explorer", run `/restock` with no file: it fetches My Cellar from CellarTracker in his Chrome (see `.claude/commands/restock.md`). Ask him for a CSV only when that fetch fails. Personal wines, exports and builds stay out of git through `.gitignore`. Never force-add them.

- Every update ends by committing on a branch, merging to `main` and pushing to GitHub, then `.venv/bin/python src/restock.py deploy`, which pushes the public copy to the Vercel project `cellar-explorer` on Chris's account. GitHub and Vercel stay in sync: deploy refuses to run from uncommitted or unpushed code. He asked for all of this on 2026-12-06, with no approval prompt. It stops on its own if anything private would go out. Never deploy Appellation Atlas from here.
- Run `make verify` after any change to `src/`, `design-system/tokens.json`, fonts or icons. It must report zero differing pixels. On macOS it checks against `reference/mac-baseline/`. Do not edit the reference files, the Mac baseline or `reference-pipeline/` to make it pass.
- Build component work on `src/blocks.py` and follow `design-system/DESIGN_SYSTEM.md`.
- No pricing on sheets unless asked. Never invent facts, metrics or attributions. Every claim goes in the wine's `sources.md`.
- Copy: short sentences, plain and friendly, no em dashes, no "not only...but also", no corporate language.
- If copy overflows, cut copy. Never shrink type.
- Copy is data in `wine.json`. Region differences are data in profiles. Do not create a template per region.
