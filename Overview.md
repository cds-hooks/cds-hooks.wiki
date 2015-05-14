This specification describes a ["hook"-based](http://en.wikipedia.org/wiki/Hooking) pattern for invoking clinical decision support from within a clinical workflow. It augments the EHR to offer an opportunity for CDS Services to learn about user activity and propose changes or recommendations. The API supports:

1. Synchronous, triggered CDS calls that immediately return advice or recommendations
2. Launching a user-facing app when the CDS process requires live human interaction 
3. Long-running, non-modal CDS sessions that observe EHR activity as it occurs

Technical goals:
* Build on open standards
* Secure access to clinical data
* Real-world performance 

## Setup

In the scenarios below, we'll talk about hooks in a "SMART EHR" that call out to a "SMART CDS Service". To keep this concrete, you can imagine a SMART-enabled Cerner or Epic system calling a SMART-enabled CDS service that evaluates proposed medication prescriptions.

We describe APIs in two directions: the CDS Service exposes an API that the EHR consumes, and the EHR exposes an API that the CDS Service consumes. Ahead of time, OAuth 2.0 client registration occurs on both sides:

 * EHR registers its JSON Web Key Set URL with the CDS Service, obtaining an `client_id`
 * CDS Service registers its JSON Web Key Set URL with the EHR, obtaining an `client_id`

The CDS Service explains to the EHR, out-of-band, the conditions under which it would like to be called. For example, the CDS Service might say "I want to be called in the context of writing new prescriptions," or "in the context of creating new MRI orders." We do not attempt to standardize this part of the process; different EHR systems may support very different capabilities. But when triggered, these hooks have a consistent, well-defined behavior that we specify here. To achieve this consistency, for each hook the EHR should record:

1. The CDS Service to call (e.g. "https://medication-decider.example.com")
2. The conditions under which to call it (e.g. just before completing data entry for a new prescription)
3. The codified `intent` of the hook (e.g. `evaluate-prescription`)
4. Any contextual data that should be passed along with the call (e.g. the proposed prescription)
5. A template describing what existing clincal data should be passed along with the call  (e.g. patient demographics, current medication list, current allergy list)


## Pre-defined CDS "intents"

We describe a set of "intents" to support common functionality out of the box. But this is not a closed set; anyone can define new intents to address new use cases.

### `evaluate-prescription`

**Purpose**: Obtain feedback from an external CDS system about a proposed medication prescription.

**Contextual data**: The set of proposed medication prescriptions. using the FHIR `MedicationPrescription` resource. For example, the input parameter

```
{
  "name": "cds-context",
  "resource": {
    "resourceType": "MedicationPrescription",
    "patient": ...
  }
}
```


### `evaluate-order`

**Purpose**: Obtain feedback from an external CDS system about a proposed order (e.g. lab test, imaging).

**Contextual data**: The set of proposed medication orders. using the FHIR `DiagnosticOrder` resource. For example, the input parameter

```
{
  "name": "cds-context",
  "resource": {
    "resourceType": "DiagnosticOrder",
    "subject": ...
  }
}
```