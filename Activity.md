## Pre-defined CDS "activities"

We describe a set of "activities" to support common use cases out of the box.
But **this is not a closed set**; anyone can define new activities to address new use
cases.

### `medication-prescribe` activity

**Purpose**: Inform an external CDS service that the user is in the proces sof
prescirbing a new medication, and elicit feedback about the
prescription-in-progress.

**Contextual data**: The set of proposed medication prescriptions. using the FHIR `MedicationPrescription` resource. For example, the input parameter

```
{
  "name": "content",
  "resource": {
    "resourceType": "MedicationPrescription",
    "medicationCodeableConcept: {...}
  }
}
```


### `order-review` activity

**Purpose**: Inform an external CDS service that the user is in the proces sof
reviewing a set of orders, and elicit feedback about the orders being reviewed.

**Contextual data**: The set of orders being reviewed on-screen, represented
using a combination of MedicationOrder, DiagnosticOrder, DeviceUseRequest,
ReferralRequest, and ProcedureRequest

```
{
  "name": "content",
  "resource": {
    "resourceType": "DiagnosticOrder",
    "subject": ...
  }
}
```

### `patient-view` activity

**Purpose**: Inform an external CDS service that the user has just opened a new
patient record and is viewing a summary screen or "face sheet", and elicit
feedback about this patient.

**Contextual data**: The current patient, using the Patient resource.

```
{
  "name": "content",
  "resource": {
    "resourceType": "Patient",
    "name": ...
  }
}
```


