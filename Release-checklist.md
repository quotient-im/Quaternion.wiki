Pre-check:
- [ ] There are no pending issues in the Roadmap for this release (if there are, move them away or close them)
- [ ] Check the latest branch/commit:
  - [ ] in the Quaternion repo
  - [ ] in libqmc (mind `super-project-pointer`)
  - [ ] Travis CI: [![Quaternion-master@Travis](https://img.shields.io/travis/QMatrixClient/Quaternion/master.svg)](https://travis-ci.org/QMatrixClient/Quaternion/branches);
  - [ ] AppVeyor CI: [![Quaternion-master@AppVeyor](https://img.shields.io/appveyor/ci/QMatrixClient/quaternion/master.svg?logo=appveyor)](https://ci.appveyor.com/project/QMatrixClient/quaternion).

Actions:
- [ ] Update the version number in `main.cpp`
- [ ] Rebuild and smoke-test the application
- Except micro releases:
  - [ ] Make/ask to make a screenshot highlighting new features
  - [ ] Add a screenshot to the gallery and update it in the source tree
- [ ] Check that contents of README.md and BUILDING.md are up-to-date
- [ ] Go to the [Releases page](https://github.com/QMatrixClient/Quaternion/releases) and make a draft for release notes:
  - [ ] Thank all contributors whose commits landed in this release
  - [ ] Describe all notable fixes/enhancements
- [ ] Add a release record to `linux/com.github.quaternion.appdata.xml`
- [ ] `git commit && git push`
- [ ] Prepare Windows binaries:
  - [ ] Download built archives from AppVeyor
  - [ ] Open each archive and delete unneeded Qt parts from it (FIXME: it should be done in `.appveyor.yaml`)
  - [ ] Rename the archives to quaternion_windows_##bit.zip
  - [ ] Upload the archives
- [ ] Finalise the release at GitHub:
  - [ ] Fill in the tag ("v###")
  - [ ] Publish release notes
  - [ ] Update the [Releases Wiki page](../wiki/Releases)
- [ ] Update the topic in #quaternion
- [ ] Update [AppVeyor project settings](https://ci.appveyor.com/project/QMatrixClient/quaternion/settings):
  - [ ] Update the build version format with the next planned version or `<current version>.git-master-${build}`
  - [ ] Reset the build counter to 1

Post-check:
- [ ] Open the release page in Incognito/Privacy mode; check:
  - [ ] the version (should be "Version ###");
  - [ ] the Git tag (should be "v###");
  - [ ] the screenshot;
  - [ ] download both Windows archives, unpack and smoke-test.

- [ ] Congratulate everyone and have a drink :)