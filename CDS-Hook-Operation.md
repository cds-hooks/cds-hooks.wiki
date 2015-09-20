## Overview

The CDS Hook operation is the core API request for CDS Hooks. It represents an outbound
call from the EHR, in the context of a user session, and in the context of
a *specific activity* within that user sesssion (e.g. opening a patient record;
prescribing a new med; or reviewing orders before signing them).

These specific activities (cataloged in [[this extensible set|Activity]]) each carry
some specific contextual data. For example, the `medication-prescribe` activity
carries contextual data including the MedicationOrder that the user is
currently authoring; and the `order-review` activity
carries  contextual data including the set of orders being reviewed on-screen
by the user (including resources of type MedicationOrder, DiagnosticOrder,
DeviceUseRequest, ReferralRequest, and ProcedureRequest).

The CDS service responds with a set of **CDS Cards** and a set of **CDS Decisions**.

## Example

For a complete example of a CDS Hooks exchange, see [[Example]].

## Input fields

The CDS Hook operation includes the following input fields:

```
{
  sessionId:              1..1 valueString,
  activityId:             1..1 valueString,
  activity:               1..1 valueString,
  redirect:               1..1 valueUri,
  context:                0..* resource(Any),
  preFetchData:           0..1 resource(Bundle)
}
```

(Note: the condensed representation above is shown for readability; when packed into a JSON structure for transmission, the fields will appear in a FHIR Parameters resource as `name`, `value[x]`, and `resource` fields. See [[example|Example]].)

**`sessionId`** opaque string representing the current user's EHR session,
with enough entropy to be non-guessable. The same value should be
used for all requests that occur within this session, allowing an external
service to associate requests and maintain session state if desired.

**`activityId`** opaque string representing the current user's activity
within the EHR session, with enough entropy to be non-guessable. The same
value should be used for all requests that occur within a single
activity (e.g. prescribing a single medication). This allows an external
service to associate requests with activity state, which is necessary to
support the following app-centric decision sequence:

  1. return *app link card* (on 1st invocation)
  2. interact with user via app (after user clicks link)
  3. (flow returns to EHR)
  4. return *decision* with user's choice (on 2nd invocation)

**`activity`** name of the [[Activity]] the user is performing in the EHR, and for which
this hook was triggered (e.g.  `patient-view`, or `medication-prescribe`)

**`redirect`** URL where an external app should send the user upon
completion of an external interaction. This is relevant only for services that
will return an *app link card*: if/when a user clicks through to launch an app,
it will be the app's job to send the user to this URL upon completion of user
interaction. (*Design note*: this field is supplied up-front, as part of the
initial request, to avoid requiring the EHR to embed any structured content in
app launch links. This helps support an important "degenerate" use case for app
link cards: pointing to static content. See below for details.)

**`context`** activity-specific contextual data (see [[Activity]]) that an external service
needs. (For exampe, with the `order-review` activity this will include
MedicationOrder and  Diagnostic resources, among others)

**`preFetchData`** as a performance tweak, the EHR may pass along data according
to the service's [[Prefetch-Template]]. This helps provide the service with all
the data it needs to efficiently compute a set of recommendations. (Note that
in the absence of `preFetchData`, an external service can always execute FHIR
REST API calls against the EHR server to obtain additional data ad-hoc.)

## Output (return) fields

The CDS Hook operation includes the following input fields:

```
{
  card:                   0..*
  {
    summary:              1..1 valueString,
    source:               1..1 valueString,
    indicator:            1..1 valueString,
    detail:               0..1 valueString,
    suggestion:           0..*
    {
      label:              0..1 valueString,
      create:             0..* resource,
      delete:             0..* valueString
    }
    link:                 0..*
    {
      label:              0..1 valueString,
      url:                0..* valueUri
    }
  },
  decision:               0..*
  {
    create:               0..* resource,
    delete:               0..* valueString
  }
}
```

(Note: the condensed representation above is shown for readability; when packed into a JSON structure for transmission, the fields will appear in a FHIR Parameters resource as `name`, `value[x]`, and `resource` fields. See [[example|Example]].)

**`card`** grouping structure representing a CDS result to be displayed to the
user. Cards can provide a combination of information (for reading), suggested
actions (to be applied if a user selects them), and links (to launch an app if
the user selects them). The EHR decides how to display cards, but we recommend
displaying suggestions using buttons, and links using underlined text.

**`card.summary`** one-sentence, <140-character summary message for display to
the user inside of this card.

**`card.source`** short human-readable description of the source of the
information displayed on this card

**`card.indicator`** hint about the urgency/importance of what this card
conveys. Allowed values, in order of increasing urgency, are: `success`,
`info`, `warning`, `danger`. The EHR can use this fields to help make UI
display decisions such as sort order or coloring.

**`card.detail`** optional detailed information to display, represented in Markdown. (Typically these details are only presented if the user clicks a button link like "more details...".)

**`card.suggestion`** grouping structure for *suggestion cards* that allow a service
to suggest (and a user to accept) a set of changes in the context of the current activity
(e.g.  changing the dose of the medication currently being prescribed, for the
`medication-prescribe` activity)

**`card.suggestion.label`** human-readable label to display for this suggestion
(e.g. the EHR might render this as the text on a button tied to this
suggestion).

**`card.suggestion.create`** new resource(s) that adopting this suggestion
should apply to the current activity (e.g. for `medication-prescribe`, this
would be the updated prescription as proposed by the suggestion).

**`card.suggestion.delete`** id(s) of any resources to remove from the current
activity (e.g. for the `order-review` activity, this would provide a way to
remove orders from the pending list). In activities like `medication-prescribe`
where only one "content" resource is ever relevant, this field may be omitted.

**`card.link`** grouping structure representing a link to an app that the user
might want to run for additional information or to help guide a decision.

**`card.link.label`** human-readable label to display for this link (e.g. the EHR
might render this as the underlined text of a clickable link).

**`card.link.url`** URL to load when a user clicks on this link. Note that this
may be a "deep link" with context embedded in path segments, query parameters,
or a hash. In general this URL should embed enough context for the app to
determine the `sessionId`, `activityId`, and `redirect` url upon downstream
launch, bbecause the EHR will simply use this url as-is, without appending any parameters
at launch time.

**`decision`** grouping structure representing a decision to be applied directly to
the user session. Note that a CDS service may only return a `decision` after
interacting with the user through an app link. Decisions are designed to convey
any choices the user made in an app session.

**`decision.create`** new resource(s) that the EHR should create within the
current activity (e.g. for `medication-prescribe`, this would be the updated
prescription that a user had authored in an app session).

**`decision.delete`** id(s) of any resources to remove from the current
activity (e.g. for the `order-review` activity, this would provide a way to
remove orders from the pending list). In activities like `medication-prescribe`
where only one "content" resource is ever relevant, this field may be omitted.