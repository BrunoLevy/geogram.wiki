# Reconstruction from pointset

Pointset pre-processing
-----------------------

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/armadillo_recon_1.png]]

The raw output of a 3D scanner is a pointset, that can be noisy, that can have alignment errors, and
that can have spurious points. The image shows the raw input used to reconstruct the famous "Armadillo"
mesh. One can find it [here](http://graphics.stanford.edu/data/3Dscanrep/) (as well as many others,
including the "Bunny" and the "Dragon"), pick the "range data". It has in the same directory a
".conf" file with metadata. The "geobox" utility bundled with Geogram can directly load a ".conf"
files, and transform and merge all the pointsets referred by it. As can be seen, this file contains
a lot of outliers. One can get rid of them by invoking the `filter_outliers` command of "geobox".
This command finds the `N` nearest neighbors of each point, and discards the points for which
the `N`-th neighbor is further away than a certain threshold distance `R`. It is implemented
as follows:

```c++
void filter_outliers(Mesh& M, index_t N=70, double R=0.01) {
    mesh_repair(M, GEO::MESH_REPAIR_COLOCATE, 0.0);

    NearestNeighborSearch_var NN = new BalancedKdTree(3); // 3 is for 3D
    NN->set_points(M.vertices.nb(), M.vertices.point_ptr(0));

    vector<index_t> remove_point(M.vertices.nb(), 0);
       
    double R2 = R*R; 
    
    parallel_for_slice(
	0,M.vertices.nb(),
	[&M,N,&NN,R2,&remove_point](index_t from, index_t to) {
	    vector<index_t> neigh(N);
	    vector<double> neigh_sq_dist(N);
	    for(index_t v=from; v<to; ++v) {
		NN->get_nearest_neighbors(
		    N, M.vertices.point_ptr(v),
		    neigh.data(), neigh_sq_dist.data()
		);
		remove_point[v] = (neigh_sq_dist[N-1] > R2);
	    }
	}
    );
       
    M.vertices.delete_elements(remove_point);
}
```

First step eliminates duplicated vertices. Then, a KD-tree is constructed,
and queried in parallel. We use the `sliced` version of Geogram's
`parallel_for`, so that the `neigh` and `neigh_sq_dist` vectors can be
reused within the same slice (this reduces memory allocation / deallocation).
It fills the `remove_point` vector that indicates which point should be
discarded. The result is displayed in the image below:

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/armadillo_recon_2.png]]

_WIP_

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/armadillo_recon_3.png]]

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/armadillo_recon_4.png]]

Reconstruction
--------------

Geogram includes two different algorithms for surface reconstruction:

- Co3Ne [1] (Concurrent Co-Cones), that computes a restricted Voronoi diagram in parallel, without computing any 3D Delaunay triangulatoin,
  by exploiting the "radius of security" theorem that requires nothing else than a KD-tree [2];
  
- Poisson surface reconstruction [3,4], that solves a Poisson equation with Neumann boundary conditions on an adaptive grid. Poisson reconstruction
  needs oriented normals, one can use the first phase of Co3Ne to estimate them.


Co3Ne reconstruction (Concurrent Co-Cones)
------------------------------------------


Poisson re-construction
-----------------------

References

[1] _Surface reconstruction by computing restricted Voronoi cells in parallel_, Dobrina Boltcheva &nd Bruno Lévy, [Computer Aided Design](https://dx.doi.org/10.1016/j.cad.2017.05.011), 2017, [HAL](https://hal.inria.fr/hal-01596553/)

[2] - _Variational Anisotropic Surface Meshing with Voronoi Parallel Linear Enumeration_, Bruno Lévy, Nicolas Bonneel, [IMR](https://link.springer.com/chapter/10.1007/978-3-642-33573-0_21), 2012, [HAL](https://hal.inria.fr/hal-00804558v1)

[3] _Poisson surface reconstruction_, Michael Kazhdan1, Matthew Bolitho and Hugues Hoppe, Computer Graphics Forum, 2006

[4] _An Adaptive Multi-Grid Solver for Applications in Computer Graphics_, Computer Graphics Forum, 2018, [code](https://github.com/mkazhdan/PoissonRecon)