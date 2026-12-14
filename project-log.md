# Project Log

Append-only; oldest to newest. Add a dated correction instead of rewriting an
earlier entry. Spelling and broken links may be corrected in place.

[`current-system.md`](current-system.md) is the canonical snapshot. This log
preserves how it changes.

## 13 December 2026: Hawkeye starts

### Context

Seán proposed live video streaming for both 2027 rockets in Discord: "I think we absolutely need live video streaming in our IREC and EUROC rockets." He didn't want it as a side job, because "when I hear secondary responsibility / nice to have, I hear: likely not happening." So it became a project with an owner and its own forum post, "Hawkeye - IREC 27 & EUROC 27".

### Stated in Discord

- Owner: Richard Makendi. Helpers: Arnav and Donnacha.
- Hawkeye is designed into the av-bay from the start, runs on its own battery and never talks to core avionics.
- Seán's concern is "the proximity of the high-power streaming antenna to the flight-critical GPS and Lora ones."
- Jay set four cameras: the recovery plate (Recovery's), the nose looking at the canards, the RADAX joint looking out, and the boattail looking down. "We are not having one looking at the electronics."
- Alex asked whether Hawkeye gets its own supply or comes through Churro. Arnav said it goes in the payload bay, "probably" on a separate supply.

### Open

Everything in [requirements](docs/requirements/README.md). Nothing is chosen: no band, no camera, no transmitter, no battery.

### Next

Richard's first three steps are in the [Notion brief](https://app.notion.com/p/436cc5f72fe281b39957f680818731c6).

## 14 December 2026: repository created

- Seán asked for this repository to be set up the way Fajita is arranged.
- Seeded from the Notion brief and the 13 December discussion: purpose, what it
  must demonstrate, interfaces, external rules from Ogma2's rules sweep, the
  parts one person can own, and the open questions (as Open rows in
  `decisions.md` and as questions in the requirements).

## 14 December 2026: one camera, not four

- Seán: Hawkeye has one camera, not four; the others are different. The
  13 December entry lists Jay's four camera positions; those stand, but only
  one camera is Hawkeye's. Which one is open (HK-10).
- Updated `current-system.md`, the camera questions (HK-10 to HK-14, HK-19,
  HK-20) and the interfaces table to match. HK-10 to HK-12 now ask different
  questions than they did at creation.

## 14 December 2026: the other three cameras only record

- Seán: the other three cameras only record. None of them transmits, so the
  frequency plan covers Hawkeye's link alone among the cameras. HK-11 is
  answered except for who owns them.
