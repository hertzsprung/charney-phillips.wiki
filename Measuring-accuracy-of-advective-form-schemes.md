Here's an idea for measuring the accuracy of the gradient approximation used in the advective-form transport schemes.  I'm assuming that a perfect gradient approximation would result in an optimal transport scheme.

It's easiest to measure the gradient in one direction (not so simply to distill a vector quantity into a meaningful scalar error measure).  Measuring just the `x` direction makes sense assuming purely horizontal flow since `Uf . grad(Tf) = (n, 0)` in an `(x, z)` plane.

We will need an expression for the analytic gradient of the Schaer cosine tracer.  Then simply subtract the two surfaceVectorFields and plot the error of the `x` component.