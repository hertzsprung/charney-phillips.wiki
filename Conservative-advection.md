On non-orthogonal, rectangular domains we saw theta increasing in ExnerFoamCPinterpGrad and advectiveFoamF (with the equivalent numerics).  This points towards non-conservation being a problem.  Hilary suggested trying a conservative scheme:

    Tf^n+1 = (Tf*rhof)^n - dt*(div(Uf*rhof*Tf)^lag)_F/rhof^lag

First, I'll implement this for pure advection, then for dynamics.

## advectionConservativeF

We can forget about `rhof` for pure advection.  I've implemented the scheme in advectionConservativeF and checked that it is indeed conservative by checking that the time series of sum(T_diff) ~= 0 for all time.

Result on orthogonal mesh: (*note* this is a new result with conservation fixed)

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/advectionConservativeFortho.png]]

and non-orthogonal mesh:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/advectionConservativeFnonortho.png]]

However, this scheme prognoses `Tf` on all faces.  If I add the line

    Tf = mag(Tf * g.unitFaceNormal()) + (1.0 - mag(g.unitFaceNormal()))*fvc::interpolate(T);

to fix the prognosed faces then we lose conservation again.

I'm trying to work out why conservation is lost.  In a toy 3x2 grid with square cells the scheme is conservative (with a Co=1 and forward Euler timestepping).  Possible reasons that I'm losing conservation:

* two-block domain? ▶️ nope, a single-block domain has the same error
* non-square cells? ▶️ nope, toy 3x2 grid with non-square cells is still conserving
* RK timestepping? ▶️ nope, toy 3x2 grid with RK timestepping is still conserving
* Co number? ▶️ inconclusive, changing Co=0.1 with the toy 3x2 grid test is still conserving, changing dt for the Schaer-style advection is still non-conserving
* tracer field? ▶️ nope, changing the tracer field in the toy 3x2 grid is still conserving
* integration length? ▶️ nope, running the toy 3x2 test for longer is still conserving
* boundaries?

*Aha*, [I've fixed it](https://github.com/AtmosFOAM/AtmosFOAM/commit/79dadb7da3937cfa3b43741505f994a3deb27e6e), at least on orthogonal meshes.  The scheme is still not conservative on non-orthogonal meshes, though:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/advectionConservationFtimeseries.png]]

## ExnerFoamCP with fvcReconstructCP

I've tried adapting the advection scheme to be used in ExnerFoamCP.  There is a choice about how to treat `rhof`, either:

    thetaf = thetaf.oldTime() - dt*(fvc::interpolate(fvc::div(thetaf*U/rhof)))

or

    thetaf = thetaf.oldTime() - dt*(fvc::interpolate(fvc::div(thetaf*U)))/rhof

Energy conservation is OK on orthogonal meshes with either of these schemes.  With `div(.../rhof)`:


[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/divideByRhofFirst.png]]

and with `div(...)/rhof`:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/divideByRhofLast.png]]

But results are unstable on non-orthogonal, edge-graded meshes :(

# Orthogonal mesh with rotated gravity

Setting gravity to be [1, 0, -1] means it's at 45 degrees to the mesh.  An advection test shows extremely diffusive results and a lack of conservation with advectionConservativeF.