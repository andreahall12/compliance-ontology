# Compliance Ontology (CO)

A semantic standard for linking Technical Evidence (UCO), Governance Policy (OSCAL), and Process Models (Gemara).

This ontology serves as the "glue" layer (Gemara Layer 4: Evaluation) that connects:
1.  **What you have** (UCO Evidence like files, processes)
2.  **What you must do** (OSCAL/NIST Controls)
3.  **How you check it** (Gemara Policies)
4.  **How you manage it** (Product Security & Audit Workflows)
5.  **The Business** (Certifications, Financials, Roadmap) - *New in v0.5*

## Core Concepts

- **`co:AssessmentRecord`**: An immutable record of a compliance check.
- **`co:Finding`**: A subclass of AssessmentRecord specifically for failures.
- **`co:evaluates`**: Links to the technical evidence (UCO Object).
- **`co:satisfiesControl`**: Links to the governance control (OSCAL Control).
- **`co:derivedFromPolicy`**: Links to the organizational policy (Gemara Policy).
- **`co:hasVerdict`**: The result (`PASS`, `FAIL`, `ERROR`, `MANUAL`).

## Business Module (`compliance_business_ontology.ttl`)

A dedicated module for the operations of a compliance organization.

- **Certifications**: Track goals like "FIPS 140-3" or "FedRAMP" (`co-bus:Certification`).
- **Roadmap**: Plan activities by quarter (`co-bus:RoadmapItem`).
- **Financials**: Link activities to money (`co-bus:SOW`, `co-bus:PurchaseOrder`, `co-bus:Invoice`).
- **People**: Assign Program Managers and Vendors (`co-bus:Personnel`, `co-bus:Vendor`).
- **Programs**: Group activities into larger efforts (`co-bus:ComplianceProgram`).

## Workflow & Management

Designed for Product Security teams and Auditors to manage the lifecycle of findings.

- **`co:Exception`**: Represents a risk acceptance or waiver (e.g., "Legacy Telnet allowed until 2025").
- **`co:Remediation`**: Represents the fix action taken (e.g., "Patch applied").
- **`co:AuditReview`**: Represents a human auditor's verification of a finding.
- **`co:reviewStatus`**: Status tracking (`OPEN`, `REVIEWED`, `CONFIRMED`, `DISMISSED`, `REMEDIATED`).
- **`co:environment`**: Deployment context (`PROD`, `STAGE`, `DEV`).

## Integration Architecture

### 1. Unified Cyber Ontology (UCO)
We import `uco-core` and `uco-observable` to describe the technical assets being assessed (Files, Processes, Network Connections).

### 2. Gemara (GRC Process)
We align with the **Gemara Layer 4 (Evaluation)**. 
- `co:AssessmentActivity` represents the execution event.
- `co:Policy` represents the logic from Gemara Layer 3.

### 3. OSCAL (Governance)
We use `co:Control` to represent OSCAL controls. Use `co:satisfiesControl` to point to the specific Control URI (e.g., a NIST 800-53 control definition).

## Usage Examples

All examples can be found in the [`examples/`](examples/) directory.

### 1. Business Workflow (Certifications & Money)
*File: `examples/example_business_workflow.ttl`*
- **Scenario**: Planning FIPS 140-3 testing for "Product X".
- **Data**: Includes an SOW ($50k), a Vendor (Acme Labs), and a Q3 2025 Roadmap Item.

### 2. Exception & Audit Workflow (Waiver)
*File: `examples/example_workflow_waiver.ttl`*
- **Scenario**: A legacy system fails a check (Telnet open), but has an active **Waiver**.
- **Result**: Finding verdict is `FAIL`, but `reviewStatus` is `DISMISSED` due to `co:hasException`.
- **Audit**: An `AuditReview` object links to the finding, confirming the mitigation.

### 3. Technical Examples
- **File Permissions**: `examples/example_assessment.ttl`
- **Network Security**: `examples/example_complex_network.ttl`
- **Process Privilege**: `examples/example_complex_process.ttl`

## Validation (SHACL)

The ontology includes strict SHACL shapes to ensure data integrity for automated pipelines:
- Every `AssessmentRecord` must have exactly one verdict.
- Every `AssessmentRecord` must link to at least one Control and one piece of Evidence.
- Every `co:Finding` must have a verdict of "FAIL".
- Every `co:Exception` must have an expiration date and justification.
