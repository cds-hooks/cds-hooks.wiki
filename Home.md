This specification describes a ["hook"-based](http://en.wikipedia.org/wiki/Hooking) pattern for invoking clinical decision support from within a clinical workflow. It augments the EHR to offer an opportunity for CDS Services to learn about in-workflow user activity, collect additional data, and propose actionable recommendations. The API supports:

1. Synchronous, triggered CDS calls that return advice or recommendations
2. Launching a user-facing app when CDS requires human interaction 
3. Long-running, non-modal CDS sessions that observe EHR activity as it occurs

Technical goals:
* Build on open standards
* Secure access to clinical data
* Real-world performance 

## Core flow

User activity inside the EHR causes various **CDS hooks** to trigger.  For example:

 * `patient-view` triggers on opening a new patient record
 * `medication-prescribe` triggers on authoring a new prescription
 * `order-review` triggers on viewing pending orders for approval

When a hook triggers, the EHR notifies every CDS service subscribed to that hook. These services must then provide near-real-time feedback about the triggering event. Each service gets some basic common information about the EHR context (via the `context` parameter of the hook) plus whatever service-specific data are required (via the `pre-fetch-template` parameter).

[[images/overview-with-decisions.png]]


### CDS Cards

Each CDS service can return any number of **cards** in response to the hook. Each card conveys some combination of text (*information card*), alternative suggestions (*suggestion card*), and links to outside applications or reference materials (*app link card*). A user sees these cards — one or more of each type — embedded in the EHR, and can interact with them as follows:

* *information card*: provides text for the user to read.
* *suggestion card*: provides a built-in button that the user can click to accept a proposed change. Clicking automatically populates the suggested change into the EHR's UI.
* *app link card*: provides a link to an external application where the user can supply details, step through a flowchart, or do anything else required to help reach an informed decision. When the user has finished, flow returns to the EHR. At that point, the EHR re-triggers the initial CDS hook. The re-triggering can result in the same cards or different cards as before, and may also include **decisions** (see below).

### CDS Decisions

After a user has interacted with an external app (via an *app link card*), the CDS service has an opportunity to communicate the user's decision to the EHR directly, without the need to display an additional card. For example, a user might launch an external hypertension management app, and upon returning to the EHR's prescription page she expects her new blood pressure prescription to "just be there". By returning a *decision* **instead of a card**, the CDS service ensures the expected behavior.


## Sequence diagram

See draft [here](http://www.websequencediagrams.com/cgi-bin/lz=VGl0bGUgRUhSIENhbGxpbmcgYSBDRFMgSG9vawoKRUhSIC0-IEVIUjogVXNlciBFdmVudDpcbmUuZy4gV3JpdGUgUnhcbltpbnZva2VzIGhvb2tdCk5vdGUgb3ZlcgA0BiRjZHMgSW5wdXQgUGFyYW1ldGVycyBpbmNsdWRpbmc6XG4gKiBpbnRlbnQ6IGV2YWx1YXRlLXByZXNjcmlwdGlvbgAdBWxhdW5jaDoge29wYXF1ZSBpZH0ANQVjbwA0B3tGSElSIE1lZGljYXRpb25QADcLACUGcHJlLWZldGNoLWRhdGE6IHtCdW5kbGUgb2YgADcFcmVzb3VyY2VzfQCBcwhDRFMgU2VydmVyOiBQT1NUIC8kY2RzCgoKb3B0IEFkLWhvYwA1BnF1ZXJpZXMKICAgACoLAII1CQCCLAVHRVQgL09ic2VydgCBHAU_Li4uACwFAFoTewBRDHJlc3BvbnNlfQplbmQKAIJVCwCBEwwAgmIFT3V0AIJKHmRpc3BsYXkAgiYIQ29tbXVuAIIqB1JlcXVlc3QAgiQIb3Bvc2FsAII0JHIAMwYtYXBwLQCDHgkAgwkFRmxhZ30KAIF-E0NEUwCBTgkAgkgFV2hlbgCEdgVzZXRzAD8TAIIeCwCDCQ5MAIQTBSBTTUFSVCBBcHAAgnATAIM6DEludGVyYWN0IHdpdGggdXNlclxuKGNvbGxlY3QgZGF0YSwgZXRjKVxuAINGBQCBX4EMAIRKEgCHFAcAhQ8KLmNvbXBsZXRlZAplbmQ&s=qsd)
## Setup (out of band)

In the scenarios below, we'll talk about hooks in a "SMART EHR" that call out to a "SMART CDS Service". To keep this concrete, you can imagine a SMART-enabled athenahealth, Cerner, Epic system calling a SMART-enabled CDS service that evaluates proposed medication prescriptions.

The CDS Service registers a set of "hooks" with the EHR indicating the conditions under which the EHR should call the CDS Service. For example, the CDS Service might say "please call me in the context of writing new prescriptions," or "in the context of opening a new patient record." This specification doesn't standardize the entire hook registration process; different EHR systems may support very different triggering capabilities. But when triggered, these hooks provide a consistent, well-defined behavior that we do specify. To achieve consistency, the EHR must record at least the following details for each registered hook:

1. The CDS Service to call (e.g. "https://medication-decider.example.com")
2. The codified `intent` of the hook (e.g. `medication-prescribe`)
3. A "[pre-fetch template](./Prefetch-Templates)" describing what existing clinical data should be passed along with the call  (e.g. patient demographics, current medication list, current allergy list)
4. Any special restrictions about when to call it (e.g. only for a certain subset of patients — this part is not standardized, but may be an important performance optimization)

For details about the OAuth 2.0 based security model, see [[Security]]

## Calling a service

In response to some internal user-triggered event, the EHR calls an external service. We'll take the example of an e-prescribing workflow where the end-user has entered a prescription and the EHR would like to invoke an external CDS service to evaluate the proposed prescription. (For more details about this hook, see the [`evaluate-prescription`](Intents) intent.) The EHR prepares a set of input Parameters for the call as follows:

<table>

<tr>
  <th>parameter</th>
  <th>cardinality</th>
  <th>meaning</th>
</tr>
<tr>
  <td><pre>launch</pre></td>
  <td>1..1</td>
  <td>An opaque, unique ID generated by the EHR to identify this service call.</td>
</tr>
<tr>
  <td colspan="3">Example: <pre>"valueString": "abc123"</pre></td>
</tr>
<tr>
  <td><pre>intent</pre></td>
  <td>1..1</td>
  <td>The named intent of the CDS call. See [Intents](intents) for further details.</td>
</tr>
<tr>
  <td colspan="3">Example: <pre>"valueString": "evaluate-prescription"</pre></td>
</tr>
<tr>
  <td><pre>content</pre></td>
  <td>0..*</td> 
  <td>The content that is the focus of this CDS call. The details (which resources and which elements of those resources) will be intent-specific. Here, for the <code>evaluate-prescription</code> intent, the required <code>content</code> is a single <code>MedicationPrescription</code> resource.</td>
</tr>
<tr>
  <td colspan="3">Example: <pre>"resource": {
  "resourceType": "MedicationPrescription",
  "medicationCodeableConcept": ...
}</pre></td>
</tr>
<tr>
  <td><pre>pre-fetch-data</pre></td>
  <td>0..1</td> 
  <td>If the service has registered a pre-fetch template with the EHR, the requested data are passed to the service in this pre-fetch bundle. </td>
</tr>
<tr>
  <td colspan="3">Example: <pre>"resource": {
  "resourceType": "Bundle",
  "type": "transaction-response",
  "entry": [
    ...
  ]
}</pre></td>
</tr>
</table>

### Example invocation

So a complete CDS call might look like:

```
POST /path/to/invoke/cds
Host: rx-eval.example.org
Content-type: application/json

{
  "resourceType": "Parameters",
  "id": "example",
  "parameter": [
    {
      "name": "launch",
      "valueString": "b2138e01-755a-4f1f-a746-a115094299e5"
    }, {
      "name": "intent",
      "valueString": "evaluate-prescription"
    }, {
      "name": "content",
      "resource": {
        "resourceType": "MedicationPrescription",
        "medicationCodeableConcept": {
          "coding": [
            {
              "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
              "code": "310333",
              "display": "fexofenadine 180 MG Oral Tablet"
            }
          ]
        },
        "dosageInstruction": [
          {
            "text": "1 daily",
            "scheduledTiming": {
              "repeat": {
                "bounds": {
                  "start": "2015-05-10"
                },
                "duration": 1,
                "durationUnits": "d",
                "frequency": 1
              }
            },
            "doseQuantity": {
              "value": 1,
              "units": "{tablet}",
              "system": "http://unitsofmeasure.org",
              "code": "{tablet}"
            }
          }
        ],
        "dispense": {
          "numberOfRepeatsAllowed": 1,
          "quantity": {
            "value": 90,
            "units": "{tablet}",
            "system": "http://unitsofmeasure.org",
            "code": "{tablet}"
          },
          "expectedSupplyDuration": {
            "value": 90,
            "units": "days",
            "system": "http://unitsofmeasure.org",
            "code": "d"
          }
        }
      }
    }
  ]
}
```
