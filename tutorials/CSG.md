# Constructive Solid Geometry

[[openscad_examples.png]]

Geogram's CSG subsystem is implemented in
[geogram/mesh/mesh_CSG.h](https://brunolevy.github.io/geogram/mesh__CSG_8h.html). The main
class is the [CSGBuilder](https://brunolevy.github.io/geogram/classGEO_1_1CSGBuilder.html). It applies
boolean operations to a set of meshes, with an API made compatible with [OpenSCAD](https://openscad.org/)'s `.csg` file format. OpenSCAD is a 3D modeler with a programming language that lets you create
objects using basic primitives (spheres, boxes, ...), geometric transforms and boolean operations to
combine them. OpenSCAD supports two file formats:
- `.scad`, which is its native file format, with all the constructs of the programming language (for loops, conditional statements, functions, modules ...)
- `.csg`, which is a file format with only a CSG tree (primitives, transforms and boolean operations).

Geogram's CSGBuilder follows (as closely as possible) OpenSCAD's `.csg` file format.



The optional `geogramplus` expansion package
--------------------------------------------

To gain more speed and more robustness in the extreme cases, read about [GeogramPlus](GeogramPlus).
