# Uniform energy of arbitrary monotone solutions

Consider any solution in the monotone class of PC-90882. All constants below are absolute. In particular no bounds on curvature, nose radius or total length are imposed.

## Coordinates

Write \(y=1-r,\ W=z+y\). Moving from the film to the nose, \(W\) increases strictly, with derivative between 1 and \(\sqrt2\) in arclength. The boundary has the form \(y=H(W)\), where
\[
 h_\infty\le H\le1,\qquad 0\le H'\le1,\qquad R(W)=1-H(W).
\]
Extend \(H=1\) for \(W\ge1\). This is a Lipschitz extension. Each line \(W\) intersects the liquid in \(R(W)<r<1\), with volume measure \(2\pi r\,dr\,dW\). The flux on each such line is
\[
 \int_{R(W)}^1 r(u_z-u_r)\,dr=-q,\qquad q=(1-(1-h_\infty)^2)/2.
 \tag{1}
\]
This follows by the divergence theorem, wall and surface impermeability and the negative end limit. The line is a cone after rotation. Truncating off \(r<\rho\) on bounded intervals and then sending \(\rho\downarrow0\) incurs vanishing flux error since the solution is locally bounded.

Use a smooth \(k(W)\) with \(cH\le k\le H/4\), \(|k'|\le C,\ |k''|\le C/H\). For instance, fix a smooth nonnegative bump \(\chi\) of integral one supported in \((-1,1)\), let \(B(W,a)=\int H(W-at)\chi(t)\,dt\), and solve \(10k=B(W,k)\). This is a contraction on \([0,1]\). The first derivatives of \(B\) are bounded by one and its second derivatives by \(C/a\) by differentiation of the smooth convolution kernel and the Lipschitz bound. This proves all stated properties.

Let \(\mathcal U(\psi)=(-\partial_z\psi,\partial_r\psi)/r\) in physical \((r,z)\) coordinates. Take a smooth cutoff \(\eta=1\) near 0 supported on \((-1,1)\) and put
\[
 \psi_c=q+\eta(y/k(W))\big((1-r^2)/2-q\big),\qquad u_c=\mathcal U(\psi_c).
\]
This field equals \(-e_z\) near the wall and vanishes near the free boundary and the axis. It has flux (1) because \(\partial_r\psi_c|_W=r(u_{c,z}-u_{c,r})\). Since \(q\le H\), one has \(|u_c|\le C,\ |\nabla u_c|\le C/H\). Put \(w=u-u_c\). It vanishes on the wall, has zero normal velocity, and has zero flux in (1). Its stream function is
\[
 \phi(r,W)=\int_{R(W)}^r s(w_z-w_r)(s,W)\,ds .
\]
Here the arguments \((s,W)\) mean physical coordinates \((s,W+s-1)\). The transformed divergence equation is \(\partial_r(rw_r)|_W+\partial_W(r(w_z-w_r))=0\). Using the normal boundary condition, \(\partial_W\phi=-rw_r\), so \(w=\mathcal U(\phi)\). At the axis \(\phi=O(r^2)\), and \(\phi\) vanishes at both endpoints of every slice.

## Korn and radial estimates

Fix \(W_0\), let \(\tau(W)=\int_{W_0}^W k^{-1}\), and take \(\omega=e^{-\beta\sqrt{1+\tau^2}}\) with \(0<\beta\le1\). Then
\[
 |\omega'|\le C\beta\omega/H,\qquad |\omega''|\le C\beta\omega/H^2.
\]
In particular its values are comparable on intervals of length \(c_0 H\) with \(c_0\) small. For any axisymmetric field \(v\) without swirl vanishing on the wall,
\[
 \int\omega^2|\nabla v|^2\le C\int\omega^2|D v|^2 .
 \tag{2}
\]
Both sides use the full three-dimensional gradient. Here is a local proof with constants independent of the axis geometry.

First cover \(r\ge1/8\) by patches \(|W-W_*|<H(W_*)/16\), \(\max(1/16,R(W))<r<1\), choosing the centers with bounded overlap. For instance use evenly spaced \(\tau\)-coordinates with sufficiently small fixed spacing. After dilation by \(H(W_*)\) each patch has bounded diameter, width bounded below and a boundary with fixed Lipschitz bound. It is star-shaped with respect to a ball of fixed positive radius next to the wall. Indeed in the \((r,W)\) coordinates the lower graph has slope bounded by 1, and its distance from the wall is at least \(15H(W_*)/16\). The fixed linear shear to \((r,z)\) preserves uniform shape constants. The two-dimensional first Korn inequality modulo rigid motions therefore holds uniformly. To see this directly, the distributional gradient of the scalar skew part of \(\nabla v\) is a sum of derivatives of \(D v\), by commuting mixed derivatives. Pair with the uniform Bogovskii right inverse on these star-shaped patches to bound its \(L^2\) distance from its mean by \(C\|D v\|_2\). Subtract the resulting rotation and a translation and apply Poincaré. The zero wall trace on a fixed-length segment bounds the rigid motion on the rescaled patch by the trace of this remainder, using the uniform trace inequality. Thus \(\|\nabla_{r,z}v\|_2\le C\|D v\|_2\) there. The weights \(r,\omega\) are comparable on the patch, and the extra cylindrical component is \(v_r/r=D_{\theta\theta}\).

For the rest use \(\rho=2^{-j}\), \(j\ge4\), and intervals \(|W-W_*|<\rho/4\) covering the part with \(\rho\le r\le 2\rho\) at bounded overlap per scale. Retain only intervals meeting this part of the liquid. Then \(R(W)\le5\rho/2\) throughout each retained interval. Use the enlarged patch \(\max(\rho/2,R(W))<r<4\rho\) over the same interval. It has the same uniform shape properties after dilation by \(\rho\), now with a ball near \(4\rho\). On this patch \(H\ge1-5\rho/2\), and \(r\asymp\rho\). After subtracting a rigid motion, the \(L^2\) bound on the remainder is \(C\rho\|D v\|_2\). The radial component of the rigid motion is \(a-bz\), whose \(L^2\) norm is at least \(c\rho^2|b|\) by the interior ball, and at most \(\|v_r\|_2+C\rho\|D v\|_2\le C\rho\|D v\|_2\) by \(D_{\theta\theta}\). This controls the rotation. All patch norms in this argument use planar measure before restoring the comparable weights \(r,\omega\). Summing gives (2), since the enlarged radial bands overlap a bounded number of times.

At fixed \(W\), writing \(\|\cdot\|_r\) for the norm in \(L^2(r\,dr)\),
\[
 \|w\|_r\le CH\|\nabla w\|_r,\qquad
 \|\phi/r\|_r\le CH\|w\|_r,\qquad
 \|\phi/r^2\|_r\le C\|w\|_r .
 \tag{3}
\]
For \(H\le1/2\) this follows from one-dimensional integration. Otherwise use wall Poincaré with weight \(r\), by Cauchy–Schwarz with \(\int_r^1ds/s\), and Hardy's inequality for \(\phi\) by integrating \(\int\phi^2 r^{-3}dr\) by parts. The endpoint terms vanish since \(\phi=0\) at the wall and at \(R(W)>0\), or \(\phi=O(r^2)\) at the axis.

## Weighted Stokes test

For a compactly supported scalar \(a(W)\) test the Stokes equation against
\[
 V=\mathcal U(a\phi)= a w-a'(\phi/r)(e_r+e_z).
\]
The test is divergence free, zero on the wall and tangent at the free surface. Axis truncation is legitimate since the additional field is \(O(r)\) at the axis and the stress is locally bounded. The integral of the boundary work is zero. Thus \(\int D u:D V=0\). In slice norms,
\[
 \|D V-a D w\|_r\le C\big(|a'|+H|a''|\big)\|w\|_r
 \tag{4}
\]
by (3) and \(\nabla_{r,z}\phi=r(w_z,-w_r)\) in physical coordinates.

To justify integrability first use a translated smooth unit-width cutoff \(\xi\in[0,1]\) equal to one on a unit interval, with \(a=\xi^4\). Since \(|a'|+H|a''|\le C\sqrt a\), (4), the test identity and Young's inequality give
\[
 \int \xi^4 |D w|^2\le C\int_{\operatorname{supp}\xi} (|D u_c|^2+|w|^2).
\]
For each given solution the right side is bounded uniformly over translates since \(H\ge h_\infty>0\) and \(u\) is bounded by the far-field limits and compactness. Hence \(\omega D w\in L^2\), and (2) gives the same for \(\omega\nabla w\). We may now test with \(a=\omega^2\) by multiplying by cutoffs tending to one, using (3)–(4) to pass to the limit.

For this choice (4) is at most \(C\beta\omega^2\|\nabla w\|_r\). The test identity and (2) give
\[
 \|\omega D w\|_2^2
 \le \|\omega D u_c\|_2\|\omega D w\|_2+
 C\beta(\|\omega D w\|_2+\|\omega D u_c\|_2)\|\omega D w\|_2 .
\]
Fix \(\beta>0\) sufficiently small, independently of the solution. Absorbing and using (2) again yields
\[
 \|\omega\nabla u\|_2^2\le C\|\omega\nabla u_c\|_2^2
 \le C\int\omega^2 H^{-1}dW\le C .
\]
In particular
\[
 \boxed{\displaystyle \int_{|W-W_0|<H(W_0)/4}|\nabla u|^2\,dV\le C.}
\]
The same local bound holds for the velocity divided by \(H\), by (3) and the bounded competitor.
