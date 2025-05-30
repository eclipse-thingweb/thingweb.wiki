## Attendees

* Ege
* Daniel
* Cristiano

## Agenda and Minutes

- GSoC:
  - https://github.com/orgs/eclipse-thingweb/projects/2
    - Figma-like drawing board for the initial idea
    - Repository setup with basic linting etc. -> ui-components , visual-components , visualization , display , {codename} , ui-wot , ui-td 
    - Folder structure with `docs`, `src`, `design` (for the ideas/drawings etc. that is not delivered)
  - https://github.com/orgs/eclipse-thingweb/projects/3
- Website:
  - Documentation: https://hackmd.io/@egekorkan/thingweb-docs
    - JSDoc comments to generate the documentation -> Also, improves the documentation within code.
- Adopters: 
  - What we know of:
    - Ege asked SICK AG -> Asked again x2.
    - Ege asked LMOS and DT -> Not sure what is the status
    - Lorenzo started UniBo -> The process is underway.
    - Ege asked OPCF -> Asked. Under discussion internally.
    - Lorenzo asked Uni Pisa. No answer yet.
    - Cris and Ege asked Michael Freund from Fraunhofer. -> Ege needs to do some stuff
    - Cris did Vaimee -> They will do an issue
  - Add such a pointer to each readme (if you are using Thingweb Component X, please show support by getting into the adopters list). See https://eclipse.dev/ditto/ for the usage of the Eclipse API.
    - We will add a badge next to the others and link to a section below that explains the process (just a logo and link, need to be part of the org)
- node-wot: 
  - Solved the wot-scripting-api types issue (1384)
  - Testing the automated release pipeline from dart_wot
  - Counter Example: Duplicate the code in test-things and host as others.
- Important PRs or Discussions in Thingweb Components
  - https://github.com/orgs/eclipse-thingweb/projects/1/views/1

## Action Items

- Understanding the logo usage guidelines from Eclipse (see https://github.com/eclipse-thingweb/thingweb/tree/main/brand/logos). We need guidelines in general
  - TODO is listed at https://github.com/eclipse-thingweb/thingweb/issues/5
- Playground Integration: 
  - Binary usage: So that a non-JS person uses it like a Linux command-line script. Not necessarily as a package manager binary but first installing node and then using it from the binary path.
  - Default behavior of CLI: It should not validate its own examples directory.

## Decisions and Resolutions

