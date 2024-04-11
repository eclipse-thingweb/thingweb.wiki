## Attendees

* Ege
* Daniel
* Jan
* Cristiano
* Lorenzo

## Agenda and Minutes

- Short Updates:
   - TDD component is available: https://github.com/eclipse-thingweb/domus-tdd-api
       - Some cleanup work, release prep, and hosting at Thingweb server. TDs will be deleted periodically to make sure it is used only for testing purposes (disclaimer needed).
   - EclipseCon is rebranded but the website available: https://www.opencode-x.org/event/778b82cc-6834-48a4-a58e-f883c5a7b8c9/summary
- Big Milestones:
  - (Ege) WoT F2F Plugfest in June: Interop testing of all Thingweb components and documenting the results. 
      - A mashup scenario with multiple components. E.g. node-wot exposes a TD of a physical Thing, registers to TDD, dart_wot consumes it and does something with it. This can become a presentable showcase in the open day
      - Test plan for interop with bindings and operations. Sort of like a benchmark to be improved upon
  - Open Code Experience (EclipseCon): Any ideas? Future plans and roadmap. Results of F2F. Showing usage of Thingweb: SICK AG, MagentaZuhause with Matter and node-wot as consumer. 
- Should we update to ES7 target? 
- Discussion labels in all components and automation of it. Ege to show [GitHub project idea](https://github.com/orgs/eclipse-thingweb/projects/1) but not satisfied yet :/
- Cannot create labels at https://github.com/eclipse-thingweb/.eclipsefdn/labels -> Same for others, probably less rights
- TD Tools: 
  - https://github.com/eclipse-thingweb/td-tools/issues/6
  - AID Tooling Move: https://github.com/eclipse-thingweb/td-tools/pull/7
- Google Analytics: 
  - https://github.com/eclipse-thingweb/website/pull/73
  - Created property and shared with committers with view access and gave Cristiano admin access
  - Started reading through but first "solutions" are to use a product. Looking into with Sergio as well.
- Examples: See discussion
- Important PRs or Discussions in Thingweb Components
  - https://github.com/orgs/eclipse-thingweb/projects/1/views/1
- Google Account issue: Clarified but awaiting google analytics

## Action Items

- Move anything but counter example to test-things and integrate to the docker compose. node-wot should have one-shot examples of how to use it for the ones who clone the repo.
- Understanding the logo usage guidelines from eclipse (see https://github.com/eclipse-thingweb/thingweb/tree/main/brand/logos). We need guidelines in general
  - TODO is listed at https://github.com/eclipse-thingweb/thingweb/issues/5
- Moving relevant tools to td-tools from playground and node-wot
- Ask for a blank slate for the server from Eclipse before HMI.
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