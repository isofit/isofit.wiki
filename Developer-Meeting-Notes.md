This will serve as an archive for regular develop meeting notes - contact @pgbrodrick to join the meetings.

## 2022/01/30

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
