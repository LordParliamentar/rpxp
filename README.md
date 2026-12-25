# RPXP Tracker for Owlbear Rodeo

**Reward great role-play with XP, scaled by level, and let the whole table see it happen.**

RPXP Tracker is a free [Owlbear Rodeo](https://www.owlbear.rodeo/) extension for GMs. Award role-play XP in one click, share combat and milestone XP, and show everyone in the room live pop-ups, sounds and level-up fanfares. It's the Owlbear version of [Parliamentar's Role-playing XP Tracker](https://parliamentar.net/rpxp/).

🌐 **Website:** https://lordparliamentar.github.io/rpxp/home.html
📦 **Current version:** 1.1.0 · [release notes](https://github.com/LordParliamentar/rpxp/releases)

![The Level Up! fanfare shown over an Owlbear Rodeo scene](img/scene-levelup.jpg)

## Add it to your room

Only the GM needs to do this.

1. In Owlbear Rodeo, open your **profile menu** → **Extensions** → **Add Custom Extension**.
2. Paste this link and press **Add**:
   ```
   https://lordparliamentar.github.io/rpxp/manifest.json
   ```
3. Open your game room, then the **room menu** → **Extensions**, and switch on **RPXP Tracker**.
4. In the toolbar, click the **star icon**. As players join, you'll be asked whether to add them.

**About sounds:** browsers won't play sound until you've clicked on the page. The first time the panel opens each session, everyone clicks **Turn on sounds** (or **Leave muted**).

## Features

### For the GM
- **Seven role-play awards**, from Incidental to Pivotal, one click each. The XP is already scaled for the character's level.
- **Reasons:** the arrow beside each button lists three reasons from the original tracker, or write your own. Players see the reason in the pop-up.
- **Level-ups wait for you.** When a character crosses a level, only you are told. Their card shows a gold **Ready** badge until you announce it.
- **Combat and milestone XP:** type a total, tick who was there, press **Share XP**. Split equally, rounded down, not scaled.
- **Level Drain:** a negative total drains XP and shows the Level Drain card.
- **Death screen** for a fallen hero, plus **NPC died…** for any name (nothing is saved). Fallen characters can be revived.
- **Undo** up to ten changes. Players get a small Correction card if they saw the original.
- **Quiet edits:** set an exact XP total or rename without any pop-up.
- **Players are added from who's in the room**, not from tokens. New players trigger a small "add them?" card; returning players are recognised automatically. Each character can start at a level or an exact XP total.
- **Level tables:** D&D 5th edition (2014 & 2024), 4th edition, 3.5 / 3rd edition, your own custom table, or **None**: levels never change by themselves, you set each character's level by hand, and role-play awards still scale by that level.
- **Export and import**, to back up or move to another room. Export can include your settings and sound links or leave them out (to share just the characters); Import can bring in everything or only the characters, keeping the room's own settings.

### For the table
- **Pop-ups everyone sees:** role-play award, Victory, Level Up, Level Drain, death screen, Correction and a welcome card. They're see-through, queue one at a time and close by themselves.
- **17 built-in sounds**, or a link to your own MP3/OGG/WAV, per event. Each pop-up has its own time on screen and can be silenced.
- **Test** any pop-up on your own screen or on everyone's, with made-up names.
- **Player panel:** the party's levels and XP, your own character outlined in gold, and how much XP until the next level. The GM can show the whole party or only each player's own XP and level (then other players' award pop-ups hide the amount, and their level-ups hide the new level).
- Volume and mute are set separately on each computer.
- **ⓘ info tip** for GMs and players: hover or tap it to see why role-play XP is scaled (and that combat XP isn't). "Full explanation" opens a readable box in the middle of Owlbear.

## Why is role-play XP scaled?

Role-play awards grow with the character: **base XP × level ÷ 10**, rounded. A level 1 character earns 10% of the base, level 10 earns 100%, and level 20 earns 200%. Levels above 20 (D&D 4e) stay at 200%.

A fixed award would be huge at level 1 and barely noticed at level 20, so scaling keeps good role-play meaningful all campaign long. The aim is for players to earn roughly 10–20% of their levelling XP from role-play. In the story, a seasoned hero simply takes more from the same moment.

**Combat and milestone XP is never scaled.** It's shared exactly as entered.

| Category | Base | Lv 1 | Lv 5 | Lv 10 | Lv 20 |
|---|---:|---:|---:|---:|---:|
| Incidental | 50 | 5 | 25 | 50 | 100 |
| Minor | 100 | 10 | 50 | 100 | 200 |
| Standard | 150 | 15 | 75 | 150 | 300 |
| Moderate | 250 | 25 | 125 | 250 | 500 |
| Substantial | 350 | 35 | 175 | 350 | 700 |
| Major | 500 | 50 | 250 | 500 | 1,000 |
| Pivotal | 750 | 75 | 375 | 750 | 1,500 |

The full explanation is on the [website](https://lordparliamentar.github.io/rpxp/home.html#why).

## Privacy

- **No tracking and no analytics.** The extension makes no outside calls. The only exception is a sound link the GM chooses to paste in.
- The XP data lives in your Owlbear room under one key (`net.parliamentar.rpxp/state`). Only the GM writes it.
- **Light on the room:** a typical party, with its settings and the 10-step undo history, takes **only about 2 KB** of the room's shared storage (about 16 KB for all extensions together). Even a very large table is held to a 4 KB ceiling; if it gets close, RPXP forgets its oldest undo steps first.
- "Only their own XP and level" is a display choice, not a secret: other extensions in the room could still read the numbers.
- Volume, mute and the click-outside setting are kept in each person's own browser.

## Versions

The version number appears in the GM panel's header, at the bottom of Settings, in `manifest.json` and on the [Releases page](https://github.com/LordParliamentar/rpxp/releases), where each release has its own zip.

| Version | Date | What changed |
|---|---|---|
| 1.1.0 | 24 Dec 2026 | New level-table choice **"None: I set each level myself"**. XP just counts up, levels only change when you change them (in the Add form or with a character's pencil), and role-play awards still scale by the level you set. No "Ready" badge or level-up pop-up. |
| 1.0.1 | 14 Dec 2026 | "Only their own XP and level" now covers pop-ups too: everyone still sees every pop-up, but another player's role-play award hides the amount, their level-up hides the new level, and corrections show numbers only for your own character. Victory and Level Drain shares show as usual. |
| 1.0.0 | 14 Dec 2026 | First full release, after two live play-test sessions. Export can leave out your settings and sound links; Import can bring in everything or characters only. Settings sliders only move when you drag the red knob, so scrolling on a phone or tablet can't change your display times. |
| 0.2.1 | 9 Dec 2026 | The info tip shows the 10% / 100% / 200% steps as an easy-to-read list. Fixed: with two Owlbear tabs open, Test (and pop-ups) could play the other tab's sound as well. |
| 0.2.0 | 9 Dec 2026 | ⓘ info tip and full explanation box; much smaller undo history (a typical party now uses about 2 KB of room storage); the extension's web address now shows the web page. |
| 0.1.9 | 9 Dec 2026 | Death screen in capitals; the "sounds are off" notice closes itself once you choose. |
| 0.1.8 | 9 Dec 2026 | Gold star icon in the extension list. |
| 0.1.7 | 9 Dec 2026 | Death screen and Level Drain use the Cormorant SC font. |
| 0.1.6 | 9 Dec 2026 | The player welcome card waits until the player has chosen sounds on or muted. |
| 0.1.5 | 9 Dec 2026 | New characters can start at a level or an exact XP total. |
| 0.1.4 | 9 Dec 2026 | Test buttons can show pop-ups on everyone's screen. |
| 0.1.3 | 9 Dec 2026 | Fixed pop-ups not showing in 0.1.2; click outside closes the panel. |
| 0.1.2 | 9 Dec 2026 | Sounds play reliably on players' computers. |
| 0.1.1 | 9 Dec 2026 | Sounds play in each browser (Kenku FM option removed). |
| 0.1.0 | 8 Dec 2026 | First test version. |

## Support

Found a bug or have an idea? [Open an issue](https://github.com/LordParliamentar/rpxp/issues).

Made by Lord Parliamentar, free D&D aids at [parliamentar.net](https://parliamentar.net/). If it's useful at your table, you can [buy me a pint of Mead](https://ko-fi.com/parliamentar) 🍺.

RPXP Tracker is a community extension and isn't affiliated with Owlbear Rodeo.
