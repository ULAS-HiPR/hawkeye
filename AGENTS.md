# Hawkeye engineering and documentation instructions

Copied from Ogma2's layout, like Fajita. Read [Ogma2's AGENTS.md](https://github.com/ULAS-HiPR/Ogma2/blob/main/AGENTS.md) for the
full version; this file keeps what applies here.

## Read order

1. `decisions.md`
2. `current-system.md`
3. `docs/requirements/README.md` and the relevant file under `interfaces/`
4. `project-log.md`, newest entries last
5. The specific datasheet, measurement or test evidence needed

## Documentation rules

- `current-system.md` is the prose baseline: what is true now.
- `decisions.md` records every decision with its status. A proposal anywhere
  becomes design only when it appears there as Decided and `current-system.md`
  reflects it. Only the owner (Richard) marks a row Decided.
- `project-log.md` is append-only. Correct an old conclusion with a new dated
  entry; don't rewrite history.
- `interfaces/` owns contracts with the rest of the vehicle. Hawkeye has no
  wire or message to core avionics; anything that changes that is a decision
  agreed with Seán and recorded in Ogma2 as well.
- Keep observed, stated, decided, inferred, guessed and unknown distinct.
- Quote the rule number (IREC DTEG or R&R, EuRoC LV-, SE- and others) where one applies.

## Design rules

- Every part needs a named job, a failure boundary and a test.
- Real parts only: cite the datasheet; never invent a part number or rating.
- No LiPo. Li-ion only in cylindrical metal cans (IREC DTEG 6.17, EuRoC LV-0300).
- Hawkeye must never degrade the GNSS, LoRa or CATS links. Prove it on the bench
  before it flies.
- Anything that flies uses keyed, shrouded, positive-locking connectors.
- Simplest design that meets the requirement. No flexibility nobody asked for.
- Buy nothing before the options are compared on paper.

## Collaboration rules

- `main` is reviewed truth. Keep commits bounded: don't mix a design decision,
  prose cleanup and an unrelated import.
- A design change updates `decisions.md`, `current-system.md`, the affected
  interface, and appends `project-log.md`, in the same commit.
- Never commit credentials, private correspondence, personal data or raw
  model output. This repository is public.
