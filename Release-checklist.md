To be done by maintainers before each release:

- The target commit for the release has passed the CI;
- Version number in `ParameterMgr.h` is correct/aligned with the upcoming release number;
- Quality Assurance:
  - [Static Analysis](https://scan.coverity.com/projects/4107) has been run and shows no regression;
  - [Code Coverage](https://coveralls.io/github/01org/parameter-framework) is comparable or better than the previous release;
- The release note is complete and ready to be published.

Right after each release:

- Update the compatibility matrix of [ALSA](https://github.com/01org/parameter-framework-plugins-alsa/wiki/Compatibility-Matrix) and [FileSystem](https://github.com/01org/parameter-framework-plugins-filesystem/wiki#compatibility-matrix) plugins.
- Update the doxygen: run `make doc` and put the results in the `gh-pages` branch (TODO: give a more complete explanation).