## Attendees

- Ege Korkan
- Daniel Peintner
- Christian Glomb
- Jan Romann
- Cristiano Aguzzi

## Agenda and Minutes

- Project Lead Election: Daniel and Matthias are still leads?
- EclipseCon: Reviewing slides
- Short Update on New repos:
  - TDD from Siemens: Python and Triplestore-based, SPARQL support.: domum-directory (still under discussion)
  - dart_wot: Approved at https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3767
  - Zion from VAIMEE: TS-based, Postgres-based, JSON Path
    - Naming: maybe "zion-directory"?
    - Still under discussion
    - Sponsoring: Check [29.09.2023](https://github.com/eclipse-thingweb/thingweb/wiki/Committer-Meeting-%E2%80%90-29.09.2023#agenda) Meeting for instructions/tips.
- Website Update: https://github.com/eclipse-thingweb/website/pull/53
- Logo Discussion
  - Logo on all repos
  - Opinions from the last meeting:
    - Cris: We should have logos of individual repos, i.e. logo for node-wot, playground.
    - Matthias: It would be nice to keep the overall logo of Thingweb but change it a bit for each repo. See https://eclipse.dev/californium/
  - We can also add the project name as a text under "logo-thingweb"

FOR THE NEXT MEETINGS:
- Readme alignment in general
  - Header can be "Eclipse Thingweb - component name"
  - How to align all the readmes? Will be the next meeting discussion
- td-tools
  - See: https://github.com/eclipse-thingweb/node-wot/issues/1033
  - Last week's opinions
    - Cris: It would be better to have different packages. We can start by moving them and then splitting them into different packages.
    - Ege: I think also too. We have to name the packages.
    - Matthias: I would expect something like the node-wot, one repo but multiple module packages.
    - Cris: We can use `@thingweb/node-wot/core`. 
    - Matthias: It would create too much work for us and users too. We can go for `@td-tools`
    - Jan: We can regroup for 1.0 release.
- Discussing test-things

## EclipseCon 2023 Talk

- Our slot is at 16:30 for 25 minutes: https://www.eclipsecon.org/2023/eclipse-iot-edge-and-digital-twins
- The event is only in person. Ege, Christian and Sebastian are going to be there on Monday evening as well.
- For the future, we can have this as a template.
- Slides: https://docs.google.com/presentation/d/16M0NJyyf4n1B4kYFioR9z4Ao9IuFU4cdLOKKC_jNmhI/edit?usp=sharing (anyone can edit today!)
- node-wot release

## Action Items

- Daniel creating an issue at Eclipse Gitlab to be dropped down from leads

## Decisions and Resolutions

- None

