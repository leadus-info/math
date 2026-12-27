---
title: 行列
description: "数を格子状に並べた行列を定義し、行列とベクトルの積によって連立1次方程式を1つの式で表す見方と、ベクトルを移す線形写像を定める見方の2つから行列を捉え、加法・スカラー倍の計算方法も扱う"
goal: "行列とベクトルの積を計算でき、行列を連立方程式の表現・線形写像の両面から理解し、行列の加法・スカラー倍を計算できるようになる"
tags: [math, linear-algebra, matrices]
stage: bachelor
subject: 線形代数
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 発展編
    path: ../index.md
  - title: 行列
    path: matrices.md
requires:
  - title: ベクトル
    path: vectors.md
  - title: 連立方程式
    path: ../../intermediate/algebra/equations-simultaneous.md
---

## 数を格子状に並べる

連立方程式

$$\begin{cases} 2x + y = 5 \\ x - y = 1 \end{cases}$$

の解き方は[連立方程式](../../intermediate/algebra/equations-simultaneous.md)で扱いました。この連立方程式から、未知数 $x$、$y$ の係数を式の並びのとおりに取り出すと、次のような数の並びになります。

$$\begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix}$$

このように数を格子状に並べたものを**行列**といいます。行列の横の並びを**行**、縦の並びを**列**といいます。この行列の上から $1$ 番目の行に並ぶ $2$ と $1$ は、$1$ 本目の式 $2x+y=5$ の係数です。左から $1$ 番目の列に並ぶ $2$ と $1$ は、$1$ 本目と $2$ 本目の式の $x$ の係数です。この行列を使って連立方程式を $1$ つの式で表す方法は、「行列とベクトルの積」節で扱います。

---

## 行列の定義

**定義**：$m$、$n$ を正の整数とします。$mn$ 個の実数 $a_{ij}$ $(i=1,\dots,m,\ j=1,\dots,n)$ を、次のように縦に $m$ 個、横に $n$ 個並べたものを $m\times n$ 行列といい、$A=(a_{ij})$ とも書きます。

$$A=\begin{pmatrix}a_{11}&a_{12}&\cdots&a_{1n}\\a_{21}&a_{22}&\cdots&a_{2n}\\\vdots&\vdots&\ddots&\vdots\\a_{m1}&a_{m2}&\cdots&a_{mn}\end{pmatrix}$$

上から $i$ 番目の行を第 $i$ 行、左から $j$ 番目の列を第 $j$ 列といいます。行列に並んだ $1$ つ $1$ つの数を**成分**といいます。第 $i$ 行と第 $j$ 列が交わる位置の成分 $a_{ij}$ を、**$(i,j)$ 成分**といいます。$m\times n$ を行列の**型**といいます。「数を格子状に並べる」節の行列は $2\times 2$ 行列で、その $(1,2)$ 成分は $1$、$(2,2)$ 成分は $-1$ です。

以下、行列 $A$、$B$ の $(i,j)$ 成分を、それぞれ $a_{ij}$、$b_{ij}$ と書きます。型が同じ $2$ つの行列 $A$、$B$ は、すべての $(i,j)$ について $a_{ij}=b_{ij}$ のとき**等しい**といい、$A=B$ と書きます。

---

## 行列とベクトルの積

行列とベクトルの積を考えるときは、$\mathbb R^n$ のベクトルを、成分を縦に並べた $n\times 1$ 行列として扱います。このように成分を縦に並べたベクトルを**列ベクトル**といいます。文中では、列ベクトルも横書きで $(x_1,\dots,x_n)$ と書きます。また、ベクトル $\boldsymbol v$ の第 $i$ 成分を $(\boldsymbol v)_i$ と書きます。

**定義**：$m\times n$ 行列 $A=(a_{ij})$ と $\boldsymbol x=(x_1,\dots,x_n)\in\mathbb R^n$ の積 $A\boldsymbol x$ を、第 $i$ 成分が次の値である $\mathbb R^m$ のベクトルと定めます。

$$(A\boldsymbol x)_i=a_{i1}x_1+a_{i2}x_2+\cdots+a_{in}x_n=\sum_{j=1}^n a_{ij}x_j\qquad(i=1,\dots,m)$$

第 $i$ 成分は、$A$ の第 $i$ 行の成分と $\boldsymbol x$ の成分を、左から順に掛けて足したものです。積 $A\boldsymbol x$ は、$A$ の列の個数と $\boldsymbol x$ の成分の個数が等しいときだけ定義します。

例えば「数を格子状に並べる」節の行列では、次のようになります。

$$\begin{pmatrix}2&1\\1&-1\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}2\cdot x+1\cdot y\\1\cdot x+(-1)\cdot y\end{pmatrix}=\begin{pmatrix}2x+y\\x-y\end{pmatrix}$$

$2$ つのベクトルは、対応する成分がすべて等しいときに等しいベクトルです。したがって、連立方程式 $2x+y=5$、$x-y=1$ は、$1$ つの式 $\begin{pmatrix}2&1\\1&-1\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}5\\1\end{pmatrix}$ と同じことを表します。

一般に、$m$ 本の式と $n$ 個の未知数 $x_1,\dots,x_n$ からなる連立 $1$ 次方程式を考えます。

$$a_{i1}x_1+a_{i2}x_2+\cdots+a_{in}x_n=b_i\qquad(i=1,\dots,m)$$

この方程式は、係数を並べた $m\times n$ 行列 $A=(a_{ij})$ と、$\boldsymbol x=(x_1,\dots,x_n)$、$\boldsymbol b=(b_1,\dots,b_m)$ を使って、$A\boldsymbol x=\boldsymbol b$ という $1$ つの式で表せます。式が $2$ 本でも $100$ 本でも、式の本数 $m$ と未知数の個数 $n$ が異なっていても、同じ形です。行列どうしの積は[行列の積](matrices-product.md)で扱います。

---

## 行列が定める写像

$m\times n$ 行列 $A$ を使うと、$\mathbb R^n$ の各ベクトル $\boldsymbol x$ に $\mathbb R^m$ のベクトル $A\boldsymbol x$ を対応させる写像 $\boldsymbol x\mapsto A\boldsymbol x$ が得られます。この写像を、$A$ が定める写像といいます。行列 $A$ は数を並べたものであり、$A$ が定める写像とは別のものです。

**命題**：$m\times n$ 行列 $A$、$\boldsymbol x,\boldsymbol y\in\mathbb R^n$、$c\in\mathbb R$ について、次が成り立つ。

$$A(\boldsymbol x+\boldsymbol y)=A\boldsymbol x+A\boldsymbol y,\qquad A(c\boldsymbol x)=c\,A\boldsymbol x$$

**証明**：両辺の第 $i$ 成分 $(i=1,\dots,m)$ を比べます。

$$\begin{aligned}(A(\boldsymbol x+\boldsymbol y))_i&=\sum_{j=1}^n a_{ij}(x_j+y_j)=\sum_{j=1}^n a_{ij}x_j+\sum_{j=1}^n a_{ij}y_j=(A\boldsymbol x)_i+(A\boldsymbol y)_i\\(A(c\boldsymbol x))_i&=\sum_{j=1}^n a_{ij}(c\,x_j)=c\sum_{j=1}^n a_{ij}x_j=c\,(A\boldsymbol x)_i\end{aligned}$$

すべての成分が等しいので、どちらの等式もベクトルとして成り立ちます。$\square$

**定義**：写像 $T:\mathbb R^n\to\mathbb R^m$ が、すべての $\boldsymbol x,\boldsymbol y\in\mathbb R^n$ と $c\in\mathbb R$ について $T(\boldsymbol x+\boldsymbol y)=T(\boldsymbol x)+T(\boldsymbol y)$ と $T(c\boldsymbol x)=c\,T(\boldsymbol x)$ を満たすとき、$T$ を**線形写像**といいます。

$1$ つ目の条件は、足してから写しても、写してから足しても同じ結果になることを表します。$2$ つ目の条件は、$c$ 倍してから写しても、写してから $c$ 倍しても同じ結果になることを表します。写像がこの $2$ つの条件を満たすことを、和とスカラー倍を保存するといいます。

$T(\boldsymbol x)=A\boldsymbol x$ とおくと、命題の $2$ つの等式は、この $T$ が線形写像の $2$ つの条件を満たすことを表しています。したがって、$A$ が定める写像は線形写像です。$m=n$ のとき、$\mathbb R^n$ から $\mathbb R^n$ 自身への線形写像を、特に**線形変換**ともいいます。線形写像の一般的な性質は[線形写像](linear-maps.md)で扱います。

この見方では、連立 $1$ 次方程式 $A\boldsymbol x=\boldsymbol b$ を解くことは、$A$ が定める写像で $\boldsymbol b$ に移る $\boldsymbol x$ を探すことにあたります。「数を格子状に並べる」節の連立方程式の解は $(x,y)=(2,1)$ で、実際に $(2,1)$ は $(5,1)$ に移ります。

$$\begin{pmatrix}2&1\\1&-1\end{pmatrix}\begin{pmatrix}2\\1\end{pmatrix}=\begin{pmatrix}2\cdot2+1\cdot1\\1\cdot2+(-1)\cdot1\end{pmatrix}=\begin{pmatrix}5\\1\end{pmatrix}$$

---

## 行列の列と基本ベクトル

第 $j$ 成分だけが $1$ で、他の成分がすべて $0$ である $\mathbb R^n$ のベクトルを $\boldsymbol e_j$ と書き、**基本ベクトル**といいます。$\mathbb R^2$ では $\boldsymbol e_1=(1,0)$、$\boldsymbol e_2=(0,1)$ です。$A$ の第 $j$ 列を列ベクトルとして見たものを $\boldsymbol a_j$ とすると、次が成り立ちます。

$$A\boldsymbol x=x_1\boldsymbol a_1+x_2\boldsymbol a_2+\cdots+x_n\boldsymbol a_n$$

両辺の第 $i$ 成分が、どちらも $a_{i1}x_1+\cdots+a_{in}x_n$ になるからです。この式で $\boldsymbol x=\boldsymbol e_j$ とすると、右辺は $\boldsymbol a_j$ だけが残り、$A\boldsymbol e_j=\boldsymbol a_j$ となります。つまり、$A$ の第 $j$ 列は、$A$ が定める写像による $\boldsymbol e_j$ の移り先です。

**例**：平面上のベクトルを、原点を中心に反時計回りに $90^\circ$ 回転させる写像を考えます。$\boldsymbol e_1=(1,0)$ は $x$ 軸の正の向きを向いた長さ $1$ のベクトルなので、$90^\circ$ 回すと $y$ 軸の正の向きを向いた $(0,1)$ になります。$\boldsymbol e_2=(0,1)$ を $90^\circ$ 回すと、$x$ 軸の負の向きを向いた $(-1,0)$ になります。これらの移り先を、順に第 $1$ 列・第 $2$ 列に並べた行列が次の $R$ です。

$$R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$$

実際に、$R\boldsymbol e_1=(0,1)$、$R\boldsymbol e_2=(-1,0)$ です。さらに、どのベクトル $(x,y)$ についても $R\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}-y\\x\end{pmatrix}$ です。$(x,y)=(r\cos\theta,\ r\sin\theta)$ $(r\geqq0)$ と表すと、次のようになります。

$$\begin{pmatrix}-y\\x\end{pmatrix}=\begin{pmatrix}-r\sin\theta\\r\cos\theta\end{pmatrix}=\begin{pmatrix}r\cos(\theta+90^\circ)\\r\sin(\theta+90^\circ)\end{pmatrix}$$

したがって、$R$ が定める写像は、どのベクトルも原点を中心に反時計回りに $90^\circ$ 回転させます。これは $\mathbb R^2$ から $\mathbb R^2$ への線形写像なので、線形変換の例です。

---

## 行列の加法とスカラー倍

**加法**：型が同じ $2$ つの行列 $A$、$B$ に対し、和 $A+B$ を、対応する成分どうしを足した行列と定めます。型が異なる行列どうしの和は定義しません。$A+B$ のように計算で得られる行列は $1$ 文字の名前をもたないので、その $(i,j)$ 成分を $(A+B)_{ij}$ のように、行列を括弧で囲んで書きます。

$$(A+B)_{ij}=a_{ij}+b_{ij}$$

**例**：$\begin{pmatrix}2&1\\1&-1\end{pmatrix}+\begin{pmatrix}0&3\\-2&1\end{pmatrix}=\begin{pmatrix}2&4\\-1&0\end{pmatrix}$

**スカラー倍**：スカラー $c\in\mathbb R$ と行列 $A$ に対し、$cA$ を、$A$ のすべての成分に $c$ を掛けた行列と定めます。

$$(cA)_{ij}=c\,a_{ij}$$

**例**：$3\begin{pmatrix}2&1\\1&-1\end{pmatrix}=\begin{pmatrix}6&3\\3&-3\end{pmatrix}$

$-A=(-1)A$、$A-B=A+(-B)$ と定めます。$A-B$ の $(i,j)$ 成分は $a_{ij}-b_{ij}$ です。

> [!NOTE]
> [ベクトル](vectors.md)の「一般のベクトル空間」節では、行列全体もベクトル空間になると述べました。型が $m\times n$ の行列全体は、ここで定めた加法とスカラー倍について、実数上のベクトル空間です。同じ節の公理は、どれも成分ごとの実数の性質から従います。零ベクトルに当たるのはすべての成分が $0$ の $m\times n$ 行列で、$A$ の逆元に当たるのは $(-1)A$ です。

---

## まとめ

行列は数を格子状に並べたもので、$m\times n$ 行列の $(i,j)$ 成分は第 $i$ 行・第 $j$ 列にある数です。行列とベクトルの積を使うと、連立 $1$ 次方程式は $A\boldsymbol x=\boldsymbol b$ という $1$ つの式で表せます。$m\times n$ 行列 $A$ は、和とスカラー倍を保存する写像 $\boldsymbol x\mapsto A\boldsymbol x$ を定めます。この写像は $\mathbb R^n$ から $\mathbb R^m$ への線形写像で、$A$ の第 $j$ 列は基本ベクトル $\boldsymbol e_j$ の移り先です。連立 $1$ 次方程式を解くことは、この写像で $\boldsymbol b$ に移る $\boldsymbol x$ を探すことにあたります。型が同じ行列どうしの加法とスカラー倍は、成分ごとに計算します。

**参考文献**：Strang, G. (2006). *Linear Algebra and Its Applications* (4th ed.). Thomson Brooks/Cole.

---

## 関連ページ

- [線形写像](linear-maps.md)
- [行列の積](matrices-product.md)
- [行列式](matrices-determinant.md)
- [逆行列](matrices-inverse.md)
