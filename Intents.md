## Pre-defined CDS "intents"

We describe a set of "intents" to support common functionality out of the box. But this is not a closed set; anyone can define new intents to address new use cases.

### `evaluate-prescription` intent

**Purpose**: Obtain feedback from an external CDS system about a proposed medication prescription.

**Contextual data**: The set of proposed medication prescriptions. using the FHIR `MedicationPrescription` resource. For example, the input parameter

```
{
  "name": "content",
  "resource": {
    "resourceType": "MedicationPrescription",
    "patient": ...
  }
}
```


### `evaluate-order` intent

**Purpose**: Obtain feedback from an external CDS system about a proposed order (e.g. lab test, imaging).

**Contextual data**: The set of proposed medication orders. using the FHIR `DiagnosticOrder` resource. For example, the input parameter
```
{
  "name": "content",
  "resource": {
    "resourceType": "DiagnosticOrder",
    "subject": ...
  }
}
```