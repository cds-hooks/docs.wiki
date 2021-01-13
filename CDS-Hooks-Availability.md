This page provide a status guide to those looking to implement CDS Hooks functionality. If you have knowledge of a system's support for CDS Hooks, please edit this page!

## CDS Service CDS Hooks Support

| System      | Required Hooks|Required prefetch template|In Prod?|Includes SMART app?|Suggestion resource types| Comment |
| ------      |----|----|----|----|----|----|
| Example     |order-sign or order-select | Practitioner{{userId}} |Yes|Yes|ServiceRequest||
| etc... | |  | | | ||


## CDS Client CDS Hooks Support


| System      | Discovery |patient-view|order-select|order-sign|appointment-book|encounter-start|encounter-discharge| Comment |
| ------      | --------- |----|----|----|----|----|----|----|
| Example     |    1.0    |1.0 | -- |STU |    |    |    | 1.0 support in v21.7.0. STU support in sandbox. |
| Allscripts - TW  |    1.0    |1.0 |    |    |    |    |    | |
| Athena      |           |    |    |    |    |    |    | |
| Cerner      |           |    |    |    |    |    |    | |
| Epic        |           |    |    |    |    |    |    | |
| Meditech    |           |    |    |    |    |    |    | |
| etc...      |           |    |    |    |    |    |    | |
