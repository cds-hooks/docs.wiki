# Suggestion tracking analytics

## Why?

A CDS Hooks service is able to return [three types of guidance](https://cds-hooks.org/#cds-cards) to a user: info cards, suggestion cards and app link cards. 

Once a CDS Hooks service responds to a hook by returning an info or suggestion card, the service has no further interaction with the CDS client. The acceptance or rejection of a suggestion is valuable information to enable a service to improve its behavior towards the goal of the end-user having a positive and meaningful experience with the CDS.

There are four distinct, possible outcomes for the end user interacting with a CDS Hooks suggestion card:
1) [Suggested accepted](https://github.com/cds-hooks/docs/wiki/Analytics-endpoint-for-CDS-Hooks-1.1#suggestion-accepted). The end user viewed and acted on the guidance. 
1) [Suggestion dismissed without reason](https://github.com/cds-hooks/docs/wiki/Analytics-endpoint-for-CDS-Hooks-1.1#dismissed-guidance). The end user viewed the card and dismissed it without providing a reason why. 
1) [Suggestion rejected with reason](https://github.com/cds-hooks/docs/wiki/Analytics-endpoint-for-CDS-Hooks-1.1#explicit-reject-with-override-reasons). The end user rejected the guidance and helpfully explained why by selecting an override reason (TODO).
1) [Card ignored](https://github.com/cds-hooks/docs/wiki/Analytics-endpoint-for-CDS-Hooks-1.1#card-ignored). The end user did not interact with the card. 

## Suggestion accepted

The CDS client can inform the service when a suggestion was accepted through a simple HTTP Post. 

Upon the user accepting a suggestion (perhaps when she clicks a displayed label (e.g., button) from a "suggestion" card), the CDS client uses the suggestion `uuid` to notify the CDS Service's analytics endpoint via a `POST` with an empty body:

    `POST {baseUrl}/cds-services/{serviceId}/analytics/{uuid}`

If a suggestion has no `uuid`, the EHR does not send a notification.

## Suggestion rejected

The above simple HTTP post to a service endpoint for the `suggestion.uuid` informs the service when it's guidance was accepted, but what if the guidance was ignored or even explicitly rejected by the end user?

### Dismissed guidance

A CDS client may enable the end user to dismiss guidance without providing an explicit reason for doing so. If possible, the CDS client can inform the service when a suggestion was dismissed by POSTing the `dismissedWithoutReason` to the suggestion's analytics endpoint - 

```
POST {baseUrl}/cds-services/{serviceId}/analytics/{uuid}

{
	"dismissedWithoutReason": "true"
}

```

### Explicit reject with override reasons

A CDS service may recommend a list of reasons, to be presented to the end user, to explain why she rejected the service's guidance. Each suggestion may be accompanied by a service-provided array of override labels and identifiers, like so:

```
{
	"suggestions": [{
		"label": "Update med.",
		"overrides": {
			"reason-id-provided-by-service": "Patient refused",
			"cntrndctd": "Contraindicated"
		},
		"actions": [{}]
	}]
}
```

TODO

The CDS client can inform the service when a suggestion was rejected by POSTing a small json object to the suggestion's analytics endpoint - 

```
POST {baseUrl}/cds-services/{serviceId}/analytics/{uuid}

{
	"overridden": "reason-id-provided-by-service"
}

```

If a suggestion has no `uuid`, the EHR does not send a notification.

### Card ignored

The last form of rejected guidance is that the end-user did not interact with the CDS Service's card at all. Perhaps the priority indicator of the card deprioritized the card, or the user simply ignored the guidance. In this case, the CDS Client does not inform the CDS Service of the rejected guidance. 

# Outstanding
1. Should this HTTP Post identify the user who took the action, or is the assumption that it was the same user who triggered the hook acceptable?
1. Should the CDS client attempt to share urls to any FHIR resources created as part of the suggestion being accepted? That would significantly increase the effort to implement, would enable much deeper analysis capabilities by the service, but would be less valuable than widespread implementation of the simple *suggestion accepted notification*. 
1. The suggestion analytics must also report the override reason provided by the service and selected by the user. Override reasons are not yet drafted in the spec. Coming soon. 
