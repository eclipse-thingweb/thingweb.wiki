## Attendees

* Ege
* Cristiano
* Jan
* Daniel


## Agenda and Minutes
- Short Updates:
   - ?domus-directory: Python and Triplestore-based, SPARQL support (name still under discussion). 
   - IoT WG Update: ThreadX, Sparkplug, Other groups
   - Ege talked with Frederic regarding licenses: No need for a certain license (as long as it is pre-approved). Mixed licenses within one project are fine. Changing your license is fine if you get written confirmation from everyone who has ever contributed.
     - Many dart packages use BSD.
     - No strong opinion on changing the license of dart_wot
   - Next meetings
     - Next week public holiday in Italy. Ege to ask if Matthias and Pedram are planning to join.
     - 15.12 Ege cannot make it
     - 22.12 Daniel cannot make it
     - 29.12 and 5.01 cancelled
     - Reschedule meeting: 11 CET? 
       - 11 CET is fine for Lorenzo. 
       - Ege forgot to ask Matthias, Christian, Sebastian. 
       - It is fine for Daniel, Jan, Cris
       - Biweekly? -> Let's reevaluate when we have more technical discussions.
       - More technical discussions. 
- "Related Gitlab issues" issue: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3920
- Google Account issue: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3995
- Important PRs or Discussions in Thingweb Components
  - Object Stream: https://github.com/eclipse-thingweb/node-wot/pull/1125
  - Verified Publisher: https://github.com/eclipse-thingweb/dart_wot/issues/66
- Logo: Cris to show variations
- td-tools: https://github.com/eclipse-thingweb/td-tools/issues/3
- Discussing test-things
  - Positive feedback on this from others in EclipseCon (not necessarily the repo, the general concept)
  - Looking at the initial state, explaining the goal
  - Reviewing Modbus Thing
  - Last time we decided to go for docker containers and later install portainer, and Ege agrees. Green light?
  - How about hosting other services (small APIs) in the same server? E.g. aid conversion and validation as a REST API.
- Readme alignment in general
  - How to align all the readmes

## Action Items

- Ask to Christian about domus-directory
- Jan to check whether pub.dev accepts dual-license setup. 
- dart-wot to remove the third-party license and just acknowledge node-wot as inspiration
- Cristiano to update readmes with links. The logo files go to this repository.
- Jan: Make sure all thingweb repos have `wot` and `web-of-things` label in https://github.com/eclipse-thingweb/.eclipsefdn/blob/main/otterdog/eclipse-thingweb.jsonnet
- Checking npm organization structure to have one place to publish all thingweb components/packages.
  - https://docs.npmjs.com/about-scopes
- Ege: Create new org

## Decisions and Resolutions

- Logo: We will have a placeholder for individual components. See example below:
![MicrosoftTeams-image](https://github.com/eclipse-thingweb/thingweb/assets/20195407/3584527b-ffb8-4b53-9e85-9d3a025af6ad)
- New npm organization called `thingweb` looking like `https://www.npmjs.com/org/node-wot`. Package names will be `@thingweb/MY_TOOL`
