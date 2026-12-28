---
title: 逆行列
description: "行列による変換を打ち消す逆行列の意味と2次行列の公式を理解し、余因子展開から余因子行列と行列式・単位行列の関係を証明して余因子行列による逆行列の公式を導き、掃き出し法や連立方程式を解く手段としての利用を扱う"
goal: "逆行列の意味を理解し、余因子行列による逆行列の公式を証明し、掃き出し法で逆行列を求めて連立方程式を解く手段として使えるようになる"
tags: [math, linear-algebra, matrices]
stage: bachelor
subject: 線形代数
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 発展編
    path: ../index.md
  - title: 逆行列
    path: matrices-inverse.md
requires:
  - title: 行列式
    path: matrices-determinant.md
---

## 逆行列の定義

数の世界では、$3x=6$ を解くのに両辺を $3$ で割る、つまり $3$ の逆数 $\frac13$ を掛けます。行列でも、連立方程式 $A\boldsymbol{x}=\boldsymbol{b}$ を「割り算」のように解くために、逆数にあたる行列を考えます。

$n$ 次正方行列 $A$ に対し、

$$AB = BA = I \quad (I \text{ は } n \text{ 次の単位行列})$$

を満たす $n$ 次正方行列 $B$ が存在するとき、$A$ は**正則**であるといい、$B$ を $A$ の**逆行列**といいます。正則であることを、**可逆**であるともいいます。

このような $B$ は1つしかありません。実際、$B$ と $C$ がどちらも条件を満たすとすると、

$$B = BI = B(AC) = (BA)C = IC = C$$

です。そこで、$A$ の逆行列を $A^{-1}$ という1つの記号で表します。

逆行列は、$A$ による変換を打ち消す行列です。ベクトル $\boldsymbol{x}$ に $A$ を掛けて変換したあと $A^{-1}$ を掛けると、$A^{-1}(A\boldsymbol{x}) = (A^{-1}A)\boldsymbol{x} = I\boldsymbol{x} = \boldsymbol{x}$ と元に戻ります。例えば $A$ が原点を中心とする $90^\circ$ 回転なら、$A^{-1}$ は逆向きの $90^\circ$ 回転です。

逆行列が存在すれば、$\det(A) \neq 0$ です。行列式の記事で示した $\det(AB)=\det(A)\det(B)$ と $\det(I)=1$ より、

$$\det(A)\det(A^{-1}) = \det(AA^{-1}) = \det(I) = 1$$

となるので、$\det(A)$ は $0$ になりえません。逆向き（$\det(A)\neq0$ なら逆行列が存在する）は、次の節で逆行列を具体的に作ることで示します。

---

## n次正方行列の逆行列：余因子行列

$n\ge2$ とし、$A$ を $n$ 次正方行列とします。$A$ から第 $i$ 行と第 $j$ 列を除いた $(n-1)$ 次正方行列の行列式に $(-1)^{i+j}$ を掛けたものが、$A$ の $(i,j)$ 余因子 $A_{ij}$ です（行列式の記事の「n次正方行列の行列式：余因子展開」の節）。$(i,j)$ 成分が $A_{ji}$ である $n$ 次正方行列を、$A$ の**余因子行列**といい、$\mathrm{adj}(A)$ と書きます。添字の順番が入れ替わっていることに注意します。

$$\mathrm{adj}(A)=\begin{pmatrix}A_{11}&A_{21}&\cdots&A_{n1}\\A_{12}&A_{22}&\cdots&A_{n2}\\\vdots&\vdots&\ddots&\vdots\\A_{1n}&A_{2n}&\cdots&A_{nn}\end{pmatrix}$$

**定理**：$\det(A)\neq0$ ならば、$A$ は正則で、$A^{-1}=\dfrac{1}{\det(A)}\mathrm{adj}(A)$ である。

**証明**：$B=\dfrac{1}{\det(A)}\mathrm{adj}(A)$ とおき、$AB=I$ と $BA=I$ の両方を示す。\
まず、任意の $n$ 次正方行列 $A$ について $A\cdot\mathrm{adj}(A)=\det(A)\,I$ が成り立つことを示す。$\mathrm{adj}(A)$ の $(j,k)$ 成分は $A_{kj}$ なので、行列の積の定義より、$A\cdot\mathrm{adj}(A)$ の $(i,k)$ 成分は次のようになる。

$$\bigl(A\cdot\mathrm{adj}(A)\bigr)_{ik}=\sum_{j=1}^n a_{ij}A_{kj}$$

$i=k$ のとき、右辺は $A$ の第 $i$ 行に関する余因子展開である。行列式の記事の定理（行に関する余因子展開）より、これは $\det(A)$ に等しい。

$i\neq k$ のときは、この成分が $0$ になることを示す。$A$ の第 $k$ 行を第 $i$ 行で置き換えた行列を $A'$ とし、その $(k,j)$ 成分を $a'_{kj}$、$(k,j)$ 余因子を $A'_{kj}$ と書く。$A'$ の第 $k$ 行は $A$ の第 $i$ 行なので、$a'_{kj}=a_{ij}$ である。$A_{kj}$ は $A$ から第 $k$ 行と第 $j$ 列を除いた行列から作られるので、第 $k$ 行の成分によらない。$A'$ と $A$ は第 $k$ 行以外が一致するので、$A'_{kj}=A_{kj}$ である。よって、定理（行に関する余因子展開）を $A'$ の第 $k$ 行に使うと、次のようになる。

$$\det(A')=\sum_{j=1}^n a'_{kj}A'_{kj}=\sum_{j=1}^n a_{ij}A_{kj}=\bigl(A\cdot\mathrm{adj}(A)\bigr)_{ik}$$

$A'$ は第 $i$ 行と第 $k$ 行が等しいので、行列式の記事の命題（同じ行）より $\det(A')=0$ である。よって、この成分は $0$ である。\
以上より、$A\cdot\mathrm{adj}(A)$ の対角成分は $\det(A)$、それ以外の成分は $0$ なので、$A\cdot\mathrm{adj}(A)=\det(A)\,I$ である。

両辺を $\det(A)\ (\neq0)$ で割ると $AB=I$ を得る。このとき $\det(A)\det(B)=\det(AB)=\det(I)=1$ なので、$\det(B)\neq0$ である。\
上で示した等式は任意の $n$ 次正方行列について成り立つので、$B$ に当てはめると $B\cdot\mathrm{adj}(B)=\det(B)\,I$ である。$C=\dfrac{1}{\det(B)}\mathrm{adj}(B)$ とおくと $BC=I$ となり、結合律より次が成り立つ。

$$A=AI=A(BC)=(AB)C=IC=C$$

よって $BA=BC=I$ である。$AB=BA=I$ が示せたので、$A$ は正則で $A^{-1}=B=\dfrac{1}{\det(A)}\mathrm{adj}(A)$ である。$\square$

$n=1$ のときは $A=(a)$ で、$\det(A)=a$ です。$a\neq0$ なら $(a)\bigl(\tfrac1a\bigr)=\bigl(\tfrac1a\bigr)(a)=(1)$ なので、$\bigl(\tfrac1a\bigr)$ が $A$ の逆行列です。\
「逆行列の定義」の節では、逆行列が存在すれば $\det(A)\neq0$ であることを示しました。これと、この定理および $n=1$ の場合を合わせると、すべての $n\ge1$ について次のことがわかります。

$$A \text{ が正則（逆行列が存在する）} \iff \det(A) \neq 0$$

**2次の場合**：$A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ の余因子は、$A_{11}=d$、$A_{12}=-c$、$A_{21}=-b$、$A_{22}=a$ です。符号 $(-1)^{i+j}$ により、$i+j$ が奇数になる $A_{12}$ と $A_{21}$ にだけ負号が付きます。\
$\mathrm{adj}(A)$ の $(i,j)$ 成分は $A_{ji}$ なので、$\mathrm{adj}(A)=\begin{pmatrix}A_{11}&A_{21}\\A_{12}&A_{22}\end{pmatrix}=\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$ です。\
$\det(A)=ad-bc$ なので、定理より次の公式が得られます。

$$ad-bc\neq0 \text{ のとき} \quad \begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1} = \frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$$

$ad-bc=0$ のときは $\det(A)=0$ なので、逆行列は存在しません。

---

## 掃き出し法

余因子展開を繰り返すと、$n$ 次の行列式は $n!$ 個の項の和になります。余因子行列を作るには、$(n-1)$ 次の行列式を $n^2$ 個計算する必要があり、それぞれが $(n-1)!$ 個の項の和です。一方、次に述べる掃き出し法では、四則演算の回数は $n^3$ 程度で済みます。そのため、実際の計算では掃き出し法がよく使われます。

**掃き出し法**：$A$ の右に $I$ を並べた $n\times2n$ 行列を $(A\mid I)$ と書きます。行列式の記事の「行基本変形と基本行列」の節で定義した行基本変形を、$(A\mid I)$ に繰り返し施して左半分を $I$ にすると、右半分が $A^{-1}$ になります。

第 $1$ 列から第 $n$ 列まで順に、第 $j$ 列について次の操作を行います。

1. 第 $j$ 列の第 $j$ 行〜第 $n$ 行の成分から、$0$ でないものを $1$ つ選びます。これを**ピボット**といいます。ピボットが第 $j$ 行になければ、ピボットを含む行と第 $j$ 行を入れ替えます。
2. 第 $j$ 行をピボットの逆数倍して、ピボットを $1$ にします。
3. 第 $j$ 行以外の各行 $i$ について、第 $i$ 行の第 $j$ 列の成分を $c$ とし、第 $i$ 行から第 $j$ 行の $c$ 倍を引きます。これで、第 $j$ 列のピボット以外の成分が $0$ になります。

第 $l$ 列の処理を終えると、第 $l$ 列は第 $l$ 成分だけが $1$ で、他の成分は $0$ になります。後の第 $j$ 列（$j>l$）の操作で入れ替えたり定数倍したりする行と、定数倍して他の行から引く第 $j$ 行は、どれも第 $j$ 行〜第 $n$ 行にあり、その第 $l$ 列の成分は $0$ です。そのため、処理を終えた第 $l$ 列は後の操作で変わりません。すべての列でピボットを選べれば、左半分は $I$ になります。

**右半分が $A^{-1}$ になる理由**：行列式の記事の命題1は、基本行列 $E$ を $n$ 次正方行列 $M$ に左から掛けた $EM$ が、$E$ に対応する行基本変形を $M$ に施した行列に等しい、という主張です。その証明は、$EM$ の第 $i$ 行が $M$ の各行を $E$ の $(i,k)$ 成分倍して足したものになること（行列の積の定義）だけを使います。そのため、命題1は $M$ が $n\times2n$ 行列でも成り立ちます。つまり、行基本変形を $1$ 回施すことは、対応する基本行列 $E$ を左から掛けることと同じです。行う変形を順に $E_1,\ldots,E_k$ とし、$P=E_k\cdots E_1$ とおくと、変形全体は $P$ を左から掛けることにあたります。積 $PM$ の各列は $P$ と $M$ のその列との積で決まるので、$P$ は $(A\mid I)$ の左半分と右半分にそれぞれ掛かります。

$$P\,(A \mid I) = (PA \mid PI) = (PA \mid P)$$

左半分が $I$ になったのなら $PA=I$ で、右半分は $P$ そのものです。このとき $\det(P)\det(A)=\det(I)=1$ より $\det(A)\neq0$ なので、「n次正方行列の逆行列：余因子行列」の節の同値関係より $A^{-1}$ が存在し、

$$P = P(AA^{-1}) = (PA)A^{-1} = IA^{-1} = A^{-1}$$

となります。よって右半分は $A^{-1}$ です。

**ピボットを選べないとき**：第 $j$ 列で初めてピボットを選べなかったとします。つまり、第 $j$ 列の第 $j$ 行〜第 $n$ 行の成分がすべて $0$ です。このときの左半分を $M$ とします。ここまでに施した変形に対応する基本行列を順に $E_1,\ldots,E_m$ とし、$P=E_m\cdots E_1$ とおくと、$M=PA$ です。\
$M$ の第 $1$ 列〜第 $j-1$ 列は処理を終えているので、$I$ の第 $1$ 列〜第 $j-1$ 列と同じです。$M$ の第 $j$ 列の第 $i$ 成分を $m_i$ とします。第 $1$ 成分〜第 $j-1$ 成分が $m_1,\ldots,m_{j-1}$、第 $j$ 成分が $-1$、残りの成分が $0$ のベクトルを $\boldsymbol v$ とします。\
$M\boldsymbol v$ は、$M$ の第 $1$ 列〜第 $j-1$ 列をそれぞれ $m_1,\ldots,m_{j-1}$ 倍して足し、第 $j$ 列を引いたものです。足した部分は、第 $1$ 成分〜第 $j-1$ 成分が $m_1,\ldots,m_{j-1}$ で、残りの成分が $0$ のベクトルです。$M$ の第 $j$ 列も、第 $j$ 成分以降が $0$ なので、これと同じベクトルです。よって $M\boldsymbol v=\boldsymbol 0$ です。\
行列式の記事の「行基本変形と基本行列」の節より、各 $E_i$ には $G_iE_i=I$ となる基本行列 $G_i$ があります。$Q=G_1\cdots G_m$ とおくと、$QP=G_1\cdots G_mE_m\cdots E_1$ は内側の $G_mE_m=I$ から順に打ち消し合うので、$QP=I$ です。よって $A\boldsymbol v=QPA\boldsymbol v=QM\boldsymbol v=\boldsymbol 0$ です。\
もし $A$ が正則なら、$\boldsymbol v=A^{-1}A\boldsymbol v=A^{-1}\boldsymbol 0=\boldsymbol 0$ となり、$\boldsymbol v$ の第 $j$ 成分が $-1$ であることに反します。よって $A$ は正則でなく、「n次正方行列の逆行列：余因子行列」の節の同値関係より $\det(A)=0$ です。行き詰まった時点で、逆行列は存在しないと判定できます。\
逆に $\det(A)=0$ なら、必ずどこかの列で行き詰まります。すべての列でピボットを選べれば、左半分が $I$ になり、$\det(P)\det(A)=\det(I)=1$ より $\det(A)\neq0$ となるからです。したがって、$\det(A)=0$ なら、$A\boldsymbol v=\boldsymbol 0$ を満たす $\boldsymbol 0$ でないベクトル $\boldsymbol v$ があります。

**例題**：$A=\begin{pmatrix}2&1\\1&1\end{pmatrix}$ の逆行列を掃き出し法で求める。

$R_i$ は第 $i$ 行を表します。$R_1\leftrightarrow R_2$ は第 $1$ 行と第 $2$ 行の入れ替え、$R_2-2R_1$ は第 $2$ 行から第 $1$ 行の $2$ 倍を引く操作、$-R_2$ は第 $2$ 行を $-1$ 倍する操作です。\
第 $1$ 列では、ピボットに $2$ を選んでもかまいません。ここでは手順 $2$ で分数が出ないように $1$ を選び、第 $1$ 行と第 $2$ 行を入れ替えます（手順 $1$）。ピボットはすでに $1$ なので、手順 $2$ は不要です。続けて、第 $2$ 行から第 $1$ 行の $2$ 倍を引きます（手順 $3$）。

$$\left(\begin{array}{cc|cc}2&1&1&0\\1&1&0&1\end{array}\right)\xrightarrow{R_1\leftrightarrow R_2}\left(\begin{array}{cc|cc}1&1&0&1\\2&1&1&0\end{array}\right)\xrightarrow{R_2-2R_1}\left(\begin{array}{cc|cc}1&1&0&1\\0&-1&1&-2\end{array}\right)$$

第 $2$ 列のピボットは第 $2$ 行の $-1$ です。第 $2$ 行を $-1$ 倍し（手順 $2$）、第 $1$ 行から第 $2$ 行の $1$ 倍を引きます（手順 $3$）。

$$\left(\begin{array}{cc|cc}1&1&0&1\\0&-1&1&-2\end{array}\right)\xrightarrow{-R_2}\left(\begin{array}{cc|cc}1&1&0&1\\0&1&-1&2\end{array}\right)\xrightarrow{R_1-R_2}\left(\begin{array}{cc|cc}1&0&1&-1\\0&1&-1&2\end{array}\right)$$

よって $A^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$。$\det(A)=2\times1-1\times1=1$ なので、$2$ 次の公式 $\dfrac{1}{1}\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$ と一致することも確認できます。

---

## 連立方程式への応用

$A$ を $n$ 次正方行列とし、連立方程式 $A\boldsymbol{x} = \boldsymbol{b}$ を考えます。$A$ が正則（$\det(A)\neq0$）なら、解はただ1つで $\boldsymbol{x} = A^{-1}\boldsymbol{b}$ です。

- **解はこれに限られる**：$\boldsymbol{x}$ が解なら、$A\boldsymbol{x}=\boldsymbol{b}$ の両辺に左から $A^{-1}$ を掛けて $A^{-1}A\boldsymbol{x} = A^{-1}\boldsymbol{b}$、すなわち $\boldsymbol{x} = A^{-1}\boldsymbol{b}$ です。
- **実際に解である**：$A(A^{-1}\boldsymbol{b}) = (AA^{-1})\boldsymbol{b} = I\boldsymbol{b} = \boldsymbol{b}$ です。

**例**：掃き出し法の例題の $A$ と $\boldsymbol{b}=\begin{pmatrix}3\\2\end{pmatrix}$ を考えます。$\boldsymbol{x}=\begin{pmatrix}x\\y\end{pmatrix}$ とおくと、$A\boldsymbol{x}=\boldsymbol{b}$ は連立方程式 $2x+y=3,\ x+y=2$ を表します。その解は

$$\boldsymbol{x}=A^{-1}\boldsymbol{b}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}\begin{pmatrix}3\\2\end{pmatrix}=\begin{pmatrix}1\\1\end{pmatrix}$$

となります。実際に $x=1,\ y=1$ を元の連立方程式に代入すると $2\times1+1=3$、$1+1=2$ となり、成り立つことが確認できます。

$\det(A)=0$ のときは $A^{-1}$ が存在しないので、この方法は使えません。このとき、掃き出し法の節で示したとおり、$A\boldsymbol v=\boldsymbol 0$ を満たす $\boldsymbol 0$ でないベクトル $\boldsymbol v$ があります。$\boldsymbol x_0$ が解なら、任意の実数 $t$ について $A(\boldsymbol x_0+t\boldsymbol v)=A\boldsymbol x_0+tA\boldsymbol v=\boldsymbol b$ なので、$\boldsymbol x_0+t\boldsymbol v$ もすべて解です。したがって、$\det(A)=0$ のとき、連立方程式は解をもたないか無数の解をもち、解がただ $1$ つに定まることはありません。例えば $A=\begin{pmatrix}1&1\\1&1\end{pmatrix}$（$\det(A)=0$）では、$x+y=1,\ x+y=2$ には解がありません。$x+y=1,\ x+y=1$ には、任意の実数 $t$ について $(x,y)=(t,1-t)$ という無数の解があります。

---

## まとめ

逆行列は、掛けると単位行列になる「変換を打ち消す」行列です。逆行列が存在することと、行列式が $0$ でないことは同値です。余因子展開と、同じ行を $2$ つもつ行列の行列式が $0$ であることから $A\cdot\mathrm{adj}(A)=\det(A)I$ を示すと、余因子行列を使った逆行列の公式が導けます。実用上は掃き出し法で求めることが多く、連立方程式を解く手段としても使えます。

---

## 関連ページ

- [固有値](eigenvalues.md)
