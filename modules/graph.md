# Exhaustion of the finite limits under a uniform graph condition

**Theorem.** Suppose \(\varepsilon=(3\mathrm{Ca})^{1/3}\to0\), and let a sequence of solutions in the full class of PC-90882 satisfy
\[
              m=h_\infty,\qquad m/\varepsilon^2\to\alpha<\infty .
\]
Assume there are fixed \(a>0,\ L<\infty\) such that the meridians are graphs in the coordinate \(W=z+a(1-r)\), with \(1-r=H(W)\) and \(|H'|\le L\). Then \(\alpha=A_j\) for some nonnegative integer \(j\), with the constants of [neck.md](neck.md).

There is no monotonicity assumption on radius or axial coordinate, no bound on the number of turns, no lower bound assumed on \(H/m\), and no bound on curvature or nose radius. The condition says that the tangent from the film toward the nose has a uniformly positive component along one fixed direction of the form \((-a,1)\). Every branch of [finite_direct.md](finite_direct.md) satisfies it for some \(a,L\) depending on the fixed collar count. Indeed the axial graphs have uniformly bounded negative slopes, and on the radial tip the radius decreases toward the nose. Take \(a>0\) sufficiently small. The theorem consequently gives exactly the predicted set of finite limit points among sequences admitting such a uniform graph. It leaves open the general embedded case in Beyond 2.

We write \(\lambda=\mathrm{Ca}=\varepsilon^3/3\). All constants may depend on \(a,L\), an upper bound for \(m/\varepsilon^2\), and fixed choices of cutoff. The estimates in §§1–4 are for the original arbitrary solutions. No perturbative construction is used.

## 1. Local and global energy

Set \(R=1-H\) and extend \(H=1\) for \(W\ge a\). The liquid sections are \(R(W)<r<1\), and the volume measure is \(2\pi r\,dr\,dW\). Write \(G(h)=h-h^2/2\), \(h_*=\inf H>0\) for each solution, and \(\mu=1+m/h_*\). The flux at each \(W\) is
\[
             \int_R^1 r(u_z-a u_r)\,dr=-G(m).                       \tag{1}
\]
For local estimates put \(t(W)=\int^W dW/H(W)\) with any origin. Let \(E(W)\) denote the square root of the integral of \(|\nabla u|^2+|u|^2/H^2\) on \(|W'-W|<bH(W)\) in three-dimensional measure. Here \(b>0\) is a sufficiently small fixed constant. We have
\[
 E(W)^2\le C\int_{\mathbb R} e^{-c|t'-t(W)|}
                    (1+m/H(W(t')))^2\,dt' .                         \tag{2}
\]
The right side is at most \(C\mu^2\).

We give the details of adapting [ENERGY.md](ENERGY.md). Relation (1) follows from the divergence theorem or the stream function, with \(d\psi/dr\) at fixed \(W\) equal to \(r(u_z-a u_r)\). Smooth the width by \(C_0 k=\int H(W-ks)\chi_0(s)\,ds\) with \(C_0>100(1+L)\) large and an even nonnegative smooth kernel of integral one on \((-1,1)\). Then \(k\asymp H,\ |k'|\le L/(C_0-L),\ |k''|\le C/H\) by the proof there. The same wall stream cutoff with \(q=G(m)\) gives
\[
 |u_c|\le C(1+m/H),\qquad |\nabla u_c|\le C(1+m/H)/H .
\]
The Korn estimates in that proof apply after reducing the \(W\)-widths of all patches by a fixed factor depending on \(L\) and using the shear \(z=W-a(1-r)\). In the wall patches the possible change in \(R\) is then at most \(H(W_0)/16\). In the dyadic interior patches meeting \(\rho\le r\le2\rho\) it is at most \(\rho/2\), so the same star-shaped domains, divergence lift and control by the azimuthal strain apply. No sign of \(H'\) is used. In particular there is a uniform first Korn estimate on each small wall patch with zero wall trace. The slice bounds there use \(\partial_r|_W=\partial_r|_z+a\partial_z\). In the stream test for \(w=u-u_c\), using a scalar cutoff \(A(W)\) and the zero-flux primitive \(\phi\), the test becomes \(A w-A'\phi(e_r+a e_z)/r\). The same two derivative bounds for the weight and the same absorption apply. This gives (2) since \(\int dW/k\) and \(t\) have comparable increments. In the preliminary integrability argument for each fixed solution use \(h_*>0\). A change in the fixed small value of \(b\) costs only a fixed covering constant.

For the pressure estimates we use \(P(W)\), the negative smooth local mean of \(p\) in a meridional ball next to the wall of radius comparable to \(k(W)\). Center it at \(r=1-k,\ z=W-ak\) and choose the relative radius sufficiently small. By fixed coverings we may enlarge \(E(W)\) in all local estimates by using a slightly smaller exponential constant in (2), or use the square root of the right side in place of \(E(W)\). On a strip of width \(2bH(W)\) reaching from the wall down to \(\max(R,1/16)\) the planar pressure oscillation in \(L^2(dr\,dz)\) from \(-P(W)\) is bounded by \(C\lambda E(W)\). As in [THIN.md, §1](THIN.md), use the planar zero-trace divergence lift divided by \(r\), then compare to the smooth mean. Hence
\[
                    |P'(W)|\le C\lambda E(W)/H(W)^2.               \tag{3}
\]
For points with \(H,R\) in a fixed compact subset of \((0,1)\), the pressure oscillation estimate holds up to the interface with constants depending on that compact set, by a short enough strip and the same lift.

Write \(v=H'\) and
\[
 d(v)=\sqrt{v^2+(1-av)^2},\quad
 F=f(v)=\frac{(1+a^2)v-a}{d(v)},\qquad c(v)=\frac{1-av}{d(v)} .
\]
The tangent toward the nose is \(T=(-v,1-av)/d(v)\). Thus \(F=\sin\varphi-a\cos\varphi\) where \(T=(-\sin\varphi,\cos\varphi)\), and \(K=-\operatorname{div}_\Sigma n=F'+c(v)/R\), where a prime on \(F\) denotes \(d/dW\). For \(h=H(W_0)\le1/4\), in \(x=(W-W_0)/h\) on a fixed small interval about zero,
\[
 \partial_x F=h(P(W)-c(v)/R)+e,\qquad
                  \|e\|_{H^{-1/2}}\le C\lambda E(W_0).            \tag{4}
\]
Here the norm is dual to the \(H^{1/2}\) norm on the line for tests supported inside the interval. Indeed prescribe the velocity test trace \((-e_r-a e_z)\varphi_0(x)/R\) in the stress identity. Its dot product with \(n\), times \(R d(v)\), is \(\varphi_0\). The extension and pressure argument proving THIN(2) applies to these uniformly Lipschitz graphs. The same formula holds on compact interior ranges \(0<H,R<1\) with corresponding constants. Testing with a fixed smooth bump and using (3) gives
\[
                   h|P(W_0)|\le C(1+\lambda E(W_0)).               \tag{5}
\]

We next show
\[
                         \lambda\mu^2\le C.                         \tag{6}
\]
It suffices to work along any subsequence with \(\mu\to\infty\), so the minimum \(h_*\) is attained at some \(W_*\). At any fixed thickness \(H=\delta>0\), the right side of (2) is \(o(\mu^2)\) uniformly. In fact \(|d\log H/dt|\le L\), so on each bounded \(t\)-interval about that point \(H\) is bounded below, and the exponential integral divided by \(\mu^2\) has a fixed integrable majorant. The same holds on a strip of fixed small width around the point.

Take the first point after \(W_*\) with \(H=\delta=1/8\), which exists by the cap. Use the test \(\eta(W)(u+e_z)\) where \(\eta\) cuts off from one to zero on a short fixed strip about this point, staying within \(\delta/2<H<2\delta\). Cut off also at the negative end and then send that cutoff to \(-\infty\). Put \(U=u+e_z,\ \mathcal T=2\lambda D u-pI\). The stress equation gives
\[
 2\lambda\int\eta |D u|^2
  =\int_\Sigma\eta K n_z-\int_\Omega\mathcal T:(U\otimes\nabla\eta).
\]
The negative-end bulk term tends to zero for each solution by \(U\to0\), the pressure limit and (2). The surface term for the two cutoffs together is bounded by an absolute constant, since \(R d(v)K n_z=(R T_z)'\). The pressure mean on the positive cutoff strip contributes at most \(C|P|\le C(1+\lambda E)\) by (1), (5), because the flux of \(U\) there is \(G(H)-G(m)\). The remaining pressure and strain terms contribute \(C\lambda E(E+1)\) by the local estimates. Thus the integral on the left is bounded by \(C+o(\lambda\mu^2)\).

On \(|W-W_*|\le b h_*\) we have \(H\asymp h_*\ll m\). The flux of \(U\) has magnitude at least \(c m\) by (1). Cauchy–Schwarz on each section and integration over this strip give \(\int |U|^2\ge c m^2\) there. The zero wall trace, Poincaré and local first Korn inequality on this strip give \(\int |D u|^2\ge c(m/h_*)^2\). The cutoff equals one here for small \(h_*\) by the Lipschitz bound. This proves (6).

## 2. Correcting the tangent and excluding non-flat microscopic scales

The map \(f\) has derivative \(d(v)^{-3}>0\). Write \(g=f^{-1}\) on a slightly enlarged fixed slope range and extend it monotonically with derivative bounded above and below by positive constants to the whole line. Thus \(g(-a)=0\), \(g'(-a)=1\). In the thin region let \(B\) be a primitive of \(P-c(v)/R\) and use the corrected tangent
\[
 S(W)=B(W)+\int \chi_0(s)(F-B)(W+k(W)s)\,ds .
\]
Take \(C_0\) large enough that the averaging interval lies well inside the interval of (4). The choice of primitive constant cancels. On fixed compact interior ranges the same definition applies after reducing \(k\) by a fixed factor if needed to keep the supports interior. One can take a single factor on the entire part of a sequence under study, agreeing from the thin region through such a compact range. Alternatively two choices there give \(S\)'s differing by \(O(\lambda E)\), by (4). This suffices at a change of chart.

With \(s=S+a\), the estimates are
\[
 \begin{split}
 S'&=P-c(v)/R+O(\lambda E/H),\\
 \left(\frac{1}{2bh}\int_{|W-W_0|<b h}|F-S|^2\,dW\right)^{1/2}
     &\le C\lambda E(W_0),\qquad
 H'=g(S)+e_1,\qquad
 \left(\frac{1}{2bh}\int_{|W-W_0|<b h}|e_1|^2\,dW\right)^{1/2}
                    \le C\lambda E(W_0).                            \tag{7}
 \end{split}
\]
Here and below \(b\) can be reduced by a fixed factor. For the derivative differentiate the average of \(F-B\) and use (4) with the smooth scaled kernel times \(1+k's\) (using \(s\) here as the kernel variable). For the oscillation, the derivative of \(F-B\) in the variable of (4) is bounded in \(H^{-1}\) by \(C\lambda E\). Testing with primitives of zero-mean \(L^2\) functions bounds its \(L^2\) oscillation by the same constant. Smooth averaging on a comparable subinterval preserves this bound relative to that local constant. The last assertion follows by the Lipschitz inverse. The corrected \(S\) is bounded by (5) and the bounded slope range. It approaches the range \(f([-L,L])\) uniformly when \(\lambda\mu\to0\), because its scaled derivative is bounded by (5), (7) and its scaled \(L^2\) distance to \(F\) tends to zero.

We record an integrated form used throughout. Where the right side in (7) is bounded by \(C\nu\), every subinterval of length \(l\) lying in a region \(H\asymp h\) satisfies \(\int |e_1|\le C\nu(l+h)\). This follows by a cover by intervals of length comparable to \(h\). More generally on any interval \(J\) the bound is \(C\nu(|J|+\sup_J H)\) by a covering at local width (equally spaced in \(t\), for example). Endpoint intervals may use the local estimates centered at the endpoints. Also \(\int_J |e_1|/H\le C\nu(1+|\Delta t|)\) by that same covering.

Initially take \(\nu=\lambda\mu\le C\sqrt\lambda\). We claim, uniformly for \(0<h\le1/8\),
\[
                       P\le C(1+\sqrt\nu/h),\qquad H=h.              \tag{8}
\]
If \(P_0=P(W_0)\) exceeds a sufficiently large multiple of this bound, choose the direction \(\eta=\pm1\) for which \(\eta s(W_0)\ge0\). Travel a distance \(l\) in that direction, writing \(W=W_0+\eta l\). While \(h/2\le H\le1/4,\ P\ge P_0/2\), (7) gives \(d(\eta s)/dl\ge P_0/4\). Thus the principal part \(\eta g(S)\) of the thickness derivative is nonnegative. Travel up to \(l=C_1/P_0\) with \(C_1\) larger than eight times a uniform bound for \(|s|\). The upper thickness cutoff is not reached by the Lipschitz bound if \(h\le1/8\) and the multiple in the contradiction is large. The loss of thickness is at most \(C\nu(h+l)\) by (7) and the Lipschitz bound on \(\sup H\), strictly less than \(h/2\). By (3) the pressure change is at most \(C\nu/(P_0 h^2)<P_0/2\). This allows continuation to the stated distance, contradicting bounded \(s\). This proves (8).

For every fixed power \(D>0\), along any sequence of points with \(H=h\to0,\ h\le m\lambda^{-D}\), we have
\[
                           s\to0,\qquad hP\to0.                      \tag{9}
\]
Indeed, if \(|s|\ge d_0>0\), take the direction decreasing thickness, so \(\eta s\le-d_0\). In this direction \(d(\eta s)/dl=S'\) is bounded above by \(C(1+\sqrt\nu/H)\) from (7)–(8). Until \(\eta s=-d_0/2\), the principal thickness derivative is at most \(-c(d_0)\). In a band from \(h\) down to \(h/2\), allowing up to \(2h\), the time to reach the lower endpoint is at most \(C(d_0) h\), and the upper endpoint cannot be reached, by the integrated form of (7). The possible increase in \(\eta s\) over this step is at most \(C(d_0)(h+\sqrt\nu)\). Repeat down successive dyadic levels. The number of levels before going below \(h_*\) is \(O_D(1+|\log\lambda|)\) by (6). The total possible increase is therefore \(o(1)\), so the stopping angle is never reached. This contradicts minimality of \(h_*\). On a small interval of length \(b h\) around the original point the same conclusion for \(s\) holds uniformly by the sequential criterion, with \(D\) enlarged if necessary. Integrating (7) and using (3) gives \(hP\to0\). This proves (9).

## 3. The local velocity scale and exclusion of deep throats

We improve (2) to
\[
                         E(W)\le C(1+m/H(W)).                        \tag{10}
\]
In the band \(H\le b_\lambda=m\lambda^{-1/3}\to0\), (9) gives \(g(S)=o(1)\) uniformly. By the integrated version of (7),
\[
 |\log(H(W_2)/H(W_1))|\le o(1)(1+|t_2-t_1|)
\]
when the intervening segment stays in the band. For arbitrary points, apply this on the last component of the band ending at \(W_2\) when \(H(W_2)<b_\lambda\). If that component does not reach \(W_1\), its entrance thickness is \(b_\lambda>m\). If \(H(W_2)\ge b_\lambda\) the desired comparison is immediate. Thus
\[
 1+m/H(W_2)\le C(1+m/H(W_1))\exp(o(1)|t_2-t_1|)
\]
uniformly, proving (10) by integration in (2). In particular use \(C\lambda(1+m/H)\) in (7).

The flat-strip limit now gives, uniformly for \(H=h\le K m\) for each fixed \(K\),
\[
             \frac{h^2}{\varepsilon^3}P'
                         =1-\frac m h+o(1+m/h).                     \tag{11}
\]
We explain the modifications to the proof of THIN(7). Scale distance by \(h\), velocity by division by \(A=1+m/h\), and pressure by \(h(p+P(W_0))/(\lambda A)\). Equations (4), (9), (10) imply \(F\to-a\) in local \(H^{1/2}\) in the scaled variable, and \(H'\to0\) in that space. Indeed (4) bounds the scaled derivative by \(o(1)\) in the indicated dual norm, and (7), (9) give the constant in \(L^2\). Localization and the Fourier estimate of THIN §1 give \(H^{1/2}\) convergence. The Lipschitz inverse gives the second assertion. Start with the interval \(|W-W_0|<b h\) where the thickness is comparable to \(h\). On it \(H/h\to1\) uniformly by integrating \(H'\) in scaled coordinates. Repeat on finitely many overlapping intervals to cover any fixed scaled length. In particular \(k/h\to1/C_0,\ k'\to0\) by its defining average. Equations (2)–(3), (10) give precisely the required local velocity \(H^1\) and pressure \(L^2\) bounds on that scale, since local ratios of \(A\)'s tend to one.

The compactness and weak tests of THIN §2 now apply with \(Y=(1-r)/h,\ Z=(z-W_0)/h,\ x=Z+aY\). For the boundary term the normalized traction \(h(K-P(W_0))/(\lambda A)\) is bounded on supported \(H^{1/2}\) tests by the stress estimate used in (4). In the meridian the factor \(d(v)n=(-(1-av),-v)\) tends to \((-1,0)\) in that trace space. The smooth limiting tangent test restricted to the graph has uniformly Lipschitz trace, and its normal component relative to the limiting strip tends uniformly to zero. Thus the traction term vanishes by the same product and interpolation argument as there. The limiting flat Stokes problem on \(0<Y<1\) has wall velocity \((0,-b_0)\) with \(b_0=\lim 1/A\), shear-free impermeable boundary at \(Y=1\), and axial flux \(-b_1\) with \(b_1=\lim m/(hA)\), on extracting a subsequence. Indeed (1) gives that flux on tilted sections, and divergence gives the same on axial sections. The unique solution with the inherited uniform unit-interval bounds is
\[
 U_Y=0,\quad U_Z=-b_0+3(b_0-b_1)(Y-Y^2/2),\qquad
 \partial_Z\widehat p=-3(b_0-b_1),\quad\partial_Y\widehat p=0 .
\]
Uniqueness follows from the zero-flux stream cutoff test given in THIN §2 and does not require \(b_0>0\). Taking the derivative of the smooth pressure average proves (11). In particular
\[
                    P'\le-c\lambda m/H^3\qquad (H\le m/2).          \tag{12}
\]

We next show the upper estimate with the correct order
\[
                 P\le C(1+\varepsilon^2/m)\qquad(H\le1/8).          \tag{13}
\]
First let \(h\ge m/2\). Suppose \(P_0\) exceeds a large multiple of \(1+\lambda^{2/3}/h\). As in (8), choose the increasing direction and continue up to \(l=C_1/P_0\) while \(H\ge h/2,\ H\le1/4,\ P\ge P_0/2\). Here (10) is uniformly bounded and the principal derivative \(\eta g(S)\) is at least \(c P_0 l\) by (7). Integrating and using the Lipschitz bound gives
\[
 H(W_0+\eta l)\ge h+c P_0 l^2-C\lambda(h+l)
              \ge 3h/4+c' P_0 l^2.
\]
For the last inequality use \(\lambda^2/P_0=o(h)\). Equation (3) now bounds the pressure change by
\[
 C\lambda\int_0^\infty(h+c'P_0 l^2)^{-2}\,dl
                   \le C\lambda/(\sqrt{P_0}\,h^{3/2})<P_0/2 .
\]
The contradiction to bounded \(s\) proves the estimate. At \(H<m/2\) use (12) from the preceding crossing of \(m/2\), which exists because of the negative end limit.

**Minimum thickness.** In fact
\[
                              h_*\ge c m.                           \tag{14}
\]
Suppose \(h=h_*=o(m)\), attained at \(W_*\), and set \(\theta=(\lambda m/h)^{1/3}\to0\) by (6). On \(h\le H\le1/8\), (7), (10), (13) imply
\[
 S'\le C(1+\varepsilon^2/m+\lambda m/h^2)=o(\theta^2/h).
\]
Indeed \((\varepsilon^2/m)h/\theta^2=3^{2/3}(h/m)^{5/3}\) and \(m\le C\varepsilon^2\). The integrated error bound for \(H'\) uses \(C\theta^3\) in place of \(\nu\). On a segment of length \(h/\theta\) in either direction from \(W_*\) we have \(H\le1/8\) eventually by the Lipschitz bound and \(h/\theta\le C m/\varepsilon\to0\). The integral of \(|e_1|\) is \(O(\theta^2 h)=o(h)\). If \(|s(W_*)|\ge c_1\theta\) along a subsequence, take the decreasing direction. The upper derivative bound leaves \(\eta s\le-c_1\theta/2\) up to distance \(h/\theta\), which forces thickness below its minimum. Thus \(s(W_*)=o(\theta)\).

On the forward interval of that length, \(s\le o(\theta)\), so \(H\le h+o(h)\) uniformly. Equation (12) then gives \(P'\le-c\theta^3/h^2\) throughout. Since \(P(W_*)\le o(\theta^2/h)\), on the second half \(S'\le-c'\theta^2/h\) by (7). Thus \(s\le-c''\theta\) on the final quarter while \(s\le o(\theta)\) on the entire interval. Integrating \(H'=g(S)+e_1\) gives a thickness strictly below \(h\) at its end. This contradiction proves (14). We now have \(E\le C\) everywhere.

## 4. The first departure from the trailing film

Write \(D=\varepsilon^2/m\), bounded below by a positive constant. At \(H\le K m\) for each fixed \(K>1\) we have
\[
                           |P|\le C_K D,\qquad |s|\le C_K\varepsilon .
                                                                         \tag{15}
\]
To see the slope estimate take a distance \(m/\varepsilon\) in the direction of decreasing thickness. This whole segment has small thickness by the Lipschitz bound. Equations (7), (13), (14) give \(S'\le C D\). The integral error in \(H'\) is \(O_K(\lambda m/\varepsilon)=o(m)\). Hence if \(|s|\) initially exceeds a large enough multiple of \(\varepsilon\), the thickness would become negative on this segment. This proves the slope bound. If \(P\) is initially below a sufficiently large negative multiple of \(D\), it remains so along a forward interval of length \(m/\varepsilon\) by (3), (14). Then \(S'\) is negative of that order. The initial slope bound, followed by integration of \(H'\), gives the same contradiction. The upper bound is (13).

On \(H\le K m\) use any origin \(W_0\) there and the variables
\[
 X=\varepsilon(W-W_0)/m,\quad B=H/m,\quad U=s/\varepsilon,\quad
 V=(P-1)/D.
\]
On bounded \(X\)-intervals under this restriction, (7), (11), (14), (15) give
\[
 B_X=U+o_{L^1}(1),\qquad U_X=V+o_{L^1}(1),\qquad
 V_X=(B-1)/B^3+o(1).                                                 \tag{16}
\]
Indeed \(g(S)=s+O(s^2)\) and \(c(v)=1+O(v^2)\) on the slope range. The error \(e_1\) has local root mean square \(O(\lambda)\) on intervals of length comparable to \(m\) by (7), and \(\lambda/H\le C\varepsilon D\). All integrated errors tend to zero by subdivision including the two end intervals, using the local estimates centered at their endpoints. Equations (16) give compactness in the locally uniform topology on such intervals and ordinary ODE comparison up to any fixed upper level. For the latter, compare the integral equations by Gronwall, working on a compact positive range using (14). In particular a limiting orbit cannot pass below the bound in (14) before reaching the upper level.

Use the first crossing of \(|B-1|=1/2\) as origin. It exists since \(H\to m\) at the trailing end and \(H\) eventually reaches one. The limiting orbit on \(X\le0\) stays between \(1/2\) and \(3/2\), with \(U,V\) bounded. The quantity
\[
             (B-1)V-U^2/2
\]
has derivative \((B-1)^2/B^3\) and is bounded there. Hence \(B\to1\) at \(-\infty\) by integrability and uniform continuity. Translation compactness in the limiting ODE gives \(U,V\to0\) there. The one-dimensional unstable manifold consists of two nonconstant orbits and the equilibrium. The decreasing orbit has \(B<1,\ U<0,\ V<0\) at first, and retains all three signs since \(V'<0\). It crosses below any fixed positive lower bound in finite time. This contradicts (14) by (16), taking a lower threshold strictly below that bound and comparing up to it. Thus the limit is the increasing Bretherton orbit with \(B(0)=3/2\). For each fixed \(K>2\) the forward comparison reaches \(B=K\) with convergence of the crossing data by transversality.

We will propagate both curvature and first integral. Define
\[
 J=R c(g(S))-1+P\,G(H).                                             \tag{17}
\]
In the ranges used here \(S\) lies in the original inverse range enlarged slightly, as shown after (7). Since \(d(c\circ g)/dS=-g(S)\), (7) gives
\[
 J'=(PR-c(g(S)))(H'-g(S))
         +g(S)(c(v)-c(g(S)))+G(H)P'
         +O(\lambda |g(S)|/H).                                      \tag{18}
\]
In particular, on intervals of length \(l\) in \(H\asymp h\le1/8\), (3), (5), (7) and (14) give
\[
  |\Delta P|\le C\lambda l/h^2,\qquad
  |\Delta J|\le C\lambda(l/h+1).                                    \tag{19}
\]
They hold also on compact ranges away from the wall and axis with corresponding constants. In inner variables, whenever \(B,U,V\) stay bounded, Taylor expansion at \(S=-a\) gives
\[
                  J/\varepsilon^2=BV-U^2/2+o(1).                   \tag{20}
\]
Indeed \(c(g(-a+s))=1-s^2/2+O(s^3)\) and \(P H^2=O(Dm^2)=o(\varepsilon^2)\). At the first outgoing level \(K m\) the iterated limits, first along the solution sequence and then \(K\to\infty\), of \(V,J/\varepsilon^2\) are \((A_0,Q_0)=(\kappa,\kappa\beta)\).

## 5. Propagation to the macroscopic scale

We give a common outgoing argument. Suppose that on an inner region the limiting solution is either the increasing orbit above or a neck of [neck.md](neck.md) with outgoing parameters \(A>0,Q\). At its outgoing level \(H=K m\), \(s>0\) for fixed large \(K\) and sufficiently small \(\varepsilon\), and \(V,J/\varepsilon^2\) have the iterated limits \(A,Q\). These follow from (16), (20).

Take \(d_0>0\) sufficiently small and let \(d=d_0\min(1,1/D)\), so \(Km<d\) eventually for each fixed \(K\). Continue toward larger \(W\) from the outgoing level to the first \(H=d\), while \(H\ge Km/2\) and \(P-1\ge AD/2\). Since \(c(v)\le1\), (7) gives \(S'\ge c D\) after reducing \(d_0\), by \(\lambda/H\le C\varepsilon D/K\). In distance \(l\) from the initial level, \(g(S)\ge c D l\). Integrate (7) using \(\sup H\le Km+L l\) and absorb the error \(C\lambda(Km+l)\) to get
\[
                         H\ge 3Km/4+c' D l^2 .
\]
Here \(\lambda^2/D=o(m)\). Thus
\[
 |\Delta P|\le C\lambda\int_0^\infty(Km+D l^2)^{-2}\,dl
                       \le C K^{-3/2} D .                           \tag{21}
\]
This closes the continuation for large \(K\), and \(d\) must be reached in finite length. In the same range (18), (5) and the integrated bound for \(|e_1|/H\) give
\[
 |\Delta J|\le C\lambda\left(1+\int_0^\infty(Km+D l^2)^{-1}\,dl\right)
                   \le C\lambda+C\varepsilon^2/\sqrt K.             \tag{22}
\]
All constants in (21)–(22) can be fixed independently of large \(K\).

If \(D\to\infty\), apply this to the first outgoing orbit. The endpoint satisfies \(H=d\to0\) with \(H/m=d_0/\varepsilon^2\), so (9) gives \(HP\to0\), contrary to \(HP\ge d_0 A/2\). This excludes \(\alpha=0\). We henceforth have \(m\asymp\varepsilon^2\), \(D\to1/\alpha\in(0,\infty)\).

Now choose a sufficiently small fixed \(d>0\) independent of the sequence. By the same argument and taking \(K\to\infty\) after the sequence limit, at the outgoing crossing of \(H=d\) we have
\[
                  P\to1+k,\quad J/\varepsilon^2\to Q,\qquad
                  k=A/\alpha>0.                                    \tag{23}
\]
For precision one can use the same crossing for all fixed large \(K\). Choose the first crossing of \(d\) after a fixed point on the outgoing portion of the inner orbit. Each fixed level \(K m\) is reached before it by (16) with bounded \(B\) up to that level. Equations (21)–(22) then refer to that crossing, whether or not the actual thickness is pointwise monotone between levels. Moreover \(s>0\) at the crossing.

## 6. The outer arc and the next incoming data

Translate the coordinate so the crossing of (23) is at zero. On compact ranges separated from wall and axis the estimates give the limiting system
\[
 H'=g(S),\quad S'=1+k-c(g(S))/(1-H),\quad
 (1-H)c(g(S))-1+(1+k)G(H)=0.                                       \tag{24}
\]
Indeed \(P\) varies by \(O(\lambda)\) on bounded lengths there by (3), and \(H'-g(S)\) has integral of absolute value \(O(\lambda)\) by (7). The pressure is initially bounded so \(S\) has bounded derivative. Compactness and passage to the limit give (24), with the last identity from (17), (19). The same estimates show
\[
                    J/\varepsilon^2=Q+o(1)                         \tag{25}
\]
on every bounded interior arc. If the averaging width in (7) is reduced on such an arc, the resulting \(O(\lambda)\) change of \(J\) preserves (25).

Here and below convergence holds along the limiting arc as long as its radius stays strictly between zero and one and the tangent is admissible. More explicitly \(\cos\varphi+a\sin\varphi=1/d(v)\ge c_L>0\) on all original curves, with \(|v|\le L\). In a slightly larger slope range the ODE (24) is smooth. The converging initial data and the vanishing integrated errors give uniform convergence on compact subarcs by Gronwall up to the first exit from an enlarged compact range of \(H,S\). An exit in slope past the original closed range is impossible by the last observation after (7). Thus if the proposed continuation reaches a tangent outside that closed range while the other bounds are strict, the sequence itself is impossible. At the starting radius \(r=1-d\), (24) and \(s>0\) fix the initial angle uniquely. Indeed \(1-c\) is positive of order \(d\), and \(c(g(S))\) is strictly decreasing for \(s>0\) by its derivative \(-g(S)\).

Along this arc
\[
              \cos\varphi=\frac{1-k+(1+k)r^2}{2r},\qquad
              \frac{dr}{ds_{\rm arc}}=-\sin\varphi .
\]
For \(k>1\) the right side in the first identity drops from one to minus one as \(r\) decreases from one to \((k-1)/(k+1)>0\). The initially positive \(\sin\varphi\) stays positive on the open arc. Before reaching its endpoint \(\cos\varphi+a\sin\varphi\) drops below \(c_L\). This happens at finite arclength and with strictly positive radius, contradicting continuation as above. Thus \(k>1\) is impossible. If \(k=1\), we already have the desired identification \(\alpha=A\).

For \(k<1\) the predicted curve returns to \(r=1\) after one unduloid period. Squaring the first identity and using \(dr/ds_{\rm arc}\) gives two simple turning radii \(1\) and \((1-k)/(1+k)\). The curvature equation gives the smooth turn. The cosine stays positive. Up to the return crossing at \(H=d\) the arc is compactly separated from the wall and axis. If it ever leaves the admissible slope range, the preceding argument gives a contradiction. Otherwise there are actual return crossings at \(H=d\) with
\[
                 s<0,\qquad P\to1+k,\qquad J/\varepsilon^2\to Q.     \tag{26}
\]
To see this take the outer arc a little past its transverse crossing, still away from the wall and axis, and use continuity and uniform convergence. A violation of the slope condition on that additional arc would itself contradict the assumed sequence.

We propagate (26) toward the next inner region. Fix \(K_0\) sufficiently large depending on \(Q,k,\alpha\). Up to the first \(H=K_0 m\), use continuation with
\[
 |P-1-k|<k/2,\qquad |J|<(2|Q|+2)\varepsilon^2,\qquad H\le2d.
\]
By (17),
\[
             1-c(g(S))=\frac{(P-1)H-PH^2/2-J}{1-H}.
\]
For \(d\) small and \(K_0\) large the right side is bounded above and below by positive constants times \(H\). Thus \(s\) stays negative by continuity, and \(-s\asymp\sqrt H,\ -g(S)\asymp\sqrt H\) by Taylor expansion at \(-a\).

Starting at \(H=h\) and continuing to \(H=h/2\), allowing \(H\le2h\), the time needed is at most \(C\sqrt h\), and \(2h\) cannot be reached. Indeed (7) gives
\[
                 H(W+l)\le h-c\sqrt h\, l+C\lambda(l+h)
\]
throughout this band, and \(\lambda=o(\sqrt{K_0m})\). The estimates also apply to a partial band if the continuation inequalities stop first. Equation (19) therefore costs at most \(C\lambda h^{-3/2}\) in pressure and \(C\lambda h^{-1/2}\) in \(J\) per band. Sum over dyadic levels down to \(K m\) for any \(K\ge K_0\) (using a final partial band). With \(m\asymp\varepsilon^2\) this gives uniformly
\[
 |P-(1+k)|\le o(1)+C K^{-3/2},\qquad
 |J/\varepsilon^2-Q|\le o(1)+C K^{-1/2}.                             \tag{27}
\]
Taking \(K_0\) large closes both continuation inequalities. The possible upward excursion at each level is at most \(C\lambda h\) by the displayed bound, so the overall \(2d\) cutoff is also avoided. All levels down to \(K_0m\) are reached. The bounds hold between crossings with \(K\) comparable to \(H/m\) on the relevant band. For the final partial band its starting level can be taken in \([K_0m,2K_0m]\), with the same bounds by continuation to \(K_0m\).

Use the first such \(K_0m\) crossing as the next origin of \(X\) in (16). We detail the compactness on the negative half-line. The distance in \(X\) from (26) to this origin tends to infinity by the fixed Lipschitz bound and \(d-K_0m\to d\). For any fixed \(T>0\), on \([-T,0]\) let \(B_{\max}\) be the maximum of \(B\). The estimate \(|g(S)|\le C\sqrt H\) and the integrated error in (7) give
\[
                 B_{\max}\le K_0+C T\sqrt{B_{\max}}
                                  +C\lambda(T/\varepsilon+B_{\max}).
\]
Here \(\sqrt m/\varepsilon\) is bounded. Hence \(B_{\max}\le C_T\). Equations (15)–(16) give subsequential convergence on the entire negative half-line. The limiting orbit satisfies \(B\ge K_0,\ U\le-c\sqrt B\), so \(B\to\infty\) as \(X\to-\infty\). By (20), (27), its incoming limits are
\[
                 \lim_{X\to-\infty}V=A,\qquad
                 \lim_{X\to-\infty}(BV-U^2/2)=Q,
\]
since \(k\alpha=A\). The estimates (27) are used first on each fixed negative \(X\), with the dyadic band comparable to the limiting \(B(X)\), then as \(X\to-\infty\).

## 7. Iteration

The incoming pair of the first such return is \((A_0,Q_0)\) by §4. In particular \(Q_0>A_0>0\). By [neck.md](neck.md) the only positive incoming orbit with these two limits is the specified neck up to translation, and its minimum is strictly greater than one. The translate is fixed by \(B(0)=K_0,\ U(0)<0\), taking \(K_0\) larger than the neck minimum. By (16) and ordinary continuous dependence the actual profiles continue in the limit around that minimum to every fixed outgoing level \(K\) on its positive-slope side. Concretely compare on the bounded \(X\)-interval up to slightly beyond that level using a larger upper cutoff and (14). The limiting solution meets the level transversely, so the crossing data converge. The distance to the physical endpoint of the surface in inner coordinates cannot obstruct this comparison since there \(H=1\). This supplies the hypothesis of §5 with \((A_1,Q_1)\).

Repeat with each next incoming pair. Every passage uses only a fixed finite amount of limiting data, and one may extract a further subsequence at each step. For a given finite \(\alpha\), [neck.md](neck.md) gives a least \(j\) with \(A_j\ge\alpha\), since \(A_j\to\infty\). The \(j\) earlier strict inequalities force \(j\) returns by §§5–6. At the next outgoing arc \(k=A_j/\alpha\ge1\), and §6 excludes strict inequality. Hence \(\alpha=A_j\), as claimed. \(\square\)

Only a fixed direction and uniform graph bound were used to exclude a non-admissible limiting tangent in §6 and to obtain the strip geometry and flux estimates above. The proof does not assert such a direction exists for an arbitrary sequence in the full class.

## 8. A sharp geometric consequence for the full class

Let \(\varphi\) be the continuous lift of the tangent angle from the trailing film to the nose, with \(\varphi(-\infty)=0\) and \(T=(-\sin\varphi,\cos\varphi)\) in the \((r,z)\) plane. The end conditions and orthogonal tip give \(\varphi_{\rm tip}=\pi/2\bmod 2\pi\). Write
\[
 \mathcal A=\sup\varphi-\inf\varphi,\qquad
 b_0=\pi/2,\qquad
 b_N=\pi/2+\arcsin(A_{N-1}/A_N)\quad(N\ge1).
\]

**Corollary.** For every sequence in the full class with a finite limit \(\alpha\) of \(m/\varepsilon^2\),
\[
 \liminf\mathcal A\ \ge\
 \begin{cases}
       b_N & \alpha=A_N,\quad N\ge0,\\
       \pi & \alpha\notin\{A_j:j\ge0\}.
 \end{cases}                                                        \tag{28}
\]
For every \(N\) the lower bound \(b_N\) is attained in the limit by the corresponding family of finite_direct.md. Moreover \(\pi-b_N\sim\sqrt{2/(3N)}\). In particular any fixed angular spread below \(\pi\) by a positive gap allows only finitely many finite limit values. The second line is a necessary condition on a hypothetical additional limit.

**Proof.** If any subsequence has \(\mathcal A\le\pi-\delta\) for some fixed \(\delta>0\), the lift ends at \(\pi/2\). Its range therefore lies in an interval with midpoint \(\theta\in[\delta/2,\pi/2-\delta/2]\) and length at most \(\pi-\delta\). After extraction the midpoints converge to a fixed \(\theta_*\) in that range. With \(a=\tan\theta_*\), we have
\[
      \frac{dW}{ds_{\rm arc}}=\cos\varphi+a\sin\varphi
        =\frac{\cos(\varphi-\theta_*)}{\cos\theta_*}
        \ge\sin(\delta/4)>0
\]
eventually. This gives exactly the uniform graph assumption. The theorem identifies \(\alpha=A_N\) and in particular proves the second line of (28).

For \(N\ge1\) the \(N\)-th returning outer arc in §6 has \(k=A_{N-1}/A_N\). The minimum of \((1-k+(1+k)r^2)/(2r)\) on its period is \(\sqrt{1-k^2}\), achieved at \(r=\sqrt{(1-k)/(1+k)}\). The returning half thus has angle minimum \(-\arcsin k\). This angle lies on a compact interior piece by taking the crossing thickness \(d\) small. On that piece (7) and (24) give convergence in \(L^2\) of actual slopes to the smooth limiting slope. The chosen lifts are in the common angular interval around \(\theta_*\) of length less than \(\pi\), so there is also \(L^2\) convergence of angles. In every neighborhood of the limiting angle minimum there are actual values arbitrarily close to that angle in the limit. Since the tip angle is \(\pi/2\), this proves the first line whenever the liminf is below \(\pi\), by applying the argument along a subsequence attaining it. The other cases follow from the endpoints or \(b_N<\pi\).

For the constructed branches the axial graphs converge in \(C^2\) on the trimmed collars to the unduloids. Near their endpoints the slopes are \(O(d_1+\varepsilon)\) within a reference distance \(d_1\) by the comparisons in finite_direct.md §3, including the \(O(\varepsilon)\) shifts of the inner parabolas. On the trailing end and on the spherical cap the angle stays in \([0,\pi/2]\). Taking the sequence limit then \(d_1\downarrow0\), the most negative limiting slope angle is \(-\arcsin(A_{N-1}/A_N)\), as the \(A_j\) increase. This proves attainment, with the monotone branch giving \(b_0\). Finally (4) of neck.md gives \(1-A_{N-1}/A_N\sim1/(3N)\). The small-angle expansion of cosine proves the stated asymptotic. \(\square\)
