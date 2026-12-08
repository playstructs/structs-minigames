# Machine Chemical Romance

Collect formulas from three refinery machines, mix them in the synthesizer,
and deliver each flask to the right machine before its request runs out.

## Spec

- **Goal:** collect formulas, synthesize chemicals and deliver them to the
  right machine.
- **Clock:** starts at 2:00. Good deliveries add time and mistakes take it
  away. The game ends when the clock runs out.
- **Score and time:**

  | Event | Points | Clock |
  |---|---|---|
  | Collect a formula (first visit to a machine with a new request) | +10 | |
  | A chemical finishes in the synthesizer | +25 | |
  | Deliver the right chemical | +100 | +10 s |
  | Request runs out | | −10 s |
  | Wrong formula, or a flask the machine doesn't need right now | | −10 s |

  There's no streak or multiplier: every right delivery is worth the same.
- **Getting harder:** request timers shrink the longer you last, by about
  0.55% of their starting length per second, but never below 25 s. Formulas
  grow by one symbol every 30 s: 3 symbols at first, then 4, 5, 6, 7, and 8
  from 2:30. Formulas longer than 5 symbols show on two rows in the request
  bubble.

### How it works

- **Machines:** the Crusher, the Smelter and the Centrifuge stand side by
  side across the top and collide as one solid wall, so there are no joins
  to get caught on. Along the row you're "at" whichever machine's column
  you're standing in. Each
  asks for its own chemical, one request at a time. A new request shows a **?** bubble
  with a countdown. Requests start at 22–45 s, a different length each
  time, and get shorter as you go. Walk up to the machine to see the formula:
  a string of symbols (circle, triangle, square, diamond, star). A machine
  asks again 3–7 s after a request is filled
  or missed.
- **Synthesizer:** stop at it and a panel opens at the bottom of the
  screen (walking past doesn't open it, but does grab a finished flask if
  your hands are free). The floor always sits above the space the panel
  opens into, so nothing moves when it opens, and the machines, their
  formulas, the worker and the synthesizer all stay in view, even on small
  phones.
  - Tap the symbols, then press Synthesize. ⌫ removes the last symbol.
  - There's no machine to pick: the formula decides. A formula that matches a
    machine's request is for that machine. A mistyped one goes to the
    machine whose formula it's closest to, so it's still a wrong delivery
    there. As you type, the button names the machine ("Synthesize for
    Crusher") and that machine is outlined in its colour on the floor.
  - You can walk away at any time, by tapping elsewhere or with the keys. That
    closes the panel and keeps what you typed. ✕ (or Esc) also closes it.
  - Once it closes, for whatever reason, it stays closed until you step away
    and walk back up (or press Space).
  - It holds 2 orders, whether brewing or waiting on the rack (the rack and
    the bubbling tank on the floor show them). Each takes a fixed 2.5 s to
    brew, however long the formula, one at a time.
  - If you're standing at the synthesizer with empty hands when a chemical
    finishes, it goes straight into your hands and the menu closes, so you can
    head off to deliver. If you've already started typing another formula, the
    menu stays open until you press Synthesize, then closes.
  - Otherwise it waits on the rack, and you pick it up automatically the next
    time you walk up with empty hands. When that happens the menu doesn't
    open, so you can head straight off to deliver. Step away and back if you
    want it.
- **Carrying:** you hold one flask at a time. A label above it shows the
  formula you mixed.
- **Delivering:** walk a flask up to the machine it was made for and it's
  delivered automatically. If you mixed the wrong formula, that still counts
  as a wrong delivery: the flask is used up and the request stays open.
  Walking past a different machine does nothing, so a flask can never go to
  the wrong machine. That drops the spec's wrong-machine penalty: there's no
  way to trigger it.
- **Waste bin:** go to it and it automatically dumps whatever you're
  carrying, for free, the moment you get there. That's when:
  - a tap or drag ends on or next to the bin;
  - you push into it with the keys;
  - or you stop right beside it.

  Walking past it on the way somewhere else doesn't dump.

## Controls

- Touch or mouse: **tap** to walk there, or hold and drag to lead the worker.
  The worker walks around the synthesizer and bin on its own. Tapping on a
  machine, the synthesizer or the bin walks you up to it (machines from
  below).
  Everything else happens when you walk up: collecting formulas, opening the
  synthesizer, delivering to the right machine and dumping at the waste bin.
  There's no action button.
- Keyboard: arrows or WASD to walk (also while the synthesizer is open),
  Space (or E) at the synthesizer to reopen it, Esc to close it. There are no keyboard shortcuts for entering formulas:
  on desktop you click the same buttons you tap on a phone, so neither
  device has an edge.

## Learning to play

- The start screen shows the loop in three doodles: read a machine's
  formula, tap the same symbols at the synthesizer, carry the flask back. It
  also says up front that tapping or clicking to walk is all you need.
- For your first 3 plays, a bouncing arrow shows where to go next, with a
  label: "read formula" on a machine with a new request, "mix it here" or
  "pick it up" at the synthesizer, "deliver" on the machine your flask is
  for, and "dump" at the bin if that machine no longer needs it.

## Visuals

Paper-prototype doodles drawn in code:
- Three colour-coded machines. The Crusher has toothed rollers, the Smelter a
  furnace mouth and chimney, the Centrifuge a spinning drum.
- Each machine has a status light: grey when idle, yellow when it has a
  request, green when running. A machine shakes and puffs smoke while
  running, and sputters after a miss or a wrong formula.
- An ore belt runs behind the machines. Rocks turn into shiny bars as they
  pass a running machine.
- Request bubbles show a timer bar that goes green, then yellow, then red,
  and blink when under 8 s.
- The synthesizer has a bubbling tank and a rack of finished flasks.
- The worker wears a hard hat. Flasks are filled with their machine's
  colour.

## Tuning (top of `game.js`)

| Setting | Value |
|---|---|
| Stars | 1★ 2000 · 2★ 2500 · 3★ 3000 points |
| Clock | starts at 120 s; +10 s per right delivery; −10 s per miss or wrong formula |
| Requests | max(25 s, 22–45 s × (1 − t/180)); next one 3–7 s later; first at 1.5 s, 5 s and 9 s |
| Formula length | 3 symbols, +1 every 30 s, up to 8 |
| Synthesizer | 2 slots, 2.5 s per brew |
| Walk speed | 300 units/s on a 400 × 480 floor |

Balance was checked with scripted bots (15 runs each, 2.5 s brews), using
the formula-matched synthesizer (no machine to pick). Each bot:
- reads a formula at its machine, then types it at the synthesizer, and
  fetches the next formula while the last one brews;
- takes a set time per symbol, plus a 0.4 s pause before it starts typing;
- taps a wrong symbol now and then. 6 times in 10 it notices and fixes it
  with ⌫, which costs two symbols' time. Otherwise it makes a wrong flask;
- dumps a flask whose machine no longer needs it.

They never forget a formula or take a wrong route, so real people will do
worse than the same-paced bot.

| Bot | Per symbol | Wrong taps | Median score | Range | Lasted (median) | 1★ / 2★ / 3★ (of 15) |
|---|---|---|---|---|---|---|
| New player | 1.6 s | 15% | 595 | 165–1070 | 1:29 | 0 / 0 / 0 |
| Casual | 1.3 s | 10% | 1085 | 875–1390 | 2:00 | 0 / 0 / 0 |
| Skilled | 1.0 s | 6% | 1915 | 1080–2345 | 2:50 | 3 / 0 / 0 |
| Fast | 0.8 s | 4% | 2810 | 1875–3740 | 3:35 | 14 / 8 / 4 |
| Expert | 0.6 s | 3% | 5210 | 2885–6380 | 5:45 | 15 / 15 / 14 |
| Pro | 0.45 s | 2% | 16040 | 9490–16585 | 15:00 (cap) | 15 / 15 / 15 |

3★ takes about 0.8 s per symbol (a 5-symbol formula in about 4 s) to get
sometimes, and 0.6 s to get almost every time. Above that pace scores climb
steeply: each right delivery adds 10 s, so once you deliver faster than the
clock runs down, the run keeps going.

**Known issue:** with the 25 s floor on requests, a superhuman typist never
runs out of time. The 0.45 s bot was still going when the sim stopped it at
15 minutes. At human pace the clock does run out.

`?debug` exposes `window.mcr`:
- `sim(seconds, act, every)` fast-forwards a run. `act` sets `state.input`:
  `{ tx, ty }` to walk, `synth: { formula }` (the formula picks the machine,
  or pass `machine` to force one), `take` (finished
  flasks are also picked up automatically).
- `reqTime = [min, max]`, `reqShrink`, `reqFloor`, `reqMin`, `formulaStep`,
  `formulaMax` and `roundTime` change the request timers, the ramp and the
  starting clock.
