This page provide a status guide to those looking to implement CDS Hooks functionality. If you have knowledge of a system's support for CDS Hooks, please edit this page!
--> all localized version will be ??
## CDS Service CDS Hooks Support

| System      | Required Hooks|Required prefetch template|In Prod?|Includes SMART app?|Suggestion resource types| Comment |
| ------      |----|----|----|----|----|------|
| Example     |order-sign or order-select | Practitioner{{userId}} |Yes|Yes|ServiceRequest||
| InterSystems ||  | | | |We have implemented a general CDS Hooks Service Provider platform in line with the "current" specification. It supports all the standard hooks, "info" cards, and "create" actions on any resource type. We also have a tool to author services. For more information feel free to reach out to frank.pandolfe@intersystems.com|
| etc... | |  | | | ||


## CDS Client CDS Hooks Support

| System      | Supported hooks? | info cards? | app launch? | suggestion types? | Comment |
| ------      | --------------- |----|----|----|------ |
| Example     | patient-view, order-select, order-sign, appointment book, encounter-start | x | x  | MedicationRequest.create, ServiceRequest.Update | 1.0 support in v21.7.0. STU support in sandbox. |
| Altera - TouchWorks | patient-view, order-sign |  |  |  |    |
| Athena      | [API documentation](https://docs.athenahealth.com/api/guides/cds-hooks-solution)          |    |    |    |    |
| Cerner      | patient-view ([limited release](https://wiki.cerner.com/display/OpenDevRN/Clinical+Decision+Support+Hooks+2021_07_15)) | X | ? |    | See link.   |
| CorroHealth (T-System) - EV  |  patient-view, order-sign |  x  |  x  |    | STU3 & R4; CDS Hooks for PAMA support   |
| Epic        | patient-view, order-select, order-sign, medication-refill |x|x|Condition.create, MedicationRequest.create, MedicationRequest.delete, ProcedureRequest.create (STU3), ProcedureRequest.delete (STU3), ServiceRequest.create, ServiceRequest.delete |patient-view in August 2018 <br> order-sign in Feb 2021 <br> order-select in May 2021 <br> More info:<br> - publically available @ [open.epic](https://open.epic.com/Interface/FHIR#CDSHooks), <br> - in [fhir.epic.com](https://fhir.epic.com/Documentation?docId=cds-hooks) |
| Meditech    | order-sgin, appointment-book |  x  |  x  | document-sign   | Part of our CRD implementation |
| etc...      |           |    |    |    |    |


## CDS Client Implementations

Have you implemented CDS Hooks? Are you particularly proud of your work? Did you learn some lessons that could benefit others? Share it with the community by proposing updates to the [Best Practices](https://cds-hooks.org/best-practices/) page!


