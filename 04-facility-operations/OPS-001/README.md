# OPS-001 | Inlet temperature alarm and shift handoff

[Try the interactive round](https://xavier-neal.github.io/#rounds) | [Download the readings](./readings.csv)

This is a desk exercise with synthetic data. The alert setting belongs to the exercise only. The equipment names and work order are fictional.

## Round sheet

| Time | A inlet | B inlet | Common bus |
|---|---:|---:|---:|
| 07:00 | 22 C | 22 C | 480 V |
| 07:05 | 24 C | 22 C | 480 V |
| 07:10 | 27 C | 23 C | 480 V |
| 07:15 | 30 C | 23 C | 480 V |

## What changed

I flagged readings at or above 28 degrees Celsius. A rose 8 degrees in 15 minutes while B rose 1. Their difference widened from zero to 7 degrees. At 07:10 A was still below the alert setting. I can identify the first recorded breach at 07:15, but the five-minute samples do not tell me exactly when it crossed.

A local airflow change and a sensor issue could both explain the difference. The four voltage samples alone cannot confirm that cooling equipment ran continuously. I would keep the cause open until someone compares nearby sensors and the cooling alarm history.

## Sample work order

| Field | Entry |
|---|---|
| Reference | SIM-001 |
| State | Open, awaiting acknowledgement |
| Asset | Rack A inlet temperature sensor |
| Observed | 07:15, 30 C against a 28 C exercise threshold |
| Impact | Elevated indicated inlet temperature. No server health data supplied. |
| Requested owner | Shift lead |
| Requested review | Compare adjacent readings, sensor history and cooling alarms for 07:00 through 07:15. |
| Actions recorded | Trend documented. No equipment changes. |
| Next update | Record acknowledgement time, assigned reviewer, latest readings and evidence for any diagnosis. |

## Handoff

At 07:15 I would report the 30 C reading at A, the 23 C comparison at B and the unresolved cause. I would leave the record open for follow-up. There is no recovery reading in this dataset.
