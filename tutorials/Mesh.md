# Mesh data structure and attributes

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/Mesh.png]]

Geogram as a general-purpose mesh data structure, that can represent
surfacic and volumetric meshes, with triangles or polygonal facets for
the surfacic part, and with tetrahedra, hexahedra, prisms and pyramids
for the volumetric part. It is implemented in the class `Mesh`, declared
in [geogram/mesh/mesh.h](https://github.com/BrunoLevy/geogram/blob/main/src/lib/geogram/mesh/mesh.h).

Loading and saving a mesh
-------------------------

Functions to load and save meshes are declared in [geogram/mesh/mesh_io.h](https://github.com/BrunoLevy/geogram/blob/main/src/lib/geogram/mesh/mesh_io.h):

```c++
   bool mesh_load(
        const std::string& filename, Mesh& M,
        const MeshIOFlags& ioflags = MeshIOFlags
   );

   bool mesh_save(
        const Mesh& M, const std::string& filename,
        const MeshIOFlags& ioflags = MeshIOFlags()
   );
```   

where `MeshIOFlags` is a class used to specify which mesh elements
(vertices, edges, facets, volumetric cells) and which attributes to
load/save.

Geogram supports the following mesh file formats:

|extension   | comment                                        |
|------------|------------------------------------------------|
|.obj        | Alias Wavefront file format                    |
|.mesh       | LM5/LM6 Gamma mesh file format (ascii)         |
|.meshb      | LM5/LM6 Gamma mesh file format (binary)        |
|.ply        | ASCII and binary, simple and double precision  |
|.off        | geomview OFF file format                       |
|.stl        | ASCII and binary                               |
|.xyz        | ASCII point cloud                              |
|.pts        | Like .xyz, but each line starts with "v "      |
|.tet        | ASCII file format for hybrid volumetric meshes |
|.geogram    | Native file format, can save attributes        |

It is possible to add your own formats by subclassing the `MeshIOHandler`
class, and using the `geo_register_MeshIOHandler_creator()` macro. One
can refer to the function `mesh_io_initialize()` at the end of 
[geogram/mesh/mesh_io.cpp](https://github.com/BrunoLevy/geogram/blob/main/src/lib/geogram/mesh/mesh_io.cpp) for an example.

Triangulated and polygonal meshes
---------------------------------

In Geogram, meshes are implemented using incidence and adjacency arrays.
- the incidence array stores the facet-to-vertex relations. It can be queried by the function `M.facets.vertex(f,lv)` where `f` is a facet index and `lv` a local vertex index in the facet.
- the adjacency array stores the facet-to-facet relations. It can be queried by the function `M.facets.adjacent(f,le)` where `f` is a facet index and `le` a local edge index in the facet.

For instance, one can iterate on all the vertices of all facets of a triangulated mesh as follows:
```c++
   for(index_t f=0; f<M.facets.nb(); ++f) {
      for(index_t lv=0; lv<3; ++lv) {
         index_t v = M.facets.vertex(f,lv);
         // .. do something with f,v
      }
   }
```

If you want a function that works also on polygonal meshes, it works as follows:
```c++
   for(index_t f=0; f<M.facets.nb(); ++f) {
      for(index_t lv=0; lv<M.facets.nb_vertices(f); ++lv) {
         index_t v = M.facets.vertex(f,lv);
         // .. do something with f,v
      }
   }
```

Internally, a surfacic mesh is stored as a matrix in CRS (Compressed Row Storage) format. It is also possible to traverse it as follows:
```c++
   for(index_t f=0; f<M.facets.nb(); ++f) {
      for(index_t c = M.facets.corners_begin(f);
                  c < M.facets.corners_end(f);
		  ++c
      ) {
         index_t v = M.facet_corners.vertex(c);
         // .. do something with f,v
      }
   }
```
and if you want to know, storage is optimized: for a triangulated
mesh, `corners_begin(f)` is simply `3*f` and `corners_end(f)` is
`3*f+3`. For a mesh with arbitrary polygons, it is stored explicitly.

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/MeshAdjacency.png]]

The `Mesh` data structure also stored facet adjacency information,
that is, for each edge `le` of a facet `f`, one can query the facet
adjacent to `f` along `le` using `M.facets.adjacent(f,le)`. Edges
are numbered as shown in the figure above: the edge `k` connects
vertex `k` to vertex `(k + 1) modulo d` where `d` denotes the number
of vertices of the facet. There is a catch when you work with `Mesh`
and `Delaunay` in the same code: `Delaunay` takes a different
convention: edge `e` is opposite to vertex `e` (right figure). Hence
convention taken for `Mesh` is different (center figure) and is like
that to be compatible with meshes with arbitrary facets (left figure).

Tetrahedralized and hybrid volumetric meshes
--------------------------------------------

Attributes
----------

Visualizing a mesh with Vorpaview
---------------------------------

_WIP_




