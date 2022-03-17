# Remeshing

[[Remeshing.png]]

Geogram has a remesher for smooth surface, well adapted to
post-process the output of [reconstructions](https://github.com/BrunoLevy/geogram/wiki/Reconstruction).
It is implemented in [geogram/mesh/mesh_remesh.h](https://brunolevy.github.io/geogram/mesh__remesh_8h.html).

_If you want to know the gritty details:_ The algorithm is based on the notion of Centroidal Voronoi
Tesselation, that optimizes the placement of a set of points on a
surface in such a way that it minimizes a certain objective function
(called the quantization noise power) [1,2]. The algorithm in Geogram is based on
a Newton solver, that exploits the C2 smoothness of the objective
function [3,4]. The anisotropic mesher works in 6D, and obtains an
anisotropic 3D mesh as the projection of a 6D anisotropic one [5,6].
It exploits the "security radius" theorem [6], that lets one obtain a
restricted Voronoi diagram without needing to compute a full
Delaunay triangulation (which would be prohibitive in 6D !).

Isotropic remeshing (with equilateral triangles)
------------------------------------------------

The simplest form of the algorithm produces an isotropic mesh
(with mostly equilateral triangles) from the input mesh:

```c++
   Mesh remesh;
   GEO::remesh_smooth(mesh, remesh, nb_points);
```
where `nb_points` corresponds to the desired number of points
in the remesh. The result is shown in the first column of the
figure at the beginning of this page.

One can use an attribute to steer the density of the mesh. If
an `Attribute<double>` named `"weight"` is attached to the
vertices of the mesh, then it will be taken into account. 

A natural choice is the so-called "Local Feature Size" (LFS),
that measures both the curvature and the thickness of the shape.
It can be computed by the [LocalFeatureSize](https://brunolevy.github.io/geogram/classGEO_1_1LocalFeatureSize.html) class
and with the `compute_sizing_field()` utility function in
[geogram/mesh/mesh_geometry.h](https://brunolevy.github.io/geogram/mesh__geometry_8h.html).

```c++
  compute_sizing_field(mesh, factor);
```
where `factor` is the exponent applied to LFS. The effect is shown in the figure (top of this page).

Instead of calling `compute_sizing_field()`, one can use instead his own attribute to steer mesh
density, as follows:
```c++
   Attribute<double> weight (mesh.vertices.attributes(), "weight");
   for(index_t v: mesh.vertices) {
      weight[v] = ...;
   }
```

Anisotropic remeshing (with curvature-adapted triangles)
--------------------------------------------------------

For anisotropic meshing, one needs to prepare the input mesh as follows:

```c++
   compute_normals(mesh);
   simple_Laplacian_smooth(mesh, nb_iter, true); // true: smooth normals
   set_anisotropy(mesh, anisotropy*0.02);
```
- the first step computes the normal to the vertices, and appends them to the
   coordinates of the vertices. Each vertex has then `x,y,z,nx,ny,nz`
- the second step smooths the normal coordinates. Doing so is important if
   the mesh is very irregular, as for instance meshes obtained from
   surface reconstruction
- the third step scales the coordinates of the normal with an `anisotropy`
   factor. The effect is shown on the second row of the figure.

One then calls `GEO::remesh_smooth(mesh, remesh, nb_points)` to remesh the surface.

Scan2FEA
--------

[[Scan2FEA.png]]

Geogram's anisotropic remeshing can be used to process scanned mesh
for finite element analysis. Left image: scanned mesh, from
[ARTEC](https://www.artec3d.com/). Center image: anisotropic remesh. 
Right image: tetrahedral meshing with 
[tetgen](https://wias-berlin.de/software/index.jsp?id=TetGen&lang=1) 
and property interpolated on the tetrahedra.



References
----------

[1] _Least squares quantization in PCM_, Stuart Lloyd, 1982, [IEEE
   Transactions on Information Theory](https://ieeexplore.ieee.org/document/1056489), 1982

[2] _Centroidal Voronoi Tessellations: Applications and Algorithms_, Qiang Du, Vance Faber and Max Gunzburger, SIAM review, 1999
    [PDF](http://www.personal.psu.edu/staff/q/u/qud2/Res/Pre/dfg99sirv.pdf)

[3] _On centroidal voronoi tessellation - energy smoothness and fast computation_, Yang Liu, Wenping Wang, Bruno Lévy, Feng Sun, Dong-Ming
   Yan, Lin Lu and Chenglei Yang, [ACM Transactions on Graphics](https://dl.acm.org/doi/10.1145/1559755.1559758), 2009
   [HAL](https://hal.inria.fr/inria-00547936)

[4] _Isotropic Remeshing with Fast and Exact Computation of Restricted Voronoi Diagram_, Dong-Ming Yan, Bruno Lévy, Yang Liu, Feng Sun and Wenping Wang,
   [Computer Graphics Forum](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2009.01521.x), 2009, [HAL](https://hal.inria.fr/inria-00547790/)

[5] _Anisotropic and feature sensitive triangular remeshing using normal lifting_, Vincent Nivoliers, Bruno Lévy and Christophe Geuzaine, 
   [Journal of Computational and Applied Mathematics](https://dl.acm.org/doi/10.1016/j.cam.2015.01.041), 2015, [HAL](https://hal.inria.fr/hal-01202738/)

[6] _Variational Anisotropic Surface Meshing with Voronoi Parallel Linear Enumeration_, Bruno Lévy, Nicolas Bonneel, 
     [IMR](https://link.springer.com/chapter/10.1007/978-3-642-33573-0_21), 2012, [HAL](https://hal.inria.fr/hal-00804558v1)
