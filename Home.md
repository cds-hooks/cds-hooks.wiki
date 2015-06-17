This specification describes a ["hook"-based](http://en.wikipedia.org/wiki/Hooking) pattern for invoking clinical decision support from within a clinical workflow. It augments the EHR to offer an opportunity for CDS Services to learn about in-workflow user activity, collect additional data, and propose actionable recommendations. The API supports:

1. Synchronous, triggered CDS calls that return advice or recommendations
2. Launching a user-facing app when CDS requires live human interaction 
3. Long-running, non-modal CDS sessions that observe EHR activity as it occurs

Technical goals:
* Build on open standards
* Secure access to clinical data
* Real-world performance 

## Core flow

<a href="http://www.websequencediagrams.com/cgi-bin/lz=VGl0bGUgRUhSIENhbGxpbmcgYSBDRFMgSG9vawoKRUhSIC0-IEVIUjogVXNlciBFdmVudDpcbmUuZy4gV3JpdGUgUnhcbltpbnZva2VzIGhvb2tdCk5vdGUgb3ZlcgA0BiRjZHMgSW5wdXQgUGFyYW1ldGVycyBpbmNsdWRpbmc6XG4gKiBpbnRlbnQ6IGV2YWx1YXRlLXByZXNjcmlwdGlvbgAdBWxhdW5jaDoge29wYXF1ZSBpZH0ANQVjbwA0B3tGSElSIE1lZGljYXRpb25QADcLACUGcHJlLWZldGNoLWRhdGE6IHtCdW5kbGUgb2YgADcFcmVzb3VyY2VzfQCBcwhDRFMgU2VydmVyOiBQT1NUIC8kY2RzCgoKb3B0IEFkLWhvYwA1BnF1ZXJpZXMKICAgACoLAII1CQCCLAVHRVQgL09ic2VydgCBHAU_Li4uACwFAFoTewBRDHJlc3BvbnNlfQplbmQKAIJVCwCBEwwAgmIFT3V0AIJKHmRpc3BsYXkAgiYIQ29tbXVuAIIqB1JlcXVlc3QAgiQIb3Bvc2FsAII0JHIAMwYtYXBwLQCDHgkAgwkFRmxhZ30KAIF-E0NEUwCBTgkAgkgFV2hlbgCEdgVzZXRzAD8TAIIeCwCDCQ5MAIQTBSBTTUFSVCBBcHAAgnATAIM6DEludGVyYWN0IHdpdGggdXNlclxuKGNvbGxlY3QgZGF0YSwgZXRjKVxuAINGBQCBX4EMAIRKEgCHFAcAhQ8KLmNvbXBsZXRlZAplbmQ&s=qsd"><img src="http://www.websequencediagrams.com/cgi-bin/cdraw?lz=VGl0bGUgRUhSIENhbGxpbmcgYSBDRFMgSG9vawoKRUhSIC0-IEVIUjogVXNlciBFdmVudDpcbmUuZy4gV3JpdGUgUnhcbltpbnZva2VzIGhvb2tdCk5vdGUgb3ZlcgA0BiRjZHMgSW5wdXQgUGFyYW1ldGVycyBpbmNsdWRpbmc6XG4gKiBpbnRlbnQ6IGV2YWx1YXRlLXByZXNjcmlwdGlvbgAdBWxhdW5jaDoge29wYXF1ZSBpZH0ANQVjbwA0B3tGSElSIE1lZGljYXRpb25QADcLACUGcHJlLWZldGNoLWRhdGE6IHtCdW5kbGUgb2YgADcFcmVzb3VyY2VzfQCBcwhDRFMgU2VydmVyOiBQT1NUIC8kY2RzCgoKb3B0IEFkLWhvYwA1BnF1ZXJpZXMKICAgACoLAII1CQCCLAVHRVQgL09ic2VydgCBHAU_Li4uACwFAFoTewBRDHJlc3BvbnNlfQplbmQKAIJVCwCBEwwAgmIFT3V0AIJKHmRpc3BsYXkAgiYIQ29tbXVuAIIqB1JlcXVlc3QAgiQIb3Bvc2FsAII0JHIAMwYtYXBwLQCDHgkAgwkFRmxhZ30KAIF-E0NEUwCBTgkAgkgFV2hlbgCEdgVzZXRzAD8TAIIeCwCDCQ5MAIQTBSBTTUFSVCBBcHAAgnATAIM6DEludGVyYWN0IHdpdGggdXNlclxuKGNvbGxlY3QgZGF0YSwgZXRjKVxuAINGBQCBX4EMAIRKEgCHFAcAhQ8KLmNvbXBsZXRlZAplbmQ&s=qsd"></a>

## Setup (out of band)

In the scenarios below, we'll talk about hooks in a "SMART EHR" that call out to a "SMART CDS Service". To keep this concrete, you can imagine a SMART-enabled Cerner or Epic system calling a SMART-enabled CDS service that evaluates proposed medication prescriptions.

We describe APIs in two directions: the CDS Service exposes an API that the EHR consumes, and the EHR exposes an API that the CDS Service consumes. Ahead of time, OAuth 2.0 client registration occurs on both sides:

 * EHR registers its JSON Web Key Set URL with the CDS Service, obtaining a `client_id`
 * CDS Service registers its JSON Web Key Set URL with the EHR, obtaining a `client_id`

The CDS Service registers a set of "hooks" with the EHR indicating the conditions under which the EHR should call the CDS Service. For example, the CDS Service might say "please call me in the context of writing new prescriptions," or "in the context of creating new MRI orders." This specification doesn't standardize the hook registration process; different EHR systems may support very different triggering capabilities. But when triggered, these hooks provide a consistent, well-defined behavior that do we specify. To achieve consistency, the EHR must record at least the following details for each registered hook:

1. The CDS Service to call (e.g. "https://medication-decider.example.com")
2. The conditions under which to call it (e.g. just before completing data entry for a new prescription)
3. The codified `intent` of the hook (e.g. `evaluate-prescription`)
4. A "[pre-fetch template](./Prefetch-Templates)" describing what existing clincal data should be passed along with the call  (e.g. patient demographics, current medication list, current allergy list)

## Calling a service

In response to some internal user-triggered event, the EHR decides to call an external service. We'll take the example of an e-prescribing workflow where the end-user has entered a prescription and the EHR would like to invoke an external CDS service to evaluate the proposed prescription. (For more details about this hook, see the [`evaluate-prescription`](Intents) intent.) The EHR prepares a set of input Parameters for the call as follows:

<table>

<tr>
  <th>parameter</th>
  <th>cardinality</th>
  <th>meaning</th>
</tr>
<tr>
  <td><pre>launch</pre></td>
  <td>1..1</td>
  <td>The named intent of the CDS call. See [Intents](intents) for further details.</td>
</tr>
<tr>
  <td colspan="3">Example: <pre>"valueString": "abc123"</pre></td>
</tr>
<tr>
  <td><pre>intent</pre></td>
  <td>1..1</td>
  <td>An opaque, unique ID generated by the EHR to identify this service call.</td>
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