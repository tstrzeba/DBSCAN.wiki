This page present Know How conntected with usage of based DBscann classes.

# Point class
This simple class represent point i 2D space. The only critical method implemented inside its body are:
* `distance_squared(pt1, pt2)` - which is static method used to calculate square distans between two objects of Point class
* `get_clusterID()` - which returns cluster ID number

# DBscan class
This class is used to start generating clustering algorithm. The most important and critical method is:

* `start(points, eps, minPts)` - which start clustering algorithm. points variable is list of Point class object, eps is radious of calculated cluster size and minPts value determine minimal amount of points which cluster must contain to be treaded as regular and independent cluster 