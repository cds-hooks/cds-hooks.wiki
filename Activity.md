## Pre-defined CDS "activities"

We describe a set of "activities" to support common use cases out of the box.
But **this is not a closed set**; anyone can define new activities to address new use
cases. To propose a new activity, please add it to the [[Proposed Activities]] page of this wiki.

Note that each activity (e.g. `medication-prescribe`) represents something the user is doing in the EHR; various hooks might respond to the same activity (e.g. a "price check" service and a "prior authorization" service might both respond to `medication-prescribe`).

Note also that each activity name below is a `code` that should be used to create a `coding` as follows:

    {
      "system": "http://cds-hooks.smarthealthit.org/activity",
      "code": "activity-name-here"
    }

---

### `medication-prescribe`

**Purpose**: Inform an external CDS service that the user is in the process of
prescribing a new medication, and solicit feedback about the
prescription-in-progress.

**Contextual data**: The set of proposed medication prescriptions. using the FHIR `MedicationPrescription` resource. For example, the input parameter

```
{
  "name": "context",
  "resource": {
    "resourceType": "MedicationPrescription",
    "medicationCodeableConcept: {...}
  }
}
```

---

### `order-review`

**Purpose**: Inform an external CDS service that the user is in the process of
reviewing a set of orders (sometimes known as a "shopping cart"), and solicit
feedback about the orders being reviewed.

**Contextual data**: The set of orders being reviewed on-screen, represented
using a combination of MedicationOrder, DiagnosticOrder, DeviceUseRequest,
ReferralRequest, and ProcedureRequest

```
{
  "name": "context",
  "resource": {
    "resourceType": "DiagnosticOrder",
    "subject": ...
  }
}
```
---

### `patient-view`

**Purpose**: Inform an external CDS service that the user has just opened a new
patient record and is viewing a summary screen or "face sheet", and solicit
feedback about this patient.

**Contextual data**: None required beyond default context.
