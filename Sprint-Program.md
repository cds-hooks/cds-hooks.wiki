## CDS Hooks Sprint Program

### Objectives

 * Promote creation of clinical-grade service integrations (EHRs + CDS Services)
 * Gain implementation experience with real-world systems
 * Refine the spec, balancing ease of use, flexibility, and stability
 * Drive toward pilot deployments with the ability to measure results

### Technical Objectives

1. Decide [expectations for `preFetch` behavior](https://github.com/cds-hooks/cds-hooks-wiki/issues/9)
    --> possibly define an open-source gateway to smooth over the difference

2. Determine an [approach to publishing metadata](https://github.com/cds-hooks/cds-hooks-wiki/issues/10) ("JSON snippets")

3. ~~Evaluate approaches to conveying inputs/outputs in ["simple" (i.e. normal) JSON](https://github.com/cds-hooks/cds-hooks-wiki/issues/11)~~

4. Determine an [approach to security (authentication/authorization)](https://github.com/cds-hooks/cds-hooks-wiki/issues/12)

 * CDS Service needs to authenticate the EHR --> OAuth interaction
 * EHR needs to authenticate the service --> simple bearer tokens



### Ways to help

##### Help build out core infrastructure
 1. [Write a service exposing Card fixtures for testing](https://github.com/cds-hooks/cds-hooks-wiki/issues/1)
 2. [Write a tutorial](https://github.com/cds-hooks/cds-hooks-wiki/issues/2)
 3. [Write a preFetch Proxy](https://github.com/cds-hooks/cds-hooks-wiki/issues/3)
 4. Write a set of test hook *calls*

##### Build your own components:
 1. CDS services
 2. EHR support

### Pilot Opportunities

 * BCH/Cerner building support for prescription hooks
 * Others?

## Create a CDS Hook

1. Listen at {{base}}/$cds-hook
2. Expose metadata at {{base}}/$cds-hook-metadata
3. Load into test harness and try it