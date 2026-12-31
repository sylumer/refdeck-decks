---
theme: default
version: 1.0
tags: [mathematics, linear-algebra, vectors, matrices, reference]
plugins: [com.thoughtasylum.math]
---

# Linear Algebra Quick Reference

## Vectors

A vector is an ordered list of numbers, treated as a point or a direction+magnitude:

{math}\vec{v} = \begin{bmatrix} v_1 \\ v_2 \\ v_3 \end{bmatrix}{/math}

| Operation                | Formula                                                                                            |
| :----------------------- | :------------------------------------------------------------------------------------------------- |
| Addition                 | {math}\vec{u} + \vec{v} = \begin{bmatrix} u_1+v_1 \\ u_2+v_2 \end{bmatrix}{/math} (component-wise) |
| Scalar multiply          | {math}k\vec{v} = \begin{bmatrix} kv_1 \\ kv_2 \end{bmatrix}{/math}                                 |
| Magnitude (length)       | {math}\lVert \vec{v} \rVert = \sqrt{v_1^2 + v_2^2 + \cdots}{/math}                                 |
| Dot product              | {math}\vec{u} \cdot \vec{v} = u_1v_1 + u_2v_2 + \cdots{/math} — a scalar                           |
| Dot product (angle form) | {math}\vec{u} \cdot \vec{v} = \lVert\vec{u}\rVert \lVert\vec{v}\rVert \cos\theta{/math}            |

`Dot product = 0` means the vectors are perpendicular (orthogonal) — the most common practical use of the dot product.

## Matrix addition and scalar multiplication

Component-wise, same shape required for addition:

{math}\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} + \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix} = \begin{bmatrix} 6 & 8 \\ 10 & 12 \end{bmatrix}{/math}

## Matrix multiplication

`(AB)ᵢⱼ` = row `i` of `A` dotted with column `j` of `B`. The inner dimensions must match: an `(m × n)` matrix times an `(n × p)` matrix gives an `(m × p)` result. **Not commutative** in general — `AB ≠ BA`.

{math}\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix} = \begin{bmatrix} 1\cdot5+2\cdot7 & 1\cdot6+2\cdot8 \\ 3\cdot5+4\cdot7 & 3\cdot6+4\cdot8 \end{bmatrix} = \begin{bmatrix} 19 & 22 \\ 43 & 50 \end{bmatrix}{/math}

## Identity matrix

The multiplicative "1" for matrices — 1s on the diagonal, 0s elsewhere. Any matrix times the identity (of matching size) is unchanged:

{math}I_3 = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad AI = IA = A{/math}

## Determinant

Only defined for square matrices. A scalar that tells you, among other things, whether the matrix is invertible (`det = 0` means it isn't) and by how much the matrix scales area/volume.

**2×2:**

{math}\det\begin{bmatrix} a & b \\ c & d \end{bmatrix} = ad - bc{/math}

Example: {math}\det\begin{bmatrix} 3 & 1 \\ 2 & 4 \end{bmatrix} = (3)(4) - (1)(2) = 10{/math}

**3×3** (expansion along the top row):

{math}\det\begin{bmatrix} a & b & c \\ d & e & f \\ g & h & i \end{bmatrix} = a(ei-fh) - b(di-fg) + c(dh-eg){/math}

## Inverse matrix

`A⁻¹` satisfies {math inline="true"}AA^{-1} = A^{-1}A = I{/math}. Exists only when `det(A) ≠ 0` (a "singular" matrix with `det = 0` has no inverse).

**2×2 shortcut** — swap the diagonal, negate the off-diagonal, divide by the determinant:

{math}\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1} = \frac{1}{ad-bc}\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}{/math}

Example, inverting {math inline="true"}\begin{bmatrix} 3 & 1 \\ 2 & 4 \end{bmatrix}{/math} (determinant 10 from above):

{math}\frac{1}{10}\begin{bmatrix} 4 & -1 \\ -2 & 3 \end{bmatrix} = \begin{bmatrix} 0.4 & -0.1 \\ -0.2 & 0.3 \end{bmatrix}{/math}

## Transpose

Flip rows and columns — `(Aᵀ)ᵢⱼ = Aⱼᵢ`:

{math}\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}^T = \begin{bmatrix} 1 & 4 \\ 2 & 5 \\ 3 & 6 \end{bmatrix}{/math}

## Quick reference table

| Term                  | One-line meaning                          |
| :-------------------- | :---------------------------------------- |
| Scalar                | A single number                           |
| Vector                | An ordered list of numbers (1D array)     |
| Matrix                | A rectangular grid of numbers (2D array)  |
| Square matrix         | Same number of rows and columns           |
| Identity matrix (`I`) | Diagonal of 1s; the matrix "do nothing"   |
| Determinant           | A scalar describing scaling/invertibility |
| Singular matrix       | `det = 0`; has no inverse                 |
| Transpose (`Aᵀ`)      | Rows and columns swapped                  |
| Inverse (`A⁻¹`)       | The matrix that "undoes" `A`              |
