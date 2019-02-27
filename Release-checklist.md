Copy-paste the below into a new issue before releasing; close the issue once the checklist is complete.
Pre-check:
- [ ] There are no pending issues in the Roadmap for this release (if there are, move them away or close them)
- [ ] Check the latest branch/commit:
  - [ ] in the repo
  - [ ] Travis CI: [![libQMatrixClient@Travis](https://img.shields.io/travis/QMatrixClient/libQMatrixClient/master.svg)](https://travis-ci.org/QMatrixClient/libQMatrixClient/branches);
  - [ ] AppVeyor CI: [![libQMatrixClient@AppVeyor](https://img.shields.io/appveyor/ci/QMatrixClient/libQMatrixClient/master.svg?logo=appveyor)](https://ci.appveyor.com/project/libQMatrixClient/quaternion).

Actions:
- [ ] Check the version number in `CMakeLists.txt`
- [ ] Rebuild (from scratch) qmc-example and run it locally
- [ ] Check that contents of README.md and CONTRIBUTING.md are up-to-date
- [ ] Go to the [Releases page](https://github.com/QMatrixClient/libQMatrixClient/releases) and make a draft for release notes:
  - [ ] Thank all contributors whose commits landed in this release
  - [ ] Describe all notable fixes/enhancements/API breakage
- [ ] `git commit && git push`
- [ ] Finalise the release at GitHub:
  - [ ] Fill in the tag
  - [ ] Publish release notes
- [ ] Update the topic in #quaternion

Post-check:
- [ ] Open the release page in Incognito/Privacy mode; check:
  - [ ] the version (should be "Version ###");
  - [ ] the Git tag (should be "N.M.L", NOT "N.M");

- [ ] Congratulate everyone and have a drink :)