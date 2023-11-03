## Attendees
- Daniel Peintner
- Cristiano Aguzzi
- Matthias Kovatsch
- Jan Romann


## Agenda and Minutes
- News
  - CG first live coding [youtube](https://www.youtube.com/watch?v=2eUOk0oE5vo&t=1942s)
- Short Update on New Components:
  - domus-directory: Python and Triplestore-based, SPARQL support. Namedomus-directory (name still under discussion). Status
  - dart_wot: Approved at https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3767
  - Zion from VAIMEE: Under discussion internally
- Hosting Playground at Netlify: In progress at https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3852
- Small Update on Analytics: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3873
  - Also relevant for thingweb.io website
- Invitation to speak at Node.js Global Summit: https://events.geekle.us/nodejs24/ Possible Topics:
  - CLI of node-wot -> Nest.js for IoT
  - Deep-dive into internals on how TDs and protocols are handled
  - A HW we have that can be interacted with to make it more interesting.
  - Decision: Backup is repurposing live coding of wot cg. Cris is working on something more complicated or more technical for Node.js devs
- Logo: current one is good. 
  - Daniel: we should have an SVG ready to do variations
  
- td-tools
  - Decision of last week: TD Tools will accept any tool that outputs or takes a TD/TM. All tools need to offer at least a basic CLI experience. First only Node.js but we will accept others later on.
  - More can be found in last weeks wiki page
- Discussing test-things
  - Positive feedback on this from others in EclipseCon (not necessarily the repo, the general concept)
  - Looking at the initial state, explaining the goal
- Readme alignment in general
  - Header can be "Eclipse Thingweb - component name"
  - How to align all the readmes? Will be the next meeting discussion
- Online things
  - How do we want to manage them? 
  - Ideas: We put everything in docker containers. Portainer (?) 
  - Next time: we should get a resolution. Also which constraints do we have? We could start small with only docker and if it blows up go for Portainer. 
  - Dependencies: Test things

## Action Items

- Cris will create some logo variations with name of the project. 

## Decisions and Resolutions

- [Structure for td-tools](https://github.com/eclipse-thingweb/td-tools/issues/3)

