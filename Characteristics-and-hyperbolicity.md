# Why
Characteristic variables associated with a system of PDEs allow us to
1. Informs us about how information "moves" around boundaries, this aiding us in implementing boundary conditions.
2. Allow us to classify the system's hyperbolicity. This is important because strongly hyperboli systems are well posed.

# State vector and characteristic matrices
We will assume a system of $N$ variables labeled by $\psi_1 \ldots \psi_N$, each variable being a function of $M$ parameters $x_1 \ldots x_M$, such that $\psi_i = \psi_i(x_1, \ldots, x_M)$ written in first order form:

$$
\partial_t
\begin{pmatrix}
\psi_1 \\\
\vdots \\\
\psi_N
\end{pmatrix}
= A^{(x_1)}\partial_{x_1}
\begin{pmatrix}
\psi_1 \\\
\vdots \\\
\psi_N
\end{pmatrix} + \ldots + A^{(x_M)}\partial_{x_M}
\begin{pmatrix}
\psi_1 \\\
\vdots \\\
\psi_N
\end{pmatrix} + f(\psi_1,\ldots,\psi_N) \quad (1)
$$

where each $A^{(x_i)}$ is a matrix, called a _characteristic matrix_ associated with the variable $x_i$.

By introducing the notion of a _state vector_ $\mathbf{\Psi} = \mathbf{\Psi}(x_1,\ldots,x_M)$ as

$$
\mathbf{\Psi} \equiv
\begin{pmatrix}
\psi_1 \\\
\vdots \\\
\psi_N
\end{pmatrix} \quad (2)
$$

and denoting the set of all characteristic matrices by $\mathbf{A^{(k)}}$ we can rewrite Eq. (1) more compactly as

$$
\partial_t \mathbf{\Psi} = \mathbf{A^{(k)}}\partial_k\mathbf{\Psi} + f(\mathbf{\Psi}) \quad (3)
$$

where Einstein's summation convention holds over the index $k$ that runs from $x_1$ to $x_M$.