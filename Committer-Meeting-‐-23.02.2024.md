## Attendees

* Ege
* Daniel
* Jan
* Cristiano


## Agenda and Minutes
- Short Updates:
   - Next meetings: Goal is to transition to biweekly and have more technical discussions. To be evaluated over time
   - Node.js Conf: https://geekle.us/schedule/nodejs24 - Reporting
- node-wot:
  - Branch Protection: https://github.com/eclipse-thingweb/.eclipsefdn/issues/16
- Node-RED:
  - Double Checking everything
  - version
  - publication
- TD Tools: 
  - https://github.com/eclipse-thingweb/td-tools/pull/5
  - Merge and publish or wait for other packages a bit?
- Important PRs or Discussions in Thingweb Components
  - (coming from test things discussion) We should review the examples pipeline. 
  - Better Eventing for Browser (longpolling doesn't scale to multiple connections)
    - MQTT over WS
    - SSE -> We will do one SSE connection per thing where event name is affordanceType/affordanceName and then the data underneath. We will also add the id but we are not sure how it can be used on the Consumer side. The last part is up for discussion.
    - Plain WS
- Google Account issue: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3995
  - Not clear how to use the account
  - If no access -> we can ask for forwarding and to be added to each service as admin/write access.
- Logo usage, is everything clear? Title or not discussion.
  - Usage clear. We need guidelines in general
  - TODO is listed at https://github.com/eclipse-thingweb/thingweb/issues/5

## Action Items

- Archive all repos at old thingweb, create a .github repo, put a profile readme and point to new thingweb
- Understanding the logo usage guidelines from eclipse (see https://github.com/eclipse-thingweb/thingweb/tree/main/brand/logos)
- Moving relevant tools to td-tools from playground and node-wot
- Ask for a blank slate for the server from Eclipse in next year. Should work before HMI

## Decisions and Resolutions

- New repo in Eclipse Thingweb called "node-red". Node-red package name will be prefixed by `@eclipse-thingweb`. For the node-wot nodes with the latest contributions from Hideki, it is "node-red-node-wot".
- Move anything but counter example to test-things and integrate to the docker compose. node-wot should have one-shot examples of how to use it for the ones who clone the repo.