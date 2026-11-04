# PRS、DRS、PPA、ADMM 与 Generalized ADMM 手写笔记

> 按原照片顺序整理，尽量保留原笔记中的框、等价箭头、`\therefore`、`\because`、大括号算法组、删除内容与边注。  
> 本文件以“忠实转写”为主，不在正文中主动纠正原笔记中的数学内容。

---

<!-- 图片 1 / 第 1 页 -->

## (4) $\min_{x\in\mathbb R^n} f(x)+g(x)$

$$
\boxed{
\min_{x\in\mathbb R^n} f(x)+g(x)
}
$$

假设 $f(x)$ smooth。

> 注：$\nabla f(x)$ 只在中间出现，不影响方向结果。

**求次梯度：**

$$
0\in \nabla f(x)+\partial g(x)
$$

$$
\iff
(I+c\partial g)^{-1}(I-c\nabla f)(x)=x
$$

> 问题③推导：Forward-Backward Splitting

$$
\begin{aligned}
&(I+c\partial g)^{-1}(I-c\nabla f)(x)+c\nabla f(x)\\
=&x+c\nabla f(x)\\
=&(I+c\nabla f)x
\end{aligned}
$$

$$
\iff
(I+c\partial f)^{-1}
\left[
(I+c\partial g)^{-1}(I-c\nabla f)+c\nabla f
\right](x)=x
$$

**构造不动点迭代式：**

$$
\iff
\operatorname{prox}_{cf}
\left[
\operatorname{prox}_{cg}(I-c\nabla f)+c\nabla f
\right](x)=x
$$

令

$$
w=
\left[
\operatorname{prox}_{cg}(I-c\nabla f)+c\nabla f
\right](x)
$$

则

$$
x=\operatorname{prox}_{cf}w
=
\arg\min_y
\left\{
cf(y)+\frac12\|y-w\|_2^2
\right\}
$$

$$
\Downarrow
$$

$$
0=c\nabla f(x)+x-w
$$

> 假设 $f(x)$ smooth，为等号。

$$
\therefore\quad
c\nabla f(x)=w-x
=\frac12(2w-2x)
=\frac12\left(w-\operatorname{Relf}_{cf}w\right)
$$

其中

$$
\operatorname{Relf}_{cf}w
=
2\operatorname{prox}_{cf}w-w
=
2x-w
$$

$$
\therefore\quad
(I-c\nabla f)(x)
=
x-(w-x)
=
2x-w
=
\operatorname{Relf}_{cf}w
$$

代入 $w$ 定义：

$$
\begin{aligned}
w
&=
\operatorname{prox}_{cg}\operatorname{Relf}_{cf}w
+\frac12w-\frac12\operatorname{Relf}_{cf}w
\end{aligned}
$$

$$
\iff
\frac12w
=
\frac12
(2\operatorname{prox}_{cg}-I)\operatorname{Relf}_{cf}w
$$

$$
\iff
w
=
\operatorname{Relf}_{cg}\operatorname{Relf}_{cf}w
$$

$$
\therefore
\boxed{
\begin{aligned}
x&=\operatorname{prox}_{cf}w\\
w&=\operatorname{Relf}_{cg}\operatorname{Relf}_{cf}w
\end{aligned}
}
$$

**Peaceman-Rachford Splitting Algorithm**

PRS 或 PR 算法

> 一般不收敛。

---

**具体计算：**

令

$$
F_{cfg}
=
\operatorname{Relf}_{cg}\operatorname{Relf}_{cf}
$$

则

$$
w=F_{cfg}w
$$

令

$$
S=F_{cfg}^{-1}-I
$$

$$
\therefore
w=(I+S)^{-1}w
$$

> 凑成 $(I+S)^{-1}$，用 PPA。

**设计成：**

$$
\boxed{
\begin{aligned}
w&=\frac12w+\frac12F_{cfg}w\\
x&=\operatorname{prox}_{cf}w
\end{aligned}
}
$$

**Douglas-Rachford**

DR 或 DRS 算法

> 一般收敛。

令

$$
G_{cfg}
=
\frac12(I+F_{cfg})
$$

$$
\boxed{
\begin{aligned}
G_{cfg}&=\frac12(I+F_{cfg})\\
w&=G_{cfg}w\\
x&=\operatorname{prox}_{cf}w
\end{aligned}
}
$$

---

<!-- 图片 2 / 第 2 页 -->

页首：

$$
w^{k+1}
=
\operatorname{Relf}_{cg}
\operatorname{Relf}_{cf}
(w^k)
$$

**设计成：**

$$
w
=
\frac12w
+
\frac12
\operatorname{Relf}_{cg}
\operatorname{Relf}_{cf}(w)
$$

**具体计算：**

$$
\begin{aligned}
w
&=
\frac12
\left(
w+
2\operatorname{prox}_{cg}
\operatorname{Relf}_{cf}(w)
-
\operatorname{Relf}_{cf}(w)
\right)
\\
&=
\frac12
\left(
w+
2\operatorname{prox}_{cg}
\operatorname{Relf}_{cf}(w)
-
2\operatorname{prox}_{cf}w
+w
\right)
\\
&=
\left(
\operatorname{prox}_{cg}
\operatorname{Relf}_{cf}
-
\operatorname{prox}_{cf}
+
I
\right)(w)
\\
&=
\left[
\operatorname{prox}_{cg}
(2\operatorname{prox}_{cf}-I)
-
\operatorname{prox}_{cf}
+
I
\right](w)
\end{aligned}
$$

令

$$
G_{cfg}
=
\operatorname{prox}_{cg}
(2\operatorname{prox}_{cf}-I)
-
\operatorname{prox}_{cf}
+
I
$$

> 这里 $G_{cfg}$ 与算法 $G_{cfg}$ 完全等价，可理解成具体计算式。

$$
\therefore\quad
w=G_{cfg}(w)
$$

令

$$
T=G_{cfg}^{-1}-I
$$

$$
\therefore\quad
w=(I+T)^{-1}(w)
$$

> 再用 PPA。

---

## (5) $\min f(x)+g(Ax)$

$$
\min_{x\in\mathbb R^n} f(x)+g(Ax),
\qquad
A\in\mathbb R^{n\times m}
$$

> 右侧批注：该方法无法求解。  
> $\operatorname{prox}_{cG}$ 子问题会带有矩阵 $A^\top A$，一般无闭式解，增加内层迭代，代价高。

改写：

$$
\boxed{
\begin{aligned}
\min_{x,z}\quad
&f(x)+g(z)\\
\text{s.t.}\quad
&Ax=z
\end{aligned}
}
$$

$$
\iff
\min_{x,z}
\left\{
cf(x)+cg(z)+\delta_{\{Ax=z\}}(x,z)
\right\}
$$

其中

$$
\delta_{\{Ax=z\}}(x,z)
=
\begin{cases}
0, & Ax=z,\\
+\infty, & Ax\neq z.
\end{cases}
$$

> 为使达到 $\min$，$\delta_{\{Ax=z\}}(x,z)$ 必须满足 $Ax=z$。

令

$$
u=
\begin{pmatrix}
x\\
z
\end{pmatrix}
\in\mathbb R^{n+m}
$$

$$
F(u)=f(x),
\qquad
G(u)=g(z)+\delta_{\{Ax=z\}}(x,z)
$$

$$
\iff
\min_u
\left\{
cF(u)+cG(u)
\right\}
$$

对 $F$：

$$
\begin{aligned}
&\arg\min_u
\left\{
cF(u)+\frac12\|u-\bar u\|_2^2
\right\}\\
=&
\arg\min_{(x,z)}
\left\{
cf(x)
+\frac12
\left\|
\begin{pmatrix}
x-\bar x\\
z-\bar z
\end{pmatrix}
\right\|_2^2
\right\}\\
=&
\arg\min_{(x,z)}
\left\{
cf(x)
+\frac12\|x-\bar x\|_2^2
+\frac12\|z-\bar z\|_2^2
\right\}
\end{aligned}
$$

> $F(u)$ 中没有 $z$，只有 $x$。

$$
=
\arg\min_x
\left\{
cf(x)+\frac12\|x-\bar x\|_2^2
\right\}
$$

$$
\therefore
\operatorname{prox}_{cF}(u)
=
\operatorname{prox}_{cf}(\bar x)
$$

---

<!-- 图片 3 / 第 3 页 -->

继续计算 $\operatorname{prox}_{cG}$：

$$
\begin{aligned}
&\arg\min_u
\left\{
cG(u)+\frac12\|u-\bar u\|_2^2
\right\}\\
=&
\arg\min_{(x,z)}
\left\{
cg(z)
+
\delta_{\{Ax=z\}}(x,z)
+
\frac12
\left\|
\begin{pmatrix}
x-\bar x\\
z-\bar z
\end{pmatrix}
\right\|_2^2
\right\}
\end{aligned}
$$

代入 $z=Ax$：

$$
=
\arg\min_x
\left\{
cg(Ax)
+
\frac12
\left\|
\begin{pmatrix}
x-\bar x\\
Ax-\bar z
\end{pmatrix}
\right\|_2^2
\right\}
$$

$$
=
\arg\min_x
\left\{
cg(Ax)
+
\frac12\|x-\bar x\|_2^2
+
\frac12\|Ax-\bar z\|_2^2
\right\}
$$

原稿继续写：

$$
=
\arg\min_x
\left\{
cg(Ax)
+
\frac12\|x-x^k\|_2^2
+
\frac12\|Ax-Ax^k\|_2^2
\right\}
$$

其中旁注：

$$
x^k\to\bar x,
\qquad
Ax^k\to\bar z
$$

因此

$$
=
\arg\min_x
\left\{
cg(Ax)
+
\frac12
\|x-x^k\|_{I+A^\top A}^2
\right\}
$$

右侧计算：

$$
\|Ax\|_2^2
=
\langle Ax,Ax\rangle
=
\langle x,A^\top Ax\rangle
=
\|x\|_{A^\top A}^2
$$

$$
\begin{aligned}
&\|x-x^k\|_2^2+\|Ax-Ax^k\|_2^2\\
=&
\|x\|_{I+A^\top A}^2
-2\langle x,x^k\rangle
-2\langle x,A^\top Ax^k\rangle
+\text{无关项}\\
=&
\|x-x^k\|_{I+A^\top A}^2
\end{aligned}
$$

> 因为 $g(Ax)$ 有 $Ax$，不能求解。

---

## (6) $\min f(x)+g(z)\ \text{s.t.}\ Ax+Bz=b$

$$
\boxed{
\begin{aligned}
\min_{x,z}\quad
&f(x)+g(z)\\
\text{s.t.}\quad
&Ax+Bz=b
\end{aligned}
}
$$

**DR 算法：**

$$
w
=
\frac12w+\frac12F_{cfg}w
$$

作凸组合：

$$
w^{k+1}
=
(1-\alpha)w^k
+
\alpha F_{cfg}w^k
$$

由于

$$
G_{cfg}
=
\frac12I+\frac12F_{cfg}
$$

$$
\therefore
F_{cfg}=2G_{cfg}-I
$$

$$
\begin{aligned}
w^{k+1}
&=
(1-\alpha)w^k
+
\alpha
(2G_{cfg}w^k-w^k)
\\
&=
(1-2\alpha)w^k
+
2\alpha G_{cfg}w^k
\end{aligned}
$$

令

$$
2\alpha=\rho
$$

则

$$
\boxed{
w^{k+1}
=
(1-\rho)w^k
+
\rho G_{cfg}w^k
}
$$

> 1992 Eckstein-Bertsekas

---

### (6) 对偶问题

$$
\max_y\min_{x,z}L(x,z;y)
$$

$$
\begin{aligned}
&\max_y
\min_{x,z}
\left\{
f(x)+g(z)
+
\langle y,Ax+Bz-b\rangle
\right\}
\\
=&
\max_y
-
\left\{
-\min_x
\left[
f(x)+y^\top Ax
\right]
-
\min_z
\left[
g(z)+y^\top Bz-y^\top b
\right]
\right\}
\end{aligned}
$$

令

$$
d_1(y)
=
-\min_x
\left\{
f(x)+y^\top Ax
\right\}
$$

$$
d_2(y)
=
-\min_z
\left\{
g(z)+y^\top Bz-y^\top b
\right\}
$$

$$
\therefore
\boxed{
\min_y
\left\{
d_1(y)+d_2(y)
\right\}
}
$$

**用上述迭代：**

$$
\boxed{
\begin{aligned}
w^{k+1}
&=
(1-\alpha)w^k
+
\alpha F_{cd_1d_2}w^k
\\
&=
(1-\alpha)w^k
+
\alpha
(2\operatorname{prox}_{cd_2}-I)
(2\operatorname{prox}_{cd_1}-I)w^k
\\
y^{k+1}
&=
\operatorname{prox}_{cd_1}w^{k+1}
\end{aligned}
}
$$

其中

$$
F_{cd_1d_2}
=
\operatorname{Relf}_{cd_2}
\operatorname{Relf}_{cd_1}
$$

$$
\operatorname{Relf}
=
2\operatorname{prox}-I
$$

> reflected proximal operator  
> 反射近端算子

---

<!-- 图片 4 / 第 4 页 -->

## 设计成分步求解

$$
\boxed{
\left\{
\begin{aligned}
\text{①}\quad
w^{k+\frac12}
&=
\operatorname{Relf}_{cd_1}w^k
\\
\text{②}\quad
\widetilde w^{k+1}
&=
\operatorname{Relf}_{cd_2}w^{k+\frac12}
\\
\text{③}\quad
w^{k+1}
&=
(1-\alpha)w^k
+
\alpha\widetilde w^{k+1}
\\
\text{④}\quad
y^{k+1}
&=
\operatorname{prox}_{cd_1}w^{k+1}
\end{aligned}
\right.
}
$$

右侧标注：

$$
w^k\longrightarrow w^{k+1}
$$

> 思路：迭代式消掉 $w$。

---

### ① 求 $w^{k+\frac12}$

$$
\begin{aligned}
w^{k+\frac12}
&=
2\operatorname{prox}_{cd_1}w^k-w^k\\
&=
2y^k-w^k
\end{aligned}
$$

其中

$$
y^k
=
\operatorname{prox}_{cd_1}w^k
$$

$$
\therefore
0
\in
\partial(cd_1)(y^k)
+
y^k-w^k
$$

$$
\therefore
w^k-y^k
\in
\partial(cd_1)(y^k)
$$

又

$$
d_1(y)
=
-\min_x
\left\{
f(x)+y^\top Ax
\right\}
$$

令

$$
x^k
=
\arg\min_x
\left\{
f(x)+(y^k)^\top Ax
\right\}
$$

代入 $x^k$：

$$
d_1(y)
=
-f(x^k)-y^\top Ax^k
$$

求次梯度：

$$
-Ax^k
\in
\partial d_1(y^k)
$$

$$
\iff
-cAx^k
\in
\partial(cd_1)(y^k)
$$

$$
\therefore
y^k-w^k
=
cAx^k
$$

$$
\therefore
\begin{aligned}
w^{k+\frac12}
&=
2y^k-w^k\\
&=
y^k+(y^k-w^k)\\
&=
y^k+cAx^k
\end{aligned}
$$

$$
\boxed{
w^{k+\frac12}
=
y^k+cAx^k
}
$$

---

### ② 求 $\widetilde w^{k+1}$

由

$$
x^k
=
\arg\min_x
\left\{
f(x)+(y^k)^\top Ax
\right\}
$$

$$
\iff
0
\in
\partial f(x^k)
+
A^\top y^k
$$

又由 ① 中

$$
y^k
=
w^k+cAx^k
$$

$$
\therefore
0
\in
\partial f(x^k)
+
A^\top
(w^k+cAx^k)
$$

$$
\iff
x^k
=
\arg\min_x
\left\{
f(x)
+
\langle w^k,Ax\rangle
+
\frac c2\|Ax\|_2^2
\right\}
$$

> 不能代入 $\arg\min$ 式子中，$x^k$ 与 $x$ 无法等价。  
> 与①思路完全一致。

令

$$
y^{k+\frac12}
=
\operatorname{prox}_{cd_2}
w^{k+\frac12}
$$

$$
\therefore
0
\in
\partial(cd_2)
\left(
y^{k+\frac12}
\right)
+
y^{k+\frac12}
-
w^{k+\frac12}
$$

$$
\therefore
w^{k+\frac12}
-
y^{k+\frac12}
\in
\partial(cd_2)
\left(
y^{k+\frac12}
\right)
$$

又

$$
d_2(y)
=
-\min_z
\left\{
g(z)+y^\top Bz-y^\top b
\right\}
$$

令

$$
z^{k+1}
=
\arg\min_z
\left\{
g(z)
+
\left(y^{k+\frac12}\right)^\top
(Bz-b)
\right\}
$$

代入 $z^{k+1}$：

$$
d_2(y)
=
-g(z^{k+1})
-
y^\top(Bz^{k+1}-b)
$$

$$
\therefore
c(b-Bz^{k+1})
\in
\partial(cd_2)
\left(
y^{k+\frac12}
\right)
$$

$$
\therefore
y^{k+\frac12}
-
w^{k+\frac12}
=
c(Bz^{k+1}-b)
$$

$$
\begin{aligned}
\widetilde w^{k+1}
&=
(2\operatorname{prox}_{cd_2}-I)
w^{k+\frac12}
\\
&=
2y^{k+\frac12}
-
w^{k+\frac12}
\\
&=
y^{k+\frac12}
+
c(Bz^{k+1}-b)
\end{aligned}
$$

---

<!-- 图片 5 / 第 5 页 -->

### ③ 求 $z^{k+1}$

$$
z^{k+1}
=
\arg\min_z
\left\{
g(z)
+
\left\langle
y^{k+\frac12},
Bz-b
\right\rangle
\right\}
$$

对 $z$ 求次梯度：

$$
0
\in
\partial g(z)
+
B^\top y^{k+\frac12}
$$

由 ② 中

$$
y^{k+\frac12}
=
w^{k+\frac12}
+
c(Bz^{k+1}-b)
$$

原稿写为：

$$
0
\in
\partial g(z)
+
\langle B,w^{k+\frac12}\rangle
+
c\langle B,Bz^{k+1}-b\rangle
$$

$$
\iff
z^{k+1}
=
\arg\min_z
\left\{
g(z)
+
\left\langle
w^{k+\frac12},Bz-b
\right\rangle
+
\frac c2
\|Bz-b\|_2^2
\right\}
$$

由 ①：

$$
w^{k+\frac12}
=
y^k+cAx^k
$$

代入：

$$
\begin{aligned}
z^{k+1}
=
\arg\min_z
\Bigg\{
&g(z)
+
\langle y^k+cAx^k,Bz-b\rangle\\
&+
\frac c2
\|Bz-b\|_2^2
\Bigg\}
\end{aligned}
$$

合并：

$$
\boxed{
z^{k+1}
=
\arg\min_z
\left\{
g(z)
+
\langle y^k,Bz-b\rangle
+
\frac c2
\|Ax^k+Bz-b\|_2^2
\right\}
}
$$

> 与②思想一致。

又

$$
w^k
=
y^k-cAx^k
$$

以及

$$
\widetilde w^{k+1}
=
y^{k+\frac12}
+
c(Bz^{k+1}-b)
$$

所以

$$
\begin{aligned}
w^{k+1}
&=
(1-\alpha)w^k
+
\alpha\widetilde w^{k+1}
\\
&=
(1-\alpha)
(y^k-cAx^k)
\\
&\quad
+
\alpha
\left[
y^k
+
c(Ax^k+Bz^{k+1}-b)
+
c(Bz^{k+1}-b)
\right]
\\
&=
y^k
+
(2\alpha-1)cAx^k
+
2\alpha c(Bz^{k+1}-b)
\end{aligned}
$$

---

### ④ 求 $y^{k+1}$ 与 $x^{k+1}$

$$
\begin{aligned}
y^{k+1}
&=
w^{k+1}
+
cAx^{k+1}
\\
&=
y^k
+
(2\alpha-1)cAx^k
+
2\alpha c(Bz^{k+1}-b)
+
cAx^{k+1}
\end{aligned}
$$

原稿先写：

$$
x^{k+1}
=
\arg\min_x
\left\{
f(x)
+
\langle y^{k+1},Ax\rangle
\right\}
$$

~~随后有一大段直接代入 $y^{k+1}$ 的推导，被整段划掉。~~

改为：

**对 $x$ 求次梯度：**

$$
0
\in
\partial f(x^{k+1})
+
\langle y^{k+1},A\rangle
$$

把 $y^{k+1}$ 代入：

$$
\begin{aligned}
0\in\;&
\partial f(x^{k+1})
+
\langle y^k,A\rangle
\\
&+
(2\alpha-1)c
\langle Ax^k,A\rangle
\\
&+
2\alpha c
\langle Bz^{k+1}-b,A\rangle
\\
&+
c
\langle Ax^{k+1},A\rangle
\end{aligned}
$$

$$
\iff
\begin{aligned}
x^{k+1}
=
\arg\min_x
\Bigg\{
&f(x)
+
\langle y^k,Ax\rangle
\\
&+
(2\alpha-1)c
\langle Ax^k,Ax\rangle
\\
&+
2\alpha c
\langle Bz^{k+1}-b,Ax\rangle
\\
&+
\frac c2\|Ax\|_2^2
\Bigg\}
\end{aligned}
$$

合并为：

$$
\boxed{
x^{k+1}
=
\arg\min_x
\left\{
f(x)
+
\langle y^k,Ax\rangle
+
\frac c2
\left\|
Ax
+
(2\alpha-1)Ax^k
+
2\alpha(Bz^{k+1}-b)
\right\|_2^2
\right\}
}
$$

---

<!-- 图片 6 / 第 6 页 -->

## 综上

$$
\boxed{
\left\{
\begin{aligned}
x^{k+1}
&=
\arg\min_x
\left\{
f(x)
+
\langle y^k,Ax\rangle
+
\frac c2
\left\|
Ax
+
(2\alpha-1)Ax^k
+
2\alpha(Bz^{k+1}-b)
\right\|_2^2
\right\}
\\[2mm]
z^{k+1}
&=
\arg\min_z
\left\{
g(z)
+
\langle y^k,Bz-b\rangle
+
\frac c2
\|Ax^k+Bz-b\|_2^2
\right\}
\\[2mm]
y^{k+1}
&=
y^k
+
(2\alpha-1)cAx^k
+
2\alpha c(Bz^{k+1}-b)
+
cAx^{k+1}
\end{aligned}
\right.
}
$$

---

### (1) 取 $\alpha=\frac12$

则

$$
2\alpha-1=0,
\qquad
2\alpha=1
$$

即 DRS，原稿中“也是 ADMM”被划掉。

$$
\boxed{
\left\{
\begin{aligned}
x^{k+1}
&=
\arg\min_x
\left\{
f(x)
+
\langle y^k,Ax\rangle
+
\frac c2
\|Ax+Bz^{k+1}-b\|_2^2
\right\}
\\[2mm]
z^{k+1}
&=
\arg\min_z
\left\{
g(z)
+
\langle y^k,Bz-b\rangle
+
\frac c2
\|Ax^k+Bz-b\|_2^2
\right\}
\\[2mm]
y^{k+1}
&=
y^k
+
c(Ax^{k+1}+Bz^{k+1}-b)
\end{aligned}
\right.
}
$$

原稿：

$$
y^{k+1}
\text{ 加上步长 }
\tau\in
\left(
0,\frac{1+\sqrt5}{2}
\right)
\text{，即为 ADMM}
$$

---

### (2) 定义 $y^{k+\frac12}$

$$
y^{k+\frac12}
=
y^k
+
c(Ax^k+Bz^{k+1}-b)
$$

于是

$$
\left\{
\begin{aligned}
z^{k+1}
&=
\arg\min_z
\left\{
g(z)
+
\langle y^k,Bz\rangle
+
\frac c2
\|Ax^k+Bz-b\|_2^2
\right\}
\\[2mm]
y^{k+\frac12}
&=
y^k
+
c(Ax^k+Bz^{k+1}-b)
\\[2mm]
x^{k+1}
&=
\arg\min_x
\left\{
f(x)
+
\langle y^k,Ax\rangle
+
\frac c2
\left\|
Ax
+
(2\alpha-1)Ax^k
+
2\alpha(Bz^{k+1}-b)
\right\|_2^2
\right\}
\end{aligned}
\right.
$$

定义 $y^{k+\frac12}$ 代入 $x^{k+1}$：

$$
\begin{aligned}
x^{k+1}
=
\arg\min_x
\Bigg\{
&f(x)
+
\left\langle
y^{k+\frac12}
-c(Ax^k+Bz^{k+1}-b),
Ax
\right\rangle
\\
&+
\frac c2
\left\|
Ax+(2\alpha-1)Ax^k
+2\alpha(Bz^{k+1}-b)
\right\|_2^2
\Bigg\}
\end{aligned}
$$

$$
=
\arg\min_x
\left\{
f(x)
+
\langle y^{k+\frac12},Ax\rangle
+
\frac c2
\left\|
Ax
+
2(\alpha-1)Ax^k
+
(2\alpha-1)(Bz^{k+1}-b)
\right\|_2^2
\right\}
$$

另一方面：

$$
\begin{aligned}
y^{k+1}
&=
y^k
+
(2\alpha-1)cAx^k
+
2\alpha c(Bz^{k+1}-b)
+
cAx^{k+1}
\\
&=
y^{k+\frac12}
-c(Ax^k+Bz^{k+1}-b)
\\
&\quad
+
(2\alpha-1)cAx^k
+
2\alpha c(Bz^{k+1}-b)
+
cAx^{k+1}
\\
&=
y^{k+\frac12}
+
c
\left[
Ax^{k+1}
+
2(\alpha-1)Ax^k
+
(2\alpha-1)(Bz^{k+1}-b)
\right]
\end{aligned}
$$

---

### 取 $\alpha=1$，即 PRS

$$
\boxed{
\left\{
\begin{aligned}
z^{k+1}
&=
\arg\min_z
\left\{
g(z)
+
\langle y^k,Bz\rangle
+
\frac c2
\|Ax^k+Bz-b\|_2^2
\right\}
\\[2mm]
y^{k+\frac12}
&=
y^k
+
c(Ax^k+Bz^{k+1}-b)
\\[2mm]
x^{k+1}
&=
\arg\min_x
\left\{
f(x)
+
\langle y^{k+\frac12},Ax\rangle
+
\frac c2
\|Ax+Bz^{k+1}-b\|_2^2
\right\}
\\[2mm]
y^{k+1}
&=
y^{k+\frac12}
+
c(Ax^{k+1}+Bz^{k+1}-b)
\end{aligned}
\right.
}
$$

**Symmetric-ADMM**

对称 ADMM

---

<!-- 图片 7 / 第 7 页 -->

### (3) 取 $2\alpha=\rho$

即 1992 Eckstein-Bertsekas 论文：

**Generalized ADMM**

广义 ADMM

$$
\boxed{
\left\{
\begin{aligned}
z^{k+1}
&=
\arg\min_z
\left\{
g(z)
+
\langle y^k,Bz\rangle
+
\frac c2
\|Ax^k+Bz-b\|_2^2
\right\}
\\[2mm]
x^{k+1}
&=
\arg\min_x
\left\{
f(x)
+
\langle y^k,Ax\rangle
+
\frac c2
\left\|
Ax
+
(\rho-1)Ax^k
+
\rho(Bz^{k+1}-b)
\right\|_2^2
\right\}
\\[2mm]
y^{k+1}
&=
y^k
+
c
\left[
Ax^{k+1}
+
(\rho-1)Ax^k
+
\rho(Bz^{k+1}-b)
\right]
\end{aligned}
\right.
}
$$

$$
\rho=1
\iff
\mathrm{ADMM}
$$
