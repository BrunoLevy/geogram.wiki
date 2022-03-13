# Manifold Harmonics

[[ManifoldHarmonics.png]]

Introduction
------------

ManifoldHarmonics defines a Fourier-like basis on arbitrary meshes [1],[2].
Let us consider the classical Fourier basis. It decomposes a signal on
a sum of sines and cosines. One can think about the sine and cosine function
as the _eigenfunction of a linear operator_. Let us see what it means:

- an _operator_ is a "function of functions", that is, something that takes
as an argument a function, and that returns another function. If an operator
is denoted by _L_, its application to a function _f_ is denoted by _Lf_
(and it is another function). For instance, *derivation* is an operator;

- an operator _L_ is said to be _linear_ if _L(af+bg)_ = _aLf + bLg_ for
  any couple of functions _f_ and _g_, and any couple of scalars _a_ and _b_.
  For instance, derivation is a linear operator;

- given a linear operator _L_, a function _f_ is said to be an _eigenfunction_
  of _L_ if there exists a scalar _a_ such that _Lf_ = _af_, that is,
  applying _L_ to _f_ *scales* _f_ by a factor _a_. The scalar _a_ is called
  an _eigenvalue_ of _L_. For instance, the function _f_ defined by
  _f(x)_ = _exp(ax)_ is an eigenfunction of derivation, and the associated
  eigenvalue is _a_.

Let us now consider *second order derivative* and the function _f_ defined
by _f(x)_ = _cos(ax+b)_. The second order derivative of _f_ is defined by
_f''(x)_ = _-(a^2)cos(ax+b)_, hence _f_ is an eigenfunction of the second
order derivative associated with the eigenvalue _-(a^2)_. This gives us
a particular point of view of the sines and cosines functions used by
the Fourier transform. They are the eigenfunctions of the second-order
derivative. Moreover, it is easy to check that they form an orthogonal
basis with respect to a certain "dot product" for functions (see [1],[2] for
more details). 

With this particular point of view, we can "port" this idea to more general
settings, by "porting" the notion of second-order derivatives to more general
settings:

[[https://fr.wikipedia.org/wiki/Figure_de_Chladni#/media/Fichier:Chladini.Diagrams.for.Quadratic.Plates.svg]]

- in 2D, it is the Laplace operator, that is the sum of the second-order
derivatives with respect to _x_ and to _y_, that plays the role of the
second-order derivative. The eigenfunctions of the Laplace operator
define the Discrete Cosine Transform, widely used in image compression.
They also correspond to stationnary waves on a vibrating plate,
characterized by [Ernst Chladni](https://en.wikipedia.org/wiki/Ernst_Chladni#Chladni_figures). 


Computing Manifold Harmonics with Geogram
-----------------------------------------

References
----------

[1] _Laplace-Beltrami Eigenfunctions Towards an Algorithm That "Understands" Geometry_, Bruno Lévy, [Shape Modeling International](https://ieeexplore.ieee.org/document/1631196), 2006, [HAL](https://hal.inria.fr/inria-00105566)

[2] _Spectral Geometry Processing with Manifold Harmonics_, Bruno Vallet and Bruno Lévy, [Computer Graphics Forum](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2008.01122.x), 2008, [HAL](https://hal.inria.fr/inria-00331894/)
