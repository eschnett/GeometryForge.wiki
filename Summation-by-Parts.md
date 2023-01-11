# Introduction 

In a 3-dimensional domain $V$ with coordinates $x$ and the 2-dimensional boundary of that domain $\partial V$ with coordinates $\xi$, the covariant Gauss's theorem states that for a vector field $F^i$

$$
     \int_V \nabla_i F^i \sqrt{\gamma}\, d^3x = \oint_{\partial V} n_iF^i\sqrt{s}\, d^2\xi\,.
$$

where the determinants of the metric on $V$ and $\partial V$ are $\gamma$ and $s$ respectively and $n_i$ is the unit normal to the boundary $\partial V$. If the vector field is represented by a scalar part and a vector part like $F^i=u v^i$, in spherical symmetry, this property can be written as

$$
     \int^b_a u\nabla_r v^r \sqrt{\gamma}\, dr+\int^b_a (\partial_r u)v^r \sqrt{\gamma}\, dr = uv^r\sqrt{\gamma}\Big|_a^b
$$

which can be thought of as the covariant version of integration by parts in 1-dimension.


Many Partial Differential Equations (PDEs) of importance to physics are conservative, that is that they have some quantities that remain conserved over time, usually denoted the 'energy' and/or the 'momentum'. This can only be proven with an application of integration by parts on the equations in the continuum. For example, for two functions $u$ and $v$ on a 1D continuous domain spanning $[a,b]$, the following property holds 

$$
       \int_a^b u(x) v'(x) dx + \int_a^b u'(x) v(x) dx  = u(x) v(x)\big|_a^b 
$$

In order to numerically solve conservative PDEs however, we require some method of discretization in the domain of our problem, and appropriate approximations, so that only a finite number of operations are required to solve the problem. One common way to do this is to represent the functions on our domain with a finite number of grid points, and approximate the derivatives on this domain with finite-differencing approximations. How the finite differencing is done however is not unique, and many choices might be considered. Certain finite-differencing operators can be constructed to obey the discrete analog of integration by parts, summation by parts (SBP). Given such an operator $D$, and two functions $u$ and $v$ on the discrete domain $[a,b]$ represented with $n$ grid points and with spacing $h$, the property of summation by parts looks very similar to the continuous analog:

$$
       \langle u, D v \rangle + \langle D u, v \rangle = u v\big|_a^b 
$$

where the $\langle\cdot,\cdot\rangle$ operator is the discrete integration approximation (or dot product) with norm $\Sigma$ with elements $\sigma_{ij}$

$$
    \langle u, v \rangle = \sum_{i,j=1}^n \sigma_{ij} u_i v_j
$$

Moreover the operator $D$ must satisfy the SBP property

$$
\Sigma D + (\Sigma D)^T = B
$$

where T denotes transpose and $B$ is the Boundary operator $B=\mathrm{diag}(-1,0,\dots,0,1)$. This SBP property assumes the norm is "Cartesian" however. To generalize this, we rewrite the above as

$$
     W \nabla + D^\mathrm{T}W = B\Gamma
$$

The matrix $\Gamma$ has the values of $\sqrt{\gamma}$ injected along the diagonal. The operator $\nabla\equiv\Gamma^{-1}D\Gamma$ approximates the 3-divergence. The matrix $W\equiv\Sigma\Gamma$ is the new norm.

# Second Order Operators

The norm operator is associated with integration. Namely, one can integrate grid functions by

$$
f^i W_{ij} f^i
$$ 

- What do these operators look like?

For the cartesian case, lets assume a grid [0,4] with a grid spacing of $h=1$

$$
x_i = [0,1,2,3,4]
$$

Then the operators mentioned above will be

$$
W = h \textrm{diag}[\frac{1}{2},1,1,1,\frac{1}{2}]
$$

$$
B = \frac{1}{h} \textrm{diag}[-1,0,0,0,1]
$$

$$
D = \frac{1}{h} \begin{bmatrix}
-1 & 1 & 0 &0 & 0\\ 
\frac{1}{2} & 0 & \frac{1}{2} & 0 & 0\\
0 & \frac{1}{2} & 0 & \frac{1}{2} & 0\\
0 & 0 & \frac{1}{2} & 0 & \frac{1}{2}\\
0 & 0 & 0 & -1 & 1
\end{bmatrix}
$$



Using operators with this property assures that in the limit of infinite time resolution, conservation laws are obeyed even on the discrete domain. This an be proven to be closely related to well-posedness and numerical stability of conservative problems and is thus very desirable. (Since the SBP is a translation from the continuum to the discrete, using these operators allows us to use well posedness proofs from the continuum directly into our discrete problem.)

In order to assert SBP is obeyed, at least one order of accuracy near the boundaries of the domain has to be sacrificed. For example, if in the interior of the domain we use second-order accurate centered finite differencing, then the SBP operator near the boundary can be at most first-order accurate. This can be shown with the energy method and see that if we keep the same order of accuracy at the boundaries, it results in injecting energy into the domain.


# Coefficients of Operators and Norms

For many different cases, explicit SBP operators are given in the following:

- [https://arxiv.org/abs/gr-qc/0512001](https://arxiv.org/abs/gr-qc/0512001) SBP for multiblock systems

In order to find the explicit numerical values of the coefficients for these operators along with the norms, follow the link and under Download, click 'Other formats', and download the 'Source' format. Use a text editor to view the file, and you can read off the coefficients as directed in the appendix of the paper.


- [https://arxiv.org/abs/gr-qc/0507004](https://arxiv.org/abs/gr-qc/0507004) SBP for multiblock systems (simple proof of stability via discrete energy method )


- [SBP and TEM on Hyperboloidal Slices (2101.05038)](https://arxiv.org/abs/2101.05038) Evolution of the wave equation on hyperboloidal slices in spherical symmetry considering SBP and Truncation Error Matching operators. It may also be relevant for the treatment of the origin. 

- [https://www.sciencedirect.com/science/article/pii/S0021999184710059](https://www.sciencedirect.com/science/article/pii/S0021999184710059) Bo Strand's paper on SBP operators.

- [https://arxiv.org/abs/gr-qc/0406116](https://arxiv.org/abs/gr-qc/0406116) The discrete energy method in numerical relativity: Towards long-term stability