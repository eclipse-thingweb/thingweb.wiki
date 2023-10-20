## Attendees

- Ege Korkan
- Matthias Kovatsch
- Jan Romann
- Daniel Peintner

## Agenda and Minutes

- EclipseCon: Reporting on the Event
- Short Update on New Components:
  - domus-directory: Python and Triplestore-based, SPARQL support. Namedomus-directory (name still under discussion). Status
  - dart_wot: Approved at https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3767
  - Zion from VAIMEE: Under discussion internally
- Logo Discussion
  - What is our decision?
  - Opinions from the last meetings:
    - Cris: We should have logos of individual repos, i.e. logo for node-wot, playground.
    - Matthias: It would be nice to keep the overall logo of Thingweb but change it a bit for each repo. See https://eclipse.dev/californium/
    - General: We can also add the project name as a text under "logo-thingweb"
- Hosting Playground at Netlify? -> moving plugfest landing page to /plugfest kind of location?
- td-tools
  - See: https://github.com/eclipse-thingweb/node-wot/issues/1033
  - Last week's opinions
    - Cris: It would be better to have different packages. We can start by moving them and then splitting them into different packages.
    - Ege: I think also too. We have to name the packages.
    - Matthias: I would expect something like the node-wot, one repo but multiple module packages.
    - Cris: We can use `@thingweb/node-wot/core`. 
    - Matthias: It would create too much work for us and users too. We can go for `@td-tools`
    - Jan: We can regroup for 1.0 release.
- Readme alignment in general
  - Header can be "Eclipse Thingweb - component name"
  - How to align all the readmes? Will be the next meeting discussion
- Discussing test-things
  - Positive feedback on this from others in EclipseCon (not necessarily the repo, the general concept)

## Action Items

- TBD

## Decisions and Resolutions

- None

