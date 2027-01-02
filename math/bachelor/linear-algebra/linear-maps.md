---
title: 線形写像
description: "ベクトル空間の構造を保つ線形写像を定義し、標準基底の像から表現行列が定まることを証明し、核・像（kernel/image）を求め、基底の拡張を用いて次元定理を証明し、全射・単射の判定条件を導く"
goal: "線形写像の定義から表現行列の存在を証明し、次元定理を証明し、全射・単射の判定条件を説明できるようになる"
tags: [math, linear-algebra, linear-maps]
stage: bachelor
subject: 線形代数
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 発展編
    path: ../index.md
  - title: 線形写像
    path: linear-maps.md
requires:
  - title: 行列
    path: matrices.md
  - title: ベクトル
    path: vectors.md
  - title: 逆行列
    path: matrices-inverse.md
---

## 線形写像の定義

地図を、ある地点（原点）を中心に固定して拡大コピーすると、原点は動かず、原点から見た矢印（ベクトル）は向きを保ったまま一様に引き伸ばされます。$2$ つの矢印をつないだもの（和）を拡大しても、それぞれを拡大してからつないでも同じ結果です。このように、足し算とスカラー倍の構造を壊さない変換が線形写像です。

前提記事[行列](matrices.md)の「行列が定める写像」節では、写像 $T:\mathbb{R}^n\to\mathbb{R}^m$ が、すべての $\boldsymbol{u},\boldsymbol{v}\in\mathbb{R}^n$ と $c\in\mathbb{R}$ について $T(\boldsymbol{u}+\boldsymbol{v})=T(\boldsymbol{u})+T(\boldsymbol{v})$ と $T(c\boldsymbol{u})=cT(\boldsymbol{u})$ を満たすとき、$T$ を**線形写像**と定めました。$2$ つの条件がそれぞれ何を表すかも、同じ節で述べています。

線形写像はいつも $T(\boldsymbol{0})=\boldsymbol{0}$ を満たします。前提記事[ベクトル](vectors.md)で示した $0\boldsymbol{v}=\boldsymbol{0}$ より、$\boldsymbol{0}=0\boldsymbol{0}$ です。$2$ つ目の条件で $c=0$、$\boldsymbol{u}=\boldsymbol{0}$ とすると $T(\boldsymbol{0})=T(0\boldsymbol{0})=0\,T(\boldsymbol{0})$ で、右辺は再び $0\boldsymbol{v}=\boldsymbol{0}$ より $\boldsymbol{0}$ です。このため、原点を動かす平行移動は線形写像ではありません。

一般に、体 $F$ 上のベクトル空間の間の写像も、$\mathbb{R}^n$・$\mathbb{R}^m$ をそれらの空間に、$c\in\mathbb{R}$ を $c\in F$ に置き換えた同じ $2$ つの条件を満たすとき、線形写像といいます。本記事では、表現行列を扱うため、$\mathbb{R}^n$ から $\mathbb{R}^m$ への線形写像に限ります。表現行列を使わない結果（核と像が部分空間であること、次元定理、単射と核の関係）は、定義域が $n$ 次元のベクトル空間のときも同じ議論で成り立ちます。

---

## 部分空間

$V$ をベクトル空間とし、$W$ を $V$ の部分集合とします。$\boldsymbol{0}\in W$ で、$W$ の $2$ つのベクトルの和も、$W$ のベクトルのスカラー倍も再び $W$ に属するとき、$W$ を $V$ の**部分空間**といいます。このとき、$W$ 自身も $V$ の加法とスカラー倍についてベクトル空間です。$\boldsymbol{v}\in W$ の逆元 $-\boldsymbol{v}$ も $W$ に属するからです。実際、前提記事[ベクトル](vectors.md)で示した $0\boldsymbol{v}=\boldsymbol{0}$ より $(-1)\boldsymbol{v}+\boldsymbol{v}=(-1+1)\boldsymbol{v}=0\boldsymbol{v}=\boldsymbol{0}$ なので $-\boldsymbol{v}=(-1)\boldsymbol{v}$ で、これはスカラー倍なので $W$ に属します。ほかの条件は、$V$ で成り立つ等式がそのまま $W$ でも成り立つことから従います。したがって、基底と次元は部分空間にもそのまま使えます。

前提記事[ベクトル](vectors.md)の「基底と次元」節で証明したとおり、基底をもつベクトル空間では、どの基底も同じ個数のベクトルからなります。同じ節で示したとおり、前提記事[行列](matrices.md)の基本ベクトル $\boldsymbol{e}_1,\ldots,\boldsymbol{e}_n$ は $\mathbb{R}^n$ の基底で、$\dim\mathbb{R}^n=n$ です。したがって、$\mathbb{R}^n$ の基底はどれもちょうど $n$ 個のベクトルからなります。基底 $\boldsymbol{e}_1,\ldots,\boldsymbol{e}_n$ を、$\mathbb{R}^n$ の**標準基底**といいます。

---

## 基底の拡張

次元定理と全射の判定で使う事実を、ここで準備します。出発点は、前提記事[ベクトル](vectors.md)で示した「$\mathbb{R}^n$ の線形独立なベクトルの組は最大 $n$ 個」という事実です。また、ベクトルを $1$ つも含まない組（空の組）の線形結合は $\boldsymbol{0}$ と約束します。

**補題**：$\boldsymbol{w}_1, \ldots, \boldsymbol{w}_r$ が線形独立で（$r=0$ の空の組でもよい）、$\boldsymbol{v}$ がそれらの線形結合で表せないならば、$\boldsymbol{w}_1, \ldots, \boldsymbol{w}_r, \boldsymbol{v}$ も線形独立である。

**証明**：$a_1\boldsymbol{w}_1 + \cdots + a_r\boldsymbol{w}_r + b\boldsymbol{v} = \boldsymbol{0}$ とします。$b \neq 0$ なら $\boldsymbol{v} = -\frac{1}{b}(a_1\boldsymbol{w}_1 + \cdots + a_r\boldsymbol{w}_r)$ となり、$\boldsymbol{v}$ が線形結合で表せないことに反します。よって $b=0$ で、残る式 $a_1\boldsymbol{w}_1 + \cdots + a_r\boldsymbol{w}_r = \boldsymbol{0}$ と $\boldsymbol{w}_1, \ldots, \boldsymbol{w}_r$ の線形独立性から $a_1 = \cdots = a_r = 0$ です。$\square$

線形独立な組から始めて、「組の線形結合で表せない $X$ のベクトルを $1$ つ組に付け加える」操作をくり返します。$X$ は、(a) では $W$、(b) では $\mathbb{R}^n$ です。補題より、付け加えた後の組も線形独立で、$1$ つ大きくなります。$\mathbb{R}^n$ の線形独立な組は最大 $n$ 個なので、この操作は $n$ 回以内に止まります。止まったとき、$X$ のどのベクトルも組の線形結合で表せるので、組は $X$ を張ります。組は線形独立でもあるので、$X$ の基底です。

- **(a) 部分空間は基底をもつ**：$\mathbb{R}^n$ の部分空間 $W$ について、空の組から始め、$X=W$ として操作を行うと、$n$ 個以下のベクトルからなる $W$ の基底が得られます。$W=\{\boldsymbol{0}\}$ なら、$\boldsymbol{0}$ は空の組の線形結合なので、空の組のまま止まります。これは、$\{\boldsymbol{0}\}$ の基底を空の組とし、次元を $0$ とする前提記事「ベクトル」の約束と一致します。
- **(b) 基底の拡張**：$W$ の基底から始め、$X=\mathbb{R}^n$ として操作を行うと、$\mathbb{R}^n$ の基底が得られます。$\mathbb{R}^n$ の基底はちょうど $n$ 個のベクトルからなるので、もとの基底が $k$ 個なら、付け加えるベクトルはちょうど $n-k$ 個です。
- **(c) 次元が全体と等しい部分空間は全体**：$\mathbb{R}^m$ の部分空間 $W$ の次元が $m$ ならば $W = \mathbb{R}^m$ です。$W$ の基底（$m$ 個）が $\mathbb{R}^m$ を張らないとすると、その線形結合で表せないベクトルを付け加えて、補題より $m+1$ 個の線形独立な組が得られ、「最大 $m$ 個」に反するからです。

---

## 表現行列

$T:\mathbb{R}^n\to\mathbb{R}^m$ を線形写像、$\boldsymbol{e}_1,\ldots,\boldsymbol{e}_n$ を $\mathbb{R}^n$ の標準基底とします。各 $T(\boldsymbol{e}_i)$ は $\mathbb{R}^m$ のベクトルなので、$T(\boldsymbol{e}_i)$ を第 $i$ 列に並べると $m\times n$ 行列ができます。この行列を $A=\begin{pmatrix}T(\boldsymbol{e}_1)&\cdots&T(\boldsymbol{e}_n)\end{pmatrix}$ と書きます。

**定理**：任意の $\boldsymbol{x}\in\mathbb{R}^n$ について $T(\boldsymbol{x})=A\boldsymbol{x}$ が成り立つ。

**証明**：$\boldsymbol{x}=(x_1,\ldots,x_n)$ は $\boldsymbol{x}=\sum_{i=1}^n x_i\boldsymbol{e}_i$ と書けます。線形写像の $2$ つの条件（和とスカラー倍の保存）をくり返し使うと、

$$T(\boldsymbol{x}) = T\left(\sum_{i=1}^n x_i \boldsymbol{e}_i\right) = \sum_{i=1}^n x_i\, T(\boldsymbol{e}_i)$$

一方、前提記事[行列](matrices.md)の「行列の列と基本ベクトル」節で見たとおり、$A\boldsymbol{x}$ は $A$ の第 $i$ 列を $x_i$ 倍して足したものです。$A$ の第 $i$ 列は $T(\boldsymbol{e}_i)$ なので、$A\boldsymbol{x}=\sum_{i=1}^n x_i\,T(\boldsymbol{e}_i)=T(\boldsymbol{x})$ です。$\square$

すべての $\boldsymbol{x}$ について $T(\boldsymbol{x})=B\boldsymbol{x}$ となる $m\times n$ 行列 $B$ は、$A$ に限られます。$\boldsymbol{x}=\boldsymbol{e}_j$ とすると、$B\boldsymbol{e}_j=T(\boldsymbol{e}_j)=A\boldsymbol{e}_j$ です。前提記事「行列」より、$B\boldsymbol{e}_j$ は $B$ の第 $j$ 列、$A\boldsymbol{e}_j$ は $A$ の第 $j$ 列です。よって、すべての $j$ で列が一致し、$B=A$ です。

したがって、$\mathbb{R}^n$ から $\mathbb{R}^m$ へのどの線形写像も、ただ $1$ つの行列で表せます。この $A$ を、$T$ の標準基底に関する**表現行列**といいます。$\mathbb{R}^n$ の別の基底 $\boldsymbol{v}_1,\ldots,\boldsymbol{v}_n$ について $T(\boldsymbol{v}_i)$ を列に並べた行列は、一般には $A$ と異なるので、どの基底を使ったかを添えて呼びます。

**例**：$T:\mathbb{R}^2\to\mathbb{R}^2$ を、原点を中心とする反時計回りの $\theta$ 回転とします。$\boldsymbol{x}=(x,y)$ を $(r\cos\varphi,\ r\sin\varphi)$ $(r\geqq0)$ と表すと、$T$ は $\boldsymbol{x}$ を $(r\cos(\varphi+\theta),\ r\sin(\varphi+\theta))$ に移します。加法定理より、次が成り立ちます。

$$T(\boldsymbol{x})=\begin{pmatrix}r\cos\varphi\cos\theta-r\sin\varphi\sin\theta\\r\sin\varphi\cos\theta+r\cos\varphi\sin\theta\end{pmatrix}=\begin{pmatrix}x\cos\theta-y\sin\theta\\x\sin\theta+y\cos\theta\end{pmatrix}=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}$$

右辺の行列を $R$ とすると、$T$ は $R$ が定める写像です。前提記事[行列](matrices.md)の「行列が定める写像」節より、行列が定める写像は線形写像なので、$T$ は線形写像で、その表現行列は $R$ です。$R$ の第 $1$ 列 $(\cos\theta,\sin\theta)$ と第 $2$ 列 $(-\sin\theta,\cos\theta)$ は、それぞれ $\boldsymbol{e}_1$・$\boldsymbol{e}_2$ を $\theta$ 回した先で、定理のとおりです。

---

## 核と像

**核**（kernel）：$\ker T = \{\boldsymbol{x} \in \mathbb{R}^n : T(\boldsymbol{x}) = \boldsymbol{0}\}$。これは $A\boldsymbol{x} = \boldsymbol{0}$ の解空間で、$\mathbb{R}^n$ の部分空間です。

**像**（image）：$\mathrm{Im}\, T = \{T(\boldsymbol{x}) : \boldsymbol{x} \in \mathbb{R}^n\}$。$A\boldsymbol{x} = \sum x_i\,(A\text{ の第 }i\text{ 列})$ なので、$A$ の列ベクトルが張る部分空間（列空間）です。

どちらも部分空間の条件を満たすことを確かめます。

- $\ker T$：$T(\boldsymbol{0})=\boldsymbol{0}$ より $\boldsymbol{0} \in \ker T$。$\boldsymbol{u}, \boldsymbol{v} \in \ker T$、$c \in \mathbb{R}$ なら、線形性より $T(\boldsymbol{u}+\boldsymbol{v}) = T(\boldsymbol{u})+T(\boldsymbol{v}) = \boldsymbol{0}$、$T(c\boldsymbol{u}) = cT(\boldsymbol{u}) = \boldsymbol{0}$ なので、$\boldsymbol{u}+\boldsymbol{v}$、$c\boldsymbol{u}$ も $\ker T$ に属します。
- $\mathrm{Im}\,T$：$\boldsymbol{0} = T(\boldsymbol{0}) \in \mathrm{Im}\,T$。$T(\boldsymbol{u})$、$T(\boldsymbol{v}) \in \mathrm{Im}\,T$ なら、線形性より $T(\boldsymbol{u})+T(\boldsymbol{v}) = T(\boldsymbol{u}+\boldsymbol{v})$、$cT(\boldsymbol{u}) = T(c\boldsymbol{u})$ もある元の像なので $\mathrm{Im}\,T$ に属します。

よって、「基底の拡張」節の (a) より $\ker T$ と $\mathrm{Im}\,T$ はどちらも基底をもち、次元が定まります。

---

## 次元定理

$\dim(\mathrm{Im}\,T)$ を $T$ の**階数**（rank）といいます。$T$ の表現行列を $A$ とするとき、$\dim(\mathrm{Im}\,T)$ を $\mathrm{rank}(A)$ とも書き、$A$ の階数といいます。

**次元定理**：$T: \mathbb{R}^n \to \mathbb{R}^m$ が線形写像ならば、

$$\dim(\ker T) + \dim(\mathrm{Im}\, T) = n$$

**証明**：$\ker T$ の基底を $\boldsymbol{v}_1, \ldots, \boldsymbol{v}_k$（$k = \dim\ker T$）とし、「基底の拡張」節の (b) により、これを $\mathbb{R}^n$ の基底 $\boldsymbol{v}_1, \ldots, \boldsymbol{v}_k, \boldsymbol{v}_{k+1}, \ldots, \boldsymbol{v}_n$ に拡張します。

$T(\boldsymbol{v}_{k+1}), \ldots, T(\boldsymbol{v}_n)$ が $\mathrm{Im}\,T$ の基底であること、すなわち $\mathrm{Im}\,T$ を張ることと線形独立であることを示せば、$\dim(\mathrm{Im}\,T) = n-k$ が言えて定理が従います。

*張ること*：任意の $\boldsymbol{x} \in \mathbb{R}^n$ は基底を使って $\boldsymbol{x} = \sum_{i=1}^n c_i \boldsymbol{v}_i$ と書け、

$$T(\boldsymbol{x}) = \sum_{i=1}^k c_i T(\boldsymbol{v}_i) + \sum_{i=k+1}^n c_i T(\boldsymbol{v}_i) = \sum_{i=k+1}^n c_i T(\boldsymbol{v}_i)$$

（$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k \in \ker T$ なので前半の項はすべて $\boldsymbol{0}$）。よって $\mathrm{Im}\,T$ の任意の元は $T(\boldsymbol{v}_{k+1}), \ldots, T(\boldsymbol{v}_n)$ の線形結合で表せます。

*線形独立であること*：$\sum_{i=k+1}^n c_i T(\boldsymbol{v}_i) = \boldsymbol{0}$ と仮定すると、線形性より $T\left(\sum_{i=k+1}^n c_i \boldsymbol{v}_i\right) = \boldsymbol{0}$ なので $\sum_{i=k+1}^n c_i \boldsymbol{v}_i \in \ker T$ です。$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ は $\ker T$ の基底なので、ある $d_1, \ldots, d_k$ を用いて

$$\sum_{i=k+1}^n c_i \boldsymbol{v}_i = \sum_{i=1}^k d_i \boldsymbol{v}_i$$

と書けます。移項すると

$$d_1\boldsymbol{v}_1 + \cdots + d_k\boldsymbol{v}_k - c_{k+1}\boldsymbol{v}_{k+1} - \cdots - c_n\boldsymbol{v}_n = \boldsymbol{0}$$

で、$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_n$ は基底なので線形独立です。線形独立の定義より係数はすべて $0$ で、特に $c_{k+1}=\cdots=c_n=0$ です。

以上より $T(\boldsymbol{v}_{k+1}), \ldots, T(\boldsymbol{v}_n)$ は $\mathrm{Im}\,T$ の基底なので $\dim(\mathrm{Im}\,T) = n-k$、すなわち $\dim(\ker T) + \dim(\mathrm{Im}\,T) = k + (n-k) = n$。$\square$

**例**：$A = \begin{pmatrix}1&2&3\\2&4&6\end{pmatrix}$ を表現行列とする線形写像 $T: \mathbb{R}^3 \to \mathbb{R}^2$、$T(\boldsymbol{x}) = A\boldsymbol{x}$ を考えます。$\mathrm{Im}\,T$ は $A$ の列 $\begin{pmatrix}1\\2\end{pmatrix}$、$\begin{pmatrix}2\\4\end{pmatrix}$、$\begin{pmatrix}3\\6\end{pmatrix}$ が張る空間です。2列目・3列目はそれぞれ1列目の $2$ 倍・$3$ 倍なので、$\mathrm{Im}\,T$ は $\begin{pmatrix}1\\2\end{pmatrix}$ が張る1次元の空間で、$\mathrm{rank}(A) = \dim(\mathrm{Im}\,T) = 1$ です。次元定理より $\dim(\ker T) = 3 - 1 = 2$ です。

核を直接求めて確かめます。$A\boldsymbol{x} = \boldsymbol{0}$ は、2行目が1行目の $2$ 倍なので、$x_1 + 2x_2 + 3x_3 = 0$ の1本の式と同じです。$x_2 = s$、$x_3 = t$ を自由に選ぶと $x_1 = -2s - 3t$ なので、

$$\boldsymbol{x} = \begin{pmatrix}-2s-3t\\ s\\ t\end{pmatrix} = s\begin{pmatrix}-2\\1\\0\end{pmatrix} + t\begin{pmatrix}-3\\0\\1\end{pmatrix}$$

です。$(-2,1,0)$ と $(-3,0,1)$ は $\ker T$ を張り、第2・第3成分を見ると $s\cdot(-2,1,0)+t\cdot(-3,0,1)=\boldsymbol{0}$ なら $s=t=0$ なので線形独立です。よって、これらが $\ker T$ の基底で $\dim(\ker T) = 2$ となり、次元定理の結果と一致します。

---

## 全射・単射の条件

この節では、$T:\mathbb{R}^n\to\mathbb{R}^m$ を線形写像とし、その表現行列を $A$ とします。$T$ が**単射**であるとは、$T(\boldsymbol{u})=T(\boldsymbol{v})$ ならば $\boldsymbol{u}=\boldsymbol{v}$ となることです。$T$ が**全射**であるとは、$\mathrm{Im}\,T=\mathbb{R}^m$ となることです。つまり、$\mathbb{R}^m$ のどのベクトルも、ある $\boldsymbol{x}$ の像 $T(\boldsymbol{x})$ になっています。

**命題**：$T$ が単射であることと $\ker T = \{\boldsymbol{0}\}$ は同値である。

**証明**：$T$ が単射ならば、$T(\boldsymbol{x})=\boldsymbol{0}=T(\boldsymbol{0})$ を満たす $\boldsymbol{x}$ は $\boldsymbol{x}=\boldsymbol{0}$ に限られるので $\ker T=\{\boldsymbol{0}\}$。逆に $\ker T=\{\boldsymbol{0}\}$ とすると、$T(\boldsymbol{u})=T(\boldsymbol{v})$ から線形性より $T(\boldsymbol{u}-\boldsymbol{v})=\boldsymbol{0}$、すなわち $\boldsymbol{u}-\boldsymbol{v}\in\ker T=\{\boldsymbol{0}\}$ なので $\boldsymbol{u}=\boldsymbol{v}$。よって単射です。$\square$

$\ker T=\{\boldsymbol{0}\}$ は $\dim(\ker T)=0$ と同じなので、次元定理より $\dim(\mathrm{Im}\,T)=n$、すなわち $\mathrm{rank}(A)=n$ と同値です。まとめると、

- $T$ が単射 $\iff$ $\ker T = \{\boldsymbol{0}\}$ $\iff$ $\mathrm{rank}(A) = n$
- $T$ が全射 $\iff$ $\mathrm{Im}\, T = \mathbb{R}^m$（定義より）$\iff$ $\mathrm{rank}(A) = m$
- $n = m$ のとき、$T$ が単射 $\iff$ $T$ が全射 $\iff$ $A$ が正則

$\mathrm{Im}\,T=\mathbb{R}^m\iff\mathrm{rank}(A)=m$ は次のとおりです。$\mathrm{rank}(A)=\dim(\mathrm{Im}\,T)$ です。$\mathrm{Im}\,T=\mathbb{R}^m$ なら、$\mathrm{rank}(A)=\dim\mathbb{R}^m=m$ です。逆に $\mathrm{rank}(A)=m$ なら、$\mathrm{Im}\,T$ は次元 $m$ の $\mathbb{R}^m$ の部分空間なので、「基底の拡張」節の (c) より $\mathrm{Im}\,T=\mathbb{R}^m$ です。

$n=m$ のとき、単射 $\iff\mathrm{rank}(A)=n$、全射 $\iff\mathrm{rank}(A)=m=n$ で条件が一致するので、単射と全射は同値です。さらに、単射であることは $A$ が正則であることと同値です。前提記事[逆行列](matrices-inverse.md)では、$A$ が正則であることと $\det(A)\neq0$ が同値であることと、$\det(A)=0$ なら $A\boldsymbol{v}=\boldsymbol{0}$ を満たす $\boldsymbol{0}$ でないベクトル $\boldsymbol{v}$ があることを示しました。これを使います。

- $A$ が正則なら、$T$ は単射です。$T(\boldsymbol{x})=T(\boldsymbol{y})$、すなわち $A\boldsymbol{x}=A\boldsymbol{y}$ なら、両辺に左から $A^{-1}$ を掛けると、$A^{-1}A=I$ より $\boldsymbol{x}=\boldsymbol{y}$ となります。
- $A$ が正則でないなら、$T$ は単射ではありません。このとき $\det(A)=0$ なので、$A\boldsymbol{v}=\boldsymbol{0}$ を満たす $\boldsymbol{0}$ でない $\boldsymbol{v}$ があります。$T(\boldsymbol{v})=A\boldsymbol{v}=\boldsymbol{0}$ なので $\boldsymbol{v}\in\ker T$ となり、$\ker T\neq\{\boldsymbol{0}\}$ です。命題より、$T$ は単射ではありません。

---

## まとめ

線形写像は足し算とスカラー倍を保つ変換で、標準基底での像を並べた行列がその表現行列になることが証明できます。核と像はその写像の「潰れ方」と「届く範囲」を表し、核の基底を定義域の基底に拡張するという構成により、次元定理（核と像の次元の和が定義域の次元に一致する）が証明できます。この定理から、単射・全射の条件がランクを使って簡潔に判定できます。

---

## 関連ページ

- [固有値](eigenvalues.md)
