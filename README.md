# Compliance Ontology (CO)

A semantic standard for linking Technical Evidence (UCO), Governance Policy (OSCAL), and Process Models (Gemara).

## The Gemara 6-Layer Model

This ontology is designed to align with the [OpenSSF Gemara Model](https://github.com/ossf/gemara), providing a semantic representation for each of its six layers.

| Layer | Name | Ontology Class | Description |
| :--- | :--- | :--- | :--- |
| **1** | **Guidance** | `co:Guidance` | High-level standards (NIST CSF, ISO 27001). |
| **2** | **Controls** | `co:Control` | Technology-specific, threat-informed controls (linked via `co:mitigatesThreat`). |
| **3** | **Policy** | `co:Policy` | Organization-specific risk rules. |
| **4** | **Evaluation** | `co:AssessmentRecord` | The inspection of code/configs (`co:evaluates` UCO Evidence). |
| **5** | **Enforcement** | `co:EnforcementAction` | Prevention or remediation (e.g., `co:Remediation`). |
| **6** | **Audit** | `co:AuditReview` | Human review of compliance and conformance. |

## Authoring & Management (New)

Support for the **creation** and **validation** lifecycle of artifacts, inspired by the [Gemara MCP Server](https://github.com/complytime/gemara-mcp-server).

- **Lifecycle**: Track `co:version` and `co:validationStatus` (`DRAFT`, `VALIDATED`, `PUBLISHED`).
- **Scoping**: Define target environments (`co:Scope`) and link policies to them (`co:applicableToScope`).
- **Tools**: Attribute authorship to automated agents (`co:SoftwareAgent`, `co:authoringTool`).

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

### 1. Gemara Aligned Assessment (Authoring)
*File: `examples/example_assessment.ttl`*
Demonstrates the full chain from Guidance -> Control -> Policy -> Evaluation, including **versioning** and **scoping** metadata.

### 2. Business Workflow (Certifications & Money)
*File: `examples/example_business_workflow.ttl`*
- **Scenario**: Planning FIPS 140-3 testing for "Product X".
- **Data**: Includes an SOW ($50k), a Vendor (Acme Labs), and a Q3 2025 Roadmap Item.

### 3. Exception & Audit Workflow (Waiver)
*File: `examples/example_workflow_waiver.ttl`*
- **Scenario**: A legacy system fails a check (Telnet open), but has an active **Waiver**.
- **Result**: Finding verdict is `FAIL`, but `reviewStatus` is `DISMISSED` due to `co:hasException`.
- **Audit**: An `AuditReview` object links to the finding, confirming the mitigation.

## Validation (SHACL)

The ontology includes strict SHACL shapes to ensure data integrity for automated pipelines:
- Every `AssessmentRecord` must have exactly one verdict.
- Every `AssessmentRecord` must link to at least one Control and one piece of Evidence.
- Every `co:Finding` must have a verdict of "FAIL".
- Every `co:Exception` must have an expiration date and justification.
