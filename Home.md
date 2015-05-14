This specification describes a ["hook"-based](http://en.wikipedia.org/wiki/Hooking) pattern for invoking clinical decision support from within a clinical workflow. It augments the EHR to offer an opportunity for CDS Services to learn about user activity and propose changes or recommendations. The API supports:

1. Synchronous, triggered CDS calls that return advice or recommendations
2. Launching a user-facing app when CDS requires live human interaction 
3. Long-running, non-modal CDS sessions that observe EHR activity as it occurs

Technical goals:
* Build on open standards
* Secure access to clinical data
* Real-world performance 

## Core flow

<a href="http://www.websequencediagrams.com/?lz=VGl0bGUgRUhSIENhbGxpbmcgYSBDRFMgSG9vawoKRUhSIC0-IEVIUjogVXNlciBFdmVudDpcbldyaXRlIFJ4XG5baW52b2tlcyBob29rXQpOb3RlIG92ZXIALwYkY2RzIElucHV0IFBhcmFtZXRlcnMgaW5jbHVkaW5nOlxuICogaW50ZW50OiBldmFsdWF0ZS1wcmVzY3JpcHRpb24AHQVsYXVuY2g6IHtvcGFxdWUgaWR9ADUFY28ANAd7RkhJUiBNZWRpY2F0aW9uUAA3CwAlBnByZS1mZXRjaC1kYXRhOiB7QnVuZGxlIG9mIAA3BXJlc291cmNlc30AgW4IQ0RTIFNlcnZlcjogUE9TVCAvJGNkcwCBVwsAFQwAgWQFT3V0AIFMHmRpc3BsYXkAgSgIQ29tbXVuAIEsB1JlcXVlc3QAgSYIb3Bvc2FsAIE2JHIAMwYtYXBwLQCCIAkAggsFRmxhZ30KAIE-CgCDQwlIVFRQIHJlc3BvbnNlCm9wdAAyEz10cnVlCiAgIACEGQUtPgCCAw5MAIMNBSBTTUFSVCBBcHAAJAUAXA4AgjQMSW50ZXJhY3Qgd2l0aCB1c2VyXG4oY29sbGVjdCBkYXRhLCBldGMpXG4AbAUAgVeBDACBRxIAhgkHAIQJCi5jb21wbGV0ZWQKZW5k&s=qsd"><img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=VGl0bGUgRUhSIENhbGxpbmcgYSBDRFMgSG9vawoKRUhSIC0-IEVIUjogVXNlciBFdmVudDpcbldyaXRlIFJ4XG5baW52b2tlcyBob29rXQpOb3RlIG92ZXIALwYkY2RzIElucHV0IFBhcmFtZXRlcnMgaW5jbHVkaW5nOlxuICogaW50ZW50OiBldmFsdWF0ZS1wcmVzY3JpcHRpb24AHQVsYXVuY2g6IHtvcGFxdWUgaWR9ADUFY28ANAd7RkhJUiBNZWRpY2F0aW9uUAA3CwAlBnByZS1mZXRjaC1kYXRhOiB7QnVuZGxlIG9mIAA3BXJlc291cmNlc30AgW4IQ0RTIFNlcnZlcjogUE9TVCAvJGNkcwCBVwsAFQwAgWQFT3V0AIFMHmRpc3BsYXkAgSgIQ29tbXVuAIEsB1JlcXVlc3QAgSYIb3Bvc2FsAIE2JHIAMwYtYXBwLQCCIAkAggsFRmxhZ30KAIE-CgCDQwlIVFRQIHJlc3BvbnNlCm9wdAAyEz10cnVlCiAgIACEGQUtPgCCAw5MAIMNBSBTTUFSVCBBcHAAJAUAXA4AgjQMSW50ZXJhY3Qgd2l0aCB1c2VyXG4oY29sbGVjdCBkYXRhLCBldGMpXG4AbAUAgVeBDACBRxIAhgkHAIQJCi5jb21wbGV0ZWQKZW5k&s=qsd"></a>

## Setup (out of band)

In the scenarios below, we'll talk about hooks in a "SMART EHR" that call out to a "SMART CDS Service". To keep this concrete, you can imagine a SMART-enabled Cerner or Epic system calling a SMART-enabled CDS service that evaluates proposed medication prescriptions.

We describe APIs in two directions: the CDS Service exposes an API that the EHR consumes, and the EHR exposes an API that the CDS Service consumes. Ahead of time, OAuth 2.0 client registration occurs on both sides:

 * EHR registers its JSON Web Key Set URL with the CDS Service, obtaining an `client_id`
 * CDS Service registers its JSON Web Key Set URL with the EHR, obtaining an `client_id`

The CDS Service registers a set of "hooks" with the EHR indicating the conditions under which the EHR should call the CDS Service. For example, the CDS Service might say "please call me in the context of writing new prescriptions," or "in the context of creating new MRI orders." This specification doesn't standardize the hook registration process; different EHR systems may support very different triggering capabilities. But when triggered, these hooks provide a consistent, well-defined behavior that do we specify. To achieve consistency, the EHR must record at least the following details for each registered hook:

1. The CDS Service to call (e.g. "https://medication-decider.example.com")
2. The conditions under which to call it (e.g. just before completing data entry for a new prescription)
3. The codified `intent` of the hook (e.g. `evaluate-prescription`)
4. A "[pre-fetch template](./Pre-fetch-Templates)" describing what existing clincal data should be passed along with the call  (e.g. patient demographics, current medication list, current allergy list)

## Pre-defined CDS "intents"

We describe a set of "intents" to support common functionality out of the box. But this is not a closed set; anyone can define new intents to address new use cases.

### `evaluate-prescription` intent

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


### `evaluate-order` intent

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