# Meeting Minutes 2026
### Link to the Miro board with the roadmap and the backlog:
https://miro.com/app/board/uXjVICV_wqU=/?moveToWidget=3458764682148475002&cot=14

Access to the board needs a password. Contact andreas.wassmer@fhnw.ch if you need it.

## 15/12/2026
present: Cristobal Bordiu (CB), Andreas Wassmer (AW)


minutes: AW

- AW:
   - Submitted an abstract to SKACH Days in Lausanne. Acceptance pending.
   - This repo and Karabo-Feedstock is transfered to the new url on **January 6, 2027**.
   - Struggeling with the new release. Some problems with GitHub actions.
   - Registration for SKA Data Challenge 4 is open. Need to establish Karabo as tool for this.

- CB: PR is ready for merging. Will be merged in next release.

**Actions**
- AW: Transfer Karabo-Pipeline, Karabo-Feedstock repo over to SKA-CH repo https://github.com/ska-ch



## 01/12/2026
present: Cristobal Bordiu (CB), Massimo De Santis (MS), Andreas Wassmer (AW)

minutes: AW

- AW:
   - Status of PR #706? AW left some comments. Are they resolved and can we merge? MS will look at AW's comment and resolve them.
   - If you add a new package check if there is a conda version. Otherwise drop a note since we need to include it into the Karabo-Feedstock.

- CB: 
   - Latest PR includes only SKA telescopes.
   - We procceed as suggested: (1) finish work based on old telescope model files, (2) update the models in new PR.
   - VLB meeting was not as fruitful as expected. A lot of students attended, but there was no input from them.
   - Will start working on noise injection model.


**Actions**
- AW: Transfer Karabo-Pipeline, Karabo-Feedstock repo over to SKA-CH repo https://github.com/ska-ch


## 17/11/2026
present: Rohini Joshi (RJ), Chris Finlay (CF), André Csillaghy (AC), Cristobal Bordiu (CB), Andreas Wassmer (AW)

minutes: AW

- AW: Preparing version 0.37.0. We do the release despite the container issue.
- CF: nothing to report
- RJ: 
   - Had a presentation at ADASS in Perth
   - There is now a Keycloak in place for login to SKACH resources
   - Call for contributions for SKACH winter meeting is out
   - There will be the PASC conference in Lugano. Contributions?
- CB:
   - Migration to new structure for telescopes done
   - Will attend a VLBA workshop
- AC: Working on use cases for sun observations.


**Actions**
- AW: Transfer Karabo-Pipeline, Karabo-Feedstock repo over to SKA-CH repo


## 03/11/2026
present: Massimo De Santis (MS), Chris Finlay (CF)

minutes: CF

- MS: Waiting on AW to discuss PR comments. Modifications to continue without comments.
- CF: Nothing to report.

## 20/10/2026
present: Rohini Joshi (RJ), Chris Finlay (CF), André Csillaghy (AC), Cristobal Bordiu (CB), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**
- DA:
  - Added Conda builds and installation tests for linux-64 and linux-aarch64; builds passed, installation tests still running. Fixed ARM64 floating-point issue causing previous test failure; ARM64 validation pending.
  - Dependency maintenance agent now detects updates, creates issues, and can prepare update PRs. AOtools 1.0.8 validation succeeded; next step is automatic validation for update PRs.
- AC: Working on Apple Silicon (M5) version of Karabo. Still work in progress. Will keep it as a separate branch.
- CF: Nothing to report. Advocates to put ARM version into this release. Next major release should be updating SKA-SDP package --> **all agreed on this**
- AW: Could close about 10 old issues together with DA. Work in progress.
- RJ: How to proceed with repo merge. Is part of initiative to bring the SKACH digital assets under one hood. To CF: shall we merge tabascal as well?
- CB: Work on telescope model is going on. JSON files now store the telescope definitions. The defintions are pulled in automatically from SKA website. Will first do SKA telescopes first. 

**Actions**
- AW set up (private) test repo to test transfer of repo.


## 06/10/2026
present: Rohini Joshi (RJ), André Csillaghy (AC), Delberin Ali (DA), Massimo De Santis (MS), Chris Finlay (CF), Cristobal Bordiu (CB), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**
- AW: Dependabot should not create PRs against main.
- DA/CF: 
   - Created a feedstock for ARM architecture. 
   - CF: Removed obsolete package from repo.
   - DA: We now have a agent, that scans for updates, pulls them and creates a PR to be reviewed --> need to buy more tokens. Maybe over SKACH budget?
   - Karabo now runs natively on Grace Hopper.
- RJ: How many tokens do we need?
- DA: SKA-SDP package is version 1.4.1 --> we keep this for now --> add to roadmap
- CB:
   - Started working on new telescope model. Best way: replace old files with more suitable format, e.g. JSON.  
   - Some of the definition files are badly outdated. We need a "translation agent".
- RJ: We may need to relocate Karabo repo to another multi-organisation repo. Unfortunately, github/skach is already taken. There should be a note on how to cite and who did the funding.

**Actions**
- AW: Add new branch "develop" to use for dependabot.
- AW: Check with RJ how to fund the agent tokens.


## 22/09/2026
present: Delberin Ali (DA), Massimo De Santis (MS), Emmanuel de Salis (ES), Chris Finlay (CF), Cristobal Bordiu (CB), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**
- DA:
  - The latest release (v0.36.0) is finally out. Python 3.12 is supported and Numpy > 2.0.
  - Set up weekly (every Mon) update scanner using AI. We need to by tokens. Agent reviews the upgraded packages and issues a PR to be reviewed by dev team.
  - Daily test CI/CD pipeline was shortened. Runs now only pytest.
- AW: Fix errors documentation. Will test container on HPC systems.
- MS: Fixed a bug in beam pattern calculation.
- CF: Was working on tabsim. The code is now using CUDA kernel and will be using Dask.
- CB (via Slack): Started working on the new telescope model.


## 08/09/2026
present: Chris Finlay (CF), Delberin Ali (DA), Massimo De Santis (MS), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**
- AW: Warp-up of backlog on Miro board
- DA:
    - Working on selecting version to build for Karabo-Feedstock
    - Setting up an AI agentic upgrade of Karabo build pipeline
- MS: Fixed a bug in his branch which needs to be merged into main. DA will take care about this.
- CF: Link to the SKAO Science Book: https://www.skao.int/en/science-users/aaskaii#__otpm6


## 01/09/26
present: Massimo De Santis (MS), Chris Finlay (CF), Andre Csillaghy (AC), Dev Null (DN), Cristobal Bordiu (CB), Hatem Ghorbel (HG), Rohini Joshi (RJ), Mark Sargent (MSa), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**
- CB: Introduces himself, will work on improving Karabo, especially in adding system noise. Noise calculation should be part of Karabo.
. MS: RASCIL has been removed, it has been replaced by SDP, but still an old one.
- DN: Was able to build an old version by bypassing the conda packaging. For ARM we need to duplicate all the packages. SPAK could be an option.
- AW: Antenna layout do not match between OSKAR and SDP. MaS: Maybe the SKA online tools may help with this task.
   - CF: Karabo should have its own representation of the setup that's taylored to the need of various tools that'll be added in the future. 
- RJ:
  - Updated the roadmap on Miro (https://miro.com/app/board/uXjVICV_wqU=/?moveToWidget=3458764682148475002&cot=14)
  - Karabo needs users and CHSRC needs use cases. Need a PoC to get this started and flesh it out further.
  - Positioning Karabo as a tool for SV ideas help/proposal submission helper
  - CB: Is willing to share feedback of their runs.
  - Move code base from i4ds umbrella to a new CHSRC organisation.
- MSa: Why not propose to SKAO science team to talk about Karabo?
- DN: We should reproduce the examples in SKA Confluence: https://confluence.skatelescope.org/display/SWSI/PI25+Low+G5+-+Dataset+and+Pipeline+parameters

**Development Priorities**
| What | Priority | Who |
|---|---|---|
| Implememt Karabo telescope model | 1 | CB |
| Noise model (incl. SEFD harvesting) | 2 | CB |
| End-to-end tests | 3 | tbd |
| Compile benchmarking suite/use cases | 2 | MS |
| Upgrade to latest version SDP | 1 | MS |
| Update developer documentation | | -- |
| Better onbaording of users | | -- |
| Edit/update user manuals | | AW |

**Roadmap**

<img width="800" alt="IMG_E0426" src="https://github.com/user-attachments/assets/08d94350-c7db-4c34-b19c-9f14457e77ac" />

Actions:
- Finish the transition to Python 3.13 --> DA
- AW:
   - Have a look at SKA science book and look for use cases.


## 12/08/26
present: Massimo De Santis (MS), Chris Finlay (CF), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**
- AW:
     - New collaborator Cristobal Bordiu. He works at the Osservatorio Astrofisico di Catania. He’ll work on adding a thermal noise module.
     - Need to convert OSKAR telescope files to SKA-SDP files.
     - Shift the meeting to Tuesday. Next meeting will be at 25/08/26.
- MS: Removed RASCIL completely. Tests all pass.


## 01/07/26
present: Rohini Joshi (RJ), Massimo De Santis (MS), Chris Finlay (CF), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**
- MS: Is now working on removing RASCIL. Will contact Delberin once this is done.
- CF: Once we updated to latest Python we may focus on including tabascal
- RJ: 
  - Updating the SKA array configs may be necessary.
  - There will be some folks from SKAO on SKA days.
  - Lukas' contracts ends soon. What would we need from him?
- AW: 
  - Jupyter notebooks will not work in latest Karabo release. AW is working on this. 
  - Mark Sargent has contact to a guy from Spain who will work on the simulation of system noise. There will be a first meeting on August 10.
  - Will be on holiday leave until July 24


## 03/06/26
present: Emmanuel de Salis (ES), Massimo De Santis (MS), Chris Finlay (CF), Andreas Wassmer (A
minutes: AW

**Roundtable discussion**

- AW: Accepted Massimo's PR. AW works on some problems with the CI/CD pipeline. We cannot build a conda release.
- MS: Finished his PR. ska-sdp is still version 0.1.x. Would be great if we could update to at least 0.4.x
- ES: What are next steps? AW: MS will remove RASCIL from Karabo, then Delberin will update Python to version 3.12. We should aim for a release in August.
- ES: There is no news regarding the SKA Data Challenge 4. We are still waiting for the assignments.

**Actions**
- AW: Ask Dev Null about status of ARM support(!)
- AW: Presents latest version at SKACH Consortium meeting
- MS: Presents latest version at Swiss SKA Days


## 20/05/26
present: Massimo De Santis (MS), Chris Finlay (CF), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**

- MS: Was able to fix the type hints. Now working on some failures reported from Chris. Will push a new release shortly.
- CF: Did unit tests. There are some issues to address. Tests on his machine run much faster than on the ones on Massimos' branch.
- CF: Call for abstracts for Swiss SKA Days is out (due June 22).
 
**Actions**
- AW reviews Massimo's PR.
- AW: Ask Dev Null about status of ARM support. 



## 06/05/26
present: Massimo De Santis (MS), Emmanuel de Salis (ES), Chris Finlay (CF), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**

- AW presents the roadmap. We'll release version 0.35 mid of June supporting both RASCIL and SDP.
- MS will file a pull request. AW will review it.
- CF will the the new version. Needs access to x64 machine. HES-SO tries to get an account on their server.

<img width="600" alt="Karabo_roadmap" src="https://github.com/user-attachments/assets/bd1b3da9-4de9-4b52-8721-01cf2e961a22" />


**Actions**
- CF: Testing the release with the demo notebook



## 22/04/26
present: Massimo De Santis (MS), Emmanuel de Salis (ES), Chris Finlay (CF), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**

- AW: Delberin provided Karabo version that uses NumPy 2.0. Type conversion needed in order to use it. What has been done?
- AW: I have the impression that there are three still unlinked version around: with Python 3.10, with Numpy 2 and Python 3.11, with SDP instead of RASCIL. How do we proceed?
- MS: Add deprecation warnings in next first, then remove old API.  

**Actions**
- MS will finish the SDP version (add the deprecation warnings), then we'll do release.
- After that, we deal with Delberin's version.


## 20/04/26 (informal meeting)
present: Massimo De Santis (MS), Chris Finlay (CF), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**

We want to release a new version of Karabo asap, finally including Massimo's work. We keep the old version of the API for RASCIL Imager in that release. But the code will issue a deprecation warning, and direct the user to the new API. 

**Actions**
- Make sure there is a SimulationBackend for SDP, like `SimulationBackend.RASCIL`. 
- Include WSClean into SDP and add warnings for deprecation.


## 11/03/26
present: Rohini Joshi (RJ), Massimo De Santis (MS), Emmanuel de Salis (ES), Hatem Ghorbel (HG), Dev Null (DN), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**

- AW: About to test the new feedstock with packages labelled test. Some problems need attention.
- MS: Functionalities are finished. Has written document which can be found on his branch
- DN: Created docker image running with numpy 2.0. They report that if you get rid of RASCIL, the pipeline works with numpy 2.0.  
- RJ: Update on our backlog on https://miro.com/app/board/uXjVICV_wqU=/

**Actions**


## 25/02/26
present: Rohini Joshi (RJ), Massimo De Santis (MS), Emmanuel de Salis (ES), Andreas Wassmer (AW)

minutes: AW

**Roundtable discussion**

- AW: Issue [reduce deconvolution iterations in unit tests.](https://github.com/i4Ds/Karabo-Pipeline/issues/647) solved. This speeds up the test pipline. It's finished after 25 mins now (was 45 mins).
- MS:
  - Working on creating a sky model from FITS files.
  - Transition away from RASCIL is on its way.
- ES: Please express your interest for the SKACH/INAF workshop by 26 February. See mail from Mark Sargent.

**Actions**
- MS: describe test cases: AW will discuss scenarios with ETHZ.


## 28/01/26
present: 

minutes: AW

**Roundtable discussion**

- AW: 
  - CI/CD issue solved. AW did force merge. All tests now pass.
  - Working on issue [reduce deconvolution iterations in unit tests.](https://github.com/i4Ds/Karabo-Pipeline/issues/647). It's a good opportunity to see if all tests are up-to-date.


**Actions**

## 14/01/26
present: Rohini (RJ), Chris Finlay (CF), Massimo (MS), Emmanuel (ES), Andreas (AW)

written input from Delberin (DA) and Dev Null (DN)

minutes: AW

**Roundtable discussion**

- AW: 
  - CI/CD issue solved. Waiting for PR to be approved.
  - Karabo demo site now runs on Renkulab.io V2 (https://renkulab.io/p/menkalinan56/swissskadays-karabo-workshop)

- DA:
   - Currently working on pinning `libboost-python 1.88.0` to expose remaining blockers, validating PyBDSF builds (build-time vs runtime Boost requirements confirmed), and testing clean local environments before CI integration. 
   - Highest supported Python version is currently Python 3.10. Higher versions are blocked by unresolved dependency compatibility in the Conda stack.
   - Current challenges: Remaining dependency resolution issues around NumPy 2.2, especially identifying which package still prevents full solver convergence after confirming Boost itself is not the blocker.
 - DN: Their Karabo docker image works on Daint's GH200 GPUs, but OSKAR is not optimized for arm64. Thus performance is disappointing.

- EM: Could solve issue with CSCS. Data from SDC 3 is now publicly available. Will report on SKACH Winter Meeting.

- MS:
  - Currently working on transition for image cleaning.
  - Adding user feature sky model from FITS.

- RJ:
   - Had a chat with DN how to include their work in SRCNet.
   - Have a look at conference announced in Slack channel. Appears to be a computing conference in the first place.

- CF: We keep integration of tabascal on hold until sdp transition.

 
**Actions**
- LG on sick leave. AW will force push PR to main since there are only minor changes.


***

# Meeting Minutes 2025

## 17/12/25
present: Lukas (LG), Dev Null (DN), Rohini (RJ), Massimo (MS), Emmanuel (ES), Andreas (AW)

minutes: AW

**Roundtable discussion**

- ES: There will be a presentation of Karabo at the Winter SKACH Meeting. He thanks the commitee for accepting the late submission.

- MS:
  - SKA SDP runs next to OSKAR and RASCIL
  - Started with testing HI pipeline, will update notebook
  - Current status of work: see github branch `rascil-to-sdp`

- DN:
  - Worked on getting GPU into spack container
  - Compiled showcase based on source finding notebooks
  
- DA:
  - Built dev packages against NumPy 2.2; PyBDSF now builds successfully.
  - Boost isn’t blocking; next step: pin libboost-python=1.88.0 to find remaining dependency issues.
  - Using conda-forge libboost- sub-packages* (may drop generic boost).
  - PyBDSF needs libboost-python-devel (build) + libboost-python (runtime).

- AW: stil working on CI/CD fails. Github action runner cannot find `mpirun`, although it's installed from the dependencies. 

**Actions:**
- MS and AW will have chat regarding presentation at SKACH meeting.


## 03/12/25
present: Andreas (AW), Chris (CF)

minutes: AW

There was no meeting, just a short chat between AW and CF.

**Roundtable discussion**
- AW: Broken CI pipeline seems to work. Fails occasionally due to a time out. 
- AW: No idea for topic for SKACH winter meeting.


## 19/11/25
present: Lukas (LG), Dev Null (DN), Rohini (RJ), Pascal (PH), Hatem (HG), Massimo (MS), Emmanuel (ES)

minutes: ES

**Roundtable discussion**
- AW: Automated tests don't work. AW is taking care of this.
- DA: Update on RASCIL + NumPy ≥ 2. The current blocker is chain `bdsf → boost → python-casacore`, because boost hard-pins NumPy < 2.0.
  Suggests two options:
  1. Make `bdsf` optional. This would allow for NumPy >= 2.0 for many users.
  2. Rebuild Boost/Python/casacore stack (private): This means we would need to maintain our own builds.
  - CF: Maybe all that is required is the pybdsf feedstock maintained by Karabo needs to be updated? I see that it is pinned to numpy==1.23.

- MS: Work is progressing smoothly.
  - Imaging: integrate sdp imager, RASCIL works in parallel until full transition.
  - Some functions of imaging are not done yet but it is progressing
- DN: Issues with tests failing on certain JupyterHub instances (memory leaks) in Swiss SLC; Australian setup works fine.  
  - Reviewed latest OSKAR version: update expected to be straightforward (except NumPy).  
  - Attempted OpenCL for OSKAR: performance decreased instead of improving.  
  - **Discussion:**  
    - RJ: Should more tests be added to catch such issues?  
    - DN: Cause unknown; more experimentation needed before adding tests
- LG: Minor update: some compatibility issues with NumPy updates; progress ongoing.
- HG: 
   - Asks, what do we do for winter meeting?
     - RJ: Would be good to present something, but difficult to decide what. We should discuss this with AW for the topics.  
   - Regarding funding & task allocation: Need to coordinate next steps with new reallocated funding (after refused projects). Discuss HES-SO contributions. Can there be any SRC tasks?  
     - RJ: Possible allocation to Karabo; SRC work organized under SRCnet global, FHNW tasks already defined.  
   - HES-SO will have additional engineer in January. Tasks to be discussed
      - RJ: Carolyn should be included in planning. Start coordination via email.  
   - Is Kubernetes expertise still needed?  
     - RJ: Yes.

**Actions:**
- Evaluate feasibility of making `bdsf` optional and/or rebuilding Boost stack
- AW, GH and RJ: Initiate email discussion on winter meeting topic.

## 15/10/25
present: Lukas (LG), Dev Null (DN), Chris (CF), Rohini (RJ), Pascal (PH), André (AC), Delberin Ali (DA), Andreas (AW), Massimo (MS), Emmanuel (ES)

minutes: AW

**Roundtable discussion**
- AW: Karabo is used on the Euler-Cluster at ETHZ. It's a student project with scope HI simulations.
- AW: CI pipeline fixed. It's unknown what caused the pipeline to fail. The script to update the citation file is deactivated. It messed up the hash for the tag, because it finishes before everython is built..
- DN: Has a container running ARM version. Has no GPU support yet. DN is also working with the beam code and they do some test runs.
- MS: Started on the transition from RASCIL to sdp package. Seems doable.
- CF: Runs tests on CSCS with Dev's container.


## 01/10/25
present: Lukas (LG), Dev Null (DN), Chris (CF), Rohini (RJ), Pascal (PH), André (AC), Delberin Ali (DA)
apologies: Andreas, Massimo, Emmanuel

minutes: RJ

**Roundtable discussion**
- CF: conversations with AW ongoing, documentation about new functionality ongoing
- LG: CSCS object storage being used, but more object storage issues emerged with failing CIs. These were fixed but few other small issues related to versioneer. Release pending. 
- DA: Numpy version upgrade to 2+, updating CUDA version 12.0+. Looking into Github Actions
- DN: Spack support can help alleviate this. Note RASCIL support doesn't exist for Numpy 2+ and is no longer supported. https://artefact.skao.int/#browse/browse:pypi-all:rascil%2F2.1.0%2Frascil-2.1.0-py3-none-any.whl

https://github.com/d3v-null/Karabo-Pipeline/tree/karabo-jupyter-docker Note spack-overlay directory.
Demo in 2 weeks with notes on Conda vs spack, comparing runtimes, etc. 
LG: We should drop py3.9 support as soon as we have py3.10.
- DN: https://www.docker.com/d3vnull0/sp5505:latest New container image, launches a jupyter session, testers welcome. One failing test, https://github.com/d3v-null/Karabo-Pipeline/blob/2c89f178ab4bdd00b526d6f7ef8e3c50df5f6d39/sp5505.Dockerfile#L624  
Bluebild and its tests missing atm. 
- AC: NSF submission which mentions Karabo, might result in more resources for development.

## 03/09/25
present: Lukas (LG), Dev Null (DN), Chris (CF), Rohini (RJ), Pascal (PH), Andreas (AW)

minutes: AW

**Roundtable discussion**
- CF: Chris gives short update/summary of the poll done at Swiss SKA Days. There was feedback from 11 participants. Most of them state that an easy access to visibilities would be beneficial.
- AW: Working on RFI integration together with Chris. But was busy with ESA project.
- DN: Wanted to demonstrate Karabo at their EoR group. Did not really work. Visibilities look ok, but dirty images from WSClean don't.
- LG:
  - The service on CSCS was decommissioned. The data needs to be migrated to S3. A ticket was opened. Need then to rewrite the code in Karabo.
  - Quota issue on Conda Forge is solved. LG removed some of the unused stuff.
  - Will have meeting with Delberin. He will continue to work on Karabo. 

Actions:
- DN connect to CF regarding the dirty images
- Need to rewrite the download class to work with S3 -> LG
- Need to update to Python 3.11, Numpy 2 and Cuda 2

## 20/08/25
present: Lukas (LG), Emmanuel(ES), Chris (CF), Rohini (RJ), Andreas (AW)

minutes: AW

**Roundtable discussion**
- ES: Work on data storage started and is ongoing. 
- CF: Poll is ready for SKACH days. Any input is welcome. Will be sent out to SKACH mailing list.
- RJ: No input related to Karabo
- LG: Did another release. Needs to fix CI pipeline. Quota on Conda Forge exceeded. We either need to switch to a paid version or need to delete older versions.
- AW: Setting up demo for RFI integration. Struggling with compatibility issues.


## 06/08/25
present: Lukas (LG), Massimo (MS), Chris (CF), Pascal (PH), Dev (DN), Rohini (RJ), Andreas (AW)

minutes: AW

**Roundtable discussion**
- MS: Started with the simulation part. Replacing the backend for the visibilities.
- DN: Still working on the transition to Python 3.10. Identified main issue: there is an outdated docker imager with old conda-build version. We don't need this image anymore.
- CF: Nothing new, submitted talk and workshop for Swiss SKA days. Putting together a poll regarding the use of Karabo.
- RJ: 
  - Also presenting a SRC workshop at Swiss SKA days.
  - Reagrding the hosting SDC data: it is possible to host it on CSCS object storage
- LG: Reading and managing PR
- AW: Working on the class for RFI integration, it will need more testing.

## 23/07/25
present: Lukas (LG), Emmanuel (ES), Chris (CF), Pascal (PH), Dev (DN), Rohini (RJ)
(MS on holiday)

minutes: RJ

**Roundtable discussion**
- LG + PH: Focused on field test activities, not much to report
- DN: python3.10 PR is ready for review! RJ to poke DA, else LH will take a look https://github.com/i4Ds/Karabo-Pipeline/pull/653 
      DN needs CSCS access (for some MWA data processing on CSCS not directly related to Karabo) but also for testing ARM compatibility eventually, this might be via access to Michele's project on CSCS
- CF: automating the satellite frequency selection to avoid user interaction.
- ES: Working with the SDC3a/b team. There was lots of simulated data generated and this has garnered a lot of international interest. Looking into how/where this can be stored and hosted to give collaborators access to this ~10 TB of data. public access but anon access not required acknowledging FAIR data principles. In conversation with Victor. 
      RJ: possibly could be hosted on object storage at CSCS.
- RJ: Note Swiss SKA days submission deadline this week, please consider submitting Karabo/other abstracts.

## 09/07/25 
present: Lukas (LG), Emmanuel (ES), Massimo (MS), Chris (CF), Pascal (PH), Dev (DN)

minutes: LG

**Roundtable discussion**
- DN: Python 3.10 WiP. Docker has old conda version, will be updated.
- MS: Upgrade ska-sdp-*: WiP
      Held meeting with SDC3: Ideas for Karabo, documented but bring it up at a later point
- PH: CronJob now doesn't cause issues anymore
- CF: Tabascal: Together with Andreas, created a class for RFI-signal, which collects infos for telescope, etc which does create a config-file to run Tabascal. Made some adaptions to run in Python 3.9, but 3.10 coming soon!
      Organizing a session at swiss SKA-days. Maybe get form to SKACH how they use Karabo, who does use it. Survey to get user-base of Karabo. Go trough results on ska-days.

## 25/06/25 
present: Rohini (RJ), Lukas (LG), Emmanuel (ES), Massimo (MS), Chris (CF), Andreas (AW)

minutes: AW

**Roundtable discussion**
- Status of actions:
   - Review backlog in order to identify tasks for MS --> will have a look at RASCIL to ska-sdp transition
   - PH: Review PR from Lukas --> was merged
- CF: separated simulation code from tabascal into new repo'tabsim'. This is the code which we need for Karabo.
- MS: Not ready yet to include SDC3 data. Will work on RASCL to ska-sdp transition.
- AW: 
    - Solved problem with timestamps in RASCIL and OSKAR visibilities. Cannot fully get rid of differences because that's how RASCIL works. We'll add an information to the user.
    - Had meeting with CF. Is about to connect Karabo to tabascal.
    - Updated the Karabo installation on Renkulab to latest 0.33.2. Added example on how to use beam shapes.

**Holiday absences**
- AW from July 8 to August 3

**Actions**
- AW: Do we have a Karabo version running Python 3.10 that can be installed via conda?

## 11/06/25 
present: Rohini (RJ), Lukas (LG), Pascal (PH), Emmanuel (ES), Massimo (MS), Chris (CF), Rohit (RS), André (AC), Andreas (AW) and Dev Null (DN)

minutes: AW

We welcome Dev Null. They're visiting us before attending the SKAO Science Meeting in Goerlitz.

**Roundtable discussion**
- MS: Needs some task to start. First test on their infrastructre went well.
- RJ: Had PI meeting last week. Got new backlog for 3 months
- RS: Will present some work done based on Karabo at SKAO conference.
- DA: Transition to Python 3.10 almost done. Got issues from some tests. But theyseem to be resolved. The version is on i4DS channel in Anaconda and labeld as "dev".
- LG: Waits for open PR to be reviewed.
- CF: Having a meeting with AW today regarding RFI integration into Karabo
- DN: Investigate switching from conda to SPACK. First tests are very promising. Will give lighter images and ARM support.
- AW: working on solving the problem of diverging timestamps in RASCIL and OSKAR visibilities. They are due to the fact that RASCIL sets the observation time to the next (not nearest) date when the hour angle of the phase center is off 0. This can lead to difference in timestamp up to almost 24 hours.

**Holiday absences**
- AW from July 8 to August 3

**Actions**
- Review backlog in order to identify tasks for MS
- PH: Review PR from Lukas


## 28/05/25 
present:

minutes: AW

**Roundtable discussion**
- RS: Reviewing the referees comments and submitting paper update.
  - May propose a project which involves more development in Karabo
- DA: Could build a container with Karabo and Python 3.10. The container can be downloaded. Needs testing.
  - There is also a Conda package. Currently, there are 3 version on conda-forge
- CF: There are Docker containers running tabascal. There also container on ARM on CSCS.
- LG: Is working on a Karabo version which runs on Gornergrat. Pascal will review it.
  - Did also do some bug fixing and updating the docu
- RJ: PI planning is up to come next week.
- AW: Jennifer (ETHZ) was able to fix issue #606 (Dirty images are scaled differently). This is an important part towards fixing issue 626 (RASCIL simulation leads to black dirty images #626).
- AW: Karabo benchmark finished on Euler. The results show that using GPU speeds up calculations by a factor of 3. This holds for calculations with different frequency channels. The result are to be published in the review of the paper. 

**Actions**
- Talk to Delberin regarding the 3 Karabo package version.
- Brainstroming with Chris regarding tabascal. Scheduled for June 11


## 14/05/25 
present: Rohini (RJ), Lukas (LG), Pascal (PH), Emmanuel (ES), Massimo (MS), Chris (CF), Andreas (AW)

minutes: AW

**Workshop tabascal**

We're happy to welcome Chris Finlay to the Karabo Dev team. He gives an introduction to his tabascal software. A brainstorming session will be planned to see how to integrate its functionality into Karabo. AW and CF will participate. Ideas shall be shared and discussed with the dev team.

**Roundtable discussion**

- RJ: There was a serious outage of Gornergrat. The reason is yet unknown. CSCS helps recover the computing infrastructure.
- AW:
   - We have access to new CSCS infrastructre with ARM architecture. We will use the account to test the Karabo ARM version.
   - Is running benchmarks on Euler. Goal is to compare CPU vs. GPU performance as requested for paper.
   - contacted casacore team if they supply a ARM version. There's an answer from Peter Williams:

> I'm not aware of anyone else with specific plans to add ARM64 support. But, conda-forge is all about contributions from the user community, and there is a lot of automation to support these kinds of changes! In particular, I think that to make this happen we "just" need to add casacore to the "arch rebuild" list of packages via a PR analogous to this example:
> conda-forge/conda-forge-pinning-feedstock#7358
> See also this brief knowledgebase item. Once casacore is added to the rebuild list, I believe the migrator will start filing PRs to add ARM64 builds as needed. Some of these might then need some work to actually get them building correctly, but the migrator can at least take care of the mechanical aspects of adding new build arches.


**Actions**
- AW: Figure out what Peter's answer means for Karabo
- AW and CF: Agree on date for brainstorming session


***

## 30/04/25 
present: Rohini (RJ), Lukas (LG), Pascal (PH), Emmanuel (ES), Massimo (MS), Delberin (DA), Andreas (AW)

minutes: AW

**Roundtable discussion**

- MS could install Karabo and run some of the examples successfully.
  - He will use our workshop provided on Renkulab in order to present Karabo
- HES-SO plans to add data set of SDC 3 to the Karabo data sets
- DA finished upgrading to Python 3.10. Runs locally, it's not yet production ready. He is about to build a Docker image.
  - Python 3.11 is more work to do, needs some major dependency updates
- RJ/DN were working on SRCNet related topics
- There is now a password for the Miro board. Ask RJ for it if you need writing access. 
- AW in contact with Chris, wants to learn more about tabascal
  - Karabo runs on EPFL's Kuma cluster. But there is no support for GPU if OSKAR dirty imager is userd.
 
**Actions**
- In mid-term we should address updating to 3.11
- Also mid-term: update SDP tools (we're still on 0.1.3)
- AW: will have a look at OSKAR issue
- Contact casacore team if they supply a ARM version (AW)

*** 
## 16/04/25 
present: Rohini (RJ), Lukas (LG), Pascal (PH), Rohit (RS), Emmanuel (ES), Massimo, (MS), Andreas (AW)

minutes: AW

**Roundtable discussion**

- Kick off meeting with new participants. Welcome to Emmanuel and Massimo from HES-SO!
- RJ shows Karabo mid term roadmap. Link to miro board is here: https://miro.com/app/board/uXjVICV_wqU=/
  - Development will focus on 3 categories: Functionality improvements, operational improvements, bugs & maintenance
- LG reports that shift to Python 3.10 is almost done. Shift to 3.11 is postponed. There are some breaking changes to deal with.
- Efforts towards running Karabo on Gornergrat. There will be no direct access to cluster like on ordinary CSCS infrastructre.
- Dev Null and RS are working on data ingestion and data processing
- Dev Null are testing SPACK which should give ARM support
- Karabo version 1.0 release still an option. Need thoroughful API testing first.
- AW is joining forces with Chris Finlay (now EPFL) on RFI integration.
  - Presentation planned @ Swiss SKA Day in Winterthur
- HES-SO ready to start working on Karabo.
  - Getting familiar with software.
  - Massimo will be developer.

**Actions**
No immediate actions defined

***


## 09/01/25
Asynch: Andreas (AW), Delberin (DA)

**Roundtable discussion**
Andreas:
- Added new ALMA cycles for upcoming slots in 2025. 
- WiP: Adding RFI simulations into Karabo. Reached out to Chris Finlay. He's the author of [tabascal package](https://github.com/chrisfinlay/tabascal). Will have a chat about how to proceed.

Delberin:
- Finished first draft of Karabo dev build in Feedstock for Python3.10. Needs some wrap-up before merging into main and do prod-builds. Python3.11 ATM not possible because of RASCIL 1.0.0. Need to upgrade RASCIL version first before going to 3.11+.
- WiP: Create Karabo wheel with Python3.10 deps.

***
# Meeting Minutes 2024

## 28/11
Present: Lukas (LG), Michel (MP), Rohini (RJ)

**Roundtable discussion**
- Lukas: some comments on Andreas' PR about TelescopeClass, but changes should make it into this month's release
- Lukas (on behalf of Delberin): Discussion about some issues with wsclean and everybeam, resolution can be patch old versions or build new versions of both? Have gone for the second option which is hopefully backwards compatible. RASCIL has some issues, probably a few weeks to get through the last bits and to get to python 3.10
- Michel: Updated PI24 run scripts have been merged, relevant docs done and demo WIP, should be wrapped in PI24
- Lukas: Note Daint decommissioning EoY, esp if we need to do more dataset generation, where will it happen? Eiger or Alps?
  - Rohini: Maybe ingesting visibility data is an option, or using Karabo dataset generation as a way to validate Alps delivery
- Exploring MSv4 data ingestion wrt SRCNet (it may not be as hierarchical as MSv2)


***

## 21/11
Present: Lukas (LG), Andreas (AW), Michel (MP), Rohini (RJ)

**Roundtable discussion**

- Andreas: working on Telescope Class, discussions ongoing in [PR](https://github.com/i4Ds/Karabo-Pipeline/pull/631).
- Michel: Working on wrap-up from Karabo runs for SRCNet, small PR incoming. Workflow streamlining to generate data, ingest metadata, have it be discoverable. Discovery possible via SCS (simple cone search) or a TAP client + ADQL.
- Lukas: PR review, supporting others. Delberin working on upgraded python support, assuming happy path should be in soon, perhaps not for next release.
- Monthly release should include new AA layouts, Telescope class PR, maybe data ingestion scripts
- Rohini: Not a lot of obvious Karabo work in SRCNet for PI25. Some data ingestion could be continued. We could work on adding noise to Karabo data, but need science user input.
  - Lukas: Adding MSv4 could be an option. But might be too soon, unsure how metadata will be handled.  
  - Michel: Could do noise addition, if it can get prioritised. Or Karabo run + data ingestion to test the SRCNodes.
  - Rohini: Could be added to test campaign preparation ticket
(Not too much to update on the paper atm)



***

## 07/11
Present: Lukas (LG), Simon (SF), Andreas (AW), Michel (MP), Delberin (DA), Rohini (RJ)


### Minutes
#### Roundtable updates
- Andreas: changes to the telescope class (due to discrepancy between OSKAR/RASCIL usage). For ex, baselines returned should now be the same irrespective of backend used. waiting on CI pipelines to clear. and review of course
- Simon: First pass of paper complete, to be discussed with Rohit. Publication location not decided yet. Contributors welcome!
- Lukas: CI is failing since yesterday due to some breaking change elsewhere from some dependency. Availability is low in the coming 2 weeks so need someone to look into this. (starting point can be going back to last successful run in github actions and the diff of dependency resolution since then)
- Michel - data ingestion SRCNet side ongoing (related PR open, waiting for review)
- Delberin - discussing with Simon, currently working on wsclean compatibility
- Rohini - work in progress to define the SRCNet work plan, including for Karabo

## 31/10
Present: Lukas (LG), Simon (SF), Andreas (AW), Michel (MP), Rohini (RJ)

### Agenda
* Roundtable update
* Followup discussion after OSKAR/RASCIL meeting

### Minutes
#### Roundtable update
1. MP finishing up Karabo run, run went well, just took a while. Visibility data (1.5 TB for this run) doubles in size after cleaning the image, due to wsclean implementation, needs further investigation. Okay for now, but a problem as datasets get larger. Not able to create full image cubes, issue created (https://github.com/i4Ds/Karabo-Pipeline/issues/624). SF: Dask could be an option to consider.
2. Simon and Rohit continuing work on the paper. 
3. Delberin and Simon in touch about compilation issues.
4. AW worked on telescope discrepancy issue wrt OSKAR and RASCIL. Working on this, still a shift of 0.1 degree present, sometimes with a telescope center shift. MP: source telescope configurations might be different so this could be a source of discrepancy.

#### Followup discussion after OSKAR/RASCIL meeting
Recap of the few important points 
- originally OSKAR thought for SKA-LOW sims, development progress is limited, no concrete long term roadmap but things are implemented/fixed based on need. Recommendation to not use vis file format, just use MS. (vis to dump to disk but that's about it)
- RASCIL is python based (thus slow), started as a PoC, but then evolved accidentally to be used for sims. RASCIL-main retirement happening soon and migration of core functionality to SDP packages. no new simulation functionality planned.

Discussion
- non-exhaustive list of affected issues: https://github.com/i4Ds/Karabo-Pipeline/issues/626, https://github.com/i4Ds/Karabo-Pipeline/issues/625, https://github.com/i4Ds/Karabo-Pipeline/issues/623, https://github.com/i4Ds/Karabo-Pipeline/issues/622
- SF: some users are relying on rascil/oskar imaging functionality due to need for certain beam shapes. maybe we are not the best placed to say whether to keep/remove.
- RJ: Users? Rohit, ETHZ (Michele), some at UniZurich, EPFL?
- SF: Having multiple data format support would help in expanding formats in the future
- (no strong opinions for keeping/dropping vis support)
- Compile list of questions for known users à la user survey?
- RJ: integrate casa simulations as a backend?

## 24/10
Present: Lukas (LG), Simon (SF), Andreas (AW)

### Agenda
* Roundtable update
* Date for followup discussion after OSKAR/RASCIL meeting?

### Minutes
1. Delberin is still stuck with the compiling error related to the everybeam package.
2. How should we handle user requests? Would be cool if we could respond to them. But we still suffer from a lack of human resources.
3. How to go on after OSKAR/RASCIL meeting was not discussed. Does the outcome of the meeting affect future Karabo development? Maybe we should bring it up in next Dev meeting. 
4. Working on the Karabo paper ongoing. Simon finished another chapter.  

### Actions
1. Simon - will have a look at the error and discuss ideas with Delberin.
1. No immediate actions
1. Schedule update for next Karabo Dev meeting. AW will ask MP for presentation.
1. No immediate actions.
 
***

## 17/10
Present: Michel (MP), Lukas (LG), Pascal (PH), Andreas (AW), Delberin (DA), Rohini (RJ)

### Minutes
* Lukas - meeting with OSKAR/RASCIL devs
* Andreas - Jennifer chat this week, HI science would require HPC infra so might be a good idea to deploy to Alps
* Michel - Followup discussion after OSKAR/RASCIL meeting needed. AA layout integration complete (all SKA LOW and MID layouts), to be merged.
* Delberin: python version upgrade nearly complete, 2 packages outstanding
Async update 
* Simon and Rohit making progress on the paper 🎉

### Actions
* RJ: Followup meeting from OSKAR/RASCIL discussion for Karabo roadmap impact

*** 
## 10/10/2024
Present: Michel, Lukas, Pascal, Simon

### Minutes
* Michel PR #620 merged
* Michel suspects RASCIL interferometry doesn’t work anymore (#626). Weird issue, needs to be looked at.
* Simon worked on paper
* Should we automatically convert .vis to MS when required? Might take a lot of time & space.
* We should show user feedback for long running tasks.

### Actions
SF: Create issue for automatic conversions of visibility formats (#627)
SF: User Feedback for long running tasks. (#)

***

## 03/10
Meeting was cancelled due to a lot of absences and no need for a meeting among the people who were available.

***

## 26/09 ‘All-hands’ dev meeting

Present: Michel, Lukas, Simon, Vincenzo, Andreas, Delberin, Pascal, Rohini

Agenda/minutes
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0a82ffad-7fff-9d1e-215b-f8c2de09c6d4"><div dir="ltr" style="margin-left:-35.25pt;" align="left">
Time | Item | Discussion | Actions
-- | -- | -- | --
14.00 | Roundtable updates |   |  
14.15 | MilestonesClose out milestones? (other than icebox)Make milestone for v1.0 - What should go into this? | https://github.com/i4Ds/Karabo-Pipeline/milestones We should close out 0.23 and 0.24 milestones. Check issues dont get deleted when they are removed for a milestone.V1.0MP: how strict would we be with breaking changes with v1.0 and beyondSF: Want to send a message that this software is usableLG: should define the public api, even if breaking changes come in v1.0+ with an API review for public APIsOther things for v1.0 AW: should running on CSCS infra (alps) be linked to this?RJ: link to python version?Probably no to bothSF: focusing more on PR angle when thinking about which issues should be resolved for v1.0SF: would be good to get a test science user to run Karabo, go over documentation and give feedbackJan 2025 might be okay (SF: probably not later than this) | RJ: accept pending invite!API review (public/private) (issue 609)Find test science user to run Karabo, go over documentation and give feedbackRJ: Create v1.0 milestoneAll: add issues to this milestone to be reviewed in future dev meeting
14.30 | LabelsWhat do we mean by prio-low/med/highDoes it imply things getting into the next release?Can we use them to identify good-first-issues? | SF: Originally prio-high were meant to be the to-do list, prio-med is next steps, and prio low is similar to iceboxLG: need some ownership/responsiblity for labels and relabeling as neededLG: add a work-in-progress label to indicate work that has been picked upMP: rename prios to must/should/could haveLG: some way to group larger topics spanning multiple issues/releases(milestones could work but not ideal) | Remove proj-pinochio and proj-sdc3 labelsrename prios to must/should/could have
14.45 | Dev meeting formatSuggestions here welcome!Roundtable updates, identify items for longer discussion as a meet after Going around based on issues wasn’t the best approach in the pastwork to make Karabo more accessible, visible, etc that doesn’t entail PRs to the repoMinutes on the wiki, note actions? Separate user feedback/use case meetings as we need them? | MP: Look at new issues made in the last week and look at labels |  

</div></b>

*** 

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

