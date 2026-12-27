# Continuous branches for arbitrary fixed collar count

**Theorem.** For every integer \(N\ge0\) there is \(\varepsilon_N>0\) such that for every \(0<\varepsilon=(3\mathrm{Ca})^{1/3}<\varepsilon_N\) there is a solution of PC-90882 in the full class with exactly \(N\) collars and
\[
 h_\infty=\varepsilon^2(A_N+O_N(\varepsilon^{1/3})).
\]
In order from film to nose their limiting axial curvatures are \(k_j^*=A_{j-1}/A_N\), and their limiting minimum bubble radii are \((1-k_j^*)/(1+k_j^*)\). The solutions can be selected continuously on that open interval. The branch with \(N=0\) is monotone.

This is an alternative proof of the existence result of [multicollar.md](multicollar.md). It uses the [neck theorem](neck.md), the [direct construction](independent.md), and the elementary collar comparison and matching computations (4)–(9) and §4 of multicollar.md. We adapt those computations to the arclength equation and give the uniform comparison of Stokes solutions below. No existence or estimate from the public manuscript [B] of [OVERVIEW.md](OVERVIEW.md) is required. We credit [B] for the cylindrical pressure split, matching by the first integral and the use of a divergence-preserving change of domain. Its branches with zero or one collar precede this work.

References I and C below indicate independent.md and multicollar.md respectively. We use I's notation for the graph, pressure split, arclength forcing \(f\) and Stokes equations. The fixed integer \(N\) can affect every constant. There is no assertion of a threshold uniform in \(N\), uniqueness in the full class, or exhaustion of limit points.

## 1. Reference intervals

For \(0<k<1\) let \(r_{\rm und}(z;k)\) be the constant-curvature solution of I(1) with \(K=1+k,\ r=1,\ r'=0\) at zero. The first integral \(J=0\) gives
\[
 (r')^2=\frac{4r^2}{(1-k+(1+k)r^2)^2}-1.
\]
The two roots \(r=1,(1-k)/(1+k)\) are simple. Between them the right hand side is positive. The travel time is finite by the square-root behavior at the ends. Reflection by the autonomous second-order equation gives a smooth periodic solution with a single nondegenerate radius minimum per period. At zero, \(1-r=kz^2/2+O(z^4)\). The period \(L_{\rm und}(k)\) is smooth by transverse return to \(r'=0\) and the nonzero second derivative. These conclusions are uniform on compact subintervals.

Put \(\tau=\varepsilon^{2/3}\). Use the parameters of C §1,
\[
 p=((M_j,a_j,\widehat L_j)_{1\le j\le N},\alpha,\widehat b,\widehat c),
 \quad
 p_*=((M_j^*,a_j^*,0)_{1\le j\le N},A_N,Q_N,0).
\]
Here \((M_j^*,a_j^*)\) are the minimum data of successive matched necks of neck.md. Use \((D_j,E_j)\) and \((U_j,V_j)\) for the incoming and outgoing parabola parameters \((A,Q)\) at the current neck minimum data. Put \((U_0,V_0)=(\kappa,\kappa\beta)\). Set \(m=\alpha\varepsilon^2,\ k_j=U_{j-1}/\alpha,\ L_j=L_{\rm und}(k_j)+\tau\widehat L_j,\ L_j^*=L_{\rm und}(k_j^*)\). The strict inequalities between the \(A_j\) allow a small parameter ball with all \(k_j\) in a fixed compact subinterval of \((0,1)\). Each neck's incoming curvature stays positive. Fix \(\sigma>0\) below \(\inf_p 1/\alpha\).

Use fixed centers \(\xi_N=0,\ \xi_{j-1}=\xi_j-L_j^*\). On \(\xi\le\delta\) use the reference map
\[
 z_p(\xi)=z_N+\xi-\sum_{j=1}^N (L_j-L_j^*)\chi_j(\xi)
\]
of C §1, where \(\chi_j\) goes from one to zero between \(\xi_{j-1}+3\delta\) and \(\xi_j-3\delta\). Take \(10\delta<\min L_j^*\) if \(N>0\) and \(\delta\) small as in I. Reduce the parameter ball to have \(1/2<z_p'<3/2,\ |\widehat L_j|,|\widehat c|<1/8\). Thus each center and its neighborhood move by translation. The cap fixes \(z_N\) as in I §3.

Use \(d=(\varepsilon^2+s^2)^{1/2}\), with \(s=0\) on the trailing half-line \(\xi\le\xi_0\) and otherwise the distance to the nearest center capped at \(\delta\). Put \(E=\exp(\sigma\min(\xi-\xi_0,0)/\varepsilon)\). Use the Banach norm
\[
 \|f\|_Y=\sup_\xi\varepsilon^{-3}d^2 E^{-1}\|f\|_{\gamma,I_\xi,d^2}
\]
on continuous functions vanishing at \(\xi=\delta+1\), with \(\gamma=1/2\) and intervals and scaled norms as in I §1. Completeness follows by local uniform convergence and passage in all the defining differences. Work in the ball of radius \(M\) with \(M\varepsilon^{2/3}\le1\). The smooth cutoff \(\chi\) is one on \(\xi\le\xi_0\) and within \(\delta/2\) of each center, and zero elsewhere beyond distance \(3\delta/4\). In the axial charts we solve
\[
 K_\xi=\mathrm{Ca}\,\chi L(h,m)
                    +\sqrt{(z_p')^2+h_\xi^2}\,f(\xi).                 \tag{A}
\]
Here \(L(h,m)\) is the function in I §1, used only on the cutoff support where \(z_p'=1\). Equation (A) is I(4) in these coordinates.

## 2. One interface parameter through the cap junction

For existence alone we could use I's radial parametrization. To obtain a continuous branch by a contraction we will compare two surfaces at the same \(\xi\), including near the junction. We arrange a regular \(C^{3,\gamma}\) parametrization through it so this comparison costs no derivative of \(f\).

Use \(K_0=2+2\varepsilon^2\widehat b,\ R_s=2/K_0,\ r_b=(R_s^2-(\delta-\tau\widehat c)^2)^{1/2}\) as in I §3. On the cap put \(t=\delta+1-\xi\) and use \(r=\rho(t),\ 0\le t\le1\), with \(\rho(1)=r_b\). The cap angle is denoted by \(V=-Z_r/\sqrt{1+Z_r^2}\), unrelated to the numbers \(V_j\). Let \(u\) be a trial value of \(V(1)\) close to \(r_b/R_s\), and \(K\) a trial function close to \(K_0\). Set
\[
 P_1=\sqrt{1-u^2}/u,\quad
 T(h,p,K)=(1+p^2)^{3/2}K-(1+p^2)/(1-h),\quad
 P_2=T(1-r_b,P_1,K(1)),
\]
\[
 P_3=T_hP_1+T_pP_2+T_K\sqrt{1+P_1^2}\,f(\delta)
\]
with derivatives evaluated at the same point. These are the graph derivatives \(h_z,h_{zz},h_{zzz}\) at the prospective junction because \(\chi=0\) there. Prescribe
\[
 \rho'(1)=P_1,\qquad \rho''(1)=-P_2,\qquad \rho'''(1)=P_3.
\]
Choose \(\rho'\) equal to \(r_b\) away from 1 except for a correcting bump. Interpolate by a smooth fixed cutoff to \(P_1-P_2(t-1)+P_3(t-1)^2/2\) on a sufficiently short fixed end interval. Subtract the integral change times a smooth bump of integral one supported in \((1/3,2/3)\). Since \(P_1\ge c_\delta>0\) and all jets are bounded, the interval can be fixed so \(\rho'\ge c'_\delta>0\) everywhere. Integrate from zero. This construction is smooth in the jets, equals \(r_b t\) near zero, and has bounded derivatives of every fixed order.

Replace I(9) by
\[
 \begin{split}
 V(t)&=\rho(t)^{-1}\int_0^t\rho(s)\rho'(s) K(s)\,ds,\\
 u_{\rm new}&=V(1),\qquad
 K_{\rm new}(t)=K_0-\int_0^t
        \frac{\rho'(s) f(\delta+1-s)}{\sqrt{1-V(s)^2}}\,ds .
 \end{split}                                                        \tag{B}
\]
The first formula extends by zero at zero. These are the same physical equations as I(9). On \(\|K-K_0\|_\infty\le C_\delta M\varepsilon^3\) the difference \(V-\rho/R_s\) is \(O_\delta(M\varepsilon^3)\), so \(V\) stays below one by a fixed gap. Consequently the displayed ball for \(K\), with a sufficiently large constant, and \(|u-r_b/R_s|\le C'_\delta M\varepsilon^3\) are invariant. For two inputs the difference of \(K_{\rm new}\) is bounded by \(C_\delta M\varepsilon^3\) times the sum of the input differences. For the other row use
\[
 u_{\rm new}=r_b/R_s+
              r_b^{-1}\int_0^1\rho(s)\rho'(s)(K(s)-K_0)\,ds .
\]
Its difference is bounded by \(C_\delta\|\Delta K\|_\infty+C_\delta M\varepsilon^3|\Delta u|\). Weight \(|\Delta u|\) by a sufficiently small fixed factor in the sum norm, then take \(\varepsilon\) small. This gives a strict contraction.

At the fixed point the argument of I §3 gives
\[
 \|K-K_0\|_{1,\gamma}+\|V-\rho/R_s\|_{2,\gamma}
                   \le C_\delta M\varepsilon^3 .
\]
Indeed \(V'=\rho'(K-V/\rho)\), and \(V/\rho\) is a bounded averaging operator on \(K\) in \(C^{1,\gamma}\). For this last assertion substitute \(s=tv\) in the integral and use smooth positive \(\rho(t)/t\). First the sup bounds on \(K,V/\rho\) bound \(V'\), then (B) bounds \(K\) in \(C^{1,\gamma}\). Differentiating the contractions at fixed \(t\) gives the same orders for the errors under a unit parameter variation. A unit \(Y\)-variation of \(f\) gives \(O_\delta(\varepsilon^3)\) changes in \(K,V,\rho\) in the indicated norms, including the \(C^{3,\gamma}\) norm for \(\rho\), since \(|\dot f(\delta)|\le C_\delta\varepsilon^3\). The estimates for derivatives of \(K,V\) again follow by (B) and the averaging formula. Integrating \(Z_t=-\rho' V/\sqrt{1-V^2}\) from \(Z(0)=0\) gives the same dependence for the cap position in \(C^{3,\gamma}\), with the known spherical term included for parameter variations. Put \(z_N=Z(1)-\delta\), where \(Z\) now has argument \(t\).

At \(t=1\) the physical graph \(h(z)\) has the prescribed three jets by (A), (B) and the curvature formula. Since \(r=1-h\) and \(P_1>0\), the jets of \(\rho\) imply \(z_\xi=1,\ z_{\xi\xi}=z_{\xi\xi\xi}=0\) from the cap side. Thus both \(r(\xi),z(\xi)\) agree through order three with the axial charts. At the axis \(\rho=r_b t\), so all radial regularity arguments in I apply, including to differences at fixed \(t\). In particular \(f(\delta+1)=0\) supplies the zero odd jet of curvature.

## 3. Matching and dependence on the forcing

On the front use I §§1–2 with \(\xi\) replaced by \(\xi-\xi_0\). The only changes are \(\alpha\) near \(A_N\), the strictly smaller decay exponent \(\sigma<\inf 1/\alpha\), and the forcing evaluated at \(\xi_0+\varepsilon x\). On each neck use \(x=(\xi-\xi_j)/\varepsilon,\ |x|\le x_*=\tau/\varepsilon\) and \(Y=H_j(x/\alpha)+v\) in I(6). Here \(H_j\) is the neck centered at its minimum. Prescribe the zero jet \(v(0)=v'(0)=v''(0)=0\). The corrector norm is the supremum of \(\sum_{l=0}^2\langle x\rangle^{l-2}|v^{(l)}|\). On either half-interval integrate the linearized equation three times from zero and apply Gronwall with integrable coefficient \(C\langle x\rangle^2 |F'(H_j(x/\alpha))|\), where \(F(y)=(y-1)/y^3\). Thus the inverse has norm bounded from \(L^1\) to this norm. Its parameter derivative has the same bound since the differentiated coefficient is \(O(\langle x\rangle^{-6})\) by neck.md. Both ends have the positive parabolic bounds. The three estimates following I(6) for the positive end apply on both sides, with \(x\) replaced in the weights by \(|x|\). Consequently for the front in its original norm and each neck in this norm,
\[
 \|v\|+\|\partial_p v\|\le C\varepsilon^{4/3},\qquad
 \|\partial_f v[\dot f]\|\le C\varepsilon^2\|\dot f\|_Y .            \tag{C}
\]
For the last estimate, the explicit derivative of the last term of I(6) costs \(C\varepsilon^2\langle x\rangle^{-2}\|\dot f\|_Y\) on a parabolic end and \(C\varepsilon^2 e^{\sigma x}\|\dot f\|_Y\) on the film. Use the bounded inverse and the strict contraction. All evaluations of \(f\) occur at fixed parameter values.

At each parabolic endpoint \(s=\xi-\xi_i=\pm\tau\) we get C(2),
\[
 h=\frac{A}{2\alpha}s^2+O(\varepsilon\tau),\quad
 h'=\frac{A}{\alpha}s+O(\varepsilon),\quad
 K=1+\frac A\alpha+O(\varepsilon),\quad
 J=\varepsilon^2Q+O(\varepsilon^{7/3}),                             \tag{D}
\]
with \(A,Q\) taken from the corresponding end. A prime on a profile in this section denotes \(\partial_\xi\). A unit \(p\)-variation preserves the errors. A unit \(Y\)-variation gives \(O(\varepsilon^{10/3}),O(\varepsilon^{8/3}),O(\varepsilon^2),O(\varepsilon^{10/3})\) in the four quantities. These follow from (C), \(J=h h''-h'^2/2+O(\tau^4)\), and the parabolic end errors of neck.md. For the last variation one can use the exact formula \(J_h=O(1),\ J_{h'}=O(\tau),\ J_K=O(\tau^2)\). A shift of the asymptotic parabola contributes \(O(\varepsilon)\) to slope. It cancels from the leading \(J\).

Continue the radial cap backward as in I §3 to \(\tau\). Equation (A) on this interval is exactly I(4). The estimates at \(\delta\) in §2 supply the same starting errors, including parameter derivative bounds. Therefore I(10)–(11) hold with \((b,c)=(\widehat b,\widehat c)\), \(b\) now near \(Q_N\). Also each error in I(11) has unit \(Y\)-variation \(O(\varepsilon)\). To check this, fix \(p\) and denote \(X=\sup_{\tau\le\xi\le\delta}(|\dot h|/\xi^2+|\dot h'|/\xi)\). The differentiated (A) gives
\[
 |\dot K'|\le C\varepsilon^3(\xi^{-4}X+\xi^{-2}(1+MX)).
\]
The initial variation at \(\delta\) is \(O(\varepsilon^3)\). Integrating for \(K\) and twice for the bounded-coefficient graph equation as in I(10) gives
\[
 |\dot h'|\le C\varepsilon^3(\xi^{-2}X+(1+MX)(1+|\log\xi|)),\qquad
 |\dot h|\le C\varepsilon^3(\xi^{-1}X+1+MX).
\]
Hence \(X\le C(\varepsilon X+\varepsilon^{5/3})\) since \(M\le\varepsilon^{-2/3}\). In particular \(|\dot K(\tau)|\le C\varepsilon^3(\tau^{-3}X+\tau^{-1}(1+MX))\). The derivative of \(J\) varies by \(O(\varepsilon^3)\) in integrated absolute value from the axis to \(\tau\), by \(dJ=(h-h^2/2)dK\) and the preceding estimates. This proves the claimed orders.

For each intervening collar use the graph equation C(4) with \(P=K\), the comparison \(b=1-r_{\rm und}(z_p(\xi)-z_p(\xi_{j-1});k_j)\), and \(w=h-b,\ q=K-(1+k_j)\). We specify the changes to C §3 in detail. The bound
\[
 |q'|\le C\varepsilon^3(d^{-4}+M d^{-2})
\]
still holds during continuation because the arclength factor is bounded. The same integration, graph Gronwall estimate, and first integral identity C(6) give C(5),
\[
 |q|+|w'|+|w''|\le C\varepsilon,\qquad |w|\le C\varepsilon d,\qquad
 |J-\varepsilon^2 V_{j-1}|\le C\varepsilon^{7/3}.
\]
Indeed the order-\(\varepsilon\) bound for \(w'\) gives \(h'=O(d)\). The coefficient of \(w\) in C(6) is \(k_j+O(d^2)>0\) near either end and that of \(w'\) is \(O(d)\). This recovers the extra \(d\) for \(w\) needed to continue. On the middle, \(d\) is bounded below.

For variations normalize \(D=|\dot p|+\varepsilon\|\dot f\|_Y=1\). Enlarge the quantity of C §3 to
\[
 X=\sup\big(|\dot w|/d^2+|\dot w'|/d\big)
\]
on this collar. Reference variations are \(O(d^2),O(d),O(1)\) through the first two derivatives because the period shift at the right end is precisely \(\tau\widehat L_j\), and \(z_p'=1\) there. Thus in (A) the new arclength factor has variation \(O(1+X)\). Differentiation gives
\[
 |\dot q'|\le C\varepsilon^3\big((d^{-4}+Md^{-2})(1+X)+d^{-2}\|\dot f\|_Y\big).
\]
The integral is \(O(\varepsilon(1+X))\), since \(\int d^{-l}\le C_l\tau^{1-l}\) for \(l>1\). Starting from (D) and subtracting the comparison graph equation before differentiating as in C §3 yields
\[
 |\dot q|+|\dot w|+|\dot w'|+|\dot w''|\le C\varepsilon(1+X).
\]
Using \(J'=(h-h^2/2)q'\) with the initial \(V_{j-1}\) term retained gives
\[
 |\dot J-\varepsilon^2\dot V_{j-1}|
       \le C\varepsilon^{7/3}(1+X)+C\varepsilon^3\|\dot f\|_Y .
\]
In the differentiated C(6) the coefficient derivatives are \(O(1+X),O(d(1+X))\). The previous bounds therefore give \(|\dot w|\le C(\varepsilon^2+\varepsilon d)(1+X)\) on both ends. The estimate also holds in the middle. Together with the bound for \(\dot w'\) this gives \(X\le C\varepsilon^{1/3}(1+X)\). Absorb and restore \(D\). These are precisely C(8) and its right endpoint consequences C(9). In particular the three errors in \(K,J/\varepsilon^2,h'/\tau\) at the right endpoint have unit parameter derivatives \(O(\varepsilon^{1/3})\) and unit forcing derivatives \(O(\varepsilon)\).

Now match the triples \(K,J/\varepsilon^2,h'/\tau\) as in C §4. The leading rows are
\[
 \left(\frac{U_{j-1}-D_j}{\alpha},\
       V_{j-1}-E_j,\
       \frac{D_j-U_{j-1}}{\alpha}+k_j\widehat L_j\right)
\]
and finally
\[
 \left(\frac{U_N}{\alpha}-1,\ V_N-\widehat b,\
       1-\widehat c-\frac{U_N}{\alpha}\right).
\]
The errors are \(O(\varepsilon^{1/3})\) in \(C^1_p\) with \(Y\)-Lipschitz constant \(O(\varepsilon)\). The leading derivative at \(p_*\) is lower block triangular with diagonal determinants \(-k_j^*a_j^*/A_N\) by neck.md, and \(-1/A_N\) at the final join. Subtracting the inverse of this fixed derivative times the matching map gives the strict contraction of C §4 on a ball of radius \(C\varepsilon^{1/3}\). It supplies
\[
 |p(f)-p_*|\le C\varepsilon^{1/3},\qquad
 |p(f_2)-p(f_1)|\le C\varepsilon\|f_2-f_1\|_Y .
\]
Thickness agrees because \(\partial_h J>0\) near each join at fixed slope and curvature. The differentiated equations then give the regularity through the joins. For \(N=0\) the only rows are the final triple.

For clarity, let \(\mu=\varepsilon\|f_2-f_1\|_Y\). The profiles satisfy I(12) in the present coordinates, \(1-h\ge c>0\) on the axial charts, and the estimates
\[
 |\Delta m|\le C\mu\varepsilon^2,\qquad
 \|\partial_\xi^l\Delta(h-m)\|_{\gamma,I_\xi,d^2}
                    \le C\mu d^{2-l}E\quad(0\le l\le3) .            \tag{E}
\]
Intervals in (E) are intersected with the axial charts. Through order two the sup bounds follow from (C), the collar comparison with its variations and I(10) with its variations above. The exponential factor on the negative end follows from the front norm together with exponential decay of \(H-1\) and its differentiated dilates. On each compact intervening region use the smooth dependence of the reference profiles. To obtain order three differentiate C(4) once and use (A). The difference of the lubrication term on each thin slab is bounded by \(C\mu\varepsilon^3d^{-4}E\) in scaled \(C^\gamma\). Indeed \(m/h\) is bounded, and \(1-m/h\) and its difference have bounds \(CE,C\mu E\) with the same scaled seminorms by the preceding orders. The forcing term costs \(C\varepsilon^3 d^{-2} E(\|\Delta f\|_Y+M\mu)\). Both are at most \(C\mu d^{-1}E\). The remaining smooth coefficients are controlled first in sup norm, then in the scaled Hölder norm by using the resulting third-order sup bound for the seminorm of the second derivative. Scalar differences split across joins. The same argument without differences proves I(12). By §2 the cap in the common parameter has \(C^{3,\gamma}\) difference \(O(\mu)\), as does \(z_p\) on the axial charts. These bounds on the parameterized meridian hold through the junction. On trimmed collar regions the graphs converge in \(C^2\) to their reference unduloids, and on the trimmed nose region to the reference sphere. These follow from the comparison estimates and the convergence of the matching parameters.

## 4. A single Stokes system and its dependence on the surface

Use the composite fields and correction of I §4 in physical coordinates on the entire liquid domain, with \(\chi\) as above. The thin graph formula is used in each component of its support. Choose the outer stream cutoff depth below half the common positive lower bound for \(h\) off the regions where \(\chi=1\). There is one pressure integral starting at the film end. Its derivative contributes only the local term \(-\chi L\). In particular large pressure constants at intermediate collars do not enter the residual. In I(14) we keep the pressure \(\pi\) of the correction globally normalized as in I.

Here are the geometric details for the linear estimates. On the film and within \(\delta/4\) of each center put \(\ell=h\), interpolating to one by distance \(\delta/2\) in the other directions. By (D), (E) and the reference comparisons, the graph slopes on all such regions are small for small \(\delta,\varepsilon\) and the curvatures are bounded. On slabs of ten thicknesses around these points \(\chi=1\) after reducing \(\delta\). Equations I(13) hold by the same calculation in the translated charts. All remaining data are bounded in unscaled norms by compactness of the finite reference regions and uniform chart bounds. Apply the local boxes of I(15) on all thin regions. Between them use the finitely many truncated unduloid domains and one truncated cap domain, each with a fixed open no-slip wall piece. The domains converge by \(C^1\) deformations, using the axial change and wall-depth ratio on the trimmed collars, and the regular meridian on the trimmed cap. On each such region the weight is comparable to a constant since \(\int dz/\ell\) there is bounded. This proves I(15). The zero flux, variational solution, stream test and regularity arguments of I §4 apply unchanged. The cross-sections stay annuli until the nose and disks thereafter.

For I(18), after choosing \(\lambda\) choose \(\delta_1<\delta/4\) so \(|\partial_t\log(hE)|\le\lambda/2\), in I's integrated coordinate \(dt=dz/\ell\), on the trailing region and within \(\delta_1\) of every center. This follows from the small slopes and \(\sigma h/\varepsilon=O(\varepsilon)\) where \(E\ne1\). In the component containing the observation point, integrate \(C\omega^2h^2 E^2\,dt\) as in I. At each finite endpoint of that component the thickness is bounded below independently of \(\varepsilon\) and \(E=1\). Thus outside this component \(\omega\le C h_0E_0\), allowing use of the global force norm bound for all other components at once. At centers outside these regions the unweighted bound suffices. I(18)–(20) follow. This already gives a fixed point by the compact argument of I §5. The next comparison gives a continuous choice of such solutions.

### 4.1. Change of domain

For two matched profiles define a rotation-equivariant diffeomorphism \(\Psi:\Omega_1\to\Omega_2\) preserving \(\xi\) on the two interfaces. It will also commute with reflection in meridian planes. On the full radial sections containing the support of \(\chi\) set
\[
 (r,\theta,z_1(\xi))\longmapsto
 \left(1-\frac{h_2(\xi)}{h_1(\xi)}(1-r),\,\theta,\,z_2(\xi)\right). \tag{F}
\]
Here \(z_i\) denotes the map \(z_p\) for surface \(i\), and the axial change in these regions is a translation. Extend (F) slightly into the compact parts with the same formula. On thin slabs, after recentering at corresponding axial points and scaling both space variables by the first local thickness \(h_0\), the map differs from identity by \(O(\mu)\) in \(C^{3,\gamma}\). In fact (E) gives the scaled bound \(C\mu\) for \(h_2/h_1-1\) through three derivatives, and \(1-r\le C h_0\) there. The cylindrical unit vectors have bounded derivatives since \(r\) is bounded away from zero. On the compact axial regions the difference from identity in ordinary \(C^{3,\gamma}\) is \(O(\mu)\).

We spell out the extension off these sections. Near the axis use the transverse scaling by \(r_{b,2}/r_{b,1}\) and the vertical shift \(Z_2(t)-Z_1(t)\) with \(t=r/r_{b,1}\). This works on a fixed small disk because \(\rho_i=r_{b,i}t\) there. The shift is \(O(\mu)\) in Cartesian \(C^{3,\gamma}\) by the zero odd jets and the radial estimate in I §3 applied to the difference. Away from the axis and the thin sections cover the remaining compact surface by finitely many regular meridian charts. In each, one of \(r_1(\xi),z_1(\xi)\) has derivative bounded away from zero. Extend the boundary displacement \((r_2-r_1)e_r+(z_2-z_1)e_z\) using the inverse of that scalar coordinate and making it constant in the other. Its \(C^{3,\gamma}\) norm is \(O(\mu)\) by §2 and (E), since the inverse has bounded norm by the chain rule. All constants can be fixed by the limiting regular reference charts. Glue displacements with a smooth partition of unity, using (F) alone over its required sections and a neighborhood, and the axial prescription alone near the tip. At an overlap each prescription gives the same boundary displacement. The compact extensions near the surface can be cut off away from the wall since the wall distance there has a fixed lower bound. On the wall use only (F) where required and interpolate its axial displacement to zero on the compact parts. Its radial displacement is already zero at the wall. Take the map equal to the identity for \(z\ge 1/2\), with the forward transition in a fixed compact region separated from the nose. The cutoffs can be chosen invariant under the stated symmetries.

For injectivity one can extend the displacement to the whole tube with derivative bounded by \(C\mu\). In the thin sections extend the radial displacement in (F) into the gas by cutting off in \((1-r)/h_1\) between 1 and 2, leaving the axial translation unchanged. A derivative on this cutoff is harmless since the radial displacement there is \(O(\mu h_1)\) and the cutoff derivative is \(O(1/h_1)\). Elsewhere use the same compact extensions with cutoffs, keeping them constant in the angular variable in cylindrical components and away from the axis except for the axial prescription. This yields a small Lipschitz displacement on the convex tube. Here \(\mu\le2M\varepsilon\) is small. The map is injective, preserves the wall and maps it onto itself by the small derivative and bounded displacement. Its interior image is open and relatively closed in the tube by properness and wall preservation, so it covers the tube. The image of the first interface is the entire second interface by construction, and the liquid components correspond by the forward end. Only the restriction to the liquid needs the higher regularity.

### 4.2. Linear comparison

Let \(B_i,G_i\) denote the composite residuals \({\cal B},{\cal G}\) of I, and \(w_i,\pi_i\) their corrections. On a thin slab, using the first local thickness \(h_0\) for both, we have
\[
 \begin{split}
 \|B_2\circ\Psi-B_1\|_{C^\gamma_{\rm sc}}
                    &\le C\mu h_0^{-1}E_0,\\
 \|G_2\circ\Psi-G_1\|_{C^{1,\gamma}_{\rm sc}}
                    &\le C\mu E_0.
 \end{split}                                                       \tag{G}
\]
The first bound also holds for the corresponding difference of the arclength derivatives of \(-q^1+2n\cdot D u_c\, n\) on the interfaces. To verify these estimates use the cancellations in I(13) before taking differences. Formula (F) preserves \(\eta=(1-r)/h\). In I's expressions for \(U_z+1,U_r\), the smooth coefficients in \(h,m,m/h,\eta\) differ by \(O(\mu)\) in scaled norms. The factors \(1-m/h,\ h^{(l)}\) for \(1\le l\le3\) have differences bounded by \(C\mu E_0,\ C\mu d^{2-l}E_0\) respectively. Each derivative at fixed \(r\) on these formulas introduces ordinary derivatives of the profiles and \(\eta_z=-\eta h_z/h\), and \(\partial_r\eta=-1/h\). Differences in \(1/h\) cost \(C\mu/h_0\) in the scaled norm. Each term of the canceled residual contains at least one decaying factor. For instance \(\partial_z^2 U_z,\ \partial_z\partial_r U_r\) cost \(C d^{-2}E_0\) and their differences \(C\mu d^{-2}E_0\). The radial residual has no second radial derivative of \(U_r\). The vanished shear term \(\partial_r U_z|_{r=R}\) and its derivatives along the interface are identically zero for both profiles. Thus the same product bounds as in I(13) acquire the factor \(\mu\), including the derivative of the arclength factor. On compact pieces all these differences are \(O(\mu)\) in ordinary norms. Here (F) is used throughout the lubrication cutoff, so no Hölder derivative of a profile is sampled at a shifted argument. Outside that support the composite fields are smooth fixed formulas depending on \(m\), with only local derivatives of the pressure needed. All differences vanish ahead of \(z=2\).

Set \(J_\Psi=\det D\Psi,\ P=J_\Psi(D\Psi)^{-1}\) in Cartesian coordinates and
\[
 \bar w=P(w_2\circ\Psi),\qquad \bar\pi=\pi_2\circ\Psi .
\]
The Piola identity gives \(\operatorname{div}\bar w=0\). This field is tangent on the first interface, zero on the wall and of finite energy at each fixed \(\varepsilon\). The last claim follows also from the bounded derivatives of the change of variables at fixed \(\varepsilon\) and \(w_2\in H^1\). Put \(v=\bar w-w_1,\ q=\bar\pi-\pi_1\). Its bulk and shear data in I(14) are bounded as in (G), with \(O(\mu)\) bounds on compact parts and zero data ahead of \(z=2\).

Here are the derivative counts for that assertion. In common scaled coordinates write \(W=w_2,\ \Pi=h_0(\pi_2-\pi_{2,\mathrm{avg}})\) with arguments in the second chart. By I(19) their \(C^{2,\gamma},C^{1,\gamma}\) norms are \(O(h_0 E_0)\). One may enlarge the slab by a fixed factor to include the image, using overlapping local estimates and only pressure derivatives. The scaled map satisfies \(D\Psi-I=O(\mu),\ P-I=O(\mu)\) in \(C^{2,\gamma}\). On applying the scaled operator to \(P(W\circ\Psi),\Pi\circ\Psi\), subtract the second scaled equations composed with \(\Psi\). The bulk difference consists of coefficients \(O(\mu)\) in \(C^\gamma\) multiplying \(\nabla^2 W,\nabla W,W,\nabla\Pi\) composed with \(\Psi\). This follows by the product rule with at most two derivatives on \(P\). No pressure value enters. On the boundary the analogous coefficients are \(O(\mu)\) in \(C^{1,\gamma}\) multiplying \(\nabla W,W\), since the two unit normals correspond by normalized inverse transpose and hence differ by \(O(\mu)\) in \(C^{2,\gamma}\). Dividing the resulting \(C\mu h_0 E_0\) by \(h_0^2\) for momentum and \(h_0\) for shear proves the desired orders after adding (G). The same chain rule applies on the compact pieces. The equations hold weakly against finite-energy tests by integration by parts, using the exponential ends of each correction as in I §4.2.

Apply I(15)–(19) to \(v,q\) with these difference data. Axisymmetry persists, so the azimuthal scaling in I(19) still applies. We obtain
\[
 \|v\|_{C^{2,\gamma}_{\rm sc}}+
 \|h_0(q-q_{\rm avg})\|_{C^{1,\gamma}_{\rm sc}}
                         \le C\mu h_0 E_0.                           \tag{H}
\]
On compact parts the corresponding bound is \(C\mu\). To compare the correction part of the arclength derivative in I §5, take one tangential derivative of \(-\pi_i+2n_i\cdot D w_i\,n_i\). In scaled variables the difference uses the derivatives in (H), plus \(O(\mu)\) coefficient differences times the original derivatives and velocity in I(19), by solving for \(w_2\circ\Psi=P^{-1}\bar w\). In particular the two unit tangent directions and the two arclength factors correspond up to \(O(\mu)\) in scaled \(C^{1,\gamma}\), since the boundary correspondence preserves \(\xi\). Converting back costs \(h_0^{-2}\). The bound is \(C\mu h_0^{-1}E_0\) in scaled \(C^\gamma\). At the axis use the even Cartesian scalar before differentiating along a meridian, so the derivative tends to zero and its one-sided Hölder estimate persists. Combining with (G) and multiplying by \(\mathrm{Ca}\) yields
\[
 \|T(f_2)-T(f_1)\|_Y\le C\mu=C\varepsilon\|f_2-f_1\|_Y ,
\]
where \(T\) is the arclength map of I §5. As there, scaled intervals are covered by boundedly many slabs, with the ordinary compact estimates used elsewhere. Constants are independent of \(M\) under \(M\varepsilon^{2/3}\le1\).

## 5. Completion and continuity

Choose \(M\) above the bound of I(20) for these surfaces and then take \(\varepsilon_N\) sufficiently small. The map \(T\) is a strict contraction of the closed ball. Its fixed point gives a solution by integration of (A), (B) with the trailing pressure normalization, as in I §5. The smoothness and end arguments of I §6 apply on the same uniform thin patches and finitely many compact families of patches (including the axis). All joins have the initial \(C^{3,\gamma}\) regularity. The bound on \(h\) below by \(c d^2\), the positive lower bound for the radius in the axial charts, \(z_p'>0\), and the strictly decreasing \(Z(r)\) for \(r>0\) give the required embedded geometry. In particular the wall separation at each fixed \(\varepsilon\) is positive. The wall field, flux, and end conditions are exactly those of I.

For the count, on each trimmed unduloid interval \(C^2\) convergence and nondegeneracy give exactly one radius minimum. Near the two ends outside the inner pieces the comparison thickness derivative has magnitude at least \(c d\) and the sign of signed distance to the relevant maximum of the reference radius. The right endpoint shift \(\tau\widehat L_j\) is less than \(\tau/8\) in magnitude. Thus the \(O(\varepsilon)\) slope errors preserve these signs down to distance \(\tau\). On every inner neck the physical second derivative of thickness is strictly positive by (C) and the positive incoming curvature. Its central derivative vanishes. The spherical portion has the sign in I §7. On the front the proof of I §7 uses only the local front estimates, I(16) about every trailing center, and the unweighted global force bound. All hold here by §§3–4, with \(x=(\xi-\xi_0)/\varepsilon\), the present \(\sigma\), and \(B>\sup 1/\alpha\) in the one-sided weight. Thus \(h_z>0\) all the way down the film, with no extra extrema. This proves the collar count and \(N=0\) monotonicity. The limiting radii and film thickness follow from the convergence to the reference profiles and \(p=p_*+O(\varepsilon^{1/3})\).

Finally take any sequence \(\varepsilon_i\to\varepsilon\) inside the positive small interval. The forcings in the common \(\xi\) chart have locally uniform subsequential limits, with the bound \(M\) at the limit by passage to the Hölder differences on the varying intervals. At interval endpoints first pass for interior pairs and then use continuity. The profile estimates and compactness give further convergence locally in \(C^3\), including the common cap parameter. All phase conditions, inner norm bounds and matching relations pass to the limit. In particular one can fix \(x\) in the front norm and use the common exponential bound on the tail. The uniqueness of the profile contractions and matching near \(p_*\) identifies this limiting surface as the one for the limiting forcing. At this fixed positive parameter the local flow bounds give subsequential convergence of velocity and pressure in \(C^2,C^1\) on compact subsets in converging boundary charts, including their physical boundaries. The pressure normalization passes by the common exponential estimate on its gradient at the film, followed by integration over compact connected sets. The corrections retain finite energy and both end bounds, so the limit is the unique variational solution for the limiting data by I §4. Passing in \(T\) identifies the limit with the unique fixed point in its ball. This removes the subsequences and proves continuity in these local topologies, as well as continuity of \(h_\infty\). The argument gives a continuous selected branch for each fixed \(N\). It makes no uniqueness assertion for solutions outside the chosen construction. \(\square\)
