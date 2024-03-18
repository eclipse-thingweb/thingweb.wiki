## Attendees

* Ege
* Jan
* Lorenzo
* Daniel

## Agenda and Minutes

- Short Updates:
   - TDD from Siemens is past the publication process in Siemens.
- Node-RED:
  - New PR. 
- TD Tools: 
  - https://github.com/eclipse-thingweb/td-tools/issues/6
  - AID Tooling Move: https://github.com/eclipse-thingweb/td-tools/pull/7
- Old Thingweb is archived: see https://github.com/thingweb
- Google Analytics: 
  - https://github.com/eclipse-thingweb/website/pull/73
  - Created property and shared with committers with view access and gave Cristiano admin access
  - Probably going to be tested today.
- Examples: See discussion
- Important PRs or Discussions in Thingweb Components
  - [node-wot](https://github.com/eclipse-thingweb/node-wot/labels/Discuss%20in%20Committer%20Meeting)
  - (coming from test things discussion) We should review the examples pipeline. 
  - Better Eventing for Browser (longpolling doesn't scale to multiple connections)
    - MQTT over WS
    - SSE -> We will do one SSE connection per thing where event name is affordanceType/affordanceName and then the data underneath. We will also add the id but we are not sure how it can be used on the Consumer side. The last part is up for discussion.
    - Plain WS
- Playground Integration: 
  - Binary usage: So that a non-JS person uses it like a Linux command-line script. Not necessarily as a package manager binary but first installing node and then using it from the binary path.
  - Default behavior of CLI: It should not validate its own examples directory.
- Directory Move:
  - With changes in VAIMEE, we can fork the Zion but we will decide later on.
- Google Account issue: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3995
  - Not clear how to use the account

## Action Items

- Move anything but counter example to test-things and integrate to the docker compose. node-wot should have one-shot examples of how to use it for the ones who clone the repo.
- Understanding the logo usage guidelines from eclipse (see https://github.com/eclipse-thingweb/thingweb/tree/main/brand/logos). We need guidelines in general
  - TODO is listed at https://github.com/eclipse-thingweb/thingweb/issues/5
- Moving relevant tools to td-tools from playground and node-wot
- Ask for a blank slate for the server from Eclipse before HMI.

## Decisions and Resolutions

- 

## Examples Discussion

1. Quickly spinning up node-wot things -> JS -> Counter. 
  1. We lose compile time bug detection but vs code will show a visual error (implies that it should be doable in tsconfig somehow) -> This can be fixed by end-to-end testing
2. Using node-wot in another project -> JS and TS -> This is basically documentation
3. Advanced Usage of node-wot -> Also documentation
  1. Adding bindings and codecs
  2. Creating a custom servient

Note: Hosting Things for helping with understanding of WoT -> Source code is irrelevant in that case

Some other points:
- JS examples need beautification
- JS code can be copy-pasted to TS code so it makes sense to provide examples in JS.