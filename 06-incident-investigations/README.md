# INC-001 · Flow recovered. Can the incident close?

In this simulated incident, flow returned to 10 L/s while the inlet still read 30 °C, above the exercise threshold of 28 °C.

| Time | Evidence | Interpretation |
|---|---|---|
| 02:06 | 10 L/s, pump running | Baseline |
| 02:08 | 8 L/s, steady IT load | Cooling delivery is changing |
| 02:10 | Strainer differential rises from 12 to 46 kPa | A restriction is plausible |
| 02:12 | High inlet alarm at steady pump speed | Escalate the temperature and flow trends |
| 02:14 | 31.8 °C and 31.6 °C on separate probes, 4.2 L/s | A single faulty probe is unlikely |

The scripted inspection confirms debris. The trend alone does not identify the material.

**Shift handoff** — Flow recovered. Inlet remains high. Keep the incident open with the cooling team and confirm both readings stabilize below the exercise threshold across repeated samples.

## Four other cases

- A drive trip leaves the initiating fault unknown even after standby transfer.
- Disagreeing probes warrant an independent check. The scenario supplies calibration evidence.
- A provider notice confirms an upstream interruption without identifying its cause.
- The workload owner confirms an unplanned batch launch. Compare load and temperature timestamps.

The five exercises use scripted events and fixed choices. Tests check sample alignment and supported responses. Site escalation rules and actual recovery criteria vary.

[Run the exercise](https://xavierneal.dev/incident/) · [Model](https://github.com/xavier-neal/xavier-neal.github.io/blob/main/src/incidents.mjs) · [Test cases](https://github.com/xavier-neal/xavier-neal.github.io/blob/main/test/workspace.test.mjs)

Run `node --test test/workspace.test.mjs` from the website repository to reproduce the automated checks.
