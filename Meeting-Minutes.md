# Karabo Dev meetings

Minutes here: https://docs.google.com/document/d/1znMJ3rxyZtVrJrRd2pjCHlTlvsW8wFDTR-1bZyParSw/edit#heading=h.m6xmc97jwzcc 

# User/Stakeholder meetings

## Sync with OSKAR, RASCIL teams
### Oct 15th
#### People
Celeste Lu, Danielle Fenech, Mark Ashdown, Fred Dulwich, Michel Plüss, Pascal Herzog, Lukas Gehrig, Rohini Joshi, Jeremy Coles

#### Agenda, Minutes
* Introductions
* Intro to Karabo and what we have done to expand on the backends, how/why we wrap it to provide a package

Using slides: https://confluence.skatelescope.org/pages/viewpage.action?pageId=280401927&preview=/280401927/284182692/Karabo.pdf 


* OSKAR, RASCIL roadmaps, plans
  - Dependency management plans ? 
  - Tell us a bit more about RASCIL retirement but core functionality retained in different repository structure, how/where and the plans for this?

Fred: Current users?
Rohini/Lukas: Some SDC use cases, and users at ETH, and EPFL mainly SRCNet at the moment

Fred: note there are existing datasets out there from existing instruments. Also, OSKAR originally built for SKA-Low, simulating dish arrays with gaussian beams wasn't the original intention :)

Mark: Development work process is distributed? Fred: Collaborative effort, yes

Celeste: RASCIL python models mostly moved out, RASCIL misuse also prevalent. RASCIL-main is what's left after moving the imaging tooling, data models, python models etc. This will be archived ~March, Gitlab for understanding the latest status wrt RASCIL

Don't touch RASCIL, also don't touch OSKAR 😁 

Semantic versioning?
Discussion ongoing, push to move to version 1 and be more intentional about versioning

Celeste: Other pipelines being looked at in DP - processing CoP
Mark: Analysis pipelines not simulation pipelines
https://confluence.skatelescope.org/display/SE/Processing+Community+of+Practice 


* What is the current usage of OSKAR/RASCIL/Casa tools in the Construction ARTs, or DP ART?
* Appetite/need for simulated data generation pipeline for SDP? Other feature work for the upcoming PI?
Communication and discussion welcome here, SDP side more useful to have smaller (than AA*) but precise simulations

* Q&A
  - MPI support for multi-node clusters?
Dask hasn't worked quite well for RASCIL. OSKAR originally had MPI but this was messy and no planned support for this going forward. 
  - Difference between the visibility data formats?
Don't touch .vis files 😁 they have a very specific function and intended use, ie dump to disk and load into OSKAR or python when you don't want to use MS interaction tools like casacore. For interoperability, use MS files. 

Note some useful links: 

* PI23 Karabo Demo: https://confluence.skatelescope.org/pages/viewpage.action?pageId=280401927 
* https://confluence.skatelescope.org/display/SE/RASCIL+feature+PI+24 
* https://confluence.skatelescope.org/display/SE/RASCIL+usage+review+PI+23
* https://confluence.skatelescope.org/display/SE/RASCIL+maintainance+plan+PI+23 