Pre-check:
- [ ] Disable GitHub bot in `#quotient` before proceeding
- [ ] There are no pending issues in the Roadmap for this release (if there are, move them away or close them)
- [ ] (If API/ABI breakage is allowed) Check out the latest matrix-spec and `make update-api`
  - [ ] If there are changes, review/commit/push them
* Check the latest branch/commit:
  - [ ] in the repo
  - [ ] GitHub Actions: [![libQuotient:GHA](https://github.com/quotient-im/libQuotient/workflows/CI/badge.svg?branch=dev)](https://github.com/quotient-im/libQuotient/actions?query=branch%3Adev)
- [ ] Check the version number in `CMakeLists.txt`
- [ ] Rebuild (from scratch) quotest and run it locally
* Check that the documentation is up to date
  - [ ] README.md
  - [ ] CONTRIBUTING.md
  - [ ] SECURITY.md

Actions:
- [ ] Go to the [Releases page](/quotient-im/libQuotient/releases) and make a draft for release notes:
  - [ ] Thank all contributors whose commits landed in this release
  - [ ] Describe all notable fixes/enhancements/API breakage
- [ ] `git commit && git push`, if not yet
* Finalise the release at GitHub:
  - [ ] Fill in the tag
  - [ ] Publish release notes
- [ ] Update the topic in #quotient
- [ ] Post a TWIM update

Post-check:
- [ ] Open the release page in Incognito/Privacy mode; check:
  - [ ] the version (should be "Version ###")
  - [ ] the Git tag (should be "N.M.L", NOT "N.M")
- [ ] Enable GitHub bot in `#quotient`

- [ ] Congratulate everyone and have a drink :)