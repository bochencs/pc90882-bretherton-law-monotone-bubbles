# Monotonicity of the uncollared branch in PC-90882

This is a proof of Milestone 1 using the earlier existence construction in Physics Commons issue 6921. It proves the two required signs, including arbitrarily far down the film. It does not prove that all monotone solutions belong to this branch.

## Inputs and notation

Reference [B] is pc-90720/PROOF.md at commit 3439fc59975159c2fc636335fbd2fa3e770e1ddb of wwwbxy123/physics-commons-solutions. This is the public AI-checked manuscript cited by the question. We use its uncollared construction in §7 and its intermediate estimates, not just the statement of its Theorem 2. We do not reprove the underlying existence theorem here. All labels of the form (5.16) below refer to [B].

Put \(\varepsilon=(3\mathrm{Ca})^{1/3}\). For every sufficiently small \(\varepsilon>0\) take the solution of [B, §7]. It satisfies the smoothness and far-field conditions in PC-90882. It has \(h_\infty=\alpha\varepsilon^2\) with \(\alpha=\kappa+O(\varepsilon^{1/3})\). On its film and first meniscus the longitudinal coordinate is \(z=z_2+\xi\), and
\[
 x=\xi/\varepsilon,\qquad h=\alpha\varepsilon^2(1+y(x)),\qquad
 y(x)=H_1(x/\alpha)-1+v(x),\qquad
 \|v\|_{W_1}\le C\varepsilon^{4/3},\quad x\le x_*=\varepsilon^{-1/3}.
 \tag{A}
\]
Here \(H_1\) is the increasing front solution in [B, Lemma 3.1]. We use (3.20) and Lemma 4.1 with the parameter change in §7. For \(x\le0\), the admissible class bound (2.20) gives, with \(\gamma=1/2\),
\[
 \sum_{j=0}^3|y^{(j)}(x)|+
 \varepsilon^\gamma[y''']_{C^\gamma([x-\varepsilon,x+\varepsilon]\cap(-\infty,0])}
 \le C e^{x/2}.                                                     \tag{B}
\]
These estimates concern a single family of constructed solutions. Constants below are independent of \(\varepsilon\) and of the location in the film. A subscript \(L\) permits dependence on the fixed endpoint \(-L<0\) of a left tail.

The difficulty is that the error in (A) need not decay as fast as \(H_1'(x/\alpha)\) at \(-\infty\). We prove a relative estimate separately at every point of that tail. No assertion about the precise far-field exponent is needed.

## 1. A weight centered at an arbitrary point

Fix positive constants \(b,K\) with
\[
 0<b<\tfrac12\inf_\alpha(1/\alpha),\qquad K>\sup_\alpha(1/\alpha)
\]
over a fixed compact neighborhood of \(\kappa\) in \((0,\infty)\). For \(t\le -L\), set
\[
 E_t(x)=\exp\big(b(t-x)_++K(x-t)_+\big),\quad I_x=[x-\varepsilon,x+\varepsilon]\cap(-\infty,-L],
\]
\[
 N_t=\sup_{x\le-L} E_t(x)^{-1}
 \left(\sum_{j=0}^3|y^{(j)}(x)|
       +\varepsilon^\gamma[y''']_{C^\gamma(I_x)}\right).
\]
Choose \(L\ge2\), held fixed when taking \(\varepsilon\) small. From (A), \(y(-L)\ge c_L>0\), since \(H_1(-L/\kappa)>1\). Therefore \(0<N_t<\infty\) by (B), and
\[
             N_t E_t(x)\ge c_L e^{-K(-L-x)},\qquad x\le-L.           \tag{C}
\]
In what follows put \(U(x)=N_tE_t(x)\) for the fixed center \(t\). Its logarithm is Lipschitz with a fixed constant \(K\).

Let \(f(\xi)\) denote the derivative of the normal-stress remainder of the fixed point, as in [B, Proposition 5.5 and §7]. We claim
\[
 |f(\varepsilon x)|+\varepsilon^\gamma
       [f(\varepsilon\,\cdot)]_{C^\gamma(I_x)}
            \le C_L\varepsilon\,U(x),\qquad x\le-L.                \tag{D}
\]
The key is the weighted energy inequality (5.16) of [B] with arbitrary center. The bound on the global \(Y\)-norm alone would not give (D).

## 2. Proof of the localized stress bound

For \(-L-1\le x\le-L\), (D) follows directly from (2.16), Proposition 5.5 and (C). For \(x<-L-1\) center the weight (5.10) at \(z_0=z_2+\varepsilon x\). Throughout the left tail the thickness \(h\) is comparable to \(\varepsilon^2\). Thus for \(z=z_2+\varepsilon s,\ s\le-L\), the weight satisfies
\[
 \omega_{z_0}(z)\le e^{-c|s-x|/\varepsilon}.
\]
It is bounded below by a fixed positive constant for \(|z-z_0|\le10h(z_0)\). On \(s\ge-L\) it is at most \(e^{-c(-L-x)/\varepsilon}\), by monotonicity of the integrated distance in (5.10).

Write \(F,G\) for the bulk and boundary residuals of the composite velocity in [B, Lemma 5.1]. On the tail, their pointwise bounds are
\[
                |F|\le C\varepsilon^{-2}U(s),\qquad |G|\le C U(s).
 \tag{E}
\]
On every fixed multiple of a local thickness centered at \(x<-L-1\), these same bounds with \(U(x)\) hold in scaled \(C^\gamma\) and scaled \(C^{1,\gamma}\), respectively. Here a scaled norm multiplies each derivative and each Hölder seminorm by the corresponding power of \(h(z_0)\).

We give details for the replacement of the decay factor in Lemma 5.1. By definition of \(U\), for \(j=1,2,3\) the derivatives in \(z\) of \(h\) have bounds \(C\varepsilon^{2-j}U(s)\), and \((h-h_\infty)/h\) has bound \(C U(s)\). These estimates hold in scaled \(C^\gamma\) on each indicated slab by the bound for \(y'''\) and the mean value theorem, subdividing the fixed multiples of \(\varepsilon\) in \(s\) when necessary. Every factor also has its original bound with \(U\) replaced by a constant by (B). Thus products retain one factor \(U\), even when \(U\) is large. In (5.8)–(5.9) the normalized radial coordinate is \(\eta=(1-r)/h\). The axial velocity perturbation is \((h-h_\infty)/h\) times a smooth bounded coefficient and the radial velocity is \(h_z\) times such a coefficient. At fixed \(r\), \(\partial_z\eta=-\eta h_z/h\). In the bulk the remaining axial terms are
\(\partial_z^2 u_{{\rm lub},z}-\partial_z q^1\), with \(q^1=\partial_r u_{{\rm lub},r}\). They are \(O(\varepsilon^{-2}U)\). The radial terms
\((r^{-1}\partial_r-r^{-2}+\partial_z^2)u_{{\rm lub},r}\)
are \(O(\varepsilon^{-1}U)\). On the interface \(\partial_r u_{{\rm lub},z}=0\), so the tangential stress has size \(O(|h_{zz}|+h_z^2/h)\), and its tangential derivative is \(O(\varepsilon^{-1}U)\) by the same formulas. The total \(z\)-derivative along the interface of \(-q^1+2n\cdot D(u_{\rm lub})n\) is \(O(\varepsilon^{-2}U)\) in scaled \(C^\gamma\). These are the computations in Lemma 5.1 with the local bounds just given. They prove (E) and the needed local versions.

Let \(w,\pi\) denote the Stokes correction and its pressure before multiplication by the capillary number. Inequality (5.16) gives
\[
 \|\omega_{z_0}\nabla w\|_2^2
 \le C\left(\int_\Omega\omega_{z_0}^2\ell^2|F|^2+
              \int_\Sigma\omega_{z_0}^2\ell|G|^2\right).
\]
Here \(\ell=h\) in the tail. There the cross-sectional area is \(O(\varepsilon^2)\), the interface measure per unit \(z\) is bounded, and \(dz=\varepsilon\,ds\). By (E) the tail contribution is at most
\[
 C\varepsilon^3 U(x)^2
 \int_{-\infty}^{-L} e^{-2c|s-x|/\varepsilon+2K|s-x|}\,ds
       \le C\varepsilon^4 U(x)^2 .
\]
On the remaining region the unweighted integrals are uniformly bounded by Lemma 5.1. Indeed on the other thin slices the powers of \(h\asymp d^2\) cancel the residual factors \(d^{-2}\), and the forcing vanishes sufficiently far ahead. The weight therefore bounds that contribution by \(C e^{-2c(-L-x)/\varepsilon}\le C_L\varepsilon^4 U(x)^2\), using (C) and \(-L-x>1\).

For precision, the local rescaling argument in the proof of [B, Lemma 5.4, (5.20)] uses a meridional gradient \(L^2\) bound, the local data norms and the uniform rescaled boundary geometry. The bound just proved gives \(C_L\varepsilon^2 U(x)\) for the gradient norm on the slab of ten thicknesses by axisymmetry and \(r\ge1/2\). In a three-dimensional patch with azimuthal width of order \(h_0=h(z_0)\) the same bound holds for the rescaled gradient norm, since spatial rescaling contributes \(h_0^{-1}\) to its square and the azimuthal width contributes \(O(h_0)\). Wall Poincaré controls the velocity. The scaled data \(h_0^2F,h_0 G\) have norms at most \(C\varepsilon^2 U(x)\) by (E). The pressure modulo its local mean obeys the same scaled \(L^2\) estimate by the local divergence solver in the proof of (5.20). Applying the local estimates of [B, Lemma 5.4a] on the same patches now gives
\[
 \|\nabla w\|_{C^\gamma_{\rm sc}}+
 h_0\big(\|\nabla^2 w\|_{C^\gamma_{\rm sc}}+
         \|\nabla\pi\|_{C^\gamma_{\rm sc}}\big)\le C_L U(x)
\]
on the smaller slabs. As usual \(C^\gamma_{\rm sc}\) denotes the sup norm plus \(h_0^\gamma\) times the Hölder seminorm. A bounded number of these patches covers the sampled interval, since \(h_0\asymp\varepsilon^2\).

Finally \(f\) is \(\varepsilon^3/3\) times the total tangential-coordinate derivative of
\(-\pi-q^1+2n\cdot D(u_{\rm lub}+w)n\) on the film. The derivative of the normal is uniformly bounded in scaled \(C^\gamma\) by the profile bounds. The preceding estimates give \(C_L\varepsilon^3\varepsilon^{-2}U(x)\) in scaled \(C^\gamma\) for \(f\). This proves (D).

## 3. Sign in the whole left tail

Set \(\lambda=1/\alpha\). The exact equation (4.1) of [B] recombines to
\[
             y'''-\lambda^3 y=q,\qquad
 |q(x)|+\varepsilon^\gamma[q]_{C^\gamma(I_x)}
 \le \theta U(x),\qquad
 \theta=C e^{-L/2}+C_L\varepsilon^2 .                              \tag{F}
\]
Indeed \((1+y)^{-3}y-y=O(y^2)\) contributes the first term using (B). The geometric corrections \(\mathcal N_1\) are smooth in \(y,y',y''\) near zero, vanish when all three vanish, and have uniformly \(O(\varepsilon^2)\) first derivatives there by (4.1) and \(\tilde g(0)=1\). The remaining forcing is \(\varepsilon\alpha^{-1}(1+\alpha^2\varepsilon^2 y'^2)^{3/2}f(\varepsilon x)\), controlled by (D). The same estimates for scaled Hölder seminorms use the product rule and (B).

Write \(Y=(y,y',y'')\). Its constant linear system has a positive real root \(\lambda\) with eigenvector \(v_+=(1,\lambda,\lambda^2)\), and two roots with real part \(-\lambda/2\). Write \(Y=pv_++Y_-\) by the corresponding real spectral projections, uniformly bounded over the parameter neighborhood. The stable part is the integral of its forcing from \(-\infty\) since \(Y\) is bounded. For \(s\le x\) one has \(U(s)\le e^{b(x-s)}U(x)\). Thus
\[
                      |Y_-(x)|\le C\theta U(x).
\]
The scalar component \(p\) obeys \(p'=\lambda p+O(\theta U)\). Integrating from \(t\) to \(x\) in either direction gives
\[
 |p(x)|\le C E_t(x)\big(|p(t)|+\theta N_t\big),\qquad x\le-L.
\]
For \(x\ge t\) this uses \(K>\lambda\), and for \(x<t\) the backward kernel decays exponentially. Equation (F) also bounds \(y'''\). Its scaled local Hölder seminorm is bounded by that of \(q\) plus a constant times the local sup norm of \(y'\), by the mean value theorem. Consequently
\[
                   N_t\le C |p(t)|+C\theta N_t.
\]
All constants in these dynamical estimates are independent of \(L,t,\varepsilon\). Choose \(L\) large and then \(\varepsilon\) small so that the last term is absorbed and \(|Y_-(t)|\le \tfrac12 \min(1,\lambda)|p(t)|\). As \(N_t>0\), \(p(t)\ne0\). In particular \(y(t)\) and \(y'(t)\) have the same nonzero sign at every \(t\le-L\). Continuity and \(y(-L)>0\) give \(y'(t)>0\) throughout this entire half-line.

## 4. The remaining interface

On \([-L,x_*]\) the derivative \(H_1'(x/\alpha)/\alpha\) is bounded below by a positive constant times \(1+\max(x,0)\), uniformly for these \(\alpha\). This follows from positivity on compact intervals and the positive limiting curvature. The error bound (A) with (3.20) is smaller, giving \(h_z>0\) up to \(\xi=\tau_*=\varepsilon^{2/3}\).

On \([\tau_*,2\delta]\) the sphere comparison of [B, (4.22), §7] gives
\[
 h_\xi=\frac{\xi-c_{\rm shift}}{\sqrt{R_0^2-(\xi-c_{\rm shift})^2}}
          +O(\varepsilon^3\xi^{-2}+\varepsilon^{7/3}\log(1/\xi)).
\]
Here \(R_0=1+O(\varepsilon^2)\), \(c_{\rm shift}=\tau_*\hat c=o(\tau_*)\). The error is \(o(\xi)\) uniformly, so the sign persists. From \(2\delta\) to the polar nose chart (2.19) and (4.21) give uniform \(C^1\) convergence to the reference circle, whose radius is strictly decreasing and axial coordinate strictly increasing with derivatives bounded away from zero on this compact piece. In the polar chart \(\theta=\xi_{\rm nose}-\xi\in[0,1/4]\), \(r=\rho(\theta)\sin\theta\) and \(z=z_2+\rho(\theta)\cos\theta\), with \(\rho\to1\) in \(C^2\) and \(\rho'(0)=0\). Hence \(r_\theta>0\) and \(z_\theta<0\) for \(\theta>0\), because \(|\rho'(\theta)|=o(1)\theta\). At the axis \(z_\theta=0\), as required.

Reversing the orientation to start at the nose now gives both monotonicity conditions of PC-90882. The film parameter already satisfies \(h_\infty/(3\mathrm{Ca})^{2/3}\to\kappa\) by [B]. This establishes Milestone 1, subject to the cited existence construction. The universal assertion (L-mono) for arbitrary solutions remains separate.
