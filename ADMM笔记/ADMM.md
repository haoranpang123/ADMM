所讲笔记
- [基础知识](#基础知识)
  - [共轭函数](#共轭函数)
    - [求 $1, 2, \\infty$ 范数的共轭函数](#求-1-2-infty-范数的共轭函数)
    - [1, 2, $\\infty$ 范数平方的共轭函数](#1-2-infty-范数平方的共轭函数)
    - [Theorem 23.5](#theorem-235)
  - [proximal mapping](#proximal-mapping)
    - [proximal mapping 中函数换为 $1,2,\\infty$ 范数怎么求](#proximal-mapping-中函数换为-12infty-范数怎么求)
  - [smooth convex f(x),nonsmooth convex g(x)问题求解](#smooth-convex-fxnonsmooth-convex-gx问题求解)
    - [问题(1) $\\min\_x f(x)$](#问题1-min_x-fx)
    - [问题(2) $\\min\_x g(x)$](#问题2-min_x-gx)
    - [问题(3) $\\min\_x f(x) + g(x)$](#问题3-min_x-fx--gx)
    - [问题(4)](#问题4)
    - [问题(5)](#问题5)
    - [问题(6)](#问题6)
    - [问题(6) 对偶问题](#问题6-对偶问题)
- [ADMM(Alternating Deriction Method of Multipliers)](#admmalternating-deriction-method-of-multipliers)
  - [Proximal  ADMM](#proximal--admm)
  - [Proximal Generalized ADMM](#proximal-generalized-admm)
  - [所用技巧](#所用技巧)
    - [$x^{k+1}$ 一次项合并到二次项](#xk1-一次项合并到二次项)
    - [迭代项 $x^{k+1}$ 二次项 A, B 不为 I（单位阵 ）时如何化为 I](#迭代项-xk1-二次项-a-b-不为-i单位阵-时如何化为-i)
    - [p范数的对偶范数为q范数](#p范数的对偶范数为q范数)
    - [Moreau Equation](#moreau-equation)
  - [对偶](#对偶)
    - [通过共轭函数将原问题化为对偶问题，再化为原问题](#通过共轭函数将原问题化为对偶问题再化为原问题)
      - [例0（最重要）](#例0最重要)
      - [例 1](#例-1)
      - [例 2](#例-2)
  - [KKT条件](#kkt条件)
  - [jacobi迭代法](#jacobi迭代法)

<!--
## 优化问题的定义
**模型**
$$
\boxed{
\begin{aligned}
\min_{x} \quad & f_0(x) \\
\text{s.t.} \quad & f_i(x) \le b_i,\ i=1,\ldots,m.
\end{aligned}
}
$$
其中 $x = \{x_1, \ldots, x_n\}$。
## 凸优化问题定义：
# 基础知识
## 仿射集，凸集，凸锥
## 凸函数
### 保凸运算
## 范数
### 向量范数
### 矩阵范数
### 范数求导
#### 1，2，∞范数一次方求导
#### 1，2，∞范数二次方求导
### 与内积，度量区别
## 梯度
### 与导数，次梯度，方向导数的区别
## 向量求导，矩阵求导
## jacobi矩阵
## hessien矩阵
-->

# 基础知识
## 共轭函数
**共轭函数定义**：

$$
f^*(y) = \sup_{x} \{ y^Tx - f(x) \}
$$

### 求 $1, 2, \infty$ 范数的共轭函数


**① $f^*(y) = \sup_{x} \{ y^Tx - \|x\|_1 \}$**

$$
f^*(y) = \sup_{x} \{ y^Tx - f(x) \} = \sup_{x} \left\{ \sum_{i=1}^n (x_i y_i - |x_i|) \right\}
$$

1. 当 $|y_i| > 1$，令 $x_i, y_i$ 同号，则 $x_i y_i - |x_i| = |x_i||y_i| - |x_i| = (|y_i|-1)|x_i| \to \infty$
2. 当 $|y_i| \le 1$

    $$
    x_i y_i \le |x_i| |y_i| \le |x_i|
    $$

    $$
    \therefore (x_i y_i - |x_i|) \le 0
    $$

    $x_i$ 取 $0$ 时取最大值 $0$。

综上：

$$
f^*(y) = \sup_{x} \{ y^Tx - f(x) \} = 
\begin{cases} 
0, & |y_i| \le 1 \\ 
\infty, & |y_i| > 1 
\end{cases} 
\Rightarrow f^*(y) = 
\begin{cases} 
0, & \|y\|_\infty \le 1 \\ 
\infty, & \|y\|_\infty > 1 
\end{cases} 
= \delta_{B_\infty^{(1)}}(y)
$$

---

**② $f^*(y) = \sup_{x} \{ y^Tx - \|x\|_2 \}$**   
由 Cauchy-Schwarz 不等式 $\langle y, x \rangle \le \|x\|_2 \|y\|_2$

$$
y^Tx - \|x\|_2 \le (\|y\|_2 - 1)\|x\|_2
$$

1. 当 $\|y\|_2 > 1$，令 $x = t \frac{y}{\|y\|_2}$，$t \to \infty$

    $$
    y^Tx - \|x\|_2 = t(\|y\|_2 - 1) \to \infty
    $$

2. 当 $\|y\|_2 \le 1$

    $$
    \|x\|_2(\|y\|_2 - 1) \le 0
    $$

    $x$ 取 $0$ 时，极大值为 $0$。

$$
\therefore f^*(y) = 
\begin{cases} 
0, & \|y\|_2 \le 1 \\ 
\infty, & \|y\|_2 > 1 
\end{cases} 
= \delta_{B_2^{(1)}}(y)
$$

---

**③ $f^*(y) = \sup_{x} \{ y^Tx - \|x\|_\infty \}$**  
令 $t = \|x\|_\infty$，$|x_i| \le t$

$$
\begin{aligned}
f^*(y) &= \sup_{t \ge 0} \sup_{|x_i| \le t} \left\{ \sum_{i=1}^n x_i y_i - t \right\} \\
&= \sup_{t \ge 0} \{ t(\|y\|_1 - 1) \}
\end{aligned}
$$

1. $\|y\|_1 > 1 \Rightarrow (\|y\|_1 - 1)t \to \infty$
2. $\|y\|_1 \le 1 \Rightarrow (\|y\|_1 - 1)t \le 0$

$$
\therefore f^*(y) = 
\begin{cases} 
0, & \|y\|_1 \le 1 \\ 
\infty, & \|y\|_1 > 1 
\end{cases} 
= \delta_{B_1^{(1)}}(y)
$$

---

### 1, 2, $\infty$ 范数平方的共轭函数

定义$f^*(y)$为：

$$
f^*(y) = \sup_x \left\{ y^Tx - \frac{1}{2}\|x\|^2 \right\}
$$

由 Hölder 不等式：

$$
y^Tx \le \|y\|_* \|x\|
$$

> 注：
> 由对偶范数的定义：
> 
> $$
> \|y\|_* = \sup_{\|x\| \le 1} \{y^Tx\} = \|y\|_q
> $$
> 
> 任取方向向量 $v = \frac{x}{\|x\|}$，显然其满足 $\|v\| \le 1$。代入定义中：
> 
> $$
> y^Tv \le \sup_{\|x\| \le 1} \{y^Tx\} = \|y\|_*
> $$
> 
> 即 $y^T \left( \frac{x}{\|x\|} \right) \le \|y\|_*$，则：
> 
> $$
> y^Tx \le \|y\|_* \|x\|
> $$

代入：

$$
y^Tx - \frac{1}{2}\|x\|^2 \le \|y\|_* \|x\| - \frac{1}{2}\|x\|^2
$$

求极大值，令 $\|x\| = t$（$t \ge 0$），构造：

$$
h(t) = \|y\|_* t - \frac{1}{2}t^2
$$

求导，令导数为 0：

$$
h'(t) = \|y\|_* - t = 0
$$

得：

$$
t = \|y\|_*
$$

将 $t$ 代回 $h(t)$ 得到极大值：

$$
\therefore h_{\max}(t) = \|y\|_* (\|y\|_*) - \frac{1}{2}\|y\|_*^2 = \frac{1}{2}\|y\|_*^2
$$

$$
\therefore y^Tx - \frac{1}{2}\|x\|^2 \le \frac{1}{2}\|y\|_*^2
$$

$$
\therefore \sup_x \left\{ y^Tx - \frac{1}{2}\|x\|^2 \right\} \le \frac{1}{2}\|y\|_*^2
$$

证明等号成立。
由 $\|y\|_* = \sup_{\|x\| \le 1} \{y^Tx\}$ 的定义可知，必存在一个方向向量 $v$（满足 $\|v\|=1$）使得：

$$
y^Tv = \|y\|_*
$$

设向量 $x^*$，令其大小 $\|x^*\| = t = \|y\|_*$，且方向与方向向量 $v$ 一致，即：

$$
x^* = tv = \|y\|_* v
$$

$$
\therefore \|x^*\| = \|y\|_*
$$

$$
\langle y, x^* \rangle = \langle y, \|y\|_* v \rangle = \|y\|_* \langle y, v \rangle = \|y\|_*^2
$$

$$
\therefore y^Tx^* - \frac{1}{2}\|x^*\|^2 = \|y\|_*^2 - \frac{1}{2}\|y\|_*^2 = \frac{1}{2}\|y\|_*^2
$$

$$
\therefore f^*(y) = \frac{1}{2}\|y\|_*^2
$$

### Theorem 23.5

$f$ 凸，给定 $x,x^*$，以下条件等价：

$$
\boxed{
\begin{aligned}
(a)\quad &x^*\in\partial f(x),\\
(b)\quad &\langle z,x^*\rangle-f(z)
\text{ 在 }z=x\text{ 处达到关于 }z\text{ 的 }\sup,\\
(c)\quad &f(x)+f^*(x^*)\le\langle x,x^*\rangle,\\
(d)\quad &f(x)+f^*(x^*)=\langle x,x^*\rangle.
\end{aligned}
}
$$

若 $(\operatorname{cl}f)(x)=f(x)$，以下三条也等价：

$$
\boxed{
\begin{aligned}
(a^*)\quad &x\in\partial f^*(x^*),\\
(b^*)\quad &\langle x,z^*\rangle-f^*(z^*)
\text{ 在 }z^*=x^*\text{ 处达到关于 }z^*\text{ 的 }\sup,\\
(c^*)\quad &x^*\in\partial(\operatorname{cl}f)(x).
\end{aligned}
}
$$

**$(a)\Rightarrow(b)\Rightarrow(c)\Rightarrow(d)\Rightarrow(a)$**

---

**① $(a)\Rightarrow(b)$**

$$
\begin{aligned}
\because\quad x^*&\in\partial f(x),\\
\therefore\quad f(z)&\ge f(x)+\langle z-x,x^*\rangle,
&&\forall z,\\
\therefore\quad \langle z,x^*\rangle-f(z)
&\le\langle x,x^*\rangle-f(x),
&&\forall z.
\end{aligned}
$$

---

**② $(b)\Rightarrow(c)$**

$$
\begin{aligned}
f^*(x^*)
&=\sup_z\{\langle z,x^*\rangle-f(z)\}\\
&=\langle x,x^*\rangle-f(x),\\
\therefore\quad f^*(x^*)+f(x)
&\le\langle x,x^*\rangle.
\end{aligned}
$$

---

**③ $(c)\Rightarrow(d)$**
Fenchel–Young 不等式：$f(x)+f^*(x^*)\ge\langle x,x^*\rangle.$

>proof：
$$
\begin{aligned}
f^*(x^*)
&=\sup_z\{\langle z,x^*\rangle-f(z)\},\\
\text{令}z=x\quad&\Longrightarrow\quad
f^*(x^*)\ge\langle x,x^*\rangle-f(x),\\
\end{aligned}
$$

$$
\begin{aligned}
(c)\quad&\Longrightarrow\quad
f(x)+f^*(x^*)\le\langle x,x^*\rangle,\\
\therefore\quad f(x)+f^*(x^*)
&=\langle x,x^*\rangle.
\end{aligned}
$$

---

**④ $(d)\Rightarrow(a)$**

$$
\begin{aligned}
f^*(x^*)
&=\sup_z\{\langle z,x^*\rangle-f(z)\}\\
&\ge\langle z,x^*\rangle-f(z),
&&\forall z,\\
(d)\quad f^*(x^*)
&=\langle x,x^*\rangle-f(x),\\
\therefore\quad
\langle x,x^*\rangle-f(x)
&\ge\langle z,x^*\rangle-f(z),\\
\iff\quad f(z)
&\ge f(x)+\langle z-x,x^*\rangle,
&&\forall z,\\
\iff\quad x^*&\in\partial f(x).
\end{aligned}
$$

---

闭包

函数的闭包：

$$
\begin{aligned}
f&:\mathbb R^n\to(-\infty,+\infty],\\
\operatorname{epi}f
&=\{(x,t):t\ge f(x)\},\\
\operatorname{epi}(\operatorname{cl}f)
&=\operatorname{cl}(\operatorname{epi}f).
\end{aligned}
$$
即对函数取闭包，本质上是对其上图集取闭包

例

$$
f(x)=
\begin{cases}
0,&x>0,\\
+\infty,&x\le0,
\end{cases}
\qquad
\operatorname{dom}f=(0,+\infty).
$$

$$
\begin{aligned}
x\to0^+&:\quad f(x)=0,\\
x\to0^-&:\quad f(x)=+\infty.
\end{aligned}
$$

$$
\boxed{
(\operatorname{cl}f)(x)=
\begin{cases}
0,&x\ge0,\\
+\infty,&x<0.
\end{cases}
}
$$

**闭函数与性质**


$$
\begin{aligned}
    \text{闭函数的 $\operatorname{epi}f$ 是闭集；下半连续。}\\
\end{aligned}
$$
$$
\begin{aligned}
f\text{ 闭}
&\Longrightarrow\operatorname{cl}f=f,\\
f^{**}&=\operatorname{cl}f.
\end{aligned}
$$

---

**$(a^*)\Rightarrow(b^*)\Rightarrow(c^*)\Rightarrow(a^*)$**

---

**① $(a^*)\Rightarrow(b^*)$**

$$
\begin{aligned}
(a)\Rightarrow(b):\qquad
f&\longrightarrow f^*,\\
x&\longrightarrow x^*.
\end{aligned}
$$

---

**② $(b^*)\Rightarrow(c^*)$**

$$
\sup_{z^*}\{\langle x,z^*\rangle-f^*(z^*)\}
=\langle x,x^*\rangle-f^*(x^*).
$$

Fenchel–Moreau：

$$
\begin{aligned}
f^{**}(x)
&=\langle x,x^*\rangle-f^*(x^*),\\
(\operatorname{cl}f)(x)
&=\langle x,x^*\rangle-f^*(x^*).
\end{aligned}
$$

$$
\begin{aligned}
(\operatorname{cl}f)^*&=f^*\\
(\operatorname{cl}f)^{**}&=\operatorname{cl}f\\
\therefore\quad
(\operatorname{cl}f)(x)+f^*(x^*)
&=\langle x,x^*\rangle\\
(\operatorname{cl}f)(x)
+(\operatorname{cl}f)^*(x^*)
&=\langle x,x^*\rangle
\qquad(d)\\
(d)\Rightarrow(a)\quad&\Longrightarrow\quad
x^*\in\partial(\operatorname{cl}f)(x)
\qquad(c^*)
\end{aligned}
$$

---

**③ $(c^*)\Rightarrow(a^*)$**

$$
\begin{aligned}
(c^*)\quad x^*
&\in\partial(\operatorname{cl}f)(x)
=\partial f(x),\\
\therefore\quad f(x)+f^*(x^*)
&=\langle x,x^*\rangle,\\
\therefore\quad x&\in\partial f^*(x^*)
\qquad(a^*).
\end{aligned}
$$

> 前提为 $(\operatorname{cl}f)(x)=f(x)$。

$$
\boxed{
\begin{aligned}
x^*&\in\partial f(x)\\
x&\in\partial f^*(x^*)
\end{aligned}
}
$$

## proximal mapping
定义：

### proximal mapping 中函数换为 $1,2,\infty$ 范数怎么求

**① $\text{prox}_{\|\cdot\|_1}(x) = \arg\min_y \left\{ \|y\|_1 + \frac{1}{2} \|y - x\|^2 \right\}$**

$$
\begin{aligned}
    \text{prox}_{\|\cdot\|_1}(x) &= \arg\min_y \left\{ \|y\|_1 + \frac{1}{2} \|y - x\|^2 \right\} \\
 &= \arg\min_y \left\{ \sum_{i=1}^n |y_i| + \frac{1}{2} \sum_{i=1}^n (y_i - x_i)^2 \right\} \\
 &\iff \arg\min_{y_i} \left\{ |y_i| + \frac{\rho}{2} (y_i - x_i)^2 \right\}
\end{aligned}
$$

1. $y_i \ge 0$
    对 $y_i$ 求导： $1 + \rho(y_i - x_i) = 0$

    $$
    y_i = -\frac{1}{\rho} + x_i
    $$

2. $y_i < 0$
    对 $y_i$ 求导： $-1 + \rho(y_i - x_i) = 0$

    $$
    y_i = \frac{1}{\rho} + x_i
    $$

$$
\therefore y_i = \text{sgn}(x_i) \max\left\{|x_i| - \frac{1}{\rho}, 0\right\}
$$

**② $\text{prox}_{\|\cdot\|_2}(x) = \arg\min_y \left\{ \|y\|_2 + \frac{1}{2} \|y - x\|^2 \right\}$**  
令 $y = \lambda z$，其中 $\lambda = \|y\|_2 \ge 0$, $\|z\|_2 = 1$

$$
\begin{aligned}
    &= \arg\min_y \left\{ \lambda + \frac{1}{2} \|\lambda z - x\|_2^2 \right\} \\
 &= \arg\min_y \left\{ \lambda + \frac{1}{2} (\lambda^2 - 2\lambda \langle z, x \rangle + \|x\|_2^2) \right\}
\end{aligned}
$$

> 注：$-2\lambda \langle z, x \rangle$ 取最小时，得极小值点

由 Cauchy-Schwarz 不等式：$\langle z, x \rangle \le \|z\|_2 \|x\|_2$
> 注：$x, z$ 同向时取等号

$$
\therefore z = \frac{x}{\|x\|_2} \implies y = \lambda \frac{x}{\|x\|_2} \quad (\|y\|_2 = \lambda)
$$

> 注：$\|y - x\|_2^2 = \|(\frac{\lambda}{\|x\|_2} - 1)x\|_2^2 = (\lambda - \|x\|_2)^2$

代入原式：$\text{prox}_f(x) = \arg\min_y \left\{ \lambda + \frac{1}{2} (\lambda - \|x\|_2)^2 \right\}$
$\implies$ 对 $\lambda$ 求导：$1 + \lambda - \|x\|_2 = 0$

$$
\lambda = \|x\|_2 - 1 \ge 0
$$

$$
\therefore \lambda^* = \max\left\{\|x\|_2 - \frac{1}{\rho}, 0\right\}
$$

$$
\therefore y^* = \lambda^* z = \lambda^* \frac{x}{\|x\|_2} = \max\left(\|x\|_2 - \frac{1}{\rho}, 0\right) \frac{x}{\|x\|_2}
$$

---

## smooth convex f(x),nonsmooth convex g(x)问题求解
* * $f(x)$: smooth convex
* * $g(x)$: nonsmooth convex
### 问题(1) $\min_x f(x)$

**求导梯度**: 
$$ \nabla f(x) = 0 \iff -c\nabla f(x) = 0 \iff x = x - c\nabla f(x) \implies x_{k+1} = x_k - c\nabla f(x) $$

**GD (Gradient Descent)**: 
$$ x_{k+1} = x_k - a_k \nabla f(x_k) $$

---

### 问题(2) $\min_x g(x)$


次梯度定义: 

$$\partial g(x) = \left\{ x^* \;\middle\vert{}\; g(y) \ge g(x) + \langle x^*, y-x \rangle,\; \forall y \in \text{dom}\, g \right\}$$

**求次梯度**: 

$$ 0 \in \partial g(x) \iff 0 \in c\partial g(x) \iff x \in x + c\partial g(x) \iff x \in \left(\frac{1}{c} + \partial g\right)(x) $$

$$ \iff x = (I + c\partial g)^{-1} （x） \iff x_{k+1} = (I + c\partial g)^{-1} （x_k） $$

----

**$x_{k+1}$ 迭代式如何求：PPA (Proximal Point Algorithm)**:
$$ x_{k+1} = \arg\min_x \left\{ g(x) + \frac{1}{2\beta} \|x - x_k\|^2 \right\} = \text{prox}_g^\beta (x_k) = P_g^\beta (x_k) $$

**Proof**:   
$P_g^\beta (x_k)$ 求次梯度:

$$ 0 \in \partial g(x_{k+1}) + \frac{1}{\beta}(x_{k+1} - x_k) \iff 0 \in \beta \partial g(x_{k+1}) + x_{k+1} - x_k $$

$$ \iff x_k \in \beta \partial g(x_{k+1}) + x_{k+1} \iff x_k = (I + \beta \partial g)(x_{k+1}) $$

$$ \iff x_{k+1}= (I + \beta \partial g)^{-1} （x_k） $$

令 $\beta = c$，即得证。

---

### 问题(3) $\min_x f(x) + g(x)$

**求解：对x求梯度、次梯度，满足**:

$$ 0 \in \nabla f(x) + \partial g(x) \iff -\nabla f(x) \in \partial g(x) \iff x - c\nabla f(x) \in x + c\partial g(x) $$

$$ \iff (I - c\nabla f)(x) \in (I + c\partial g)(x) \iff x \in (I + c\partial g)^{-1} (I - c\nabla f)(x) $$

$$ \iff x_{k+1} = \underbrace{(I + c\partial g)^{-1}}_{\text{Backward}} \underbrace{(I - c\nabla f)}_{\text{Forward}} (x_k) \quad \text{: Forward-Backward Splitting} $$

**PG (Proximal Gradient) = GD + PPA**:

$$ \begin{cases} \text{GD}: & \tilde{x}_k = x_k - a_k \nabla f(x_k) \\ \text{PPA}: & x_{k+1} = \arg\min_x \left\{ g(x) + \frac{1}{2\beta} \|x - \tilde{x}_k\|^2 \right\} \end{cases} $$

若 $\nabla f(x)$ $L$-Lipschitz 连续，即 $\|\nabla f(x) - \nabla f(y)\| \le L \|x - y\|$

则 $x_{k+1} = \arg\min_x \left\{ g(x) + \frac{1}{2} \|x - (x_k - \frac{1}{L} \nabla f(x_k))\|^2 \right\} = P_g^{\frac{1}{L}} \left(x_k - \frac{1}{L} \nabla f(x_k)\right) \quad (*)$

----

**Proof**:  

**方法 1**  
 对其求梯度满足:

$$ 0 \in \partial g(x_{k+1}) + L \left[ x_{k+1} - \left( x_k - \frac{1}{L} \nabla f(x_k) \right) \right] \iff 0 \in \frac{1}{L} \partial g(x_{k+1}) + x_{k+1} - \left( x_k - \frac{1}{L} \nabla f(x_k) \right) $$

$$ \iff x_k - \frac{1}{L} \nabla f(x_k) \in x_{k+1} + \frac{1}{L} \partial g(x_{k+1}) \iff \left(I - \frac{1}{L}\nabla f\right)(x_k) \in \left(I + \frac{1}{L}\partial g\right)(x_{k+1}) $$

$$ \iff x_{k+1} = \left(I + \frac{1}{L}\partial g\right)^{-1} \left(I - \frac{1}{L}\nabla f\right) x_k $$

（$c = \frac{1}{L}$ 即为 PG 显式表达）

**方法 2**   
用 $L$-Lipschitz 连续，使得 $f(x)$ 在 $x_k$ 处被二次函数严格上界化（泰勒展开），即：

$$ f(x) \le f(y) + \langle \nabla f(y), x-y \rangle + \frac{L}{2} \|x - y\|^2 $$

把 $x_k$ 代入：
$$ f(x) \le f(x_k) + \langle \nabla f(x_k), x-x_k \rangle + \frac{L}{2} \|x - x_k\|^2 \quad $$

把 $f(x)$ 代入 $\min_x f(x) + g(x)$：

$$ x_{k+1} = \arg\min_x \left\{ g(x) + f(x_k) + \langle \nabla f(x_k), x-x_k \rangle + \frac{L}{2} \|x - x_k\|^2 \right\} \quad (**) $$

**$(\ast)$ 和 $(\ast\ast)$ 完全等价**:

$$ \arg\min_x \left\{ g(x) + f(x_k) + \langle \nabla f(x_k), x-x_k \rangle + \frac{L}{2} \|x - x_k\|^2 \right\} \quad (**) $$

$$ = \arg\min_x \left\{ g(x) + \langle \nabla f(x_k), x-x_k \rangle + \frac{L}{2} \|x - x_k\|^2 \right\} $$

**用 ADMM $x^{k+1}$ 一次项合并到二次项技巧**:

$$ = \arg\min_x \left\{ g(x) + \frac{L}{2} \left\| x - x_k + \frac{1}{L} \nabla f(x_k) \right\|^2 \right\} $$

$$ = \arg\min_x \left\{ g(x) + \frac{L}{2} \left\| x - \left( x_k - \frac{1}{L} \nabla f(x_k) \right) \right\|^2 \right\} \quad (*) $$

---

 **APG (Accelerated Proximal Gradient)**

$$ \begin{cases} x_k = \arg\min_x \left\{ g(x) + \frac{L}{2} \|x - (y_k - \frac{1}{L} \nabla f(y_k))\|^2 \right\} = P_g^{\frac{1}{L}} \left(y_k - \frac{1}{L}\nabla f(y_k)\right) \\ t_{k+1} = \frac{1 + \sqrt{1 + 4t_k^2}}{2} \\ y_{k+1} = x_k + \frac{t_k - 1}{t_{k+1}} (x_k - x_{k-1}) \end{cases} $$

* **$x_k$ 迭代式**：将动量预测点 $y_k$ 代入 PG 中 $x_{k+1} = P_g^{\frac{1}{L}} (x_k - \frac{1}{L}\nabla f(x_{k+1}))$ 即得
  
* **$t_{k+1}$ 迭代式**：APG 收敛性证明需能量系数 $t$ 满足：
  $$ t_{k+1}^2 - t_{k+1} \le t_k^2 $$
  为取最紧界，取等号 $t_{k+1}^2 - t_{k+1} = t_k^2$
  解得 $t_{k+1} = \frac{1 + \sqrt{1 + 4t_k^2}}{2}$ （取正根）

* **$y_{k+1}$ 迭代式**：动量预测点 $y_{k+1} = x_k + \beta_k (x_k - x_{k-1})$
  Nesterov 加速中，$\beta_k = \frac{t_k - 1}{t_{k+1}}$ 即得

---

**Inexact APG**
$$ \begin{cases} x_k \approx \arg\min_x \left\{ g(x) + f(y_k) + \langle x-y_k, \nabla f(y_k) \rangle + \frac{1}{2} \langle x-y_k, H_k(x-y_k) \rangle \right\} \\ t_{k+1} = \frac{1 + \sqrt{1 + 4t_k^2}}{2} \\ y_{k+1} = x_k + \frac{t_k - 1}{t_{k+1}} (x_k - x_{k-1}) \end{cases} $$

where $H_k$ is self-adjoint positive definite linear operator.

* **$x_k$ 迭代式**：将 $f(x)$ 在 $y_k$ 附近展开二阶泰勒展开
  
  $$ f(x) \approx f(y_k) + \langle \nabla f(y_k), x-y_k \rangle + \frac{1}{2} \langle x-y_k, \nabla^2 f(y_k)(x-y_k) \rangle $$

  将 Hessian 矩阵 $\nabla^2 f(y_k)$ 换成 $H_k$，将 $f(x)$ 代回 $f(x) + g(x)$ 即得：

  $$ x_k \approx \arg\min_x \left\{ g(x) + f(y_k) + \langle x-y_k, \nabla f(y_k) \rangle + \frac{1}{2} \langle x-y_k, H_k(x-y_k) \rangle \right\} $$
  
  $$ = \arg\min_x \left\{ g(x) + \frac{1}{2} \|x - (y_k - H_k^{-1}\nabla f(y_k))\|_{H_k}^2 \right\} $$

  $$ = P_g^{H_k} \left(y_k - H_k^{-1}\nabla f(y_k)\right) $$

  >注：加权范数定义 $\Vert{}v\Vert{}_{H_k}^2 = \langle v, H_k v \rangle$
---
### 问题(4)

$$
\boxed{
\min_{x\in\mathbb R^n}\; f(x)+g(x)
}
$$


假设 $f(x)$ 光滑，即 $\nabla f(x)$ 只在中间推导中出现，不影响最终结果。求次梯度

$$
\begin{aligned}
0\in \nabla f(x)+\partial g(x)
&\iff (I+c\partial g)^{-1}(I-c\nabla f)(x)=x \\
&\iff (I+c\partial g)^{-1}(I-c\nabla f)(x)+c\nabla f(x)
      =x+c\nabla f(x) \\
&\iff (I+c\nabla f)^{-1}
\left[(I+c\partial g)^{-1}(I-c\nabla f)+c\nabla f\right](x)=x.
\end{aligned}
$$

由PPA计算式可知：$(I+c\partial f)^{-1}=\operatorname{prox}_{cf}$

$$
\therefore
\operatorname{prox}_{cf}
\left(\operatorname{prox}_{cg}(I-c\nabla f)+c\nabla f\right)(x)=x.
$$



令 $\omega=\left(\operatorname{prox}_{cg}(I-c\nabla f)+c\nabla f\right)(x),$

$$
x=\operatorname{prox}_{cf}\omega
=\arg\min_y\left\{cf(y)+\frac12\|y-\omega\|_2^2\right\}.
$$



求梯度（已假设$f$smooth）：$0=c\nabla f(x)+x-\omega$,


$$
c\nabla f(x)=\omega-x
=\frac12(2\omega-2x)
=\frac12\left(\omega-\operatorname{Ref}_{cf}\omega\right).
$$


定义：$\operatorname{Ref}_{cf}\omega=2\operatorname{prox}_{cf}\omega-\omega=2x-\omega$

$$
\therefore (I-c\nabla f)(x)
=x-(\omega-x)=2x-\omega=\operatorname{Ref}_{cf}\omega.
$$


$$
\begin{aligned}
\omega
&=\operatorname{prox}_{cg}\operatorname{Ref}_{cf}\omega
  +\frac12\omega-\frac12\operatorname{Ref}_{cf}\omega \\
&\iff \frac12\omega
=\frac12(2\operatorname{prox}_{cg}-I)\operatorname{Ref}_{cf}\omega \\
&\iff \omega=\operatorname{Ref}_{cg}\operatorname{Ref}_{cf}\omega.
\end{aligned}
$$


即为 Peaceman–Rachford splitting（PR/PRS）算法（一般不收敛）

$$
\boxed{
\begin{aligned}
\omega^{k+1}&=\operatorname{Ref}_{cg}\operatorname{Ref}_{cf}(\omega^k)\\
x^{k+1}&=\operatorname{prox}_{cf}(\omega^{k+1})
\end{aligned}
}
$$


---
具体计算：

令$F_{cfg}=\operatorname{Ref}_{cg}\operatorname{Ref}_{cf}$

$$
\therefore \quad \omega=F_{cfg}\omega,
$$


令$S:=F_{cfg}^{-1}-I$

$$
\therefore \quad
\omega=(I+S)^{-1}\omega. \qquad 
$$

凑$(I+S)^{-1}$用PPA求解

---
PR $\overset{\text{设计成}}{\Rightarrow}$ Douglas–Rachford splitting（DR/DRS）算法（一般收敛）：

$$
\boxed{
\begin{aligned}
\omega^{k+1}
&=\frac12\omega^k+\frac12F_{cfg}(\omega^k),\\
x^{k+1}&=\operatorname{prox}_{cf}(\omega^{k+1}).
\end{aligned}
}
$$


$$
\begin{aligned}
  \Downarrow
\end{aligned}
$$


$$
\boxed{
\begin{aligned}
 G_{cfg} &=\frac12(I+F_{cfg})\\
\omega^{k+1}&=G_{cfg}(\omega^k)\\
x^{k+1}&=\operatorname{prox}_{cf}(\omega^{k+1})
\end{aligned}
}
$$


---
具体计算：

$$
\begin{aligned}
\omega^{k+1}
&=\frac12\left(\omega^k+\operatorname{Ref}_{cg}\operatorname{Ref}_{cf}(\omega^k)\right)\\
&=\frac12\left(\omega^k+2\operatorname{prox}_{cg}\operatorname{Ref}_{cf}(\omega^k)
-\operatorname{Ref}_{cf}(\omega^k)\right)\\
&=\frac12\left(\omega + 2 \operatorname{prox}_{cg}\operatorname{Ref}_{cf}(\omega^k)-2\operatorname{prox}_{cf}(\omega^k)+\omega^k\right)\\
&=\left(\operatorname{prox}_{cg}\operatorname{Ref}_{cf}
-\operatorname{prox}_{cf}+I\right)(\omega^k)\\
&=\left[\operatorname{prox}_{cg}(2\operatorname{prox}_{cf}-I)
-\operatorname{prox}_{cf}+I\right](\omega^k).
\end{aligned}
$$


令

$$
G_{cfg}
=\operatorname{prox}_{cg}(2\operatorname{prox}_{cf}-I)
-\operatorname{prox}_{cf}+I
$$


  
>这里$G_{cfg}$与算法中$G_{cfg}=\frac12(I+F_{cfg})$完全等价，可理解为具体计算式

$$
\therefore \omega^{k+1} = G_{cfg}(\omega^k)
$$

令$T=G_{cfg}^{-1}-I$

$$
\therefore \omega^{k+1}=(I+T)^{-1}(\omega^k)
$$

凑$(I+T)^{-1}$用PPA求解

---
### 问题(5)

该方法无法求解：$\operatorname{prox}_{cG}$子问题含耦合项$A^TA$，一般无闭式解，需内层迭代，代价高

$$
\boxed{\min_{x\in\mathbb R^n}\; cf(x)+g(Ax)
}%\qquad A\in\mathbb R^{m\times n}
$$


$$
\begin{aligned}
  \Updownarrow
\end{aligned}
$$

$$
\boxed{
\begin{aligned}
\min_{x,z}\quad &cf(x)+g(z)\\
\text{s.t.}\quad &Ax=z.
\end{aligned}
}
$$

$$
\begin{aligned}
  \Updownarrow
\end{aligned}
$$

$$
\min_{x,z}\left\{cf(x)+g(z)+\delta_{\{Ax=z\}}(x,z)\right\},
$$

其中

$$
\quad \delta_{\{Ax=z\}}(x,z)=
\begin{cases}
0, & Ax=z,\\
+\infty, & Ax\ne z.
\end{cases}
$$




令

$$
u=\binom{x}{z}\in\mathbb R^{n+m},
\qquad F(u)=cf(x),
\qquad G(u)=g(z)+\delta_{\{Ax=z\}}(x,z),
$$




$$
\Downarrow
$$


$$
\boxed{\min_u \quad cF(u)+G(u)
}
$$


$$
\begin{aligned}
\operatorname{prox}_F(\bar u)
&=\underset{u}{\arg\min}
\left\{
cF(u)+\frac{1}{2}\|u-\bar{u}\|_2^2
\right\}
\\
&=\underset{(x,z)}{\arg\min}\left\{cf(x)+\frac{1}{2}
\left\|
\begin{pmatrix}
x-\bar{x}\\
z-\bar{z}
\end{pmatrix}
\right\|_2^2
\right\}
\\
&=\underset{(x,z)}{\arg\min}
\left\{cf(x)+\frac12\|x-\bar x\|_2^2
+\frac12\|z-\bar z\|_2^2\right\}\\
&=
\underset{x}{\arg\min}
\left\{
cf(x)+\frac{1}{2}\|x-\bar{x}\|_2^2
\right\}
\end{aligned}
$$


$$
\begin{aligned}
&\text{即}\quad\operatorname{prox}_{cf}(\bar{u})=\operatorname{prox}_{cf}(\bar{x})
\end{aligned}
$$



$$
\begin{aligned}\operatorname{prox}_F(\bar u)
&=
\underset{u}{\arg\min}
\left\{
G(u)+\frac{1}{2}\|u-\bar{u}\|_2^2
\right\}
\\
&=
\underset{(x,z)}{\arg\min}
\left\{
g(z)
+
\delta_{\{Ax=z\}}(x,z)
+
\frac{1}{2}
\left\|
\begin{pmatrix}
x-\bar{x}\\
z-\bar{z}
\end{pmatrix}
\right\|_2^2
\right\}
\\
&\overset{z=Ax}{=}
\underset{x}{\arg\min}
\left\{
g(Ax)
+
\frac{1}{2}
\left\|
\begin{pmatrix}
x-\bar{x}\\
Ax-\bar{z}
\end{pmatrix}
\right\|_2^2
\right\}
\\
&=
\underset{x}{\arg\min}
\left\{
g(Ax)
+
\frac{1}{2}\|x-\bar{x}\|_2^2
+
\frac{1}{2}\|Ax-\bar{z}\|_2^2
\right\}
\\
&=
\underset{x}{\arg\min}
\left\{
g(Ax)
+
\frac{1}{2}\|x-x^k\|_2^2
+
\frac{1}{2}\|Ax-Ax^k\|_2^2
\right\}
\\
&=
\underset{x}{\arg\min}
\left\{
g(Ax)
+
\frac{1}{2}\|x-x^k\|_{I+A^TA}^2
\right\}.
\end{aligned}
$$


>注：

>$$
>\begin{aligned}
>&\text{若}\quad
>x^k\to\bar{x},
>\quad
>Ax^k\to\bar{z},
>\end{aligned}
>$$


> 注:
>

> $$
> \begin{aligned}
> &\|Ax\|_2^2
> =\langle Ax,Ax\rangle
> =\langle x,A^TAx\rangle
> =\|x\|_{A^TA}^2,
> \\[4pt]
> &\|x-x^k\|_2^2
> +\|Ax-Ax^k\|_2^2
> \\
> &=
> \|x\|_{I+A^TA}^2
> -2\langle x,x^k\rangle
> -2\langle x,A^TAx^k\rangle
> +\text{无关项}
> \\
> &=
> \|x-x^k\|_{I+A^TA}^2.
> \end{aligned}
> $$


因为 $g(Ax)$ 有 $Ax$，不能求解

---
### 问题(6)

$$
\boxed{
\begin{aligned}
\min_{x,z}\quad &f(x)+g(z)\\
\text{s.t.}\quad &Ax+Bz=b.
\end{aligned}
}
$$


**DR 算法：**

$$
\begin{aligned}
\omega &= \frac12\omega+\frac12F_{cfg}\omega
\end{aligned}
$$


作凸组合：

$$
\begin{aligned}
\omega^{k+1} &= (1-\alpha)\omega^k + \alpha F_{cfg}\omega^k \\
\end{aligned}
$$


由DR算法定义$G_{cfg}= \frac12I+\frac12F_{cfg}$

$$
\begin{aligned}
    &\therefore F_{cfg}=2G_{cfg}-I
\end{aligned}
$$

$$
\begin{aligned}
\therefore \quad \omega^{k+1} &= (1-\alpha)\omega^k + \alpha (2G_{cfg}\omega^k-\omega^k) \\
&= (1-2\alpha)\omega^k + 2\alpha G_{cfg}\omega^k
\end{aligned}
$$


$$
\begin{aligned}\text{令}\quad
2\alpha&=\rho
\end{aligned}
$$


$$
\boxed{
\omega^{k+1} = (1-\rho)\omega^k + \rho G_{cfg}\omega^k
}
$$


即为 1992 Eckstein-Bertsekas论文所写

---

### 问题(6) 对偶问题

$$
\boxed{
\begin{aligned}
\min_{x,z}\quad &f(x)+g(z)\\
\text{s.t.}\quad &Ax+Bz=b.
\end{aligned}
}
$$



$$
\begin{aligned}
&\max_y\min_{x,z} \, L(x,z;y)\\
=&\max_y \min_{x,z}
\left\{
f(x)+g(z) + \langle y,Ax+Bz-b\rangle \right\} \\
=& \max_y -
\left\{
-\min_x \{ f(x)+y^\top Ax \} - \min_z \{g(z)+y^\top Bz-y^\top b \} \right\}
\end{aligned}
$$


$$
\begin{aligned}\text{令}\quad
d_1(y) &= -\min_x
\left\{
f(x)+y^\top Ax \right\}\\
d_2(y) &= -\min_z
\left\{
g(z)+y^\top Bz-y^\top b \right\}
\end{aligned}
$$


$$
\therefore
\boxed{
\min_y
\left\{
d_1(y)+d_2(y) \right\}
}
$$


**用上述凸组合迭代：**

$$
\boxed{
\begin{aligned}
\omega^{k+1} &= (1-\alpha)\omega^k + \alpha F_{cd_1d_2}\omega^k \\
&= (1-\alpha)\omega^k + \alpha \operatorname{Ref}_{cd_2} \operatorname{Ref}_{cd_1}\omega^k \\
&= (1-\alpha)\omega^k + \alpha (2\operatorname{prox}_{cd_2}-I) (2\operatorname{prox}_{cd_1}-I)\omega^k \\
y^{k+1} &= \operatorname{prox}_{cd_1}\omega^{k+1}
\end{aligned}
}
$$


反射近端算子（reflected proximal operator）。

---

<!-- 原图 4 -->

**设计成分步求解**

$$
\boxed{
\left\{
\begin{aligned}
\text{①}\quad \omega^{k+\frac12} &= \operatorname{Relf}_{cd_1}\omega^k \\
\text{②}\quad \widetilde \omega^{k+1} &= \operatorname{Relf}_{cd_2}\omega^{k+\frac12} \\
\text{③}\quad \omega^{k+1} &= (1-\alpha)\omega^k + \alpha\widetilde \omega^{k+1} \\
\text{④}\quad y^{k+1} &= \operatorname{prox}_{cd_1}\omega^{k+1}
\end{aligned}
\right.
}
$$


$$
\begin{aligned}\text{①-③是将}
&\omega^k\longrightarrow \omega^{k+1}
\end{aligned}
$$


> 思路：迭代式消掉 $\omega$。

---

**① 求 $\omega^{k+\frac12}$**

$$
\begin{aligned}
\omega^{k+\frac12} &= 2\operatorname{prox}_{cd_1}\omega^k-\omega^k\\
&= 2y^k-\omega^k
\end{aligned}
$$


$$
\begin{aligned}
&y^k = \operatorname{prox}_{cd_1}\omega^k \\
&\therefore 0 \in \partial cd_1(y^k) + y^k-\omega^k \\
&\therefore \omega^k-y^k \in \partial(cd_1)(y^k)
\end{aligned}
$$


$$
\begin{aligned}
\because \quad d_1(y) &= -\min_x
\left\{
f(x)+y^\top Ax \right\}\\
\therefore \quad \text{固定$y^k$} \qquad x^k &= \arg\min_x
\left\{
f(x)+(y^k)^\top Ax \right\}
\end{aligned}
$$



代入 $x^k$：

$$
\begin{aligned}
d_1(y) &= -f(x^k)-y^\top Ax^k
\end{aligned}
$$


对$y$次梯度：

$$
\begin{aligned}
-Ax^k &\in \partial d_1(y^k) 
\iff -cAx^k \in \partial(cd_1)(y^k) \\
&\therefore y^k-\omega^k = cAx^k
\end{aligned}
$$


$$
\therefore
\begin{aligned}
\omega^{k+\frac12} &= 2y^k-\omega^k\\
&= y^k+(y^k-\omega^k)\\
&= y^k+cAx^k
\end{aligned}
$$


$$
\boxed{
\omega^{k+\frac12} = y^k+cAx^k
}
$$


---

**② 求 $\widetilde \omega^{k+1}$**

$$
\begin{aligned}
x^k &= \arg\min_x
\left\{
f(x)+(y^k)^\top Ax \right\}
\end{aligned}
$$


$$
\begin{aligned}
&\iff 0 \in \partial f(x^k) + A^\top y^k
\end{aligned}
$$


又由 ① 中$y^k = \omega^k+cAx^k$

$$
\begin{aligned}
&\therefore 0 \in \partial f(x^k) + A^\top (\omega^k+cAx^k)
\end{aligned}
$$


$$
\begin{aligned}
&\iff x^k = \arg\min_x
\left\{
f(x) + \langle \omega^k,Ax\rangle + \frac c2\|Ax\|_2^2 \right\}
\end{aligned}
$$


> 不能代入 $\arg\min$ 式子中，$x^k$ 与 $x$ 无法等价。  

> 下与①思路完全一致。

$$
\begin{aligned}\text{令}\quad
y^{k+\frac12} &= \operatorname{prox}_{cd_2} \omega^{k+\frac12} \\
&\therefore 0 \in \partial(cd_2) \left( y^{k+\frac12} \right) + y^{k+\frac12} - \omega^{k+\frac12} \\
&\therefore \omega^{k+\frac12} - y^{k+\frac12} \in \partial(cd_2) \left( y^{k+\frac12} \right)
\end{aligned}
$$


$$
\begin{aligned}
\because \quad
d_2(y) &= -\min_z
\left\{
g(z)+y^\top Bz-y^\top b \right\}
\end{aligned}
$$


$$
\begin{aligned}\therefore\text{固定$y^{k+\frac{1}{2}}$}\qquad
z^{k+1} &= \arg\min_z
\left\{
g(z) + \left(y^{k+\frac12}\right)^\top (Bz-b) \right\}
\end{aligned}
$$


代入 $z^{k+1}$：

$$
\begin{aligned}
d_2(y) &= -g(z^{k+1}) - y^\top(Bz^{k+1}-b) \\
&\therefore c(b-Bz^{k+1}) \in \partial cd_2 \left( y^{k+\frac12} \right) \\
&\therefore y^{k+\frac12} - \omega^{k+\frac12} = c(Bz^{k+1}-b)
\end{aligned}
$$


$$
\begin{aligned}
\widetilde \omega^{k+1} &= (2\operatorname{prox}_{cd_2}-I) \omega^{k+\frac12} \\
&= 2y^{k+\frac12} - \omega^{k+\frac12} \\
&= y^{k+\frac12} + c(Bz^{k+1}-b)
\end{aligned}
$$


---


**③ 求 $z^{k+1}$ 和 $\omega^{k+1}$**

$$
\begin{aligned}
z^{k+1} &= \arg\min_z
\left\{
g(z) + \left\langle y^{k+\frac12}, Bz-b \right\rangle \right\}
\end{aligned}
$$


对 $z$ 求次梯度：

$$
\begin{aligned}
0 &\in \partial g(z) + B^\top y^{k+\frac12}
\end{aligned}
$$




由 ② 中$y^{k+\frac12} = \omega^{k+\frac12} + c(Bz^{k+1}-b)$，带入$y^{k+\frac12}$可得


$$
\begin{aligned}
0 &\in \partial g(z) + \langle B,\omega^{k+\frac12}\rangle + c\langle B,Bz^{k+1}-b\rangle
\end{aligned}
$$


$$
\begin{aligned}
&\iff z^{k+1} = \arg\min_z
\left\{
g(z) + \left\langle \omega^{k+\frac12},Bz-b \right\rangle + \frac c2 \|Bz-b\|_2^2 \right\}
\end{aligned}
$$

> 上述与②思想一致。

由 ① 中 $\omega^{k+\frac12} = y^k+cAx^k$

$$
\begin{aligned}
\therefore y^{k+\frac12} &= y^k +C(Ax^k+Bz^{k+1}-b)\\
\therefore z^{k+1} &= \arg\min_z \left\{g(z) + \langle y^k+cAx^k,Bz-b\rangle
+ \frac c2 \|Bz-b\|_2^2 \right\}\\
z^{k+1} &= \arg\min_z\left\{
g(z) + \langle y^k,Bz-b\rangle + \frac c2 \|Ax^k+Bz-b\|_2^2 \right\}
\end{aligned}
$$


由 ① 中 $\omega^k = y^k-cAx^k$，② 中$\widetilde \omega^{k+1} = y^{k+\frac12} + c(Bz^{k+1}-b)$

$$
\begin{aligned}
\omega^{k+1} &= (1-\alpha)\omega^k + \alpha\widetilde \omega^{k+1} \\
&= (1-\alpha) (y^k-cAx^k) + \alpha \left[ y^k + c(Ax^k+Bz^{k+1}-b) + c(Bz^{k+1}-b) \right] \\
&= y^k + (2\alpha-1)cAx^k + 2\alpha c(Bz^{k+1}-b)
\end{aligned}
$$


---

**④ 求 $y^{k+1}$ 和 $x^{k+1}$**

$$
\begin{aligned}
y^{k+1} &= \omega^{k+1} + cAx^{k+1} \\
&= y^k + (2\alpha-1)cAx^k + 2\alpha c(Bz^{k+1}-b) + cAx^{k+1}
\end{aligned}
$$


$$
\begin{aligned}\because
x^{k+1} &= \arg\min_x
\left\{
f(x) + \langle y^{k+1},Ax\rangle \right\}
\end{aligned}
$$


对 $x$ 求次梯度：

$$
\begin{aligned}
0 &\in \partial f(x^{k+1}) + \langle y^{k+1},A\rangle
\end{aligned}
$$


把 $y^{k+1}$ 代入：

$$
\begin{aligned}
0\in\;& \partial f(x^{k+1}) + \langle y^k,A\rangle + (2\alpha-1)c \langle Ax^k,A\rangle + 2\alpha c \langle Bz^{k+1}-b,A\rangle + c \langle Ax^{k+1},A\rangle
\end{aligned}
$$


$$
\begin{aligned}
\iff\quad x^{k+1}
&= \arg\min_x \big\{
f(x)+\langle y^k,Ax\rangle
+(2\alpha-1)c\langle Ax^k,Ax\rangle\\
&\phantom{=\arg\min_x \big\{}
+2\alpha c\langle Bz^{k+1}-b,Ax\rangle
+\frac c2\|Ax\|_2^2 \big\}\\
x^{k+1} &= \arg\min_x
\left\{
f(x) + \langle y^k,Ax\rangle + \frac c2 \left\| Ax + (2\alpha-1)Ax^k + 2\alpha(Bz^{k+1}-b) \right\|_2^2 \right\}
\end{aligned}
$$


---

**综上**

$$
\boxed{
\left\{
\begin{aligned}
z^{k+1} &= \arg\min_z
\left\{
g(z) + \langle y^k,Bz-b\rangle + \frac c2 \|Ax^k+Bz-b\|_2^2 \right\} \\[2mm]
x^{k+1} &= \arg\min_x
\left\{
f(x) + \langle y^k,Ax\rangle + \frac c2 \left\| Ax + (2\alpha-1)Ax^k + 2\alpha(Bz^{k+1}-b) \right\|_2^2 \right\} \\[2mm]
y^{k+1} &= y^k + (2\alpha-1)cAx^k + 2\alpha c(Bz^{k+1}-b) + cAx^{k+1}
\end{aligned}
\right.
}
$$


---
由 2018 Wu-Xiao-Wang 论文

$$
\begin{aligned}
\omega
&= (1-\alpha)\omega+\alpha F_{cfg}\omega
&& \alpha\in(0,1)\\
&= (1-\alpha)\omega+\alpha(2G_{cfg}-I)\omega\\
&= (1-\alpha)\omega+2\alpha G_{cfg}\omega-\alpha\omega\\
&= (1-2\alpha)\omega+2\alpha G_{cfg}\omega
\end{aligned}
$$

其中$F_{cfg}=\operatorname{Ref_{cg}}  \operatorname{Ref_{cf}}$  $\qquad G_{cfg}=\frac{1}{2}(I+F_{cfg})$

---

**(1) 取 $\alpha=\frac12$， $\omega= \frac12 \omega+\frac12a F_{cfg}\omega$ ,即为DRS**

$$
\boxed{
\left\{
\begin{aligned}
z^{k+1} &= \arg\min_z
\left\{
g(z) + \langle y^k,Bz-b\rangle + \frac c2 \|Ax^k+Bz-b\|_2^2 \right\} \\[2mm]
x^{k+1} &= \arg\min_x
\left\{
f(x) + \langle y^k,Ax\rangle + \frac c2 \|Ax+Bz^{k+1}-b\|_2^2 \right\} \\[2mm]
y^{k+1} &= y^k + c(Ax^{k+1}+Bz^{k+1}-b)
\end{aligned}
\right.
}
$$


$$
\begin{aligned}
y^{k+1} \text{ 加上步长 } \tau&\in \left( 0,\frac{1+\sqrt5}{2} \right) \text{，即为 ADMM}
\end{aligned}
$$


---

**(2)**
定义 $y^{k+\frac12}= y^k + c(Ax^k+Bz^{k+1}-b)$ 带入迭代式


$$
\left\{
\begin{aligned}
z^{k+1} &= \arg\min_z
\left\{
g(z) + \langle y^k,Bz\rangle + \frac c2 \|Ax^k+Bz-b\|_2^2 \right\} \\[2mm]
y^{k+\frac12} &= y^k + c(Ax^k+Bz^{k+1}-b) \\[2mm]
x^{k+1} &= \arg\min_x
\left\{
f(x) + \langle y^k,Ax\rangle + \frac c2 \left\| Ax + (2\alpha-1)Ax^k + 2\alpha(Bz^{k+1}-b) \right\|_2^2 \right\}\\
&= \arg\min_x \big\{
f(x)+\langle y^{k+\frac12},Ax\rangle\\
&\phantom{=\arg\min_x \big\{}
+\frac c2\left\|
Ax+2(\alpha-1)Ax^k
+(2\alpha-1)(Bz^{k+1}-b)
\right\|_2^2 \big\}\\[2mm]
&= \arg\min_x
\left\{f(x) + \langle y^{k+\frac12},Ax\rangle + \frac c2 \left\| Ax + 2(\alpha-1)Ax^k + (2\alpha-1)(Bz^{k+1}-b) \right\|_2^2 \right\}\\
y^{k+1} &= y^k + (2\alpha-1)cAx^k + 2\alpha c(Bz^{k+1}-b) + cAx^{k+1} \\
&= y^{k+\frac12} -c(Ax^k+Bz^{k+1}-b)  + (2\alpha-1)cAx^k + 2\alpha c(Bz^{k+1}-b) + cAx^{k+1} \\
&= y^{k+\frac12} + c \left[ Ax^{k+1} + 2(\alpha-1)Ax^k + (2\alpha-1)(Bz^{k+1}-b) \right]
\end{aligned}
\right.
$$



**取 $\alpha=1$，$\omega= F_{cfg}\omega$， 即 PRS**

$$
\boxed{
\left\{
\begin{aligned}
z^{k+1} &= \arg\min_z
\left\{
g(z) + \langle y^k,Bz\rangle + \frac c2 \|Ax^k+Bz-b\|_2^2 \right\} \\[2mm]
y^{k+\frac12} &= y^k + c(Ax^k+Bz^{k+1}-b) \\[2mm]
x^{k+1} &= \arg\min_x
\left\{
f(x) + \langle y^{k+\frac12},Ax\rangle + \frac c2 \|Ax+Bz^{k+1}-b\|_2^2 \right\} \\[2mm]
y^{k+1} &= y^{k+\frac12} + c(Ax^{k+1}+Bz^{k+1}-b)
\end{aligned}
\right.
}
$$

Symmetric ADMM （对称 ADMM）

---

<!-- 原图 7 -->

**(3) 取 $2\alpha=\rho$，$\omega= (1-\rho)\omega+\rho G_{cfg}\omega$， 即 1992 Eckstein-Bertsekas 论文**

Generalized ADMM （广义 ADMM）

$$
\boxed{
\left\{
\begin{aligned}
z^{k+1} &= \arg\min_z
\left\{
g(z) + \langle y^k,Bz\rangle + \frac c2 \|Ax^k+Bz-b\|_2^2 \right\} \\[2mm]
x^{k+1} &= \arg\min_x
\left\{
f(x) + \langle y^k,Ax\rangle + \frac c2 \left\| Ax + (\rho-1)Ax^k + \rho(Bz^{k+1}-b) \right\|_2^2 \right\} \\[2mm]
y^{k+1} &= y^k + c \left[ Ax^{k+1} + (\rho-1)Ax^k + \rho(Bz^{k+1}-b) \right]
\end{aligned}
\right.
}
$$


$$
\begin{aligned}
\rho&=1 \iff \mathrm{ADMM}
\end{aligned}
$$


---
# ADMM(Alternating Deriction Method of Multipliers)

**模型：**
* Consider the convex optimization problem with separable structure:
  
$$
\boxed{
\begin{aligned}
\min_{x,y} \quad & f(x) + g(y)\\
\text{s.t.} \quad & Ax+By=C
\end{aligned}
}
$$


where $f$ and $g$ are closed proper convex function, $A, B$ are linear operators.

> 注：$\lambda^k$: lagrange multiplier，$\rho$: penalty parameter    
>
The augmented Lagrange Function: $L_\rho(x, y; \lambda) = f(x) + g(y) - \langle \lambda, Ax+By-C \rangle + \frac{\rho}{2}\|Ax+By-C\|^2$

----

## Proximal  ADMM

  $$
  \begin{cases} x^{k+1} = \arg\min_x L_\rho(x, y^k; z^k) + \frac{1}{2} \|x - x^k\|_S^2 \\
  y^{k+1} = \arg\min_y L_\rho(x^{k+1}, y; \lambda^k) + \frac{1}{2} \|y - y^k\|_T^2 \\ 
  \lambda ^{k+1} = \lambda^k - \tau \rho (Ax^{k+1} + By^{k+1} -C) \end{cases}
  $$


  where $\tau \in (0, \frac{1+\sqrt{5}}{2})$, $S$ and $T$ are self-adjoint positive semidefinite linear operators.
  
## Proximal Generalized ADMM


$$
\begin{cases}
x^k = \arg\min_x \left\{ L_\rho(x, \tilde{y}^k; \tilde{\lambda}^k) + \frac{1}{2}\|x - \tilde{x}^k\|_S^2 \right\} \\ 
\tilde{\lambda}^k = \tilde{\lambda}^k - \rho(Ax^k + B\tilde{y}^k - c) \\ 
y^k = \arg\min_y \left\{ L_\rho(x^k, y; \tilde{\lambda}^k) + \frac{1}{2}\|y - \tilde{y}^k\|_T^2 \right\} \\ \tilde{w}^{k+1} = \tilde{w}^k + \sigma (w^k - \tilde{w}^k) \end{cases}
$$


the initial point $\tilde{w}^0 = (\tilde{x}^0, \tilde{y}^0, \tilde{\lambda}^0) \in \text{dom} f \times \text{dom} g \times \Lambda \quad \sigma \in (0, 2)$

* 上一轮留下状态 $\tilde{w}^k = (\tilde{x}^k, \tilde{y}^k, \tilde{\lambda}^k)$，需计算预测值 $w^k = (x^k, y^k, \lambda^k)$

----
## 所用技巧

### $x^{k+1}$ 一次项合并到二次项

$$
\boxed{
\begin{aligned}
\min_{x,y} \quad & f(x) + g(y)\\
\text{s.t.} \quad & Ax+By=C
\end{aligned}
}
$$


$$
\begin{aligned}
L &= f(x) + g(y) + \langle \lambda^k, Ax + By - c \rangle \\
L_\rho &= f(x) + g(y) + \langle \lambda^k, Ax + By - c \rangle + \frac{\rho}{2} \|Ax + By - c\|_2^2 \\
x^{k+1} &= \arg\min_x \left\{ L_\rho \right\} \\
&= \arg\min_x \left\{ f(x) + \langle \lambda^k, Ax + By^k - c \rangle + \frac{\rho}{2} \|Ax + By^k - c\|_2^2 \right\}
\end{aligned}
$$


> 补充：$ax^2 + bx + c = a(x + \frac{b}{2a})^2 + \dots$

$$
\begin{aligned}
\phantom{x^{k+1}} &= \arg\min_x \left\{ f(x) + \frac{\rho}{2} \left\|Ax + By^k - c + \frac{\lambda^k}{\rho}\right\|_2^2 \right\}
\end{aligned}
$$


---




### 迭代项 $x^{k+1}$ 二次项 A, B 不为 I（单位阵 ）时如何化为 I

$$
\begin{aligned}
   x^{k+1} &= f(x) + \langle \lambda^k, Ax + By^k - c \rangle + \frac{\rho}{2} \|Ax + By^k - c\|_2^2 + \frac{1}{2} \|x - x^k\|_S^2 \\
 &= f(x) + \frac{\rho}{2} \left\|Ax + By^k - c + \frac{\lambda^k}{\rho}\right\|_2^2 + \frac{1}{2} \|x - x^k\|_S^2
\end{aligned}
$$


令 $By^k - c + \frac{\lambda^k}{\rho} = D$

$$
= f(x) + \frac{\rho}{2} \|Ax + D\|_2^2 + \frac{1}{2} \|x - x^k\|_S^2
$$


展开可知 $x$ 二次项系数为 $\frac{1}{2} (\rho A^T A + S)$
令 $\rho A^T A + S = \rho I$ 即可化为 $I$

**验证：**

$$
\begin{aligned}
   x^{k+1} &= f(x) + \frac{\rho}{2} \|Ax + D\|_2^2 + \frac{1}{2} (x - x^k)^T S (x - x^k) \\
 &= f(x) + \frac{\rho}{2} (x^T A^T A x + 2D^T A x + D^T D) + \frac{1}{2} x^T S x - x^T S x^k
\end{aligned}
$$


$x$ 二次项系数为 $\frac{1}{2} x^T (\rho A^T A + S) x$
代入有 $\frac{\rho}{2} x^T I x$

---

### p范数的对偶范数为q范数

对偶范数：$\|y\|_* = \sup_{\|x\|_p \le 1} \{y^T x\}$

由 Hölder 不等式：$p, q > 1$, $\frac{1}{p} + \frac{1}{q} = 1$，对 $\forall x, y \in \mathbb{R}^n$ 有

$$
\left| \sum_{i=1}^n x_i y_i \right| \le \left( \sum_{i=1}^n |x_i|^p \right)^{\frac{1}{p}} \left( \sum_{i=1}^n |y_i|^q \right)^{\frac{1}{q}}
$$


即：$|y^T x| \le \|x\|_p \|y\|_q$

$$
\therefore |y^T x| \le \|x\|_p \|y\|_q \le \|y\|_q \implies \sup_{\|x\|_p \le 1} \{y^T x\} \le \|y\|_q
$$


设 $y \ne 0$，取分量 $x_i = \frac{\text{sgn}(y_i) |y_i|^{q-1}}{\|y\|_q^{q-1}}$
> 注：$x_i$取值由 $\max_{x_i} \sum y_i x_i \quad \text{s.t.} \sum |x_i|^p = 1$ 得出

$$
|x_i|^p = \frac{|y_i|^{p(q-1)}}{\|y\|_q^{p(q-1)}} = \frac{|y_i|^q}{\|y\|_q^q}
$$


> 注：由 $\frac{1}{p} + \frac{1}{q} = 1$ 推出 $\implies q = p(q-1)$

$$
\|x\|_p = \left( \sum_{i=1}^n |x_i|^p \right)^{\frac{1}{p}} = \left( \frac{\sum |y_i|^q}{\|y\|_q^q} \right)^{\frac{1}{p}} = \left( \frac{\|y\|_q^q}{\|y\|_q^q} \right)^{\frac{1}{p}} = 1
$$


> 注：$\text{sgn}(y_i) y_i = |y_i|$

$$
y^T x = \sum_{i=1}^n x_i y_i = \sum_{i=1}^n \frac{\text{sgn}(y_i) |y_i|^{q-1}}{\|y\|_q^{q-1}} y_i = \sum_{i=1}^n \frac{|y_i|^q}{\|y\|_q^{q-1}} = \frac{\|y\|_q^q}{\|y\|_q^{q-1}} = \|y\|_q
$$


$$
\therefore \sup_{\|x\|_p \le 1} \{y^T x\} \ge \|y\|_q
$$


综上：

$$
\|y\|_* = \sup_{\|x\|_p \le 1} \{y^T x\} = \|y\|_q
$$


### Moreau Equation

---

$$
\mathrm{prox}_f^\tau(x) + \tau \mathrm{prox}_{f^*}^{\frac{1}{\tau}}\left(\frac{x}{\tau}\right) = x
$$


**Proof:**

令 $z = \mathrm{prox}_f^\tau(x) = \arg\min_y \left\{ f(y) + \frac{1}{2\tau} \|y - x\|^2 \right\}$
可知 $0\in$ z的次梯度  即：

$$
0 \in \partial f(z) + \frac{1}{\tau} (z - x)
$$

$$
\frac{x - z}{\tau} \in \partial f(z) \xrightarrow{\text{定理23.5推论}} z \in \partial f^*\left(\frac{x - z}{\tau}\right)
$$


$$
x \in \partial f^*\left(\frac{x - z}{\tau}\right) + x - z
$$


$$
0 \in \partial f^*\left(\frac{x - z}{\tau}\right) + \tau \left(\frac{x - z}{\tau} - \frac{x}{\tau}\right)
$$


$$
\Downarrow
$$


$$
\frac{x - z}{\tau} = \mathrm{prox}_{f^*}^{\frac{1}{\tau}}\left(\frac{x}{\tau}\right)
$$


$$
x = \tau \mathrm{prox}_{f^*}^{\frac{1}{\tau}}\left(\frac{x}{\tau}\right) + z
$$


$$
= \mathrm{prox}_f^\tau(x) + \tau \mathrm{prox}_{f^*}^{\frac{1}{\tau}}\left(\frac{x}{\tau}\right)
$$


---

令 $\tau = 1$，$f(x) = \|x\|_\infty$，用 $l_1$ 范数求范数偶为 $\infty$ 范数

$$
\therefore \mathrm{prox}_{\|\cdot\|_\infty}(x) = x - \mathrm{prox}_{\|\cdot\|_1}(x)
$$


$$
\therefore \left( \mathrm{prox}_{\|\cdot\|_\infty}(x) \right)_i = x_i - \mathrm{sgn}(x_i) \max\{|x_i| - 1, 0\}
$$


## 对偶

### 通过共轭函数将原问题化为对偶问题，再化为原问题

**共轭函数定义：**

$$
f^*(y) = \sup_{x \in \operatorname{dom} f} \left(y^T x - f(x) \right)
$$


**原问题模型：**

$$
\boxed{
\begin{aligned}
\min_{x,y} \quad & f(x) + g(y)\\
\text{s.t.} \quad & Ax+By=C
\end{aligned}
}
$$


$$
\begin{aligned}
&\text{设}\\
& A \in \mathbb{R}^{m \times n},\quad B \in \mathbb{R}^{m \times p} \\
& x \in \mathbb{R}^{n},\quad y \in \mathbb{R}^{p} \\
& C,\lambda \in \mathbb{R}^{n}
\end{aligned}
$$


$$
L(x,y;\lambda)=f(x)+g(y)-\langle\lambda,Ax+By-C \rangle
$$


$$
\begin{aligned}
& \max_\lambda \min_{x,y}   && L(x,y;\lambda) \\
= & \max_\lambda \min_{x,y} && \{ f(x)+g(y)-\langle\lambda,Ax+By-C \rangle \} \\
= & \max_\lambda \min_{x,y} && \{ f(x)-\lambda^TAx+g(y)-\lambda^TBy+\lambda^TC \} \\
= & \max_\lambda             && \{\min_x \{f(x)-\lambda^TAx\}+\min_y \{g(y)-\lambda^TBy\}+\lambda^TC \} \\
= & \max_\lambda             && \{-f^*(A^T\lambda)-g^*(B^T\lambda)+\lambda^TC \} \\
\Leftrightarrow\ & \min_\lambda && \{f^*(A^T\lambda)g^*(B^T\lambda)-\lambda^TC \}
\end{aligned}
$$


$$
\Updownarrow
$$


**对偶问题模型：**

$$
\boxed{
\begin{aligned}
\min_{u,v,\lambda} \quad & f^*(u) + g^*(v)\\
\text{s.t.} \quad & A^T\lambda=u\\
\quad & B^T\lambda=v
\end{aligned}
}
$$


$$
L(u,v,\lambda;x,y)=f^*(u)+g^*(v)-\lambda^TC-\langle x,A^T\lambda-u \rangle-\langle y,B^T\lambda-v \rangle
$$


$$
\begin{aligned}
& \max_{x,y} \min_{u,v,\lambda}   && L(u,v,\lambda;x,y) \\
= & \max_{x,y} \min_{u,v,\lambda} && \{ f^*(u)+g^*(v)-\lambda^TC-\langle x,A^T\lambda-u \rangle-\langle y,B^T\lambda-v \rangle\} \\
= & \max_{x,y} \min_{u,v,\lambda} && \{ f^*(u)+x^Tu+g^*(v)+y^Tv-\lambda^TC-\lambda^TAx-\lambda^TBy \} \\
= & \max_\lambda             && \{\min_u \{f^*(u)+x^Tu\}+\min_v \{g^*(v)+y^Tv\}-\min_\lambda \{ \langle\lambda,Ax+By+C \rangle \}\} \\
\text{令 } x=-x,\ y=-y: \quad\quad\quad\quad \\
= & \max_\lambda             && \{\min_u \{f^*(u)-x^Tu\}+\min_v \{g^*(v)-y^Tv\}-\min_\lambda \{ \langle\lambda,C -Ax-By\rangle \}\} \\
\Leftrightarrow \\
\end{aligned}
$$


$$
\boxed{
\begin{aligned}
\max_{x,y} \quad & -f(x) - g(y)\\
\text{s.t.} \quad & Ax+By=C
\end{aligned}
}
$$


$$
\Updownarrow
$$


$$
\boxed{
\begin{aligned}
\min_{x,y} \quad & f(x) + g(y)\\
\text{s.t.} \quad & Ax+By=C
\end{aligned}
}
$$


---

#### 例0（最重要）

$$
\boxed{
  \begin{aligned}
\min \quad & \lambda \|x\|_1 + \frac{1}{2}\|y\|_2^2 \\
\text{s.t.} \quad & Ax - b = y
\end{aligned}
}
$$


* $A \in \mathbb{R}^{m \times n}, \lambda \in \mathbb{R}, x \in \mathbb{R}^n, b, y \in \mathbb{R}^m, p \in \mathbb{R}^m$


$$
L(x, y; \rho) = \lambda \|x\|_1 + \frac{1}{2}\|y\|_2^2 - \langle \rho, Ax - b - y \rangle
$$


$$
\begin{aligned}
& \max_\rho \min_{x,y} L(x, y; \rho) \\
= & \max_\rho \min_{x,y} \lambda \|x\|_1 + \frac{1}{2}\|y\|_2^2 - \langle \rho, Ax - b - y \rangle \\
= & \max_\rho \left\{ \min_x \{ \lambda \|x\|_1 - \langle \rho, Ax \rangle \} + \min_y \{ \frac{1}{2}\|y\|_2^2 + \langle \rho, y \rangle \} + \langle \rho, b \rangle \right\} \\
\Rightarrow & \max_\rho \left\{ -f^*_{\lambda\|\cdot\|_1}(A^T \rho) - f^*_{\frac{1}{2}\|\cdot\|_2^2}(-\rho) + \langle \rho, b \rangle \right\} \\
\Rightarrow & \min_\rho \left\{ \delta_{\mathcal{B}_\infty^{(\lambda)}}(A^T \rho) + \frac{1}{2}\|-\rho\|_2^2 - \langle \rho, b \rangle \right\} \\
\Rightarrow & \min_\rho \left\{ \delta_{\mathcal{B}_\infty^{(\lambda)}}(A^T \rho) + \frac{1}{2}\|\rho\|_2^2 - \langle \rho, b \rangle \right\}
\end{aligned}
$$

>注（共轭函数计算）：
>$f^*_{\lambda\|\cdot\|_1}(A^T \rho)$由1范数的共轭函数计算得到
>$f^*_{\frac{1}{2}\|\cdot\|_2^2}(-\rho)$由2范数平方的共轭函数计算得到
>$\|-\rho\|_2^2$由2范数对称性可化为$\|\rho\|_2^2$

$$
\Downarrow
$$


$$
\boxed{
\begin{aligned}
\min_{\rho, z} \quad & \delta_{\mathcal{B}_\infty^{(\lambda)}}(z) + \frac{1}{2}\|\rho\|_2^2 - \langle \rho, b \rangle \\
\text{s.t.} \quad & A^T \rho = z
\end{aligned}
}
$$


* $\rho, b \in \mathbb{R}^m, A \in \mathbb{R}^{m \times n}, z \in \mathbb{R}^n$

$$
L(\rho, z; x) = \delta_{\mathcal{B}_\infty^{(\lambda)}}(z) + \frac{1}{2}\|\rho\|_2^2 - \langle \rho, b \rangle - \langle x, z - A^T \rho \rangle
$$


$$
\begin{aligned}
& \max_x \min_{\rho,z} L(\rho, z; x) \\
= & \max_x \min_{\rho,z} \left\{ \delta_{\mathcal{B}_\infty^{(\lambda)}}(z) + \frac{1}{2}\|\rho\|_2^2 - \langle \rho, b \rangle - \langle x, z - A^T \rho \rangle \right\} \\
= & \max_x \left\{ \min_\rho \left\{ \frac{1}{2}\|\rho\|_2^2 - \langle \rho, b \rangle + \langle x, A^T \rho \rangle \right\} + \min_z \{ \delta_{\mathcal{B}_\infty^{(\lambda)}}(z) - \langle x, z \rangle \} \right\} \\
= & \max_x \left\{ \min_\rho \left\{ \frac{1}{2}\|\rho\|_2^2 + \langle Ax - b, \rho \rangle \right\} + \min_z \{ \delta_{\mathcal{B}_\infty^{(\lambda)}}(z) - \langle x, z \rangle \} \right\} \\
\Rightarrow & \max_x \left\{ -f^*_{\frac{1}{2}\|\cdot\|_2^2}(-(Ax-b)) - f^*_{\delta_{\mathcal{B}_\infty^{(\lambda)}}}(x) \right\} \\
\Rightarrow & \min_x \left\{ f^*_{\frac{1}{2}\|\cdot\|_2^2}(-(Ax-b)) + f^*_{\delta_{\mathcal{B}_\infty^{(\lambda)}}}(x) \right\} \\
\Rightarrow & \min_x \left\{ \frac{1}{2}\|Ax - b\|_2^2 + \lambda \|x\|_1 \right\}
\end{aligned}
$$


$$
\Downarrow
$$


$$
\begin{aligned}
\min_x \quad & \left\{ \lambda \|x\|_1 + \frac{1}{2}\|y\|_2^2 \right\} \\
\text{s.t.} \quad & Ax - b = y
\end{aligned}
$$


---
#### 例 1

**原问题 (P)：**

$$
\boxed{
  \begin{aligned}
  \min_{x,y} \quad & \|x\|_1 + \frac{\eta }{2}\|y\|_2^2\\
  \text{s.t.}\quad & Ax - b =y
  \end{aligned}
}
$$



$A \in \mathbb{R}^{m \times n}$
$x \in \mathbb{R}^n$
$\lambda, b, y \in \mathbb{R}^m$  
$f^*(y) = \sup_x \{y^Tx - f(x)\} = -\inf_x \{f(x) - y^Tx\}$

$$
\begin{aligned}
& \max_\lambda \min_{x,y} \quad L(x,y;\lambda) \\
=& \max_\lambda \min_{x,y} \left\{ \|x\|_1 + \frac{\eta}{2}\|y\|_2^2 - \langle \lambda, Ax - b - y \rangle \right\} \\
=& \max_\lambda \min_{x,y} \left\{ \|x\|_1 - \lambda^T Ax + \frac{\eta}{2}\|y\|_2^2 + \lambda^T y + \lambda^T b \right\} \\
=& \max_\lambda \left\{ \min_x \{ \|x\|_1 - \lambda^T Ax \} + \min_y \left\{ \frac{\eta}{2}\|y\|_2^2 + \lambda^T y \right\} + \lambda^T b \right\} \\
\Rightarrow & \max_\lambda \left\{ -f^*(A^T\lambda) - g^*_{\frac{\eta}{2}\|\cdot\|_2^2}(-\lambda) + \lambda^T b \right\} \\
\Rightarrow& \min_\lambda \left\{ f^*(A^T\lambda) + g^*_{\frac{\eta}{2}\|\cdot\|_2^2}(-\lambda) - \lambda^T b \right\}
\end{aligned}
$$


>注（共轭函数计算）：
>   $f^*(A^T\lambda) = \delta_{\mathcal{B}_\infty^{(1)}}(A^T \lambda)$   
   $g^*_{\frac{\eta}{2}\|\cdot\|_2^2}(x) = \sup_y \left\{ x^Ty - \frac{\eta}{2}\|y\|_2^2 \right\}$  
    $\because x^Ty - \frac{\eta}{2}\|y\|_2^2$ 为关于 $y$ 的凹函数  
    $\therefore$ 求上界，只需梯度为 $0$  
    $\therefore x = \eta y \implies y^* = \frac{x}{\eta}$  
    $\therefore g^*_{\frac{\eta}{2}\|\cdot\|_2^2}(x) = \frac{1}{\eta}\|x\|_2^2 - \frac{1}{2\eta}\|x\|_2^2 = \frac{1}{2\eta}\|x\|_2^2$

代回原式：

$$
\therefore \Rightarrow \min_\lambda \left\{ \delta_{\mathcal{B}_\infty^{(1)}}(A^T \lambda) + \frac{1}{2\eta}\|-\lambda\|_2^2 - \lambda^T b \right\}
$$

由2范数的对称性，$\|-\lambda\|_2^2 = \|\lambda\|_2^2$

$$
\therefore = \min_\lambda \left\{ \delta_{\mathcal{B}_\infty^{(1)}}(A^T \lambda) + \frac{1}{2\eta}\|\lambda\|_2^2 - \lambda^T b \right\}
$$

**对偶问题 (D)：**

$$
\ 
\boxed{\begin{aligned}
\min_\lambda \quad & \frac{1}{2\eta}\|\lambda\|_2^2 - \lambda^T b \\
\text{s.t.} \quad & \|A^T\lambda\|_\infty \le 1
\end{aligned}}
$$




**对偶问题化回原问题:**

$$
\boxed{\begin{aligned}
\min_{\lambda,z} \quad & \delta_{\|z\|_\infty \le 1}(z) + \frac{1}{2\eta}\|\lambda\|_2^2 - \lambda^T b \\
\text{s.t.} \quad & A^T\lambda = z
\end{aligned}}
$$


$$
\tilde{L}(\lambda, z; x) = \delta_{\|z\|_\infty \le 1}(z) + \frac{1}{2\eta}\|\lambda\|_2^2 - \lambda^T b - \langle x, z - A^T\lambda \rangle
$$


$$
\begin{aligned}
& \max_x \min_{\lambda,z} \tilde{L}(\lambda, z; x) \\
=& \max_x \min_{\lambda,z} \left\{ \delta_{\|z\|_\infty \le 1}(z) + \frac{1}{2\eta}\|\lambda\|_2^2 - \lambda^T b - \langle x, z - A^T\lambda \rangle \right\} \\
=& \max_x \left\{ \min_\lambda \left\{ \frac{1}{2\eta}\|\lambda\|_2^2 - \lambda^T b + x^T A^T \lambda \right\} + \min_z \{ \delta_{\|z\|_\infty \le 1}(z) - x^T z \} \right\} \\
=& \max_x \left\{ \min_\lambda \left\{ \frac{1}{2\eta}\|\lambda\|_2^2 - (b - Ax)^T \lambda \right\} + \min_z \{ \delta_{\|z\|_\infty \le 1}(z) - x^T z \} \right\}
\end{aligned}
$$


>注（共轭函数计算）：
> 令 $m^*(b-Ax) = -\inf_\lambda \left\{ \frac{1}{2\eta}\|\lambda\|_2^2 - (b-Ax)^T\lambda \right\}$
与上述思想一致，可得 $m^*(b-Ax) = \frac{\eta}{2}\|b-Ax\|_2^2$

>令 $n^*(x) = -\inf_z \{ \delta_{\|z\|_\infty \le 1}(z) - x^Tz \} = \|x\|_1$

代回原式：

$$
\begin{aligned}
=& \max_x \{ -m^*(b-Ax) - n^*(x) \} \\
=& \max_x \left\{ -\frac{\eta}{2}\|b-Ax\|_2^2 - \|x\|_1 \right\} \\
=& \min_x \left\{ \|x\|_1 + \frac{\eta}{2}\|b-Ax\|_2^2 \right\}
\end{aligned}
$$


**还原为原问题：**

$$
\Rightarrow 
\boxed{\begin{aligned}
\min \quad & \|x\|_1 + \frac{\eta}{2}\|y\|_2^2 \\
\text{s.t.} \quad & Ax - b = y
\end{aligned}}
$$


---

#### 例 2

**原问题 (P)：**

$$
\boxed{\begin{aligned}
\min_{x,y} \quad & \|x\|_1^2 + \frac{\eta}{2}\|y\|_2 \\
\text{s.t.} \quad & Ax - b = y
\end{aligned}}
$$


$$
L(x, y; \lambda) = \|x\|_1^2 + \frac{\eta}{2}\|y\|_2 - \langle \lambda, Ax - b - y \rangle
$$



$$
\begin{aligned}
& \max_\lambda \min_{x,y} L(x, y; \lambda) \\
=& \max_\lambda \min_{x,y} \left\{ \|x\|_1^2 + \frac{\eta}{2}\|y\|_2 - \langle \lambda, Ax - b - y \rangle \right\} \\
=& \max_\lambda \left\{ \min_x \{ \|x\|_1^2 - \lambda^T Ax \} + \min_y \left\{ \frac{\eta}{2}\|y\|_2 + \lambda^T y \right\} + \lambda^T b \right\}
\end{aligned}
$$


>注：令 $f^*(A^T\lambda) = -\inf_x \{ \|x\|_1^2 - \lambda^T Ax \} = \frac{\|A^T\lambda\|_\infty^2}{4}$

>$g^*(-\lambda) = -\inf_y \left\{ \frac{\eta}{2}\|y\|_2 + \lambda^T y \right\} = \delta_{\|\cdot\|_2 \le \frac{\eta}{2}}(-\lambda) = \delta_{\|\cdot\|_2 \le \frac{\eta}{2}}(\lambda)$

$$
\begin{aligned}
\Rightarrow& \max_\lambda \left\{ -\frac{\|A^T\lambda\|_\infty^2}{4} - \delta_{\|\cdot\|_2 \le \frac{\eta}{2}}(\lambda) + \lambda^T b \right\} \\
\Rightarrow& \min_\lambda \left\{ \frac{\|A^T\lambda\|_\infty^2}{4} + \delta_{\|\lambda\|_2 \le \frac{\eta}{2}}(\lambda) - \lambda^T b \right\}
\end{aligned}
$$


**对偶问题化回原问题:**

$$
\boxed{\begin{aligned}
\min_{\lambda,z} \quad & \frac{\|z\|_\infty^2}{4} + \delta_{\|\lambda\|_2 \le \frac{\eta}{2}}(\lambda) - \lambda^T b \\
\text{s.t.} \quad & A^T\lambda = z
\end{aligned}}
$$

$$
\tilde{L}(z, \lambda; x) = \frac{\|z\|_\infty^2}{4} + \delta_{\|\lambda\|_2 \le \frac{\eta}{2}}(\lambda) - \lambda^T b - \langle x, z - A^T\lambda \rangle
$$


$$
\begin{aligned}
& \max_x \min_{\lambda,z} \tilde{L}(z, \lambda; x) \\
=& \max_x \left\{ \min_\lambda \{ \delta_{\|\lambda\|_2 \le \frac{\eta}{2}}(\lambda) - (b-Ax)^T\lambda \} + \min_z \left\{ \frac{\|z\|_\infty^2}{4} - x^T z \right\} \right\}
\end{aligned}
$$


>注：令 $m^*(b-Ax) = -\inf_\lambda \{ \delta_{\|\lambda\|_2 \le \frac{\eta}{2}}(\lambda) - (b-Ax)^T\lambda \} = \frac{\eta}{2}\|b-Ax\|_2$

>注：令 $n^*(x) = -\inf_z \left\{ \frac{\|z\|_\infty^2}{4} - x^T z \right\} = \|x\|_1^2$

$$
\begin{aligned}
=& \max_x \left\{ -\|x\|_1^2 - \frac{\eta}{2}\|b-Ax\|_2 \right\} \\
\Rightarrow& \min_x \left\{ \|x\|_1^2 + \frac{\eta}{2}\|Ax-b\|_2 \right\}
\end{aligned}
$$


**再次还原为原问题：**

$$
\Rightarrow 
\boxed{\begin{aligned}
\min_{x,y} \quad & \|x\|_1^2 + \frac{\eta}{2}\|y\|_2 \\
\text{s.t.} \quad & Ax - b = y
\end{aligned}}
$$


## KKT条件

## jacobi迭代法
