## Attendees

- Ege Korkan
- Cristiano Aguzzi
- Matthias Kovatsch
- Jan Romann
- Pedram Hadjian

## Agenda

- Project Lead Election: Daniel and Matthias are still leads?
- New repos:
  - TDD from Siemens: Python and Triplestore-based, SPARQL support.: ** We need a real name.**
  - dart_wot: https://github.com/namib-project/dart_wot: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3767
    - Falko Galperin is still interested but not at the committer level for now.
  - Zion from VAIMEE: TS-based, Postgres-based, JSON Path
    - Naming: maybe "zion-directory"?
    - Sponsoring: Check [29.09.2023](https://github.com/eclipse-thingweb/thingweb/wiki/Committer-Meeting-%E2%80%90-29.09.2023#agenda) Meeting for instructions/tips.
  - td-tools
    - See: https://github.com/eclipse-thingweb/node-wot/issues/1033
    - Cris: It would be better to have different packages. We can start by moving and then split them to different packages.
    - Ege: I think also too. We have to name the packages.
    - Matthias: I would expect something like the node-wot, one repo but multiple module packages.
    - Cris: We can use `@thingweb/node-wot/core`. 
    - Matthias: It would create too much work for us and users too. We can go for `@td-tools`
    - Jan: We can regroup for 1.0 release.
- EclipseCon: We have 30 minutes now. See the talk agenda below
- Showing wot-py in its new location: https://gitlab.eclipse.org/eclipse-research-labs/nephele-project/vo-wot
- Discussing test-things: https://github.com/eclipse-thingweb/test-things/pull/1

## EclipseCon 2023 Talk

- Our slot: https://www.eclipsecon.org/2023/eclipse-iot-edge-and-digital-twins
- The event is only in-person. Ege and Sebastian are going to be there on Monday evening as well.
- For the future, we can have this as a template.
- Slides: https://docs.google.com/presentation/d/16M0NJyyf4n1B4kYFioR9z4Ao9IuFU4cdLOKKC_jNmhI/edit?usp=sharing (anyone can comment)
- Logos
  - Cris: We should have logos of individual repos, i.e. logo for node-wot, playground.
  - Matthias: It would be nice to keep the overall logo of thingweb but change it a bit for each repo. See https://eclipse.dev/californium/

### Tentative Agenda

* WoT Introduction
* Highlights:
  * node-wot getting more stable, more users. Talking about commercial users? Need to ask permission.
  * Project scope getting closer to the original goal, more repositories/solutions. Also, mention the upcoming TDD, dart_wot.
    * This was the original goal: Providing Web of Things implementations.
  * Lead elections, regular meetings, more organization
  * Linking to AAS: TD <-> AAS AID
  * Web of Things rechartering and pointers on how to join the work on the standardization side
* Other projects
  * EdiTDor: Explain what it is used for, relationship to playground
  * Ditto

### Schedule

- node-wot readme needs restructuring, see https://github.com/eclipse-thingweb/.github/wiki/Committer-Meeting-%E2%80%90-22.09.2023#eclipse-con
- Thingweb Website, simple update by 13th 


## Action Items

- Create td-tools repo
- Put Thingweb logo to all repos

