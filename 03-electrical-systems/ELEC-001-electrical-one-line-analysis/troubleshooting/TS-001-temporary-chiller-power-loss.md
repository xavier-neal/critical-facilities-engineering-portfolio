# TS-001 — Temporary Chiller Power Loss

## Scenario Information

| Category | Details |
|---|---|
| Scenario ID | TS-001 |
| Parent Project | ELEC-001 |
| Author | Xavier Neal, MPH |
| Technical Discipline | Electrical Systems |
| Reference System | UConn Chiller Plant — USS-2 |
| Reference Drawing | E-300, Detail 1 |
| Evidence Type | Hypothetical troubleshooting case study |
| Difficulty | Foundational |
| Version | 0.1 |
| Status | In Development |

## 1. Scenario Overview

A hypothetical temporary chiller becomes unavailable during normal facility operations. Other equipment supplied by the USS-2 electrical distribution system is assumed to remain operational.

The objective is to evaluate potential electrical failure locations, assess operational consequences, and develop a structured diagnostic approach without performing physical electrical intervention.

## 2. Initial Conditions

The following conditions are assumed for this educational scenario:

- The temporary chiller is reported unavailable.
- Other USS-2 downstream equipment remains operational.
- The condition of the temporary chiller feeder breaker is unknown.
- The condition of the downstream disconnect is unknown.
- No electrical measurements have been provided.
- The root cause has not been established.

## 3. System Reference

![USS-2 Electrical One-Line Diagram](../diagrams/uss-2-one-line.png)

### Electrical Distribution Path

XFMR-2 → Main Circuit Breaker → USS-2 Distribution Bus → Temporary Chiller Feeder Breaker → Downstream Disconnect and Temporary Cabling → Temporary Chiller

### Relevant Equipment Ratings

| Equipment | Documented Rating |
|---|---|
| Transformer | 4160–480 V, three-phase, 60 Hz |
| Main circuit breaker | 4000 AF / 2500 AT |
| USS-2 distribution bus | 480 V, three-phase, three-wire |
| Distribution continuous rating | 3500 A |
| Temporary chiller feeder breaker | 1600 AF / 1000 AT |
| Feeder protection | LSIG |

The simplified reconstruction omits selected downstream equipment and connection details. The original E-300 drawing remains the primary reference.

## 4. Operational Impact Assessment

Loss of temporary chiller availability could reduce available cooling capacity and affect the facility's ability to maintain required thermal conditions.

Potential consequences include:

- Reduced cooling capacity.
- Increased demand on remaining cooling equipment.
- Reduced operational redundancy, where applicable.
- Elevated temperatures in served areas.
- Increased risk of additional equipment interruptions.

Actual consequences depend on cooling demand, available redundancy, system configuration, and operating conditions.

## 5. Safety Considerations

Electrical distribution equipment presents potentially severe shock and arc-flash hazards.

The appropriate initial response is to recognize the abnormal condition, communicate it through approved reporting channels, and avoid unauthorized electrical intervention.

No breaker operation, equipment reset, energized testing, enclosure opening, or physical intervention is assumed or authorized in this scenario.

## 6. Diagnostic Hypotheses

| Hypothesis | Supporting Reasoning | Information Required |
|---|---|---|
| Temporary chiller feeder protection operated | Failure appears limited to one downstream branch | Breaker status and available protection event records |
| Downstream disconnect or fuse issue | A downstream interruption could isolate the temporary chiller | Authorized equipment status information |
| Temporary cable or connection fault | The temporary connection introduces additional electrical dependencies | Qualified inspection findings and maintenance records |
| Internal chiller electrical fault | The equipment may be unavailable despite an available upstream supply | Chiller controller alarms and service diagnostics |
| Chiller control or interlock condition | Equipment may be prevented from operating without a complete loss of electrical supply | Control system alarms and permissive status |
| Shared upstream distribution failure | Possible, but less consistent with the assumed availability of other USS-2 loads | Confirmed upstream equipment and load status |

## 7. Diagnostic Reasoning

The reported availability of other USS-2 loads makes a localized downstream problem a stronger initial hypothesis than a complete loss of the shared distribution bus.

However, equipment availability reports alone do not establish electrical conditions or eliminate partial upstream failures.

Additional evidence is required before identifying a root cause.

The diagnostic approach prioritizes information gathering, system dependency analysis, operational impact assessment, and escalation to qualified personnel.

## 8. Escalation and Communication

An initial incident report should communicate:

- Affected equipment and reported abnormal condition.
- Time of detection, if available.
- Known and unknown system conditions.
- Potential cooling capacity implications.
- Relevant alarms or equipment status information.
- Required support from qualified personnel.
- Outstanding diagnostic questions.

## 9. Preliminary Conclusion

Based on the hypothetical initial conditions, the temporary chiller branch and associated downstream equipment represent reasonable areas for further investigation.

The available information is insufficient to establish a confirmed root cause.

This scenario demonstrates foundational electrical distribution interpretation, diagnostic reasoning, infrastructure dependency awareness, and safety-conscious escalation.

## 10. Lessons Learned

- Electrical one-line diagrams support equipment dependency analysis.
- A localized equipment failure does not necessarily indicate a shared upstream failure.
- Breaker ratings do not establish actual operating current.
- Equipment unavailability does not necessarily establish loss of electrical supply.
- Diagnostic conclusions require supporting evidence.
- Electrical safety and authorization requirements take priority over restoration speed.

## Reference Documentation

- [Parent Project — ELEC-001](../README.md)
- [Electrical Diagram Documentation](../diagrams/README.md)
- [Original UConn Engineering Bid Documents](https://biznet.ct.gov/SCP_Documents/Bids/46903/UConn_Chiller_Plant_Bid_Documents_01-15-18.pdf)

## Disclaimer

This case study is a hypothetical educational exercise. It does not represent an actual equipment failure, field investigation, operational procedure, or completed hands-on troubleshooting activity.

## Revision History

| Version | Date | Description |
|---|---|---|
| 0.1 | December 17, 2026 | Established initial hypothetical scenario and diagnostic framework |

---

[Return to Troubleshooting](./README.md) | [Return to ELEC-001](../README.md)
