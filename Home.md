# Geogram documentation

[[https://github.com/BrunoLevy/geogram/wiki/geogram_banner_2026_3.png]]

Geogram is a programming library with geometric algorithms. It has
geometry-processing functionalities (reconstruction, parameterization,
remeshing, boolean operations...). It also has lower-level algorithm (Delaunay/Voronoi,
geometric search, solving linear systems...). See the list of mini-tutorials
[below](https://github.com/BrunoLevy/geogram/wiki#mini-tutorials-and-example-programs).

Geogram received the [Symposium on Geometry Processing Software Award](http://awards.geometryprocessing.org/)
in 2023.

*History* Geogram is the result of a sustained development effort that started
in Y2K (Bruno's post-doc in Stanford). It contains the main results in
Geometry Processing from the former ALICE Inria project (2004-2018),
that is, more than 30 research articles published in ACM SIGGRAPH,
ACM Transactions on Graphics, Symposium on Geometry Processing
and Eurographics, all these results maintained and reproducible, and
some of them used in industrial products. Geogram was supported by two grants from the
European Research Council (ERC): GOODSHAPE and VORPALINE, and two
Exploratory Action grants from Inria (AeX): EXPLORAGRAM and COSMOGRAM
(the latter still active), pushing the limits of Geogram to large-scale
computational physics and Optimal Transport, in the frame of the
PARMA Inria project.


[Geogram project on github](https://github.com/BrunoLevy/geogram)

Compiling
---------
  - [Instructions for Linux](compiling_Linux)
  - [Instructions for Windows](compiling_Windows)
  - [Instructions for OS/X](compiling_MacOS)
  - [Instructions for Android](https://github.com/BrunoLevy/geogram.android#geogramandroid)
  - [Instructions for MingW/plain Makefile](compiling_Makefile)
  - [Instructions for Emscripten](compiling_Emscripten)

Get started (use geogram in your own project)
---------------------------------------------
  - Sebastien Mestrallet wrote a nice tutorial [here](https://github.com/LIHPC-Computational-Geometry/geogram-boilerplate), with a template to create your own geogram application (command line or graphic user interface).

Releases
--------
   - [Latest release](https://github.com/BrunoLevy/geogram/releases)

Programmer's reference manual
-----------------------------
  - [All classes and functions](https://brunolevy.github.io/geogram/)

Language bindings
-----------------
  - Python, Node.js, WebAssembly, TypeScript and Lua: [Rosetta geogram](https://github.com/rosetta-bindings/geogram-rosetta)
  - Python, Lua: [pyGeogram](https://github.com/BrunoLevy/pygeogram)
  - [Julia] (https://github.com/COMODO-research/Geogram.jl)
  - [Rust (predicates)](https://crates.io/crates/geogram_predicates)

Mini tutorials and example programs
-----------------------------------

[[https://github.com/BrunoLevy/geogram/wiki/geogram_banner.gif]]

  - User documentation
     - [Vorpaview mesh viewer](Vorpaview)
  - The geometry processing pipeline
     - [Overview](Pipeline)
     - [Surface reconstruction from pointset](Reconstruction)
     - [Remeshing](Remeshing)
     - [Parameterization and texturing](Texturing)
  - Geometric algorithms and data structures
     - [2D Delaunay triangulations](Delaunay2D)
     - [3D Delaunay triangulations](Delaunay3D)
     - [Mesh data structure](Mesh)
     - [Intersections and boolean operations](BooleanOps)
     - [Constructing Solid Geometry](CSG)
     - [Raytracing, Ambient Occlusion and AABBs](Raytrace)
     - [Manifold Harmonics](ManifoldHarmonics)
  - Technicalities
     - [OpenNL: Solving linear systems](OpenNL)
     - [Exact numbers and exact predicates](Exact)
     - [GLUP: 3D Graphics without the headache](GLUP)
     - [Developping an application with a GUI](Applications)
     - [DevOps](DevOps)

References
----------
 - [Projects and publications with geogram](Publications)
 - [Third-party libraries](ThirdParty)
 - [Keynote Eurographics presentation on geogram](https://fr.slideshare.net/BrunoLevy4/the-joy-of-computer-graphics-programming).
 - [Graphite](https://github.com/BrunoLevy/GraphiteThree), an experimental 3D modeler built around geogram.


How does it compare to other geometry-processing libraries ?
------------------------------------------------------------

See [FAQ](FAQ)

Data
----

[Links to 3D shapes repositories](https://github.com/BrunoLevy/GraphiteThree/wiki/Data)
