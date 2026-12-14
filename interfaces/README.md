# Interfaces

Contracts between Hawkeye and the rest of the vehicle. The summary is in
[current-system.md](../current-system.md#interfaces).

| Contract | Covers | State |
| --- | --- | --- |
| Frequency plan | Every transmitter and receiver on each rocket, its band and power, and the coexistence test | Not written; Richard's first draft this break |
| Access panel | Hawkeye's switch, and charging if it joins the EuRoC charging bus | Not written |
| Other cameras | The other three cameras only record and are separate from Hawkeye; none transmits (Seán, 14 Dec) | Nothing to write unless that changes |

Hawkeye has no wire or message to Burrito, Churro or the CATS Vega. Ogma2
controls the core's side: [Ogma2's interfaces](https://github.com/ULAS-HiPR/Ogma2/blob/main/interfaces/README.md). A real
boundary change has to be agreed with the other owner and verified at both ends.
