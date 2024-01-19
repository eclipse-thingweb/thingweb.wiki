## Attendees

* Ege
* Cristiano
* Jan
* Daniel
* Lorenzo


## Agenda and Minutes
- Short Updates:
   - domus-directory: Python and Triplestore-based, SPARQL support (name still under discussion).
     - Christian will start internal clearing in January.
   - Next meetings: Goal is to transition to biweekly and have more technical discussions. To be evaluated over time
- Google Account issue: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3995
  - Not clear how to use the account
  - If no access -> we can ask for forwarding and to be added to each service as admin/write access.
- Logo usage, is everything clear? Title or not discussion.
  - Usage clear. We need guidelines in general
  - TODO is listed at https://github.com/eclipse-thingweb/thingweb/issues/5
- Important PRs or Discussions in Thingweb Components
  - Discoverer Consumer Architecture in node-wot
  - (coming from test things discussion) We should review the examples pipeline. 

## Documentation

- Orgs in pub.dev, npm, nuget, pypi
  - cargo: when someone publishes a package, they can add `github:org:team` (e.g. `github:rust-lang:owners`) to that crate. No need to hunt thingweb, just agreeing on the naming scheme at that point would be needed.
  - pypi: request sent.
  - nuget: https://www.nuget.org/profiles/thingweb
- test-things
  - Traefik proxy
    - Can work with Modbus with TLS (Vaimee explored it)
  - Portainer can also use multiple compose files (more logical grouping)
  - node-wot Things: counter etc. should stay there since they are used for starters
    - One option:Push node-wot examples docker images to dockerhub with each release. This means maintaining Dockerfiles in node-wot. It makes it easier for newcomers to test.

## Action Items

- Understanding the logo usage guidelines from eclipse (see https://github.com/eclipse-thingweb/thingweb/tree/main/brand/logos)
- Moving relevant tools to td-tools from playground and node-wot
- Ege to test traefik proxy
- Ask for a blank slate for the server from Eclipse in next year. Should work before HMI
- Create a small page in wiki for the "documentation" section in this page

## Decisions and Resolutions

- Move anything but counter example to test-things and integrate to the docker compose. node-wot should have one-shot examples of how to use it for the ones who clone the repo.