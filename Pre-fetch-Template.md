### A performance tweak

If real-world performance were no issue, an EHR could launch a CDS Service *without passing any clinical data* up-front. The CDS Service could then request any data it needed via EHR's REST API. But many CDS services must respond quickly (on the order of a second), and so we provide a performance tweak that allows an app to register a "pre-fetch template" with the EHR ahead of time. The pre-fetch template is a FHIR Bundle including a list of templated `read` and `search` operations to perform, where the following variables are defined:

|variable|meaning|
---------|--------
|`{{Patient.id}}`|The id of the patient in context|

Before calling the CDS Service, the EHR will fill out this template, replacing `{{Patient.id}}` with the id of the current patient (e.g. `123`) and then execute it as a set of FHIR `read` and `search` operations.

The resulting value is passed along to the CDS Service using the `pre-fetch-data` parameter (see below for a complete example).

**Note:** the response value will be a `Bundle` containing resources (in the case of `read`s), and additional bundles (in the case of `search`es). Yes, this means we have Bundles inside of Bundles (yikes -- but it is the thing we need)!

#### Example pre-fetch template
Here is an example pre-fetch template for a CDS service that wants to know, at call time:

 * patient demographics
 * Hemoglobin A1c readings for this patient

```
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [{
      "transaction" {
        "method": "GET",
        "url": "Patient/{{Patient.id}}"
      }
  },{
      "transaction" {
        "method": "GET",
        "url": "Observation?subject:Patient={{Patient.id}}&code=4548-4"
      }
  }]
}
```


For example:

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
        "birthDate": "1974-12-25",
        ...
      }
    },{
      "resource": {
        "resourceType": "Bundle",
        "type": "searchset",
        "entry": [{
          {
            "resourceType": "Bundle",
            "type": "searchset",
            "entry": [
              {
                "resource": {
                  "resourceType": "Observation",
                  "id": "789",
                  "code": {
                    "coding": [
                      {
                        "system": "http://loinc.org",
                        "code": "4548-4",
                        "display": "Hemoglobin A1c"
                      }
                    ]
                  },
                  "valueQuantity": {
                    "value": 6.4,
                    "units": "%",
                    "system": "http://unitsofmeasure.org",
                    "code": "%"
                  },
                  "status": "final",
                  "reliability": "ok",
                  "subject": {
                    "reference": "Patient/123"
                  }
                }
              }
            ]
          }
        }]
      }
    }]
  }
}
```