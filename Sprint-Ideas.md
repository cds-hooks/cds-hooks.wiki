## Sprint 1 (two weeks):

#### Infrastructure:

 * Establish a [repository of "test cards"](https://github.com/cds-hooks/cds-hooks-wiki/issues/4)
 * Stand up a ["test card service"](https://github.com/cds-hooks/cds-hooks-wiki/issues/5) to host them (fixtures)
 * [Build a "CDS invoker" that simulates an EHR](https://github.com/cds-hooks/cds-hooks-wiki/issues/6), invoking external services with fixed payloads 

#### EHR participants:

 * Call a CDS Service for `patient-view` activity
 * Display text cards inline

#### CDS Service participants:

 * Build a CDS Service responding to `patient-view` activity
 * "Information cards" only (plain text), for a start

## Sprint 2 (two weeks):

#### Infrastructure:

 * Build a ["card validator"](https://github.com/cds-hooks/cds-hooks-wiki/issues/7) that provides rapid, automated feedback if cards have errors
 * [Integrate "card validator" into "test EHR"](https://github.com/cds-hooks/cds-hooks-wiki/issues/8)

#### EHR participants:

 * Display `app link` cards, and `information` cards with markdown, inline
 * Ensure that FHIR API endpoint is included in service calls

#### CDS Service participants:

 * Return `app link` cards and `information` card with markdown, inline

## Sprint 3 (two weeks):

#### Infrastructure:

 * Build a ["preFetch proxy"](https://github.com/cds-hooks/cds-hooks-wiki/issues/3) to automatically produce preFetch data when unavailable from EHR

 * Write a [CDS Service developer's tutorial](https://github.com/cds-hooks/cds-hooks-wiki/issues/2)

#### EHR participants:

 * Build support for `preFetch` data ?

#### CDS Service participants:

 * Set up automated testing with the CDS Invoker