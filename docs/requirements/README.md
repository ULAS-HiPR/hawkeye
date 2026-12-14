# Requirements

Each requirement names its source (an IREC or EuRoC rule, another team's need,
or a stated need), the mechanism that meets it, and how it is verified. Once
frozen, a requirement changes only through a row in
[decisions.md](../../decisions.md).

| ID | Requirement | Source | Mechanism | Verification | State |
| --- | --- | --- | --- | --- | --- |

See [Burrito's requirements](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/requirements/burrito.md) for a worked example.

## Questions to settle first
Nothing here is decided. Each row is a question with why it matters and who settles it. When one is settled, add a row to [decisions.md](../../decisions.md) and point to it here.

Rules are paraphrased, not quoted, from Ogma2's [rules sweep](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/requirements/2026-11-21-rules-sweep.md) (21 Nov 2026), which read:
- EuRoC System Requirements Document, Issue 1.1 (30 April 2026). This is the 2026 issue; the 2027 issue may renumber or change rules.
- IREC 2027 Design, Test & Evaluation Guide (DTEG), REV P1, and Rules & Requirements (R&R), REV P1, both effective 15 October 2026.

Check each rule in the source document before relying on it. None of them was written with video in mind.

### Purpose

| ID | Question | Why it matters | Who settles |
|---|---|---|---|
| HK-01 | Who watches the video, and what for: a public stream, the team, the judges? | Sets the delay and picture quality we need | Jay, Seán |
| HK-02 | Which part of the flight: pad, boost, apogee, descent, landing? | Sets run time, range and what the camera should see | Richard, Jay |
| HK-03 | Does Hawkeye also record full quality on board, so the stream can be worse? | A recording survives a bad link, if the rocket is recovered | Richard |

### Video link and band

| ID | Question | Why it matters | Who settles |
|---|---|---|---|
| HK-04 | Which band? It has to stay clear of the CATS Vega's 2.4 GHz ISM link, Burrito's LoRa (868 MHz in Europe, 902–928 MHz in the US) and GNSS L1 (1575.42 MHz). | A shared or nearby band can blind the recovery tracking | Richard, reviewed by Seán |
| HK-05 | Is that band and power legal without a licence in the US (IREC) and Portugal (EuRoC)? If not, who holds the licence? | We may need a licensed operator, as Burrito's radio may at IREC | Richard |
| HK-06 | Analogue or digital video? | Trades delay against picture quality and range | Richard |
| HK-07 | What delay is acceptable? | Follows from HK-01 | Richard |
| HK-08 | What is the worst-case range, from apogee and the ground station's distance? | Sets transmit power and antennas | Jay (apogee, ground station), Richard (sums) |
| HK-09 | What is on the ground: antenna (fixed or tracking), receiver, display, and who runs it on the day? Is it part of the existing ground station? | The link has two ends | Richard, ground station owner |

### The camera

| ID | Question | Why it matters | Who settles |
|---|---|---|---|
| HK-10 | Hawkeye streams one camera (14 Dec). Which of Jay's positions is it: recovery plate, nose, RADAX joint or boattail? | Sets the lead, the window and what we see | Jay, Seán |
| HK-11 | What are the other cameras, who owns them, and do any of them transmit? **Answered 14 Dec (Seán): the other three only record.** Who owns them is still open | A transmitting camera would join the frequency plan; these don't | Jay |
| HK-12 | Does anything on the rocket need to change what Hawkeye sends during flight? If so, how, given it can't hear Burrito? | A ground command adds a receiver on the rocket | Richard |
| HK-13 | How does the camera lead reach the hub? Does it cross a joint that separates (nose, recovery), or run past the tanks? | EuRoC LV-0500 wants cryo-rated (PTFE) insulation on safety-critical wiring near N₂O. LV-0480 and LV-0490 want slack and a tug test on connectors. Do they apply to Hawkeye? | Jay, Richard |
| HK-14 | What does the camera look through, and what does it add to drag? | Stability and the airframe | Jay |

### Power and run time

| ID | Question | Why it matters | Who settles |
|---|---|---|---|
| HK-15 | What battery? IREC DTEG 6.17: no LiPo, Li-ion only in cylindrical metal cans. EuRoC LV-0300: no LiPo and no non-rechargeable lithium on board. | Much FPV gear assumes a LiPo | Richard |
| HK-16 | How long must it run? EuRoC LV-0320 asks for at least 6 h on the rail. Does that apply to Hawkeye, or can it stay off until late in the countdown? | Sets pack size and mass | Richard, Jay |
| HK-17 | How is it switched on from outside the rocket? IREC DTEG 4.3.5: transmitters off when not in use. | Needs a switch, and space on the access panel | Richard, Alex and Rory |
| HK-18 | How is the pack charged? EuRoC Appendix C wants one charging bus to every pack, payload packs included. Alex asked whether Hawkeye gets its own supply or comes through Churro. | Power through Churro may make Hawkeye a vehicle subsystem (HK-21) | Seán, Jay |
| HK-19 | What does Hawkeye draw, transmitter and camera together? | Sets the pack | Richard |

### Mass and space

| ID | Question | Why it matters | Who settles |
|---|---|---|---|
| HK-20 | What is the mass and space budget for the camera and the hub, and which bay holds the hub (av-bay or payload bay)? | Seán said av-bay, Arnav said payload bay | Jay |

### Isolation from core avionics

| ID | Question | Why it matters | Who settles |
|---|---|---|---|
| HK-21 | Is Hawkeye a payload or a vehicle subsystem? IREC R&R-3.4.1.2, 3.4.2.1 and 3.4.2.2: a payload can be replaced by ballast, and anything needed for flight or recovery is a vehicle subsystem. EuRoC LV-0840 to LV-0910: payloads stay independent of vehicle functions. | "Never talks to core avionics" fits a payload; shared power may not | Jay |
| HK-22 | Where do Hawkeye's antennas go, and how far from the GNSS, LoRa and CATS antennas? EuRoC LV-0780 to LV-0820: an antenna inside the skin needs a 360° RF window, not carbon fibre, at least two calibres long, with the antenna at its middle, away from wiring and metal. Antennas outside the skin are allowed. | Seán's main concern. The window is already shared by three radios | Jay, Seán |
| HK-23 | What test proves Hawkeye doesn't blind the others? Proposed: on the bench, with Hawkeye at full power beside Burrito and the CATS Vega, compare GNSS fix and signal strength, and LoRa and CATS packet loss, with Hawkeye on and off. What counts as a pass? | Proof before it flies | Seán, Richard |
| HK-24 | Does Hawkeye share any ground or metal with core avionics? | No data link isn't the same as no coupling | Richard, Seán |

### Rules and paperwork

| ID | Question | Why it matters | Who settles |
|---|---|---|---|
| HK-25 | IREC DTEG 4.3.4 to 4.3.7: no transmitting in the pit until ESRA allows it; transmitters off when not in use; able to change frequency quickly; Team ID in custom names. How does Hawkeye meet each? | Applies to every transmitter | Richard |
| HK-26 | IREC DTEG 4.4 and the Student Band Plan keep SRAD radios out of COTS tracker bands. Does that cover a COTS video transmitter? Does ESRA allocate frequencies? (In 2023 it asked every team using radio to fill in a frequency form.) | May fix the band for us | Richard, asks ESRA |
| HK-27 | Does EuRoC allocate frequencies or limit power? Earlier EuRoC guides had a frequency-allocation section; check the 2027 issue. | Same, for EuRoC | Richard |
| HK-28 | Does Hawkeye go on the IREC transmitter list in the progress reports? The PDR (13 Dec) listed only Burrito's LoRa and the CATS Vega. | ESRA reviews every transmitter | Seán, Jay |
| HK-29 | Do IREC DTEG 6.12 and Appendix B apply to Hawkeye's wiring and boards (labelled wiring, locked connectors, boards on standoffs, parts over 7 g staked)? | Build rules | Richard |
| HK-30 | What loads must it survive? Burrito's targets are 50 g quasi-static, a 200 g shock and −20 to +70 °C powered. Does Hawkeye take the same? | Sets mounting and parts | Richard, Jay |

