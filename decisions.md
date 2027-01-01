# e-reg decisions

One row per decision, newest first. **Decided** rows override older text
anywhere in this repository. **Proposed** rows wait for the owner. **Open**
rows need an answer and someone to give it. **Replaced** rows are kept so old
references still resolve. Only Kione moves a row to Decided.

IDs: `D-<day><month>.<n>`, as in Ogma2 (D-2Dec.1 is the first decision of
2 December).

Decisions about the core that bind e-reg live in [Ogma2's decisions](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md);
[current-system.md](current-system.md) lists them.

## Decided

| ID | Date | Decision | Why | Still to check |
| --- | --- | --- | --- | --- |

## Proposed

| ID | Date | Proposal | Why | Downside | Alternative | Smallest test |
| --- | --- | --- | --- | --- | --- | --- |
| D-1Jan.1 | 1 Jan | **Each e-reg has two power inputs from the 2S actuator battery. The key's wire feeds the valve's servo and nothing else. The board's own fused wire feeds the rest, the two vents included. Their + never meet on the board; their GND does.** | Fajita's D-29Dec.1 and D-30Dec.1: with the key out the valve can't move, and one broken wire can't stop every vent. Kione agreed on 1 January to run the vents from the board's own wire; two inputs follow from that | Two power connectors a board. The board's own wire is thicker: about 9 A with both vents stuck (calculated). The vents can still move with the key out | All three servos on the key's wire. One break there would stop every vent | Key out: tell all three servos to move. Only the vents do |

## Open

| ID | Question | Who answers | Note |
| --- | --- | --- | --- |
| O-1 | Whether we build it | James |  |
| O-2 | Propulsion's specification: actuator, set points, loop rate and safe state | Propulsion |  |
| O-3 | Power through Fajita (proposed) or another path | Kione with Serafina | Not through Fajita: D-1Jan.1, once Kione moves it to Decided |

## Replaced

| ID | Was | Replaced by |
| --- | --- | --- |
