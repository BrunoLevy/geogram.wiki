# Remeshing

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/Remeshing.png]]

Geogram has a remesher for smooth surface, well adapted to
post-process the output of [reconstructions](https://github.com/BrunoLevy/geogram/wiki/Reconstruction).
It is implemented in [geogram/mesh/mesh_remesh.h](https://brunolevy.github.io/geogram/mesh__remesh_8h.html).

_If you want to know the gritty details_ The algorithm is based on the notion of Centroidal Voronoi
Tesselation, that optimizes the placement of a set of points on a
surface in such a way that it minimizes a certain objective function
(called the quantization noise power) [1,2]. The algorithm in Geogram is based on
a Newton solver, that exploits the C2 smoothness of the objective
function [3,4]. The anisotropic mesher works in 6D, and obtains an
anisotropic 3D mesh as the projection of a 6D anisotropic one [5,6].
It exploits the "security radius" theorem [6], that lets one obtain a
restricted Voronoi diagram without needing to compute a full
Delaunay triangulation (which would be prohibitive in 6D !).

_WIP_

Isotropic remeshing (with equilateral triangles)
------------------------------------------------

Anisotropic remeshing (with curvature-adapted triangles)
--------------------------------------------------------


References
----------

[1] _Least squares quantization in PCM_, Stuart Lloyd, 1982, [IEEE
   Transactions on Information Theory](https://ieeexplore.ieee.org/document/1056489)

[2] _Centroidal Voronoi Tessellations: Applications and Algorithms_,_Qiang Du, Vance Faber and Max Gunzburger, 1999, SIAM review
    [PDF](http://www.personal.psu.edu/staff/q/u/qud2/Res/Pre/dfg99sirv.pdf)

[3] _On centroidal voronoi tessellation - energy smoothness and fast computation_, Yang Liu, Wenping Wang, Bruno Lévy, Feng Sun, Dong-Ming
   Yan, Lin Lu and Chenglei Yang, 2009, [ACM Transactions on Graphics](https://dl.acm.org/doi/10.1145/1559755.1559758), [HAL](https://hal.inria.fr/inria-00547936)

[4] _Isotropic Remeshing with Fast and Exact Computation of Restricted Voronoi Diagram_, Dong-Ming Yan, Bruno Lévy, Yang Liu, Feng Sun and Wenping Wang, 2009, 
   [Computer Graphics Forum](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2009.01521.x), [HAL](https://hal.inria.fr/inria-00547790/)

[5] _Anisotropic and feature sensitive triangular remeshing using normal lifting_, Vincent Nivoliers, Bruno Lévy and Christophe Geuzaine, 2015, [Journal of Computational and Applied Mathematics](https://dl.acm.org/doi/10.1016/j.cam.2015.01.041),[HAL](https://hal.inria.fr/hal-01202738/)

[6] _Variational Anisotropic Surface Meshing with Voronoi Parallel Linear Enumeration_, Bruno Lévy, Nicolas Bonneel, 2012, [IMR](https://link.springer.com/chapter/10.1007/978-3-642-33573-0_21), [HAL](https://hal.inria.fr/hal-00804558v1)
