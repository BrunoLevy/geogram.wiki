# Boolean operations and mesh intersection

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/boolean_ops.png]]


Boolean operations
------------------

Geogram has functions to compute accurate intersections between triangulated meshes.
The [`boolean_op`](https://github.com/BrunoLevy/geogram/blob/main/src/examples/geogram/boolean_operations/main.cpp) demo program
loads two meshes, applies a boolean operation to them, and saves the result. It is used as follows:

```
  $ boolean_op operation=union|intersection|difference filename1 filename2 resultfilename
```

The corresponding functions are implemented in [geogram/mesh/mesh_surface_intersection.h](https://brunolevy.github.io/geogram/mesh__surface__intersection_8h.html)
- [mesh_union()](https://brunolevy.github.io/geogram/namespaceGEO.html#aa620f919a909c50496afca315ba17905)
- [mesh_intersection()](https://brunolevy.github.io/geogram/namespaceGEO.html#a5e9bd7ead4bc073fd16b04166b9f8d96)
- [mesh_difference()](https://brunolevy.github.io/geogram/namespaceGEO.html#ad07349e452fdaad5c82cfbec4a5106c5)

Tetrahedral meshing with intersecting surfaces
----------------------------------------------

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/intersect_tetmesh.png]]

The surface mesh intersection algorithm can also be used to tetrahedralize the interior
of a collection of intersecting closed meshes. This operation is a bit different from
the classical boolean operations, since one can optimize how to detect and discard internal
boundary (in contrast with boolean operations that require a more complicated classification
for all the triangles).

The figure shows (from left to right):
- a union of mutually intersecting closed meshes
- a cross-section, revealing many internal boundaries
- the computed intersection, with all internal boundaries removed
- the resulting tetrahedral mesh


The bundled `vorpalite` utility automatically does this pre-processing if the input mesh
has intersections:
```
  $ vorpalite profile=tet inputfilename outputfilename
```

Internally, it uses the following functions:

- [`mesh_repair(M, MESH_REPAIR_DEFAULT, epsilon);`](https://brunolevy.github.io/geogram/namespaceGEO.html#af10149ff831242b94bf3c92ac233111a)
- [`fill_holes(M, max_hole_area);`](https://brunolevy.github.io/geogram/namespaceGEO.html#a0267003812ef890addfcc5d7846bdd99)
- [`MeshSurfaceIntersection intersection(M);`](https://brunolevy.github.io/geogram/classGEO_1_1MeshSurfaceIntersection.html)
- [`intersection.intersect();`](https://brunolevy.github.io/geogram/classGEO_1_1MeshSurfaceIntersection.html#a041c42f490a79c28e307aed5c07d02af)
- [`intersection.remove_internal_shells();`](https://brunolevy.github.io/geogram/classGEO_1_1MeshSurfaceIntersection.html)
- [`mesh_repair(M, MESH_REPAIR_DEFAULT, epsilon);`](https://brunolevy.github.io/geogram/namespaceGEO.html#af10149ff831242b94bf3c92ac233111a)

They are called iteratively until no intersection is found. This is needed for two reasons:
- geogram does not have (yet) a snap-rounding algorithm that ensures that the exact points snapped to double precision do not yield additional intersections.
- tetgen sometimes moves the points and generates additional intersections

A simple [intersect](https://github.com/BrunoLevy/geogram/blob/main/src/examples/geogram/intersect/main.cpp) example program is also provided, used as follows:

```
  $ intersect inputmesh.obj <option1=true|false> .. <optionn=true|false>
```

It demonstrates
several options of the [`MeshSurfaceIntersection`](https://brunolevy.github.io/geogram/classGEO_1_1MeshSurfaceIntersection.html) class,
described below:

| option                        | description                                       | default |
|-------------------------------|---------------------------------------------------|---------|
| verbose                       | display lots of messages                          | on      |
| Delaunay                      | triangulate intersected facets with Delaunay      | on      |
| detect_intersecting_neighbors | also test neigboring triangles for intersection   | on      |
| normalize                     | normalize coord in [0,1] before intersection      | on      |
| remove_internal_shells        | only keep external skin of union                  | off     |
| dry_run (debug)               | do not store intersection, only compute it        | off     |
| monster_threshold=nnn (debug) | save facets that have more than nnn intersections | off     |


Internals
---------

The algorithm is implemented in [MeshSurfaceIntersection::intersect()](https://github.com/BrunoLevy/geogram/blob/36e731790cf9a1c369cd94f9fc59ec1bd400bd50/src/lib/geogram/mesh/mesh_surface_intersection.cpp#L185). It has the following steps:
1. compute the list of candidate triangles, using an [AABB tree](https://brunolevy.github.io/geogram/classGEO_1_1MeshFacetsAABB.html). See also [tutorial on AABBs](Raytrace)
2. compute the exact intersections between each pair of candidate triangles, see [geogram/triangle_intersection.h](https://brunolevy.github.io/geogram/triangle__intersection_8h.html)
3. re-triangulate the triangles that have intersections. This uses [MeshInTriangle](https://brunolevy.github.io/geogram/classGEO_1_1MeshInTriangle.html), a subclass of
the [Constrained 2D Delaunay class](https://brunolevy.github.io/geogram/CDT__2d_8h.html) that creates the new vertices in exact precision and that uses [special predicates](https://brunolevy.github.io/geogram/exact__geometry_8h.html)
  Internally, this uses `vec2E`, `vec3E` (vectors with arbitrary-precision coordinates stored as `expansion_nt`), and `vec2HE`, `vec3HE` (same thing in homogeneous coordinates, which makes it possible to divide coordinates without dividing (one multiplies the homogeneous factor `w` instead).
4. (optional) to implement boolean operations, triangles are sorted around non-manifold edges to indentify the formed 3D region. This is done by
  the [RadialSort](https://brunolevy.github.io/geogram/classGEO_1_1MeshSurfaceIntersection_1_1RadialSort.html) class. 

Robustness
----------
Some meshes, like [this one](https://ten-thousand-models.appspot.com/results.html?q=id%3A%3A996816)
from [Thingi10K](https://ten-thousand-models.appspot.com/) have a huge number degenerate intersections.

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/zoom_on_monster.gif]]
[[https://github.com/BrunoLevy/geogram/wiki/tutorials/DeathTriangleZoom.gif]]

_This specific mesh is a bit special, it has dramatic modeling errors that created a 3D array of triangles
intersecting in three directions, generating N^3 intersections. Although it corresponds to nothing in real
life, it is a good benchmark to test the robustness of the algorithms._


The test base contains also more realistic (though challenging) cases,
[here](https://github.com/BrunoLevy/geogram.data/tree/main/Intersections),
like [this one](https://github.com/BrunoLevy/geogram.data/blob/main/Intersections/three_cylinders.obj)
with many degenerate coplanar triangles:

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/7sins.png]]
[[https://github.com/BrunoLevy/geogram/wiki/tutorials/7sins_tets.png]]

The co-planar regions are coherently triangulated, thanks to the uniqueness of the Delaunay
triangulation. The result can be filled with tetrahedra (in yellow on the second image).
The key is the implementation of the `in_circle` predicate,
[here](https://brunolevy.github.io/geogram/namespaceGEO_1_1PCK.html#af76d10bf2a7382d0d6c2a5c285c26926).


The result looks horrible ! Fortunately, the algorithm can optionally detect and re-triangulate the zones with co-planar triangles, as shown in the Figure below (see [MeshSurfaceIntersection::simplify_coplanar_facets()](https://brunolevy.github.io/geogram/classGEO_1_1MeshSurfaceIntersection.html#a45765838a1cede89b46e0053367a6c65))

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/intersect_simplify.png]]



See also...
-----------
  
- Let's continue the journey with [Constructive Solid Geometry](CSG).
- Want to learn more about how it works ? See [this article](https://arxiv.org/abs/2405.12949).

The optional `geogramplus` expansion package
--------------------------------------------

To gain more speed and more robustness in the extreme cases, read about [GeogramPlus](GeogramPlus).


