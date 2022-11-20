# DevOps

Wiki
----
- Tutorials, images etc... are stored in the Wiki (to avoid
  storing large binary files in the repository). The Wiki
  is a separate repository (`geogram.wiki`).

Doxygen documentation
---------------------
- The Doxygen documentation is hosted by GitHub Pages.
- GitHub Pages are configured in the "Pages' category of
  project settings. The Source is the "gh-pages" branch,
  root directory. 
- The pages are generated using a manually triggered action
  (`workflow_dispatch`). To push the generated HTML pages
  to the `gh-pages`, it uses `peaceiris/actions-gh-pages@v3`.

Workflows, YAML files
---------------------
Syntax for YAML files is very tricky, tabs versus spaces,
like in Makefiles !
- use [YAML Lint online](http://www.yamllint.com/) before pushing
  workflows.
- In emacs, `<esc> <x> whitespace-mode` to display spaces and tabs 
  differently. Emacs create a tab by default on each newline (there
  is probably a YAML mode for emacs that avoid this but I did not 
  find it...)

Geogram uses the following workflows:
- Build:   builds geogram on Linux,Windows,MacOS on each push and launches test suite
- Nightly: builds geogram on Linux,Windows,MacOS each night (larger number of OS versions)
- Doxygen: (manually triggered) generates the programmer's reference manual and publishes it [here](https://brunolevy.github.io/geogram/)
- Release: (manually triggered) generates Geogram releases (deb, rpm, Geogram PSMs) and publishes them to the latest release.

Things to do when creating a new release
----------------------------------------
1. in `CMakeLists.txt`, `set(VORPALINE_VERSION_RC FALSE)`, commit, push
2. check [continuous integration results](https://github.com/BrunoLevy/geogram/actions/workflows/continuous.yml)
3. create the release [(see howto)](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
4. run [release workflow](https://github.com/BrunoLevy/geogram/actions/workflows/make_release.yml) (generates precompiled Linux packages and PSMs)
5. run [doxygen workflow](https://github.com/BrunoLevy/geogram/actions/workflows/doxygen.yml) (generates programmer's reference manual [here](https://brunolevy.github.io/geogram/))
6. in `CMakeLists.txt`, increment version number and `set(VORPALINE_VERSION_RC TRUE)`
7. For each PSM, update sources, and create new version
8. Graphite:
```
 $ git clone https://github.com/BrunoLevy/GraphiteThree.git
 $ cd geogram
 $ git checkout va.b.c
 $ cd ..
 $ git add geogram
 $ git commit -a
 $ git push
```
