Another alternative for advective form theta advection.  I haven't thought about arbitrary meshes yet.  Advection only happens on horizontal faces.  Nothing is advected on vertical faces.

For a target face, find the cells connected to the face vertices, then find all faces of these cells.  On a 2D Cartesian mesh this gives 3x3 horizontal faces, including the target face at the centre of the stencil.  We can do a least squares fit of `T = a_1 + a_2 x + a_3 z + a_4 xz + a_5 x^2 + a_6 z^2 + a_7 xz^2 + a_8 x^2z + a_9x^2 z^2`, or we can drop terms beyond `a_5` or `a_4`.

Although Tf is not used on vertical faces, where it is needed in the dynamics solver, it can be approximated using the values at faces connected with the vertices of the target vertical face.