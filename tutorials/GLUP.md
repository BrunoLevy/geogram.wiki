# GLUP: eye candy made easy !

Introduction
------------

To display things, one needs to talk to the graphic board (GPU)
through an API (OpenGL, Vulkan, DirectX, Metal). In the
early days of consumers graphics (1990's, 2000's), these APIs
could only do basic things (draw points, segments, triangles,
with optional color interpolation and texture mapping), whereas
modern GPUs can be fully programmed using their own language
(shaders). A drawback of this situation is that doing a
_simple thing_ (such as drawing a couple of triangles) has became 
_very complicated_ as compared to what it was in the early days.
This evolution occured between OpenGL 2.x (that has the so-called
"fixed functionality pipeline) and OpenGL 3.x (that declared it
deprecated, and finally removed it). For this reason, Geogram
comprises GLUP, an API very similar to OpenGL 2.x, implemented
under the hood with OpenGL 3.x (with shaders and buffer objects). 
It makes it possible to draw points, segments and triangles with
easy-to-use calls, like in the early days. In addition, it has
volumetric primitives that did not exist in OpenGL 2.x 
(raytraced spheres, tetrahedra, hexahedra, pyramids, prisms) and advanced clipping
modes that let you display the interior of the volumetric 
primitives with optional interpolated colors and texture mapping.
It has other features that did not exist in the early days, such
as automatic normals in flat shading, automatic
mesh outline, normal mapping and indirect texture mapping.

The GLUP API
------------

GLUP is part of the `geogram_gfx` library, that contains
both GLUP and the GUI (based on Dear ImGUI). All the API
functions of GLUP are declared in
[geogram_gfx/GLUP/GLUP.h](https://github.com/BrunoLevy/geogram/blob/main/src/lib/geogram_gfx/GLUP/GLUP.h).
Somebody familiar with OpenGL 2.x will immediately feel "at home"
there. 

GLUP primitives in Immediate mode 
---------------------------------

Immediate mode is the easiest way of drawing things with GLUP (but not
the most efficient). It works as follows:

```c++
glupBegin(PRIMITIVE);
    glupVertex...(...);
    glupVertex...(...);
    ...
    glupVertex...(...);    
glupEnd();
```

where `PRIMITIVE` is one of `GLUP_POINTS`, `GLUP_LINES`,
`GLUP_TRIANGLES`, `GLUP_QUADS` (that work like their OpenGL 2.x
counterparts) and the new volumetric primitives 
`GLUP_TETRAHEDRA`, `GLUP_HEXAHEDRA`, `GLUP_PRISMS`, `GLUP_PYRAMIDS`,
`GLUP_CONNECTORS` and `GLUP_SPHERES`.

Vertices will be grouped to form the primitives (2 vertices for each
segment, 3 vertices for each triangle...).


Like in OpenGL 2.x, there are several variants of the
`glupVertex[suffix]()` function, where `[suffix]` indicates the 
number of specified coordinates (`1`,`2`,`3` or `4`), the type of the coordinates 
(`f` for float, `d` for double), and whether coordinates are passed as individual parameters
(default) or passed through a pointer (`v`). In addition, there are
overloads for `vec2`,`vec3` and `vec4` (no suffix). 

The [demo_GLUP program](https://github.com/BrunoLevy/geogram/blob/main/src/examples/graphics/demo_GLUP/main.cpp)
demonstrates the different primitives. One may also refer to the
[Delaunay2d](https://github.com/BrunoLevy/geogram/wiki/Delaunay2D) and 
[Delaunay3d](https://github.com/BrunoLevy/geogram/wiki/Delaunay3D)
tutorials for simple examples. Using GLUP, it is reasonably easy to
port old programs, as we did for this [sphere eversion demo](https://github.com/BrunoLevy/geogram/wiki/Delaunay2D).

GLUP vertex attributes
----------------------

Vertices can be "decorated" with attributes (colors, texture
coordinates, normals). The attributes to be used can be specified
through:
```c++
    glupEnable(GLUPtoggle toggle);
    glupDisable(GLUPtoggle toggle);
```
where `toggle` can be one of `GLUP_VERTEX_COLORS`, `GLUP_TEXTURING`, `GLUP_VERTEX_NORMALS`
(there are other toggles that we will see later).

Vertex attributes can be specified through `glupColor...()`,
`glupTexCoord...()` and `glupNormal...()` (with the same variants as
`glupVertex...()` depending on the number and type of the components).
They need to be specified _before_ calling `glupVertex...()` (that
keeps the latest specified attributes). 

GLUP toggles
------------

|  Toggle                   | Description                               |
|---------------------------|-------------------------------------------|
|`GLUP_LIGHTING`            | Lighting (one directional light only)     |
|`GLUP_VERTEX_COLORS`       | Per vertex colors, interpolated (Gouraud) |
|`GLUP_TEXTURING`           | Per vertex texture coordinates            |
|`GLUP_DRAW_MESH`           | Automatic mesh outline                    |
|`GLUP_CLIPPING`            | Clipping (one clipping plane only)        |
|`GLUP_INDIRECT_TEXTURING`  | Use texel value as index in a 1D texture  |
|`GLUP_VERTEX_NORMALS`      | Per vertex normals, interpolated (Phong)  |
|`GLUP_PICKING`             | Generate primitive IDs instead of colors  |
|`GLUP_ALPHA_DISCARD`       | Discard fragment if alpha != 1.0          |
|`GLUP_NORMAL_MAPPING`      | Use texel value as normals                |

Lighting
--------
In GLUP, there is a single vector light source, that can be manipulated 
through the following function:
```c++
  void GLUP_API glupLightVector3f(GLUPfloat x, GLUPfloat y, GLUPfloat z);
```
In flat shading mode (that is, `GLUP_VERTEX_NORMALS` not enabled), there 
is no need of specifying vertex normals, GLUP automatically computes facet
normals and uses them for shading. Under the hood, it is done by the shaders.

Clipping
--------

The clipping plane equation can be specified using the following function:
```c++
    void GLUP_API glupClipPlane(const GLUPdouble* eqn);
```
where `eqn` is an array with the four coefficients `a`,`b`,`c`,`d` of the
clipping plane `ax+by+cz+d=0`. 

_Advanced_ It behaves like its OpenGL 2.x counterpart
(that is, the specified plane equation is pre-multiplied by the inverse 
 of the current modelview matrix before being stored in the state).

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/Vorpaview_clip_mode.png]]

For volumetric primitives, one can specify different clipping modes using:
```c++
    void GLUP_API glupClipMode(GLUPclipMode mode);
```
The effect of the different modes in the table below is shown in the figure above.

| clip mode                    | Description                                       |
|------------------------------|---------------------------------------------------| 
| `GLUP_CLIP_STANDARD`         | (standard OpenGL) just clip the facets            |
| `GLUP_CLIP_WHOLE_CELLS`      | display all cells straddling and below clip plane |
| `GLUP_CLIP_STRADDLING_CELLS` | display only cells that straddle the clip plane   |
| `GLUP_CLIP_CELLS`            | display intersection between cells and clip plane |


Texturing
---------


_WIP_