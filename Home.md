## Overview

This specification describes a
["hook"](http://en.wikipedia.org/wiki/Hooking)-based pattern for invoking
decision support from within a clinician's EHR workflow. The API supports:

1. Synchronous, workflow-triggered CDS calls returning information and suggestions
2. Launching a user-facing SMART app when CDS requires deeper interaction
3. Long-running, non-modal CDS sessions that observe EHR activity in progress

## Design goals

* CDS process that enables end-to-end UX integration with the EHR
* Solve one important CDS problem with the simplest possible approach
* Build on open standards (leveraging vendor investment in SMART on FHIR)
* Enable  real-world performance tweaks without changing developers' mental model

## How it works

User activity inside the EHR triggers **CDS hooks** in real-time.  For example:

 * `patient-view` when opening a new patient record
 * `medication-prescribe` on authoring a new prescription
 * `order-review` on viewing pending orders for approval

When a triggering activity occurs, the EHR notifies each CDS service registered for the activity (see [`$cds-hook` operation](./CDS Hook Operation)). These services must then provide near-real-time feedback about the
triggering event. Each service gets basic details about the EHR
context (via the `context` parameter of the hook) plus whatever
service-specific data are required (via the `pre-fetch-template` parameter).
  
  
[[images/overview-with-decisions.png]]


### CDS Cards

Each CDS service can return any number of **cards** in response to the hook.
Cards convey some combination of text (*information card*), alternative
suggestions (*suggestion card*), and links to apps or reference
materials (*app link card*). A user sees these cards — one or more of each type
— embedded in the EHR, and can interact with them as follows:

* *information card*: provides text for the user to read.

* *suggestion card*: provides a specific suggestion for which the EHR renders a button that the user can click to accept. Clicking automatically populates the suggested change into the EHR's UI.

* *app link card*: provides a link to a SMART app where the user can supply details, step through a flowchart, or do anything else required to help reach an informed decision. When the user has finished, flow returns to the EHR. At that point, the **EHR re-triggers the initial CDS hook**. The re-triggering may result in different cards, and may also include **decisions** (see below).

### CDS Decisions

In addition to cards, a CDS service may also return **decisions** — but only
after a user has interacted with the service via an *app link card*.
Returning a decision allows the the CDS service to communicate the user's choices  to the EHR without displaying an additional card.  For
example, a user might launch a hypertension management app, and upon
returning to the EHR's prescription page she expects her new blood pressure
prescription to "just be there". By returning a decision *instead of a card*,
the CDS service achieves this expected behavior. (*Note:* To return a
decision after a user interaction, the CDS service must maintain state
associated with the request's [`activityId`](./CDS Hook Operation);
when the EHR invokes the `$cds-hook` operation for a second time with the same
`activityId`, the service can respond with decisions on as well as cards.)

## Full definition

For details about the operation (inputs, outputs, and examples): [[CDS Hook Operation]].

## Setup (out of band)

In the scenarios below, we'll talk about hooks in a "SMART EHR" that call out
to a "SMART CDS Service". To keep this concrete, you can imagine a
SMART-enabled athenahealth, Cerner, or Epic system calling a CDS service that
evaluates proposed medication prescriptions.

The CDS Service registers a set of "hooks" with the EHR indicating the
conditions under which the EHR should call the CDS Service. For example, the
CDS Service might say "please call me in the context of writing new
prescriptions," (`medication-prescribe`) or "in the context of opening a new
patient record" (`patient-view`). This specification doesn't standardize the
entire hook registration process; different EHR systems may support very
different triggering capabilities. But when triggered, these hooks provide a
consistent, well-defined behavior that we do specify.

For consistency, the EHR must record at least the following details for each
registered hook:

1. The CDS Service URL to to invoke  
e.g.  "https://medication-decider.example.com/$cds-hook"

2. The codified `activity` of the hook (e.g. `medication-prescribe`)

3. Optional "[pre-fetch template](./Prefetch-Template)" describing what existing clinical data should be passed along with the call  (e.g. patient demographics, current medication list, current allergy list)

4. Any special restrictions about when to call it (e.g. only for a certain
subset of patients — this part is not standardized, but may be an important
performance optimization)

One way to manage the registration is to declare the hooks that a CDS server supports in it's FHIR conformance statement. When a CDS server does this, the assumed URL to invoke is [base]/$cds-hook where base is FHIR Server address. When declaring a CDS-Hook activity, the declaration in a Conformance statement looks like this:

    "rest" : { 
     "extension" : [{
      "url": "http://fhir-registry.smarthealthit.org/StructureDefinition/cds-activity",
      "extension": [{
        "url": "name",
        "valueString": "Fetch Patient Alerts"
      }, {
        "url": "activity",
        "valueCoding": {
          "system": "http://cds-hooks.smarthealthit.org/activity",
          "code": "patient-view",
          "display": "Provide any important information about a patient"
        }
      }, { 
        "url": "preFetchOptional",
        "valueString": "Patient/{{Patient.id}}"
      }],
    }

The 3 things to declare are - the name of the operation, the activity code that describes the interaction, and any preFetch URLs. The conformance statement differentiates between optional and mandatory ("preFetchMandatory") entries for the pre-fetch. in principle, all entries in the pre-fetch are optional; the CDS Server will fetch the data itself if it wants it. But this is only possible if  the request is accompanied by a URL of a FHIR server that the CDS server may consult for additional information_. If it's not, then the data must be provided in the preFetchData in the request.

## Security

For details about the OAuth 2.0 based security model, see [[Security]]