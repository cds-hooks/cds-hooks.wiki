### A performance tweak

If real-world performance were no issue, an EHR could launch a CDS Service passing only *context* data, and *without passing any additional clinical data* up-front. The CDS Service could then request any data it needed via the EHR's FHIR REST API.

But CDS services must respond quickly (on the order of 500 ms), and so we provide a performance tweak that allows an app to register a "pre-fetch template" with the EHR ahead of time.

The pre-fetch template is a FHIR Bundle including a list of templated `read` and `search` operations to perform, where the following variables are defined:

|variable|meaning|
---------|--------
|`{{Patient.id}}`|The id of the patient in context for this activity (e.g. `123`)|
|`{{User.id}}`|The type and id of the user for this session (e.g. `Practitioner/123`)|

Before calling the CDS Service, the EHR will fill out this template, replacing `{{Patient.id}}` with the id of the current patient (e.g. `123`) inside of any URL strings. The EHR then executes the requests in the template as a set of FHIR `read` and `search` operations (exactly as though they had been submitted to the server's "transaction" endpoint as a FHIR batch-type bundle).

The resulting response, which must be rendered in a single page — no "next page" links allowed — is passed along to the CDS Service using the `pre-fetch-data` parameter (see below for a complete example).

**Note:** *The response value will be a `Bundle` containing resources (in the case of reads), and additional bundles (in the case of searches). Yes, this means we have bundles inside of bundles (yikes — but it is the thing we need)!*

#### Example pre-fetch template
Here is an example pre-fetch template for a CDS service that wants to know, at call time:

 * Patient demographics
 * Most recent Hemoglobin A1c reading for this patient

```
{
  "resourceType": "Bundle",
  "type": "batch",
  "entry": [{
    "transaction" {
      "method": "GET",
      "url": "Patient/{{Patient.id}}"
    }
  },{
    "transaction" {
      "method": "GET",
      "url": "Observation?subject:Patient={{Patient.id}}&code=4548-4&_count=1&sort:sac=date"
    }
  }]
}
```

#### Example pre-fetch-data

```
{
  "name": "pre-fetch-data",
  "resource": {
    "resourceType": "Bundle",
    "type": "transaction-response",
    "entry": [{
      "resource": {
        "resourceType": "Patient",
        "gender": "male",
        "birthDate": "1974-12-25", ...
      }
    }, {
      "resource": {
        "resourceType": "Bundle",
        "type": "searchset",
        "entry": [{
          "resource": {
            "resourceType": "Observation",
            "code": {
              "coding": [{
                "system": "http://loinc.org",
                "code": "4548-4",
                "display": "Hemoglobin A1c"
              }]
            }, ...
          }
        }]
      }
    }]
  }
}
```
