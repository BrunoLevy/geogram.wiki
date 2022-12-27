# The Geometry Processing Pipeline

[[Pipeline.gif]]

The Geometry Processing Pipeline [1] comprises several steps, starting
from a raw pointset obtained from a 3D scanner, each step will filter or
enrich the data. At the end of the pipeline, one obtains a compact mesh
with a set of textures that encode the geometric details. 
The Geometry Processing Pipeline comprises the following steps:

1. [Reconstruction](Reconstruction): create a surface mesh from a
     pointset;
2. [Remeshing](Remeshing): create an optimized surface mesh from
     an arbitrary one;
3. [Parameterization and Texturing](Texturing): compute UV coordinates
     and generate texture maps with colors and normals.

Each step is implemented in the bundled `geobox` utility. The
algorithmic details and involved C++ classes are described in the 
links above. 


One can find sample data files [here](https://github.com/BrunoLevy/GraphiteThree/wiki/Data).

References
----------

[1] _Polygon Mesh Processing_, Mario Botsch, Leif Kobbelt, Mark Pauly, Pierre Alliez and Bruno Lévy,
   [AK Peters/CRC Press](https://www.routledge.com/Polygon-Mesh-Processing/Botsch-Kobbelt-Pauly-Alliez-Levy/p/book/9781568814261),
   2011, [book website](http://www.pmp-book.org/)
   
