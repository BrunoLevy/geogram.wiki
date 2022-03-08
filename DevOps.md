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
  differently.

Geogram uses the following workflows:
- Build:   builds geogram on Linux,Windows,MacOS on each push
- Nightly: builds geogram on Linux,Windows,MacOS each night (larger number of OS versions)
- Doxygen: (manually triggered) generates the programmer's reference manual and publishes it [here](https://brunolevy.github.io/geogram/)
- Release: (manually triggered) generates Geogram releases (sources, deb, rpm, Geogram PSMs) and publishes them [here](https://brunolevy.github.io/geogram/Releases/). Note: needs to be started after Doxygen (that clears the entire `gh-pages` site where both Doxygen pages and releases are hosted).