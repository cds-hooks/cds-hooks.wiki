## Background

This specification describes a
["hook"-based](http://en.wikipedia.org/wiki/Hooking) pattern for invoking
decision support from within a clinical workflow. It augments the EHR
to offer an opportunity for CDS Services to learn about in-workflow user
activity, collect additional data, and propose actionable recommendations. The
API supports:

1. Synchronous, triggered CDS calls that return advice or recommendations
2. Launching a user-facing app when CDS requires human interaction
3. Long-running, non-modal CDS sessions that observe EHR activity in progress

## Design goals:

* CDS process that enables end-to-end UX integration with the EHR
* Solve one important CDS problem with the simplest possible approach
* Build on open standards (leveraging vendor investment in SMART on FHIR)
* Enable  real-world performance tweaks without changing developers' mental model
