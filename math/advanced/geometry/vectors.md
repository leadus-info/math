---
title: ベクトル
description: "向きと大きさを持つベクトルの和・差・実数倍の演算と、位置ベクトル・成分表示、内積の定義と垂直性の判定、位置ベクトルを使って三角形の重心や図形の性質を証明する応用を扱う"
goal: "平面上のベクトルの演算・内積を理解し、図形の性質を証明する道具として使えるようになる"
tags: [math, geometry, vectors]
stage: advanced
subject: 幾何
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 応用編
    path: ../index.md
  - title: ベクトル
    path: vectors.md
requires:
  - title: 点
    path: point.md
  - title: 三角形
    path: triangles.md
---

## 向きと大きさを持つ量

「東へ3km」と「北へ3km」は、同じ3kmでも意味が違います。移動には距離（大きさ）だけでなく向きも関わります。このように、**大きさ**と**向き**をあわせ持つ量を**ベクトル**といい、矢印（有向線分）で表します。矢印の位置は問わず、向きと長さが同じならすべて同じベクトルとみなします。

ベクトル $\vec{a}$ の大きさは $|\vec{a}|$ と書きます。

---

## 和・差・実数倍

$2$ つのベクトル $\vec{a}$、$\vec{b}$ について、$\vec{a}$ の終点に $\vec{b}$ の始点をつなぎ、$\vec{a}$ の始点から $\vec{b}$ の終点へ引いた矢印が和 $\vec{a}+\vec{b}$ です。和は平行四辺形の対角線としても表せます。

実数倍 $k\vec{a}$ は、向きはそのまま（$k<0$ なら逆向き）で長さを $|k|$ 倍したベクトルです。特に $k=-1$ のとき、$-\vec{a}$ は $\vec{a}$ と大きさが同じで向きが反対のベクトルを表します。$\vec{a}+(-\vec{a})$ は始点と終点が一致する、大きさ $0$ のベクトルです。これを**零ベクトル**といい、$\vec{0}$ と書きます。零ベクトルの向きは考えません。

差 $\vec{a}-\vec{b}$ は $\vec{a}+(-\vec{b})$ と定めます。

和と実数倍について、次の計算法則が成り立ちます。いずれも矢印を描くと確かめられます。

$$
\begin{aligned}
&\vec{a}+\vec{b}=\vec{b}+\vec{a}, \quad (\vec{a}+\vec{b})+\vec{c}=\vec{a}+(\vec{b}+\vec{c}), \quad \vec{a}+\vec{0}=\vec{a}, \quad \vec{a}+(-\vec{a})=\vec{0} \\
&k(l\vec{a})=(kl)\vec{a}, \quad (k+l)\vec{a}=k\vec{a}+l\vec{a}, \quad k(\vec{a}+\vec{b})=k\vec{a}+k\vec{b}
\end{aligned}
$$

![ベクトルaとbを矢印でつなぎ、和a+bが始点から終点への矢印になることを示す図](vectors/images/vector-addition.svg)

---

## 位置ベクトルと成分表示

平面上に基準の点（原点）$O$ を固定します。一般に $\overrightarrow{PQ}$ は $P$ を始点、$Q$ を終点とするベクトルを表します。任意の点 $A$ の位置は、$O$ を始点とするベクトル $\vec{a}=\overrightarrow{OA}$（**位置ベクトル**）でただ $1$ 通りに表せます。

$2$ 点 $A$、$B$ の位置ベクトルを $\vec{a}=\overrightarrow{OA}$、$\vec{b}=\overrightarrow{OB}$ とします。和の定義から $\overrightarrow{OA}+\overrightarrow{AB}=\overrightarrow{OB}$ なので、$\overrightarrow{AB}=\overrightarrow{OB}-\overrightarrow{OA}=\vec{b}-\vec{a}$ です。つまり、始点 $O$ をそろえた $2$ つのベクトルの差 $\vec{b}-\vec{a}$ は、$\vec{a}$ の終点 $A$ から $\vec{b}$ の終点 $B$ へ向かう矢印です。

座標平面では原点を $O$ にとります。ベクトルの成分とは、矢印の始点から終点までの $x$ 方向の移動量と $y$ 方向の移動量の組のことです。$\overrightarrow{OA}$ は原点から点 $A(x_1,y_1)$ への移動なので、位置ベクトル $\vec{a}$ の成分は $A$ の座標 $(x_1,y_1)$ と一致します。

矢印をつなぐと、移動量は $x$ 方向・$y$ 方向ごとに足し合わさります。また、矢印を $k$ 倍すると、各方向の移動量も $k$ 倍になります。そのため、成分による和と実数倍は次のように計算できます。

$$(a_1,a_2)+(b_1,b_2)=(a_1+b_1,\ a_2+b_2), \quad k(a_1,a_2)=(ka_1,\ ka_2)$$

差も $\vec{a}-\vec{b}=\vec{a}+(-1)\vec{b}$ なので、成分ごとの引き算になります。よって、$B(x_2,y_2)$ とすると、$\overrightarrow{AB}=\vec{b}-\vec{a}$ の成分は $(x_2-x_1, y_2-y_1)$ です。$\overrightarrow{AB}$ の大きさは $|\overrightarrow{AB}|=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$ で求まり、これは点と点の距離の公式と同じです。

---

## 内積の定義と成分表示

$\vec{a}\neq\vec{0}$、$\vec{b}\neq\vec{0}$ のとき、$\vec{a}$ と $\vec{b}$ の始点をそろえてできる角 $\theta$（$0°\leq\theta\leq180°$）を、$\vec{a}$ と $\vec{b}$ のなす角といいます。このなす角 $\theta$ を使って、**内積**を次のように定めます。

$$\vec{a}\cdot\vec{b} = |\vec{a}||\vec{b}|\cos\theta$$

$\vec{a}=\vec{0}$ または $\vec{b}=\vec{0}$ のときは、$\vec{a}\cdot\vec{b}=0$ と定めます。

成分表示 $\vec{a}=(a_1,a_2)$、$\vec{b}=(b_1,b_2)$ では、内積は $\vec{a}\cdot\vec{b}=a_1b_1+a_2b_2$ と計算できます。この成分公式は、$|\overrightarrow{AB}|^2$ を余弦定理と成分の $2$ 通りで計算して比べると確かめられます。

$\vec{a}=\overrightarrow{OA}$、$\vec{b}=\overrightarrow{OB}$ とし、$O$ を原点とします。「位置ベクトルと成分表示」の節で見たとおり、$A$ の座標は $(a_1,a_2)$、$B$ の座標は $(b_1,b_2)$ です。

三角形 $OAB$ の頂点 $O$ の角は、始点 $O$ をそろえた $\vec{a}$、$\vec{b}$ のなす角 $\theta$ そのものです。余弦定理（[三角形](triangles.md)）を三角形 $OAB$ に適用すると、次の式が成り立ちます。

$$|\overrightarrow{AB}|^2=|\vec{a}|^2+|\vec{b}|^2-2|\vec{a}||\vec{b}|\cos\theta$$

一方、$\overrightarrow{AB}=(b_1-a_1,\ b_2-a_2)$ なので、成分から計算すると次のようになります。

$$
\begin{aligned}
|\overrightarrow{AB}|^2 &= (b_1-a_1)^2+(b_2-a_2)^2 \\
&= b_1^2-2a_1b_1+a_1^2+b_2^2-2a_2b_2+a_2^2 \\
&= (a_1^2+a_2^2)+(b_1^2+b_2^2)-2(a_1b_1+a_2b_2) \\
&= |\vec{a}|^2+|\vec{b}|^2-2(a_1b_1+a_2b_2)
\end{aligned}
$$

$2$ つの式は $|\vec{a}|^2+|\vec{b}|^2$ が共通です。残りの部分を比べて $-2$ で割ると $|\vec{a}||\vec{b}|\cos\theta=a_1b_1+a_2b_2$、つまり $\vec{a}\cdot\vec{b}=a_1b_1+a_2b_2$ が得られます。

> [!NOTE]
> 上の導出は、$O$、$A$、$B$ が三角形をつくる場合のものです。三角形をつくらないのは、$\vec{a}=\vec{0}$ または $\vec{b}=\vec{0}$ のときか、$3$ 点が一直線上に並ぶときです。$\vec{a}\neq\vec{0}$、$\vec{b}\neq\vec{0}$ で $B$ が直線 $OA$ 上にあるとき、$\overrightarrow{OB}$ は $\overrightarrow{OA}$ と同じ向きか逆向きで、長さだけが違います。そのため、実数倍の定義から $\vec{b}=k\vec{a}$（$k\neq0$）と書けます。
>
> - $\vec{a}$ か $\vec{b}$ が $\vec{0}$ のときは、$\vec{a}\cdot\vec{b}$ も $a_1b_1+a_2b_2$ も $0$ です。
> - $\vec{b}=k\vec{a}$ のときは $\theta$ が $0°$（$k>0$）か $180°$（$k<0$）なので $\vec{a}\cdot\vec{b}=k|\vec{a}|^2$ となります。これは、$\vec{b}=(ka_1,ka_2)$ から計算した $a_1b_1+a_2b_2=k(a_1^2+a_2^2)$ と一致します。

---

## 内積の性質と垂直条件

内積には次の性質があります。

$$\vec{a}\cdot\vec{a}=|\vec{a}|^2, \quad \vec{a}\cdot\vec{b}=\vec{b}\cdot\vec{a}, \quad (k\vec{a})\cdot\vec{b}=k(\vec{a}\cdot\vec{b}), \quad \vec{a}\cdot(\vec{b}+\vec{c})=\vec{a}\cdot\vec{b}+\vec{a}\cdot\vec{c}$$

分配法則 $\vec{a}\cdot(\vec{b}+\vec{c})=\vec{a}\cdot\vec{b}+\vec{a}\cdot\vec{c}$ は、$\vec{c}=(c_1,c_2)$ として成分表示を使うと $\vec{a}\cdot(\vec{b}+\vec{c})=a_1(b_1+c_1)+a_2(b_2+c_2)=(a_1b_1+a_2b_2)+(a_1c_1+a_2c_2)=\vec{a}\cdot\vec{b}+\vec{a}\cdot\vec{c}$ と確かめられます。

$\vec{a}\neq\vec{0}$、$\vec{b}\neq\vec{0}$ のとき、$0°\leq\theta\leq180°$ の範囲で $\cos\theta=0$ となるのは $\theta=90°$ のときだけです。したがって、$\vec{a}$ と $\vec{b}$ が垂直であることを $\vec{a}\perp\vec{b}$ と書くと、次が成り立ちます。

$$\vec{a}\perp\vec{b}\iff\vec{a}\cdot\vec{b}=0$$

> **例**：$\vec{a}=(1,2)$、$\vec{b}=(3,1)$ のなす角 $\theta$ を求める。
>
> 成分公式から $\vec{a}\cdot\vec{b}=1\cdot3+2\cdot1=5$ です。また、$|\vec{a}|=\sqrt{1^2+2^2}=\sqrt{5}$、$|\vec{b}|=\sqrt{3^2+1^2}=\sqrt{10}$ です。内積の定義の式を $\cos\theta$ について解くと、
>
> $$\cos\theta=\frac{\vec{a}\cdot\vec{b}}{|\vec{a}||\vec{b}|}=\frac{5}{\sqrt{50}}=\frac{1}{\sqrt{2}}$$
>
> となるので、$\theta=45°$ です。
>
> また、$\vec{c}=(2,-1)$ とすると $\vec{a}\cdot\vec{c}=1\cdot2+2\cdot(-1)=0$ なので、$\vec{a}\perp\vec{c}$ です。

---

## 図形の性質への応用

ベクトルを使うと、三角形などの図形の性質を、座標を使わずに形式的な計算だけで証明できます。

> **例題**：三角形 $ABC$ の $3$ 本の中線が $1$ 点で交わることを、位置ベクトルを使って示す。
>
> 基準の点を $O$ とし、$A$、$B$、$C$ の位置ベクトルをそれぞれ $\vec{a}$、$\vec{b}$、$\vec{c}$ とします。重心の座標の公式（[点](point.md)）にならって、位置ベクトルが $\vec{g}=\dfrac{\vec{a}+\vec{b}+\vec{c}}{3}$ である点 $G$ を考えます。この $G$ が $3$ 本の中線の上にあることを確かめます。
>
> 辺 $BC$ の中点 $M$ の位置ベクトルは $\dfrac{\vec{b}+\vec{c}}{2}$ です。線分 $AM$ 上の点 $P$ は、$A$ から $\overrightarrow{AM}$ の $t$ 倍（$0\leq t\leq1$）だけ進んだ点です。$\overrightarrow{AM}=\overrightarrow{OM}-\overrightarrow{OA}$ なので、$P$ の位置ベクトルは次のように表せます。
>
> $$\overrightarrow{OP}=\vec{a}+t\left(\frac{\vec{b}+\vec{c}}{2}-\vec{a}\right)$$
>
> この式に $t=\dfrac23$ を代入すると、
>
> $$\vec{a}+\frac23\left(\frac{\vec{b}+\vec{c}}{2}-\vec{a}\right) = \vec{a}+\frac{\vec{b}+\vec{c}}{3}-\frac23\vec{a} = \frac{\vec{a}+\vec{b}+\vec{c}}{3} = \vec{g}$$
>
> となります。$0\leq\dfrac23\leq1$ なので、$G$ は線分 $AM$ 上にあり、$AG:GM=2:1$ です。
>
> $\vec{g}$ の式は $\vec{a}$、$\vec{b}$、$\vec{c}$ を入れ替えても変わりません。そのため、$B$ と辺 $CA$ の中点を結ぶ中線、$C$ と辺 $AB$ の中点を結ぶ中線についても、同じ計算で $G$ を通ることがわかります。よって、$3$ 本の中線は点 $G$ で交わり、$G$ は各中線を頂点側から $2:1$ に内分します。$\square$

内積を使うと、垂直に関わる図形の性質も証明できます。例えば「ひし形の対角線は垂直に交わる」ことを示します。

ひし形 $OACB$ で、$\vec{a}=\overrightarrow{OA}$、$\vec{b}=\overrightarrow{OB}$ とします。四角形の $4$ 頂点は互いに異なり、$O$、$A$、$B$ は一直線上にありません。隣り合う辺の長さが等しいので $|\vec{a}|=|\vec{b}|$ です。ひし形は平行四辺形なので $\overrightarrow{AC}=\overrightarrow{OB}=\vec{b}$ であり、$2$ 本の対角線は $\overrightarrow{OC}=\vec{a}+\vec{b}$、$\overrightarrow{BA}=\vec{a}-\vec{b}$ と表せます。

対角線の両端の $O$ と $C$、$B$ と $A$ はそれぞれ異なる点なので、$\vec{a}+\vec{b}\neq\vec{0}$、$\vec{a}-\vec{b}\neq\vec{0}$ です。そのため、$\vec{0}$ でないベクトルについての垂直条件（内積が $0$ なら垂直）を使えます。

$(\vec{a}+\vec{b})\cdot(\vec{a}-\vec{b})=|\vec{a}|^2-|\vec{b}|^2=0$ なので、対角線は垂直に交わります。$\square$

同様に、内積を使うと「三角形の $3$ 本の垂線は $1$ 点で交わる」ことも示せます。

三角形 $ABC$ の外心 $O$ を基準の点とし、$A$、$B$、$C$ の位置ベクトルを $\vec{a}$、$\vec{b}$、$\vec{c}$ とします。外心は $3$ 頂点から等しい距離にあるので、$|\vec{a}|=|\vec{b}|=|\vec{c}|$ です。位置ベクトルが $\vec{a}+\vec{b}+\vec{c}$ である点を $H$ とします。$\overrightarrow{AH}=(\vec{a}+\vec{b}+\vec{c})-\vec{a}=\vec{b}+\vec{c}$、$\overrightarrow{BC}=\vec{c}-\vec{b}$ なので、

$$\overrightarrow{AH}\cdot\overrightarrow{BC}=(\vec{b}+\vec{c})\cdot(\vec{c}-\vec{b})=|\vec{c}|^2-|\vec{b}|^2=0$$

です。よって、$H=A$ であるか、$AH\perp BC$ です。どちらの場合も、$H$ は $A$ を通り $BC$ に垂直な直線上にあります。$\vec{a}$、$\vec{b}$、$\vec{c}$ の役割を入れ替えて同じ計算をすると、$H$ は $B$ を通り $CA$ に垂直な直線上にも、$C$ を通り $AB$ に垂直な直線上にもあります。よって、$3$ 本の垂線は点 $H$ で交わります。$\square$

---

## まとめ

ベクトルは向きと大きさを持つ量で、和・差・実数倍の演算ができます。内積 $\vec{a}\cdot\vec{b}=|\vec{a}||\vec{b}|\cos\theta$ は2つのベクトルの角度の情報を数値化したもので、0になることが垂直の判定に使えます。位置ベクトルを使うと、図形の性質を座標によらず形式的に証明できます。

---

## 関連ページ

- [空間座標とベクトル](space-vectors.md)
