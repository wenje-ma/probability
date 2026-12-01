# week5

## 3

设 $f\ge0$,

$$
E_{n,m}=\left\{x:m/2^{n}\le{}f\left(x\right)<\left(m+1\right)/2^{n}\right\}.
$$

证明当 $n\uparrow\infty$ 时

$$
\sum_{m=1}^{\infty}\frac{m}{2^{n}}\mu\left(E_{n,m}\right)\uparrow\int{}f\,\mathrm{d}\mu.
$$

## 1

设概率测度 $\mu$ 满足

$$
\mu\left(A\right)=\int_{A}f\left(x\right)\,\mathrm{d}x
$$

对一切 $A\in\mathcal{R}$. 仿照**定理 1.6.9 (换元公式)** 的分步证法, 证明对满足 $g\ge0$ 或

$$
\int\left|g\left(x\right)\right|\,\mu\left(\mathrm{d}x\right)<\infty
$$

的 $g$, 有

$$
\int{}g\left(x\right)\,\mu\left(\mathrm{d}x\right)=\int{}g\left(x\right)f\left(x\right)\,\mathrm{d}x.
$$
