#About
This project is an implementation of Chew's algorithm for constructing CDT in 2-dimensional domain. 

# Delaunay triangulation
In 2D, Delaunay triangulation is a space partitioning strategy. That is, given a set of 2D points _P_, it creates a planar graph which discretizes the space using triangles as its _fundamental_ elements. Delaunay triangulation generates triangles having _maximum_ possible value of the _minimum_ angle between its sides.

# Constrained Delunay triangulation(CDT)
CDTs are a _generalization_ of Delaunay triangulation in that they preserve the input boundaries(the segments in 2D) as well. But the price they have to pay for this is to lose _strict_ conformance to _Delaunay_ property. Now, they conform to a more general condition called _constrianed Delaunay_ criteria.

#Overview of the algorithm
Chew's algorithm is based on _divide and conquer_ strategy. Roughly, it partitions the problem domain, computes CDT in partitions and then _stitches_ the partitions together to create CDT of the original problem.
