# Overview

The following CDS services are available for public testing and exploration.

# CDS Services

### CDS Service Examples

Base URL: http://hooks.fhir.me:8082

| Hook | Id | Description |
| :--- | :- | :---------- |
| `patient-view` | `patient-hello-world` | Simply echoes "Hello " + the patient's name ([source code here](https://github.com/cds-hooks/cds-hooks-rx-app/blob/v-swagger/mock-cds-backend/patient.js)) |
| `medication-prescribe` | `cms-price-check` | Provides pricing information about a prescription in-progress ([source code here](https://github.com/cds-hooks/cds-hooks-rx-app/blob/v-swagger/mock-cds-backend/prices.js)). |

### RxCheck by RxREVU

Base URL: https://staging.rxcheck.com

| Hook | Id | Description |
| :--- | :- | :---------- |
| `patient-view` | `pds/patient` | Returns a warning card ([sample curl](https://gist.github.com/vadi2/5baf92f921c44ac67f6cac5db31faf39)) |

### MCG Care

Base URL: http://35.164.120.63:9000

| Hook | Id | Description |
| :--- | :- | :---------- |
| `patient-view` | `mcg-remedy-access` | Returns a SMART app link ([sample curl](https://gist.github.com/vadi2/26804a366f588f0b902341102fac8fb7)) |

### ClinicalKey

Base URL: https://apps.clinicalkey.com

| Hook | Id | Description |
| :--- | :- | :---------- |
| `patient-view` | `zika-hook` | Returns a SMART app link ([sample curl](https://gist.github.com/vadi2/434e44aa75ec0062407a46936b684911)) |

### Oridashi

Base URL: http://oridashiquickhooks.azurewebsites.net/cds

| Hook | Id | Description |
| :--- | :- | :---------- |
| `patient-view` | `redbook-7` | Returns a SMART app link ([sample curl](https://gist.github.com/vadi2/27caf936d9b8ee44e06c292991f51678)) |

### HSPC Bilirubin CDS Service

Base URL: https://bilirubin-cdshooks.hspconsortium.org

| Hook | Id | Description |
| :--- | :- | :---------- |
| `patient-view` | `bilirubin-cds-hook` | Returns a SMART app link for the HSPC Bilirubin Risk Chart app.|


### BP Centiles

Base URL: http://cds2.interopion.com

| Hook | Id | Description |
| :--- | :- | :---------- |
| `patient-view` | `hypertension` | Returns a SMART app link for the BP Centiles app.|