Pre-check:
- [ ] There are no pending issues in the Roadmap for this release (if there are, move them away or close them)
- [ ] Check the latest branch/commit:
  - [ ] in the Quaternion repo
  - [ ] in libqmc (mind `super-project-pointer`)
  - [ ] Travis CI: [![Quaternion-master@Travis](https://img.shields.io/travis/QMatrixClient/Quaternion/master.svg)](https://travis-ci.org/QMatrixClient/Quaternion/branches);
  - [ ] AppVeyor CI: [![Quaternion-master@AppVeyor](https://img.shields.io/appveyor/ci/QMatrixClient/quaternion/master.svg?logo=appveyor)](https://ci.appveyor.com/project/QMatrixClient/quaternion).

Actions:
- [ ] Update the version number in `main.cpp`
- [ ] Update the dependent library version in `CMakeLists.txt`
- [ ] Rebuild and smoke-test the application
  - [ ] Building should not change `quaternion_en.ts`; if it does, review, commit and push the changes before proceeding
- [ ] Run Clang-Tidy/Clazy analysis in Qt Creator
- Except micro releases:
  - [ ] Make/ask to make a screenshot highlighting new features
  - [ ] Add a screenshot to the gallery and update it in the source tree
- [ ] Check that contents of README.md and BUILDING.md are up-to-date
- [ ] Go to the [Releases page](https://github.com/QMatrixClient/Quaternion/releases) and make a draft for release notes:
  - [ ] Thank all contributors whose commits landed in this release
  - [ ] Describe all notable fixes/enhancements
- [ ] Add a release record to `linux/com.github.quaternion.appdata.xml`
- [ ] `git commit && git push`
- [ ] Prepare the Windows package:
  - [ ] Download the built archive from AppVeyor
  - [ ] Unpack and smoke-test
  - [ ] Attach the archive to the GitHub release
- [ ] Finalise the release at GitHub:
  - [ ] Fill in the tag (plain version, no more leading `v`/`rc`)
  - [ ] Publish release notes
  - [ ] Update the [Releases Wiki page](../wiki/Releases)
- [ ] Update the topic in #quaternion
- [ ] Add '+git' to the version number in 'main.cpp'
- [ ] `git commit && git push`
- [ ] Update [Flathub repo](https://github.com/flathub/com.github.quaternion)

Post-check:
- [ ] Open the release page in Incognito/Privacy mode; check:
  - [ ] the version (should be "Version ###")
  - [ ] the Git tag
  - [ ] the screenshot
  - [ ] download both Windows archives, unpack and smoke-test

- [ ] Congratulate everyone and have a drink :)