# CTRL-001 · What does a cleared flow alarm tell me?

The simulated transfer restores service while one pump stays unavailable. I would record the loss of redundancy separately from the return of flow.

| Exercise | Compare | Expected observation |
|---|---|---|
| Standby transfer | Seconds 3 and 4 | Flow changes from zero to 10 L/s |
| Standby transfer | Second 20 | Standby running, duty pump unavailable |
| Total loss | Seconds 11 and 12 | Inlet rises from 27 to 28 °C with no flow |
| Probe fault | Second 20 | Primary 32 °C, reference 22 °C |

**Simulated work order** — Duty pump unavailable after transfer. Capture the event time, pump states, flow and inlet trend. Escalate the redundancy loss and keep the initiating cause open for investigation. Include the work order in the shift handoff.

The model uses fixed sequences. It cannot predict a facility’s actual thermal response or establish the cause of a trip. The exercise thresholds are specific to this simulator.

[Run the exercise](https://xavierneal.dev/operations/) · [Model](https://github.com/xavier-neal/xavier-neal.github.io/blob/main/src/plant.mjs) · [Test cases](https://github.com/xavier-neal/xavier-neal.github.io/blob/main/test/plant.test.mjs)

Run `node --test test/plant.test.mjs` from the website repository to reproduce the automated checks.
