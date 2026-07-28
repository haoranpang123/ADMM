# Alternating Direction Method of Multipliers 所需知识点

- [Alternating Direction Method of Multipliers 所需知识点](#alternating-direction-method-of-multipliers-所需知识点)
  - [优化问题的定义](#优化问题的定义)
  - [凸优化问题定义：](#凸优化问题定义)
- [基础知识](#基础知识)
  - [仿射集，凸集，凸锥](#仿射集凸集凸锥)
  - [凸函数](#凸函数)
    - [保凸运算](#保凸运算)
  - [范数](#范数)
    - [向量范数](#向量范数)
    - [矩阵范数](#矩阵范数)
    - [范数求导](#范数求导)
      - [1，2，∞范数一次方求导](#12范数一次方求导)
      - [1，2，∞范数二次方求导](#12范数二次方求导)
    - [与内积，度量区别](#与内积度量区别)
  - [梯度](#梯度)
    - [与导数，次梯度，方向导数的区别](#与导数次梯度方向导数的区别)
  - [向量求导，矩阵求导](#向量求导矩阵求导)
  - [jacobi矩阵](#jacobi矩阵)
  - [hessien矩阵](#hessien矩阵)
  - [共轭函数](#共轭函数)
    - [求 $1, 2, \\infty$ 范数的共轭函数](#求-1-2-infty-范数的共轭函数)
    - [1, 2, $\\infty$ 范数平方的共轭函数](#1-2-infty-范数平方的共轭函数)
  - [ADMM](#admm)
    - [所用技巧](#所用技巧)
      - [$x^{k+1}$ 一次项合并到二次项](#xk1-一次项合并到二次项)
      - [proximal mapping 中函数换为 $1,2,\\infty$ 范数怎么求](#proximal-mapping-中函数换为-12infty-范数怎么求)
      - [迭代项 $x^{k+1}$ 二次项 A, B 不为 I（单位阵 ）时如何化为 I](#迭代项-xk1-二次项-a-b-不为-i单位阵-时如何化为-i)
      - [p范数的对偶范数为q范数](#p范数的对偶范数为q范数)
  - [对偶](#对偶)
    - [通过共轭函数将原问题化为对偶问题，再化为原问题](#通过共轭函数将原问题化为对偶问题再化为原问题)
    - [例1](#例1)
  - [KKT条件](#kkt条件)
  - [jacobi迭代法](#jacobi迭代法)


## 优化问题的定义

## 凸优化问题定义：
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

共轭函数定义为：

$$
f^*(y) = \sup_x \left\{ y^Tx - \frac{1}{2}\|x\|^2 \right\}
$$

由 Hölder 不等式：

$$
y^Tx \le \|y\|_* \|x\|
$$

> **【补充：对偶范数放缩推导】**
> 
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
> 即 $y^T \left( \frac{x}{\|x\|} \right) \le \|y\|_*$，从而有：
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

## ADMM
**模型：**

$$
\boxed{
\begin{aligned}
\min_{x,y} \quad & f(x) + g(y)\\
\text{s.t.} \quad & Ax+By=C
\end{aligned}
}
$$

> 注：$\lambda^k$: lagrange multiplier，$\rho$: penalty parameter

---
### 所用技巧
#### $x^{k+1}$ 一次项合并到二次项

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

#### proximal mapping 中函数换为 $1,2,\infty$ 范数怎么求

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


#### 迭代项 $x^{k+1}$ 二次项 A, B 不为 I（单位阵 ）时如何化为 I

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

#### p范数的对偶范数为q范数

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

### 例1

$$
\boxed{
  \begin{aligned}
  \min_{x,y} \quad & \|x\|_1 + \frac{\eta }{2}\|y\|_2^2\\
  \text{s.t.}\quad & Ax - b =y
  \end{aligned}
}
$$

## KKT条件
## jacobi迭代法