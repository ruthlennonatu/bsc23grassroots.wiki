The semantic version policies on the [semver](https://semver.org) website serve as good guideline for how we should do releases. They highlight these 3 focuses:

* MAJOR version when you make incompatible API changes
* MINOR version when you add functionality in a backward compatible manner
* PATCH version when you make backward compatible bug fixes

This would like:

* 0.1.0 - First pre-release patch
* 0.1.1 - Fixing a bug for the pre-release
* 0.2.0 - Adding a new feature (eg. YouTube shorts)
* 1.0.0 - Full release, no longer compatible with the pre-release 
* 2.0.0 - Changes are so significant that it's a different peace of software 