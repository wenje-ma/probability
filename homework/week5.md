# week5

## 3

设 $f\ge0$,

$$
E_{n,m}=\{x:m/2^{n}\le{}f(x)<(m+1)/2^{n}\}.
$$

证明当 $n\uparrow\infty$ 时

$$
\sum_{m=1}^{\infty}\frac{m}{2^{n}}\mu(E_{n,m})\uparrow\int{}f\,d\mu.
$$

## 1

设概率测度 $\mu$ 满足

$$
\mu(A)=\int_{A}f(x)\,dx
$$

对一切 $A\in\mathcal{R}$. 仿照**定理 1.6.9 (换元公式)** 的分步证法, 证明对满足 $g\ge0$ 或

$$
\int\lvert{}g(x)\rvert\,\mu(dx)<\infty
$$

的 $g$, 有

$$
\int{}g(x)\,\mu(dx)=\int{}g(x)f(x)\,dx.
$$
