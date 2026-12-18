# Build session record — Midnight Tea Stall

Honest note: this file is the builder's contemporaneous build log, kept with
the source as the bounty requires transcripts of the sessions that built the
entry. The full AI coding-agent session transcript bundle is produced at
submission time with the official make.fun kit CLI from the agent harness's
own session logs (unchanged), and uploaded with the entry. Nothing here is a
reconstruction of that log.

## 2026-12-18 morning build (Asia/Shanghai)

- 08:05 Scheduled build session started after the bounty opened at
  2026-12-18 08:00 CST (2026-12-18T00:00:00Z), deadline 2026-12-19 08:00 CST.
- Read the prep brief written the night before and re-checked the live bounty
  page https://make.fun/bounty/best-card-game-20261218-0000 — rules matched
  the brief: $100 USDC, 50 paid places, static offline desktop-browser card
  game, screenshots must show title screen, table with player's and
  opponent's hands, readable card values/suits or costs, visible score or
  life total, and win + loss screens; public GitHub repo (created after
  opening) or source bundle, OSI license, root main.ts on Node 22,
  vendor/makefun-game.ts copied unchanged from the kit, game/ static files,
  3–4 screenshots, AI session transcripts; original idea/art/sounds/names;
  at most 10 submissions/day, 20 total, last one counts.
- Concept kept from the brief: 《午夜茶摊》 Midnight Tea Stall — night-market
  tea-stall card duel. Decisions made while building:
  - English-first UI with Chinese accents, because judging is screenshot-based.
  - One self-contained `game/index.html` (inline CSS/JS, emoji/CSS art,
    WebAudio beeps) so it plays offline with zero network requests.
  - Core loop: 6 customers, each craves a flavor; player picks up to 3 of 5
    cards; score = power + 3 per craving match + 4 per same-flavor pair;
    Signature Star doubles the best card; Chili Prank cuts the rival cup by
    4; winner banks full cup score as Popularity, loser banks half; higher
    Popularity after 6 customers wins. Opponent (Rival Fox) hand is shown
    face-up so screenshots show both hands with readable values.
  - Keyboard (1–5, Enter, R) plus mouse, per the brief.
  - Deterministic `?scene=table|win|lose` staging in the same page code so
    screenshots are real renders of the game's own code at 1280×720.
- Wrote `game/index.html`, rendered 4 screenshots with headless Chrome
  (01-title, 02-table, 03-win, 04-lose), inspected them, and fixed: cost
  badge overlapping the flavor label, card description overlapping the POW
  value, selected cards covering the message line, title-screen help text
  clipped at the bottom, long flavor names clipped on small opponent cards.
- Play-tested the full loop with puppeteer-core driving headless Chrome:
  started a game (seed 42), picked 3 cards and served for all 6 customers,
  reached the end screen (71–90 loss with naive first-3 picks), no page
  errors. The fox AI picks its best 3-card cup with slight randomness.
- Wrote root `main.ts` (Node 22: copies game/ + screenshots/ to out/, writes
  dossier.json), MIT `LICENSE` with SPDX identifier line, and `README.md`.
- Nothing was submitted and no GitHub repository was created in this session:
  the owner reviews first, then the repo is created (after opening, as
  required), pushed, and the entry submitted the same evening.

## 2026-12-18 morning optimization pass (owner asked for another polish round)

- Visuals: striped stall awning + scalloped edge, string lights, moon,
  night-market skyline silhouette with lit windows behind the table;
  per-flavor card colors (taro purple, matcha green, strawberry pink, …),
  craving-matching cards get a pink ring so the +3 reads at a glance,
  selected cards get a ✓ badge; fixed card description overlapping the POW
  value; lanterns moved clear of the score plates; 6-customer progress dots.
- Gameplay depth, still one-sentence rules: the six cravings are a shuffled
  queue and the **next customer's craving is always shown** (save-a-card
  decisions), three of a flavor scores a **+8 trio** on top of pairs, and
  winning a cup by 10+ earns a **+5 tip**. Fox AI uses the same scoring.
- README rules updated to match. Screenshots to be re-rendered from the
  updated page (`?scene=table|win|lose`) before submission.

## 2026-12-18 optimization finish (owner approved local run)

- Owner explicitly approved running the game directory's files locally.
- Headless Chrome play-tested the optimized build end to end: title ->
  6 customers (keys 1/2/3 + Enter each round) -> end screen, no page or
  console errors (final run 87-83 win; an earlier run 104-103 win).
- Fixed screenshot overlaps found in the new renders: opponent card name
  vs POW value, selected cards vs message line, serve button clipped at
  720p. Re-rendered all 4 screenshots from the updated page
  (01-title, 02-table with next-craving preview + progress dots, 03-win,
  04-lose) at 1280x720, then palette-quantized each PNG to under the
  kit's 256 KiB per-screenshot cap (133-167 KiB each).
- Downloaded the official kit from https://make.fun/c/best-card-game-20261218-0000/kit
  and copied starter/vendor/makefun-game.ts byte for byte into
  vendor/makefun-game.ts (sha256 dc671875...6129, verified identical).
- main.ts now follows the kit starter: imports buildDossier from
  vendor/makefun-game.ts and writes dossier.json with it. Verified locally
  with MAKEFUN_OUTPUT_DIR: dossier.json written, no refusals.
- Packed midnight-tea-stall-source.zip (game/, main.ts, LICENSE, README,
  screenshots/, transcripts/, vendor/).
- Still not submitted and no GitHub repository created: owner reviews
  tonight and approves before submission. Deadline 2026-12-19 08:00 CST.

## 2026-12-18 lantern / top-background polish (owner feedback)

- Owner feedback: lanterns still crude, top background felt spliced/cut,
  check everything else. Owner had already approved running this
  directory's files locally.
- Lanterns rebuilt as structured pieces: hanging string, gold top/bottom
  caps, ribbed glowing body (radial core + vertical rib stripes + inner
  shading), circled 福 medallion, beaded tassel, soft halo, gentle sway;
  two sizes, lower pair dimmer for depth.
- Top background unified: awning stripes now shaded like fabric folds with
  a soft shadow gradient fading into the sky (no hard cut line), scalloped
  valance kept; string lights redrawn as three sagging SVG wires with
  hanging colored bulbs and halos; sky gradient deepened with warm side
  glows and vignette; moon smaller/softer with craters, moved clear of the
  bulbs; skyline blurred, faded in with a mask, windows sparser; warm
  floor glow at the bottom; stars sparser and faded toward the bottom.
- Full check fixes: CUSTOMER label and score plates got dark blurred
  backing pills so string lights no longer strike through text; card
  description no longer runs under the POW value (Chili desc shortened to
  "Steals 4 ★"); suit labels centered clear of cost/✓ badges (incl. small
  opponent cards); message line no longer covered by selected cards;
  SERVE button fully inside 720p again after spacing rebalance; title fan
  cards no longer overlap the start button; win-screen confetti now falls
  behind the title/scores.
- Re-play-tested headless (playwright-core + chrome-headless-shell):
  full 6-customer loop to the end screen, no page/console errors
  (final run 119-75 win with naive first-3 picks).
- Re-rendered all 4 screenshots at 1280x720 and palette-quantized each
  under the kit's 256 KiB cap. Re-packed midnight-tea-stall-source.zip.
- Still not submitted, no GitHub repository created: owner reviews and
  approves first. Deadline 2026-12-19 08:00 CST.

## 2026-12-18 02:31 CST — top band removed, palace lanterns (jj annotated feedback)
- jj annotated the title screenshot: the full-width string-light wire layer
  cut across the top like a hard band, pressing over the lanterns and sign;
  also asked for a different lantern style, explicitly not the hanging-rope
  round lantern. Follow-up: change must be clearly visible, not a tweak.
- Removed the string-lights layer entirely (HTML/CSS/JS), removed the dark
  gradient band under the awning, softened the awning shadow. No horizontal
  wire/band remains across the top; moon moved clear of the sign.
- Lanterns redesigned as palace lanterns (宫灯): gold finial bead, pagoda
  roof, hexagonal paneled body with vertical ribs and gold top/bottom bands,
  diamond 茶 plaque (was round 福 medallion), trapezoid base and fringe.
  No hanging rope, no sway. Removed the two top-middle lanterns that sat on
  the sign; four lanterns remain (large pair mid-height, smaller dim pair
  lower), none occluded by any layer.
- Compared new title/table renders against the previous screenshots before
  accepting: top band gone, lantern silhouette/style unmistakably different.
- Headless playtest (playwright-core + chrome-headless-shell): full 6 rounds
  to the end screen, no page/console errors (blind 1-2-3 picks lost 47-130).
- Re-rendered 4 screenshots at 1280x720, palette-quantized to 144-176 KB
  each (under the 256 KiB cap), visually checked all four.
- Source bundle re-zipped. Not submitted, no repo created; awaiting jj review.
- jj rejected the palace lanterns too: asked for another lantern style that
  fits the overall art style and theme (cartoon, rounded, cream cards,
  red/white awning, deep-purple night, warm light, night-market tea stall).
  Neither the hanging-rope round lantern nor the palace lantern to return.
- Lanterns redesigned as glowing bubble-tea cup lanterns (inline SVG):
  cream dome lid, red rim band echoing the awning, warm amber tea gradient
  body with foam wave, dark pearls clustered at the bottom, round cream
  茶 label, pink striped straw, blush cheeks, sparkle stars, soft halo.
  Rounded cartoon outlines matching the cards; no rope, no palace elements.
  Four lanterns, larger brighter pair upper, smaller dimmer pair lower,
  none occluded. Compared against palace-lantern screenshots: silhouette
  and style unmistakably different, on-theme.
- Headless playtest (playwright-core + chrome-headless-shell): full 6 rounds
  to the end screen, no page/console errors (blind 1-2-3 picks lost 82-94).
- Re-rendered 4 screenshots at 1280x720, palette-quantized to 143-175 KB
  each (under the 256 KiB cap), visually checked all four.
- Source bundle re-zipped. Not submitted, no repo created; awaiting jj review.

## 2026-12-18 10:38 CST — two display bugs fixed (jj, table screenshot)
- Bug 1: chef avatar in the top-right "You" plate overflowed its circular
  frame (34px ZWJ emoji in a 50px circle, no clipping). Fixed: avatar gets
  overflow:hidden + flex:none + line-height:1, chef emoji reduced to 27px
  (fox 32px); verified in the re-rendered table screenshot and a zoom crop —
  chef fully inside the ring.
- Bug 2: Signature Star description "Doubles best card" wrapped to 3 lines
  and ran past the card bottom (desc column was only ~54px wide). Fixed:
  desc font 11.5px, right padding 60px→54px, capped at 2 lines
  (max-height 28px, overflow hidden), and desc copy shortened everywhere
  (deck + title fan + table scene): "Doubles best card"→"Doubles best",
  "<flavor> flavor"→"Craving +3", "Steals 4 ★"→"Steals 4" (star touched POW).
- Checked all card types incl. worst case (Strawberry/Coconut/Pudding Legend,
  Signature, Chili) via DOM geometry + render: every desc ≤2 lines, inside
  the card, text clear of the POW value.
- Headless playtest (playwright-core + chrome-headless-shell): full 6 rounds
  to the end screen, no page/console errors (blind 1-2-3 picks lost 80-93).
- Re-rendered 4 screenshots at 1280x720, palette-quantized 143-173 KB each
  (under the 256 KiB cap), visually checked title + table.
- Source bundle re-zipped. Not submitted, no repo created; awaiting jj review.
