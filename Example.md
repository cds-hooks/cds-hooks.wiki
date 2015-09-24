# Simple price check service

## Request

Trigger: `medication-prescribe` event, where user has just selected a medication in the process of writing a new prescription. Note: the prescription isn't "done" yet, but we're already calling out for feedback.

```
POST https://cds-service.example.com/cms-price-check/$cds-hook
Content-Type: application/json;charset=UTF-8
Accept: application/json, text/plain, */*

{
  "resourceType": "Parameters", 
  "parameter": [
    {
      "name": "sessionId", 
      "valueString": "f03c7a21-dd02-4cd4-859f-3d0caa0ab42a"
    },{
      "name": "activityId", 
      "valueString": "565a1dd3-71b2-4f75-8f55-692fcaaccbf6f"
    }, 
    {
      "name": "redirect", 
      "valueString": "https://ehr.example.com/service-done.html"
    }, 
    {
      "name": "activity", 
      "valueString": "evaluate-prescription"
    }, 
    {
      "resource": {
        "status": "draft", 
        "startDate": "2015-09-18", 
        "patient": {
          "reference": "Patient/example"
        }, 
        "resourceType": "MedicationOrder", 
        "dosageInstruction": [
          {
            "doseQuantity": {
              "code": "{pill}", 
              "system": "https://unitsofmeasure.org", 
              "value": 1
            }, 
            "timing": [
              {
                "repeat": {
                  "periodUnits": "d", 
                  "frequency": 1, 
                  "period": 1
                }
              }
            ]
          }
        ], 
        "medicationCodeableConcept": {
          "text": "Ondansetron 4 MG Oral Tablet", 
          "coding": [
            {
              "code": "198052", 
              "display": "Ondansetron 4 MG Oral Tablet", 
              "system": "https://www.nlm.nih.gov/research/umls/rxnorm"
            }
          ]
        }, 
        "endDate": "2015-10-18"
      }, 
      "name": "context"
    },
  ]
}
```

## Response

```
Content-Type: application/json

{
  "resourceType": "Parameters", 
  "parameter": [
    {
      "name": "card",
      "part": [
        {
          "name": "summary", 
          "valueString": "Cost: $56"
        }, 
        {
          "name": "source", 
          "valueString": "CMS Public Use Files"
        }, 
        {
          "name": "indicator", 
          "valueString": "info"
        }
      ] 
    }
  ]
}
```
