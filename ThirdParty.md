# Third party libraries used by geogram

System
------
- [LUA](https://www.lua.org), [license(MIT)](https://www.lua.org/license.html)
    The LUA programming language.
- [zlib](https://zlib.net), [license](https://zlib.net/zlib_license.html)
    Compression library.

File formats
------------
- [LM7](https://github.com/LoicMarechal/libMeshb), [license(MIT)](https://github.com/LoicMarechal/libMeshb/blob/master/LICENSE.txt),
     support for `.mesh`,`.meshb` mesh file formats.
- [rply](https://w3.impa.br/~diego/software/rply/), [license(MIT)](https://opensource.org/licenses/mit-license.html),
     suppport for `.ply` mesh file format.
- [stb_image](https://github.com/nothings/stb), [license(MIT)](https://github.com/nothings/stb/blob/master/LICENSE),
     support for `.png`, `.jpeg`, `.rga` and `.bmp` image file formats.

Geometry
--------
- [triangle (optional)](https://www.cs.cmu.edu/~quake/triangle.html), license: _"Although Triangle is freely available, it is copyrighted by the author and may not be sold or included in commercial products without a license"_ 2D constrained Delaunay tiangulation.
- [tetgen (optional)](https://wias-berlin.de/software/index.jsp?id=TetGen&lang=1), [license (GNU Affero)](https://wias-berlin.de/software/tetgen/FAQ-license.jsp), 3D constrained Delaunay triangulation.
- [xatlas](https://github.com/jpcy/xatlas), [license(MIT)](https://github.com/jpcy/xatlas/blob/master/LICENSE),
   Texture atlas packing.
- [Poisson reconstruction](https://github.com/mkazhdan/PoissonRecon), [license(MIT)](https://github.com/mkazhdan/PoissonRecon/blob/master/LICENSE),
   Surface reconstruction from pointset.

Numerics
--------
- [HLBFGS](https://xueyuhanlang.github.io/software/HLBFGS/), Non-linear solver.
- [F2C](https://www.netlib.org/f2c/)
- [CBLAS](https://www.netlib.org/clapack/)
- [CLAPACK](https://www.netlib.org/clapack/)
- [SUPERLU](https://github.com/xiaoyeli/superlu), [license](https://github.com/xiaoyeli/superlu/blob/master/License.txt)
- [ARPACK](https://www.caam.rice.edu/software/ARPACK/), [license(BSD)](https://www.caam.rice.edu/software/ARPACK/RiceBSD.txt#LICENSE),
  Eigen Solver
- [amgcl](https://github.com/ddemidov/amgcl), [license(MIT)](https://github.com/ddemidov/amgcl/blob/master/LICENSE.md),
  Algebraic Multigrid Solver

Graphics and GUI
----------------
- [Dear ImGui](https://github.com/ocornut/imgui), [license(MIT)](https://github.com/ocornut/imgui/blob/master/LICENSE.txt),
   The bloat-free Graphic User Interface.
- [ImGuiColorTextEdit](https://github.com/BalazsJako/ImGuiColorTextEdit),
     [license(MIT)](https://github.com/BalazsJako/ImGuiColorTextEdit/blob/master/LICENSE),
     A text editor for Dear ImGui.
- [ImOGuizmo](https://github.com/fknfilewalker/imoguizmo) [license(MIT)](https://github.com/fknfilewalker/imoguizmo/blob/main/LICENSE) 3D rotation gizmo.
- [imgui-lua-bindings](https://github.com/patrickriordan/imgui_lua_bindings),  [license](https://github.com/patrickriordan/imgui_lua_bindings#License)
   Glue to be able to call Dear Imgui functions from LUA.
- [GLFW](https://www.glfw.org/), [license(zlib/libpng)](https://www.glfw.org/license.html),
   Multi-platform library (Linux/Mac/Windows) to create windows.
- [glad](https://github.com/Dav1dde/glad), [license(MIT)](https://github.com/Dav1dde/glad/blob/master/LICENSE),
   OpenGL loader generator.

Fonts
-----
- [cousine regular](https://fonts.google.com/specimen/Cousine), License: SIL Open Font License, Version 1.1
- [roboto medium](https://fonts.google.com/specimen/Roboto), License: Apache License 2.0
- [fa_brands, fa_regular, fa_solid](https://fontawesome.com/)
