# Arkivum SIP2AIP Factory

The SIP2AIP Factory will implement AIP generation and retrieval through the Arkivum EDEN Wrapper, based on the EDEN SIP2AIP specification.

A Submission Information Package (SIP) contains the material submitted for ingest. An Archival Information Package (AIP) is the package intended for archival preservation.

!!! note "Under development"
    The standalone Arkivum SIP2AIP service is not yet available. The planned service location is `<wrapper-base-url>/sip2aip`. This is a future service route, not a currently callable conversion API.

## Planned functionality

- Generate an AIP from submitted material in accordance with the applicable EDEN SIP2AIP requirements.
- Allow users to retrieve the generated AIP through the Arkivum EDEN Wrapper.

The accepted SIP structure, AIP packaging profile, generation workflow and retrieval mechanism will be documented once the implementation and its requirements are established.

- [Service access and availability](reference/service-access.md)
- [Specification](specification.md)
