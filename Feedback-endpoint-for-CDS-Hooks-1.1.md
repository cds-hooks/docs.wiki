# Notice - [PR 519](https://github.com/cds-hooks/docs/pull/519) introduces this content into the spec
and supercedes this content. 
***

# Feedback endpoint

## Why?

A CDS Hooks service is able to return [three types of guidance](https://cds-hooks.org/#cds-cards) to a user: info cards, suggestion cards and app link cards. 

Once a CDS Hooks service responds to a hook by returning an info or suggestion card, the service has no further interaction with the CDS client. The acceptance or rejection of a suggestion is valuable information to enable a service to improve its behavior towards the goal of the end-user having a positive and meaningful experience with the CDS. A feedback endpoint enables suggestion tracking & analytics. 

There are four distinct, possible outcomes for an end user's single interaction with a CDS Hooks suggestion card:
1) [Suggestion accepted](https://github.com/cds-hooks/docs/wiki/Feedback-endpoint-for-CDS-Hooks-1.1#suggestion-accepted). The end user viewed and acted on the guidance. 
1) [Card ignored](https://github.com/cds-hooks/docs/wiki/Analytics-endpoint-for-CDS-Hooks-1.1#card-ignored). The end user did not interact with the card. 
1) [Card dismissed without reason](https://github.com/cds-hooks/docs/wiki/Analytics-endpoint-for-CDS-Hooks-1.1#dismissed-guidance). The end user viewed the card and dismissed it without providing a reason why. 
1) [Card dismissed with reason](https://github.com/cds-hooks/docs/wiki/Feedback-endpoint-for-CDS-Hooks-1.1#explicit-reject-with-dismissed-reasons). The end user rejected the guidance and helpfully explained why by selecting a `dismissReason`.

Note that while a single suggestion can be accepted, an entire card is ignored or dismissed. To uniquely identify a card, this proposal adds an optional (unless the service wants feedback) `card.uuid`, which mirrors the existing `hookInstance` and `suggestion.uuid`.

Typically, an end user may only accept, or dismiss a card once; however, a card once ignored could later be acted upon. CDS Hooks does not specify the UI behavior of CDS clients, including the persistence of cards. CDS clients should faithfully report each of these distinct end-user interactions as feedback. 

## Suggestion accepted

The CDS client can inform the service when one or more suggestions were accepted by POSTing a simple json object. 

Upon the user accepting a suggestion (perhaps when she clicks a displayed label (e.g., button) from a "suggestion" card), the CDS client informs the service by posting the card and suggestion `uuid`s to the CDS Service's feedback endpoint with an outcome of `accepted`.

To enable a positive clinical experience, the analytics endpoint may be called for multiple hook instances or multiple cards at the same time or even multiple times for a card or suggestion. Depending upon the UI and workflow of the CDS client, a CDS Service may receive feedback for the same card instance multiple times. 

```
POST {baseUrl}/cds-services/{serviceId}/feedback

{
   "feedback":[
      {
         "card":"`card.uuid` from CDS Hooks response",
         "outcome":"accepted",
         "acceptedSuggestions": [ { "id" : "`card.suggestion.uuid` from CDS Hooks response" } ],
         "outcomeTimestamp": "iso timestamp in UTC when action was taken on card"
      }
   ]
}
```

If either the card or the suggestion has no `uuid`, the CDS client does not send a notification.

The above HTTP post to a service endpoint for the suggestion informs the service when its suggestion(s) were  accepted, but what happens when the user doesn't take the suggestion? A card can be ignored, dismissed or overridden. 

## Card ignored

If the end-user doesn't interact with the CDS Service's card at all, the card is *ignored*. Why would this happen? Perhaps the priority indicator of the card deprioritized it, or the user simply ignored the guidance. In this case, the CDS Client does not inform the CDS Service of the rejected guidance. Even with a `card.uuid`, a `suggestion.uuid' and an available feedback service, the service is not informed. 

## Dismissed guidance

A CDS client may enable the end user to dismiss guidance without providing an explicit reason for doing so. The CDS client can inform the service when a suggestion was dismissed by specifying an outcome of `dismissed` without providing an `dismissReason`.

```
POST {baseUrl}/cds-services/{serviceId}/feedback

{
   "feedback":[
      {
         "card":"f6b95768-b1c8-40dc-8385-bf3504b82ffb", // uuid from `card.uuid`
         "outcome":"dismissed",
         "outcomeTimestamp": "iso timestamp in UTC when action was taken on card"
      }
   ]
}

```

## Explicit reject with dismiss reasons

A CDS service may recommend a list of reasons, to be presented to the end user, to explain why she rejected the service's guidance. Each card may be accompanied by a service-provided array of dismiss labels and identifiers, like so:

```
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

The CDS client can inform the service when a suggestion was rejected by POSTing an outcome of `dismissed` along with a `dismissReason` to the service's feedback endpoint. The CDS Client may enable the clinician to supplement the `dismissReason` with a free text comment, supplied to the CDS Service in `dismissReason.userComment`. 

```
POST {baseUrl}/cds-services/{serviceId}/feedback

{
   "feedback":[
      {
         "card":"9368d37b-283f-44a0-93ea-547cebab93ed",
         "outcome":"dismissed",
         "dismissReason": { "key" : "reason-id-provided-by-service", "userComment" : "clinician entered comment>" }
         "outcomeTimestamp": "iso timestamp in UTC when action was taken on card"
      }
   ]
}

```

# Feedback message structure

```
POST {baseUrl}/cds-services/{serviceId}/feedback

{
  "feedback": [
    {
      "card": "card uuid",
      "outcome": "accepted | dismissed",
      "dismissReason": {
        "key": "reason identifier provided by service in CDS Hooks response",
        "userComment": "optional free text field enabled by CDS Client"
      },
      "outcomeTimestamp": "iso timestamp in UTC when action was taken on card",
      "acceptedSuggestions": [  /**MAY contain multiple uuids, based on value of `card.selectionBehavior`**/
        { "id": "suggestion uuid 1" }
      ]
    },
    {
      "card": "f6b95768-b1c8-40dc-8385-bf3504b82ffb",
      "outcome": "dismissed",
      "outcomeTimestamp": "iso timestamp in UTC when action was taken on card"
    },
    {
      "card": "9368d37b-283f-44a0-93ea-547cebab93ed",
      "outcome": "dismissed",
      "dismissReason": {
        "key": "reason-id-provided-by-service",
        "userComment": "<clinician-entered comment>"
      },
      "outcomeTimestamp": "iso timestamp in UTC when action was taken on card"
    },
    {
      "card": "b2cdcf50-62c8-4be3-b574-6cc97c0a5617",
      "outcome": "accepted",
      "acceptedSuggestions": [
        { "id": "c6a9fc61-5621-413f-8879-8679a830bddb" }
      ],
      "outcomeTimestamp": "iso timestamp in UTC when action was taken on card"
    }
  ]
}
```

# Outstanding
1. Should this HTTP Post identify the user who took the action, or is the assumption that it was the same user who triggered the hook acceptable?

A: We should assume that the user who triggered the card (and therefore received the guidance) is the user who took action on the card. This is by far the 80%+ use-case. If/when we tackle asynchronous cards, we can always add a userId to the feedback message. 
1. Should the CDS client attempt to share urls to any FHIR resources created as part of the suggestion being accepted? That would significantly increase the effort to implement, would enable much deeper analysis capabilities by the service, but would be less valuable than widespread implementation of the simple *suggestion accepted notification*. 

A: Potentially really neat functionality, but adds significant scope. Not for now. 
1. How should dismissReason's interact with a potential ability for the user to specify their own reason?
A: Turned `dismissReason` into object, added `dismissReason.userComment`. 

1. Can a CDS Client extend the `dismisses` list?
