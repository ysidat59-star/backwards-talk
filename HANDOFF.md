# HANDOFF — Backwards Talk

Last updated: 28 Nov 2026. Scope: the Backwards Talk party game in `C:\dev\backwards-talk` — not any Agency/Frontstudio work.

## Goal
A reverse-audio party game Yusuf plays with family on his phone, hosted free on GitHub Pages
(https://ysidat59-star.github.io/backwards-talk/). Done = it plays well on his phone; further changes are whatever he asks for next.

## Current state
- **Complete:** the game is live. Earlier sessions added Solo mode, up to 8 teams, the New card button, slow-mo
  reverse, the Family & Home and Long Phrases categories, saving across reloads, keeping the screen awake, and four
  labelled replay clips. This session (28 Nov):
  - Phrases and Long Phrases now have **100 cards each**. There are no duplicates across categories, and every
    long phrase is 3–6 words.
  - The winner screen has a **Game review card** (`reviewCard()` in `index.html`). It shows rounds, cards guessed
    and success rate, best performer, sharpest ear (Solo only), toughest category and cards swapped. It also has a
    per-team table and a round-by-round list. Rounds are stored in `S.history` and `S.skips`, which are saved to
    localStorage and reset on Start and on Play again.
  - **Slow-mo keeps the pitch.** At normal speed, clips still play through Web Audio. When slow-mo is on, the clip is
    encoded as a WAV (`toWavUrl()`) and played through an `<audio>` element with `preservesPitch`. Speed comes from
    `slowRate()`: 0.75× in step 1 and 0.5× in step 2. The slow-mo button shows the current speed.
- **Tested so far:** headless Chrome only. The review card rendered in Solo and Teams with no errors. A 440 Hz test
  tone stayed at about 439 Hz at both 0.75× and 0.5×. **Not yet tried on Yusuf's phone:** the review card at the end
  of a real game, and whether half-speed slow-mo sounds acceptable on a real voice clip.
- **External side effects this phase:** commits `b33272f`, `df22a35`, `5d7ba4c` and `1552212` are on
  `origin/main` (`git ls-remote` matches HEAD `1552212`). The Pages build for `1552212` has status "built", and the
  live page serves the new code.

## Active files
| Path | Why the next session needs it | Status |
|---|---|---|
| `index.html` | the whole game. Cards are in `BANK`; audio is in the "Audio engine" section; the review card is in `reviewCard()` | live |
| `README.md` | what it is, how to publish, features, decisions | current |

## Decisions
- Folder stays `C:\dev\backwards-talk`; hosted on GitHub Pages from `main`; one file, no framework. Lives in `README.md`.
- Slow-mo changes the tempo only, never the pitch: 0.75× in step 1 and 0.5× in step 2. Yusuf asked for this on
  28 Nov 2026. Lives in `README.md` (Features).
- Phrases and Long Phrases have 100 each, and Long Phrases are 3–6 words. Yusuf asked for this on 28 Nov 2026.
  Lives in `README.md` (Features).
- Step 1 slow-mo was left at 0.75×, because Yusuf asked for half speed only in step 2.
  `[not yet in durable docs as a decision — README describes it as a feature]`

## Dead ends and open risks
- **Unresolved:** a new category starts switched off for anyone with a saved game, because `load()` restores the
  saved category list. Fix: switch new categories on by default.
- **Unresolved:** nothing has been tested on an iPhone. That includes recording and the `preservesPitch` slow-mo
  playback.
- **Unresolved:** commits seem to reach GitHub without a manual `git push`, probably through an auto-push on this
  machine. The cause hasn't been found. Check with `git ls-remote origin main` before pushing.
- **Open:** "It's raining cats and dogs" and "The early bird catches the worm" are as long as Long Phrases but are
  still in Phrases. Claude suggested moving them; Yusuf hasn't answered.
- **Open:** Yusuf said earlier that "some are a bit odd" about certain cards, but didn't say which.

## Next steps
1. Ask Yusuf how the review card and half-speed slow-mo went on his phone. If step 2 slow-mo sounds smeared, offer
   0.6× instead **[needs user]**.
2. If the next request is about cards, ask which ones are odd, and whether to move the two long sayings into Long
   Phrases. Then edit `BANK` in `index.html` **[needs user]**.
3. After any change: check the script syntax (`new Function(...)` on the `<script>` contents), commit, confirm it's
   on `origin/main` (push if it isn't), wait for `gh api repos/ysidat59-star/backwards-talk/pages/builds/latest` to show
   "built" for that commit, then curl the live URL to check the new code is there before saying it's live.
4. For headless checks: use Playwright from
   `$(npm root -g)/@playwright/cli/node_modules` with `chromium.launch({channel:'chrome'})`. The bundled browsers
   aren't downloaded.
