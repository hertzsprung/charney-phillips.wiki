
The ✅ symbol shows those articles where I've finished taking notes.

* [Krishnamurti 1969](https://doi.org/10.1002/qj.49709540511) ✅
  * Primitive equation model, later to become the FSM GMS, uses C--P staggering (but don't name it as such)

* [Robert et al. 1972](https://doi.org/10.1175/1520-0493(1972)100<0329:AITISF>2.3.CO;2) ✅
  * Primitive equation model uses C--P staggering (but don't name it as such)

* [Tokioka 1978](https://www.jstage.jst.go.jp/article/jmsj1965/56/2/56_2_98/_article) ✅
  * good vertical dispersion especially important for stratospheric modelling
  * consider 8 staggerings of u,w,rho,p that include Lorenz (their scheme A) and C--P (their scheme B)
  * C--P doesn't have computational mode but still has poor dispersion properties at high wavenumbers (don't properly understand this yet)
  * choose another staggering (their scheme C') with w and p collated at half-levels, u and rho collated at full-levels, already used by [Shuman and Hovermale 1968](https://doi.org/10.1175/1520-0450(1968)007<0525:AOSLPE>2.0.CO;2), [Kasahara and Washington 1967](https://doi.org/10.1175/1520-0493(1967)095<0389:NGGCMO>2.3.CO;2)
  
* H Sundquist 1979, Vertical coordinates and related discretization, GARP Report 17 Volume II, World Meteorological Organization, Geneva, 1--150

* [Arakawa and Suarez 1983](https://doi.org/10.1175/1520-0493(1983)111<0034:VDOTPE>2.0.CO;2) ✅
  * use Tokioka 1978's C' scheme in a primitive equation model

* [Yakimiw and Girard 1987](https://doi.org/10.1080/07055900.1987.9649277) ✅
  * compares four vertical discretisations for a global spectral model:
    * FD staggered ([Daley et al. 1976](http://www.tandfonline.com/doi/pdf/10.1080/00046973.1976.9648405)) operational at Canadian Met Centre
    * Constant FE staggered/unstaggered
    * Linear FE unstaggered ([Staniforth and Daley 1977](https://doi.org/10.1175/1520-0493(1977)105<1108:AFEFFT>2.0.CO;2))
  * Finite difference poorest overall but not by much
  * Girard 1983 reviews more FEM vertical discretisations
  * staggering chosen to eliminate spurious 2dz waves -- but does this refer to vertical or horizontal staggering? [Mesinger 1973](https://doi.org/10.1111/j.2153-3490.1973.tb00629.x)

* [Schneider 1987](https://doi.org/10.1175/1520-0493(1987)115<2166:AIIVDI>2.0.CO;2) ✅
  * Lorenz staggering that is inconsistent with the continuous equations (shown by trying to invert a square matrix that is singular -- system is overdetermined)
  * computational mode excited by thermal forcing
  * suggest a C--P staggering as a remedy (but don't name it as such)

* [Arakawa and Moorthi 1988](https://doi.org/10.1175/1520-0469(1988)045<1688:BIIVDS>2.0.CO;2) ✅
  * Lorenz's extra DoF spuriously satisfies baroclinic instability condition near top/bottom boundaries
  * Eigenvalues of linearized QG equations also show this
  * Stronger static stability increases the spurious waves
  * Also exists in nonlinear primitive equations
  * Spurious amplification is removed using additional terms at top/bottom boundaries
  * Lorenz staggering reduces effective static stability at top/bottom boundaries
  * PV is not straightforwardly defined for Lorenz staggering

* [Cullen 1989](https://doi.org/10.1016/0021-9991(89)90211-8) ✅
  * Models discontinuous fronts and jumps over orography using Lagrangian moving mesh elements (including hexahedra?)
  * Uses C--P but seems to store T and θ at half-levels

* [Tanguay et al. 1990](https://doi.org/10.1175/1520-0493(1990)118<1970:ASISLF>2.0.CO;2) ✅
  * Use C--P staggering in a SISL fully-compressible regional model

* [Laprise and Girard 1990](https://doi.org/10.1175/1520-0442(1990)003<0032:ASGCMU>2.0.CO;2) ✅
  * Spectral piecewise-constant finite element
  * Continues work from Yakimiw and Girard 1987
  * arbitrary staggering of thermodynamic/momentum variables is supported
  * Compares vertically staggered/unstaggered, finds only some minor differences

* [Chang 1992](https://doi.org/10.1175/1520-0469(1992)049<2452:RNMOTE>2.0.CO;2) ✅
  * compares Lorenz and C--P variants of QG model and primitive equation model
  * spurious waves found in Lorenz QG model
  * spurious waves found in Lorenz and slower-growing spurious waves in C--P primitive equation model
  * more diffusion required to eliminate spurious modes in Lorenz variant compared to C--P
  * waves are similar to Arakawa and Moorthi 1988
  * Lorenz model overestimates growth of Stone's nongeostrophy mode ([Stone 1996](https://doi.org/10.1175/1520-0469(1966)023<0390:ONGBS>2.0.CO;2), [1970](https://doi.org/10.1175/1520-0469(1970)027<0721:ONGBSP>2.0.CO;2), [Nakamura 1988](https://doi.org/10.1175/1520-0469(1988)045<3253:SSOBIO>2.0.CO;2)) more than C--P

* [Leslie and Purser 1992](https://doi.org/10.1007/BF01025505) ✅
  * Compares unstaggered, Lorenz, C--P and "grid 4"
  * Order of accuracy more important than staggering
  * C--P slightly more accurate than others at lower order

* Arakawa and Konor 1994, Comparison of atmospheric models based on the Lorenz and Charney-Phillips grids

* [Fox-Rabinovitz 1994](https://doi.org/10.1175/1520-0493(1994)122<0377:CDPOVS>2.0.CO;2) ✅
  * compares dispersion properties for lots of staggerings with primitive equation model
  * best staggerings are Lorenz and Charney--Phillips
  * advocates time-staggering because it provides 2x effective resolution

* [Clark and Haynes 1994](https://doi.org/10.1175/1520-0469(1994)051<2101:EIIEOV>2.0.CO;2) ✅ 
  * 2dz vertical equatorial inertial instability observed in models, might also exist in reality
  * growing modes of any wavenumber are supported by Lorenz staggering
  * wavenumber has upper bound for C--P staggering

* [Sabutis 1994](https://doi.org/10.1175/1520-0493(1994)122<2868:TCOAVG>2.0.CO;2) ✅
  * compares unstaggered, Lorenz and C--P staggerings in zonally-averaged 2.5D model of the middle atmosphere
  * finds spurious waves propagating vertically with Lorenz staggering
  * closely follows Tokioka 1978's dispersion analysis but with a different equation set

* [Cullen and James 1994](https://digital.nmla.metoffice.gov.uk/file/sdb%3AdigitalFile|38388ae5-134a-4d00-87cc-72b3a4b7de9b/) ✅
  * This UKMO tech report is largely repeated as a peer-reviewed paper

* [Hollingsworth 1995](http://www.ecmwf.int/en/elibrary/9943-spurious-mode-lorenz-arrangement-y-and-t-which-does-not-exist-charney-phillips) ✅ 
  * Originally written in 1975
  * Uses test with 10-layer model with heating at top and cooling at bottom
  * could lead to spurious rainfall and convection

* [Fox-Rabinovitz 1996](https://doi.org/10.1175/1520-0493(1996)124<0498:CDPOSG>2.0.CO;2) ✅
  * dispersion analysis with 3D anelastic model finds C--P to be superior to Lorenz
  * very similar analysis and range of staggerings from Fox-Rabinovitz 1994

* [Arakawa and Konor 1996](https://doi.org/10.1175/1520-0493(1996)124<0511:VDOTPE>2.0.CO;2) ✅
  * C--P originally applied to QG model
  * C--P conserves advected QGPV 
  * Lorenz conserves total energy, mean and variance of theta
  * Spurious short-wave amplification due to baroclinic instability (Arakawa and Moorthi 1988)
  * Compare Lorenz and C--P in idealised 2D tests and 3D baroclinic instability test with random perturbations

* [Konor and Arakawa 1997](https://doi.org/10.1175/1520-0493(1997)125<1649:DOAAMB>2.0.CO;2) ✅
  * Use C--P staggering in a generalised vertical coordinate

* [Cullen et al. 1997](https://doi.org/10.1080/07055900.1997.9687359) ✅
  * C--P reduces spurious gravity waves, better geostrophic adjustment
  * Boundary layer calculations require extra averaging with C--P (as Holdaway et al. 2013 part I discuss)
  * Lorenz solution to Eady waves more noisy earlier on especially near upper boundary, C--P also noisy later
  * No particular boundary layer problems found with C--P
  * able to obtain energy conservation on C--P using a semi-implicit method

* [Skamarock et al. 1997](https://doi.org/10.1175/1520-0493(1997)125<0587:PCRSFH>2.0.CO;2) ✅
  * A Helmholtz solver that is suitable for nonhydrostatic flows over steep slopes
  * Lorenz staggering complicates the Helmholtz solver, the problem is not present with C--P staggering (see very end of section 2)

* [Qian et al. 1998](https://doi.org/10.1175/1520-0493(1998)126<0747:AGNSLA>2.0.CO;2) ✅
  * Semi-implicit semi-Lagrangian global model using C--P staggering
  * Did this model get developed further?

* [Thuburn et al. 2002](https://doi.org/10.1256/003590002320603403) ✅ 
  * section 5 discusses C--P
  * argue that pressure and θ are best prognosed for rotating atmosphere at rest, being staggered with C--P
  * "each zero of potential temperature lies between two zeros of pressure (except at the boundary), and each zero
of pressure lies between two zeros of potential temperature"
  * suggest further investigation with non-zero background flow and diabatic/orographically-forced modes

* [Bell 2003](https://doi.org/10.1175/1520-0493(2003)131<1498:COPVOL>2.0.CO;2) ✅
  * distinguishes between original Lorenz and modified Lorenz staggerings
  * original Lorenz used by Lorenz 1960, Arakawa and Lamb 1997
  * modified Lorenz was used by Tokioka 1978, Simmons and Burridge 1981, Arakawa and Suarez 1983
  * formulates QGPV-conserving scheme using modified Lorenz staggering

* [Zhu and Smith 2003](https://doi.org/10.1256/qj.02.78) ✅
  * compare Lorenz and C--P variants of a three-layer hurricane model
  * computational mode in temperature triggered by latent heat release with Lorenz staggering
  * Anthes et al. 1979 and Anthes 1972 use "A-grid" (this is not the Arakawa A-grid!) but it still suffers from a computational mode
  * Tokioka 1978 advocated the A-grid but Arakawa and Moorthi 1988 showed why Tokioka was mistaken
  * computational mode is present in any staggering with horizontal velocity and theta collocated, not just Lorenz staggering

* [Zadra et al. 2004](https://doi.org/10.1256/qj.03.208) ✅
  * GEM3 uses collocation in the vertical
  * "Vertical diffusion is essential to prevent the growth of spurious modes near the surface"
  * vertically propagating 2dz waves due to dynamical core (footnote on p.2549)

* [Bourchtein et al. 2004](https://doi.org/10.1016/S0377-0427(03)00640-X) ✅
  * analysis of well-posedness of linearized, vertically-discrete hydrostatic equations
  * find that both Lorenz and C--P are well-posed

* [Untch and Hortal 2004](https://doi.org/10.1256/qj.03.173) ✅
  * vertical unstaggered finite-elements for ECMWF compared with Lorenz and C--P finite difference
  * says that staggering is problematic for semi-Lagrangian advection
  * the FE method damps the Lorenz computational mode, suggest higher-order FE might even eliminate it
  * Holdaway et al. 2013 Part I say that ECMWF (presumably the FEM) is a modification of the Lorenz staggering -- is this true or is it unstaggered?
  * use semi-Lagrangian advection
  * a new 3D global test case similar to Arakawa & Konor 1996 single-layer heating

* [Thuburn and Woolings 2005](https://doi.org/10.1016/j.jcp.2004.08.018) ✅ 
  * Exhaustive testing of vertical configurations (vertical coordinate, prognostic variables, and staggering)
  * minor sensitivity to equations for thermodynamic variables in advective/flux form
  * computational modes can be suppressed by filtering, but filtering itself can be damaging (to conservation, for example)

* [Girard et al. 2005](https://doi.org/10.1175/MWR2931.1) ✅
  * Canadian MC2 model uses a form of C--P with a generalised buoyancy variable collated with w at half-levels

* [Davies et al. 2005](https://doi.org/10.1256/qj.04.101) ✅
  * UKMO EndGame model uses C--P staggering
  * Main drawback of C--P: temperature at pressure points is approximated by vertical averaging, but this is not appropriate in the lowest layer where there are large temperature gradients
  * EndGame works around this by assuming θ at the pressure point is the same as θ at the half-level immediately above (if I understand correctly)

* [Toy and Randall 2007](https://doi.org/10.1016/j.jcp.2006.08.022) ✅
  * Extend analysis from Thuburn and Woolings 2005
  * Using Exner instead of pressure is also optimal

* [XueSheng et al. 2007](https://doi.org/10.1007/s11430-007-0124-7) ✅
  * Chinese GRAPES model uses C--P staggering
  
* [Krishnamurti et al. 2007](https://doi.org/10.1111/j.1600-0870.2007.00278.x) ✅
  * Florida State University Global Spectral Model (FSU GSM) uses C--P staggering
  * Centred differencing in the vertical

* [Melvin et al. 2010](https://doi.org/10.1002/qj.603) ✅
  * UKMO vertical slice model uses C--P staggering

* [Durran and Blossey 2012](https://doi.org/10.1175/MWR-D-11-00088.1) ✅
  * Use C--P staggering to test their IMEX timestepping

* [Bourchtein and Bourchtein 2012](https://doi.org/10.1016/j.cam.2011.05.037) ✅
  * mathematical analysis of vertical modes for hydrostatic models in generalised vertical coordinates
  * explains why the Lorenz computational mode does not appear in their analysis (but acknowledges that it does exist nonetheless)
  * find that a discretisation using Lorenz staggering closely approximates the continuous equations

* Holdaway et al. 2013 ([Part I](https://doi.org/10.1002/qj.2016) ✅, [Part II](https://doi.org/10.1002/qj.2017) ✅)
  * investigates physics-dynamics coupling
  * Must choose a combination of: vertical coordinate, prognostic variables (three velocity and two thermodynamic), and staggering
  * One optimal configuration for dynamical core is height/theta+pressure/C--P
  * C--P good for PV and wave propagation, Lorenz good for conservation
  * Richardson number can be calculated straightforwardly on Lorenz grid but C--P requires averaging
  * Lorenz provides cleaner route for energy conservation than C--P
  * Model comparison is OK but less general than steady/time-variant decomposition

  * BL scheme modifies but doesn't entirely suppress the Lorenz computational mode


* [Girard et al. 2014](https://doi.org/10.1175/MWR-D-13-00255.1) ✅ 
  * Canadian GEM4 model uses C--P staggering
  * GEM3 model used collation in the vertical that caused spurious 2Δz waves (Zadra et al. 2004)
  * Unusual variant of C--P with T, w, μ (?) and ζdot (geopotential tendency) at half-levels, and quarter-levels near lower boundary
  * Discuss phases speeds for C--P, two variants of Lorenz, and collated: C--P slightly closer to exact speed

* [Wood et al. 2014](https://doi.org/10.1002/qj.2235) ✅
  * SISL nonhydrostatic deep atmosphere model using C--P staggering

* [Guerra and Ullrich 2016](https://doi.org/10.5194/gmd-9-2007-2016) ✅
  * local, flow-dependent hyperviscosity is applied in the vertical, akin to advective upwinding
  * Schär wave test shows spurious oscillations in vertical velocity on vertically-collocated mesh that is not present on Lorenz or C--P staggerings
  * Straka density current test reveals **problem with advection of θ** that leads to a discontinuity at the lower boundary (p. 2019)
  * Not clear whether rising bubble tests are performed on collocated/Lorenz/C--P mesh
  
* [Cotter and Kuzmin 2016](https://doi.org/10.1016/j.jcp.2016.02.021) ✅
  * Upwind DG advection scheme for temperature
  * A new limiter for advection schemes in C--P space
  
* [Yamazaki et al. 2016](https://arxiv.org/abs/1611.04929) ✅
  * A new advection scheme for temperature
  * Upwind DG method in the horizontal blended with Streamline Upwind Petrov Galerkin (SUPG) method in the vertical direction

* [Yi and Park 2017](https://doi.org/10.1016/j.jcp.2017.02.067)
  * Perform the computational mode test from Untch and Hortal 2004

* [Bell and White 2017](https://doi.org/10.1016/j.ocemod.2017.08.001)
  * Lorenz staggering in ocean models causes instability due to vertical averaging of advection of relative vorticity

* [Konor and Randall 2018a](https://doi.org/10.5194/gmd-2017-234), [Konor and Randall 2018b](https://doi.org/10.5194/gmd-2017-235)
  * Comparison of Lorenz and C--P and various horizontal staggerings with anelastic model
  * Dispersion derivation demonstrates computational mode in Lorenz and absence of computational mode in C--P