## Overview

The CDS Hook Metadata operation advertises a description of the service, its trigger events, and its data requirements. The operation takes no input parameters; it simply exposes a fixed set of parameters
that EHRs can use for dynamic configuration.

## Input Fields
None


## Output fields

The CDS Hook Metadata operation includes the following output fields:

```
{
  name:                   1..1 valueString,
  description:            1..1 valueString,
  activity:               1..1 valueCoding,
  preFetchTemplate:       0..* valueString
}
```
(Note: the condensed representation above is shown for readability; when packed into a JSON structure for transmission, the fields will appear in a FHIR Parameters resource as `name`, `value[x]`, and `resource` fields. See [[example|Example]].)

**`name`** Short, friendly name for the service

**`description`** Descriptive text explaining the service to a user who wants to decide whether to enable the service

**`activity`** name of the trigger Activity (expressed as a coding, preferably drawn from SMART's [[activity catalog|Activity]]) that this service responds to (e.g. `patient-view`, or `medication-prescribe`). 

**`preFetchTemplate`** as a performance tweak, the service may request data from the EHR
at the time the hook is invoked. More than one `preFetchTemplate` value may be supplied; each
value generates a single result, and the EHR combines the results, in order, in a Bundle of 
`preFetchData` (see [[Prefetch-Template]]) (Note that
in the absence of `preFetchData`, an external service can always execute FHIR
REST API calls against the EHR server to obtain additional data ad-hoc.)


## Example

```json
{
  "resourceType": "Parameters",
  "parameter": [{
    "name": "name",
    "valueString": "CMS Pricing Service"
  },{
    "name": "description",
    "valueString": "Estimate the price of a prescription based on historical pharmacy dispensing data"
  },{
    "name": "activity",
    "valueCoding": {
      "system": "http://cds-hooks.smarthealthit.org/activity",
      "code": "medication-prescribe"
    }
  },{
    "name": "preFetchTemplate",
    "valueString": "Patient/{{Patient.id}}"
  },{
    "name": "preFetchTemplate",
    "valueString": "MedicationOrder?patient={{Patient.id}}"
  }]
}
```