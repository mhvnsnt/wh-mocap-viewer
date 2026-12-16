# HANDOFF — wh-mocap-viewer

**Last updated: 2026-11-22 (America/New_York).**
**Repo:** `mhvnsnt/wh-mocap-viewer` (PUBLIC), default branch `main`.
**Purpose of this file:** any agent that picks up work here reads this FIRST, then the linked docs. It states what we've done, where we're at, and what we're working toward — so the owner can say "go to this repo, pick up the work" and you just know. Update this file in the same PR whenever the state changes (add, don't delete).

## 1. What this repo is

The stick-figure mocap viewer for Western Heart — test fighting-game animations on the little blue and orange guys (white grid, shadows, thrower cyan / victim orange). It plays real source clip data. No build step, no dependencies: `index.html` + `viewer.js` + `viewer.css`.

Live viewer: https://mhvnsnt.github.io/wh-mocap-viewer/ — open it on a phone or desktop; it loads clips from `clips/` and renders them. It is the quick-look tool for the moveset work: before a clip goes into the game, it gets watched here first. The viewer is how the Pantera throw problem (victim thrown on camera, real paired throw never playing) gets seen and checked.

## 2. Where we're at

### DONE
- **Viewer built and live:** `index.html`, `viewer.js`, `viewer.css`, `clips/`, `renders/`, `tools/`, `docs/`. Live at the GitHub Pages URL above.
- **Lane B render tools merged (2026-11-20, PR #2):** `tools/` render tooling landed.
- **Blank-canvas fix merged (2026-11-21, PR #3):** the viewer shipped broken — nothing rendered — because one line read `maxTorsoPitchDeg` from the wrong place (`v.diag.*` instead of flat). Fix commit `aa9b3bc` reads the manifest value flat; merge commit `1626589` (2026-11-21).

### IN PROGRESS
- **Live page check still pending (as of 2026-11-22).** The fix is merged, but it is NOT handed back until it is seen playing in a real browser. Next step: open the live URL in a real browser, watch a clip play, own-eyes confirm the canvas renders — then report it fixed. Never merge or claim "fixed" blind.
- **No open PRs, no releases** as of 2026-11-22. Last push 2026-11-21 02:40 UTC (the PR #3 merge).

### BLOCKED
- **Nothing recorded as blocked in the repo state read 2026-11-22.** The only open item is the pending live check (above) — that is verification owed, not a blocker. If the live page still fails, the exact failure is the next fact to record, then route-switch from there.

## 3. What we're working toward

**The goal:** a viewer the owner trusts — open the link on his phone, pick a clip, watch the thrower and victim move exactly as the source data says, and know at a glance whether a move is right before it goes into Western Heart.

**The bar (owner):** VERIFY-FIX-BEFORE-CLAIMING-FIXED — compare the same before-and-after view with your own eyes before reporting a fix. A viewer that renders nothing is not a viewer; done means seen playing in a real browser, not merged.

**In order:** (1) live-page check of the PR #3 fix, own-eyes; (2) keep the clip set current with the moveset work (Pantera clips, throw pairs); (3) any viewer gaps found while watching get logged as viewer work, not silently worked around.

## 4. Standing rules that apply here

- **Branch → PR → merge, always.** Never push to main directly. Add-only, zero-conflict PRs, no force pushes.
- **Checkpoint-and-save law:** CHECKPOINT.md first, update after every step; the repo is the save; resume, never restart.
- **No-temp-storage law:** nothing in /tmp or any wipeable location, ever. Everything goes straight into the repo or a durable folder the second it exists.
- **Verify-fix-before-claiming-fixed:** compare the same before and after view with your own eyes before reporting anything fixed. Never merge blind, never hand back unverified.
- **Real-source-only:** the viewer plays REAL source clip data — no hand-tooled animation standing in for source clips.
- **No-gaps / solve-it law:** a gap or block is never the end of the work — route-switch until it's done or every reasonable route is exhausted with exact errors recorded.
- **Phone-only:** the owner opens the live link on his phone. The viewer must work there, with no setup steps for him.

## 5. Key files and paths

| What | Where |
|---|---|
| Viewer (start here) | `index.html`, `viewer.js`, `viewer.css` |
| Live viewer | https://mhvnsnt.github.io/wh-mocap-viewer/ |
| Clips (real source clip data) | `clips/` |
| Renders | `renders/` |
| Render tools | `tools/` |
| Docs | `docs/`, `README.md` |
| Merged PRs | #2 (lane B render tools, 2026-11-20), #3 (blank-canvas fix, 2026-11-21) |

There are no open PRs and no releases in this repo.

## 6. Open decisions needing the owner

- **No owner decision is recorded as open in this repo's state.** The live-page check is verification work, not a decision for him. If the live check fails, the failure and the fix options come back to him plainly — lanes don't decide that.
- **Clip-set priorities** (which moves get watched/tested first) follow the Western Heart moveset work; the owner sets that order there, not here.

## 7. How to pick up

1. Read this HANDOFF.md first, then `README.md` and `docs/`.
2. FIRST job: the live-page check. Open https://mhvnsnt.github.io/wh-mocap-viewer/ in a real browser, play a clip, confirm with your own eyes that the canvas renders and the two fighters move. Report what you actually saw.
3. Never claim the viewer fixed until that check passes. If it fails, record the exact failure and route-switch.
4. Resume from the stated next step — never restart, never re-derive finished work.
5. Land work branch → PR → merge, add-only. Update this HANDOFF.md in the same PR when the state changes.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->
