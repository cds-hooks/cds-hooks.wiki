This specification describes a
["hook"-based](http://en.wikipedia.org/wiki/Hooking) pattern for invoking
decision support from within a clinical workflow. It augments the EHR
to offer an opportunity for CDS Services to learn about in-workflow user
activity, collect additional data, and propose actionable recommendations. The
API supports:

1. Synchronous, triggered CDS calls that return advice or recommendations
2. Launching a user-facing app when CDS requires human interaction
3. Long-running, non-modal CDS sessions that observe EHR activity in progress

Design goals:
* CDS process that enables end-to-end UX integration with the EHR
* Solve one important CDS problem with the simplest possible approach
* Build on open standards (leveraging vendor investment in SMART on FHIR)
* Enable tweaks for real-world performance without changing developers' mental model

## Building block

This specification defines a FHIR Operation called `$cds-hook`. For full details
about the operation including inputs, outputs, and examples, see [[CDS Hook Operation]].

## Core flow

User activity inside the EHR triggers various **CDS hooks**.  For example:

 * `patient-view` when opening a new patient record
 * `medication-prescribe` on authoring a new prescription
 * `order-review` on viewing pending orders for approval

On triggering a hook, the EHR notifies every CDS service subscribed to that
hook. These services must then provide near-real-time feedback about the
triggering event. Each service gets some basic common information about the EHR
context (via the `context` parameter of the hook) plus whatever
service-specific data are required (via the `pre-fetch-template` parameter).

[[images/overview-with-decisions.png]]


### CDS Cards

Each CDS service can return any number of **cards** in response to the hook.
Each card conveys some combination of text (*information card*), alternative
suggestions (*suggestion card*), and links to outside applications or reference
materials (*app link card*). A user sees these cards — one or more of each type
— embedded in the EHR, and can interact with them as follows:

* *information card*: provides text for the user to read.

* *suggestion card*: provides a built-in button that the user can click to accept a proposed change. Clicking automatically populates the suggested change into the EHR's UI.
* *app link card*: provides a link to an external application where the user can supply details, step through a flowchart, or do anything else required to help reach an informed decision. When the user has finished, flow returns to the EHR. At that point, the EHR re-triggers the initial CDS hook. The re-triggering can result in the same cards or different cards as before, and may also include **decisions** (see below).

### CDS Decisions

In addition to cards, a CDS service may also return **decisions** — but only
after a user has interacted with an external app via an *app link card*.
Returning a decision allows the the CDS service to communicate the user's
decision to the EHR, without the need to display an additional card.  For
example, a user might launch an external hypertension management app, and upon
returning to the EHR's prescription page she expects her new blood pressure
prescription to "just be there". By returning a decision **instead of a card**,
the CDS service achieves this expected behavior. *Note:* In order to return a
decision after a user interaction, the CDS service must maintain state
associated with the request's `launch` identifier; when the EHR invokes the
`$cds-hook` operation for a second time with the same `launch`, the service can
respond with decision(s) as well as cards.

## Full definition

For full details about the operation including inputs, outputs, and examples,
see [[CDS Hook Operation]].

## Sequence diagram

See (out-of-date) draft [here](http://www.websequencediagrams.com/cgi-bin/lz=VGl0bGUgRUhSIENhbGxpbmcgYSBDRFMgSG9vawoKRUhSIC0-IEVIUjogVXNlciBFdmVudDpcbmUuZy4gV3JpdGUgUnhcbltpbnZva2VzIGhvb2tdCk5vdGUgb3ZlcgA0BiRjZHMgSW5wdXQgUGFyYW1ldGVycyBpbmNsdWRpbmc6XG4gKiBpbnRlbnQ6IGV2YWx1YXRlLXByZXNjcmlwdGlvbgAdBWxhdW5jaDoge29wYXF1ZSBpZH0ANQVjbwA0B3tGSElSIE1lZGljYXRpb25QADcLACUGcHJlLWZldGNoLWRhdGE6IHtCdW5kbGUgb2YgADcFcmVzb3VyY2VzfQCBcwhDRFMgU2VydmVyOiBQT1NUIC8kY2RzCgoKb3B0IEFkLWhvYwA1BnF1ZXJpZXMKICAgACoLAII1CQCCLAVHRVQgL09ic2VydgCBHAU_Li4uACwFAFoTewBRDHJlc3BvbnNlfQplbmQKAIJVCwCBEwwAgmIFT3V0AIJKHmRpc3BsYXkAgiYIQ29tbXVuAIIqB1JlcXVlc3QAgiQIb3Bvc2FsAII0JHIAMwYtYXBwLQCDHgkAgwkFRmxhZ30KAIF-E0NEUwCBTgkAgkgFV2hlbgCEdgVzZXRzAD8TAIIeCwCDCQ5MAIQTBSBTTUFSVCBBcHAAgnATAIM6DEludGVyYWN0IHdpdGggdXNlclxuKGNvbGxlY3QgZGF0YSwgZXRjKVxuAINGBQCBX4EMAIRKEgCHFAcAhQ8KLmNvbXBsZXRlZAplbmQ&s=qsd)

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

1. The CDS Service URL to to invoke (e.g.  "https://medication-decider.example.com/$cds-hook")

2. The codified `activity` of the hook (e.g. `medication-prescribe`)

3. Optional "[pre-fetch template](./Prefetch-Templates)" describing what existing clinical data should be passed along with the call  (e.g. patient demographics, current medication list, current allergy list)

4. Any special restrictions about when to call it (e.g. only for a certain
subset of patients — this part is not standardized, but may be an important
performance optimization)

## Security

For details about the OAuth 2.0 based security model, see [[Security]]