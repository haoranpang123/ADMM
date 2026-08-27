Alternating Direction Method of Multipliers 所需知识点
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
  - [proximal mapping](#proximal-mapping)
  - [smooth convex f(x),nonsmooth convex g(x)问题求解](#smooth-convex-fxnonsmooth-convex-gx问题求解)
    - [(1) $\\min\_x f(x)$](#1-min_x-fx)
    - [(2) $\\min\_x g(x)$](#2-min_x-gx)
    - [(3) $\\min\_x f(x) + g(x)$](#3-min_x-fx--gx)
    - [(4) $\\min\_x f(x) + g(x)$](#4-min_x-fx--gx)
  - [ADMM(Alternating Deriction Method of Multipliers)](#admmalternating-deriction-method-of-multipliers)
    - [Proximal  ADMM](#proximal--admm)
    - [Proximal Generalized ADMM](#proximal-generalized-admm)
    - [所用技巧](#所用技巧)
      - [$x^{k+1}$ 一次项合并到二次项](#xk1-一次项合并到二次项)
      - [proximal mapping 中函数换为 $1,2,\\infty$ 范数怎么求](#proximal-mapping-中函数换为-12infty-范数怎么求)
      - [迭代项 $x^{k+1}$ 二次项 A, B 不为 I（单位阵 ）时如何化为 I](#迭代项-xk1-二次项-a-b-不为-i单位阵-时如何化为-i)
      - [p范数的对偶范数为q范数](#p范数的对偶范数为q范数)
    - [Moreau Equation](#moreau-equation)
  - [对偶](#对偶)
    - [通过共轭函数将原问题化为对偶问题，再化为原问题](#通过共轭函数将原问题化为对偶问题再化为原问题)
  - [$$](#)
      - [例 1](#例-1)
      - [例 2](#例-2)
  - [KKT条件](#kkt条件)
  - [jacobi迭代法](#jacobi迭代法)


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

## proximal mapping
定义：
## smooth convex f(x),nonsmooth convex g(x)问题求解
* * $f(x)$: smooth convex
* * $g(x)$: nonsmooth convex
### (1) $\min_x f(x)$

**求导梯度**: 
$$ \nabla f(x) = 0 \iff -c\nabla f(x) = 0 \iff x = x - c\nabla f(x) \implies x_{k+1} = x_k - c\nabla f(x) $$

**GD (Gradient Descent)**: 
$$ x_{k+1} = x_k - a_k \nabla f(x_k) $$

---

### (2) $\min_x g(x)$


次梯度定义: 

$$\partial g(x) = \left\{ x^* \;\middle\vert{}\; g(y) \ge g(x) + \langle x^*, y-x \rangle,\; \forall y \in \text{dom}\, g \right\}$$

**求次梯度**: 

$$ 0 \in \partial g(x) \iff 0 \in c\partial g(x) \iff x \in x + c\partial g(x) \iff x \in \left(\frac{1}{c} + \partial g\right)(x) $$

$$ \iff x = (I + c\partial g)^{-1} （x） \iff x_{k+1} = (I + c\partial g)^{-1} （x_k） $$

----

**$x_{k+1}$ 迭代式如何求：PPA (Proximal Point Algorithm)**:
$$ x_{k+1} = \arg\min_x \left\{ g(x) + \frac{1}{2\beta} \|x - x_k\|^2 \right\} = \text{prox}_g^\beta (x_k) = P_g^\beta (x_k) $$

**Proof**:   
$P_g^\beta (x_k)$ 求次梯度**:

$$ 0 \in \partial g(x_{k+1}) + \frac{1}{\beta}(x_{k+1} - x_k) \iff 0 \in \beta \partial g(x_{k+1}) + x_{k+1} - x_k $$

$$ \iff x_k \in \beta \partial g(x_{k+1}) + x_{k+1} \iff x_k = (I + \beta \partial g)(x_{k+1}) $$

$$ \iff x_{k+1}= (I + \beta \partial g)^{-1} （x_k） $$

令 $\beta = c$，即得证。

---

### (3) $\min_x f(x) + g(x)$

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
 对其求梯度满足**:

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

**$(*)$ 和 $(**)$ 完全等价**:

$$ \arg\min_x \left\{ g(x) + f(x_k) + \langle \nabla f(x_k), x-x_k \rangle + \frac{L}{2} \|x - x_k\|^2 \right\} \quad (**) $$

$$ = \arg\min_x \left\{ g(x) + \langle \nabla f(x_k), x-x_k \rangle + \frac{L}{2} \|x - x_k\|^2 \right\} $$

**用 ADMM $x^{k+1}$ 一次项合并到二次项技巧**:

$$ = \arg\min_x \left\{ g(x) + \frac{L}{2} \left\| x - x_k + \frac{1}{L} \nabla f(x_k) \right\|^2 \right\} $$

$$ = \arg\min_x \left\{ g(x) + \frac{L}{2} \left\| x - \left( x_k - \frac{1}{L} \nabla f(x_k) \right) \right\|^2 \right\} \quad (*) $$

---

### (4) $\min_x f(x) + g(x)$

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
## ADMM(Alternating Deriction Method of Multipliers)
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

### Proximal  ADMM
  $$\begin{cases} x^{k+1} = \arg\min_x L_\rho(x, y^k; z^k) + \frac{1}{2} \|x - x^k\|_S^2 \\ 
  y^{k+1} = \arg\min_y L_\rho(x^{k+1}, y; \lambda^k) + \frac{1}{2} \|y - y^k\|_T^2 \\ 
  \lambda ^{k+1} = \lambda^k - \tau \rho (Ax^{k+1} + By^{k+1} -C) \end{cases}$$

  where $\tau \in (0, \frac{1+\sqrt{5}}{2})$, $S$ and $T$ are self-adjoint positive semidefinite linear operators.
  
### Proximal Generalized ADMM


$$ \begin{cases} 
x^k = \arg\min_x \left\{ L_\rho(x, \tilde{y}^k; \tilde{\lambda}^k) + \frac{1}{2}\|x - \tilde{x}^k\|_S^2 \right\} \\ 
\tilde{\lambda}^k = \tilde{\lambda}^k - \rho(Ax^k + B\tilde{y}^k - c) \\ 
y^k = \arg\min_y \left\{ L_\rho(x^k, y; \tilde{\lambda}^k) + \frac{1}{2}\|y - \tilde{y}^k\|_T^2 \right\} \\ \tilde{w}^{k+1} = \tilde{w}^k + \sigma (w^k - \tilde{w}^k) \end{cases} $$

the initial point $\tilde{w}^0 = (\tilde{x}^0, \tilde{y}^0, \tilde{\lambda}^0) \in \text{dom} f \times \text{dom} g \times \Lambda \quad \sigma \in (0, 2)$

* 上一轮留下状态 $\tilde{w}^k = (\tilde{x}^k, \tilde{y}^k, \tilde{\lambda}^k)$，需计算预测值 $w^k = (x^k, y^k, \lambda^k)$
----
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

### Moreau Equation

---
$$\mathrm{prox}_f^\gamma(x) + \gamma \mathrm{prox}_{f^*}^{\frac{1}{\gamma}}\left(\frac{x}{\gamma}\right) = x$$

**Proof:**

令 $z = \mathrm{prox}_f^\tau(x) = \arg\min_y \left\{ f(y) + \frac{1}{2\tau} \|y - x\|^2 \right\}$

$$0 \in \partial f(z) + \frac{1}{\tau} (z - x)$$

$$\frac{x - z}{\tau} \in \partial f(z) \xrightarrow{\text{凸共轭互逆性质(定理23.5推论)}} z \in \partial f^*\left(\frac{x - z}{\tau}\right)$$

$$x \in \partial f^*\left(\frac{x - z}{\tau}\right) + x - z$$

$$0 \in \partial f^*\left(\frac{x - z}{\tau}\right) + \tau \left(\frac{x - z}{\tau} + \frac{x}{\tau}\right)$$

$$\Downarrow$$

$$\frac{x - z}{\tau} = \mathrm{prox}_{f^*}^{\frac{1}{\tau}}\left(\frac{x}{\tau}\right)$$

$$x = \tau \mathrm{prox}_{f^*}^{\frac{1}{\tau}}\left(\frac{x}{\tau}\right) + z$$

$$= \mathrm{prox}_f^\tau(x) + \tau \mathrm{prox}_{f^*}^{\frac{1}{\tau}}\left(\frac{x}{\tau}\right)$$

---

令 $\tau = 1$，$f(x) = \|x\|_\infty$，用 $l_1$ 范数求范数偶为 $\infty$ 范数

$$\therefore \mathrm{prox}_{\|\cdot\|_\infty}(x) = x - \mathrm{prox}_{\|\cdot\|_1}(x)$$

$$\therefore \left( \mathrm{prox}_{\|\cdot\|_\infty}(x) \right)_i = x_i - \mathrm{sgn}(x_i) \max\{|x_i| - 1, 0\}$$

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
=& \max_\lambda \left\{ -f^*(A^T\lambda) - g^*_{\frac{\eta}{2}\|\cdot\|_2^2}(-\lambda) + \lambda^T b \right\} \\
=& \min_\lambda \left\{ f^*(A^T\lambda) + g^*_{\frac{\eta}{2}\|\cdot\|_2^2}(-\lambda) - \lambda^T b \right\}
\end{aligned}
$$

>注（共轭函数计算）：
>   $f^*(A^T\lambda) = \delta_{\|A^T\lambda\|_\infty \le 1}(A^T\lambda)$   
   $g^*_{\frac{\eta}{2}\|\cdot\|_2^2}(x) = \sup_y \left\{ x^Ty - \frac{\eta}{2}\|y\|_2^2 \right\}$  
    $\because x^Ty - \frac{\eta}{2}\|y\|_2^2$ 为关于 $y$ 的凹函数  
    $\therefore$ 梯度求上界，只需梯度为 $0$  
    $\therefore x = \eta y \implies y^* = \frac{x}{\eta}$  
    $\therefore g^*_{\frac{\eta}{2}\|\cdot\|_2^2}(x) = \frac{1}{\eta}\|x\|_2^2 - \frac{1}{2\eta}\|x\|_2^2 = \frac{1}{2\eta}\|x\|_2^2$

代回原式：
$$
\therefore = \min_\lambda \left\{ \delta_{\|A^T\lambda\|_\infty \le 1}(A^T\lambda) + \frac{1}{2\eta}\|-\lambda\|_2^2 - \lambda^T b \right\}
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

$$\tilde{L}(\lambda, z; x) = \delta_{\|z\|_\infty \le 1}(z) + \frac{1}{2\eta}\|\lambda\|_2^2 - \lambda^T b - \langle x, z - A^T\lambda \rangle$$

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

$$L(x, y; \lambda) = \|x\|_1^2 + \frac{\eta}{2}\|y\|_2 - \langle \lambda, Ax - b - y \rangle$$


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
=& \max_\lambda \left\{ -\frac{\|A^T\lambda\|_\infty^2}{4} - \delta_{\|\cdot\|_2 \le \frac{\eta}{2}}(\lambda) + \lambda^T b \right\} \\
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
$$\tilde{L}(z, \lambda; x) = \frac{\|z\|_\infty^2}{4} + \delta_{\|\lambda\|_2 \le \frac{\eta}{2}}(\lambda) - \lambda^T b - \langle x, z - A^T\lambda \rangle$$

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