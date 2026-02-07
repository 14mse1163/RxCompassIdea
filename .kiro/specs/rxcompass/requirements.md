# Requirements Document: RxCompass™

## Introduction

RxCompass™ is an uncertainty-aware prescription adjudication copilot system designed for clinical decision support in antibiotic stewardship. Built as an agentic AI system using AWS Agentic Core, AWS Bedrock, and Strands, the system orchestrates multiple specialized agents to evaluate candidate prescriptions against full clinical context, uses Value-of-Information (VoI) analysis to identify critical missing data, translates uncertainties into diagnostic plans, and provides evidence-based recommendations with full auditability. The MVP focuses on antibiotic stewardship with renal and hepatic dosing considerations.

## Glossary

- **RxCompass**: The prescription adjudication copilot system built on AWS Agentic Core
- **Orchestrator_Agent**: AWS Agentic Core agent that coordinates the workflow across specialized agents
- **VoI_Agent**: Specialized agent using AWS Bedrock that computes Value-of-Information for missing clinical attributes
- **Safety_Agent**: Specialized agent that enforces deterministic safety constraints using clinical calculators
- **Evidence_Agent**: Specialized agent using Strands for RAG-based evidence retrieval from tiered sources
- **CEG**: Conflict-Aware Evidence Graph that models and resolves evidence conflicts from tiered sources
- **Diagnostic_Agent**: Specialized agent that translates unresolved uncertainty into guideline-mapped test/scan recommendations
- **Simulation_Agent**: Specialized agent that generates counterfactual scenarios for "what-if" analysis
- **Monitoring_Agent**: Specialized agent that tracks evidence source updates and generates impact diffs
- **Adjudication_Status**: System state indicating whether recommendation can be provided (blocked/unblocked)
- **Clinical_Question**: Ranked query about missing patient data that would impact prescription decision
- **Evidence_Source**: Tiered knowledge base stored in Strands (regulatory labels, society guidelines, compendia, literature)
- **Deterministic_Calculator**: Rule-based clinical calculation (Cockcroft-Gault, CKD-EPI, Child-Pugh)
- **Impact_Diff**: Change report showing how evidence updates affect existing regimens
- **Audit_Trail**: Complete provenance record from inputs through reasoning to output
- **Agent_State**: Shared state managed by AWS Agentic Core for inter-agent communication
- **Bedrock_Model**: Foundation model from AWS Bedrock used for reasoning tasks (Claude, Titan, etc.)

## Requirements

### Requirement 1: Patient Data Ingestion and Normalization

**User Story:** As a clinical pharmacist, I want the system to ingest and normalize patient data from EHR systems, so that I can work with standardized clinical information regardless of source system.

#### Acceptance Criteria

1. WHEN FHIR R4 or FHIR R5 patient data is provided, THE RxCompass SHALL parse and extract all relevant clinical attributes
2. WHEN clinical codes are present, THE RxCompass SHALL normalize them to standard terminologies (SNOMED CT for conditions, RxNorm for medications, LOINC for lab results)
3. WHEN patient data contains timestamps, THE RxCompass SHALL preserve temporal information for freshness assessment
4. WHEN required patient attributes are missing from the input, THE RxCompass SHALL record them as unresolved uncertainties
5. WHEN patient data normalization fails, THE RxCompass SHALL return a descriptive error with the specific parsing issue

### Requirement 2: Safety Gate and Deterministic Calculator Execution

**User Story:** As a hospitalist, I want the system to enforce hard safety constraints using validated clinical calculators, so that unsafe prescriptions are blocked before reaching me.

#### Acceptance Criteria

1. WHEN patient data includes serum creatinine and demographic information, THE Safety_Gate SHALL compute renal function using Cockcroft-Gault and CKD-EPI calculators
2. WHEN patient data includes liver function markers, THE Safety_Gate SHALL compute Child-Pugh score for hepatic function assessment
3. WHEN a candidate prescription violates a hard safety constraint, THE Safety_Gate SHALL block adjudication and return the specific constraint violation
4. WHEN critical calculator inputs are missing, THE Safety_Gate SHALL block adjudication and identify the missing inputs
5. WHEN calculator inputs are stale beyond acceptable thresholds, THE Safety_Gate SHALL block adjudication and flag the stale data
6. WHEN all safety constraints are satisfied, THE Safety_Gate SHALL allow adjudication to proceed with computed dose bands

### Requirement 3: Value-of-Information Clinical Querying

**User Story:** As an ED clinician, I want the system to tell me which missing patient information would most impact the prescription decision, so that I can efficiently gather only the critical data points.

#### Acceptance Criteria

1. WHEN patient data has missing clinical attributes, THE VoI_Agent SHALL compute the decision impact for each missing attribute using AWS Bedrock
2. WHEN VoI scores are computed, THE VoI_Agent SHALL rank clinical questions by decision impact and return the Top 3
3. WHEN high-impact uncertainties remain unresolved, THE Orchestrator_Agent SHALL withhold final adjudication until they are addressed
4. WHEN all high-impact uncertainties are resolved, THE Orchestrator_Agent SHALL proceed with prescription adjudication
5. WHEN VoI computation identifies zero-impact missing attributes, THE Orchestrator_Agent SHALL proceed without requesting them

### Requirement 4: Guideline-Mapped Diagnostic Planning

**User Story:** As a resident, I want the system to translate missing clinical information into specific lab tests or imaging studies with guideline citations, so that I know exactly what to order and why.

#### Acceptance Criteria

1. WHEN unresolved uncertainties block adjudication, THE Diagnostic_Agent SHALL generate a minimal diagnostic plan (labs and/or imaging) using AWS Bedrock
2. WHEN a diagnostic plan is generated, THE Diagnostic_Agent SHALL include guideline citations for each recommended test
3. WHEN multiple diagnostic pathways exist, THE Diagnostic_Agent SHALL select the minimal set that resolves blocking uncertainties
4. WHEN no guideline-backed diagnostic plan exists for an uncertainty, THE Diagnostic_Agent SHALL indicate the uncertainty cannot be resolved through standard testing

### Requirement 5: Conflict-Aware Evidence Retrieval

**User Story:** As a clinical pharmacist, I want the system to retrieve evidence from multiple authoritative sources and show me when they conflict, so that I can understand the strength and consistency of recommendations.

#### Acceptance Criteria

1. WHEN adjudication requires evidence, THE Evidence_Agent SHALL retrieve information from Strands using tiered sources in precedence order (regulatory labels, society guidelines, compendia, literature)
2. WHEN evidence sources agree, THE Evidence_Agent SHALL compute a consensus score and present unified guidance
3. WHEN evidence sources conflict, THE Evidence_Agent SHALL identify the conflict, show the precedence logic, and present all conflicting positions with source attribution
4. WHEN evidence is retrieved, THE Evidence_Agent SHALL maintain versioned provenance for each source in Strands
5. WHEN evidence retrieval fails for a required source, THE Evidence_Agent SHALL indicate incomplete evidence and lower confidence accordingly

### Requirement 6: Prescription Adjudication and Recommendation

**User Story:** As a hospitalist, I want the system to provide a clear recommendation with rationale and evidence citations when all critical information is available, so that I can make an informed prescribing decision.

#### Acceptance Criteria

1. WHEN all safety constraints are satisfied and high-impact uncertainties are resolved, THE Orchestrator_Agent SHALL emit an adjudication recommendation
2. WHEN a recommendation is provided, THE Orchestrator_Agent SHALL include the specific regimen (drug, dose, frequency, route, duration)
3. WHEN a recommendation is provided, THE Orchestrator_Agent SHALL include structured rationale explaining the decision logic
4. WHEN a recommendation is provided, THE Orchestrator_Agent SHALL include evidence citations with source tier and version
5. WHEN a recommendation is provided, THE Orchestrator_Agent SHALL include a confidence score reflecting evidence quality and completeness
6. WHEN adjudication is blocked, THE Orchestrator_Agent SHALL return adjudication status as "blocked" with specific blocking reasons

### Requirement 7: Counterfactual Regimen Simulation

**User Story:** As a clinical pharmacist, I want to explore "what-if" scenarios by changing patient parameters, so that I can understand how the recommendation would change under different clinical conditions.

#### Acceptance Criteria

1. WHEN a counterfactual scenario is requested with modified patient parameters, THE Simulation_Agent SHALL re-run adjudication with the modified inputs
2. WHEN counterfactual results differ from the original recommendation, THE Simulation_Agent SHALL highlight the specific changes in regimen and rationale
3. WHEN counterfactual scenarios are generated, THE Simulation_Agent SHALL maintain the original adjudication for comparison
4. WHEN multiple counterfactual scenarios are requested, THE Simulation_Agent SHALL process them independently and return all results

### Requirement 8: Evidence Freshness Monitoring and Impact Analysis

**User Story:** As a pharmacy director, I want the system to monitor for updates to drug labels and clinical guidelines and tell me which existing recommendations are affected, so that I can proactively review impacted protocols.

#### Acceptance Criteria

1. WHEN evidence sources are updated (labels, guidelines), THE Monitoring_Agent SHALL detect the changes and record the update timestamp
2. WHEN evidence updates are detected, THE Monitoring_Agent SHALL re-score the affected evidence logic
3. WHEN evidence updates affect existing regimens, THE Monitoring_Agent SHALL identify all impacted regimens
4. WHEN impacted regimens are identified, THE Monitoring_Agent SHALL generate an Impact_Diff showing before/after changes
5. WHEN Impact_Diffs are generated, THE Monitoring_Agent SHALL publish them for clinical review

### Requirement 9: Structured Output and Audit Trail

**User Story:** As a compliance officer, I want complete auditability from inputs through reasoning to outputs and clinician actions, so that I can demonstrate clinical decision support transparency for regulatory review.

#### Acceptance Criteria

1. WHEN RxCompass processes a request, THE Orchestrator_Agent SHALL emit structured JSON output containing all decision elements
2. WHEN output is generated, THE Orchestrator_Agent SHALL include the complete Audit_Trail showing inputs, agent invocations, retrievals, calculator results, rules applied, and rationale
3. WHEN a recommendation is provided, THE Orchestrator_Agent SHALL include all evidence citations with retrieval timestamps and versions
4. WHEN adjudication is blocked, THE Orchestrator_Agent SHALL include the specific blocking reasons and missing/stale inputs in the Audit_Trail
5. WHEN counterfactual scenarios are generated, THE Orchestrator_Agent SHALL include them in the output with clear scenario labels

### Requirement 10: Antibiotic Stewardship Focus (MVP Scope)

**User Story:** As an antimicrobial stewardship program director, I want the MVP to focus on antibiotic prescribing with renal and hepatic dosing, so that we can address the highest-risk prescribing scenarios first.

#### Acceptance Criteria

1. WHEN the candidate prescription is an antibiotic, THE RxCompass SHALL apply antibiotic-specific safety rules and evidence retrieval
2. WHEN renal function impacts antibiotic dosing, THE RxCompass SHALL compute renal dose adjustments using validated calculators
3. WHEN hepatic function impacts antibiotic dosing, THE RxCompass SHALL compute hepatic dose adjustments using Child-Pugh scoring
4. WHEN antibiotic guidelines specify culture-directed therapy, THE RxCompass SHALL include microbiology data in VoI analysis
5. WHERE antibiotic stewardship metrics are tracked, THE RxCompass SHALL emit structured data for unsafe interception rate, guideline adherence, and time-to-decision

### Requirement 11: Human-in-the-Loop Enforcement

**User Story:** As a health system CIO, I want the system to provide recommendations that require independent clinical review, so that we maintain compliance with FDA clinical decision support criteria.

#### Acceptance Criteria

1. THE RxCompass SHALL NOT execute prescriptions or orders autonomously
2. WHEN a recommendation is provided, THE RxCompass SHALL present it as advisory guidance requiring clinician review
3. WHEN a clinician overrides a recommendation, THE RxCompass SHALL record the override in the Audit_Trail
4. THE RxCompass SHALL provide transparent, explainable rationale for all recommendations
5. THE RxCompass SHALL enable clinicians to inspect all evidence sources and reasoning steps

### Requirement 12: Error Handling and Degraded Operation

**User Story:** As a hospitalist, I want the system to handle missing data and service failures gracefully, so that I receive useful guidance even when some information is unavailable.

#### Acceptance Criteria

1. WHEN external evidence sources are unavailable, THE Evidence_Agent SHALL proceed with available sources and indicate reduced evidence coverage
2. WHEN calculator inputs are partially missing, THE Safety_Agent SHALL identify which calculators cannot run and block only the affected safety checks
3. WHEN VoI computation fails, THE VoI_Agent SHALL fall back to standard clinical question templates
4. WHEN diagnostic planning fails, THE Diagnostic_Agent SHALL proceed with adjudication if safety constraints are satisfied
5. WHEN any agent fails, THE Orchestrator_Agent SHALL return a descriptive error with the specific failure point and available partial results
