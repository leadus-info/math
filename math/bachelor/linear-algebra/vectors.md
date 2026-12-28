---
title: ベクトル
description: "大きさと向きを持つベクトルを成分表示で扱い、ノルム・内積の幾何学的意味と線形独立の概念を理解したうえで、多項式や行列も含む一般のベクトル空間を定義し、基底と次元を導入する"
goal: "ベクトルを成分表示で扱い、内積の幾何学的意味と線形独立の概念を理解して、一般のベクトル空間とその基底・次元を説明できるようになる"
tags: [math, linear-algebra, vectors]
stage: bachelor
subject: 線形代数
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 発展編
    path: ../index.md
  - title: ベクトル
    path: vectors.md
requires:
  - title: 空間座標とベクトル
    path: ../../advanced/geometry/space-vectors.md
  - title: 環と体
    path: ../algebra/abstract-rings-fields.md
---

## 成分表示と基本演算

前提記事「空間座標とベクトル」では、ベクトルを大きさと向きをもつ矢印 $\vec{a}$ として捉えました。そのうえで、矢印を成分で表し、和と実数倍を成分ごとに計算しました。この記事では、$\vec{a}$ を太字で $\boldsymbol{a}$ と書き、実数倍をスカラー倍と呼びます。

多変数のデータや多元連立方程式を扱うには、$2$ 次元・$3$ 次元だけでは足りません。そこで、成分の個数を $n$ に一般化した $n$ 次元ベクトルを考えます。実数 $n$ 個の組 $(a_1,\ldots,a_n)$ 全体の集合を $\mathbb{R}^n$ と書き、その元を $n$ 次元ベクトルといいます。

$$\boldsymbol{a} = (a_1, a_2, \ldots, a_n) \in \mathbb{R}^n$$

**加法**：$\boldsymbol{a} + \boldsymbol{b} = (a_1+b_1, \ldots, a_n+b_n)$

**スカラー倍**：$c\boldsymbol{a} = (ca_1, \ldots, ca_n)$

幾何学的には、$\boldsymbol{a}$ の始点を原点に置き、$\boldsymbol{b}$ の始点を $\boldsymbol{a}$ の終点に置くと、原点から $\boldsymbol{b}$ の終点までを結んだ矢印が $\boldsymbol{a} + \boldsymbol{b}$ を表します。

---

## ノルムと内積

$\boldsymbol{a}\in\mathbb{R}^n$ に対して、次の量を $\boldsymbol{a}$ の**ノルム**といいます。ノルムは、前提記事の大きさ $|\vec{a}|$ を $n$ 次元に一般化したもので、ベクトルの長さを表します。

$$\|\boldsymbol{a}\| = \sqrt{a_1^2 + \cdots + a_n^2}$$

**内積**：$\boldsymbol{a},\boldsymbol{b}\in\mathbb{R}^n$ の内積を、成分を使って次のように定めます。

$$\boldsymbol{a} \cdot \boldsymbol{b} = a_1 b_1 + \cdots + a_n b_n$$

$n=2,3$ の場合は、前提記事「空間座標とベクトル」で、この成分の式が $|\vec{a}||\vec{b}|\cos\theta$ と一致することを余弦定理から確かめました。一方、$n\ge4$ では角を図で測ることができません。そこで逆に、内積を使ってなす角を定めます。そのために、次の定理を使います。

**定理**（コーシー・シュワルツの不等式）：任意の $\boldsymbol{a},\boldsymbol{b}\in\mathbb{R}^n$ について、次が成り立つ。

$$|\boldsymbol{a}\cdot\boldsymbol{b}|\le\|\boldsymbol{a}\|\|\boldsymbol{b}\|$$

**証明**：$\boldsymbol{b}=\boldsymbol{0}$ のときは、両辺とも $0$ です。$\boldsymbol{b}\ne\boldsymbol{0}$ とすると、$\|\boldsymbol{b}\|>0$ です。実数 $t$ について、$\boldsymbol{a}-t\boldsymbol{b}$ のノルムの $2$ 乗を成分で展開すると、次のようになります。

$$
\begin{aligned}
\|\boldsymbol{a}-t\boldsymbol{b}\|^2&=\sum_i(a_i-tb_i)^2\\
&=\sum_i a_i^2-2t\sum_i a_ib_i+t^2\sum_i b_i^2\\
&=\|\boldsymbol{a}\|^2-2t(\boldsymbol{a}\cdot\boldsymbol{b})+t^2\|\boldsymbol{b}\|^2
\end{aligned}
$$

左辺は $2$ 乗の和なので、どの $t$ についても $0$ 以上です。$t=\dfrac{\boldsymbol{a}\cdot\boldsymbol{b}}{\|\boldsymbol{b}\|^2}$ を代入すると、次が得られます。

$$0\le\|\boldsymbol{a}\|^2-\frac{(\boldsymbol{a}\cdot\boldsymbol{b})^2}{\|\boldsymbol{b}\|^2}$$

両辺に $\|\boldsymbol{b}\|^2$ を掛けると $(\boldsymbol{a}\cdot\boldsymbol{b})^2\le\|\boldsymbol{a}\|^2\|\boldsymbol{b}\|^2$ です。両辺は $0$ 以上なので、平方根をとれば定理の不等式になります。$\square$

$\boldsymbol{a},\boldsymbol{b}$ がどちらも $\boldsymbol{0}$ でないとき、定理の両辺を $\|\boldsymbol{a}\|\|\boldsymbol{b}\|$ で割ると、次が成り立ちます。

$$-1\le\frac{\boldsymbol{a}\cdot\boldsymbol{b}}{\|\boldsymbol{a}\|\|\boldsymbol{b}\|}\le1$$

$\cos\theta$ は、$0\le\theta\le\pi$ の範囲で $1$ から $-1$ まで減少し、$-1$ 以上 $1$ 以下のどの値もちょうど $1$ 回ずつとります。そこで、次の式を満たす $\theta$（$0\le\theta\le\pi$）を、$\boldsymbol{a}$ と $\boldsymbol{b}$ の**なす角**と定めます。$\pi$ は $180°$ のことで、この範囲は前提記事の $0°\le\theta\le180°$ と同じです。

$$\cos\theta=\frac{\boldsymbol{a}\cdot\boldsymbol{b}}{\|\boldsymbol{a}\|\|\boldsymbol{b}\|}$$

$n=2,3$ では、前提記事で確かめた $\boldsymbol{a}\cdot\boldsymbol{b}=\|\boldsymbol{a}\|\|\boldsymbol{b}\|\cos\theta$ より、この $\theta$ は矢印のなす角と一致します。

$\boldsymbol{a},\boldsymbol{b}$ がどちらも $\boldsymbol{0}$ でないとき、内積の符号は $\cos\theta$ の符号と同じです。したがって、内積が $0$ なら $\theta=\pi/2$、正なら $\theta<\pi/2$、負なら $\theta>\pi/2$ です。どちらかが $\boldsymbol{0}$ のときは、なす角は定めませんが、内積は必ず $0$ になります。内積の値そのものはノルムの大きさにも左右されますが、符号は $2$ つのベクトルの向きの関係だけで決まります。

**例**：$\boldsymbol{a}=(1,2)$、$\boldsymbol{b}=(3,-1)$ のとき、$\boldsymbol{a}\cdot\boldsymbol{b}=1\times3+2\times(-1)=1$ です。$\|\boldsymbol{a}\|=\sqrt5$、$\|\boldsymbol{b}\|=\sqrt{10}$ なので、$\cos\theta=\dfrac{1}{\sqrt5\sqrt{10}}=\dfrac{1}{5\sqrt2}>0$ です。したがって、なす角は $\pi/2$ より小さくなります。

---

## 線形独立

ベクトル $\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k\in\mathbb{R}^n$ と実数 $c_1,\ldots,c_k$ から作った次の形のベクトルを、$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ の**線形結合**といいます。

$$c_1\boldsymbol{v}_1+\cdots+c_k\boldsymbol{v}_k$$

**定義**：ベクトル $\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k\in\mathbb{R}^n$ が**線形独立**であるとは、次が成り立つことです。

$$c_1\boldsymbol{v}_1 + \cdots + c_k\boldsymbol{v}_k = \boldsymbol{0} \implies c_1 = \cdots = c_k = 0$$

線形独立でないとき、$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ は**線形従属**であるといいます。つまり、少なくとも $1$ つが $0$ でない係数で線形結合が $\boldsymbol{0}$ になるとき、線形従属です。$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ は番号の付いた並びであり、同じベクトルが $2$ 回現れてもかまいません。例えば $\boldsymbol{v}_1=\boldsymbol{v}_2$ なら、$1\boldsymbol{v}_1+(-1)\boldsymbol{v}_2=\boldsymbol{0}$ なので線形従属です。

**命題**：$k\ge2$ のとき、ベクトル $\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ が線形従属であることは、ある $\boldsymbol{v}_j$ が残りの $k-1$ 個のベクトルの線形結合で表せることと同値である。

**証明**：線形従属であるとします。すると、$c_1\boldsymbol{v}_1+\cdots+c_k\boldsymbol{v}_k=\boldsymbol{0}$ を満たし、少なくとも $1$ つが $0$ でない係数 $c_1,\ldots,c_k$ があります。$c_j\ne0$ とします。この式の両辺を $c_j$ で割り、$\boldsymbol{v}_j$ 以外の項を右辺に移項すると、次の式が得られます。

$$\boldsymbol{v}_j=\sum_{i\ne j}\left(-\frac{c_i}{c_j}\right)\boldsymbol{v}_i$$

逆に、$\boldsymbol{v}_j=\sum_{i\ne j}d_i\boldsymbol{v}_i$ と表せるとします。右辺を左辺に移項すると $\sum_{i\ne j}d_i\boldsymbol{v}_i+(-1)\boldsymbol{v}_j=\boldsymbol{0}$ です。$\boldsymbol{v}_j$ の係数 $-1$ は $0$ でないので、$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ は線形従属です。$\square$

言い換えると、$k\ge2$ のとき、線形独立であることは、どのベクトルも残りのベクトルの線形結合で表せないことと同値です。

$k=1$ のときは「残りのベクトル」がないので、定義に戻ります。$c\boldsymbol{v}=\boldsymbol{0}$ で $c\ne0$ なら、両辺を $c$ で割って $\boldsymbol{v}=\boldsymbol{0}$ です。したがって、$1$ 個のベクトル $\boldsymbol{v}$ が線形独立であることは、$\boldsymbol{v}\ne\boldsymbol{0}$ と同値です。また、零ベクトルを含む組は、零ベクトルの係数を $1$、他の係数を $0$ とすれば線形結合が $\boldsymbol{0}$ になるので、必ず線形従属です。

---

## 線形独立なベクトルの個数

$\mathbb{R}^n$ の線形独立なベクトルの組は最大 $n$ 個です。これを示すために、連立 $1$ 次方程式についての次の補題を使います。

**補題**：未知数の個数が式の本数より多く、右辺がすべて $0$ の連立 $1$ 次方程式は、未知数のうち少なくとも $1$ つが $0$ でない解をもつ。

**証明**：式の本数 $m$ についての帰納法で示します。未知数を $x_1,\ldots,x_q$ とし、$q>m$ とします。第 $i$ 式を $a_{i,1}x_1+\cdots+a_{i,q}x_q=0$ とします。係数がすべて $0$ の式が含まれていてもかまいません。

- $x_1$ の係数 $a_{1,1},\ldots,a_{m,1}$ がすべて $0$ の場合：$x_1=1$、$x_2=\cdots=x_q=0$ とすれば、すべての式が成り立ちます。
- $x_1$ の係数が $0$ でない式がある場合：式の順番を入れ替えて、$a_{1,1}\ne0$ とします。第 $1$ 式を $a_{1,1}$ で割って移項すると、次の式が得られます。
  $$x_1=-\frac{a_{1,2}x_2+\cdots+a_{1,q}x_q}{a_{1,1}}$$
  これを第 $2$ 式から第 $m$ 式に代入すると、未知数が $x_2,\ldots,x_q$ の $q-1$ 個、式が $m-1$ 本の、右辺がすべて $0$ の連立 $1$ 次方程式になります。$q-1>m-1$ です。$m=1$ なら代入先の式はないので、$x_2=1$、$x_3=\cdots=x_q=0$ とします。$m\ge2$ なら、帰納法の仮定より、$x_2,\ldots,x_q$ のうち少なくとも $1$ つが $0$ でない解があります。どちらの場合も、$x_1$ は第 $1$ 式を $a_{1,1}$ で割って得た $x_1$ の式で定めます。第 $1$ 式は $x_1$ の決め方から成り立ち、第 $2$ 式から第 $m$ 式は代入後の式が成り立つことから成り立ちます。$x_2,\ldots,x_q$ のどれかが $0$ でないので、これが求める解です。$\square$

$k>n$ 個のベクトル $\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k\in\mathbb{R}^n$ を、$\boldsymbol{v}_j=(v_{j,1},\ldots,v_{j,n})$ と成分で書きます。$c_1\boldsymbol{v}_1+\cdots+c_k\boldsymbol{v}_k=\boldsymbol{0}$ を成分ごとに書くと、次の $n$ 本の式になります。

$$c_1v_{1,i}+c_2v_{2,i}+\cdots+c_kv_{k,i}=0\quad(i=1,\ldots,n)$$

未知数は $c_1,\ldots,c_k$ の $k$ 個で、式の本数 $n$ より多くなっています。そのため、補題より、すべてが $0$ ではない解があります。したがって、$n+1$ 個以上のベクトルは必ず線形従属です。

一方、第 $i$ 成分だけが $1$ で他の成分が $0$ のベクトルを $\boldsymbol{e}_i$ とすると、$c_1\boldsymbol{e}_1+\cdots+c_n\boldsymbol{e}_n=(c_1,\ldots,c_n)$ です。これが $\boldsymbol{0}$ なら $c_1=\cdots=c_n=0$ なので、$\boldsymbol{e}_1,\ldots,\boldsymbol{e}_n$ は線形独立です。例えば $\mathbb{R}^2$ では、$(1,0)$ と $(0,1)$ が線形独立です。以上より、$\mathbb{R}^n$ の線形独立なベクトルの組は最大 $n$ 個で、ちょうど $n$ 個の組が存在します。

---

## 一般のベクトル空間

大きさと向きをもつ矢印は、$\mathbb{R}^2$ と $\mathbb{R}^3$ でのベクトルの描像です。一般のベクトル空間では、大きさや向きは考えません。ベクトルに求めるのは、加法とスカラー倍が満たす計算規則だけです。こう定義すると、矢印で表せない対象も同じ枠組みで扱えます。共通の理論を一度示せば、個々の対象について加法やスカラー倍の性質を毎回議論し直す必要がなくなります。

**定義**：$F$ を体とします。体の定義は前提記事「環と体」を参照してください。集合 $V$ に、加法 $V\times V\to V$、$(\boldsymbol{u},\boldsymbol{v})\mapsto\boldsymbol{u}+\boldsymbol{v}$ と、スカラー倍 $F\times V\to V$、$(s,\boldsymbol{v})\mapsto s\boldsymbol{v}$ が定められていて、次の $2$ つの条件を満たすとき、$V$ を $F$ 上の**ベクトル空間**といいます。$V$ の元をベクトル、$F$ の元をスカラーと呼びます。

1. $(V,+)$ は可換群である。加法の単位元を零ベクトル $\boldsymbol{0}$ と書き、$\boldsymbol{v}$ の加法の逆元を $-\boldsymbol{v}$ と書く。零ベクトル $\boldsymbol{0}\in V$ と体の零元 $0\in F$ は一般には別の集合の元なので、太字と細字で書き分ける。
2. 任意の $s,t\in F$ と任意の $\boldsymbol{u},\boldsymbol{v}\in V$ について、次が成り立つ。ここで $1$ は $F$ の乗法の単位元である。
   - $s(t\boldsymbol{v})=(st)\boldsymbol{v}$
   - $1\boldsymbol{v}=\boldsymbol{v}$
   - $s(\boldsymbol{u}+\boldsymbol{v})=s\boldsymbol{u}+s\boldsymbol{v}$、$(s+t)\boldsymbol{v}=s\boldsymbol{v}+t\boldsymbol{v}$

節「成分表示と基本演算」の $\mathbb{R}^n$ は、そこで定めた加法とスカラー倍について $\mathbb{R}$ 上のベクトル空間です。零ベクトルは $(0,\ldots,0)$ で、どの条件も成分ごとの実数の計算規則から従います。実数係数の多項式全体、$m\times n$ 実行列全体、区間 $[a,b]$ 上の実数値連続関数全体は、いずれも通常の和と実数倍について $\mathbb{R}$ 上のベクトル空間です。例として、$2$ 次以下の実数係数多項式全体を $V$ とします。多項式は慣習どおり細字で書きます。$V$ の元 $p=c_0+c_1x+c_2x^2$、$q=d_0+d_1x+d_2x^2$ について、加法を係数ごとの和で定めます。

$$p+q=(c_0+d_0)+(c_1+d_1)x+(c_2+d_2)x^2$$

実数 $s$ によるスカラー倍は、各係数を $s$ 倍したものと定めます。

$$sp=(sc_0)+(sc_1)x+(sc_2)x^2$$

加法の交換律 $p+q=q+p$ は、係数ごとに $c_i+d_i=d_i+c_i$ が成り立つことから従います。零ベクトルは零多項式 $0+0x+0x^2$ です。$p$ の逆元は、各係数の符号を反転した多項式 $-p=(-c_0)+(-c_1)x+(-c_2)x^2$ です。分配律 $s(p+q)=sp+sq$ も、係数ごとに $s(c_i+d_i)=sc_i+sd_i$ が成り立つことから従います。残りの条件も、同じように係数ごとの実数の計算規則から確かめられます。

### 基底と次元

節「線形独立」で定義した線形結合・線形独立・線形従属は、$\mathbb{R}^n$ を $V$ に、実数の係数を $F$ の元に置き換えれば、一般のベクトル空間でもそのまま意味をもちます。

$V$ のすべてのベクトルが $\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ の線形結合で表せるとき、$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ は $V$ を**張る**といいます。線形独立で $V$ を張るベクトルの組を、$V$ の**基底**といいます。本記事の基底は、このように有限個のベクトルからなる組です。ただし、$V=\{\boldsymbol{0}\}$ のときは、ベクトルを $1$ つも含まない組を基底とみなします。

**定理**：ベクトル空間 $V$ が基底をもつならば、$V$ のどの基底も同じ個数のベクトルからなる。

証明の前に、$2$ つのことを確かめます。$1$ つ目に、任意の $\boldsymbol{v}\in V$ について $0\boldsymbol{v}=\boldsymbol{0}$ です。分配律より $0\boldsymbol{v}=(0+0)\boldsymbol{v}=0\boldsymbol{v}+0\boldsymbol{v}$ なので、両辺に $-(0\boldsymbol{v})$ を加えれば得られます。$2$ つ目に、節「線形独立なベクトルの個数」の補題は、係数と未知数が体 $F$ の元でも成り立ちます。補題の証明が使っているのは、足し算・掛け算と、$0$ でない係数による割り算だけだからです。

**証明**：$V=\{\boldsymbol{0}\}$ のとき、ベクトルを $1$ つ以上含む組は $\boldsymbol{0}$ を含みます。$1\boldsymbol{0}=\boldsymbol{0}$ なので、その組は線形従属です。したがって、基底はベクトルを $1$ つも含まない組だけです。

$V\ne\{\boldsymbol{0}\}$ とし、$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ と $\boldsymbol{w}_1,\ldots,\boldsymbol{w}_l$ を $V$ の基底とします。$l>k$ と仮定して、矛盾を導きます。$\boldsymbol{v}_1,\ldots,\boldsymbol{v}_k$ は $V$ を張るので、各 $\boldsymbol{w}_j$ は $F$ の元 $a_{i,j}$ を使って次のように表せます。

$$\boldsymbol{w}_j=a_{1,j}\boldsymbol{v}_1+\cdots+a_{k,j}\boldsymbol{v}_k\quad(j=1,\ldots,l)$$

$c_1\boldsymbol{w}_1+\cdots+c_l\boldsymbol{w}_l$ にこれを代入して整理すると、$\boldsymbol{v}_i$ の係数は $a_{i,1}c_1+\cdots+a_{i,l}c_l$ になります。そこで、$c_1,\ldots,c_l$ を未知数とする次の $k$ 本の式を考えます。

$$a_{i,1}c_1+\cdots+a_{i,l}c_l=0\quad(i=1,\ldots,k)$$

未知数は $l$ 個で、式の本数 $k$ より多いので、補題より、すべてが $0$ ではない解があります。この解について、$c_1\boldsymbol{w}_1+\cdots+c_l\boldsymbol{w}_l=0\boldsymbol{v}_1+\cdots+0\boldsymbol{v}_k=\boldsymbol{0}$ です。これは $\boldsymbol{w}_1,\ldots,\boldsymbol{w}_l$ が線形独立であることに反するので、$l\le k$ です。$2$ つの基底の役割を入れ替えると、同じ議論で $k\le l$ も得られます。よって $k=l$ です。$\square$

この定理により、基底をもつ $V$ では、基底に含まれるベクトルの個数が基底の選び方によらず定まります。この個数を $V$ の**次元**といい、$\dim V$ と書きます。特に、$\dim\{\boldsymbol{0}\}=0$ です。この定理と証明は、齋藤正彦『線型代数入門』（東京大学出版会、$1966$ 年）などの標準的な教科書にあります。

$\mathbb{R}^n$ では、任意の $\boldsymbol{x}=(x_1,\ldots,x_n)$ が $\boldsymbol{x}=x_1\boldsymbol{e}_1+\cdots+x_n\boldsymbol{e}_n$ と表せるので、$\boldsymbol{e}_1,\ldots,\boldsymbol{e}_n$ は $\mathbb{R}^n$ を張ります。節「線形独立なベクトルの個数」で示したとおり、$\boldsymbol{e}_1,\ldots,\boldsymbol{e}_n$ は線形独立でもあります。よって $\boldsymbol{e}_1,\ldots,\boldsymbol{e}_n$ は $\mathbb{R}^n$ の基底であり、$\dim\mathbb{R}^n=n$ です。

$2$ 次以下の実数係数多項式全体 $V$ では、$1,x,x^2$ が基底です。$V$ の元はすべて $c_0\cdot1+c_1x+c_2x^2$ の形なので、$1,x,x^2$ は $V$ を張ります。$c_0\cdot1+c_1x+c_2x^2$ が零多項式なら $c_0=c_1=c_2=0$ なので、$1,x,x^2$ は線形独立です。よって $\dim V=3$ です。一方、実数係数の多項式全体は、どんな有限個の多項式でも張れません。有限個の多項式の線形結合に現れる $x$ の指数は、もとの多項式に現れる指数のどれかなので、それらのどれよりも大きい指数 $N$ をとると、$x^N$ は表せないからです。したがって、多項式全体は有限個のベクトルからなる基底をもたず、本記事では次元を定めません。基底を無限個のベクトルの集合まで広げて考えると、$1,x,x^2,\ldots$ が多項式全体の基底になります。

---

## まとめ

$\mathbb{R}^n$ のベクトルは実数 $n$ 個の組で表され、加法とスカラー倍は成分ごとに計算できます。$\mathbb{R}^n$ にはさらにノルムと内積があり、零ベクトルでない $2$ つのベクトルのなす角は内積から定まります。内積の符号は、なす角が直角より小さいか大きいかを表します。$2$ 個以上のベクトルが線形独立であることは、どのベクトルも残りのベクトルの線形結合で表せないことと同値です。$\mathbb{R}^n$ の線形独立なベクトルの組は最大 $n$ 個です。

一般のベクトル空間は、加法とスカラー倍が満たす計算規則だけで定義されます。線形独立と基底は一般のベクトル空間でも意味をもち、基底をもつ空間では次元も定まります。ノルムと内積は一般のベクトル空間の定義には含まれず、$\mathbb{R}^n$ に備わる追加の構造です。

---

## 関連ページ

- [行列](matrices.md)
- [線形写像](linear-maps.md)
