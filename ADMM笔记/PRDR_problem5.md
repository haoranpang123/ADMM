---
### 问题④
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

$$\therefore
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

定义：$\operatorname{Ref}_{cf}\omega=2\operatorname{prox}_{cf}\omega-\omega=2x-\omega. $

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
$$\therefore \quad \omega=F_{cfg}\omega,$$

令$S:=F_{cfg}^{-1}-I$
$$
\therefore \quad
\omega=(I+S)^{-1}\omega. \qquad 
$$凑$(I+S)^{-1}$用PPA求解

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

令$G_{cfg}
=\operatorname{prox}_{cg}(2\operatorname{prox}_{cf}-I)
-\operatorname{prox}_{cf}+I$  
>这里$G_{cfg}$与算法中$G_{cfg}=\frac12(I+F_{cfg})$完全等价，可理解为具体计算式

$$\therefore \omega^{k+1} = G_{cfg}(\omega^k) $$ 
令$T=G_{cfg}^{-1}-I$
$$\therefore \omega^{k+1}=(I+T)^{-1}(\omega^k)
$$
凑$(I+T)^{-1}$用PPA求解

---
### 问题⑤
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
其中$\quad \delta_{\{Ax=z\}}(x,z)=
\begin{cases}
0, & Ax=z,\\
+\infty, & Ax\ne z.
\end{cases}$

令$u=\binom{x}{z}\in\mathbb R^{n+m},
\qquad F(u)=cf(x),
\qquad G(u)=g(z)+\delta_{\{Ax=z\}}(x,z),$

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
&\text{即}\quad
\operatorname{prox}_{cf}(\bar{u})
=
\operatorname{prox}_{cf}(\bar{x})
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

>注：$$\begin{aligned}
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
### 问题⑥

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

> 注：反射近端算子（reflected proximal operator）。

---

<!-- 原图 4 -->

## 设计成分步求解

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

**对 $x$ 求次梯度：**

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



---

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
