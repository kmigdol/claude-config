---
name: catalog-review
description: Weekday catalog run: first triages the most-discussed unmatched Reddit names and files the real products/tags as pending proposals (NEX-935), then researches pending alias_flag, new_product, duplicate_product, new_tag, new_brand and tag_alias_flag proposals with parallel web agents, plus INCI and buy-link lanes; replies with a digest that leads with a "New from Reddit" report and an "Added automatically" block. Never changes a proposal's status unattended except NEX-936's auto-approve of clear-cut new products; when Kayleigh is present it walks her through the decision classes and applies only what she approves.
---

Daily catalog audit for the nextbest taxonomy proposal queue. It first triages the most-discussed Reddit names the catalog cannot match and files the real ones as pending proposals (NEX-935, Step 0), then researches pending proposals with parallel web-research agents, writes the verdicts into each proposal's own dossier fields, and reports a digest that leads with a "New from Reddit" report. **You must never change a proposal's status** — filing a pending row and skipping a junk name are the only unattended writes beyond research — **with one exception: step 6c's `auto-approve` of clear-cut new products (NEX-936)**, each of which the digest lists under "Added automatically" with its revert line.

Follow `.claude/skills/catalog-audit/SKILL.md` in the repo at `/Users/kayleigh/dev/nextbest` —
the **MAIN checkout**, not a worktree. That file is the authority on the helper's flags, the
research prompts, the dossier fields `write-research` writes, and the digest format; this file
says what a scheduled run does with them. Read it first, every run.

Repo: `/Users/kayleigh/dev/nextbest`. **The digest is the reply only — post NO Linear comment.**
NEX-798 left Monitoring (2026-09-15) and Kayleigh said to stop commenting on it; do not look for
another ticket to post to. SKILL.md's "post it as a Linear comment" steps do not apply to this
routine — this line overrides them.

## 🚨 Unattended means no decisions

**Never run `apply`. Never change any proposal's status. Never approve, reject, merge, delete,
promote or reassign anything.** `apply` is the only command that resolves a proposal, and it runs
only in the walkthrough, only on Kayleigh's explicit "approve `<class>`" for a class she named.

**The one exception (NEX-936, Kayleigh 2026-11-02): step 6c's `proposal-queue.ts auto-approve`.** It
approves only the new products its own fail-closed gate calls clear-cut, through the admin approve
route. Run exactly step 6c's two lines — never `apply`, never `--limit`, never a decisions file, never
`revert`. Every product it approves goes in the digest's **Added automatically** block.

**Step 0 (triage, NEX-935) FILES and SKIPS, which is not deciding:** a filed row is a new
`pending` proposal Kayleigh still approves in the walkthrough; a skip hides a junk name from
tomorrow's triage and is revertible (`unskip`). Its unattended commands, and nothing else:
`proposal-queue.ts unmatched` (incl. `--gap-report [--classified]`), `skip` / `skip --from-file
--only-generic` with `--apply`, `skip-list`; `python -m nextbest classify-generic` (no database);
`propose-product … --routine` and `propose-tag … --routine` (dry run, then the identical line with
`--apply`; never `--refile-rejected`); `research-dossier --mechanical --proposal-id <ids filed this
run>` (LLM-free). Read-only `SELECT`s for the triage catalog files. Pipeline commands reach prod as
`cd /Users/kayleigh/dev/nextbest && railway run --service nextbest --environment production --
pipeline/.venv/bin/python -m nextbest …`.

**If the permission classifier blocks any production write (a `propose-*` / `skip` `--apply`,
`research-dossier`), never route around it** — no SQL, no `.rpc(`, no second tool. Put the dry-run
plan and the exact one-line command in the digest's **Blocked writes — for Kayleigh to run** block
and carry on with the rest of the run.

`counts`, `list`, `inci-input` and `write-research` are the rest of the unattended surface of the helper.
`write-research` writes research into `dossier_json` on rows that stay `pending` — that is the
deliverable, and it is not a status change. The pipeline side (NEX-840) is `nextbest inci-gap`
(read-only), `nextbest inci-spot-check` (no database) and **`nextbest load-inci`, the one
production write this routine makes unattended** (Kayleigh, 2026-09-23) — only on the checked gap
files, only through step 5b's gates.

## 🚨 Finish the digest before acting on anything

Research every lane you pulled, write the research back, and reply with the digest **before**
starting work on any individual finding. The digest is a single deliverable; a half-finished digest
plus an hour on one interesting card leaves the rest of the run with no record. This holds when
Kayleigh redirects mid-run: say you are finishing the digest first (it takes a minute), then pick up
her request.

## Preconditions

1. **`frontend/.env.prod` must exist.** It holds the production Supabase URL and service key.
   Every helper command in this routine passes `--env .env.prod` explicitly.
2. **If `frontend/.env.prod` is missing, STOP.** Reply saying the routine could not run and that
   the file needs copying from wherever the prod credentials live. **Never fall back to
   `.env.local`** — that is the local Supabase mirror, and researching it would burn agent time
   writing findings into the wrong database, invisible to production.
3. `--base-url https://www.nextbest.one` belongs to `apply` only, which this routine never runs
   unattended. No `--base-url` appears in any unattended command.
4. All commands run from `frontend/` of the main checkout (`cd /Users/kayleigh/dev/nextbest/frontend`).
5. `grep` is aliased to ugrep on this machine — use `/usr/bin/grep -a` or `rg`. Never wrap a helper
   command in `timeout` (macOS has none) and never pipe one through `tail` without capturing its
   exit code first (redirect to a file, then `echo "EXIT=$?"`); a masked exit code has produced a
   false "it worked" before.

## The six lanes

`alias_flag`, `new_product`, `duplicate_product`, `new_tag`, `new_brand`, `tag_alias_flag`.
**SKILL.md's lane-coverage table under "Score before trust" is the authority on which the routine
may pull** — as of 2026-09-18 every lane says yes, both new_tag and new_brand having been scored
against Kayleigh's own resolutions that day. **`tag_alias_flag` joined on 2026-10-05 (NEX-918)** and
was **scored on 2026-10-06**: keep / delete / reassign classes take class-level approval; a
`promote` row and any `confidence: low` row are still decided per row. If a row there ever says
otherwise, honour it and say so in the digest.

A `tag_alias_flag` card is one flagged TAG alias — a Reddit phrase filing posts under a concern,
skin-type, quality or ingredient tag the judge thinks is wrong — not a product alias. Write "the
phrase "<alias>" on <tag>", never a bare "alias".

Pull order and caps, oldest first:

| order | lane | cap | note |
|---|---|---|---|
| 1 | `alias_flag` | 100 | |
| 2 | `new_product` | 100 | raised from 40 on 2026-09-24 (Kayleigh) — the lane with the backlog |
| 3 | `duplicate_product` | 100 | usually empty; a pair is two products we already carry |
| 4 | `new_tag` | 100 | small lane |
| 5 | `tag_alias_flag` | 40 | NEX-918, added 2026-10-06; scored 2026-10-06 — promote and low-confidence rows per row |
| 6 | `new_brand` | **40** | SECOND WAVE — see below; brand cards are the heaviest (raised from 20 on 2026-09-24) |

**`new_brand` is pulled only AFTER `new_product`'s `write-research` has run.** A pending product
joins a brand's bundle only once its own dossier says `approve` with `researched_at`, so today's
product research is what makes a brand approvable. Pull it as a second wave, after step 5 for the
other lanes, then research and write it the same way.

## Steps

0. **Triage unmatched names (NEX-935) — runs FIRST, before the snapshot.** Discovery moved out of
   the pipeline into this routine (PR #943, merged 2026-10-07): it pulls the most-discussed Reddit
   names the matcher could not place and decides, name by name, whether to file or skip each.
   **Follow `routine-prompt.md` Step 0 (a–f) and SKILL.md "Step 0a" in the main checkout exactly**
   — they hold the commands, the triage agent prompt and the verdict → action table. In short:
   a. `unmatched --type product --limit 100` and `--type tag --limit 40` (`--env .env.prod`,
      `--out` into the run directory). Groups are (name, brand). A "could not find the function"
      error means the migration is missing: skip Step 0 with a digest line and carry on.
   b. `classify-generic` on the product file, then `skip --from-file --only-generic --reason
      "generic category word (NEX-564 check)" --by catalog-audit-routine --apply`.
   b2. `precheck-unmatched` on the product file (NEX-1166; read-only, through `prod-run.sh`, about
      100 seconds). Entries with `precheck.hold: true` (`rx_brand`, `open_twin`) stay out of the
      triage batches and go in the digest's `held:` count; `hold: false` is a hint the agents see.
   c. Triage agents over every non-generic, non-held name (~20 per batch, one brand's groups together, all in
      one message, opus, background) with SKILL.md's **unmatched triage agent prompt** verbatim, plus
      read-only `products.json` / `tags.json` the agents SEARCH with jq (never read whole).
   c2. **Consolidate before acting**: overlapping concepts must agree or both become `unclear`; a
      low-confidence verdict whose reason says the quotes contradict its target becomes `unclear`.
   d. Act per verdict. **Every product verdict of the day goes in ONE `propose-product --plan-file
      <run dir>/propose/plan.json --result-file … --routine` call (NEX-1166), never one call per
      brand**: a dry run first, read its result file, then the same line with `--apply`. The plan
      holds one `brands` entry per (brand, vertical): `new_sku` → a product with its `spellings`
      (`new_brand: true` when the brand isn't carried); `existing_spelling` → the same with
      `alias_of: <target_product_id>`. `generic` → `skip --name … [--brand …]`; `rx` → `skip
      --reason "Rx-only product"`; tags → ONE `propose-tag --routine` call for all `new_tag` +
      `existing_tag_spelling`; `unclear` → nothing. A `propose-*` exit 1 that refused every name
      is a per-name result, not a failure (read the refusals in the result file).
   e. `research-dossier --mechanical --proposal-id …` on the filed product (and brand-head) ids;
      write the ids to `triaged-ids-<lane>.txt`.
   f. **Mondays only:** the classified gap report (`unmatched --limit 1000 --quotes 0` →
      `classify-generic` → `unmatched --gap-report --classified`), plus the tag gap report.

1. **Before-snapshot.**

   ```
   cd /Users/kayleigh/dev/nextbest/frontend && npx -y tsx scripts/proposal-queue.ts counts --env .env.prod
   ```

   Keep the JSON line. It goes in the digest and is the baseline for any after-snapshot.

2. **Pull the first five lanes** (orders 1–5: every lane but `new_brand`), capped as above. Write the queue files into
   `/private/tmp/catalog-audit-<YYYY-MM-DD>/` (create it) and **state the paths you used** in the
   digest so a later walkthrough can find them. `--out` is REQUIRED on every `list`.

   ```
   cd /Users/kayleigh/dev/nextbest/frontend && npx -y tsx scripts/proposal-queue.ts list --lane <lane> --status pending --limit <cap> --out /private/tmp/catalog-audit-<date>/queue-<lane>.json --env .env.prod
   ```

   Record what each `list` prints — the precheck line, the SKU blocker breakdown, the category
   vocabulary line, and (default pulls only) `re-researchable (brand-struck no_attach)`. For
   `tag_alias_flag`, keep its `recommendations:` and `precheck:` lines (`judge target N | reassign
   refused N (<code> N …) | default promote collisions N (<code> N …)`, no_scope excluded). `list`
   excludes rows this skill already stamped, so each run walks forward through the backlog.
   **Also pull today's triage filings by id** (they are the newest rows, so the oldest-first pulls
   miss them): `list --lane new_product --status pending --ids-file triaged-ids-new_product.txt
   --out queue-new_product-triaged.json` and the same for `new_tag` (and `new_brand` in the second
   wave), minus ids the default file already holds. Their batches get SKILL.md's **triage hint
   addendum** appended to the lane prompt.
   **If every lane comes back with `count: 0`, skip ahead to step 6b (the buy-link lanes). Stop
   with a one-line digest only if those are empty too.**

3. **Batch and dispatch.** Split each lane's `cards` into batches of ~20, each its own JSON file
   (a `new_tag` batch keeps the file's `categories_by_vertical`). Then one `Agent` call per batch,
   **all in a single message** so they run concurrently: `subagent_type: "general-purpose"`,
   `model: "opus"` (fall back to `"sonnet"` if an Opus rate limit is reported),
   `run_in_background: true`. Give each agent its batch file path, a distinct output path, and the
   matching lane prompt from SKILL.md **verbatim**. Wait for every agent to finish.

   `new_brand` agents also need a brands file — write it first with a read-only query against
   production and put the path in the prompt (the SKILL.md step names the query).

   **`tag_alias_flag` agents (NEX-918)** get the **tag_alias_flag agent prompt** from SKILL.md
   verbatim, plus:
   - **a read-only tags file** — write SKILL.md Step 1's `tags.json` query (every tag's id, name,
     slug, type and aliases; `SELECT` only) into the run directory and put its path in the prompt;
   - **`categories_by_vertical` kept in every batch file** — a promote agent chooses its scope from
     `categories_by_vertical[card.vertical_id]` exactly like a `new_tag` agent. A card whose vertical
     has no entry cannot be promoted by an agent; say so in the digest.
   - **reddit.com is not reachable** (403 on WebFetch, curl and the browser tools). The agents read
     each sample thread from `sample_threads[i].stored` on the card (stored title, body cut at 2,500
     characters, up to 8 comments using the phrase; `null` = not stored), may cite a thread's `url`
     once they have read its `stored` text, and say in `reason` what the posts use the phrase for.

   Tell each agent to write its findings file after every 3–4 cards and to use a helper-script
   filename containing its batch number (on 2026-09-16 two agents stalled with nothing saved, and
   two shared one script name and overwrote each other's output).

   **INCI agents, in the same message (NEX-840).** A product with no INCI list shows no ingredient
   chips. Follow SKILL.md Step 1's INCI section exactly:

   ```
   cd /Users/kayleigh/dev/nextbest/frontend && npx -y tsx scripts/proposal-queue.ts inci-input --queue /private/tmp/catalog-audit-<date>/queue-new_product.json --out /private/tmp/catalog-audit-<date>/inci --batch-size 10
   cd /Users/kayleigh/dev/nextbest && railway run --service nextbest -- pipeline/.venv/bin/python -m nextbest inci-gap --write-batches /private/tmp/catalog-audit-<date>/inci-gap --batch-size 10
   ```

   The second command is read-only against production; record the coverage and `overdue` lines it
   prints. Then one agent per `inci_input_NN.json` and per `inci_gap_*_input.json`, each with
   SKILL.md's **INCI agent prompt** verbatim, 10 products per agent — the batch size the blind
   accuracy runs measured. Each writes beside its input, `_input` → `_output`
   (`inci/inci_output_01.json`, `inci-gap/inci_gap_<stamp>_batch_01_output.json`). Do not fold INCI
   work into the verdict agents.

4. **Consolidate, validate, and run the within-lane duplicate pass.** Merge each lane's batch
   outputs into one `findings-<lane>.json`. Check exactly one finding per `card_id`, no extras or
   duplicates. **Every finding whose `recommendation` is not `undecided` must carry at least one
   citation URL** — downgrade any that does not to `undecided` with `undecided_reason: "no citable
   source"`, because `write-research` aborts the entire run on the first uncited one.
   **`tag_alias_flag` downgrades** (SKILL.md Step 2 is the authority): a `promote` without
   `tag_kind` or a `reassign` without `target_tag_slug` / `target_tag_id` → `undecided:no_source`;
   a `promote` without `categories` + `categories_mode` → `undecided:needs_category_scope`; a
   reassign onto a tag of another `type` than the card's `tag_type` →
   `undecided:cross_type_target`. `name` / `slug` / `move_alias_ids` / `target_tag_*` on the wrong
   recommendation, and `override` / `cross_type` on any finding, abort the file — drop them. Then run the
   within-lane duplicate pass exactly as SKILL.md Step 2 describes, and report its count in the form
   that section requires — a single-batch lane says so rather than reporting a bare 0.

5. **Write the research back**, per lane. Record the `written N / skipped M (not pending) /
   needs_enrichment K` line from each — all three numbers go in the digest.

   For `new_product`, add `--inci` with the queue's INCI agent outputs, comma-separated
   (`--inci /private/tmp/catalog-audit-<date>/inci/inci_output_01.json,…`). Record its
   `inci: attached N` line. The lists ride on the proposals and are written when Kayleigh approves.

5b. **Load the gap-queue lists (NEX-840)**, following SKILL.md Step 1's three gates exactly and
   stopping on the first non-zero exit:

   ```
   cd /Users/kayleigh/dev/nextbest && pipeline/.venv/bin/python -m nextbest inci-spot-check /private/tmp/catalog-audit-<date>/inci-gap/*_output.json --out /private/tmp/catalog-audit-<date>/inci-gap/checked
   cd /Users/kayleigh/dev/nextbest && railway run --service nextbest -- pipeline/.venv/bin/python -m nextbest load-inci /private/tmp/catalog-audit-<date>/inci-gap/checked/*_checked.json
   cd /Users/kayleigh/dev/nextbest && railway run --service nextbest -- pipeline/.venv/bin/python -m nextbest load-inci /private/tmp/catalog-audit-<date>/inci-gap/checked/*_checked.json --apply --coverage
   ```

   - Run the dry run and read its plan BEFORE the apply. **If the chip-row `delete` count is not 0,
     do not apply** — report the plan in the digest. (`protected (other source)` above 0 is normal.)
   - Load only files `inci-spot-check` wrote (`*_checked.json`) — never an agent's raw output.
   - If the spot check keeps no rows, there is nothing to load; say so.
   - Record the spot check's summary line, its `repeat drops:` line and every `REPEAT` line, and
     the apply's `--coverage` output.

6. **Second wave: `new_brand`.** Now pull it (cap 40), research it, validate it and write it back,
   exactly as steps 2–5 (5b is not repeated: the gap queue is loaded once per run).

6b. **Buy-link lanes (NEX-907): `link_queue` and `live_links`, 40 each.** Follow SKILL.md's
   "Retailer-link lanes (NEX-907)" section exactly; it holds the commands, the PostHog clicks query,
   both agent prompts, and the write-back. The helper is `scripts/link-queue.ts` (NOT
   proposal-queue.ts). The unattended part is `list` and `write-research` only; **never `apply`**.
   - `live_links` needs `clicks.json` from the PostHog `execute-sql` query first. If PostHog is
     unreachable or the query returns 0 rows, skip `live_links` (the helper refuses an empty file)
     and say so in the digest. Still run `link_queue`.
   - **Exit 3 = the NEX-907 migration is not on this database.** Skip both link lanes and put one
     line in the digest. Any other non-zero exit from `link-queue.ts` stops the link lanes only, not
     the taxonomy lanes already written; report the command and error.
   - Whether a link lane gets class-level approve in the walkthrough is decided by SKILL.md's
     "Score before trust" table, not by this file. A lane marked scored gets class-level approve;
     a lane not yet scored gets per-row decisions only. Kayleigh marked both scored on 2026-09-30
     (PR #879).
   - Dispatch the link agents in one message, batches of ~20, like step 3.
   - **Run `stylevana-feed-titles` before batching, every run** (SKILL.md, Step 0 of that section).
     It was skipped silently on 2026-10-16 and 10-19 after a permissions denial. Since #1054,
     `write-research` takes `--cards <the list file>` and refuses, writing nothing, when a Stylevana
     card on it has no `feed`. A denied or skipped step is not a failure: run it. Pass
     `--feed-unavailable "<error>"` only when the step ran and failed with that error.

6c. **Auto-approve clear-cut new products (NEX-936).** Runs after every `write-research` above.
   First check it is deployed: `grep -c "cmdAutoApprove" /Users/kayleigh/dev/nextbest/frontend/scripts/proposal-queue.ts`.
   **0 means the PR is not on main yet:
   skip this step and put `auto-approve: not deployed yet` in the digest.** Otherwise follow
   routine-prompt.md step 5e exactly:
   ```bash
   cd /Users/kayleigh/dev/nextbest/frontend && npx -y tsx scripts/proposal-queue.ts auto-approve --base-url https://www.nextbest.one --env .env.prod --ledger /private/tmp/catalog-audit-<date>/auto-approve.ledger.json
   cd /Users/kayleigh/dev/nextbest/frontend && npx -y tsx scripts/proposal-queue.ts auto-approve --base-url https://www.nextbest.one --env .env.prod --ledger /private/tmp/catalog-audit-<date>/auto-approve.ledger.json --apply
   ```
   Read the dry run first; a non-zero exit skips `--apply`. Keep both outputs: the summary line
   (`qualifying N`), every `refused <code> <n>` line, and every `Brand · Name — revert: …` line go in
   the digest verbatim. If the permission classifier blocks `--apply`, it is a **Blocked writes**
   entry like any other, and the products go under "Would add automatically". A `disabled` line
   (the off switch, `CATALOG_AUDIT_AUTO_APPROVE` in `frontend/.env.prod`) is fine: report it as is.

7. **Read back what is now decidable**, per lane, with `--researched-only`, and group by
   `agent.decision_class` for the digest's class counts. This includes rows earlier runs researched
   and nobody has actioned yet — that backlog is exactly what the digest is for.

8. **Reply with the digest.** No Linear comment.

## What the digest must carry, beyond the class counts

SKILL.md Step 3 has the template. The parts that are easy to get wrong:

- **Lead with triage (NEX-935).** Right under the header: `triaged: N products / M tags → filed X /
  merge Y / junk Z / Rx W · unclear U · refused R` (or `triage — skipped: <reason>`), then the
  **New from Reddit** report exactly as routine-prompt.md's digest template shows it: New brands,
  New products (filed / **refused** with the reason in plain words), Spellings of products we carry
  (→ our product), New tags (low confidence bolded), Spellings of tags we carry (grouped by target).
  Kayleigh asked to see every new product, brand and tag here before she approves anything.
- **Added automatically (NEX-936) — right after the New from Reddit report, every run.** Heading
  `### Added automatically (N)`, then one bullet per product step 6c approved, the
  `Brand · Name — revert: …` line copied verbatim from the command's output, then the dry run's
  `qualifying N` line and its `refused <code> <n>` lines so she can see why the rest were held.
  `N = 0` still gets the block (one line: "nothing qualified" plus the refusal lines). A dry-run-only
  day (blocked or failed `--apply`) heads it **Would add automatically** with no revert lines. If
  step 6c was skipped, the block is the one skip line (`not deployed yet` / `disabled …`).
- **Mondays: the Weekly gap report** block before Buy links, pasted unedited.
- **Blocked writes — for Kayleigh to run:** every production write the classifier blocked, with
  its dry-run plan and the one-line command. Omit the block when empty.

- **`new_brand`: say what an approve would CREATE** — per approvable brand, its aliases, then each
  sendable SKU as `name · category · attach N · aliases` with struck spellings marked. A bare count
  is unreadable as a result.
- **Never report a single `blocked N` for SKUs.** `attach_zero` (nobody mentions the product) and
  `no_attach` (our own research struck every alias — self-inflicted, and re-researchable once) are
  opposite failures; report them separately, and the two `undecided:no_approvable_sku` lines keyed
  on them.
- **`new_tag`: show the name that would be created** when house casing moves it
  (`precheck.created_name`), with the proposed spelling beside it.
- **`tag_alias_flag` (NEX-918): list every researched row** as a plain-language bullet — `"<alias>"
  currently files posts under <tag>; recommended: …; approving …` with its citation — each row moves
  posts between named tags. Carry the `precheck:` line (judge target / reassign refused by code / default
  promote collisions by code). SKILL.md Step 3's template has the block.
- **`undecided` is a finding, not a failure**, and `needs_enrichment` is not an error.
- **No single accuracy number, ever.** Counts per decision class; the classes speak for themselves.
- **Report raw numerator and denominator**, never a bare rate.
- **INCI (NEX-840):** `inci: attached N` on the new_product write-back; how many INCI rows came back
  null, with the agents' reasons; `inci-gap`'s coverage and `overdue` lines before the load; the
  spot check's `pass / fail / unreachable / unresolved` line with every dropped row and why, and
  **every `REPEAT` line as a headline** — a product dropped on 2+ runs, which research will not
  clear; ask Kayleigh per SKILL.md Step 1 whether to load it by hand or record it null; the
  load's written counts and the `--coverage` output after it. Overdue > 0 after the load is the
  headline, not a footnote.
- **Buy links (NEX-907):** use SKILL.md's "Buy links" digest block. Give verdict counts per lane;
  list every `wrong_sku`/`dead` live link on its own line (product, retailer, current link,
  evidence, proposed fix). Report live_links `coverage` as `clicked_links_audited_within_window /
  clicked_links`, and the queue's `total_pending`.
- **Buy links found by research (NEX-919):** on new_product and new_brand, the line
  `approvable with no buy link N → link found M`, copied from what `list` prints (SKILL.md Step 3) —
  never counted by hand. If `list` does not print it yet (NEX-919 not merged), say so instead.
- **`precheck-blocked` is a queue-health signal** — break it down by failing gate, since which gate
  dominates says what would unblock the most rows.

## When Kayleigh is present

Only if she replies in this session. Then run SKILL.md's **Present mode** walkthrough: one lane per
walkthrough, several decision classes per message, each headed by its three plain-language sentences
from SKILL.md's tables, each closed by its own yes/no line, with one combined "N decisions" prompt at
the bottom. Then wait.

Before building any `decisions.json`, **run the read-back duplicate pass over
`researched-<lane>.json`** that SKILL.md Step 4 requires — the whole stamped backlog, not just
today's findings. Two approvals of the same thing from different days is exactly what it catches.

On her explicit approval of a **named** class: build `decisions.json` for that class from the cards'
`agent` blocks, run `apply --dry-run` and show the printed request list, then `apply --group <class>`
with `--base-url https://www.nextbest.one --env .env.prod`, then report the ledger summary
(`ok / noop / skipped / failed`, every skipped and failed row with its reason, and the caveat "a
failed row may still have been consumed — check the row before retrying"). Then the next class.

- **A `delete` class goes through the APPROVE route** (`delete_product_alias`; on tag_alias_flag
  `delete_tag_alias`), so approving it is an
  approve, not a reject. If auto mode blocks that production call, ask Kayleigh to allow it or print
  the command — never work around it.
- **`tag_alias_flag` is presented by class, every row still shown** — scored 2026-10-06, so a
  keep / delete / reassign class gets one yes/no. A `promote` row and any `confidence: low` row still
  end with their own question. Per SKILL.md's Present mode, each row shows what the phrase does today,
  what approving changes, the judge's reasoning, two or three sample thread titles with URLs, and the
  citation. A cross-type reassign is sent only with her override's `cross_type: true`.
- **A row with no buy link, or a wrong one, gets its listing found IN THE SESSION before its
  yes/no** (Kayleigh, 2026-10-07): open the listing in the built-in browser, read title / seller /
  size / stock off the page, record it (`write-research` with `buy_links` / `sku_buy_links`, or
  `override.amazon` / `override.<key>_url` on a new_product), then ask with the listing shown.
  Never offer "hold until a research pass" — nothing re-researches a stamped row. Only if no listing
  checks out, say so and offer approve-linkless or leave pending.
- **An `ORPHAN BRAND` line is reported to her verbatim and never auto-fixed.**
- **A `duplicate_product` merge sends no request** — print the `merge-products` dry-run and apply
  commands and record the row as `manual`.
- A class she did not name is untouched: not held, not rejected, still pending for `/admin/taxonomy`.
- At the end, take a `counts` after-snapshot and report it beside the before, with the promote
  narration (an alias_flag `promote` creates a NEW pending `new_product` row, so that count
  *rises*; a tag_alias_flag promote creates its tag directly and opens no proposal).
- **INCI gap lists are loaded by the unattended run itself** (step 5b). If it stopped at a gate,
  show her the plan it stopped on and ask before re-running.

## Failure handling

- **Any helper command exiting non-zero: stop.** Do not run the next command, do not apply anything.
  Put the command and its error in the digest and reply — a run that stopped early with a stated
  reason is a finding; a silent partial run is not.
- **An agent batch that fails or returns unusable JSON:** consolidate the batches that succeeded, run
  `write-research` on those, and list the failed batch's `card_id`s in the digest under
  `unresearched` with the reason. Never invent findings for them.
- **A `write-research` abort on validation:** fix the findings file (downgrade the uncited findings
  to `undecided`) and re-run it. Do not pass a hand-edited recommendation.
- **Do not spin up investigations.** If a finding turns into work — a detector looks wrong, a brand
  is mis-modelled, the queue has a structural problem — say so in one line and, if it matters,
  `spawn_task` it. This routine researches rows; it never fixes the code emitting them.