A Decision Support Service is invoked from an EHR hook, and has the opportunity to respond with a set of "Cards". Each card conveys:

 * `summary`: text message <140 characters displayed to clinician in-workflow
 * `source`: human-readable description of who/what generated this card
 * `indicator`: hint about the rgency of information in this card. Values: `success`, `info`, `warning`, `danger`
 * `link`: a set of Web links, each with a `label` and a `url`.
 * `suggestion`: a set of suggested alternatives for the user to consider, each with a `label` and an `alternative`

So for example, a draft prescription for a brand-name medication might lead to the following card, which proposed changing it to generic:
```
{
    "resourceType": "Parameters",
    "parameter": [
        {
            "name": "card",
            "part": [
                {
                    "name": "summary",
                    "valueString": "Cost: $1274. Save $1218 with a generic."
                },
                {
                    "name": "source",
                    "valueString": "CMS Public Use Files"
                },
                {
                    "name": "indicator",
                    "valueString": "info"
                },
                {
                    "name": "suggestion",
                    "part": [
                        {
                            "name": "label",
                            "valueString": "change to generic"
                        },
                        {
                            "name": "alternative",
                            "resource": {
                                "resourceType": "MedicationOrder",
                                "startDate": "2015-09-15",
                                "status": "draft",
                                "patient": {
                                    "reference": "Patient/example"
                                },
                                "medicationCodeableConcept": {
                                    "text": "Ondansetron 4 MG Disintegrating Oral Tablet",
                                    "coding": [
                                        {
                                            "code": "104894",
                                            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
                                            "display": "Ondansetron 4 MG Disintegrating Oral Tablet"
                                        }
                                    ]
                                },
                                "dosageInstruction": [
                                    {
                                        "doseQuantity": {
                                            "value": "2",
                                            "system": "http://unitsofmeasure.org",
                                            "code": "{pill}"
                                        },
                                        "timing": [
                                            {
                                                "repeat": {
                                                    "frequency": 1,
                                                    "period": 1,
                                                    "periodUnits": "d"
                                                }
                                            }
                                        ]
                                    }
                                ],
                                "reasonCodeableConcept": {
                                    "coding": [
                                        {
                                            "system": "http://snomed.info/sct",
                                            "code": "1201005",
                                            "display": "Benign essential hypertension"
                                        }
                                    ],
                                    "text": "Benign essential hypertension"
                                }
                            }
                        }
                    ]
                }
            ]
        }
    ]
}
```