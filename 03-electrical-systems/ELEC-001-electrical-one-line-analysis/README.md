
# ELEC-001 — Electrical One-Line Diagram Analysis

## Project Information

| Category | Details |
|---|---|
| Project ID | ELEC-001 |
| Author | Xavier Neal |
| Technical Discipline | Electrical Systems |
| Evidence Type | Educational technical document analysis |
| Curriculum Alignment | Module 620 — Basic Technician and Safety Skills |
| Reference System | University of Connecticut Chiller Plant |
| Primary Drawing | E-300, Detail 1 |
| Project Status | In Development — Technical Review Pending |
| Version | 0.4 |

## Executive Summary

This project examines electrical distribution infrastructure documented in the University of Connecticut Chiller Plant engineering bid package, with an emphasis on Unit Substation USS-2 and its proposed temporary chiller connection.

The analysis identifies transformer specifications, electrical distribution ratings, protective devices, downstream feeder relationships, and equipment dependencies.

The project also examines how temporary cooling infrastructure can support operational continuity during planned facility modifications.

This educational analysis develops technical competencies relevant to critical facilities, data center infrastructure, and engineering operations.

## Project Objectives

- Navigate a multidisciplinary engineering drawing package.
- Interpret electrical drawing symbols and equipment annotations.
- Identify electrical distribution and protection equipment.
- Extract and document electrical equipment ratings.
- Trace electrical distribution pathways from source to load.
- Understand electrical and mechanical equipment dependencies.
- Apply foundational electrical calculations.
- Recognize operational reliability and electrical safety considerations.
- Develop structured technical documentation skills.

## Reference Documentation

**University of Connecticut — Chiller Plant Bid Documents**

- Document date: January 15, 2018
- Project number: 902109
- Document classification: Engineering bid documents

[View Original Engineering Documentation](https://biznet.ct.gov/SCP_Documents/Bids/46903/UConn_Chiller_Plant_Bid_Documents_01-15-18.pdf)

### Electrical Drawing Register

| Sheet | Drawing Description |
|---|---|
| E-300 | Electrical One-Line Diagrams — CUP |
| E-301 | Electrical One-Line Diagrams — COGEN |
| E-302 | Electrical One-Line Diagrams — CUP — Alternate No. 2 |
| E-303 | Electrical One-Line Diagrams — CUP — Alternate No. 2 |

### Primary Drawing Details

| Detail | Description |
|---|---|
| E-300, Detail 1 | USS-2 Proposed One-Line Diagram — Temporary Chiller Connection |
| E-300, Detail 2 | USS-2 Proposed Elevation |

Detail 1 illustrates electrical distribution relationships and the proposed temporary chiller connection. Detail 2 provides a corresponding physical front elevation of the unit substation.

The detailed analysis presented in this revision is limited to these drawing details.
## Electrical One-Line Diagram Reconstruction

A simplified electrical one-line diagram was reconstructed using Draw.io to illustrate the USS-2 electrical distribution configuration documented in UConn Chiller Plant drawing E-300, Detail 1.

The reconstruction illustrates the relationship between the step-down transformer, main circuit breaker, distribution bus, downstream protective devices, and connected equipment.

### Diagram Preview

![USS-2 Electrical One-Line Diagram](./diagrams/uss-2-one-line.png)

### Supporting Technical Artifacts

| Artifact | Format | Access |
|---|---|---|
| Electrical One-Line Diagram | PNG | [View Diagram](./diagrams/uss-2-one-line.png) |
| Printable Technical Drawing | PDF | [View PDF](./diagrams/uss-2-one-line.pdf) |
| Editable Diagram Source | Draw.io | [View Source File](./diagrams/uss-2-one-line.drawio) |
| Diagram Documentation | Markdown | [View Documentation](./diagrams/README.md) |

### Artifact Verification

The PNG and PDF files were opened and visually reviewed following upload to GitHub. The editable Draw.io source file was reopened to confirm that the diagram remained accessible and editable.

### Scope and Limitations

This reconstruction is intended for educational technical analysis. Selected components and drawing details have been omitted for clarity. It does not represent an independently validated engineering design or an as-built drawing and is not intended for construction, installation, or operational use.


## Technical Background

An electrical one-line diagram is a simplified representation of an electrical power system that illustrates relationships between electrical sources, distribution equipment, protective devices, and connected loads.

In three-phase electrical systems, a single line can represent multiple phase conductors, allowing complex electrical infrastructure to be documented in a more readable format.

One-line diagrams support system familiarization, maintenance planning, troubleshooting, equipment identification, and electrical safety awareness.

## Analysis Methodology

The technical review follows a structured approach:

1. Review the engineering drawing index.
2. Identify the applicable electrical one-line drawing.
3. Verify the drawing title and design configuration.
4. Identify electrical equipment and associated ratings.
5. Trace electrical distribution relationships.
6. Examine electrical and mechanical equipment dependencies.
7. Perform illustrative electrical calculations.
8. Document observations and supporting references.
9. Identify operational implications and analytical limitations.

## Equipment Identification and Specifications

### Transformer XFMR-2

| Parameter | Drawing Specification |
|---|---|
| Equipment Identifier | XFMR-2 |
| Equipment Type | Dry-type transformer |
| Capacity Ratings | 1,500 / 2,025 / 2,700 kVA |
| Primary Voltage | 4,160 V |
| Secondary Voltage | 480 V |
| Phase | Three-phase |
| Frequency | 60 Hz |
| Impedance | 5.75% |
| Temperature Rise Annotation | 80/150°C |
| Winding Configuration Shown | Delta–grounded wye |
| Source | E-300, Details 1 and 2 |

The transformer provides voltage transformation from the incoming 4,160 V electrical supply to the 480 V distribution system.

The multiple kVA ratings are associated with different thermal and cooling conditions indicated by the transformer annotation. These ratings should not be interpreted as simultaneous capacities.

### Unit Substation USS-2

| Parameter | Drawing Specification |
|---|---|
| Equipment Identifier | USS-2 |
| Distribution Voltage | 480 V |
| Distribution Configuration | Three-phase, three-wire |
| Continuous Bus Rating | 3,500 A |
| AIC Annotation | 40,000 A |
| Main Breaker Frame Rating | 4,000 AF |
| Main Breaker Trip Rating | 2,500 AT |
| Main Breaker Protection | LSIG |
| Source | E-300, Detail 1 |

USS-2 distributes electrical power to multiple downstream circuits serving mechanical and facility infrastructure.

The bus continuous current rating, breaker frame rating, breaker trip rating, and interrupting capacity represent different electrical characteristics and must not be treated as interchangeable values.

### Downstream Feeder Breaker Register

| Connected Equipment | Frame Rating (AF) | Trip Rating (AT) | Protection |
|---|---:|---:|---|
| MCC-EM | 800 | 400 | LSIG |
| Central Fire Pump | 2,000 | 2,000 | LSIG |
| MCC-CHP | 1,600 | 1,200 | LSIG |
| MCC-CCP1 | 1,600 | 1,200 | LSIG |
| MCC-CCP2 | 2,000 | 1,200 | LSIG |
| Temporary Chiller Feeder | 1,600 | 1,000 | LSIG |

**Source:** E-300, Detail 1.

The equipment identifiers are retained as shown on the reference drawing. Expanded meanings of individual MCC identifiers require additional documentation.

Feeder breaker ratings represent equipment protection characteristics and do not establish actual operating current or connected demand.

### Temporary Chiller Connection

| Parameter | Drawing Specification |
|---|---|
| Connected Equipment | South Loop Temporary Chiller |
| Upstream Breaker Frame | 1,600 AF |
| Upstream Breaker Trip | 1,000 AT |
| Upstream Breaker Protection | LSIG |
| Fused Switch Annotation | 1,200 AS |
| Fuse Annotation | 1,000 AF |
| Connection Type | Single-point connection |
| Source | E-300, Detail 1 |

The proposed temporary chiller connection provides a dedicated electrical distribution pathway for temporary cooling equipment.

The drawing specifies that the temporary chiller connection is to be provided before commencement of Phase 1 work.

## Electrical Terminology

| Abbreviation | Meaning |
|---|---|
| XFMR | Transformer |
| USS | Unit substation |
| MCC | Motor control center |
| AF | Ampere frame in breaker annotations |
| AT | Ampere trip |
| AS | Ampere switch |
| AIC | Ampere interrupting capacity |
| LSIG | Long-time, short-time, instantaneous, and ground-fault protection |
| kVA | Kilovolt-amperes |
| Hz | Hertz |
| 3Ø | Three-phase |
| 3W | Three-wire |
| Z | Impedance |

In the fused switch annotation, AF is interpreted as ampere fuse rather than ampere frame. This interpretation should be confirmed against the applicable electrical legend.

## Source-to-Load Power Distribution Analysis

The electrical distribution pathway identified in E-300, Detail 1, consists of the following stages:

1. Incoming 4,160 V electrical supply.
2. Voltage transformation through XFMR-2.
3. Distribution at 480 V.
4. Main circuit breaker protection.
5. Electrical distribution through the USS-2 bus.
6. Individual downstream feeder breakers.
7. Connected motor control centers, fire pump equipment, and the proposed temporary chiller connection.

The temporary chiller pathway includes an upstream feeder breaker and a downstream fused switching device before the temporary chiller connection.

This arrangement demonstrates how a common electrical distribution system supports multiple downstream facility functions.

An interruption affecting shared upstream equipment could affect multiple downstream loads. The actual extent of an interruption would depend on the complete system architecture, protective device operation, and available alternate power pathways.

## Applied Electrical Calculations

The following calculations illustrate foundational electrical relationships using the documented transformer and distribution ratings.

These calculations are educational estimates and do not represent measured operating conditions or approved equipment sizing calculations.

### Calculation 1 — Transformer Voltage Ratio

**Formula:**

Voltage ratio = Primary voltage / Secondary voltage

**Calculation:**

4,160 V / 480 V = 8.67

**Result:** Approximately 8.67:1 line-to-line voltage ratio.

The transformer reduces the incoming distribution voltage to the lower voltage required by the downstream electrical system.

### Calculation 2 — Three-Phase Transformer Secondary Current

**Formula:**

I = (kVA × 1,000) / (√3 × V)

Using the 480 V secondary voltage:

| Transformer Capacity | Calculated Secondary Line Current |
|---|---:|
| 1,500 kVA | Approximately 1,804 A |
| 2,025 kVA | Approximately 2,436 A |
| 2,700 kVA | Approximately 3,248 A |

These values represent theoretical three-phase line current at the respective apparent power ratings and nominal secondary voltage.

They do not establish actual transformer loading, permissible operating conditions, or protective device settings.

### Calculation 3 — Distribution Bus Apparent Power

**Formula:**

S = (√3 × V × I) / 1,000

**Calculation:**

S = (√3 × 480 × 3,500) / 1,000

**Result:** Approximately 2,910 kVA.

This calculation expresses the apparent power corresponding to the documented bus current rating at nominal voltage.

It does not establish the usable capacity of the complete electrical system. Transformer ratings, main breaker characteristics, conductor ratings, thermal conditions, and applicable design requirements must also be considered.

## Electrical Protection Analysis

The main breaker and downstream feeder breakers are annotated with LSIG protection.

| Protection Function | General Purpose |
|---|---|
| Long-time | Protection against sustained overcurrent |
| Short-time | Time-delayed protection against higher overcurrent conditions |
| Instantaneous | Rapid interruption under specified high-current conditions |
| Ground-fault | Detection and interruption of specified ground-fault conditions |

The presence of upstream and downstream protective devices illustrates the importance of electrical protection coordination.

However, selective coordination cannot be established from breaker frame and trip ratings alone. Detailed protection settings, time-current curves, available fault current, and supporting engineering studies would be required.

## Operational Reliability and Cooling Continuity

The proposed temporary chiller connection illustrates the relationship between electrical distribution and mechanical cooling infrastructure.

The drawing identifies the temporary connection as a prerequisite to Phase 1 work.

From a critical facilities perspective, this demonstrates the importance of considering equipment dependencies and temporary infrastructure when planning facility modifications.

Relevant operational considerations include:

- Electrical availability for cooling equipment.
- Coordination between electrical and mechanical systems.
- Temporary infrastructure readiness.
- Identification of shared upstream dependencies.
- Maintenance planning and change management.
- Verification of system documentation before operational decisions.

The drawing does not independently establish that cooling redundancy, sufficient cooling capacity, or uninterrupted operation will be maintained.

## Technical Findings

| Finding | Supporting Reference | Operational Significance |
|---|---|---|
| XFMR-2 provides 4,160 V to 480 V transformation. | E-300, Detail 1 | Establishes the relationship between incoming and downstream distribution voltage. |
| USS-2 has a documented 3,500 A continuous bus rating. | E-300, Detail 1 | Identifies a distribution equipment rating relevant to capacity analysis. |
| The main breaker has different frame and trip ratings. | E-300, Detail 1 | Demonstrates the importance of distinguishing electrical equipment ratings. |
| Six downstream feeder breakers are identified. | E-300, Detail 1 | Establishes multiple downstream equipment relationships. |
| The temporary chiller has a dedicated proposed feeder pathway. | E-300, Detail 1 | Demonstrates an electrical dependency supporting temporary cooling infrastructure. |
| The temporary connection is required before Phase 1 work. | E-300, Detail 1 | Illustrates infrastructure readiness and maintenance sequencing considerations. |
| The physical elevation identifies corresponding equipment compartments. | E-300, Detail 2 | Connects schematic interpretation with physical equipment identification. |

## Critical Facilities Application

Electrical one-line interpretation is relevant to critical facilities operations because technicians must understand how electrical infrastructure supports equipment availability and operational continuity.

This project develops foundational knowledge relevant to:

- Electrical distribution architecture.
- Equipment identification.
- Upstream and downstream dependencies.
- Critical cooling infrastructure.
- Electrical protection awareness.
- Technical troubleshooting communication.
- Maintenance planning and documentation.
- Operational risk recognition.

## Electrical Safety Considerations

Electrical documentation can support hazard recognition and maintenance planning but does not independently establish a safe working condition.

Electrical work requires appropriate qualification, authorization, hazard assessment, approved procedures, and verification.

Relevant safety principles include:

- Electrical hazard recognition.
- Hazardous energy control.
- Lockout/tagout awareness.
- Identification of potential energy sources.
- Verification of electrical isolation by authorized personnel.
- Escalation of unsafe or uncertain conditions.

This project is not an approved electrical switching, troubleshooting, or isolation procedure.

## Limitations and Assumptions

- The reference drawings are bid documents rather than verified as-built drawings.
- Alternate design configurations may differ from the final installed system.
- The analysis is limited to the identified drawing details.
- Actual equipment condition and operating loads are unknown.
- Protective device settings and coordination have not been verified.
- Available fault current has not been independently calculated.
- Actual redundancy and alternate power pathways have not been established.
- Electrical calculations are illustrative and use nominal drawing values.
- No physical electrical measurements or equipment operations are represented.
- This project is an educational document analysis, not a field inspection or engineering design approval.

## Supporting Safety Training

- OSHA 10-Hour General Industry Training
- NFPA 70E 2024: Standard for Electrical Safety in the Workplace

[View Training Certificates](../../02-certifications-and-training/)

## Project Development Register

| Deliverable | Status |
|---|---|
| Reference document identification | Documented |
| Electrical drawing register | Documented |
| Equipment identification and ratings | Documented |
| Source-to-load distribution analysis | Documented |
| Applied electrical calculations | Recalculated and verified |
| Electrical protection analysis | Initial analysis documented |
| Operational reliability considerations | Initial analysis documented |
| Simplified electrical diagram reconstruction | Completed |
| PNG and PDF technical artifacts | Completed |
| Editable Draw.io source file | Completed |
| GitHub artifact integration | Completed |
| Artifact accessibility and functionality | Verified |
| Scenario-based troubleshooting | Planned |
| Final technical review | In Progress |



## Revision History

| Version | Date | Description |
|---|---|---|
| 0.1 | December 15, 2026 | Initial project scope and reference documentation |
| 0.2 | December 15, 2026 | Added drawing-based equipment specifications, distribution analysis, electrical calculations, and operational reliability considerations |
| 0.3 | December 17, 2026 | Added simplified electrical one-line reconstruction, supporting technical artifacts, and GitHub integration |
| 0.4 | December 17, 2026 | Verified artifact functionality, recalculated electrical results, and updated the project development register |



---

[Return to Electrical Systems](../README.md) | [Return to Main Portfolio](../../README.md)
