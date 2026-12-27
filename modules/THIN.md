# Classification of monotone thin films in PC-90882

We prove (L-mono) using the local energy theorem of ENERGY.md and, only in §6, the following axial estimate. For any meridian point \((R_*,z_*)\) and any \(R_*\le a\le a_0\), the companion note ../modules/axis.md proves
\[
                 \int_{B_{100a}(0,z_*)\cap\Omega}|D u|^2\le C a.
                 \tag{Ax}
\]
Section 6 uses the resulting cap convergence. All other steps are independent of (Ax).

Use \(\varepsilon=(3\mathrm{Ca})^{1/3}\), \(m=h_\infty\), \(W=z+1-r\), \(H(W)=1-r\) on the interface, \(R=1-H\). As in ENERGY.md, \(m\le H\le1,\ 0\le H'\le1\). Use its smooth width \(k\), satisfying \(H/11\le k\le H/9,\ |k'|\le1/9\). We will use the following notation for tangent variables:
\[
 d(v)=\sqrt{v^2+(1-v)^2},\quad
 f(v)=(2v-1)/d(v),\quad F=f(H'),\quad
 c(v)=(1-v)/d(v).
\]
The smooth strictly increasing map \(f:[0,1]\to[-1,1]\) has \(f'(v)=d(v)^{-3}\). Its inverse \(g\) satisfies \(g(-1)=0,\ g'(-1)=1\).

## 1. Pressure and angle on ordinary strips

Define \(P(W)\) as the negative weighted mean of the physical pressure \(p\) on a ball in the meridional plane centered at \(r=1-k,\ z=W-k\), of radius \(k/8\). Use a fixed smooth radial kernel with integral one, scaled in planar measure. The ball lies in the liquid. This definition continues past the nose. Then
\[
 |P'(W)|\le C\mathrm{Ca}/H(W)^2,\qquad P(-\infty)=1/(1-m).
 \tag{1}
\]
For any \(W_0\) let \(h=H(W_0)\). On \(|W-W_0|<h/4\), restrict to \(\max(R(W),1/16)<r<1\). In scaled meridional coordinates divided by \(h\) this is a uniformly Lipschitz, uniformly star-shaped strip as in ENERGY.md. The local energy there is bounded. The Stokes equation tested with compactly supported axisymmetric fields gives \(\|p+P(W_0)\|_{L^2(dr\,dz)}\le C\mathrm{Ca}\). Indeed use the planar divergence right inverse on the strip, with both components divided by \(r\), so the three-dimensional divergence times \(r\) is the prescribed zero-mean function. The term involving \(1/r\) is bounded by the scaled Poincaré inequality and \(r\ge1/16\). This first bounds the deviation from the strip mean, which also bounds the deviation from the chosen mean by Cauchy–Schwarz. Differentiating the smooth kernel gives (1), using \(|k'|\le1/9\). The far-field condition gives the stated limit.

At an interface point with \(H(W_0)=h\le1/4\), the following distributional estimates hold on \(I=(-1/5,1/5)\), with \(x=(W-W_0)/h\):
\[
 \partial_x F=h\{P(W)-c(H')/R\}+e,\qquad
 |\langle e,\varphi\rangle|\le C\mathrm{Ca}\|\varphi\|_{H^{1/2}(\mathbb R)}
 \quad(\varphi\in C_c^\infty(I)).
 \tag{2}
\]
Exactly the same holds with constants depending on the compact range when \(h,R(W_0)\) are bounded below, on a sufficiently short interval \(I\). For this version truncate the strip at any fixed radius below \(R(W_0)/2\), decrease the axial half-width if necessary, and connect to the pressure ball by a bounded chain of overlapping patches.

To verify (2), let \(T=(-H',1-H')/d(H')\) be the meridional unit tangent toward the nose and \(n=(-(1-H'),-H')/d(H')\) the outward liquid normal. Write \(K=-\operatorname{div}_\Sigma n\). Rotation of the curve gives \((R T)'=d(H')(R K n+e_r)\). Projection on \(-e_r-e_z\) gives \((R F)'=R K-d(H')\), hence \(F'=K-c(H')/R\). To estimate \(K-P(W_0)\), take an axisymmetric test field with trace
\[
                     (-e_r-e_z)\,\varphi(x)/R(W)
\]
on the free surface, supported in the strip away from its artificial sides and the wall. Its planar gradient has \(L^2\) norm bounded by \(C\|\varphi\|_{H^{1/2}(\mathbb R)}\). This is the half-plane trace right inverse in coordinates flattened by the uniformly Lipschitz graph, followed by a fixed cutoff in scaled coordinates. The factor \(1/R\) has bounded scaled Lipschitz norm. The stress equation and divergence theorem then give (2) with \(P(W_0)\). Indeed \(n\cdot(-e_r-e_z)=1/d\) cancels the arclength factor, and the bulk terms use the local \(L^2\) bounds on \(p+P(W_0)\) and \(\mathrm{Ca}\,D u\). Replacing this constant by \(P(W)\) costs \(O(\mathrm{Ca})\) by (1).

We record two elementary consequences. On any strictly smaller interval, in the scaled variable,
\[
 \inf_a\|F-a\|_{H^{1/2}}\le C\big(h|P(W_0)|+h+\mathrm{Ca}\big),
 \qquad h|P(W_0)|\le C .
 \tag{3}
\]
The second follows by testing (2) with a fixed smooth bump of nonzero integral and using \(|F|\le1\). For the first, the derivative bound in the dual of supported \(H^{1/2}\) first bounds \(F-\operatorname{avg} F\) in \(L^2\) by testing with the primitive of each zero-mean \(L^2\) function on an intermediate interval. Multiply the centered function by a smooth cutoff inside that interval and use the Fourier inequality \(\|v\|_{H^{1/2}}\le C(\|v\|_2+\|v'\|_{H^{-1/2}})\) on the line. This argument also shows that \(F\) differs from a primitive of the main term in (2), up to a constant, by \(O(\mathrm{Ca})\) in local scaled \(H^{1/2}\).

Choose an even nonnegative smooth kernel \(\chi\) of integral one supported in \((-1,1)\) and put
\[
 S(W)=\int\chi(t)F(W+k(W)t)\,dt .
\]
Use this only for \(H\le1/4\). Differentiation, (2), and (1) yield
\[
 S'=P(W)-\int\chi(t)(1+k't)
       \frac{c(H'(W+kt))}{R(W+kt)}\,dt+O(\mathrm{Ca}/H).
 \tag{4}
\]
The weights in the integral are nonnegative and sum to one. In particular the integral lies in \([0,1+C H]\). On any interval \([a,b]\) in \(H\le1/4\),
\[
 0\le \int_a^b(1+S)\,dW\le C H(b).
 \tag{5}
\]
Indeed \(1+F\le C H'\), the changes of variable \(W\mapsto W+k(W)t\) have derivatives bounded below, and \(H(b+k(b))\le2H(b)\).

## 2. The flat-strip limit

Suppose \(h=H(W_0)\to0,\ \varepsilon\to0\). Then
\[
                            hP(W_0)\longrightarrow0 .
 \tag{6}
\]
For any fixed \(L>0\), scale \(W-W_0=h x,\ 0\le x\le L\). Here \(h\le H\le(1+L)h\), so (1) makes \(hP\) asymptotically constant. In (4) the averaged curvature term times \(h\) tends to zero, as does the error. Since \(|S|\le1\), any subsequential limit of \(hP(W_0)\) has absolute value at most \(2/L\). Send \(L\) to infinity.

For the more precise limit suppose also that \(m/h\) stays bounded below and \(1+S(W_0)\to0\). Then
\[
        \frac{h^2}{\varepsilon^3}P'(W_0)
                   = 1-\frac m h+o(1).
 \tag{7}
\]
We justify this in detail. In the coordinates \(x=(W-W_0)/h,\ Y=(1-r)/h,\ Z=(z-W_0)/h=x-Y\), the scaled liquid has \(0<Y<H(W_0+hx)/h\). On each bounded \(x\)-interval the thickness is bounded above and below by fixed positive multiples of \(h\). By (1), (3), (4), and (6), \(F\to-1\) in local \(H^{1/2}\) in \(x\), since its local constants on overlapping intervals agree in the limit and its average at \(0\) tends to \(-1\). The Lipschitz inverse gives \(H'\to0\) in that same space. Thus the scaled strip converges uniformly on compact intervals to \(0<Y<1\), and \(k/h\to1/10,\ k'\to0\) at the center by the smoothing formula in ENERGY.md. For \(k'\), differentiate \(10k=\int H(W-kt)\chi_0(t)\,dt\), where \(\chi_0\) is the fixed width kernel.

Use velocity components \((-u_r,u_z)\) and pressure \(\widehat p=h(p+P(W_0))/\mathrm{Ca}\). The scaled velocities are bounded in local \(H^1\) up to the boundary and the pressure in local \(L^2\), by ENERGY.md, the strip estimate and (1). Extend the velocities by reflection on the uniformly Lipschitz strips in \((Y,x)\), and the pressures by zero. Extract weak limits on each bounded set and a common subsequence on compact sets, with strong local \(L^2\) convergence of the velocities. Integrals of the derivatives on the moving regions converge weakly on fixed test functions because the characteristic functions converge strongly in \(L^2_{\rm loc}\). Boundary velocity traces converge in local \(L^2\) by compactness of the trace on the flat line and the fundamental theorem of calculus between the graph and the line. Hence the wall value is \((0,-1)\) and the limiting normal velocity is zero on \(Y=1\), by \(H'\to0\) and the uniform trace bounds.

Test the scaled momentum equation with a fixed smooth field vanishing at the wall, compactly supported in \((Y,Z)\) up to the wall and tangent to the limiting flat interface. Extend each test from the flat strip with a cutoff to \(0\le Y<2\), so the tested \(x=Y+Z\) range stays bounded. In the weak formulation the remaining boundary term is the trace of the test field dotted into \(n\), times the scaled traction \(h(K-P(W_0))/\mathrm{Ca}\), with the surface measure factor. On compact intervals this traction, paired in the \(x\) coordinate, is bounded on supported \(H^{1/2}\) by the proof of (2) and (1). The factor \(R\,d\, n\cdot V\) tends to zero in \(H^{1/2}\). Indeed \(d\,n=(-(1-H'),-H')\) in the original components, \(H'\to0\) in local \(H^{1/2}\), and the smooth test trace on the graph is uniformly Lipschitz and converges uniformly. Its component vanishing on the flat line thus converges to zero in \(H^{1/2}\) by interpolation. A partition of unity on a fixed compact set suffices. The cylindrical terms vanish since \(r\to1\) and the scale is \(h\). We obtain the flat Stokes system with zero tangential traction on \(Y=1\).

Passing (1) of ENERGY.md to the limit in distributions gives the tilted flux \(-\ell\), where \(\ell=\lim m/h\). The limiting field has uniformly bounded \(H^1\) norms on every unit length by the absolute local energy bound and the flat limit, and so has the same flux on vertical sections by divergence and impermeability. Its unique possible form is
\[
 U_Y=0,\quad U_Z=-1+3(1-\ell)(Y-Y^2/2),\qquad
 \partial_Z\widehat p=-3(1-\ell),\quad \partial_Y\widehat p=0 .
\]
Indeed subtract this solution. The difference has zero flux and a stream function zero on both horizontal walls. Test with the velocity generated by this stream function times a longitudinal cutoff equal to one on \([-L,L]\), vanishing outside \([-2L,2L]\), with first and second derivative bounds \(C/L,C/L^2\). The cutoff may be the fourth power of a fixed nonnegative profile so that its derivatives have the same bounds times the square root of the cutoff. Wall Poincaré for the stream function and Young's inequality give total squared symmetric gradient on \([-L,L]\) bounded by \(C/L\), using the uniform unit-interval bounds. The difference is therefore a rigid motion zero on one wall. This test is admissible in the pressure formulation by \(H^1\) approximation with zero wall and zero normal traces on the flat sides.

Finally the smoothed pressure derivative is a pairing of \(\widehat p\) with the differentiated smooth kernel in the fixed scaled coordinates. The kernel converges smoothly since \(k/h\to1/10\) and \(k'\to0\). Thus \(h^2P'/\mathrm{Ca}\to3(1-\ell)\), proving (7) by subsequences.

## 3. The inner front when \(m\le C_0\varepsilon^2\)

Throughout this section suppose \(m\le C_0\varepsilon^2\). Fix \(K>2\) and take any \(W_*\) with \(H(W_*)\le K m\). On the entire preceding interval of length \(m/\varepsilon\) one has \(m\le H\le Km\). The oscillation of \(P\) there is at most \(C\varepsilon^2/m\) by (1). Average (4) against a smooth bump of integral one supported on this interval, rescaled from a fixed bump. The average of \(S'\) has absolute value at most \(C_K\varepsilon^2/m\) by integration by parts using (5) on \(S+1\). The curvature integral in (4) is bounded by 2, and the error by \(C\varepsilon^3/m\). Consequently
\[
 |P(W_*)|+|S'(W_*)|\le C_{K,C_0}\varepsilon^2/m,\qquad
 0\le 1+S(W_*)\le C_{K,C_0}\varepsilon .
 \tag{8}
\]
The second estimate follows by applying the first throughout the preceding interval and using (5) once more. In particular (7) applies uniformly on \(H\le Km\) by the sequential criterion.

Choose \(W_2\) with \(H(W_2)=2m\). Set
\[
 X=\varepsilon(W-W_2)/m,\qquad
 B=H/m,\qquad U=(1+S)/\varepsilon,\qquad
 V=(P-1)m/\varepsilon^2 .
\]
On \(B\le K\), \(U,V\) are bounded with uniformly bounded first derivatives in \(X\), by (1) and (8). On every bounded subinterval in this region,
\[
 B_X=U+o_{L^1}(1),\qquad
 U_X=V+o(1),\qquad
 V_X=(B-1)/B^3+o(1).
 \tag{9}
\]
For the first identity, (3), (8) and the definition of \(S\) give a root mean square bound \(C_K\varepsilon^2\) for \(F-S\) on each interval of length \(c m\) in \(W\) with sufficiently small fixed \(c\). Indeed the deviation of \(F\) from its local constant is bounded by (3), and \(S\) averages \(F\) on a comparable interval. One may also compare \(S\) to its value at the center by (8). These estimates hold on intervals ending at the cutoff \(B=K\), since (3) only needs the bound on \(P\) at the center. Subdivide any bounded interval in \(X\) into \(O_K(1/\varepsilon)\) such pieces, with possible shorter ends. The \(L^1\) error after division by \(\varepsilon\) tends to zero. Use \(H'=g(F)\), the Lipschitz bound on \(g\), and \(g(S)=1+S+O((1+S)^2)\). For the second identity the weighted integral in (4) is \(1+o(1)\) uniformly, by (3), (8), the smoothness of \(c\), and \(R=1-O_K(m)\). The error in (4) after multiplication by \(m/\varepsilon^2\) is \(O(\varepsilon)\). The third identity follows from (7).

These estimates imply compact convergence along subsequences up to any fixed level \(K\), with \(B(0)=2\), to the system \(B'=U,\ U'=V,\ V'=(B-1)/B^3\). For clarity, first extract on the negative half-line, where \(B\le2\). Both \(U,V\) are bounded there, \(U\ge0\), and \(B\) has a limit in \([1,2]\) at \(-\infty\). Since \(V'\ge0\) and \(U\) is bounded, \(V(-\infty)=0\), which forces \(B(-\infty)=1\). Boundedness of \(B\) then gives \(U(-\infty)=0\). No finite point can have \(B=1\), by ordinary differential equation uniqueness. This identifies the increasing orbit in the problem with translate fixed by \(B(0)=2\). It has \(U,V>0\) at every finite point. This uses only the stated one-dimensional unstable manifold at \((1,0,0)\).

For positive \(X\), stop at the first crossing of \(B=K\). On any bounded stopped interval, (9) and Gronwall's inequality compare the triple uniformly to the unique continued orbit with the limiting initial values. That orbit reaches \(K\) at a finite time \(X_K\) with positive derivative, so the stopping times converge to \(X_K\). Writing \(W_K\) for the crossing and \(\kappa_K\) for the curvature of the limiting orbit at \(X_K\), we have
\[
          P(W_K)=1+(\kappa_K+o(1))\,\varepsilon^2/m,\qquad
          \kappa_K\longrightarrow\kappa>0\quad(K\to\infty).
          \tag{10}
\]
The uniqueness just used removes any need to choose subsequences in (10).

## 4. Propagating the pressure and excluding films thinner than order \(\varepsilon^2\)

Put \(D=\varepsilon^2/m\ge1/C_0\). Take \(\delta>0\) small enough depending on \(C_0,\kappa\) and constants in (4). Let
\[
                      h_*=\delta\min(1,D^{-1}).
\]
For any fixed large \(K\) one has \(Km<h_*\) eventually. From \(W_K\) up to the first \(H=h_*\), as long as \(P\ge1+\kappa D/2\), equation (4) gives \(S'\ge cD\), because \(CH\le C\delta\) and \(\mathrm{Ca}/H\le C\varepsilon D/K\). Integrating and using (5) gives
\[
            H(W)\ge c\big(Km+D(W-W_K)^2\big).
\]
Thus (1) yields
\[
 |P(W)-P(W_K)|
 \le C\varepsilon^3\int_0^\infty\frac{dt}{(Km+D t^2)^2}
 \le C K^{-3/2}D .                                                   \tag{11}
\]
The constants in this estimate are independent of \(K\). Choose \(K\) large so \(\kappa_K>3\kappa/4\) and \(CK^{-3/2}<\kappa/8\). Then (10) and (11) exclude a first downward crossing of \(1+\kappa D/2\). The estimates therefore hold all the way to \(h_*\).

If \(D\to\infty\) along a subsequence, at the endpoint \(h_*P\ge\delta\kappa/2\), contrary to (6). We have proved that along any thin sequence
\[
                       m\ge c\varepsilon^2                           \tag{12}
\]
eventually. Indeed failure would give a subsequence with \(m/\varepsilon^2\to0\), to which this section applies with \(C_0=1\).

If \(D\to D_0\in(0,\infty)\), choose a fixed \(d>0\) strictly below the limiting value of \(h_*\). Equations (10)–(11), taking the sequence limit first and then \(K\to\infty\), give
\[
                      P\big|_{H=d}\longrightarrow 1+\kappa D_0 .
                      \tag{13}
\]
This holds at every crossing of \(d\) prior to the first \(h_*\).

## 5. A uniform upper bound and wall tangency

For every sequence satisfying (12), including \(m/\varepsilon^2\to\infty\), (4) gives
\[
 \sup_{H\le d}P\le 1+C\big(d+m+\varepsilon^3/m+\varepsilon^2/m\big)
 \qquad(0<d\le1/4,\ m\le d).
 \tag{14}
\]
Indeed take any positive \(L\) above a sufficiently large multiple of \(d+m+\varepsilon^3/m\). If \(P\) reaches \(1+L\) at \(H\le d\), let \(W_a\) be the last \(P=1+L/2\) before the first such crossing. This exists by (1). Throughout the intervening interval \(S'\ge L/4\) by (4). As in (11), \(H\ge c(m+L(W-W_a)^2)\), giving
\[
             L/2\le C\varepsilon^3/(\sqrt L\,m^{3/2}).
\]
Hence \(L\le C\varepsilon^2/m\), proving (14). In particular \(S'\le C\) on \(H\le1/4\) by (4) and (12). Since \(1+S\ge0\), the area under its backward linear lower bound is at least \(c(1+S)^2\). Combining with (5) gives
\[
                       1+S\le C\sqrt H \qquad (H\le1/4).
                       \tag{15}
\]
In the outer limit at fixed positive thickness, (15) controls the average of the actual tangent variable \(F\). To infer pointwise tangency in a limiting smooth arc, one can instead integrate \(1+F\) over intervals ending at small thickness and use (2) with bounded pressure. We give the direct details below.

## 6. Matching the cap and concluding

We use §§2–4 of ../modules/axis.md through its identification of a cap of curvature \(k_{\rm cap}\in[0,2]\). These steps use only ENERGY.md, (Ax), and the local pressure argument of §1 above. In particular they precede the final tangency argument there. Every sequence has a subsequence on which \(H\) converges locally uniformly to a function zero for \(W\le W_a\), rising from zero to one on \((W_a,1)\). On this interval \(F\) converges strongly in local \(L^2\) to \(f(v)\) where \(v\) is the limiting slope. In the limit,
\[
                   c(v)= k_{\rm cap}(1-H)/2 ,
 \qquad P\longrightarrow k_{\rm cap}
\]
with pressure convergence locally uniform. For clarity, the pressure assertion follows directly from (1), (2), and convergence of curvature in distributions. The constant-curvature description comes from the zero first integral at the nose.

Now \(k_{\rm cap}=2\). Otherwise \(c(v)\to k_{\rm cap}/2<1\) as \(W\downarrow W_a\), and \(1+f(v)\) has a strictly positive limit there. At each fixed \(W>W_a\) close to \(W_a\), the limiting averaging range of \(S\) stays inside the cap since \(k(W)\le H(W)/9\le(W-W_a)/9\) in the limit. Strong \(L^2\) convergence on this range gives a lower bound on \(1+S\) independent of how close \(W\) is to \(W_a\). This contradicts (15), taking the sequence limit first and then sending \(W\downarrow W_a\). This argument uses (12), which was proved without any cap estimate.

The limiting slope is strictly positive for every \(0<H<1\), since \(c(v)=1-H\). Therefore at every fixed \(d\in(0,1)\), any points where \(H=d\) converge to the unique limiting crossing and satisfy \(P\to2\). If \(D=\varepsilon^2/m\to0\), (14) contradicts this for sufficiently small fixed \(d\). If \(D\to D_0\in(0,\infty)\), (13) gives \(2=1+\kappa D_0\). The remaining possibility \(D\to\infty\) was excluded in §4. Thus all monotone thin-film sequences satisfy
\[
                       \boxed{\displaystyle
        \frac{h_\infty}{(3\mathrm{Ca})^{2/3}}\longrightarrow\kappa .}
\]
This establishes (L-mono) independently of the existence construction. The automatic thinness in ../modules/axis.md also gives Beyond 1. The separate monotonicity argument for the earlier constructed branch supplies (E-mono), subject to that existence construction.
