# PC90882. Independent check of the uncollared branch

I used the question, #7972, and #6921. The argument below was derived before I read the concurrent proofs in PC90882. It proves Milestone 1 given the existence construction of #6921. It gives no classification of arbitrary monotone solutions.

## 1. Inputs from #6921

Take Theorem 2 in §7, with Pieces 1 and 4 joined. Write
\[
 \varepsilon=(3{\rm Ca})^{1/3},\qquad \tau_*=\varepsilon^{2/3},
 \quad x_*=\varepsilon^{-1/3},\quad x=(z-z_2)/\varepsilon=\xi/\varepsilon
\]
in the graph region. Thus \(h_\infty=\alpha\varepsilon^2\), \(\alpha\to\kappa\), and \(h=\alpha\varepsilon^2H(x)\) for \(x\le x_*\). Write \(\lambda=1/\alpha\in(1,2)\) and \(Y=H-1\). Lemma 4.1 and the \(W_1\) bound give
\[
 H(x)=H_1(\lambda x)+v(x),\qquad
 |v^{(j)}(x)|\le C\varepsilon^{4/3}(1+x_+)^{2-j}e^{\min(x,0)/2}
 \quad (j=0,1,2).
\]
The profile \(H_1-1,H_1',H_1''\) has positive components, decays at rate \(e^x\) as \(x\to-\infty\), and \(H_1''\to\kappa>0\) at \(+\infty\). Equation (4.1) gives
\[
 Y'''=\lambda^3Y+R,\quad
 R=\lambda^3 Y\big((1+Y)^{-3}-1\big)+{\cal N}_1+
 \varepsilon\lambda(1+\alpha^2\varepsilon^2Y'^2)^{3/2}f(\varepsilon x).
\]
Here \({\cal N}_1\) is \(\varepsilon^2\) times a uniformly smooth function of \(Z=(Y,Y',Y'')\) vanishing at zero on a fixed small ball. This follows directly by differentiating the reciprocal in (4.1) and using \(\tilde g(0)=1\). The fixed point \(f\) is the axial derivative of the correction to the lubrication normal stress, in physical units. In particular (2.16) gives
\[
 \|f(\varepsilon\,\cdot)\|_{x}\le C\varepsilon e^{x/2}
 \qquad(x\le -1).
\]
Here and below, \(\|a\|_x=\sup_{[x-\varepsilon,x+\varepsilon]}|a|+\varepsilon^\gamma[a]_{C^{0,\gamma}([x-\varepsilon,x+\varepsilon])}\), with \(\gamma=1/2\). One can cover this interval by a bounded number of smaller intervals from (2.16). The bound alone does not ensure monotonicity as \(x\to-\infty\).

## 2. A one-sided supremum

Fix large \(T\), then decrease \(\varepsilon\) depending on \(T\). Put
\[
 M(x)=|Z(x)|+\|Y'''\|_x,\qquad
 A(x)=\sup_{y\le -T} e^{-4(y-x)_+} M(y)\qquad (x\le -T).
\]
The input estimates and the equation imply \(M(x)\le Ce^{x/2}\), so \(A\) is finite. Also \(M(-T)\ge c_T>0\) by convergence to the positive profile on fixed intervals. We have
\[
 A(x)\ge c_T e^{4(x+T)},\qquad A(y)\le e^{4(y-x)_+}A(x),\qquad
 \|Z\|_x\le C\bigl(|Z(x)|+\varepsilon M(x)\bigr).
\]
The last estimate follows by integrating on the defining interval, including when it crosses \(-T\).

**Claim.** The correction obeys \(\|f(\varepsilon\,\cdot)\|_x\le C_T\varepsilon A(x)\). In particular
\[
 \|R\|_x\le (C e^{-T/2}+C_T\varepsilon^2)A(x)=:\delta A(x)
 \tag{1}
\]
with \(C\) independent of \(T\). For \(-T-1\le x\le-T\) the claim follows from the fixed weight and the lower bound on \(A\).

For the remaining \(x\), use #6921 (5.16) before the fixed decay bound is inserted. Let \(y=(z-z_2)/\varepsilon\le -T\). On the film \(h\asymp\varepsilon^2\), and the physical derivatives satisfy
\[
 |h-h_\infty|\le C\varepsilon^2 A(y),\qquad
 |h^{(j)}|\le C\varepsilon^{2-j} A(y),\qquad 1\le j\le 3.
\]
The same estimates hold in scaled \(C^{0,\gamma}\) on a slab of axial size \(O(h)\) inside the tail. This follows from the definition of \(M\), a bounded covering, and the inequality for \(A\) at neighboring centers. For boundary points of the tail the pointwise estimates suffice for the energy integral.

In (5.8)–(5.9), \(u_{{\rm lub},z}+1=(1-h_\infty/h)\Phi_z\), \(u_{{\rm lub},r}=h'\Phi_r\), and \(q^1=\partial_r u_{{\rm lub},r}\). All profiles have uniformly bounded smooth coefficients. Each fixed-\(r\) axial derivative costs at most \(C/\varepsilon\) through two derivatives, using \(\partial_z|_r=\partial_z|_\eta-(h'/h)\eta\,\partial_\eta\). A radial derivative costs \(C/\varepsilon^2\). In the volume forces
\[
 F_z=\partial_z^2u_{{\rm lub},z}-\partial_z q^1,\qquad
 F_r=(\partial_z^2+r^{-1}\partial_r-r^{-2})u_{{\rm lub},r}
\]
the large pure radial derivatives cancel. This gives bounds \(C\varepsilon^{-2}A(y)\) and \(C\varepsilon^{-1}A(y)\), respectively. The slip residual \(G\) is controlled by \(C(|h''|+|h'|^2/h)\) since \(\partial_r u_{{\rm lub},z}=0\) at the interface. Differentiating its trace costs at most \(C/\varepsilon\). Thus \(\|G\|_{C^{1,\gamma}_{h}}\le C A(y)\) in the norm scaled by \(h\). The derivative of the trace of \(-q^1+2nD(u_{\rm lub})n\) has scaled \(C^{0,\gamma}\) bound \(C\varepsilon^{-2} A(y)\). These estimates use at most three derivatives of the graph.

Take \(z_0=z_2+\varepsilon x\), \(x\le-T-1\), \(h_0=h(z_0)\). The weight (5.10) satisfies \(\omega^2\le e^{-c|x-y|/\varepsilon}\) on the tail by \(d\tau=dz/h\). Elsewhere \(\omega^2\le e^{-c(-T-x)/\varepsilon}\) by monotonicity of \(\tau\). The unweighted source integral in (5.16) is bounded by Lemma 5.1, using \(h\asymp d^2\) and the fixed film decay. Hence
\[
 \|\omega\nabla w\|_2^2
 \le C\varepsilon^3\int_{-\infty}^{-T} e^{-c|y-x|/\varepsilon} A(y)^2\,dy
      + C e^{-c(-T-x)/\varepsilon}
 \le C\varepsilon^4 A(x)^2 .
\]
Indeed the volume integrand per unit \(dz\) is \(O(h^3\varepsilon^{-4} A(y)^2)\), and the surface one is \(O(h A(y)^2)\). Absorb the second term using \(A(x)\ge c_T e^{4(x+T)}\) and \(-T-x\ge 1\). The energy estimate retains its original constants because only the right side is evaluated anew.

On the three-dimensional slab of axial and angular half-width \(4h_0\), \(\omega\) is bounded below. The squared \(L^2\) norm of the gradient in coordinates scaled by \(h_0\) costs \(h_0^{-1}\). Axisymmetry supplies exactly the compensating factor \(O(h_0)\) from the angular width. Wall Poincaré and the uniform right inverse of divergence on the rescaled slab in the proof of (5.20) give
\[
 \|\widetilde w\|_{H^1}
 +\|h_0(\widetilde\pi_{\rm raw}-\bar\pi)\|_{L^2}
 \le C\varepsilon^2 A(x).
\]
The scaled data \(h_0^2 F,h_0 G\) have \(C^{0,\gamma},C^{1,\gamma}\) norms at most \(C\varepsilon^2 A(x)\). The domains and boundary conditions are unchanged. The local Schauder estimate of Lemma 5.4a(2) on the half-sized slab thus gives the same bound in \(C^{2,\gamma}, C^{1,\gamma}\). Reversing the scaling costs \(h_0^{-2}\) for the axial derivative of stress. The pressure constant drops out. This gives \(C\varepsilon^{-2}A(x)\) for the derivative of the unscaled stress correction before multiplication by \({\rm Ca}=\varepsilon^3/3\), including the composite trace estimated above. A bounded covering gives the advertised local norm. This proves the claim.

## 3. Signs on the tail

Decompose \(Z=u(1,\lambda,\lambda^2)+W\) along the unstable eigendirection of \(Y'''=\lambda^3Y\) and its stable complement. All projection norms are uniformly bounded. The stable semigroup is bounded by \(C e^{-\lambda t/2}\) for \(t\ge0\). Integration from \(-\infty\) gives \(|W(y)|\le C\delta A(y)\) since \(A\) is nondecreasing. Also \(|u'-\lambda u|\le C\delta A\). For \(y\le x\), integrate backwards to get \(|u(y)|\le |u(x)|+C\delta A(x)\). For \(x\le y\le -T\), integrate forwards and multiply by \(e^{-4(y-x)}\). The convolution now uses \(e^{-(4-\lambda)(y-t)}\), giving the same bound for the weighted value. Consequently
\[
 \sup_{y\le -T}e^{-4(y-x)_+}|Z(y)|\le C|u(x)|+C\delta A(x).
\]
Equation (1) and the local estimate on \(Z\) give \(\|Y'''\|_y\le C|Z(y)|+C(\varepsilon+\delta)A(y)\). Taking the same supremum yields \(A(x)\le C|u(x)|+C(\varepsilon+\delta)A(x)\). Choose \(T\) large and then \(\varepsilon\) small so that \(A\le C|u|\) and \(|W|\le C\delta |u|\) with sufficiently small relative error. Thus \(u\) has no zero. At \(-T\) it is positive since the left eigenvector has positive entries and \(Z(-T)\) converges to a positive triple. Hence all three components of \(Z\) are positive throughout the tail.

## 4. The rest of the surface

On \([-T,x_*]\), the reference \(H_1'(\lambda x)\ge c_T(1+x_+)\), so the \(W_1\) estimate implies \(H'>0\). By §7, the sphere center is shifted by \(O(\varepsilon)=o(\tau_*)\) and its radius tends to one. On \([\tau_*,2d_0]\), with \(d_0\) the fixed cutoff called \(\delta\) in #6921, its graph has slope bounded below by \(c\xi\). Equation (4.22) gives an error relative to \(\xi\) bounded by \(C(\varepsilon^3\tau_*^{-3}+\varepsilon^{7/3}\tau_*^{-1}|\log\tau_*|)=o(1)\). Farther along the cap, (4.21) gives \(C^2\) convergence to the sphere in the fixed coordinates. Away from the pole both derivative signs are strict on the reference compact arc. At the pole write \(r=\rho(\theta)\sin\theta,\ z=z_2+\rho(\theta)\cos\theta\), with \(\rho\to1\) in \(C^2\), \(\rho'(0)=0\). Thus \(dr/d\theta>0\), \(dz/d\theta<0\) for \(0<\theta\le1/4\). This proves monotonicity of the constructed solution and preserves its limit \(\alpha\to\kappa\).

## Scope

The checks above cover the local force and stress scaling, the use of (5.16) before (5.15), the rescaled estimates leading to (5.20), and the conversion of the matched graph bounds to monotonicity. I rely on the existence and regularity theorem and its supporting construction in #6921. I have not re-proved its entire nonlinear construction, the numerical enclosure of \(\kappa\), or the underlying general Schauder theorem.
