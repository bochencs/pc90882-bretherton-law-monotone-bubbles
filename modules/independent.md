# A direct construction of monotone bubbles for PC-90882

**Theorem.** For every sufficiently small \(\varepsilon=(3\mathrm{Ca})^{1/3}>0\), a solution of the question exists with both coordinate monotonicities and with
\[
 h_\infty=\varepsilon^2(\kappa+O(\varepsilon^{1/3})).
\]

The uncollared branch was constructed in [B], the public proof of Physics Commons issue 6921 referenced in OVERVIEW.md. We use its basic idea of separating the cylindrical pressure gradient from the derivative of the remaining normal stress. We give a proof here without assuming the existence theorem, numerical certificates, or intermediate estimates of [B]. We use a radial coordinate on the cap, prescribe the derivative in physical arclength, and apply a compact fixed point theorem. This avoids differentiating the Stokes solution in the domain. The relative sign argument in the last section is needed even after constructing a small perturbation of the front.

We use the usual linear elliptic regularity theorems, including the Agmon–Douglis–Nirenberg local estimates and regularity for elliptic systems with complementing boundary conditions, the divergence right inverse on bounded Lipschitz sets, and the Schauder–Tychonoff fixed point theorem. We specify the local Stokes estimate, its boundary conditions and scalings below. The [supplementary linear estimate](stokes_local.md) gives a derivation of (17) from scalar Schauder estimates as an alternative to the general system theorem.

## 1. Coordinates and the pressure split

Use the orientation toward the nose. Write \(K=-\operatorname{div}_\Sigma n\). For a graph \(r=1-h(z)\) the normal into the gas is \((-1,-h_z)/\sqrt{1+h_z^2}\) in meridional components. Direct differentiation gives
\[
 K=\frac1{(1-h)\sqrt{1+h_z^2}}+\frac{h_{zz}}{(1+h_z^2)^{3/2}},
 \quad
 J=\frac{1-h}{\sqrt{1+h_z^2}}-1+K(h-h^2/2),\quad
 J_z=(h-h^2/2)K_z.                                                   \tag{1}
\]
On the cap use \(z=Z(r)\), \(Z(0)=0\). Write \(V=-Z'/\sqrt{1+Z'^2}\). Then \(K=(rV)'/r\), \(J=rV-1+K(1-r^2)/2\), with \(dJ=(1-r^2)dK/2\). These formulas agree on an overlap where the graphs are invertible.

Set \(m=h_\infty,\ R=1-h,\ R_\infty=1-m,\ \psi_\infty=(1-R_\infty^2)/2\).
Define
\[
 g(h)=(1-R^2)(1-3R^2)-4R^4\log R=\tfrac{16}3 h^3\widetilde g(h),
 \qquad L(h,m)=\frac{8(R_\infty^2-R^2)}{g(h)}.
\]
Taylor expansion gives an analytic \(\widetilde g\) near zero with \(\widetilde g(0)=1\). Use these expressions only at small thickness. To see the meaning of the split, put
\[
 U_z(r,z)=-1-\tfrac14 L(h,m)(r^2-1-2R^2\log r),\qquad
 \psi_\ell(r,z)=-\int_r^1 s U_z(s,z)\,ds,\quad U_r=-\partial_z\psi_\ell/r .
 \tag{2}
\]
Then \(U\) is solenoidal, \(\psi_\ell(R,z)=\psi_\infty,\ U(1,z)=-e_z,\)
\(\partial_r U_z(R,z)=0\), and \((\partial_r^2+r^{-1}\partial_r)U_z=-L\). For instance the integral of \(s(s^2-1-2R^2\log s)\) from \(R\) to 1 is \(-g(h)/4\). These identities are exact.

Fix a sufficiently small constant \(\delta>0\), and set
\(\tau=\varepsilon^{2/3},\ x_*=\tau/\varepsilon,\ \gamma=1/2\).
On the graph use \(\xi=z-z_b\le\delta\), where \(z_b\) will be determined. Choose a smooth cutoff \(\chi=1\) on \(\xi\le\delta/2\), vanishing on \(\xi\ge3\delta/4\). On the cap use \(\xi=\delta+1-r/r_b\) for \(0\le r\le r_b\), so the junction is \(\xi=\delta\). Both coordinates increase toward the nose. Define
\[
 d(\xi)=(\varepsilon^2+\min(\max(\xi,0),\delta)^2)^{1/2},
 \qquad E(\xi)=\exp(\sigma\min(\xi,0)/\varepsilon),
\]
where \(0<\sigma<1/(2\kappa)\) is fixed. Denote by \(\|g\|_{\gamma,I,\ell}=\sup_I|g|+\ell^\gamma[g]_{C^\gamma(I)}\) the scaled norm. Use \(I_\xi=[\xi-d^2,\xi+d^2]\) intersected with the parameter domain \((-\infty,\delta+1]\), with \(d=d(\xi)\).

For \(M\ge1\), let \({\cal F}_M\) be the closed convex set of continuous real forcings with
\[
 f(\delta+1)=0,\qquad
 \|f\|_{\gamma,I_\xi,d^2}\le M\varepsilon^3 d^{-2} E(\xi)
 \quad\text{for every }\xi .                                         \tag{3}
\]
For each fixed \(\varepsilon\) this set is compact in the topology of locally uniform convergence by Arzelà–Ascoli and passage to the limit in all difference quotients. For \(f\) in this set prescribe
\[
 \begin{array}{ll}
 K_\xi=\mathrm{Ca}\,\chi L(h,m)+\sqrt{1+h_\xi^2}\, f(\xi)
                  &\text{on the graph},\\[2mm]
 K_r=-f(\delta+1-r/r_b)/\sqrt{1-V^2}
                  &\text{on the cap}.
 \end{array}                                                        \tag{4}
\]
Thus off the cylindrical term \(f\) is the physical arclength derivative of curvature. Its common endpoint value suffices across the change of chart. We impose \(K(-\infty)=1/(1-m)\).

We first solve (4) with constants independent of \(M\) under \(M\varepsilon^{2/3}\le1\). Then the Stokes problem determines a new \(f\) satisfying (3) for an absolute \(M\) depending on these constants and \(\delta\). All constants below may depend on the fixed increasing orbit and on \(\delta\).

## 2. The incoming graph

Write \(m=\alpha\varepsilon^2\) for \(\alpha\) in a fixed small compact neighborhood of \(\kappa\), with \(\sigma<\inf 1/\alpha\). Let \(H\) be the increasing orbit of the question. Its unstable-manifold asymptotics give \(H-1\sim c e^x\) at the left end, with differentiated asymptotics and \(c>0\). On the right the positive limiting curvature gives \(H\asymp1+x^2\) and \(H'''=O(x^{-4})\). Integration and translation give
\[
 H=\kappa x^2/2+\beta+O(x^{-1}),\quad H'=\kappa x+O(x^{-2}),
 \qquad H''=\kappa+O(x^{-3}).
\]
The constant follows by taking the limit of \(HH''-H'^2/2\). Put \(x=\xi/\varepsilon\) and seek
\[
 h=\alpha\varepsilon^2 Y(x),\qquad Y=H(x/\alpha)+v(x),\qquad
 x\le x_*,\qquad v(0)=0.
\]
Use the norm
\[
 \|v\|_*=\sup_{x\le x_*} e^{-\sigma x_-}
                \sum_{j=0}^2 \langle x_+\rangle^{j-2}|v^{(j)}(x)| ,
 \quad x_-=\min(x,0),\quad x_+=\max(x,0),\quad \langle s\rangle=\sqrt{1+s^2}.
\]

Here is the needed elementary inverse. Write \(F(Y)=(Y-1)/Y^3\) and
\(\mathcal L v=v'''-\alpha^{-3}F'(H(x/\alpha))v\).
For continuous data \(G\), the solution of \(\mathcal L v=G\) decaying at the left end and obeying \(v(0)=0\) satisfies
\[
 \|v\|_*\le C\left(\sup_{x\le0} e^{-\sigma x}|G(x)|
                               +\int_0^{x_*}|G(x)|\,dx\right).       \tag{5}
\]
Indeed, far to the left solve the three-component system by splitting its constant limit into one positive root \(1/\alpha\) and two roots with real part \(-1/(2\alpha)\). On \(x\le-T\) integrate the latter from \(-\infty\), the former backward from \(-T\) with zero endpoint value. Both convolutions are bounded in the weighted sup norm by the strict spectral gaps. The coefficient difference is \(O(e^{-T/\alpha})\), so a contraction gives the particular solution. Prescribing instead a free scalar endpoint value adds a one-dimensional homogeneous space, spanned by \(H'(x/\alpha)\). Continue to zero and fix that scalar by \(v(0)=0\), since \(H'(0)>0\). On the positive half-line integrate three times and use Gronwall with integrable coefficient \(C(1+x^2)|F'(H(x/\alpha))|\) to get (5). The inverse is differentiable in \(\alpha\) with the same bound because the coefficient derivative is bounded at the left and \(O(\langle x\rangle^{-6})\) at the right. This also follows by differencing the equation and using (5).

Writing \(D=1+\alpha^2\varepsilon^2 Y'^2\), the exact equation for \(Y\) on this interval is
\[
 Y'''=\alpha^{-3}F(Y)\frac{(1-\alpha\varepsilon^2(Y+1)/2)D^{3/2}}
                            {\widetilde g(\alpha\varepsilon^2Y)}
 +\frac{3\alpha^2\varepsilon^2Y'Y''^2}{D}
 -\frac{D^{3/2}}{\alpha}\partial_x\frac1{(1-\alpha\varepsilon^2Y)\sqrt D}
 +\frac{\varepsilon}{\alpha} D^2 f(\varepsilon x).                  \tag{6}
\]
This follows from (1), (4). Take the ball \(\|v\|_*\le C_*\varepsilon^{4/3}\). On it \(Y\asymp\langle x_+\rangle^2\), since \(\varepsilon^{4/3}x_*^2=\varepsilon^{2/3}\). Subtracting the front and linear terms leaves three groups of data for (5). On the right the nonlinear Taylor remainder is bounded by \(C\|v\|_*^2\langle x\rangle^{-4}\), the geometric errors by \(C\varepsilon^2\langle x\rangle\), and the forcing by \(CM\varepsilon^2\langle x\rangle^{-2}\). On the left replace the powers by \(e^{\sigma x}\). To verify the geometry bound, the multiplier of \(F\) after removing \(\alpha^{-3}\) differs from 1 by \(O(\varepsilon^2\langle x_+\rangle^2)\), and the other geometric terms contain \(\varepsilon^2Y'\) times bounded coefficients. These estimates survive a unit \(\alpha\)-derivative at fixed \(v\). A unit derivative in \(v\) replaces \(\|v\|_*^2\) by \(C\|v\|_*\) and preserves the other orders, by the positive denominator bounds in (6). Since \(\varepsilon^2 x_*^2=\varepsilon^{4/3}\), (5) gives a strict contraction into that ball for large fixed \(C_*\) and small \(\varepsilon\). Differentiation of the contraction gives
\[
                 \|v\|_*+\|\partial_\alpha v\|_*
                          \le C\varepsilon^{4/3}.                   \tag{7}
\]
The limit of \(K\) at the left endpoint is as prescribed. At \(\xi=\tau\) equations (1), (7) and the asymptotic parabola give
\[
 K=1+\kappa/\alpha+O(\varepsilon),\qquad
 J/\varepsilon^2=\kappa\beta+O(\varepsilon^{1/3}),\qquad
 h'/\tau=\kappa/\alpha+O(\varepsilon).                               \tag{8}
\]
Errors here and in the next section hold with one derivative in the finite parameters. For \(J\), use
\(J=h h''-h'^2/2+O(\tau^4)\), so the front contributes \(\varepsilon^2(\kappa\beta+O(x_*^{-1}))\) and the perturbation contributes \(O(\tau^2\varepsilon^{4/3})\). This explains the accuracy needed in (8).

## 3. The radial cap and matching

Introduce two further parameters \(b\) near \(\kappa\beta\) and \(c\) near 0, with \(|c|<1/8\). Set
\[
 K_0=2+2\varepsilon^2 b,\qquad R_s=2/K_0,\qquad
 r_b=\sqrt{R_s^2-(\delta-\tau c)^2}.
\]
For \(0\le t=r/r_b\le1\), the cap equations are exactly
\[
 V(t)=\frac{r_b}{t}\int_0^t sK(s)\,ds,\qquad
 K(t)=K_0-r_b\int_0^t\frac{f(\delta+1-s)}{\sqrt{1-V(s)^2}}\,ds .     \tag{9}
\]
The first expression has value zero at zero. On the ball about \(K_0\) in \(C^0\) of radius \(C_\delta M\varepsilon^3\), the corresponding \(V\) stays strictly below 1 by a gap depending on \(\delta\), because \(r_b/R_s\to\sqrt{1-\delta^2}\). Thus (9) is a contraction of order \(O_\delta(M\varepsilon^3)\) into this ball. It gives \(K-K_0=O_\delta(M\varepsilon^3)\) in \(C^{1,\gamma}\) and \(V-r_bt/R_s=O_\delta(M\varepsilon^3)\) in \(C^{2,\gamma}\). For the latter, \(V_t=r_b(K(t)-\int_0^1 s K(st)\,ds)\). The estimates persist under parameter differentiation, as the argument of \(f\) is fixed. The condition \(f(\delta+1)=0\) gives \(K_t(0)=0\), so \(K\) extends evenly and \(V\) oddly with these regularities.

Integrate \(Z'=-V/\sqrt{1-V^2}\) from \(Z(0)=0\) and set \(z_b=Z(r_b)-\delta\). The radial graph \(Z(|x'|)\) is \(C^{3,\gamma}\) across the axis. Indeed the even extension has vanishing odd derivatives through order three at zero. After removing the constant and quadratic Taylor terms, its \(j\)-th derivative is \(O(r^{3+\gamma-j})\) for \(j\le3\). Differentiation of the radial composition and splitting pairs of points according as their distance exceeds half their larger radius or not gives the Cartesian Hölder bound. Also \(Z'<0\) for \(r>0\).

At \(\xi=\delta\) the cap supplies graph data
\[
 h=1-r_b,\qquad h'=\sqrt{1-V(1)^2}/V(1),\qquad K=K(1).
\]
Continue (1), (4) backward to \(\xi=\tau\). Compare with the exact sphere
\(h_s=1-\sqrt{R_s^2-(\xi-\tau c)^2}\), \(K=K_0\).
The initial data differ by \(O(M\varepsilon^3)\). On \([\tau,\delta]\), \(h_s\asymp\xi^2,\ h_s'\asymp\xi\) for small \(\varepsilon\). Write \(w=h-h_s,\ q=K-K_0\). Continue while \(|w|\le h_s/2,\ |w'|\le1/4\). From (4) and (3),
\[
 |q'|\le C\varepsilon^3(\xi^{-4}+M\xi^{-2}),\qquad
 |q|\le C\varepsilon^3(\xi^{-3}+M\xi^{-1}).
\]
The graph equation \(h''=(1+h'^2)^{3/2}K-(1+h'^2)/(1-h)\) has bounded derivatives on this range. Gronwall followed by integration gives
\[
 |w'|\le C\varepsilon^3\big(\xi^{-2}+M(1+|\log\xi|)\big),\qquad
 |w|\le C\varepsilon^3(\xi^{-1}+M).                                  \tag{10}
\]
These improve the continuation inequalities. The bounds also hold for unit parameter derivatives. Here are details for this point. Let \(X=\sup(|\dot w|/\xi^2+|\dot w'|/\xi)\) on the interval. The reference variations satisfy \(|\dot h_s|\le C\xi^2,\ |\dot h_s'|\le C\xi\). The derivatives of the lubrication term in \(h,m\) are \(O(\varepsilon^3\xi^{-6})\) and \(\dot m=O(\varepsilon^2)\). Thus \(\dot q',\dot q\) obey the displayed bounds with factor \(C(1+X)\). Differentiating the graph comparison introduces, besides linear terms in \(\dot w,\dot w',\dot q\), only bounded multiples of \(|w|+|w'|+|q|\) from the varying reference. The same integrations give (10) with factor \(C(1+X)\) for variations. Division by \(\xi,\xi^2\) respectively gives \(X\le C\varepsilon(1+X)\), which proves the assertion. By (1) the total variation of \(J\) between the nose and \(\tau\) is at most \(C\varepsilon^3(\tau^{-1}+M)\), including under one parameter derivative. Thus at \(\tau\) on this side
\[
 K=2+O(\varepsilon),\qquad J/\varepsilon^2=b+O(\varepsilon^{1/3}),
 \qquad h'/\tau=1-c+O(\varepsilon).                                  \tag{11}
\]

Subtract (11) from (8). The leading map is
\((\kappa/\alpha-1,\kappa\beta-b,\kappa/\alpha-1+c)\)
with invertible derivative \(A\) at \((\kappa,\kappa\beta,0)\). The difference from this map in \(C^1\) is \(O(\varepsilon^{1/3})\) uniformly for (3). Subtract \(A^{-1}\) times the matching map from the parameter vector. This gives a strict contraction of the closed ball of radius \(C\varepsilon^{1/3}\) about the base point into itself for a sufficiently large fixed \(C\). The matched \(K,h'\) determine \(h\) from \(J\) since \(\partial_h J=K(1-h)-(1+h'^2)^{-1/2}\) is bounded below there. Consequently (4) holds throughout in the indicated charts. At the cap join the arclength derivative of \(K\) agrees on both sides, and (1) yields \(C^{3,\gamma}\) agreement as physical graphs.

For later use we collect the uniform bounds on \(\xi\le\delta\):
\[
 h\asymp d^2,\qquad
 |h-m|\le C d^2 E,\qquad
 \|h^{(j)}\|_{\gamma,I_\xi\cap(-\infty,\delta],d^2}
                         \le C d^{2-j} E,\quad j=1,2,3 .             \tag{12}
\]
The first two derivatives follow from (7), (10) and the equation for \(h''\). For the third differentiate that equation. The terms from (4) are bounded by \(C(\varepsilon^3d^{-4}+M\varepsilon^3d^{-2})E\le C d^{-1}E\). The same scaled Hölder bound follows by (3) and one derivative of the smooth lubrication factor using \(h'\), with the sup bound on \(h'''\) controlling the seminorm of \(h''\). On intervals of length \(d^2\), \(d,E\) are comparable to their central values. This also gives the scaled seminorm bounds for lower derivatives. On each fixed compact part of the positive graph away from zero there is \(C^{3,\gamma}\) convergence to the sphere, by (10), (4). The cap has the same property by (9). The constants in (12) are independent of \(M\) as stipulated. In a sufficiently small fixed neighborhood of the transition to the film, \(h\) and \(|h'|\) are arbitrarily small and \(|h''|\) is uniformly bounded, since \(0<H''\le\kappa\).

The profile just constructed is a continuous function of the input \(f\) for locally uniform convergence at fixed \(\varepsilon\), with output in local \(C^3\) in the indicated charts. To see this take a convergent sequence of inputs and extract the finite parameters and profiles using (12) and the cap estimates. The ball estimates, phase conditions and equations pass to the limit on compact sets. In particular the front conditions at \(-\infty\) follow from the common weighted bounds. The three contractions in §§2–3 identify the limit uniquely. Graphs constructed at this stage are embedded with positive wall distance, regardless of the sign of \(h'\) on the far film.

## 4. The flow on a prescribed surface

We give the estimates in some detail because a bound uniform down to each film thickness is needed for the sign. Use the unit-viscosity pressure until multiplying by \(\mathrm{Ca}\). Write \({\cal U}(\psi)=(-\psi_z,\psi_r)/r\). Let
\[
 \psi_P(r)=-\int_r^1 t[-1+2R_\infty^2(1-t^2)]\,dt .
\]
It is \(\psi_\infty\) at the axis. Choose a fixed smooth radial cutoff equal to one near the wall and zero outside a thin wall neighborhood. Set \(\psi_o=\psi_\infty+\text{cutoff}\cdot(\psi_P-\psi_\infty)\). Take this neighborhood thinner than half the uniform lower bound on \(h\) for \(\xi\ge\delta/2\). For \(z\le1/2\) use
\[
 \psi_c=\chi\psi_\ell+(1-\chi)\psi_o .
\]
Here and below extend terms supported by \(\chi\) by zero beyond the graph. Interpolate smoothly in \(z\) from \(\psi_o\) to \(\psi_P\) between \(1/2\) and 1 and then use \(\psi_P\). Set \(u_c={\cal U}(\psi_c)\) and
\[
 q_c=-\int_{-\infty}^z \chi L\,dz+q^1-8R_\infty^2 (z-1)\chi_P(z),
 \qquad q^1=\chi\partial_r U_r ,
\]
where \(\chi_P=0\) up to 1 and \(=1\) from 2 onward. The improper integral converges by (12) for fixed \(\varepsilon\). This field is solenoidal, tangent to the bubble and equal to \(-e_z\) on the wall by the stream values and derivatives in (2). Near the cap away from the graph it vanishes. Put
\[
 {\cal B}=\Delta u_c-\nabla q_c,\qquad
 {\cal G}=-2(D u_c\,n)_{\tan}.
\]
These data vanish ahead of \(z=2\), and are uniformly \(C^\gamma,C^{1,\gamma}\), respectively, on compact regions separated from the thin film and the point \(\xi=0\).

On \(\xi\le\delta/4\), center a slab of a fixed number of local thicknesses at \(z\), writing \(d=d(\xi),\ h_0=h(\xi)\). The same estimates hold on a slab of ten thicknesses for sufficiently small \(\delta\). Sup norms plus Hölder norms in coordinates divided by \(h_0\) are denoted by a subscript \({\rm sc}\), also for derivatives measured in those coordinates. Then
\[
 \|{\cal B}\|_{C^\gamma_{\rm sc}}\le C d^{-2}E,\qquad
 \|{\cal G}\|_{C^{1,\gamma}_{\rm sc}}\le C E,\qquad
 \|\partial_z^{\Sigma}(-q^1+2n\cdot D u_c\,n)\|_{C^\gamma_{\rm sc}}
                                                      \le C d^{-2}E. \tag{13}
\]
The derivative \(\partial_z^\Sigma\) follows the graph. To verify (13) put \(\eta=(1-r)/h\). Taylor expansion in \(h\) of (2) gives \(U_z+1=(1-m/h)B_1(h,m,\eta)\) with bounded smooth \(B_1\) because the bracket in (2) vanishes to second order in \(h\). Integrating once in \(r\) and differentiating at fixed \(r\) gives \(U_r=h'B_2(h,m,m/h,\eta)\) with bounded smooth \(B_2\). The arguments range in fixed compact sets. At fixed \(r\), \(\eta_z=-\eta h'/h\). Thus each radial derivative costs \(O(d^{-2})\) and each axial derivative \(O(d^{-1})\), retaining one factor \(E\) in the perturbation, through the orders used here. The bounds hold in the scaled Hölder norm by (12). The exact axial radial Laplacian cancels the derivative of the pressure integral. The remaining axial terms are \(\partial_z^2 U_z-\partial_z q^1\). The radial component reduces to \((r^{-1}\partial_r-r^{-2}+\partial_z^2)U_r\), since \(q^1=\partial_r U_r\). At the interface \(\partial_r U_z=0\) identically, so the tangential stress is controlled by \(\partial_z U_r\) and \(h'\) times axial or radial diagonal derivatives. Its tangential derivative costs at most \(C d^{-1}\) more. The normal strain and \(q^1\) cost \(C d^{-1} E\) and their graph derivative \(C d^{-2} E\). This proves (13), including derivatives of the normal.

### 4.1. A weighted estimate

Solve for a correction \(w,\pi\) by
\[
 -\Delta w+\nabla\pi={\cal B},\quad \operatorname{div}w=0,\quad
 w|_{\rm wall}=0,\quad w\cdot n|_\Sigma=0,\quad
 2(Dw\,n)_{\tan}|_\Sigma={\cal G}.                                  \tag{14}
\]
Use the closed \(H^1\) space of solenoidal fields with these homogeneous velocity conditions, initially without imposing symmetry. Let \(\ell(z)=h\) up to \(\xi=\delta/4\), smoothly continued to 1 by \(\xi=\delta/2\) with bounded derivative, bounded above and below away from the thin region. For an arbitrary center \(z_c\), set
\[
 t(z)=\int_{z_c}^z\frac{ds}{\ell(s)},\qquad
 \omega(z)=e^{-\lambda\sqrt{1+t(z)^2}},\qquad 0\le\lambda\le1 .
\]
Then \(|\omega'|\le C\lambda\omega/\ell,\ |\omega''|\le C\lambda\omega/\ell^2\). Uniform Korn, Poincaré and trace estimates on this space are
\[
 \|\omega\nabla v\|_2+\|\omega v/\ell\|_2+
        \|\omega v/\sqrt\ell\|_{L^2(\Sigma)}
                         \le C\|\omega Dv\|_2.                       \tag{15}
\]
For the thin region cover by full radial patches centered at the wall of axial and azimuthal widths comparable to the local thickness. After rotation and dilation they are uniformly Lipschitz perturbations of rectangular boxes, with a fixed-size wall face of zero trace. In detail choose widths \(c h_0\) with fixed small \(c\). The normalized thickness is \(h(z_c+h_0 t)/h_0\), close to 1 in \(C^1\) by the small slope bound from (12) and the front and outer equations. The wall curvature in scaled coordinates is \(h_0\). The usual Korn inequality with a zero trace face transfers by a \(C^1\)-small change of variables, absorbing the small multiple of the full gradient. Poincaré and the trace inequality transfer on the same boxes. One obtains bounded overlap by taking equally spaced centers in the integrated variable \(t\) and then on each circle at spacing comparable to \(h_0\). The weight is comparable on the patches. The compact remaining region, truncated slightly inside the thin region and at \(z=2\), is a uniformly \(C^1\)-small deformation of the corresponding fixed truncated sphere domain by §3. It has a wall piece of fixed area. Apply the same inequalities there with the weight comparable on that whole set. Ahead, use overlapping unit-length cylinders. This proves (15) for every \(\lambda\) indicated. In addition, radial integration from the wall gives the slice bound \(\|v\|_r\le C\ell\|\partial_r v\|_r\), with measure \(r\,dr\), using \(\int_0^1 r\log(1/r)\,dr<\infty\) on thick slices.

For \(\lambda=0\) the data have bounded force norm
\(\|\ell{\cal B}\|_2+\|\sqrt\ell{\cal G}\|_{L^2(\Sigma)}\le C\)
by (13) and the exponential tail. Lax–Milgram applied to \(2\int D w:Dv\) gives a unique finite-energy weak solution with right side \(\int{\cal B}\cdot v+\int_\Sigma {\cal G}\cdot v\). Rotation and reflection invariance give axisymmetry without swirl. The pressure exists locally up to an additive constant by the divergence right inverse on bounded connected truncations. In detail, on each truncation use zero-trace test fields with prescribed mean-zero divergence to represent the residual by an \(L^2\) pressure. The solenoidal identity makes this independent of the lift. It extends to tests compactly supported in the axial direction and satisfying the homogeneous normal and wall conditions by subtracting their lifts. The constants can be joined on nested truncations. This obtains (14) in the usual weak formulation.

The correction has zero axial flux by divergence and finite energy. Consequently its stream function \(\phi(r,z)=\int_{R(z)}^r s w_z(s,z)\,ds\) is zero at the wall and the interface, using \(R=0\) ahead of the nose. Here \(R(z)\) denotes the bubble radius in physical axial coordinates. Equivalently integrate from the wall. Then \(\partial_z\phi=-r w_r\). One has
\[
 \|\phi/r\|_r\le C\ell\|w\|_r,\qquad
 \|\phi/r^2\|_r\le C\|w\|_r,
\]
by radial integration on thin slices and integration by parts in \(\int\phi^2 r^{-3}dr\) on thick ones. The endpoint at zero is justified by Cauchy–Schwarz applied to the primitive. For \(a=\omega^2\), test with \({\cal U}(a\phi)=a w-a'\phi e_r/r\). This is admissible in \(H^1\) by these estimates and the identities for the derivatives of \(\phi\). They show its difference from \(a w\) in the norm \(\|\omega^{-1}\nabla\cdot\|_2\) is at most \(C\lambda\|\omega\nabla w\|_2\), and likewise in the norm with \(\ell^{-1}\) in place of a derivative. Its boundary value equals \(a w\) on the interface. Applying (15) and choosing a fixed sufficiently small positive \(\lambda\) yields
\[
 \|\omega\nabla w\|_2^2\le
 C\left(\int_\Omega\omega^2\ell^2|{\cal B}|^2+
                \int_\Sigma\omega^2\ell|{\cal G}|^2\right).           \tag{16}
\]
The same estimate holds for every center. In particular it gives exponential localization in axial distance on the forward cylinder beyond the support of the forcing.

### 4.2. Local regularity and scaling

Here is the precise use of linear elliptic theory. On nested unit-size patches with a uniformly bounded \(C^{3,\gamma}\) boundary graph, use the local Stokes estimate
\[
 \|v\|_{C^{2,\gamma}}+\|p\|_{C^{1,\gamma}}
 \le C\big(\|v\|_{L^2}+\|p\|_{L^2}+\|B\|_{C^\gamma}
       +\|\Phi\|_{C^{1,\gamma}}+\|g_0\|_{C^{2,\gamma}}
       +\|g_1\|_{C^{1,\gamma}}\big).                                 \tag{17}
\]
On the right use the larger patch. Here \(-\Delta v+\nabla p=B,\ \operatorname{div}v=\Phi\). The boundary data are either the vector Dirichlet datum \(g_0\), or \(v\cdot n=g_0,\ 2(Dv\,n)_{\tan}=g_1\). There is no \(g_1\) in the Dirichlet case, and no boundary data on an interior patch. Patches are chosen to meet at most one physical boundary. One can subtract any constant from pressure on both sides.

For specificity, these are the local Schauder estimates for the Stokes system with complementing conditions. The columns for velocity and pressure have orders 2 and 1. Momentum rows have shift 0 and the divergence row shift \(-1\). Boundary values and stress have orders 0 and 1 in velocity. The interior symbol determinant is a nonzero multiple of \(|\xi|^6\). The boundary complementing check for both sets of conditions follows by taking a decaying tangential Fourier mode of nonzero frequency in a half-space. Integration against its conjugate over the normal half-line gives \(2\int|D v|^2=0\) by the homogeneous boundary conditions and the divergence equation. Hence the mode vanishes, as does its pressure. There are three boundary conditions, as required. In smooth local graph coordinates the coefficients and the normal have the required Hölder bounds, including two derivatives for the normal datum. Localizing the Agmon–Douglis–Nirenberg estimates and interpolating lower derivatives gives (17). In particular the \(C^1,C^0\) lower terms from a cutoff are replaced by \(L^2\) norms by interpolation on nested patches. One can iterate on gaps \(2^{-j}\) with a fixed absorption factor smaller than the reciprocal of the geometric growth of the cutoff constants. All normalized patches used below have uniformly positive separation between the inner patch and the artificial boundaries.

We explain also how to use the estimate on the variational solution. On smooth domains with smooth data, the local weak solution is smooth by linear boundary regularity. One direct verification starts in a flattened half-ball with the vector field pulled back by the divergence-preserving Piola map. The homogeneous normal constraint becomes a zero last component and divergence is the ordinary divergence. For tangential difference quotients, the weak form tested by their backward differences with a squared interior cutoff controls their local \(H^1\) norms. More explicitly, for \(v_h,\pi_h\) the first tangential quotients in this chart, subtraction of the weak equations gives a bounded right side in the dual of \(H^1\) on supported tests, since coefficients are smooth, \(v\in H^1\), and the pressure term is exactly \(-\int\pi_h\operatorname{div}\). On a smaller half-ball the divergence right inverse gives
\[
 \|\pi_h-(\pi_h)_{\rm avg}\|_2
        \le C(1+\|\nabla v_h\|_2)
\]
there, with the data and original norms absorbed in \(C\). The pressure mean is bounded by the same right side using a smooth interior average and transferring the difference to that bump. In a test with \(\zeta^2 v_h\) supported in this half-ball the pressure term contains only \(2\zeta\nabla\zeta\cdot v_h\), as \(\operatorname{div}v_h=0\). The local Korn inequality for the pulled-back bilinear form (or change back to physical variables and Korn with an \(L^2\) term), the uniform \(L^2\) bound of \(v_h\), and Young's inequality now bound the squared \(H^1\) norm on a smaller half-ball by an arbitrarily small multiple of that on the larger one plus a constant polynomial in the inverse gap. Nested iteration gives tangential \(H^1,L^2\) estimates uniform in \(h\). Divergence yields the missing second normal derivative of the normal velocity. The other two normal second derivatives and the normal pressure derivative follow from momentum, since the normal principal coefficient matrix together with divergence is invertible by the symbol check. Iterating tangentially and then recovering normal derivatives gives smoothness for smooth data. Dirichlet and interior patches use the same argument. This justifies the classical estimates on smooth approximations.

At fixed \(\varepsilon\) the actual surface can be approximated in \(C^3\) on compact sets by smooth surfaces with bounded \(C^{3,\gamma}\) norms and the same fixed positive wall separation up to a factor two. For example smooth the axial graph by convolution on its end, the radial graph on the cap by radial convolution in the transverse plane, and blend on a fixed invertible overlap using the axial graph there. The overlap exists since \(Z'\ne0\) near the join and the axial graph slope is bounded away from zero there. The radial approximation can be recentered at its nose. The tail converges with the original exponential bound for each fixed \(\varepsilon\), taking smoothing radii tending to zero and smaller than \(\varepsilon^2\). Use the resulting composite fields and the same variational construction. The global \(H^1\) bounds are uniform in the approximation at fixed \(\varepsilon\), by (13)–(15) with constants allowed here to depend on \(\varepsilon\). Local pressure norms modulo constants follow from the divergence right inverse. Thus (17) and compactness yield a limit locally in \(C^2,C^1\) in the converging charts, with the full Hölder bounds by passage to the limit in difference quotients. It agrees with the variational solution. Indeed (16) and the local estimates give exponential decay of the corrections and their first derivatives at both ends at fixed \(\varepsilon\), and integrable pressure gradients there. This follows by convolving exponentially decaying data with the exponentially decaying weight in (16), whose decay rate is positive for fixed \(\varepsilon\). The limit can therefore be integrated by parts against all finite-energy tests by taking end sections along which the \(L^2\) trace of the test tends to zero. Uniqueness of the variational solution applies. The argument gives regularity before using the uniform estimates on the original domain.

We now retain constants uniform in \(\varepsilon\). On a slab of ten local thicknesses with \(z_c=z_b+\xi_c,\ \xi_c\le\delta/4,\ h_0=h(\xi_c),\ E_0=E(\xi_c)\), we claim
\[
          \|\nabla w\|_{L^2({\rm slab})}\le C h_0 E_0 .               \tag{18}
\]
The weight centered there is bounded below on the slab. In the thin part the right side of (16) is controlled by
\(C\int\omega^2 h^2 E^2\,dt\),
since \(dz=h\,dt\) there, the section area is \(O(h)\), and (13) holds. Choose a fixed small \(\delta_1<\delta/4\) after choosing \(\lambda\). Throughout \(\xi\le\delta_1\),
\[
       |\partial_t\log(hE)|
       \le |h'|+(\sigma h/\varepsilon)\mathbf 1_{\xi<0}
       \le\lambda/2
\]
almost everywhere, by (7), (10) and the slope of the sphere. Thus the integral up to that endpoint is \(O(h_0^2 E_0^2)\) for centers there. The weight on the remaining region is bounded by \(C h_0 E_0\), by integrating the same inequality up to \(\delta_1\) where \(h\) is bounded below. Use the global unweighted data bound on this region. Centers with \(\xi_c\ge\delta_1\) use the global bound directly. This proves (18).

Dilate a three-dimensional patch by \(1/h_0\), taking the pressure variable \(h_0(\pi-\pi_{\rm avg})\). Axisymmetry contributes a factor \(O(h_0)\) to the squared gradient integral from restricting the azimuthal aperture, canceling the factor \(1/h_0\) from dilation. Hence the scaled gradient \(L^2\) bound is \(C h_0 E_0\), and wall Poincaré gives the same for the velocity. The scaled volume and boundary data \(h_0^2{\cal B}, h_0{\cal G}\) have the corresponding Hölder bounds \(C h_0 E_0\) by (13). The scaled pressure modulo a mean has this \(L^2\) bound too, by testing against the divergence lift on a rescaled full-width patch. Such patches are uniformly close to boxes as in (15), with bounded higher chart norms by (12), so the right inverse is uniform by Piola transfer. Applying (17) on smaller patches covering the central slab gives
\[
 \|w\|_{C^{2,\gamma}_{\rm sc}}+
 \|h_0(\pi-\pi_{\rm avg})\|_{C^{1,\gamma}_{\rm sc}}\le C h_0 E_0.    \tag{19}
\]
Use a bounded number of overlapping patches for fixed multiples of a thickness and take local means there. On the compact remaining region the ordinary estimates are uniform by fixed coverings. Ahead of \(z=2\) the estimates decay exponentially away from the data by (16). Equation (19) gives \(|\nabla\pi|\le C h_0^{-1} E_0\), integrable along the trailing wall for fixed \(\varepsilon\). The radial pressure oscillation tends to zero there as well. Fix the pressure constant by \(\pi(-\infty)=0\).

## 5. The fixed point

Set
\[
 u=u_c+w,\qquad p=-1/(1-m)+\mathrm{Ca}(q_c+\pi),\qquad
 T(f)=\mathrm{Ca}\,\partial_{s_{\rm arc}}
                  (-\pi-q^1+2n\cdot D u\,n)\big|_\Sigma ,
\]
using arclength toward the nose, and record the answer in the \(\xi\) coordinates of §1. Equations (13), (19), (12) give
\[
       \|T(f)\|_{\gamma,I_\xi,d^2}\le C\varepsilon^3 d^{-2}E .
 \tag{20}
\]
Indeed an unscaled pressure derivative or second velocity derivative costs \(C h_0^{-1}E_0\) in (19). The normal derivative is bounded by the curvature bounds on the graph. To cover an interval of length \(2d^2\) use \(h\asymp d^2\) and a bounded number of overlapping slabs. On the compact remaining region use the unscaled bounds. At the cap join the common arclength derivative is continuous and each change of coordinates is Lipschitz, so the Hölder bound also crosses the join. At the axis the scalar before differentiation is rotationally invariant and \(C^{1,\gamma}\), hence its tangential derivative vanishes. Thus choosing \(M\) at least the constant of (20) and then \(\varepsilon\) small makes \(T\) a self-map of \({\cal F}_M\).

It is continuous for locally uniform convergence. By §3 input convergence gives convergence of the profiles and composite data at fixed \(\varepsilon\). Extract the Stokes corrections locally in \(C^2,C^1\) by (19) and its compact-region version, with the pressure normalized using the common exponential estimate. The limit satisfies the same problem (14), has finite energy and has the same end decay. Variational uniqueness as in §4.2 identifies it. Therefore the full outputs converge locally uniformly, including at the moving physical junction. Schauder–Tychonoff on this compact convex subset of \(C_{\rm loc}\) now gives a fixed point. At that point (4) and the zero trailing limit of the scalar remainder give \(K=-p+2\mathrm{Ca}\,n\cdot D u\,n\) on the interface by integration. The tangential stress vanishes by (14). The wall data and both far fields follow from (2), the forward Poiseuille field, and (19). In particular \(\nabla p\to-8\mathrm{Ca}R_\infty^2 e_z\) ahead.

## 6. Smoothness and end decay

We include the regularity step since fixed-surface Stokes regularity alone does not give a smooth free surface. Near any interface point take a patch of radius \(\ell_0\) comparable to the local thickness in the thin region, and of a fixed sufficiently small size elsewhere. Rescale space by \(1/\ell_0\), leaving velocity unchanged and using pressure \(\Pi=\ell_0 p/\mathrm{Ca}\). Rotate to a tangent plane and use a graph \(x_3=G(x')\), flattening by vertical translation. On uniform patches the graph, velocity and pressure modulo a local constant are bounded in \(C^{3,\gamma}, C^{2,\gamma}, C^{1,\gamma}\), respectively. For the graph this follows from (12) and the radial cap regularity. For velocity and pressure use (2), (19) and the composite formulas, since \(h_0^2 L=O(1)\) in the thin region. The curvature equation is now
\[
        {\cal K}(G)=\mathrm{Ca}(-\Pi+2 n\cdot D_{\rm sc}u\,n).
 \tag{21}
\]
The left side, up to orientation, is the uniformly elliptic graph mean curvature operator. The local pressure constant in (21) will disappear by differentiation.

Here are details of the bootstrap. Suppose the three fields in flattened coordinates have local \(C^{j+3,\gamma}, C^{j+2,\gamma}, C^{j+1,\gamma}\) bounds for \(j\ge0\), respectively. For a tangential multi-index of order \(j\), apply that derivative followed by one tangential difference quotient of step \(b\), and call the resulting fields \(G_b,u_b,\Pi_b\). On smaller patches the same norms with one order less are bounded uniformly in \(b\) for these quotients, with orders \(2,1,0\) respectively. Choose a smooth cutoff \(\eta\) inside the original patch, one on the desired smaller patch, with trace \(\eta_0\) on the graph. Use (17) in the original chart on \(\eta u_b,\eta\Pi_b\), and the scalar elliptic Schauder estimate at order \(3,\gamma\) on \(\eta_0 G_b\) in (21). Use the same original pair of nested charts for every step of the induction. All cutoff supports are in the fixed inner chart, with the products extended by zero back to the original chart. Thus neither elliptic estimate has a changing separation constant. These estimates have the form
\[
 \begin{split}
 A_b&:=\|\eta u_b\|_{2,\gamma}+\|\eta\Pi_b\|_{1,\gamma}
                   \le C B_b+C_j,\\
 B_b&:=\|\eta_0G_b\|_{3,\gamma}
                   \le C\mathrm{Ca}\,A_b+C_j .
 \end{split}                                                       \tag{22}
\]
We justify which terms enter the constants. Use the product difference rule with unshifted principal coefficients acting on the quotient and shifted lower factors multiplying coefficient differences. The pulled-back Laplacian involves \(\nabla G\) in the second-order coefficients and \(\nabla^2G\) in the first-order coefficients. Its coefficient variations in \(C^\gamma\) therefore require only \(G_b\) through order two. The divergence and shear boundary operators use \(\nabla G\), so their variations in \(C^{1,\gamma}\) likewise require at most two derivatives of \(G_b\). The normal velocity datum \(n(G)\cdot u=0\) requires \(C^{2,\gamma}\). The only extra term there is a bounded \(C^{2,\gamma}\) coefficient times \(\eta_0\nabla G_b\). The coefficient uses the undifferentiated velocity and graph, with the same initial uniform bound on shifted arguments. Thus only this term contributes \(C B_b\). In (21), the variation of the principal coefficient times \(\nabla^2G\) in \(C^{1,\gamma}\) requires at most two derivatives of \(G_b\). The highest remaining flow terms are \(\mathrm{Ca}\) times \(\eta\Pi_b,\eta\nabla u_b\) on the boundary in \(C^{1,\gamma}\). This gives the second inequality. In either equation a derivative landing on the cutoff lowers the required quotient order by one. Any product splitting the \(j+1\) tangential operations between factors uses only the induction hypothesis. The unsplit highest terms occur with coefficient one, so the constants \(C\) multiplying \(B_b,A_b\) depend only on the original patch bounds, independently of \(j\) and cutoff derivatives. The constants \(C_j\) may depend on the smaller patch and on \(j\).

Choose \(\mathrm{Ca}\) sufficiently small once to absorb in (22). Compactness of difference quotients gives the next tangential regularity with the indicated Hölder bounds. For velocity and pressure, recover the missing normal derivatives by the momentum equations together with the normal derivative of divergence. In flattened coordinates the normal principal matrix on \(\partial_3^2 u,\partial_3\Pi\) is invertible by the Stokes symbol in the transformed normal direction. Its right side involves at most one normal derivative of velocity in second-order terms and only tangential first pressure derivatives. Applying derivatives of successively higher normal count therefore recovers all derivatives at the next order, with the just obtained \(G\) regularity. This proves the induction. One may choose nested patches with positive limiting radius, because only the lower constants depend on derivatives of the cutoffs. At fixed \(\varepsilon\) the same bounds are uniform under translations sufficiently far down the film. Consequently the derivatives of \(h-m\) of all orders tend to zero there. Otherwise translated graphs with uniformly bounded higher derivatives would have a subsequential derivative limit different from zero, although (12) forces the constant graph as their locally uniform limit. This also handles the higher-order end requirement in the question.

## 7. Monotonicity, including the infinite tail

On the cap \(Z'<0\) for \(r>0\), with \(Z'(0)=0\). On \(\tau\le\xi\le\delta\), \(h_s'\asymp \xi\) and (10) gives \(h'>0\). In the inner variable \(x\), \(Y'(x)>0\) for \(-L\le x\le x_*\) for each fixed \(L\) and sufficiently small \(\varepsilon\), by (7) and the positive lower bound of \(H'(x/\alpha)/(1+x_+)\) there. It remains to choose one fixed \(L\) beyond which the sign persists to \(-\infty\).

Write \(y=Y-1\). On \(x\le0\), (12) implies
\[
 \sum_{j=0}^3 |y^{(j)}(x)|
       +\varepsilon^\gamma[y''']_{C^\gamma([x-\varepsilon,x+\varepsilon]\cap(-\infty,0])}
                         \le C e^{\sigma x}.                       \tag{23}
\]
Fix \(L>2\) large. Then \(y(-L)\ge c_L>0\) by (7). For any center \(a\le-L\), let
\[
 A(x)=\sum_{j=0}^3|y^{(j)}(x)|+
  \varepsilon^\gamma[y''']_{C^\gamma(I_x)},\quad
 I_x=[x-\varepsilon,x+\varepsilon]\cap(-\infty,-L],
 \quad N_a=\sup_{x\le-L} e^{-B(x-a)_+} A(x)
\]
with a fixed \(B>\sup 1/\alpha\). Put \(U(x)=N_a e^{B(x-a)_+}\), so \(A(x)\le U(x)\), \(\log U\) is \(B\)-Lipschitz and \(U(x)\ge c_L e^{-B(-L-x)}\). These facts follow from the endpoint and \(0<N_a<\infty\).

At the fixed point the stronger local estimate is
\[
   \|f(\varepsilon\,\cdot)\|_{\gamma,I_x,\varepsilon}
                                  \le C_L\varepsilon U(x),
                                  \qquad x\le-L.                   \tag{24}
\]
For \(x\ge-L-1\) use (3) and the endpoint lower bound. Farther left apply (16) centered at the physical point \(z_b+\varepsilon x\). On the tail \(s\le-L\) the weight at \(z_b+\varepsilon s\) is bounded by \(e^{-c|s-x|/\varepsilon}\), since \(\ell=h\asymp\varepsilon^2\). Estimate (13) holds with \(E(\varepsilon s)\) replaced by \(U(s)\) for the pointwise bounds. Indeed the defining estimates of \(A\) give
\(|h-m|\le C\varepsilon^2 U,\ |h^{(j)}|\le C\varepsilon^{2-j}U\)
for \(1\le j\le3\). One can retain one such small factor in each term of (13) and bound the others by (23). The same argument gives the local scaled Hölder estimates with \(U(x)\) on any fixed number of thicknesses about \(x\), which are inside the tail. The tail integral in (16) is bounded by
\[
 C\varepsilon^3 U(x)^2\int_{-\infty}^{-L}
                e^{-2c|s-x|/\varepsilon+2B|s-x|}\,ds
                   \le C\varepsilon^4 U(x)^2.
\]
The remaining part is bounded by \(C e^{-2c(-L-x)/\varepsilon}\) times the unweighted data bound, which is at most \(C_L\varepsilon^4 U(x)^2\) by the endpoint lower bound. Thus (18)–(19) apply with \(U(x)\) in place of \(E_0\), giving (24) by the formula for \(T\).

Set \(\lambda_+=1/\alpha\). Equation (6) and (24) give
\[
 y'''-\lambda_+^3 y=q,\qquad
 \|q\|_{\gamma,I_x,\varepsilon}
       \le \theta U(x),\qquad
 \theta=C e^{-\sigma L}+C_L\varepsilon^2 .                          \tag{25}
\]
The Taylor error in \(F(1+y)\) is quadratic, the geometry errors have \(O(\varepsilon^2)\) first derivatives near zero and vanish at \(y=y'=y''=0\), and the last term is bounded by (24) times \(C\varepsilon\). Equation (23) and the product rule give the seminorms as well.

Decompose \((y,y',y'')=p(1,\lambda_+,\lambda_+^2)+Y_-\) into the positive real mode and the two modes with real part \(-\lambda_+/2\). The spectral projections are uniformly bounded. The stable components integrate from \(-\infty\) by boundedness of the solution. Since \(U\) is nondecreasing,
\(|Y_-(x)|\le C\theta U(x)\).
Integrate \(p'=\lambda_+p+O(\theta U)\) from \(a\) forward or backward to get
\[
 |p(x)|\le C e^{B(x-a)_+}(|p(a)|+\theta N_a).
\]
For the forward integral use \(B>\lambda_+\). For the backward one the exponential kernel decays. Equation (25) bounds \(y'''\) and its scaled Hölder seminorm in terms of the previous components and the same error. Hence \(N_a\le C|p(a)|+C\theta N_a\), with constants independent of \(L,a,\varepsilon\). Choose \(L\) large and then \(\varepsilon\) small so that \(p(a)\ne0\) and \(|Y_-(a)|<\frac12\min(1,\lambda_+)|p(a)|\). Thus \(y(a)\) and \(y'(a)\) have the same nonzero sign everywhere on the tail. Since \(y(-L)>0\), the sign is positive.

The curve from the film to the nose therefore has strictly decreasing radius and strictly increasing axial coordinate away from the axis. The radial cap and graph join smoothly, and reversal of orientation and arclength parametrization give the required proper embedding from the nose. The supremum bubble radius is \(1-m<1\). The flow, stress, end conditions and all regularity assertions were proved above. Finally the matched parameters in §3 give \(m/\varepsilon^2=\kappa+O(\varepsilon^{1/3})\), as claimed. \(\square\)
