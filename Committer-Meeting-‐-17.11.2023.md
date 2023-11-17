## Attendees

- Daniel Peintner
- Ege Korkan
- Matthias Kovatsch
- Jan Romann


## Agenda and Minutes
- News
   - VAIMEE at Websummit: We will try to understand industry interest around WoT.
   - New Playground is available at playground.thingweb.io . Old URL will be kept but not going to be synced. Redirection?
- Short Update on New Components:
   - domus-directory: Python and Triplestore-based, SPARQL support. Namedomus-directory (name still under discussion). 
- Short Update on Related Components: wot-py and vo-wot
- "Related Gitlab issues" issue: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3920
- Invitation to speak at Node.js Global Summit: https://events.geekle.us/nodejs24/ Possible Topics:
  - Topic: Repurposing live coding of wot cg.
- (Postponed to next week) Logo: The current one is good.
  - Cris: shows variations
- td-tools
  - Decision of last week: https://github.com/eclipse-thingweb/td-tools/issues/3
  - Offline discussion
> Ege: npm workspaces does not makes sense if there is no real dependency between packages
> Cris: We have to list the dependencies between the tools
- Discussing test-things
  - Positive feedback on this from others in EclipseCon (not necessarily the repo, the general concept)
  - Looking at the initial state, explaining the goal
  - Reviewing Modbus Thing
  - Last time we decided to go for docker containers and later install portainer, and Ege agrees. Green light?
  - How about hosting other services (small APIs) in the same server? E.g. aid conversion and validation as a REST API.
- Readme alignment in general
  - How to align all the readmes? Will be the next meeting discussion
- (Postponed to next week) Reschedule meeting
  - Lorenzo has a permanent conflict now
  - Others find the slot ok. Monday not good for Daniel. A bit later would be better for Jan.

## Action Items

- Old playground at http://plugfest.thingweb.io/playground should get a warning that it is moved and updated. 3 month deadline to move (page will be killed). Also see: https://github.com/eclipse-thingweb/playground/issues/532
- http://plugfest.thingweb.io/ should be redirected to https://www.thingweb.io/services
  - Move static UIs to github webpage as well. http://plugfest.thingweb.io/webui/ , http://plugfest.thingweb.io/examples/smart-coffee-machine.html , http://plugfest.thingweb.io/examples/counter.html (code is at https://github.com/eclipse-thingweb/node-wot/tree/master/examples/browser)
- Ege to ask the Eclipse Team (Frederic Desbiens) whether there is a weaker recommendation to use EPL. Also, can we change our license and whether all repositories under Thingweb should be aligned or not.
- Next meetings, dedicate time to indicate the review need of important PRs and also synchronous discussion of them, like the objects PR.

## Decisions and Resolutions

- TODO