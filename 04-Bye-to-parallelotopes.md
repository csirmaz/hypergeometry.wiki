The latest fix to the code extending ray tracing from 3D to 4D worlds is to avoid using parallelotopes as primitive objects. While both simplices and parallelotopes have the advantage that their faces are simplices and parallelotopes, respectively, and they can be modelled using just a point an a number of spanning vectors in space as described in an earlier post, one crucial difference is that

The perspective projection of a parallelotope is not necessarily a parallelotope (just as the projection of a rectangle may be a trapezoid), while this is true for simplices.

Therefore I introduced a method to "triangulate" a D-dimensional parallelotope into 2**(D-1) simplices that cover its D-1-dimensional faces, and then use the faces of these simplices (except the ones facing the middle of the parallelotope) to build up our world.

