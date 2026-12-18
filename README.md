# Midnight Tea Stall （午夜茶摊）

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/miloouu229-gif/midnight-tea-stall/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/miloouu229-gif/midnight-tea-stall/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A neon night-market card duel for the make.fun bounty
["Make the best card game"](https://make.fun/bounty/best-card-game-20261218-0000).
Original idea, art (CSS/emoji), sounds (WebAudio) and names — no commercial game copied.

![Title screen](screenshots/01-title.png)
![The table](screenshots/02-table.png)

## Play

Open `game/index.html` in a desktop browser. It plays fully offline from its
own files — no network requests, no build step.

You and the rival fox run tea stalls. Six customers step up, each craving one
flavor (Pearl 🧋, Coconut 🥥, Pudding 🍮, Taro 🍠, Matcha 🍵, Strawberry 🍓):

1. Pick **up to 3 cards** from your 5-card hand to build a cup.
2. Cup score = card power **+3** per card matching the craving **+4** per same-flavor
   pair, **+8** more for a three-of-a-flavor trio.
3. **★ Signature Star** doubles your best card. **🌶 Chili Prank** cuts the rival cup by 4.
4. Higher cup wins the customer and banks its full score as **Popularity ★**;
   the loser banks half. Win by 10+ and the customer adds a **+5 tip**.
   The **next customer's craving** is always shown, so saving the right card
   for the next round is part of the game. Most Popularity after 6 customers
   rules the night market.

Controls: mouse click, or keys **1–5** to pick, **Enter** to serve, **R** to restart.

## Layout

- `game/index.html` — the whole game (static, offline)
- `screenshots/` — 4 real renders: title, table (both hands, readable values,
  scores), win screen, loss screen
- `main.ts` — Node 22 entry builder; copies `game/` + `screenshots/` to `out/`
  and writes `out/dossier.json`
- `vendor/makefun-game.ts` — copied unchanged from the official make.fun kit
- `transcripts/` — build session record
- `LICENSE` — MIT (OSI-approved)

## Run the builder

```sh
node main.ts   # Node 22.18+
```
