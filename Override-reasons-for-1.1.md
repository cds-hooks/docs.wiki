# Override reasons

## Why?
A provider's clinical judgement trumps even the most carefully crafted clinical guidance. Sometimes, it makes sense for a clinician to not take the action(s) suggested by a CDS Hooks card. A clinician may _override_ a CDS Hooks card by providing a reason upon dismissing the card. 

## CDS service returns `overrideReasons`
A CDS service may recommend a list of reasons, to be presented to the end user, to explain why she overrode the service's guidance. Each card MAY be accompanied by the service-provided array of labels and identifiers. A CDS client MAY support displaying the service-provided overrideReasons. 

If the CDS client supports `overrideReasons`, the `display` attribute is shown directly to the user. The `code` and `system` attributes uniquely identifies the acknowledgement reason within the card. To enable analysis of a card's usage, the same `code` and `system` values accompany the same `display` across CDS Hooks requests for the same CDS client. A CDS client MAY augment the override reasons presented to the user with its own reasons. 

A **Card** now has an additional attribute of `dismisses`.

Field | Optionality | Type | Description
----- | ----- | ----- | --------
`overrideReasons` | OPTIONAL | *array* | An array of override reasons. The CDS service MAY return a list of reasons to the CDS client. The CDS client MAY present these reasons to the clinician when they dismiss a card.

An overrideReasons is described by the following attributes.

Field | Optionality | Type | Description
----- | ----- | ----- | --------
`code` | REQUIRED | *string* | An opaque, unique identifier for this dismiss reason. `key` MUST be unique for the card.
`display` | REQUIRED | *string* | A short, human-readable label to display for this override (e.g. the CDS Client might render this as the text on a button).
`system` | |

```json
{
   "cards":[
      {
         "summary":"Update med.",
         "indicator":"warning",
         "selectionBehavior":"at-most-one",
         "suggestions":[

         ],
         "overrideReasons":[
            {
               "code":"reason-id-provided-by-service",
               "system":"",
               "display":"Patient refused"
            },
            {
               "cpde":"cntrndctd",
               "system":"",
               "display":"Contraindicated"
            }
         ]
      }
   ]
}
```

