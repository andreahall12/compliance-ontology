@prefix co: <http://w3id.org/compliance-ontology#> .
@prefix uco-core: <https://ontology.unifiedcyberontology.org/uco/core/> .
@prefix uco-obs: <https://ontology.unifiedcyberontology.org/uco/observable/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

# ----------------------------------------------------------------
# COMPLIANCE ONTOLOGY (CO)
# A generic semantic standard for linking Technical Evidence (UCO) 
# to Governance Policy (OSCAL/NIST).
# ----------------------------------------------------------------

<http://w3id.org/compliance-ontology> a owl:Ontology ;
    rdfs:label "Compliance Overlay Ontology" ;
    rdfs:comment "A standard vocabulary for describing compliance assessments, findings, and verdicts independent of the tool used." .

# --- CLASSES ---

co:AssessmentRecord a owl:Class ;
    rdfs:subClassOf uco-core:Assertion ;
    rdfs:label "Assessment Record" ;
    rdfs:comment "An immutable record representing a single check of a technical asset against a specific control." .

co:Finding a owl:Class ;
    rdfs:subClassOf co:AssessmentRecord ;
    rdfs:label "Finding" ;
    rdfs:comment "An Assessment Record where the result was non-compliant (FAIL)." .

# --- PROPERTIES ---

co:evaluates a owl:ObjectProperty ;
    rdfs:label "Evaluates Evidence" ;
    rdfs:domain co:AssessmentRecord ;
    rdfs:range uco-core:UcoObject ;
    rdfs:comment "Links the Assessment to the specific UCO Evidence (File, Process, Network Connection) that was checked." .

co:implementsControl a owl:DatatypeProperty ;
    rdfs:label "Implements Control" ;
    rdfs:domain co:AssessmentRecord ;
    rdfs:range xsd:string ;
    rdfs:comment "The ID of the Governance Control being validated (e.g., 'NIST-800-53-AC-6' or an OSCAL UUID)." .

co:hasVerdict a owl:DatatypeProperty ;
    rdfs:label "Has Verdict" ;
    rdfs:domain co:AssessmentRecord ;
    rdfs:range xsd:string ;
    rdfs:comment "The final determination of the assessment (e.g., 'PASS', 'FAIL', 'ERROR')." .

co:assessedBy a owl:ObjectProperty ;
    rdfs:label "Assessed By" ;
    rdfs:domain co:AssessmentRecord ;
    rdfs:range uco-core:Identity ;
    rdfs:comment "The tool, person, or agent that performed the assessment (e.g., 'PACT Engine v1.0')." .