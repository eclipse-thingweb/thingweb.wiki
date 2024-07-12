## Attendees

* Ege
* Daniel
* Cris
* Jan
* Lorenzo

## Agenda and Minutes

- OCX Presentation is accepted!
- Adopters: We start with Siemens, create the category and then ask companies. What we know of: University of Bologna, University of Pisa, SICK AG, Fraunhofer ISA, TU Munich.
  - Add such a pointer to our website and each readme (if you are using Thingweb Component X, please show support by getting into the adopters list). See https://eclipse.dev/ditto/ for the usage of the Eclipse API.
- Big Milestones:
  - [WoT F2F Plugfest in November](https://www.w3.org/WoT/IG/wiki/Wiki_for_WoT_Week_2024_planning): Interop testing of all Thingweb components and documenting the results.
      - How go with implementing new TD features? Release organization: Should we have a beta channel or keep adding stuff until there is something not backwards compatible?
        - Go for 1.0 release for the plugfest where 1.0 (and main branch) has new features of TD. 0.8.x or maybe 0.9 versions stay with old td features. They can still get updates in their gh branch and new npm releases.
      - What to do for Thingweb?
        - A mashup scenario with multiple components. E.g. node-wot exposes a TD of a physical Thing, registers to TDD, dart_wot consumes it and does something with it. This can become a presentable showcase in the open day
        - Test plan for interop with bindings and operations. Sort of like a benchmark to be improved upon.
        - Helm chart or compose file which starts components and does a test.
        - We should discuss whether this can be a generic way to do interop tests in WoT. We can involve other open source projects (e.g. Ditto to avoid https://github.com/eclipse-ditto/ditto/issues/1959)
- TD Tools: 
  - Detect Protocols: https://github.com/eclipse-thingweb/td-tools/pull/32
  - https://github.com/eclipse-thingweb/td-tools/issues/31
- node-wot: 
  - Testing the automated release pipeline from dart_wot
  - mqtt uri variables -> Lorenzo will do the changes in a forked branch. Once the MQTT uri design is resolved, we can have it in the master.
- Important PRs or Discussions in Thingweb Components
  - https://github.com/orgs/eclipse-thingweb/projects/1/views/1

## Action Items

- Trying to remove https://github.com/eclipse-thingweb/node-wot/blob/master/packages/td-tools/src/thing-description.ts and https://github.com/eclipse-thingweb/node-wot/blob/master/packages/td-tools/src/resolver-interface.ts
- node-wot: We will try Node.js ES2021 and if it doesn't work, we can go for older versions. We will bump minor version, i.e. going to 0.9.0
  - https://github.com/eclipse-thingweb/node-wot/issues/1267
- Move anything but counter example to test-things and integrate to the docker compose. node-wot should have one-shot examples of how to use it for the ones who clone the repo.
- Understanding the logo usage guidelines from Eclipse (see https://github.com/eclipse-thingweb/thingweb/tree/main/brand/logos). We need guidelines in general
  - TODO is listed at https://github.com/eclipse-thingweb/thingweb/issues/5
- Playground Integration: 
  - Binary usage: So that a non-JS person uses it like a Linux command-line script. Not necessarily as a package manager binary but first installing node and then using it from the binary path.
  - Default behavior of CLI: It should not validate its own examples directory.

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