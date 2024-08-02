## Attendees

* Ege
* Jan
* Daniel
* Sergio
* Cristiano
* Lorenzo

## Agenda and Minutes

- Adopters: We start with Siemens, create the category and then ask companies. 
  - NEWS: Siemens issued an authorization letter to EF. Awaiting signature from EF
  - What we know of: Siemens, University of Bologna, University of Pisa, SICK AG, Fraunhofer ISA, TU Munich, Archeion, Vaimee, CampusOS, University Emden-Leer, LMU (CALA).
  - Add such a pointer to our website and each readme (if you are using Thingweb Component X, please show support by getting into the adopters list). See https://eclipse.dev/ditto/ for the usage of the Eclipse API.
- Deploying Domus: Did a test with Christian. Failed... 
- Test Things:
  - reorg of node-wot Things: https://github.com/eclipse-thingweb/test-things/issues/3#issuecomment-2252711719
  - Small demo with additional services
- Redesign Discussion: https://docs.google.com/presentation/d/1xTqbdlIfiltY3AD4gk0YPh0vfIse_N-LPy11Odqe-Xc/edit?usp=sharing
- Big Milestones:
  - [WoT F2F Plugfest in November](https://www.w3.org/WoT/IG/wiki/Wiki_for_WoT_Week_2024_planning): Interop testing of all Thingweb components and documenting the results.
      - How go with implementing new TD features? Release organization: Should we have a beta channel or keep adding stuff until there is something not backwards compatible?
        - Go for 1.0 release for the plugfest where 1.0 (and main branch) has new features of TD. 0.8.x or maybe 0.9 versions stay with old td features. They can still get updates in their gh branch and new npm releases.
      - What to do for Thingweb?
        - A mashup scenario with multiple components. E.g. node-wot exposes a TD of a physical Thing, registers to TDD, dart_wot consumes it and does something with it. This can become a presentable showcase in the open day
        - Test plan for interop with bindings and operations. Sort of like a benchmark to be improved upon.
        - Helm chart or compose file which starts components and does a test.
        - We should discuss whether this can be a generic way to do interop tests in WoT. We can involve other open source projects (e.g. Ditto to avoid https://github.com/eclipse-ditto/ditto/issues/1959)
- node-wot: 
  - Testing the automated release pipeline from dart_wot
- Important PRs or Discussions in Thingweb Components
  - https://github.com/orgs/eclipse-thingweb/projects/1/views/1

## Action Items

- OCX Presentation Prep
- node-wot: We will try Node.js ES2021 and if it doesn't work, we can go for older versions. We will bump minor version, i.e. going to 0.9.0
  - https://github.com/eclipse-thingweb/node-wot/issues/1267
- Understanding the logo usage guidelines from Eclipse (see https://github.com/eclipse-thingweb/thingweb/tree/main/brand/logos). We need guidelines in general
  - TODO is listed at https://github.com/eclipse-thingweb/thingweb/issues/5
- Playground Integration: 
  - Binary usage: So that a non-JS person uses it like a Linux command-line script. Not necessarily as a package manager binary but first installing node and then using it from the binary path.
  - Default behavior of CLI: It should not validate its own examples directory.

## Decisions and Resolutions

- 

## Examples Discussion

- Which language are they written in?
  - JS Doc based JS for the counter example
  - TS for integration tests
- Where is their source code?
  - Move test-thing, coffee machine to test-things
  - Counter example stays in node-wot as the first code to run
- How are they tested? Compile and behaviorally work?
  - Each binding should have things like [this](https://github.com/eclipse-thingweb/node-wot/blob/master/packages/examples/src/bindings/http/example-server.ts) to have integration tests. Basically, testing core plus that binding.
  - These are not hosted anywhere. Not "marketed" to the public. Purely used by node-wot committers.
- How are they hosted?
  - Everything hosted same way via docker swarm in the Eclipse server

Order to do:

1. Move test-thing, coffee machine to test-things
2. Make sure docker-compose/swarm works -> Update all links pointing to the "services"
3. JS example counter in node-wot with beautification and explanations
3. Remove all duplicate and redundant examples from node-wot
4. Start integration tests in node-wot: move https://github.com/eclipse-thingweb/node-wot/tree/master/packages/examples/src/bindings and start end-to-end tests
5. Incorporate "some" examples' code into the documentation website by injecting their code to write twice
    1. Using node-wot in other projects as dependency
    2. Adding bindings and codecs
    3. Creating a custom servient