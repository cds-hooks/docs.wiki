# Dismiss reasons

## Why?
A provider's clinical judgement trumps even the most carefully crafted clinical guidance. Sometimes, it makes sense for a clinician to not take the action(s) suggested by a CDS Hooks card. A clinician may _dismiss_ a CDS Hooks card by providing a reason upon overriding the card. 

## CDS service returns `dismisses`
A CDS service may recommend a list of reasons, to be presented to the end user, to explain why she dismissed the service's guidance. Each card MAY be accompanied by the service-provided array of labels and identifiers. A CDS client MAY support displaying the service-provided dismisses. 

If the CDS client supports `dismisses`, the `label` attribute is shown directly to the user. The `key` attribute uniquely identifies the acknowledgement reason within the card. To enable analysis of a card's usage, the same `key` accompanies the same `label` across CDS Hooks requests for the same CDS client. A CDS client MAY augment the dismiss reasons presented to the user with its own reasons. 

A **Card** now has an additional attribute of `ackReasons`.

Field | Optionality | Type | Description
----- | ----- | ----- | --------
`dismisses` | OPTIONAL | *array* | An array of dismiss reasons The CDS service MAY return a list of reasons to the CDS client. The CDS client MAY present these reasons to the clinician when they dismiss a card.

A dismiss is described by the following attributes.

Field | Optionality | Type | Description
----- | ----- | ----- | --------
`key` | REQUIRED | *string* | An opaque, unique identifier for this dismiss reason. `key` MUST be unique for the card.
`label` | REQUIRED | *string* | A short, human-readable label to display for this override (e.g. the CDS Client might render this as the text on a button).


```json
{
   "cards":[
      {
         "summary":"Update med.",
         "indicator":"warning",
         "selectionBehavior":"at-most-one",
         "suggestions":[

         ],
         "dismisses":[
            {
               "key":"reason-id-provided-by-service",
               "label":"Patient refused"
            },
            {
               "key":"cntrndctd",
               "label":"Contraindicated"
            }
         ]
      }
   ]
}
```

