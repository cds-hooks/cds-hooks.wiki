## CDS Hooks Sprint Program

### Objectives

 * Promote creation of clinical-grade service integrations (EHRs + CDS Services)
 * Gain implementation experience with real-world systems
 * Refine the spec, balancing ease of use, flexibility, and stability
 * Drive toward pilot deployments with the ability to measure results

### Technical Objectives

1. Decide expectations for pre-fetch  
    --> possibly define an open-source gateway to smooth over the difference

2. Determine an approach to publishing metadata (JSON Snippets)

3. Determine an approach to auth

 * CSD Service needs to authenticate the EHR --> OAuth interaction
 * EHR needs to authenticate the service --> simple bearer tokens

4. Identify high-value activities

 * patient-discharge
 * patient-eligibility
 * ...


### Ways to help

 [ ] TODO create GH issues documenting each of these :-)

 1. [Write a set of test Cards](https://github.com/cds-hooks/cds-hooks-wiki/issues/1)
 2. [Write a tutorial](https://github.com/cds-hooks/cds-hooks-wiki/issues/2)
 3. [Write a preFetch Proxy](https://github.com/cds-hooks/cds-hooks-wiki/issues/3)
 4. Write a set of test hook *calls*
 5. Build your own services
 6. Build your own EHR integration

### Pilot Opportunities

 * BCH/Cerner building support for prescription hooks
 * Others?

## Create a CDS Hook

1. Listen at {{base}}/$cds-hook
2. Expose metadata at {{base}}/$cds-hook-metadata
3. Load into test harness and try it