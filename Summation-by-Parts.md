# Introduction 

Many Partial Differential Equations (PDEs) of importance to physics are conservative, that is that they have some quantities that remain conserved over time, usually denoted the 'energy' and/or the 'momentum'. This can only be proven with an application of integration by parts on the equations in the continuum. For example, for two functions $u$ and $v$ on a 1D continuous domain spanning $[a,b]$, the following property holds 

$$
       \int_a^b u(x) v'(x) dx + \int_a^b u'(x) v(x) dx  = u(x) v(x)\big|_a^b 
$$

In order to numerically solve conservative PDEs however, we require some method of discretization in the domain of our problem, and appropriate approximations, so that only a finite number of operations are required to solve the problem. One common way to do this is to represent the functions on our domain with a finite number of grid points, and approximate the derivatives on this domain with finite-differencing approximations. How the finite differencing is done however is not unique, and many choices might be considered. Certain finite-differencing operators can be constructed to obey the discrete analog of integration by parts, summation by parts (SBP). Given such an operator $D$, and two functions $u$ and $v$ on the discrete domain $[a,b]$ represented with $n$ grid points and with spacing $h$, the property of summation by parts looks very similar to the continuous analog:

$$
       \langle u, D v \rangle + \langle D u, v \rangle = u v\big|_a^b 
$$

where the $\langle\cdot,\cdot\rangle$ operator is the discrete integration approximation (or dot product) with norm $\sigma_{ij}$

$$
    \langle u, v \rangle = h\sum_{i,j=1}^n \sigma_{ij} u_i v_j
$$

Using operators with this property assures that in the limit of infinite time resolution, conservation laws are obeyed even on the discrete domain. This an be proven to be closely related to well-posedness and numerical stability of conservative problems.


- [https://arxiv.org/abs/gr-qc/0512001](https://arxiv.org/abs/gr-qc/0512001) SBP for multiblock systems
- [https://arxiv.org/abs/gr-qc/0507004](https://arxiv.org/abs/gr-qc/0507004) SBP for multiblock systems (simple proof of stability via discrete energy method )

# Introduction



- [SBP and TEM on Hyperboloidal Slices (2101.05038)](https://arxiv.org/abs/2101.05038) Evolution of the wave equation on hyperboloidal slices in spherical symmetry considering SBP and Truncation Error Matching operators. It may also be relevant for the treatment of the origin. 