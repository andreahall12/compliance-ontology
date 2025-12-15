# Compliance Ontology (CO)

A semantic standard for linking Technical Evidence (UCO), Governance Policy (OSCAL), and Process Models (Gemara).

This ontology serves as the "glue" layer (Gemara Layer 4: Evaluation) that connects:
1.  **What you have** (UCO Evidence like files, processes)
2.  **What you must do** (OSCAL/NIST Controls)
3.  **How you check it** (Gemara Policies)

## Core Concepts

- **`co:AssessmentRecord`**: An immutable record of a compliance check.
- **`co:Finding`**: A subclass of AssessmentRecord specifically for failures.
- **`co:evaluates`**: Links to the technical evidence (UCO Object).
- **`co:satisfiesControl`**: Links to the governance control (OSCAL Control).
- **`co:derivedFromPolicy`**: Links to the organizational policy (Gemara Policy).
- **`co:hasVerdict`**: The result (`PASS`, `FAIL`, `ERROR`, `MANUAL`).

## Integration

### Unified Cyber Ontology (UCO)
We import `uco-core` and `uco-observable` to describe the technical assets being assessed.

### Gemara
We align with the Gemara "Evaluation" layer. `co:AssessmentActivity` represents the execution, and `co:Policy` represents the logic from Gemara Layer 3.

### OSCAL
We use `co:Control` to represent OSCAL controls. Use `co:satisfiesControl` to point to the specific Control URI (e.g., a NIST 800-53 control definition).

## Usage Examples

### 1. Basic File Permission Check
See `example_assessment.ttl`: Verifies that `/etc/passwd` permissions are correct.

### 2. Network Security (Telnet Detection)
See `example_complex_network.ttl`:
- **Scenario**: Detection of an active Telnet connection (port 23).
- **Policy**: "Prohibit Insecure Protocols".
- **Result**: `co:Finding` with verdict `FAIL`.

### 3. Process Privilege Check (Root User)
See `example_complex_process.ttl`:
- **Scenario**: Nginx web server running as root.
- **Policy**: "Web Servers Must Run as Non-Privileged User".
- **Result**: `co:Finding` with verdict `FAIL`.

## Validation

The ontology includes strict SHACL shapes to ensure data integrity:
- Every `AssessmentRecord` must have exactly one verdict.
- Every `AssessmentRecord` must link to at least one Control and one piece of Evidence.
- Every `co:Finding` must have a verdict of "FAIL".
