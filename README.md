# ALIP — AI Lab & Infrastructure Program

**Codename: Aletheia Structura**

> Build the laboratory as deliberately as the systems that will run inside it.

ALIP is an independent program for designing, building, operating and evolving a controlled physical AI research laboratory. It provides the computational, environmental, operational and institutional foundation for multiple independent research initiatives, including but not limited to DAIDP.

**Status (2026-12-09): Pre-Phase-1 — substantial architectural definition recovered; physical deployment and operational validation are not verified.** See [PROJECT_STATUS.md](PROJECT_STATUS.md).

## Mission

> To design, build, and operate a controlled AI infrastructure laboratory that enables deterministic, reproducible, and governance-driven AI systems research while supporting scalable expansion into broader controlled AI initiatives.

ALIP is neither a single AI application nor a hardware shopping list. Its scope encompasses facilities, power, cooling, compute, storage, networking, research execution environments, operational governance, validation, financing, risk and intellectual property. The laboratory is intended both to support AI research and to enable research into the infrastructure and execution conditions underlying AI systems.

## Governing principles

1. Infrastructure growth must be staged and milestone-driven.
2. Facility capacity must precede compute scaling.
3. Deterministic and reproducible execution environments are mandatory.
4. Hardware acquisition must be architecturally justified and phase-aligned.
5. Phase-3 End-State Architecture is declared before Phase-1 deployment.
6. Grant positioning must align with infrastructure realism and governance integrity.
7. IP and disclosure discipline must be maintained prior to public technical exposure.
8. Expansion must be evidence-driven, not capacity-driven.

Human authority, explicit change control, evidence preservation and controlled failure behavior apply throughout the program. Determinism is a research objective requiring workload-specific validation, not a claim that all AI workloads are inherently bitwise deterministic.

## Architectural role

```mermaid
flowchart TB
    A["Independent AI research initiatives"]
    B["Governed execution and shared research services"]
    C["ALIP laboratory operations and validation"]
    D["Compute, storage and segmented networking"]
    E["Facility, power, cooling and physical security"]
    A --> B --> C --> D --> E
```

ALIP remains structurally independent of DAIDP and any other downstream project. Projects retain their own application logic, intellectual property and development authority. Shared infrastructure interfaces and resource allocation policies remain to be specified; the diagram is a target relationship, not a deployed topology.

Potential workloads include local inference, multi-model experimentation, retrieval and embeddings, model evaluation, practical fine-tuning, deterministic replay, infrastructure benchmarking and governed long-running services.

## Phase architecture

| Phase | Purpose | Rack ceiling | Minimum electrical headroom |
|---|---|---:|---:|
| Phase-1 | Deterministic infrastructure baseline | 1 | 20% |
| Phase-2 | Controlled scaling and sustainable multi-initiative operation | 3 active | 25% |
| Phase-3 | Declared maximum intended architecture | 6 | 30% |

The ceilings are architectural constraints, not installed equipment or procurement commitments. Headroom calculation and electrical design must be formally engineered and validated.

### Phase-1 — Deterministic Infrastructure Baseline

Establish a minimal viable dedicated laboratory with stable power and cooling, limited-node compute, structured storage, backups, network isolation, human authorization and reproducibility evidence. Multi-rack deployment is prohibited. Controlled shutdown following component failure is acceptable.

[Phase-1 baseline](phases/phase_1/PHASE_1_INFRASTRUCTURE_BASELINE.md)

### Phase-2 — Controlled Scaling

Introduce multi-node research, concurrent workloads, tiered redundant storage, network segmentation, stronger governance and mandatory graceful degradation.

**Phase-2 is a valid indefinite operational configuration, not a mandatory stepping stone to Phase-3.** Continued operation requires sustained stability, validated resilience, current governance records, active risk management and incident logging.

[Phase-2 framework](phases/phase_2/PHASE_2_CONTROLLED_SCALING.md)

### Phase-3 — Declared End-State Architecture

Define the maximum intended laboratory envelope before Phase-1 deployment. The target includes multi-rack infrastructure, structured cooling, dedicated management roles, formal storage tiers, segmented networking and documented failure-mode testing.

Expansion beyond Phase-2 is optional and must be justified by validated resource demand, funding alignment, research requirements or institutional needs. Prestige and speculative capacity are not valid triggers.

[Phase-3 declaration](phases/phase_3_end_state/PHASE_3_ARCHITECTURE_DECLARATION.md)

Phase transitions require explicit documentation, validation evidence, governance review and risk register updates. Phase skipping and architectural regression are prohibited; temporary capacity reductions do not change phase classification. Later S1 amendments establish the Phase-2 steady-state posture and rack ceilings; older phase documents remain preserved pending formal reconciliation.

## Graceful degradation

ALIP prioritizes hardware protection, research continuity and controlled reduction of capacity over uncontrolled failure or uptime at any cost.

- Phase-1: graceful degradation optional; safe shutdown acceptable.
- Phase-2: graceful degradation required, including proportionate cooling and circuit resilience, monitoring, workload prioritization and protection of critical workloads.
- Phase-3: failure behavior must be documented, tested, logged and validated.

The exact throttling hierarchy, failure thresholds, automation and emergency procedures remain to be engineered. Safety takes precedence over continued operation.

See [S1, sections 8–9](governance/S1_phase_architecture_definition/S1_PHASE_ARCHITECTURE_DEFINITION.md).

## Facility and infrastructure strategy

Facility capacity governs compute growth. Suitable commercial or industrial space must support dedicated electrical distribution, expandable cooling, physical access control, rack-compatible layout, networking and future expansion. Residential environments are excluded from the formal facility baseline.

Historical planning explored a roughly 2,000–2,500 sq ft expansion-capable shell, a smaller filtered environmental pod for initial equipment, and lease versus ownership options. These are planning assumptions, not selected property or engineered construction specifications.

Power and cooling must precede compute additions. Hardware selection is workload-driven, emphasizing memory capacity, sustained stability, support lifecycle and reproducibility compatibility rather than specific product models. Storage evolves from structured drives to formal execution, dataset, artifact and archival tiers. Network architecture evolves toward separated research, management and external-access boundaries.

See the [property evaluation checklist](facility/S2_facility_requirements/PROPERTY_TOUR_CHECKLIST.md).

## Subsystem registry

S0 defines the authoritative program structure. The following table reports recovered document coverage, not formal lifecycle approval or implementation.

| ID | Subsystem | Recovered documentation |
|---|---|---|
| S0 | [Project Index & Governance Spine](project_index/S0_MASTER_INDEX.md) | Populated |
| S1 | [Phase Architecture Definition](governance/S1_phase_architecture_definition/S1_PHASE_ARCHITECTURE_DEFINITION.md) | Populated; later amendments restored |
| S2 | [Facility Requirements & Site Envelope](facility/S2_facility_requirements/S2_FACILITY_REQUIREMENTS_AND_SITE_ENVELOPE.md) | Populated |
| S3 | [Power & Cooling Architecture](facility/S3_power_and_cooling_architecture/S3_POWER_AND_COOLING_ARCHITECTURE.md) | Populated |
| S4 | [Hardware Architecture Trajectory](hardware_architecture/S4_hardware_architecture_trajectory/S4_HARDWARE_ARCHITECTURE_TRAJECTORY.md) | Populated |
| S5 | [Financial Modeling Discipline](financial_model/S5_financial_modeling_discipline/S5_FINANCIAL_MODELING_DISCIPLINE.md) | Populated |
| S6 | [Grant Strategy & Alignment Framework](grants/S6_grant_strategy_and_alignment/S6_GRANT_STRATEGY_AND_ALIGNMENT_FRAMEWORK.md) | Populated |
| S7 | [IP & Disclosure Governance](intellectual_property/S7_ip_and_disclosure_governance/S7_IP_AND_DISCLOSURE_GOVERNANCE.md) | Populated |
| S8 | [Operations & Lab Governance](operations/S8_operations_and_lab_governance/S8_OPERATIONS_AND_LAB_GOVERNANCE.md) | Empty scaffold |
| S9 | [Validation & Benchmarking Framework](validation/S9_validation_and_benchmarking_framework/S9_VALIDATION_AND_BENCHMARKING_FRAMEWORK.md) | Empty scaffold |
| S10 | [Risk Model & Failure Containment](risk_register/S10_risk_model_and_failure_containment/S10_RISK_MODEL_AND_FAILURE_CONTAINMENT_ARCHITECTURE.md) | Empty scaffold |
| S11 | [External Partnerships & Institutional Interface](governance/S11_external_partnerships_and_institutional_interface/S11_EXTERNAL_PARTNERSHIPS_AND_INSTITUTIONAL_INTERFACE.md) | Empty scaffold |

The original S0 registry still lists S1–S11 as PLANNED. Formal status reconciliation remains outstanding.

## Research evidence and governance

ALIP is intended to preserve sufficient execution context to recreate experiments and investigate differences: hardware, software and model identities, inputs, parameters, environmental conditions, authorization, outputs and validation results. Workload-specific repeatability criteria, operational procedures and evidence schemas remain to be developed.

Historical scaffolds establish dedicated milestone, risk, governance, validation, incident, grant, IP, financial, facility and hardware tracking records. Empty ledgers do not constitute evidence of completed work.

The [Universal Handoff Template](documentation/UNIVERSAL_HANDOFF_TEMPLATE_MASTER_v5.md) preserves historical development and continuity discipline.

## Financial, funding and IP discipline

Capital deployment must be phase-aligned, facility-aligned and financially justified. Grant eligibility and funding strategy should be evaluated before major acquisition; grant alignment does not establish an award or require every purchase to be grant-funded. Financial planning must include operating costs and contingency reserves.

Legal entity formation, ownership, funding eligibility and IP protection remain unverified. Public disclosure and collaboration must respect the S7 review requirements and independent project ownership boundaries.

## Current maturity and next checkpoint

Historical recovery restored 33 files, including 13 substantive documents, 16 empty scaffolds, three historical state/tree records and a recovery provenance report. Eight of twelve subsystem documents are populated and all three phase definitions are present. No physical laboratory deployment, approved bill of materials, selected facility, funded budget or operational acceptance results are established by the repository.

Next work is architectural consolidation, S8–S11 development, measurable validation criteria, facility and financial feasibility, and a Phase-1 reference implementation plan. These are proposed next activities, not lifecycle approvals.

- [Current project status](PROJECT_STATUS.md)
- [Historical recovery provenance](documentation/HISTORICAL_ARTIFACT_RECOVERY_2026-12-09.md)
- [Historical conversation archives](extracted_chats/)
- [Historical checkpoint](CURRENT_STATE.txt) — not current status

## License

No license has been assigned. Until a license is added, all rights are reserved by the project owner.
