---
title: 行列の積
description: "行列の積を、行列が定める写像の合成を1つの行列で表すものとして定義し、成分の計算方法を例で扱う。単位行列との積と結合律を示し、積が一般に交換律を満たさないことを具体例で確かめる"
goal: "行列の積の定義を理解し、計算できるようになる"
tags: [math, linear-algebra, matrices]
stage: bachelor
subject: 線形代数
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 発展編
    path: ../index.md
  - title: 行列の積
    path: matrices-product.md
requires:
  - title: 行列
    path: matrices.md
---

## 行列の積の定義

$(m \times n)$ 行列 $A$ と、成分を縦に並べた $n$ 次元ベクトル $\boldsymbol{x}$ の積 $A\boldsymbol{x}$ は、第 $i$ 成分が次の式で与えられる $m$ 次元ベクトルです。ここで、ベクトル $\boldsymbol{v}$ の第 $i$ 成分を $(\boldsymbol{v})_i$ と書きます。

$$(A\boldsymbol{x})_i = \sum_{j=1}^n a_{ij} x_j \qquad (i=1,\dots,m)$$

この積により、$A$ は $n$ 次元ベクトル $\boldsymbol{x}$ を $m$ 次元ベクトル $A\boldsymbol{x}$ に移す写像を定めます。\
$B$ を $(n \times p)$ 行列とすると、$B$ は $p$ 次元ベクトル $\boldsymbol{x}$ を $n$ 次元ベクトル $B\boldsymbol{x}$ に移します。$A$ は $B\boldsymbol{x}$ をさらに $m$ 次元ベクトル $A(B\boldsymbol{x})$ に移します。\
このように、先に $B$ で写し、次に $A$ で写す写像を、$B$ が定める写像と $A$ が定める写像の**合成**といいます。この合成を $1$ つの行列で表すために、行列の積を次のように定めます。

**定義**：$(m \times n)$ 行列 $A$ と $(n \times p)$ 行列 $B$ の積 $AB$ を、$(i,j)$ 成分が次の式で与えられる $(m \times p)$ 行列と定める。

$$(AB)_{ij} = \sum_{k=1}^n a_{ik} b_{kj} \qquad (i=1,\dots,m,\ j=1,\dots,p)$$

$(AB)_{ij}$ は、$A$ の第 $i$ 行に並ぶ $n$ 個の成分と $B$ の第 $j$ 列に並ぶ $n$ 個の成分を、$1$ 番目どうし、$2$ 番目どうし、…と掛けて足したものです。\
積 $AB$ は、$A$ の列の個数と $B$ の行の個数が等しいときだけ定義します。等しくないと、成分を $1$ つずつ組にして掛けられないためです。

積が合成を表すことを、式で確かめます。\
**命題**：任意の $p$ 次元ベクトル $\boldsymbol{x}$ について、$(AB)\boldsymbol{x} = A(B\boldsymbol{x})$ が成り立つ。

**証明**：$i=1,\dots,m$ について、両辺の第 $i$ 成分を比べます。

$$\begin{aligned}
((AB)\boldsymbol{x})_i &= \sum_{j=1}^p (AB)_{ij} x_j \qquad\text{（行列とベクトルの積の成分の式）} \\
&= \sum_{j=1}^p \Bigl(\sum_{k=1}^n a_{ik} b_{kj}\Bigr) x_j \qquad\text{（積の定義）} \\
&= \sum_{j=1}^p \sum_{k=1}^n a_{ik} b_{kj} x_j \qquad\text{（分配法則）} \\
&= \sum_{k=1}^n \sum_{j=1}^p a_{ik} b_{kj} x_j \qquad\text{（有限個の項の和なので、足す順番を入れ替えてよい）} \\
&= \sum_{k=1}^n a_{ik} \Bigl(\sum_{j=1}^p b_{kj} x_j\Bigr) \qquad\text{（}a_{ik}\text{ は }j\text{ によらない）} \\
&= \sum_{k=1}^n a_{ik} (B\boldsymbol{x})_k \qquad\text{（行列とベクトルの積の成分の式）} \\
&= (A(B\boldsymbol{x}))_i \qquad\text{（同じ式を }A\text{ と }B\boldsymbol{x}\text{ に使う）}
\end{aligned}$$

すべての $i$ について成分が等しいので、$(AB)\boldsymbol{x}$ と $A(B\boldsymbol{x})$ はベクトルとして等しくなります。$\square$

証明の $2$ 行目に現れる $\sum_{k=1}^n a_{ik}b_{kj}$ は、$A(B\boldsymbol{x})$ の第 $i$ 成分を $x_1,\dots,x_p$ ごとにまとめたときの $x_j$ の係数です。積の定義の式は、この命題が成り立つように選ばれています。

> [!IMPORTANT]
> 積 $AB$ は、先に $B$ で写し、次に $A$ で写す合成を表す行列であり、$(AB)\boldsymbol{x}=A(B\boldsymbol{x})$ が成り立つ。

---

## 行列の積の計算

例えば、$A=\begin{pmatrix}1&0&2\\0&1&1\end{pmatrix}$、$B=\begin{pmatrix}1&2\\0&1\\3&0\end{pmatrix}$ とすると、次のようになります。

$$AB=\begin{pmatrix}1\cdot1+0\cdot0+2\cdot3&1\cdot2+0\cdot1+2\cdot0\\0\cdot1+1\cdot0+1\cdot3&0\cdot2+1\cdot1+1\cdot0\end{pmatrix}=\begin{pmatrix}7&2\\3&1\end{pmatrix}$$

$(1,1)$ 成分の $7$ は、$A$ の第 $1$ 行の $1,0,2$ と $B$ の第 $1$ 列の $1,0,3$ から計算されています。$A$ は $(2\times3)$ 行列、$B$ は $(3\times2)$ 行列なので、$AB$ は $(2\times2)$ 行列になります。

成分を縦に並べた $n$ 次元ベクトルを $(n\times1)$ 行列とみなすと、$A\boldsymbol{x}$ は、積の定義で $p=1$ とした場合と同じ計算になります。例えば、次のようになります。

$$\begin{pmatrix}1&2\\3&4\end{pmatrix}\begin{pmatrix}5\\6\end{pmatrix}=\begin{pmatrix}1\cdot5+2\cdot6\\3\cdot5+4\cdot6\end{pmatrix}=\begin{pmatrix}17\\39\end{pmatrix}$$

> [!NOTE]
> $(AB)_{ij}$ は、$A$ の第 $i$ 行と $B$ の第 $j$ 列の成分を順に掛けて足したものである。積 $AB$ は、$A$ の列の個数と $B$ の行の個数が等しいときだけ定義される。

---

## 積と交換律

実数の掛け算では、どんな $a$、$b$ についても $ab=ba$ が成り立ちます。この性質を**交換律**といいます。

$A$ が $(m\times n)$ 行列のとき、$AB$ と $BA$ がともに定義されて同じ型になるのは、$B$ が $(n\times m)$ 行列で、さらに $m=n$ のときに限ります。つまり、$A$ と $B$ がどちらも $(n\times n)$ 行列のときです。\
「行列の積の計算」節の例では、$AB$ は $(2\times2)$ 行列、$BA$ は $(3\times3)$ 行列で、型が異なります。

$AB$ は先に $B$ で写し、次に $A$ で写す合成を表します。$BA$ は先に $A$ で写し、次に $B$ で写す合成を表します。\
写す順番を入れ替えると結果が変わることがあるので、$AB$ と $BA$ も一般には等しくないと予想されます。実際に、次の例では並び順を入れ替えると積が変わります。

$R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ は、平面上のベクトルを原点を中心に反時計回りに $90^\circ$ 回転させる行列です。\
$D=\begin{pmatrix}2&0\\0&1\end{pmatrix}$ は、$(x,y)$ を $(2x,y)$ に移し、$x$ 成分だけを $2$ 倍する行列です。

$$RD=\begin{pmatrix}0&-1\\1&0\end{pmatrix}\begin{pmatrix}2&0\\0&1\end{pmatrix}=\begin{pmatrix}0&-1\\2&0\end{pmatrix}, \qquad DR=\begin{pmatrix}2&0\\0&1\end{pmatrix}\begin{pmatrix}0&-1\\1&0\end{pmatrix}=\begin{pmatrix}0&-2\\1&0\end{pmatrix}$$

ベクトル $(1,0)$ は、$RD$ では先に $D$ で $(2,0)$ に、次に $R$ で $(0,2)$ に移ります。\
$DR$ では、先に $R$ で $(0,1)$ に移り、次に $D$ で写しても $(0,1)$ のままです。

> [!IMPORTANT]
> 行列の積は一般に交換律を満たさない。$AB\neq BA$ となることがあるので、積の並び順を入れ替えてはいけない。

---

## 単位行列

行列の積には、実数の掛け算における $1$ に相当する特別な行列が存在します。行の数と列の数が等しい行列を**正方行列**といいます。$n$ 行 $n$ 列の正方行列を **$n$ 次正方行列**といいます。

正方行列で、左上から右下に並ぶ成分($(1,1)$ 成分、$(2,2)$ 成分、…)を**対角成分**といいます。\
対角成分がすべて $1$ で、それ以外の成分がすべて $0$ である正方行列を**単位行列**といいます。単位行列を $I$ と表します。$n$ 次正方行列である単位行列を、$n$ 次単位行列といいます。例えば $2$ 次単位行列は $I=\begin{pmatrix}1&0\\0&1\end{pmatrix}$ です。

**定理**：$n$ 次正方行列 $A$ と $n$ 次単位行列 $I$ について、$AI = IA = A$ が成り立つ。

**証明**：$I$ の $(k,j)$ 成分は、$k=j$ のとき $1$、それ以外のとき $0$ です。そのため、$(AI)_{ij}$ の和では $k=j$ の項だけが残ります。

$$\begin{aligned}
(AI)_{ij} &= \sum_{k=1}^n a_{ik} I_{kj} \qquad\text{（積の定義）} \\
&= a_{ij}\cdot 1 = a_{ij} \qquad\text{（}k\neq j\text{ の項は }0\text{）}
\end{aligned}$$

すべての $i,j$ についてこれが成り立つので、$AI=A$ です。\
$IA=A$ も同じように示せます。$(IA)_{ij}=\sum_{k=1}^n I_{ik}a_{kj}$ では、$k=i$ の項 $1\cdot a_{ij}=a_{ij}$ だけが残ります。$\square$

例えば、次のように、単位行列との積は元の行列を変えません。

$$\begin{pmatrix}1&2\\3&4\end{pmatrix}\begin{pmatrix}1&0\\0&1\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}\begin{pmatrix}1&2\\3&4\end{pmatrix}=\begin{pmatrix}1&2\\3&4\end{pmatrix}$$

> [!IMPORTANT]
> $n$ 次正方行列 $A$ と $n$ 次単位行列 $I$ について $AI=IA=A$ であり、単位行列との積は元の行列を変えない。

---

## 結合律

**定理（結合律）**：$A$ を $(m\times n)$ 行列、$B$ を $(n\times p)$ 行列、$C$ を $(p\times q)$ 行列とすると、$(AB)C=A(BC)$ が成り立つ。

**証明**：$i=1,\dots,m$、$l=1,\dots,q$ について、両辺の $(i,l)$ 成分を比べます。和の添字は、$k$ が $1$ から $n$ まで、$j$ が $1$ から $p$ まで動きます。

$$\begin{aligned}
((AB)C)_{il} &= \sum_{j=1}^p (AB)_{ij}c_{jl} \qquad\text{（積の定義）} \\
&= \sum_{j=1}^p \Bigl(\sum_{k=1}^n a_{ik}b_{kj}\Bigr)c_{jl} \qquad\text{（積の定義）} \\
&= \sum_{j=1}^p \sum_{k=1}^n a_{ik}b_{kj}c_{jl} \qquad\text{（分配法則で }c_{jl}\text{ を和の中に入れる）} \\
&= \sum_{k=1}^n \sum_{j=1}^p a_{ik}b_{kj}c_{jl} \qquad\text{（有限個の項の和なので、足す順番を入れ替えてよい）} \\
&= \sum_{k=1}^n a_{ik}\Bigl(\sum_{j=1}^p b_{kj}c_{jl}\Bigr) \qquad\text{（}a_{ik}\text{ は }j\text{ によらないので、くくり出せる）} \\
&= \sum_{k=1}^n a_{ik}(BC)_{kl} \qquad\text{（積の定義）} \\
&= (A(BC))_{il} \qquad\text{（積の定義）}
\end{aligned}$$

すべての $i,l$ について成分が等しいので、$(AB)C=A(BC)$ です。$\square$

例えば、$A=\begin{pmatrix}1&1\\0&1\end{pmatrix}$、$B=\begin{pmatrix}1&0\\1&1\end{pmatrix}$、$C=\begin{pmatrix}2&0\\0&1\end{pmatrix}$ とします。このとき、

$$AB=\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}1&0\\1&1\end{pmatrix}=\begin{pmatrix}2&1\\1&1\end{pmatrix}, \qquad BC=\begin{pmatrix}1&0\\1&1\end{pmatrix}\begin{pmatrix}2&0\\0&1\end{pmatrix}=\begin{pmatrix}2&0\\2&1\end{pmatrix}$$

です。これらを使うと、

$$(AB)C=\begin{pmatrix}2&1\\1&1\end{pmatrix}\begin{pmatrix}2&0\\0&1\end{pmatrix}=\begin{pmatrix}4&1\\2&1\end{pmatrix}, \qquad A(BC)=\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}2&0\\2&1\end{pmatrix}=\begin{pmatrix}4&1\\2&1\end{pmatrix}$$

となります。このように、$A$、$B$、$C$ の並び順を変えずに、どの $2$ つを先に計算するかを変えても、積は一致します。$(AB)C$ と $A(BC)$ は、どちらもベクトルを $C$、$B$、$A$ の順に写す写像を表すので、一致するのは自然なことです。

> [!IMPORTANT]
> 結合律 $(AB)C=A(BC)$ により、並び順を変えなければ、どの $2$ つを先に計算しても積は同じになる。

---

## まとめ

行列の積 $AB$ は、先に $B$ で写し、次に $A$ で写す合成を表す行列です。その $(i,j)$ 成分は、$A$ の第 $i$ 行と $B$ の第 $j$ 列の成分を順に掛けて足したものです。積は単位行列を掛けても変わらず、結合律 $(AB)C=A(BC)$ を満たしますが、一般に交換律は満たしません。

---

## 関連ページ

- [行列式](matrices-determinant.md)
