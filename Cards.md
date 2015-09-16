A Decision Support Service is invoked from an EHR hook, and has the opportunity to respond with a set of "Cards". Each card conveys:

 * `summary`: a text message, <140 characters, to be displayed to the clinician in-workflow
 * `indicator`: a hint to the EHR about the urgency of information in this card. The allowed values are `success`, `info`, `warning`, and `danger` (in increasing order of severity).
 * `link`(s): a set of links, each with a `label` and a `url`.
 * `suggestion`(s): a set of suggested alternatives that a user may want to consider, each with a `label` and an `alternative` (which conveys the alternative as a FHIR resource)

So for example, we might have the following card suggesting a change to a generic prescription in response to a draft prescription for a brand-name med:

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