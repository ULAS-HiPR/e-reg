# Project Log

Append-only; oldest to newest. Add a dated correction instead of rewriting an
earlier entry. Spelling and broken links may be corrected in place.

[`current-system.md`](current-system.md) is the canonical snapshot. This log
preserves how it changes.

## 22 November 2026: repository created

- Seán made this repository in ULAS-HiPR and asked for it to be set up the way
  Ogma2 is arranged.
- Seeded from the [Notion brief](https://app.notion.com/p/41ecc5f72fe28137bd9bf30438c0246f) and Ogma2's decisions as of 22 Nov: purpose,
  what it must demonstrate, interfaces, external rules, the parts one person
  can own, and the open questions (as Open rows in `decisions.md`).
- Owner: Kione. Helpers: Anav.
- Discussion lives in the e-reg post in Discord's avionics-projects forum.

## 28 December 2026: new dates, and PROP no longer from Churro

- The power line said Churro's PROP branch. Since 14 December PROP leaves the 2S actuator pack through its own fuse,
  in the harness (Ogma2 D-14Dec.10).
- The timeline now matches the avionics page on Notion: schematics reviewed by 5 January, boards laid out by
  19 January, design review on 2 February, order on 15 February, boards in hand around 8 March.

## 1 January 2027: both e-regs on one CAN line

- Agreed on 31 December by Seán, Serafina and Kione: the two e-regs share Fajita's second CAN port instead of having a
  link each (Ogma2 D-31Dec.3). It saves a chip on Fajita and three wires through the nitrous tank's cable pipe.
- For the board: a second CAN connector on the same three lines, and a 120 Ω that's fitted on the last e-reg only. Both
  e-regs stay one design.
- Later the same day: what an e-reg's valve does when it stops hearing Fajita is only settled for the pad, where it
  closes. In flight a closed valve starves the engine, so James says what it does there (Ogma2 D-31Dec.3).

## 1 January 2027: two power inputs

- Serafina's valve power page (Fajita's pull request 1) puts each e-reg's valve on the wire with the key, and its two vents
  on the board's own wire. Kione agreed to that on 1 January. So each board has two power inputs: D-1Jan.1, for her to
  move to Decided.
- Proposed on the same page: after a restart, an e-reg never shuts a vent until Fajita tells it to, because with the key
  out people may be standing beside it. Whether it may open one by itself is James's to say. So is whether the vents are
  servos at all.
