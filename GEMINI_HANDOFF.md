# Gemini Handoff: Raven Royale Live UI Reference

## Use this repository as the visual source of truth

Repository: `https://github.com/RavenKNG/raven-royale-live-reference`

Every image in `images/` is a screenshot from the deployed public site, `https://ravenroyale.com`, captured on 2026-12-01 through live guest Practice or Spectate flows. They are not local mockups, QA fixtures, redesign concepts, or generated art.

Read `README.md` first, then inspect each image below at full resolution. The images are ordinary JPEG files in the repository, with no Git LFS, authentication, local-file path, or expiring link requirement.

## Image manifest

| File | Actual live state | Required visual meaning |
| --- | --- | --- |
| [`01-live-home-desktop.jpg`](images/01-live-home-desktop.jpg) | Public signed-out lobby | Play, Custom, Practice, tables, online users, guest status, and sign-in. |
| [`live-custom-setup.jpg`](images/live-custom-setup.jpg) | Custom Game dialog | Privacy, preset, target, timer, optional rules, bots, spectators, Create Table. |
| [`02-live-practice-after-click.jpg`](images/02-live-practice-after-click.jpg) | Practice table entry | Four-seat table, private local hand, current turn, chat, score. |
| [`live-practice-01-bidding.jpg`](images/live-practice-01-bidding.jpg) | Local bidding turn | Pass, legal bid range/paging, countdown, hand, and seat context. |
| [`live-practice-02-after-auction.jpg`](images/live-practice-02-after-auction.jpg) | Nest exchange starts | Auction winner has an expanded hand and must discard five cards. |
| [`live-practice-03-discard-selected.jpg`](images/live-practice-03-discard-selected.jpg) | Five discards selected | Selection feedback, required count, and Confirm Discard. |
| [`live-practice-04-trump-selection.jpg`](images/live-practice-04-trump-selection.jpg) | Declare Trump | The real live trump-choice controls. |
| [`live-practice-05-trump-confirmed.jpg`](images/live-practice-05-trump-confirmed.jpg) | Trump confirmed | Persistent trump indicator during play. |
| [`live-practice-06-playing-card.jpg`](images/live-practice-06-playing-card.jpg) | Local card-play turn | Turn owner, trump, open trick area, seats, scores, local hand. |
| [`live-practice-07-card-after-play.jpg`](images/live-practice-07-card-after-play.jpg) | Card has been played | A live card is in the trick and marked Leading; turn moved to a bot. |
| [`live-spectator-table.jpg`](images/live-spectator-table.jpg) | Completed hand | North-South were set on a 160 bid; East-West won the hand. |

## Non-negotiable interpretation rules

1. Preserve live game meaning: local player bottom, partner top, opponents left/right, private hand visibility, bid/discard/trump/legal-turn state, trick ownership, team score, and result reason.
2. Do not treat the guest names, card values, or score numbers as fixed content; they are live session data.
3. Do not infer unpictured full-match Game Won or Game Lost screens. They were not reached in the live capture and are intentionally absent.
4. The deployed desktop interaction submits a legal card on click; there is no captured stable pre-submit selected-card state in this live desktop flow.
5. Use this repository and `README.md` as the input set for the requested image makeover. Do not substitute screenshots from another Raven Royale build.

