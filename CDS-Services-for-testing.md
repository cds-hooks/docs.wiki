# Overview

The following CDS services are available for public testing and exploration.

# CDS Services

### CDS Hooks Examples

Base URL: http://hooks.fhir.me:8082

| Hook | Id | Description |
| :--- | :- | :---------- |
| `patient-view` | `patient-hello-world` | Simply echoes "Hello " + the patient's name ([source code here](https://github.com/cds-hooks/cds-hooks-rx-app/blob/v-swagger/mock-cds-backend/patient.js)) |
| `medication-prescribe` | `cms-price-check` | Provides pricing information about a prescription in-progress ([source code here](https://github.com/cds-hooks/cds-hooks-rx-app/blob/v-swagger/mock-cds-backend/prices.js)). |
