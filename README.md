# Raven Royale Live Visual Reference

This repository contains screenshots captured from the deployed public site, [ravenroyale.com](https://ravenroyale.com), on 2026-12-01. They are a current visual reference for an image makeover—not local QA states or proposed redesigns.

The captures use the real guest Practice and Spectate flows. Player names, cards, and scores are live-session data and will vary later.

## Proposed polished visual direction

These are two ChatGPT ImageGen concept boards based on the live visual reference. They are proposed art direction only, not the current live UI and not implemented website assets.

- [Desktop concept](concepts/raven-royale-desktop-concept.png)
- [Mobile concept](concepts/raven-royale-mobile-concept.png)

## Live lobby

### Public lobby

![Public live Raven Royale lobby](images/01-live-home-desktop.jpg)

The signed-out home screen: Play, Custom, Practice, open-table list, online players, and sign-in. The raven is welcoming guests into a card game with unusually serious interior decoration.

### Custom game setup

![Live custom game setup](images/live-custom-setup.jpg)

The deployed Custom Game form. It contains table privacy, ruleset, score target, turn clock, RTO, TRAM, bot fill, spectators, and Create Table.

## Live match flow

### Practice table entry

![Live practice table entry](images/02-live-practice-after-click.jpg)

A guest has entered a live bot Practice table. The layout presents four seats, the local private hand, score, chat, and bidding-stage context.

### Bidding

![Live bidding](images/live-practice-01-bidding.jpg)

The guest's live turn: Pass, legal bids, bid paging, a countdown, and hand all appear together. This is where everyone calmly announces how much chaos they intend to create.

### Nest exchange

![Live nest exchange entry](images/live-practice-02-after-auction.jpg)

The guest has won the auction; the hand expands and the game requires five discards to the nest.

### Discard selection

![Live selected discards](images/live-practice-03-discard-selected.jpg)

Five real cards have been selected and Confirm Discard is available. The count and selected-card treatment must remain unambiguous in any makeover.

### Trump selection

![Live trump selection](images/live-practice-04-trump-selection.jpg)

The actual deployed Declare Trump controls after discarding.

### Trump confirmed

![Live confirmed trump](images/live-practice-05-trump-confirmed.jpg)

The table once Red trump is set. The trump indicator remains visible while preserving the card table's center.

### Playing a card

![Live playing state](images/live-practice-06-playing-card.jpg)

The guest's real card-play turn: active-turn text, trump, four seats, the trick area, match score, and local hand.

### Card played

![Live card played](images/live-practice-07-card-after-play.jpg)

A live card in the center trick, marked Leading, after the guest played it. Play has passed to a bot.

### Completed hand

![Live completed hand](images/live-spectator-table.jpg)

A real Spectate view at a completed hand. North-South was set after missing a 160 bid; East-West wins that hand. This is the deployed round-result presentation.

## Deliberate coverage boundary

No synthetic game-over images are included. The live site did not reach full match completion during the capture session, so game-won and game-lost screens are not represented here.

