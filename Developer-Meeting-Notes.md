This will serve as an archive for regular develop meeting notes - contact @pgbrodrick to join the meetings.

# 2023/07/10
- click fix - move forward asap
-- trigger a new release
- block diagonal
-- turning out to be operationally challenging
-- let's fold in the PR, but hold for EMIT.

- LUT code coming!

- Need to be careful with deprecating old Python environments (e.g. 3.7) - can cause issues w/ legacy hardware.

# 2023/06/26
- PRs
-- architecture update - merged in meeting!
-- CLI Improvements: Mlky approved for open source!
-- Needs more testing, but basic code is there.  Phil to write demo
-- Hashing covariance: kindof works, but only gets 10-15%.  Leave it out for now to keep things simple, save the PR for now.
-- Zenodo file (Phil)
-- DCGM: Phil lint dcgm...
-- AI multisurface - can wait for next
- LUT work
-- not much now, stay tuned for next week!
- open source docker program -- unresponsive....try to restart?

# 2023/06/12

- PRs
-- ray timeout initiation default (tmp directory issue).  Future consideration is the force-casting issue (see PR for details)
-- arm64 installation - ongoing, James to issue update soon and we can merge
-- EWT model 
- LUTs
-- large LUT generation from some wrapper scripts (not being ported in, because likely hardware specific)
-- LUT hdf5 new class to be created
-- New class (or .py file with the class) will contain subsetting routine
-- New class will include things like spatial resample, wavelength grid safety checks, etc., as well as own the instantiation of an interpolator, as lut_interpolator.py currently does.
- NEON
-- Tabled for next meeting

# 2023/05/22
PRs:
- Setup Changes got merged
-- boolean keywords changed back to integer to allow backwards compatibility
-- will resolve some ray-related import issues in automatic conda upload workflow

- Hashing covariance
-- causes very minor discrepancies between retrieved reflectance
-- only 10-15% speed up while running on a 128-core cluster
-- leave PR open and wait until decision about how to move forward with Julia implementation => perhaps simply skip this

- Multisurface AL
-- James' mlky package is pending NTR

# 2023/04/24
PRs:
- Hashing covariance
-- Speedup unconfirmed. Binary files don't match super precisely. Nimrod down to take a look here
- Zenodo json file - Phil TBD
- Setup Changes
-- Intending to replace setup.py, and add commandline interface.  Version number migrated to help automate release versions and get conda forge working again.
-- Cleared checks, waiting for Phil.
-- Initiate new release as soon as integrated.
- DCGM Surface
-- It runs, but results unknown.
- Multisurface AL
-- Waiting for James' config package
-- Needs an NTR submission.

Walk on Topics:
- Versioning Numbers
-- Switch to a date-oriented version number.  E.G. 2!2023.04.0 (Major!YYYY.MM.#), which follows pep.
-- Revisit if we end up compelling reason

- Universal LUT [prebuilt LUT].  Current formulation:
-- LUT generation is a stand-alone function
-- apply_oe (or other wrapper) pre-crops to a new hdf5
-- TBD - should the interpolator be buried here as well
-- isofit just reads the current hdf5, and uses whatever is there



# 2023/04/17
PRs:
- automatic PyPi upload
-- previously not working because there was no trigger
-- updates to enable this to work w/ the web-browser
-- tested in real time, trigger works
- bring readme up to date
-- tiny changes to the readme
-- accepted in real time by David
- hashing covariance
-- test running, no updates
- setup changes
-- test to run after hashing covariance, no updates
- zenodo json
-- needs updates

multisurface_AI
- James working on releasing his package
- Niklas to start implementing the config checks
- possibility to have a GUI interface for the configs

isofit-tutorial
- could use better name
- will get dummy instance

isio
- fragment IO outside of main isofit (open question)
- can we build off EnMAP box?

Reach out to EnMAP box team (on file formats and embedding isofit code)

apply_oe lookover for Universal LUT
- maybe too long
-- yes!  Let's keep doing this with multisurface_oe (and template_construction)
- get_angular_grid
-- funky solution to get well distrubuted LUT through an angular space

LUT breakout
- decision made to break out LUT generation from LUT use.  radiative_transfer will load in a LUT and use it.  lut_builder will use the various wrappers (e.g. modtran.py) to create said LUT.  LUT will be saved in a common format (e.g. hdf5).




# 2023/04/03

PRs:
- documentation updates
-- updates, not totally working
- setup changes
-- now has backwards compatibility to execute scripts directly
-- can now execute scripts w/o full dependency chain
- hashing covariance updates
-- differences between binary files in statevectors
-- speedup of ~25%

Walk on topics:
- removed current-release.  can remove master and switch default to main
- can remove logs

- Discussion of future LUT generation support




# 2023/03/27

Agenda:

PRs:
- AVIRIS-NG noise
-- merged!
- CLI changes
-- still need to add backwards compatibility
- split lengthscales
-- merged!
- MoG model
-- keep open for a few more months
- All others works in progress.

ACIX-Aqua 2 - maybe not?
ACIX-Land - not yet started, should submit

Keep watching:
- Use a pre-defined hierarchical file format structure (or filesystem read) as basis for a new LUT

Nimrod starting on MODTRAN updates and universal Hierarchical File Format - starting with a dev plan

# 2023/03/20

Agenda:

PRs:
- ray
-- patch fixes to previous ray wrapper
- zenodo json file
-- can add creators and contributors
-- action Phil - flush out the full list of authors
-- Contribution requirement: submission of a PR, starting with 2.0
- setup changes
-- adds subcommands: isofit apply_oe normal parameters
-- requires switch from argparse to click
-- additional options for developer vs not developer
-- could add the documentation installation requirements to the developer
- dcgm surface
-- needs testing
-- needs one hookup between surface_model parameter in apply_oe and the expected NN model
- atm seperation
-- needs a test for one atm and one sigma
- multisurface
- hashing covariance
-- worth pursuing...seeing somewhere between 50% and 100%.
-- Niklas to implement

- Extension for ACIX-Aqua 2 week extension

Actions:
- Use a pre-defined hierarchical file format structure (or filesystem read) as basis for a new LUT


# 2023/03/13

Agenda:

PRs:
- PRISMA data format
- Ray debug mode
- PyPi auto merge
- Various atmosphere length-scale interpolation
- setup changes (draft).  Replace setup.py with pyproject.toml and .cfg (more modern practice)
- dcgm - work to go.  _pb, consider h5, but pb still encapsulates.  Work to go - hook up to apply_oe
- multisurface_oe - improvements coming

General topics:

- best way to cite isofit
-- json config for our current zenodo???
-- JOSS submission
-- define an author list, and author criteria
- update the header information for what / how were things run 
-- Low hanging fruit: Add isofit version to description
-- tracking config, tracking apply_oe or macroconfig_oe?











# 2023/02/27

Agenda:

PRs: 
- Draft PR for ray module (should be pending this week).  Allows you to turn off ray completely to debug / profile.  Profiling example is also updated w/ this PR.
- PyPi webhooks are in, needs a merge.
- Hashing covariance - waiting till profiling example is up to do this.

- ACIX (aqua)
  * Late start, but data download and conversion in progress.
- David walk on
  * Early SMODE results built off the current codebase.  Adding in skyglint (in additional to water glint). Using OE (apply_oe).
- Alberto DSWG moving forward!
  * Might just be able to load into memory.
  * Inherit from surface.py, use multicomponent_surface as a template, dcgm_surface.py

# 2023/02/13

Agenda:
PRs:
- multisurface_updates are merged
- Docker image now has ARM64 and AMD64 hosted on dockerhub
- Work on hashing covariance
   - possible solution identified, see the open PR for details.
- Contributing.rst (add Regina and Nimrod to regular contributors).
- Examples are underway
- Auto release is ready (pending webhooks from Phil)

isofit organization - converted!
- Phil will update repo ownership as necessary
- Phil will do Dockerhub open-source enrollment

Brief comments on ACIX
 - the data are in the wrong format, and L1b data is insufficient, but it can work with pre-runs.

# 2023/02/06

dev branch exists
- Still want to review, but we can be a little faster to try things out
- TODO: webhooks for auto release.  Niklas as pypi auto upload set up, we just need to add keys on github secrets (Niklas + Phil)

Docker:
- isofit organization has to happen first
- Dockerhub id come into place (https://www.docker.com/community/open-source/application/)
- Migrate from James' docker instance to the isofit one / update documentation

PRs:
- Black is merged in
- multisurface_oe is about to go in (still in conflict resolution)
- Docker PR is merged in!  Docker image exists, CI/CD dev underway (will make CI/CD faster)
- Profiling PR blocked by multisurface_oe

Ray issue:
- uses GRPCio, which broke from a new version.  GRPCio folks pulled their latest, and new version is coming
- ray dashboard issues that Bryce reported were also caused by this
- no action needed on our side


ACIX / NEON
- Data are now in hand, still need to doe something with them


From last week:

Using 3-phases of water fitting for initial guess
- use a straight 3-phases of water fit....should we use?
- what's the initial guess for the initial guess?
- need to investigate some comparisons

Jouni/Nimrod - expanded LUT generation going (for the GPR emulators)
- Random sampling global LUT, using MLOS and multiple cases (big chn files, ~ 50 MB).
- Thinking about RTM emulator error in terms of instrument NEdL
- Planning to stick to high spectral resolution input space

Older open PRs (backburner)

Slack space is migrating!  We have officially deprecated the old channel.

## 2023/01/30

PRs:
- Docker - merged!
	- Dockerhub - looking into joining the docker open source program so images can get autobuilt and hosted
	- Longer term: rewrite CI/CD to use this new image
- CI/CD - merged!
	- chunk scenes aren’t active
	- upping segmentation as a solution: James
	- multisurface_oe.py
		- ready to go (pending checks complete)!
		- Deprecation notice is in.  Cube examples are in.
	- Profiling - needs a little file cleanup
- finish uploading the small/medium chunks as independent: Phil
- Black
	- Pending the above!

Change from master / current-release to dev / main
Eventually build hooks to autorelease from main

Migrate these notes to the wiki

ACIX III Cubes are ready for examination (/intro to ACIX):
Data is ready!
Punch go: Phil
Phil double check notes / with Georgia on whether we get to correct prisma as well
NEON Cubes are ready for examination (/intro to NEON needs):
Multiple angles, tarp reflectances

EMULATOR_PATH that’s used in the .sh file
This is annoying.  It’s in the example only.  Let’s change it!
Requires an update to zenodo.  Handled w/ Phil’s changes to zenodo.

From Last week:
Using 3-phases of water fitting for initial guess
Alberto - expanding datasets
Jouni/Nimrod - expanded LUT generation going
Older open PRs (backburner)
