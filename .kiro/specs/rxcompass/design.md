# Design Document: RxCompass™

## Overview

RxCompass™ is an uncertainty-aware prescription adjudication copilot built as an agentic AI system using AWS Agentic Core, AWS Bedrock, and Strands. The system orchestrates multiple specialized agents that combine deterministic safety enforcement with probabilistic decision analysis. The architecture follows an agent-based pipeline pattern with explicit blocking points: data ingestion → safety gating → uncertainty quantification → evidence retrieval → adjudication → output generation.

The core innovation is the integration of Value-of-Information (VoI) analysis with clinical decision support through specialized agents, enabling the system to quantify which missing patient data would most impact prescription decisions and withhold recommendations until critical uncertainties are resolved.

### Key Design Principles

1. **Safety-First Architecture**: Hard safety constraints enforced through deterministic calculators before any probabilistic reasoning
2. **Agent-Based Orchestration**: AWS Agentic Core coordinates specialized agents with clear responsibilities
3. **Explicit Uncertainty Modeling**: Missing data and conflicts treated as first-class entities, not hidden or assumed
4. **Auditability by Design**: Every decision step and agent invocation recorded with full provenance for regulatory compliance
5. **Graceful Degradation**: System provides maximum useful guidance even with partial information or agent failures
6. **Evidence Transparency**: All sources, conflicts, and precedence logic exposed to clinicians through Strands-powered retrieval

## Architecture

### Agentic System Architecture

RxCompass™ is built on AWS Agentic Core, which provides the orchestration framework for coordinating specialized agents. Each agent has a specific responsibility and communicates through shared state managed by the orchestrator.

**AWS Services Used:**
- **AWS Agentic Core**: Agent orchestration, workflow management, state coordination
- **AWS Bedrock**: Foundation models (Claude 3.5 Sonnet) for reasoning tasks (VoI computation, diagnostic planning, rationale generation)
- **Strands**: Vector database and RAG framework for evidence retrieval with metadata filtering
- **AWS Lambda**: Serverless compute for deterministic calculators and data normalization
- **Amazon S3**: Storage for evidence sources, audit trails, and impact diffs
- **Amazon DynamoDB**: State persistence for agent coordination and caching
- **AWS Step Functions**: Workflow orchestration for complex multi-agent scenarios
- **Amazon CloudWatch**: Logging, monitoring, and observability

### Agent Architecture

```mermaid
graph TB
    Input[FHIR Patient Data] --> Orchestrator[Orchestrator Agent<br/>AWS Agentic Core]
    
    Orchestrator --> Normalizer[Data Normalizer<br/>Lambda]
    Normalizer --> SafetyAgent[Safety Agent<br/>Lambda + Calculators]
    
    SafetyAgent --> |Pass| VoIAgent[VoI Agent<br/>Bedrock Claude]
    SafetyAgent --> |Fail| Orchestrator
    
    VoIAgent --> |Unresolved| DiagAgent[Diagnostic Agent<br/>Bedrock Claude]
    VoIAgent --> |Resolved| EvidenceAgent[Evidence Agent<br/>Strands + Bedrock]
    
    DiagAgent --> Orchestrator
    EvidenceAgent --> AdjudicationAgent[Adjudication Agent<br/>Bedrock Claude]
    AdjudicationAgent --> Orchestrator
    
    Orchestrator --> Output[Output Generator<br/>Lambda]
    Output --> JSON[Structured JSON Response]
    
    SimAgent[Simulation Agent<br/>Bedrock] -.-> Orchestrator
    MonitorAgent[Monitoring Agent<br/>Lambda + EventBridge] -.-> Strands[Strands Vector DB]
    
    Strands --> EvidenceAgent
    
    State[(Agent State<br/>DynamoDB)] <--> Orchestrator
    AuditLog[(Audit Trail<br/>S3)] <--> Orchestrator
```

### Agent Responsibilities

**1. Orchestrator Agent (AWS Agentic Core)**
- Coordinates workflow across all specialized agents
- Manages shared state and inter-agent communication
- Enforces blocking logic based on safety and VoI results
- Assembles final output with complete audit trail
- Handles agent failures and graceful degradation

**2. Safety Agent (AWS Lambda)**
- Executes deterministic clinical calculators
- Enforces hard safety constraints
- Checks data freshness
- Returns pass/block decision with dose bands

**3. VoI Agent (AWS Bedrock - Claude 3.5 Sonnet)**
- Computes Value-of-Information for missing attributes
- Ranks clinical questions by decision impact
- Identifies blocking vs. non-blocking uncertainties
- Uses Bedrock for probabilistic reasoning

**4. Diagnostic Agent (AWS Bedrock - Claude 3.5 Sonnet)**
- Translates uncertainties into diagnostic plans
- Maps uncertainties to guideline-backed tests
- Optimizes for minimal test set
- Retrieves guideline citations from Strands

**5. Evidence Agent (Strands + AWS Bedrock)**
- Retrieves evidence from tiered sources in Strands
- Performs semantic search with metadata filtering
- Detects conflicts and computes consensus
- Maintains versioned provenance
- Uses Bedrock for conflict resolution reasoning

**6. Adjudication Agent (AWS Bedrock - Claude 3.5 Sonnet)**
- Applies clinical logic to generate recommendations
- Computes dose adjustments based on safety results
- Generates structured rationale
- Calculates confidence scores
- Uses Bedrock for complex clinical reasoning

**7. Simulation Agent (AWS Bedrock - Claude 3.5 Sonnet)**
- Generates counterfactual scenarios
- Re-runs adjudication with modified parameters
- Computes differences from baseline
- Maintains scenario independence

**8. Monitoring Agent (AWS Lambda + EventBridge)**
- Monitors evidence source updates via EventBridge
- Detects changes in Strands content
- Generates impact diffs
- Publishes alerts for affected regimens

### Data Flow

1. **Ingestion Phase**: FHIR R4/R5 → Lambda normalizer → normalized patient model with uncertainty tracking
2. **Safety Phase**: Safety Agent (Lambda) → deterministic calculators → pass/block decision
3. **Uncertainty Phase**: VoI Agent (Bedrock) → VoI computation → ranked clinical questions → diagnostic plan (Diagnostic Agent)
4. **Evidence Phase**: Evidence Agent (Strands + Bedrock) → tiered RAG retrieval → conflict detection → consensus scoring
5. **Adjudication Phase**: Adjudication Agent (Bedrock) → rule application → regimen selection → confidence scoring
6. **Output Phase**: Orchestrator → structured JSON with audit trail, citations, counterfactuals

### State Management

**Agent State (DynamoDB)**:
```typescript
interface AgentState {
  requestId: string;
  timestamp: Date;
  currentPhase: "ingestion" | "safety" | "voi" | "evidence" | "adjudication" | "output";
  patientData: NormalizedPatient;
  candidatePrescription: Prescription;
  safetyResult?: SafetyGateResult;
  voiResult?: VoIResult;
  diagnosticPlan?: DiagnosticPlan;
  evidenceResult?: EvidenceResult;
  adjudicationResult?: AdjudicationResult;
  agentInvocations: Array<{
    agent: string;
    startTime: Date;
    endTime?: Date;
    status: "running" | "success" | "failed";
    error?: string;
  }>;
}
```

### Technology Stack

- **Orchestration**: AWS Agentic Core, AWS Step Functions
- **Foundation Models**: AWS Bedrock (Claude 3.5 Sonnet for reasoning, Titan Embeddings for RAG)
- **Vector Database**: Strands (for evidence storage and retrieval)
- **Compute**: AWS Lambda (Python 3.12 runtime for calculators and data processing)
- **Storage**: Amazon S3 (evidence sources, audit trails), DynamoDB (state management)
- **FHIR Processing**: HAPI FHIR library for R4/R5 parsing and validation
- **Terminology Services**: SNOMED CT, RxNorm, LOINC via UMLS or AWS HealthLake
- **Monitoring**: Amazon CloudWatch, AWS X-Ray for distributed tracing
- **Events**: Amazon EventBridge for evidence update notifications

## Components and Interfaces

### 1. Orchestrator Agent (AWS Agentic Core)

**Purpose**: Coordinate workflow across specialized agents and manage shared state.

**Agent Configuration**:
```python
from aws_agentic_core import Agent, AgentConfig, Orchestrator

orchestrator_config = AgentConfig(
    name="RxCompass_Orchestrator",
    description="Coordinates prescription adjudication workflow",
    state_store="dynamodb",
    audit_trail_store="s3",
    max_retries=3,
    timeout_seconds=300
)
```

**Input**:
```typescript
interface OrchestratorInput {
  requestId: string;
  fhirBundle: FHIRInput;
  candidatePrescription: {
    drug: string;
    dose?: string;
    indication: string;
  };
  counterfactualScenarios?: Scenario[];
}
```

**Output**:
```typescript
interface OrchestratorOutput {
  requestId: string;
  timestamp: Date;
  adjudicationStatus: "approved" | "modified" | "rejected" | "blocked";
  recommendation?: Recommendation;
  blockingReasons?: BlockingReasons;
  counterfactuals?: SimulationResult;
  auditTrail: AuditTrail;
  metadata: Metadata;
}
```

**Key Operations**:
- `orchestrate(input: OrchestratorInput): OrchestratorOutput`
- `invokeAgent(agentName: string, input: any): AgentResult`
- `updateState(state: AgentState): void`
- `handleAgentFailure(agent: string, error: Error): RecoveryAction`

### 2. Data Normalizer (AWS Lambda)

**Purpose**: Transform FHIR resources into internal patient model with standardized terminologies.

**Lambda Configuration**:
```python
# Lambda: rxcompass-data-normalizer
# Runtime: Python 3.12
# Memory: 512 MB
# Timeout: 60 seconds
# Environment: UMLS_API_KEY, TERMINOLOGY_SERVICE_URL
```

**Input**:
```typescript
interface FHIRInput {
  resourceType: "Bundle" | "Patient";
  entry?: FHIRResource[];
  // FHIR R4/R5 structure
}
```

**Output**:
```typescript
interface NormalizedPatient {
  demographics: {
    age: number;
    weight_kg: number;
    sex: "M" | "F";
    height_cm?: number;
  };
  conditions: Array<{
    code: SNOMEDCode;
    onset?: Date;
    status: "active" | "resolved";
  }>;
  medications: Array<{
    code: RxNormCode;
    dose?: string;
    frequency?: string;
    start?: Date;
  }>;
  labs: Array<{
    code: LOINCCode;
    value: number;
    unit: string;
    timestamp: Date;
  }>;
  uncertainties: Array<{
    attribute: string;
    reason: "missing" | "stale" | "invalid";
  }>;
}
```

**Key Operations**:
- `parseFHIR(input: FHIRInput): Result<NormalizedPatient, ParseError>`
- `normalizeCode(code: string, system: string): Result<StandardCode, NormalizationError>`
- `extractUncertainties(patient: PartialPatient): Uncertainty[]`

**Error Handling**:
- Invalid FHIR structure → descriptive parse error with location
- Unknown code system → attempt best-effort mapping, flag uncertainty
- Missing required fields → record as uncertainty, continue processing

### 2. Safety Gate

**Purpose**: Enforce hard safety constraints using deterministic clinical calculators.

**Input**: `NormalizedPatient`, `CandidatePrescription`

**Output**:
```typescript
interface SafetyGateResult {
  status: "pass" | "blocked";
  calculatorResults: {
    cockcroftGault?: {
      creatinineClearance_mL_min: number;
      renalFunction: "normal" | "mild" | "moderate" | "severe" | "esrd";
    };
    ckdEpi?: {
      eGFR_mL_min_1_73m2: number;
      ckdStage: 1 | 2 | 3 | 4 | 5;
    };
    childPugh?: {
      score: number;
      class: "A" | "B" | "C";
    };
  };
  constraints: Array<{
    type: "contraindication" | "dose_limit" | "missing_input" | "stale_input";
    severity: "hard_block" | "warning";
    message: string;
    affectedCalculator?: string;
  }>;
  doseBands?: {
    min_mg: number;
    max_mg: number;
    frequency: string;
  };
}
```

**Key Operations**:
- `computeCockcroftGault(age, weight, creatinine, sex): Result<CrCl, CalculatorError>`
- `computeCKDEPI(age, creatinine, sex, race?): Result<eGFR, CalculatorError>`
- `computeChildPugh(bilirubin, albumin, inr, ascites, encephalopathy): Result<ChildPughScore, CalculatorError>`
- `checkContraindications(patient, prescription): Constraint[]`
- `computeDoseBands(prescription, renalFunction, hepaticFunction): DoseBands`

**Deterministic Calculator Formulas**:

**Cockcroft-Gault**:
```
CrCl (mL/min) = [(140 - age) × weight_kg × (0.85 if female)] / (72 × serum_creatinine_mg_dL)
```

**CKD-EPI** (2021 equation, race-free):
```
eGFR = 142 × min(Scr/κ, 1)^α × max(Scr/κ, 1)^-1.200 × 0.9938^age × (1.012 if female)
where κ = 0.7 (female) or 0.9 (male)
      α = -0.241 (female) or -0.302 (male)
```

**Child-Pugh Score**:
```
Score = bilirubin_points + albumin_points + INR_points + ascites_points + encephalopathy_points
Class A: 5-6 points (well-compensated)
Class B: 7-9 points (significant functional compromise)
Class C: 10-15 points (decompensated)
```

**Freshness Thresholds**:
- Serum creatinine: 48 hours for acute care, 7 days for stable outpatient
- Liver function tests: 7 days
- Vital signs: 24 hours

### 3. VoI Engine

**Purpose**: Quantify decision impact of missing clinical attributes and rank next-best questions.

**Input**: `NormalizedPatient`, `CandidatePrescription`, `Uncertainties[]`

**Output**:
```typescript
interface VoIResult {
  status: "resolved" | "unresolved";
  rankedQuestions: Array<{
    rank: 1 | 2 | 3;
    attribute: string;
    question: string;
    voiScore: number; // Expected value of perfect information
    impactDescription: string;
  }>;
  blockingUncertainties: string[];
}
```

**VoI Computation Algorithm**:

The Expected Value of Perfect Information (EVPI) quantifies how much a decision would improve if we knew a missing attribute:

```
EVPI(attribute) = E[max_decision(utility | attribute)] - max_decision(E[utility])
```

**Simplified Decision Tree Approach**:
1. For each missing attribute, enumerate plausible values (e.g., "culture positive" vs "culture negative")
2. For each value, compute the optimal prescription decision and expected utility
3. Compute expected utility of best decision under uncertainty (current state)
4. EVPI = difference between perfect information scenario and current uncertainty

**Utility Function**:
```
Utility = efficacy_score - (safety_risk × 10) - (cost_factor × 0.1)
```

**Key Operations**:
- `computeVoI(patient, prescription, uncertainties): VoIResult`
- `rankQuestions(voiScores): RankedQuestion[]`
- `generateClinicalQuestion(attribute): string`
- `isBlockingUncertainty(attribute, voiScore): boolean`

**Blocking Threshold**: VoI score > 0.3 (on 0-1 scale) indicates high-impact uncertainty that should block adjudication.

### 4. Diagnostic Planner

**Purpose**: Translate unresolved uncertainties into guideline-mapped diagnostic plans.

**Input**: `BlockingUncertainties[]`, `ClinicalContext`

**Output**:
```typescript
interface DiagnosticPlan {
  tests: Array<{
    type: "lab" | "imaging" | "culture" | "assessment";
    name: string;
    loincCode?: string;
    indication: string;
    guidelineCitations: Array<{
      source: string;
      title: string;
      url?: string;
      relevantSection: string;
    }>;
    priority: "stat" | "routine" | "optional";
  }>;
  rationale: string;
}
```

**Mapping Logic**:
- Renal function uncertainty → Serum creatinine, BUN (KDIGO guidelines)
- Hepatic function uncertainty → LFTs, PT/INR (AASLD guidelines)
- Infection source uncertainty → Blood cultures, site-specific cultures (IDSA guidelines)
- Allergy uncertainty → Detailed allergy history, possible skin testing (AAAAI guidelines)

**Key Operations**:
- `generateDiagnosticPlan(uncertainties, context): DiagnosticPlan`
- `mapUncertaintyToTests(uncertainty): Test[]`
- `retrieveGuidelineCitations(test, indication): Citation[]`
- `prioritizeTests(tests): Test[]`

### 5. Conflict-Aware Evidence Graph (CEG)

**Purpose**: Retrieve, model, and resolve evidence from tiered sources with conflict detection.

**Evidence Source Tiers** (in precedence order):
1. **Tier 1**: FDA drug labels, EMA labels (regulatory)
2. **Tier 2**: Society guidelines (IDSA, ATS, ESCMID, SHEA)
3. **Tier 3**: Clinical compendia (Lexicomp, Micromedex, UpToDate)
4. **Tier 4**: Primary literature (PubMed, clinical trials)

**Input**: `ClinicalQuery`, `PatientContext`

**Output**:
```typescript
interface EvidenceResult {
  consensus: boolean;
  consensusScore: number; // 0-1, higher = stronger agreement
  recommendations: Array<{
    regimen: Regimen;
    strength: "strong" | "moderate" | "weak";
    sources: Array<{
      tier: 1 | 2 | 3 | 4;
      name: string;
      version: string;
      retrievalTimestamp: Date;
      excerpt: string;
      url?: string;
    }>;
  }>;
  conflicts?: Array<{
    attribute: string; // e.g., "dose", "duration"
    positions: Array<{
      value: string;
      sources: Source[];
    }>;
    resolution: string; // Precedence logic explanation
  }>;
}
```

**Retrieval Strategy**:
1. **Query Construction**: Convert clinical context to structured query (drug + indication + patient factors)
2. **Tiered Retrieval**: Query each tier sequentially, starting with Tier 1
3. **Semantic Search**: Use vector embeddings for RAG retrieval within each tier
4. **Metadata Filtering**: Filter by drug, indication, patient population before semantic search
5. **Conflict Detection**: Compare recommendations across sources, flag discrepancies
6. **Consensus Scoring**: `consensus_score = (agreeing_sources / total_sources) × (1 + tier_weight_bonus)`

**Key Operations**:
- `retrieveEvidence(query, context): EvidenceResult`
- `detectConflicts(recommendations): Conflict[]`
- `resolveConflict(conflict): Resolution`
- `scoreConsensus(recommendations): number`
- `applyPrecedence(conflictingRecs): Recommendation`

**Conflict Resolution Logic**:
- Tier 1 (regulatory) always takes precedence for safety constraints
- Tier 2 (guidelines) takes precedence for clinical recommendations
- When same tier conflicts, flag for clinician review with all positions shown
- Consensus score penalized when conflicts exist

### 6. Adjudicator

**Purpose**: Apply clinical logic to generate prescription recommendation with rationale.

**Input**: `NormalizedPatient`, `CandidatePrescription`, `SafetyGateResult`, `EvidenceResult`

**Output**:
```typescript
interface AdjudicationResult {
  status: "approved" | "modified" | "rejected" | "blocked";
  recommendation?: {
    regimen: {
      drug: RxNormCode;
      drugName: string;
      dose: string;
      frequency: string;
      route: string;
      duration: string;
    };
    rationale: {
      indication: string;
      safetyConsiderations: string[];
      doseAdjustments: string[];
      evidenceSummary: string;
    };
    confidence: number; // 0-1
  };
  blockingReasons?: string[];
  alternatives?: Regimen[];
}
```

**Adjudication Logic**:
1. If safety gate blocked → status = "blocked", return blocking reasons
2. If high-impact uncertainties unresolved → status = "blocked", return VoI questions
3. If candidate prescription matches evidence → status = "approved"
4. If candidate needs dose adjustment → status = "modified", return adjusted regimen
5. If candidate contraindicated → status = "rejected", return alternatives

**Confidence Scoring**:
```
confidence = evidence_consensus_score × 
             (1 - uncertainty_penalty) × 
             safety_confidence × 
             freshness_factor

where:
  uncertainty_penalty = (unresolved_low_impact_uncertainties / total_uncertainties) × 0.2
  safety_confidence = 1.0 if all calculators run, 0.8 if partial
  freshness_factor = 1.0 if all data fresh, 0.9 if some stale but acceptable
```

**Key Operations**:
- `adjudicate(patient, prescription, safety, evidence): AdjudicationResult`
- `applyDoseAdjustments(prescription, renalFunction, hepaticFunction): Regimen`
- `generateRationale(decision, evidence, safety): Rationale`
- `computeConfidence(evidence, uncertainties, safety): number`
- `findAlternatives(rejectedPrescription, evidence): Regimen[]`

### 7. Regimen Simulator

**Purpose**: Generate counterfactual scenarios by modifying patient parameters.

**Input**: `BasePatient`, `Scenarios[]`

**Output**:
```typescript
interface SimulationResult {
  baseline: AdjudicationResult;
  scenarios: Array<{
    label: string;
    modifiedParameters: Record<string, any>;
    result: AdjudicationResult;
    differences: {
      regimenChanged: boolean;
      doseChanged: boolean;
      statusChanged: boolean;
      changedAttributes: string[];
    };
  }>;
}
```

**Key Operations**:
- `simulate(patient, scenarios): SimulationResult`
- `applyScenario(patient, modifications): NormalizedPatient`
- `compareResults(baseline, scenario): Differences`

**Common Scenarios**:
- "What if creatinine clearance was 30 mL/min instead of 60?"
- "What if patient had documented penicillin allergy?"
- "What if culture showed MRSA instead of MSSA?"

### 8. Freshness Sentinel

**Purpose**: Monitor evidence source updates and generate impact diffs.

**Input**: `EvidenceSourceUpdates[]`

**Output**:
```typescript
interface ImpactDiff {
  updateTimestamp: Date;
  affectedSource: {
    tier: number;
    name: string;
    oldVersion: string;
    newVersion: string;
  };
  changes: Array<{
    changeType: "new_contraindication" | "dose_change" | "indication_change" | "duration_change";
    drug: string;
    indication?: string;
    oldGuidance: string;
    newGuidance: string;
  }>;
  impactedRegimens: Array<{
    regimen: Regimen;
    impactSeverity: "high" | "medium" | "low";
    recommendedAction: string;
  }>;
}
```

**Monitoring Strategy**:
- Poll FDA drug label RSS feeds daily
- Poll guideline society websites weekly
- Compare retrieved content hashes to detect changes
- When change detected, re-retrieve full content and parse
- Run diff algorithm to identify specific changes
- Query internal regimen database to find affected prescriptions

**Key Operations**:
- `monitorSources(): SourceUpdate[]`
- `detectChanges(oldContent, newContent): Change[]`
- `findImpactedRegimens(changes): Regimen[]`
- `generateImpactDiff(changes, regimens): ImpactDiff`
- `publishDiff(diff): void`

### 9. Output Generator

**Purpose**: Assemble all components into structured JSON output with audit trail.

**Output Schema**:
```typescript
interface RxCompassOutput {
  requestId: string;
  timestamp: Date;
  adjudicationStatus: "approved" | "modified" | "rejected" | "blocked";
  
  recommendation?: {
    regimen: Regimen;
    rationale: Rationale;
    confidence: number;
    evidenceCitations: Citation[];
  };
  
  blockingReasons?: {
    safetyConstraints?: Constraint[];
    unresolvedUncertainties?: RankedQuestion[];
    diagnosticPlan?: DiagnosticPlan;
  };
  
  counterfactuals?: SimulationResult;
  
  auditTrail: {
    inputHash: string;
    normalizationLog: string[];
    safetyGateResults: SafetyGateResult;
    voiResults?: VoIResult;
    evidenceRetrievals: Array<{
      query: string;
      tier: number;
      resultsCount: number;
      timestamp: Date;
    }>;
    adjudicationLog: string[];
    calculatorInputs: Record<string, any>;
    calculatorOutputs: Record<string, any>;
  };
  
  metadata: {
    version: string;
    processingTime_ms: number;
    componentsExecuted: string[];
  };
}
```

**Key Operations**:
- `generateOutput(components): RxCompassOutput`
- `buildAuditTrail(executionLog): AuditTrail`
- `validateOutput(output): ValidationResult`

## Data Models

### Core Domain Models

**Regimen**:
```typescript
interface Regimen {
  drug: {
    rxNormCode: string;
    name: string;
    class: string;
  };
  dose: {
    amount: number;
    unit: string;
    frequency: string;
    route: "PO" | "IV" | "IM" | "SC";
  };
  duration: {
    value: number;
    unit: "days" | "weeks";
  };
  adjustments?: {
    renal?: string;
    hepatic?: string;
    other?: string;
  };
}
```

**Uncertainty**:
```typescript
interface Uncertainty {
  attribute: string;
  category: "demographic" | "lab" | "condition" | "medication" | "allergy";
  reason: "missing" | "stale" | "invalid" | "conflicting";
  impact: "high" | "medium" | "low";
  voiScore?: number;
  staleness?: {
    lastUpdated: Date;
    threshold: number;
    unit: "hours" | "days";
  };
}
```

**Evidence Citation**:
```typescript
interface Citation {
  tier: 1 | 2 | 3 | 4;
  source: string;
  title: string;
  version: string;
  publicationDate?: Date;
  retrievalTimestamp: Date;
  url?: string;
  excerpt: string;
  relevanceScore: number;
}
```

### Antibiotic-Specific Models (MVP)

**Antibiotic Regimen**:
```typescript
interface AntibioticRegimen extends Regimen {
  spectrum: "narrow" | "broad" | "extended";
  indication: {
    infection: string;
    snomedCode: string;
    severity: "mild" | "moderate" | "severe";
  };
  microbiology?: {
    organism?: string;
    susceptibility?: "susceptible" | "intermediate" | "resistant";
    cultureSource?: string;
  };
  stewardshipFlags: {
    requiresApproval: boolean;
    restrictedFormulary: boolean;
    durationLimit?: number;
  };
}
```

**Renal Dosing Table**:
```typescript
interface RenalDosingTable {
  drug: string;
  dosing: Array<{
    crClRange: { min: number; max: number }; // mL/min
    dose: string;
    frequency: string;
    notes?: string;
  }>;
  dialysis?: {
    hemodialysis?: string;
    peritonealDialysis?: string;
    crrt?: string;
  };
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all 60 acceptance criteria, several opportunities for consolidation emerged:

**Consolidated Properties:**
- Multiple criteria about "including X in output" can be combined into comprehensive output completeness properties
- Calculator execution properties (2.1, 2.2) can be unified into a single property about deterministic calculator execution
- Evidence citation properties (6.4, 9.3) are redundant and can be merged
- Audit trail properties (9.2, 9.4) can be combined into a single comprehensive audit trail property
- Dose adjustment properties (10.2, 10.3) can be unified into a single property about dose adjustments

**Unique High-Value Properties Retained:**
- Round-trip and invariant properties for data normalization
- Safety blocking properties (critical for patient safety)
- VoI computation and ranking properties (core innovation)
- Conflict detection and resolution properties (key differentiator)
- Graceful degradation properties (system reliability)

### Data Normalization Properties

**Property 1: FHIR Parsing Completeness**

*For any* valid FHIR R4 or R5 patient bundle, parsing should extract all clinical attributes present in the input, and the set of extracted attributes should equal the set of attributes in the source bundle.

**Validates: Requirements 1.1**

**Property 2: Code Normalization Consistency**

*For any* clinical code with a known mapping, normalizing the code should produce a standard terminology code (SNOMED CT, RxNorm, or LOINC), and normalizing the same code twice should produce identical results.

**Validates: Requirements 1.2**

**Property 3: Timestamp Preservation**

*For any* patient data containing timestamps, the normalized patient model should preserve all timestamps, and querying the normalized model for a timestamp should return the same value as in the original input.

**Validates: Requirements 1.3**

**Property 4: Missing Data Detection**

*For any* patient data with missing required attributes, the uncertainty list should contain exactly those missing attributes, and no non-missing attributes should appear in the uncertainty list.

**Validates: Requirements 1.4**

**Property 5: Parse Error Descriptiveness**

*For any* invalid FHIR input, the error message should contain the specific parsing issue location and type, and the error should be distinct for different types of parsing failures.

**Validates: Requirements 1.5**

### Safety Gate Properties

**Property 6: Deterministic Calculator Execution**

*For any* patient data with complete calculator inputs (creatinine, demographics, liver function markers), all applicable calculators (Cockcroft-Gault, CKD-EPI, Child-Pugh) should execute and produce numeric results within valid clinical ranges.

**Validates: Requirements 2.1, 2.2**

**Property 7: Calculator Determinism**

*For any* set of calculator inputs, running the same calculator twice with identical inputs should produce identical outputs (bit-for-bit equality).

**Validates: Requirements 2.1, 2.2**

**Property 8: Safety Constraint Blocking**

*For any* candidate prescription that violates a hard safety constraint, the Safety_Gate status should be "blocked" and the constraint violation should be identified in the blocking reasons.

**Validates: Requirements 2.3**

**Property 9: Missing Input Blocking**

*For any* patient data with missing critical calculator inputs, the Safety_Gate status should be "blocked" and the specific missing inputs should be identified.

**Validates: Requirements 2.4**

**Property 10: Stale Data Blocking**

*For any* patient data with timestamps older than freshness thresholds, the Safety_Gate status should be "blocked" and the stale data should be flagged with the staleness duration.

**Validates: Requirements 2.5**

**Property 11: Safe Pass-Through**

*For any* patient data and prescription where all safety constraints are satisfied, the Safety_Gate status should be "pass" and dose bands should be computed.

**Validates: Requirements 2.6**

### Value-of-Information Properties

**Property 12: VoI Computation Completeness**

*For any* patient data with missing clinical attributes, the VoI_Engine should compute a VoI score for each missing attribute, and the number of VoI scores should equal the number of missing attributes.

**Validates: Requirements 3.1**

**Property 13: VoI Ranking Correctness**

*For any* set of VoI scores, the Top 3 ranked questions should be ordered by descending VoI score, and no unranked question should have a higher score than any Top 3 question.

**Validates: Requirements 3.2**

**Property 14: High-Impact Blocking**

*For any* patient data with unresolved uncertainties having VoI scores above the blocking threshold (0.3), the adjudication status should be "blocked" until those uncertainties are resolved.

**Validates: Requirements 3.3**

**Property 15: Low-Impact Pass-Through**

*For any* patient data where all missing attributes have VoI scores below the blocking threshold, adjudication should proceed without blocking on those uncertainties.

**Validates: Requirements 3.5**

**Property 16: Resolution Unblocking**

*For any* patient data that was previously blocked by high-impact uncertainties, providing values for those uncertainties should change the status from "blocked" to allow adjudication to proceed.

**Validates: Requirements 3.4**

### Diagnostic Planning Properties

**Property 17: Diagnostic Plan Generation**

*For any* set of blocking uncertainties, the Diagnostic_Planner should generate a diagnostic plan containing at least one test that addresses at least one blocking uncertainty.

**Validates: Requirements 4.1**

**Property 18: Guideline Citation Completeness**

*For any* diagnostic plan, every recommended test should have at least one guideline citation with source, title, and relevant section.

**Validates: Requirements 4.2**

**Property 19: Diagnostic Plan Minimality**

*For any* set of blocking uncertainties with multiple resolution pathways, the selected diagnostic plan should resolve all blocking uncertainties with the minimum number of tests.

**Validates: Requirements 4.3**

**Property 20: Unmappable Uncertainty Indication**

*For any* uncertainty without a guideline-backed diagnostic mapping, the diagnostic plan should explicitly indicate that the uncertainty cannot be resolved through standard testing.

**Validates: Requirements 4.4**

### Evidence Retrieval Properties

**Property 21: Tiered Retrieval Ordering**

*For any* evidence query, sources should be retrieved in tier precedence order (Tier 1 before Tier 2 before Tier 3 before Tier 4), and retrieval timestamps should reflect this ordering.

**Validates: Requirements 5.1**

**Property 22: Consensus Detection**

*For any* set of evidence sources that agree on a recommendation, the consensus score should be greater than 0.7, and the result should indicate consensus = true.

**Validates: Requirements 5.2**

**Property 23: Conflict Identification**

*For any* set of evidence sources with conflicting recommendations on the same attribute, the CEG should identify the conflict, list all conflicting positions with source attribution, and explain the precedence logic.

**Validates: Requirements 5.3**

**Property 24: Provenance Preservation**

*For any* retrieved evidence, the citation should include source name, version, and retrieval timestamp, and this provenance should be preserved through the entire pipeline to the final output.

**Validates: Requirements 5.4**

**Property 25: Retrieval Failure Degradation**

*For any* evidence query where a required source fails to retrieve, the confidence score should be lower than if all sources retrieved successfully, and the output should indicate incomplete evidence.

**Validates: Requirements 5.5**

### Adjudication Properties

**Property 26: Recommendation Emission**

*For any* patient data and prescription where safety constraints are satisfied and high-impact uncertainties are resolved, the RxCompass should emit an adjudication recommendation with status "approved", "modified", or "rejected".

**Validates: Requirements 6.1**

**Property 27: Regimen Completeness**

*For any* recommendation, the regimen should include drug, dose, frequency, route, and duration, and all fields should have non-empty values.

**Validates: Requirements 6.2**

**Property 28: Output Completeness**

*For any* recommendation, the output should include regimen, rationale, confidence score, and evidence citations, and all required fields should be present and valid.

**Validates: Requirements 6.3, 6.4, 6.5**

**Property 29: Blocked Status Clarity**

*For any* scenario where adjudication is blocked, the status should be "blocked" and the output should include specific blocking reasons (safety constraints, unresolved uncertainties, or both).

**Validates: Requirements 6.6**

### Counterfactual Simulation Properties

**Property 30: Scenario Independence**

*For any* baseline patient data and multiple counterfactual scenarios, modifying parameters in one scenario should not affect the results of other scenarios or the baseline result.

**Validates: Requirements 7.4**

**Property 31: Baseline Preservation**

*For any* simulation with counterfactual scenarios, the baseline adjudication result should remain unchanged after running scenarios, demonstrating immutability.

**Validates: Requirements 7.3**

**Property 32: Modification Application**

*For any* counterfactual scenario with modified parameters, the simulator should re-run adjudication with exactly those modifications applied, and the modified parameters should be reflected in the scenario result.

**Validates: Requirements 7.1**

**Property 33: Difference Detection**

*For any* counterfactual scenario that produces a different recommendation than baseline, the differences should be highlighted and should accurately reflect the changes in regimen, dose, status, or rationale.

**Validates: Requirements 7.2**

### Evidence Freshness Properties

**Property 34: Change Detection**

*For any* evidence source update, the Freshness_Sentinel should detect the change, record the update timestamp, and the timestamp should be later than the previous version timestamp.

**Validates: Requirements 8.1**

**Property 35: Re-scoring Trigger**

*For any* detected evidence update, the Freshness_Sentinel should re-score the affected evidence logic, and the new score should reflect the updated evidence content.

**Validates: Requirements 8.2**

**Property 36: Impact Identification**

*For any* evidence update that changes recommendations, the Freshness_Sentinel should identify all regimens affected by the change, and no unaffected regimens should be included in the impact list.

**Validates: Requirements 8.3**

**Property 37: Impact Diff Generation**

*For any* set of impacted regimens, the Freshness_Sentinel should generate an Impact_Diff showing before and after states, and the diff should accurately reflect the changes in guidance.

**Validates: Requirements 8.4**

### Audit Trail Properties

**Property 38: Output Structure Validity**

*For any* RxCompass request, the output should be valid JSON conforming to the RxCompassOutput schema, and all required fields should be present.

**Validates: Requirements 9.1**

**Property 39: Audit Trail Completeness**

*For any* RxCompass request, the audit trail should include inputs, retrievals, calculator results, rules applied, and rationale, and the trail should enable reconstruction of the decision path.

**Validates: Requirements 9.2, 9.4**

**Property 40: Counterfactual Output Inclusion**

*For any* request with counterfactual scenarios, the output should include all scenario results with clear labels, and each scenario should be distinguishable from the baseline.

**Validates: Requirements 9.5**

### Antibiotic Stewardship Properties

**Property 41: Antibiotic-Specific Logic Application**

*For any* candidate prescription where the drug is classified as an antibiotic, the RxCompass should apply antibiotic-specific safety rules and evidence retrieval, and the audit trail should indicate antibiotic-specific processing.

**Validates: Requirements 10.1**

**Property 42: Renal Dose Adjustment**

*For any* antibiotic prescription where renal function is impaired (CrCl < 60 mL/min or eGFR < 60), the RxCompass should compute renal dose adjustments, and the adjusted dose should differ from the standard dose.

**Validates: Requirements 10.2**

**Property 43: Hepatic Dose Adjustment**

*For any* antibiotic prescription where hepatic function is impaired (Child-Pugh Class B or C), the RxCompass should compute hepatic dose adjustments, and the adjusted dose should differ from the standard dose.

**Validates: Requirements 10.3**

**Property 44: Culture Data VoI Inclusion**

*For any* antibiotic prescription where guidelines specify culture-directed therapy, microbiology data (culture results, susceptibility) should be included in the VoI analysis, and missing culture data should have a VoI score computed.

**Validates: Requirements 10.4**

**Property 45: Stewardship Metrics Emission**

*For any* antibiotic prescription request, the output should include structured metrics data for unsafe interception rate, guideline adherence, and time-to-decision, and all metric fields should be present.

**Validates: Requirements 10.5**

### Human-in-the-Loop Properties

**Property 46: No Autonomous Execution**

*For any* RxCompass execution, the system should never execute prescriptions or orders autonomously, and all outputs should be marked as advisory requiring clinician review.

**Validates: Requirements 11.1, 11.2**

**Property 47: Override Recording**

*For any* clinician override of a recommendation, the override should be recorded in the audit trail with timestamp and override reason (if provided).

**Validates: Requirements 11.3**

**Property 48: Explainability**

*For any* recommendation, the rationale should be present, human-readable, and should explain the key decision factors (indication, safety considerations, dose adjustments, evidence summary).

**Validates: Requirements 11.4, 11.5**

### Error Handling Properties

**Property 49: Graceful Source Failure**

*For any* evidence query where external sources are unavailable, the RxCompass should proceed with available sources, indicate reduced evidence coverage, and not fail completely.

**Validates: Requirements 12.1**

**Property 50: Partial Calculator Failure**

*For any* patient data with partially missing calculator inputs, only the calculators with missing inputs should be blocked, and calculators with complete inputs should execute normally.

**Validates: Requirements 12.2**

**Property 51: VoI Fallback**

*For any* scenario where VoI computation fails, the RxCompass should fall back to standard clinical question templates, and adjudication should continue with template-based questions.

**Validates: Requirements 12.3**

**Property 52: Diagnostic Planning Fallback**

*For any* scenario where diagnostic planning fails but safety constraints are satisfied, adjudication should proceed, and the output should indicate diagnostic planning was unavailable.

**Validates: Requirements 12.4**

**Property 53: Component Failure Error Reporting**

*For any* component failure, the error message should identify the specific failure point, include available partial results, and enable the clinician to understand what succeeded and what failed.

**Validates: Requirements 12.5**

## Error Handling

### Error Categories

**1. Input Errors**
- Invalid FHIR structure → Return parse error with location and expected structure
- Unknown code system → Attempt best-effort mapping, flag as uncertainty, continue
- Missing required fields → Record as uncertainty, continue if non-blocking

**2. Calculator Errors**
- Missing inputs → Block affected calculator, identify missing inputs, continue with other calculators
- Out-of-range inputs → Flag as invalid, block affected calculator, request validation
- Stale inputs → Block affected calculator, flag staleness with duration

**3. Evidence Retrieval Errors**
- Source unavailable → Continue with available sources, indicate reduced coverage, lower confidence
- Query timeout → Retry with exponential backoff (3 attempts), then proceed with partial results
- Malformed response → Log error, exclude source from results, continue with other sources

**4. VoI Computation Errors**
- Computation failure → Fall back to standard clinical question templates
- Invalid probability distributions → Use uniform distributions as fallback
- Timeout → Return top uncertainties by category without VoI scores

**5. Adjudication Errors**
- Conflicting rules → Present all conflicts to clinician, apply precedence logic, explain resolution
- No matching evidence → Indicate insufficient evidence, suggest manual review
- Confidence below threshold → Present recommendation with low confidence warning

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string;
    message: string;
    component: string;
    severity: "fatal" | "degraded" | "warning";
    details: Record<string, any>;
  };
  partialResults?: Partial<RxCompassOutput>;
  recoveryActions?: string[];
}
```

### Graceful Degradation Strategy

1. **Safety-First**: Never degrade safety checks—if safety gate cannot run, block adjudication
2. **Best-Effort Evidence**: Proceed with partial evidence, clearly indicate gaps
3. **Fallback Mechanisms**: Use simpler algorithms when sophisticated ones fail
4. **Transparent Limitations**: Always communicate what succeeded and what failed
5. **Partial Results**: Return maximum useful information even in failure scenarios

## Testing Strategy

### Dual Testing Approach

RxCompass™ requires both unit testing and property-based testing for comprehensive validation:

**Unit Tests** focus on:
- Specific clinical scenarios (e.g., "vancomycin dosing in dialysis patient")
- Edge cases (e.g., "age = 0", "creatinine = 0")
- Integration points between components
- Error conditions with specific inputs
- Regulatory compliance scenarios

**Property-Based Tests** focus on:
- Universal properties across all inputs (e.g., "calculator determinism holds for all valid inputs")
- Comprehensive input coverage through randomization
- Invariants that must hold regardless of data
- Round-trip properties (e.g., "serialize then deserialize produces equivalent object")

Both approaches are complementary and necessary—unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Framework Selection**: 
- Python: Hypothesis
- TypeScript: fast-check
- Java: jqwik

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: rxcompass, Property {number}: {property_text}`

**Example Property Test Structure**:

```python
from hypothesis import given, strategies as st
import pytest

# Feature: rxcompass, Property 7: Calculator Determinism
@given(
    age=st.integers(min_value=18, max_value=120),
    weight=st.floats(min_value=40, max_value=200),
    creatinine=st.floats(min_value=0.5, max_value=15.0),
    sex=st.sampled_from(['M', 'F'])
)
def test_cockcroft_gault_determinism(age, weight, creatinine, sex):
    """For any set of calculator inputs, running the same calculator twice 
    with identical inputs should produce identical outputs."""
    
    result1 = compute_cockcroft_gault(age, weight, creatinine, sex)
    result2 = compute_cockcroft_gault(age, weight, creatinine, sex)
    
    assert result1 == result2, "Calculator should be deterministic"
    assert result1.creatinine_clearance == result2.creatinine_clearance
```

### Test Coverage Requirements

**Component-Level Testing**:
- Data Normalizer: 90%+ code coverage, all FHIR resource types
- Safety Gate: 100% coverage of all calculators and constraints
- VoI Engine: 85%+ coverage, all uncertainty types
- CEG: 90%+ coverage, all evidence tiers and conflict scenarios
- Adjudicator: 90%+ coverage, all decision paths

**Integration Testing**:
- End-to-end scenarios covering all workflow paths
- Multi-component failure scenarios
- Performance testing with realistic data volumes
- Concurrent request handling

**Regulatory Testing**:
- FDA CDS criteria validation (assistive, transparent, explainable)
- Audit trail completeness verification
- Human-in-the-loop enforcement validation
- Override tracking verification

### Validation Data Sets

**Synthetic Data**:
- Property-based test generators for all input types
- Edge case generators (boundary values, missing data, stale data)
- Adversarial inputs (malformed FHIR, conflicting evidence)

**Clinical Scenarios**:
- Curated antibiotic stewardship cases from literature
- De-identified real-world cases (with IRB approval)
- Guideline-based reference scenarios

**Regression Test Suite**:
- All previously identified bugs
- All regulatory compliance scenarios
- All safety-critical scenarios

### Continuous Validation

**Evidence Freshness Testing**:
- Weekly validation against current FDA labels
- Monthly validation against society guidelines
- Automated regression testing when evidence updates detected

**Calculator Validation**:
- Annual validation against published reference values
- Comparison with established clinical calculators (MDCalc, ClinCalc)
- Validation against peer-reviewed literature

**Metrics Tracking**:
- Unsafe prescription interception rate
- Guideline adherence rate
- VoI question adoption rate
- Time-to-decision
- Override rate and reasons
- Confidence calibration (predicted vs actual accuracy)
