# Reconnect

Plug loose wires back into their matching sockets before time runs out. Your
bot is awkward, the wires are stiff, and the floor is full of things you
really don't want to touch.

## Spec

- **Goal:** reconnect as many wires as you can before time runs out.
- **Score:** number of wires reconnected.
- **Lives:** 3. Each time your bot or a loose wire touches a hazard you lose
  one: the claw lets go and whatever touched it goes back where it started
  (the bot to its start spot, a wire to its starting coil). The bot blinks
  and can't be hurt for 1.5 s. Losing the last life ends the run; you keep
  the wires you've already reconnected.
- **Time:** 90 s. Clearing a board adds 10 s and brings a new, busier board.

| Board | Wires | Tears | Holes | Crates |
|---|---|---|---|---|
| 1 | 3 | 2 | 1 | 3 |
| 2 | 4 | up to 3 | up to 2 | up to 4 |
| 3 | 5 | up to 4 | up to 3 | up to 4 |
| 4+ | 5 | up to 6 | up to 4 | up to 6 |

On busy boards a hazard or crate is left out when there's no safe spot for it.

### Challenges

- **Awkward bot:** a short, narrow arm (14 × 18 units) that never rotates,
  with its claw at the bottom. It can only move and grab or let go. Its body
  bumps into walls and crates. (It used to be 34 units tall; it was shrunk to
  60% so the claw can reach near the top wall and fit between hazards.)
- **Grab:** the Grab button grabs a plug if one is within the claw's 16-unit
  reach (that's almost always what you want). Otherwise it grabs the nearest
  point of any wire. The wire Grab would take glows green.
- **Stiff, fixed-length wires:** each wire is a chain of 8-unit segments that
  never stretch and bend at most 34° per segment. Up against a crate they
  may bend up to 80°, so they wrap around its corners instead of jamming on
  them. Each starts with a short straight lead out from its wall anchor (7
  segments), then a loose coil (about 20-unit radius), then 16 segments of
  slack in a small S out to the plug. Starting wires never leave the floor,
  and crates stay 22 units clear of them.
  - Only the wire you're holding moves; loose wires lie still. The held wire
    is drawn on top with a yellow glow.
  - Both ends grip the wire, like a real cable: the first segment always
    points straight out of the wall, and the claw holds the wire where it
    touched it, keeping the direction it had there (the bot never rotates).
    Grabbing doesn't move the wire, and a held wire stays perfectly still
    while the bot does.
  - Grab the plug, or the wire up to 2 segments behind it, and the claw
    turns the plug to point at its socket (smoothly, at up to 6 rad/s) and
    keeps it aimed there as you move. It stops turning once the plug is
    within snapping range.
  - It usually turns the short way round. When the socket is roughly behind
    the plug, so that both ways are a big swing (the long way at most 1 rad
    past a half turn), it picks the way that swings the plug and the wire
    behind the claw across fewer bits of wire within 28 units, and that
    unwinds the curl in the last 12 segments rather than winding it tighter.
    Once turning, it keeps going the same way. In scripted tests it picked
    the long way in about 5% of those cases, so the plug and the wire behind
    it crossed other wire about as rarely as the best possible choice
    (4 times in about 105 against 3 for the best; always taking the long
    way gave 34).
  - Each point of a held wire only moves as far as its segments force it
    to. So when you pull, a coil stays where it is and gets smaller, until
    it's too tight to bend any further. The length still in it is then
    locked up.
  - Keep pulling against a tight wire and its kinks slowly work loose: the
    tightest bends give a little more the longer you strain it (fully after
    1.2 s), until the kink pops out. Let go of the pull and it stiffens
    again.
  - When a held wire can't give, the bot just can't move further that way:
    it slides along whichever direction still has slack, or stays put. The
    wire glows red, the bot's light turns red and a message says why:
    "Kinked! Keep pulling" when length is locked up in a coil, "Wire too
    short!" when it's really at full length. A held wire never drags the
    bot around.
  - Parts of a dragged wire move at most 220 units/s, so wires don't whip
    around.
- **Fixed anchor, matching socket:** one end is fixed to a wall anchor. The
  plug only snaps into the floor socket with the same colour and symbol
  (circle, square, triangle, diamond, star), within 12 units. A wire is about
  1.25 × the anchor-to-socket distance plus 50.
- **Hazards:** random space-time tears and holes in the floor. They're kept
  clear of anchors, sockets, the starting wires, the bot's start and the straight line
  from each anchor to its socket.
- **Obstacles:** crates block the bot. Wires wrap around them and slide off
  again as soon as you move back.

## Controls

- Touch or mouse: **drag** anywhere on the board to move the bot. The drag is
  relative, like a trackpad, and the bot follows at its own speed. Tapping
  the board does nothing else.
- **Grab / Release button** under the board: grabs a plug in reach (or else
  the nearest bit of wire), or lets go. It reacts the moment you press it, so you can steer with
  one finger and press it with another. It's grey when nothing is in reach,
  green when something is, and yellow (Release) while you're holding a wire.
- Keyboard: arrows or WASD to move, Space (or E) to grab or let go.

## Visuals

- Space-time tears: black orbs with a glowing, pulsing purple aura, swirling
  sparks and a crack of light. Only the black orb is deadly; the aura is a
  warning.
- Holes: jagged dark pits with cracked rims.
- Crates: hatched cardboard boxes with an X.
- Wires: thick coloured marker lines from a grey wall anchor with a colour
  stripe, ending in a white plug marked with its symbol. Each has a
  paper-white edge, so where wires cross you can see which one is on top.
  The wire you're holding glows yellow (red when it's at full length), and
  the one Grab would take glows green.
- Sockets: white floor plates showing the symbol. The matching socket pulses
  while you hold its wire, and fills in once it's connected.
- The bot: a blue-grey upright arm with wheels on its sides, a face at the
  top and a claw at the bottom that opens and closes. A dashed ring shows its reach; it turns green and circles the point
  Grab would take. The bot shakes and its light turns red when a wire is
  pulled tight. It blinks while it's safe after losing a life.
- Lives: hearts in the top bar, greyed out as they're lost.

## Tuning (top of `game.js`)

| Setting | Value |
|---|---|
| Stars | 1★ 8 wires · 2★ 16 wires · 3★ 24 wires |
| Time | 90 s, +10 s per board cleared |
| Bot | 150 units/s, reach 16, 24 units tall |
| Lives | 3, safe for 1.5 s after each hit |
| Wire | 8-unit segments, bend ≤ 0.6 rad (≤ 1.4 rad against a crate; up to 2.4× while strained, after 1.2 s), length 1.25 × distance + 50, snap 12 |
| Board | 400 × 560 units |

Balance was checked with a scripted bot that grabs the reachable point
closest to a plug, drags it straight at the socket, and re-grabs further
along when it's pulled tight. It steers its body around hazards but pays no
attention to where the trailing wire goes. That's the main skill here, so it
mostly dies by dragging a wire through a tear. Its best runs cleared the
first board (3 wires) in about 30 s, and typical runs got 0–2 (before lives and the smaller bot). A person who
watches the wire should do much better. The stars (8, 16 and 24 wires) were
set from playtesting the current wire handling.

The wire handling was checked with a scripted test (30 runs of 60 s,
hazards removed) that grabs each plug and drags it straight at its socket:

| | Original stiff wires | Coils stay and tighten |
|---|---|---|
| Wires connected per minute (with crates) | 3.3 | 3.7 |
| Time spent pulled tight | about 60% | about 56% |
| Share of the wire usable when it first goes tight (plug grabbed) | 61% | 62% |
| Stuck on a wire for good, per run | 1.4 | 0.4 |
| Wire movement while holding still | about 5 units every 0.1 s, forever | none |

So the challenge is about the same, but a wire that seems stuck can usually
be worked loose by pulling.

`?debug` exposes `window.reconnect`:
- `board(n)` jumps to board n.
- `sim(seconds, act, every)` fast-forwards a run (`act` sets
  `state.input = { x, y, grab }`).
- `autoplay(act)` drives the live game with a bot.
