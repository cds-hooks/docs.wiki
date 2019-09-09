Ideas for CDS Hooks 1.1 enhancements:

* Override reasons
* Analytics

* [SMART Web Messaging for decisions workflow](https://github.com/smart-on-fhir/smart-web-messaging) to support use cases like Radiology Appropriateness 
* [App auto-launch](https://github.com/cds-hooks/docs/issues/179)
* Questionnaire card
* How to return additional metadata about clinical guidance. Examples include:

    1. CDS generated appropriateness score (e.g., by: "system actions" returned directly from services as in the [Argonaut CDS Hooks for PAMA](https://github.com/argonautproject/cds-hooks-for-pama/blob/master/guidance.md) guide via `extension.systemActions[]`)
    2. PDDI, PAMA: RiskAssessment
    3. PDDI: DetectedIssue
      * Asynchronous CDS Service response
      * Backend CDS Hooks service invocation. 

