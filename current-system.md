# Hawkeye current system

Updated 14 December 2026. Decisions live in [decisions.md](decisions.md); this file states
what is true now. Nothing is chosen, designed, built or flown yet.

Owner: Richard Makendi. Helpers: Arnav, Donnacha. Next milestone: a frequency plan
and a block diagram, reviewed with Seán and Jay in January [date to set].

Seeded from the [Notion brief](https://app.notion.com/p/436cc5f72fe281b39957f680818731c6) and the Discord discussion of 13 December.

## Purpose

Stream live video from one camera on each rocket to the ground during flight.
Seán: "I think we absolutely need live video streaming in our IREC and EUROC
rockets." As a nice-to-have it wouldn't happen, so it has an owner and is
designed into the av-bay from the start.

## Stated on 13 December (Discord)

- Hawkeye is designed into the av-bay from the start, not added later.
- It runs on its own battery and never talks to core avionics (Burrito, Churro,
  the CATS Vega).
- Jay's camera positions: the recovery plate (Recovery's), the nose looking at
  the canards, the RADAX joint looking out, the boattail looking down. No camera
  looks at the electronics.
- Hawkeye streams one camera, not four (Seán, 14 Dec). The other three only
  record; they don't transmit (Seán, 14 Dec). Which position is Hawkeye's is
  still open.
- Seán's concern: "the proximity of the high-power streaming antenna to the
  flight-critical GPS and Lora ones."
- Alex asked whether it gets its own supply or comes through Churro. Arnav: the
  payload bay, a separate supply "probably".

None of these is a row in [decisions.md](decisions.md) yet.

## Must demonstrate

- Live video on the ground from its camera, at the range of each flight.
- With Hawkeye transmitting at full power, no loss of GNSS fix and no extra
  LoRa or CATS packet loss, on the bench and in the integrated vehicle.
- Off when not in use, and silent in the pit until allowed (IREC DTEG 4.3.4–4.3.7).
- Run time on its own pack for the whole countdown and flight.

## Interfaces

| With | What | State |
| --- | --- | --- |
| Core avionics (Burrito, Churro, CATS Vega) | No wire and no message. Shared space only: the av-bay and the RF window | Stated 13 Dec |
| RF | A frequency plan shared with Ogma2: GNSS L1, Burrito's LoRa (868 MHz in Europe, 902–928 MHz in the US), the CATS Vega's 2.4 GHz link, Hawkeye | Open |
| Access panel (Alex, Rory) | A switch for Hawkeye, and charging if it joins the EuRoC charging bus | Open |
| Other cameras | The other three cameras only record and are separate from Hawkeye. They don't transmit, so they stay out of the frequency plan | Stated 14 Dec |
| Structures (Jay) | The camera's mount and window, its lead to the hub, mass and space | Open |

## External rules

From Ogma2's [rules sweep](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/requirements/2026-11-21-rules-sweep.md)
(EuRoC SRD Issue 1.1, the 2026 issue; IREC 2027 DTEG and R&R REV P1). Paraphrased; check the source.

IREC DTEG 4.3.4–4.3.7 (transmitters in the pit, off when unused, quick frequency
change); DTEG 4.4 and the Student Band Plan; DTEG 6.12 and Appendix B (wiring);
DTEG 6.17 (batteries); R&R-3.4.1.2, 3.4.2.1, 3.4.2.2 (payload or vehicle
subsystem). EuRoC LV-0300–0320 (batteries, access, 6 h); LV-0480–0500 (wiring,
cryo-rated insulation near N₂O); LV-0780–0820 (RF window and antennas);
LV-0840–0910 (payloads); Appendix C (charging bus).

## Parts one person can own (rough, not decided yet)

1. The link: band, transmitter, antennas, the ground receiver and display
2. The camera: its position, window and lead to the hub
3. Power: the pack, run time, the switch and charging
4. Coexistence: the frequency plan and the bench test against GNSS, LoRa and CATS

## State

Repository created 14 December 2026. No requirements, schematic, layout or
firmware yet. Open questions are in [decisions.md](decisions.md#open) and
[requirements](docs/requirements/README.md).
