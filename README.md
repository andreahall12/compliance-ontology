# Compliance Ontology (CO)

A semantic standard for linking Technical Evidence (UCO), Governance Policy (OSCAL), and Process Models (Gemara).

This ontology serves as the "glue" layer (Gemara Layer 4: Evaluation) that connects:
1.  **What you have** (UCO Evidence like files, processes)
2.  **What you must do** (OSCAL/NIST Controls)
3.  **How you check it** (Gemara Policies)

## Core Concepts

- **`co:AssessmentRecord`**: An immutable record of a compliance check.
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

## Usage Example

See `example_assessment.ttl` for a complete example of a file permission check linking all three domains.

## Validation

The ontology includes SHACL shapes to ensure data validity (e.g., ensuring every assessment has a verdict).
