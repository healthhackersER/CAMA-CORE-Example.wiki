Let's discuss the data model here. I hope this is under version control :)

# Questions to answer

1. What are the important aspects of the approaches
1. What works well?
1. What is a challenge and critical for the implementation?
1. Is there a potential to connect/integrate? If Yes - How do we benefit from it?

# Approaches

## Andaman 7

http://developers.andaman7.com/a7-protocol.html

## Global Alliance for Genomics and Health

https://www.ga4gh.org/#/api/v0.5.1

## Apple Health

https://1up.health/dev/doc/apple-health-cloud-rest-api

## Nordic Institute

https://github.com/nordic-institute/X-Road

## SMART

https://smarthealthit.org/an-app-platform-for-healthcare/about/

## FHIR

http://wiki.hl7.de/index.php?title=FHIR

> **From @GundlackFelixDEV**: 
>     We should just start. If we have an control layer (API) then we can add a HL7 functionality and adaption later. To do it right now might be too much to handle and slows us down from bringing functionality to the user in form of modules.
> The HL7 will be relevant for the exchange of data within clinical systems. Patient --> Data --> Clinic --> Data --> Patient. This is an interface challenge.