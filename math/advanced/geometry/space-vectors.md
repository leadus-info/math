---
title: 空間座標とベクトル
description: "空間内の点をx,y,z座標で表す方法と、空間ベクトルの成分表示・和差・実数倍の演算、内積の定義と垂直性の判定、正四面体の辺の垂直性を示す応用を平面ベクトルの拡張として扱う"
goal: "空間座標の意味を理解し、空間ベクトルの成分・内積を平面からの拡張として使えるようになる"
tags: [math, geometry, vectors]
stage: advanced
subject: 幾何
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 応用編
    path: ../index.md
  - title: 空間座標とベクトル
    path: space-vectors.md
requires:
  - title: ベクトル
    path: vectors.md
  - title: 空間図形の性質
    path: solid-geometry.md
---

## 空間座標

平面上の点の位置を $2$ 本の数直線（$x$ 軸、$y$ 軸）で表したように、空間内の点の位置は、原点 $O$ で互いに垂直な $3$ 本の数直線（$x$ 軸、$y$ 軸、$z$ 軸）を使って表します。

点 $P$ の $x$ 座標は、$P$ を通り $x$ 軸に垂直な平面が $x$ 軸と交わる点の目盛りです。$y$ 座標・$z$ 座標も、$y$ 軸・$z$ 軸について同じように決めます。こうして決めた $3$ つの数の組 $(x,y,z)$ を、点 $P$ の座標といいます。

例えば点 $(2,3,4)$ は、原点から $x$ 軸の正の向きに $2$ 進み、続けて $y$ 軸の正の向きに $3$、$z$ 軸の正の向きに $4$ 進んだ位置にあります。

$x$ 軸と $y$ 軸を含む平面を $xy$ 平面といいます。$xy$ 平面は、$z$ 座標が $0$ の点全体です。

---

## 空間ベクトルの成分と演算

空間ベクトルも、平面のベクトルと同じように成分で表せます。$\vec{a}$ の始点を原点 $O$ に置いたときの終点の座標が $(a_1,a_2,a_3)$ のとき、次のように表します。

$$\vec{a} = (a_1, a_2, a_3)$$

$a_1$、$a_2$、$a_3$ を $\vec{a}$ の成分といいます。特に、点 $A(x_1,y_1,z_1)$ の位置ベクトルは $\overrightarrow{OA}=(x_1,y_1,z_1)$ で、その成分は $A$ の座標そのものです。

和・差・実数倍は、次のように成分ごとに計算できます。

$$\vec{a}+\vec{b} = (a_1+b_1,\ a_2+b_2,\ a_3+b_3)$$

$$\vec{a}-\vec{b} = (a_1-b_1,\ a_2-b_2,\ a_3-b_3)$$

$$k\vec{a} = (ka_1,\ ka_2,\ ka_3)$$

和については、$\vec{a}$ の始点を原点 $O$ に置くと、終点は $A(a_1,a_2,a_3)$ です。この $A$ に $\vec{b}$ の始点を置くと、$\vec{b}$ の終点は $A$ から $x$ 軸・$y$ 軸・$z$ 軸の向きにそれぞれ $b_1$、$b_2$、$b_3$ だけ進んだ点になります。これが $\vec{a}+\vec{b}$ の終点なので、和の成分は $(a_1+b_1,\ a_2+b_2,\ a_3+b_3)$ です。実数倍 $k\vec{a}$ は、原点から各軸の向きに進む量がすべて $k$ 倍になるので、成分も $k$ 倍です。差は $\vec{a}-\vec{b}=\vec{a}+(-1)\vec{b}$ として求められます。

大きさ $|\vec{a}|$ は、三平方の定理を $2$ 回使って求めます。$\vec{a}$ の始点を原点 $O$ に置いたときの終点を $P(a_1,a_2,a_3)$ とします。さらに、$Q(a_1,0,0)$、$H(a_1,a_2,0)$ をとります。

点 $O$、$Q$、$H$ はどれも $xy$ 平面上にあります。$OQ$ は $x$ 軸上にあり、$QH$ は $y$ 軸に平行なので、三角形 $OQH$ は $\angle OQH=90°$ の直角三角形です。辺の長さは $OQ=|a_1|$、$QH=|a_2|$ なので、三平方の定理より $OH^2=|a_1|^2+|a_2|^2$ です。$|a_1|^2=a_1^2$ なので、成分が負でも $OH^2=a_1^2+a_2^2$ となります。

次に、線分 $HP$ は $z$ 軸に平行です。$z$ 軸は $x$ 軸と $y$ 軸の両方に垂直なので、[空間図形の性質](solid-geometry.md)の判定条件より、$xy$ 平面に垂直です。したがって $HP$ も $xy$ 平面に垂直で、$xy$ 平面上の直線 $OH$ と垂直です。三角形 $OHP$ は $\angle OHP=90°$ の直角三角形で、$HP=|a_3|$ なので、もう一度三平方の定理を使うと次の式が得られます。

$$|\vec{a}|=OP=\sqrt{OH^2+a_3^2}=\sqrt{a_1^2+a_2^2+a_3^2}$$

成分に $0$ があって三角形がつぶれる場合も、同じ式が成り立ちます。

この公式を使うと、空間の $2$ 点間の距離が求められます。$2$ 点 $A(x_1,y_1,z_1)$、$B(x_2,y_2,z_2)$ の位置ベクトルの成分はそれぞれの座標なので、$\overrightarrow{AB}=\overrightarrow{OB}-\overrightarrow{OA}$ の成分は次のようになります。

$$\overrightarrow{AB}=(x_2-x_1,\ y_2-y_1,\ z_2-z_1)$$

これを、上で導いた大きさの公式に当てはめると、$2$ 点 $A$、$B$ の間の距離は次の式で表せます。

$$AB=|\overrightarrow{AB}|=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}$$

例えば、$2$ 点 $A(1,0,2)$、$B(3,4,1)$ に対して $\overrightarrow{AB}=(2,\ 4,\ -1)$ なので、$|\overrightarrow{AB}|=\sqrt{2^2+4^2+(-1)^2}=\sqrt{21}$ です。

---

## 空間ベクトルの内積

$2$ つの空間ベクトル $\vec{a}$、$\vec{b}$ の始点をそろえたときのなす角を $\theta$（$0°\le\theta\le180°$）とします。内積は、平面と同じく次のように定めます。

$$\vec{a}\cdot\vec{b}=|\vec{a}||\vec{b}|\cos\theta$$

$\vec{a}$ か $\vec{b}$ が $\vec{0}$ のときは、なす角が定まらないので、$\vec{a}\cdot\vec{b}=0$ と定めます。

成分を使うと、内積は次の式でも計算できます。

$$\vec{a}\cdot\vec{b}=a_1b_1+a_2b_2+a_3b_3$$

この $2$ つの式が一致することを確かめます。$\vec{a}=\overrightarrow{OA}$、$\vec{b}=\overrightarrow{OB}$ とし、まず $\vec{a}$、$\vec{b}$ がどちらも $\vec{0}$ でなく、平行でもない場合を考えます。このとき三角形 $OAB$ ができ、$\angle AOB=\theta$ です。$\overrightarrow{BA}=\vec{a}-\vec{b}$ なので、辺 $AB$ の長さは $|\vec{a}-\vec{b}|$ です。三角形 $OAB$ に余弦定理を使うと、次の式が得られます。

$$|\vec{a}-\vec{b}|^2=|\vec{a}|^2+|\vec{b}|^2-2|\vec{a}||\vec{b}|\cos\theta$$

一方、成分で計算すると、次のようになります。

$$
\begin{aligned}
|\vec{a}-\vec{b}|^2 &= (a_1-b_1)^2+(a_2-b_2)^2+(a_3-b_3)^2 \\
&= (a_1^2+a_2^2+a_3^2)+(b_1^2+b_2^2+b_3^2)-2(a_1b_1+a_2b_2+a_3b_3) \\
&= |\vec{a}|^2+|\vec{b}|^2-2(a_1b_1+a_2b_2+a_3b_3)
\end{aligned}
$$

$2$ つの式を比べると、$|\vec{a}||\vec{b}|\cos\theta=a_1b_1+a_2b_2+a_3b_3$ です。

三角形ができない場合も、等式は成り立ちます。$\vec{a}$ か $\vec{b}$ が $\vec{0}$ のときは、両辺とも $0$ です。$\vec{a}\neq\vec{0}$ で $\vec{b}$ が $\vec{a}$ に平行なときは、$\vec{b}=k\vec{a}$ と書けます。$\theta$ は $k>0$ なら $0°$、$k<0$ なら $180°$ なので、左辺は $|\vec{a}|\cdot|k||\vec{a}|\cos\theta=k|\vec{a}|^2$ です。右辺も $k(a_1^2+a_2^2+a_3^2)=k|\vec{a}|^2$ となり、一致します。

内積の分配法則も、空間ベクトルで成り立ちます。成分を代入して展開すれば、平面のときと同じように確かめられます。

$$\vec{a}\cdot(\vec{b}+\vec{c})=a_1(b_1+c_1)+a_2(b_2+c_2)+a_3(b_3+c_3)=\vec{a}\cdot\vec{b}+\vec{a}\cdot\vec{c}$$

同じように展開すると、$\vec{a}\cdot(\vec{b}-\vec{c})=\vec{a}\cdot\vec{b}-\vec{a}\cdot\vec{c}$ も成り立ちます。

$\vec{a}\neq\vec{0}$、$\vec{b}\neq\vec{0}$ のとき、$\vec{a}\cdot\vec{b}=0$ は $\cos\theta=0$、つまり $\theta=90°$ と同じです。したがって、$\vec{a}\cdot\vec{b}=0 \iff \vec{a}\perp\vec{b}$ が成り立ちます。

まず成分を使った具体例で、内積による垂直性の判定を確認してみましょう。$\vec{u}=(1,2,-1)$、$\vec{v}=(3,-1,1)$ とすると、内積は $\vec{u}\cdot\vec{v}=1\times3+2\times(-1)+(-1)\times1=3-2-1=0$ となるので、$\vec{u}\perp\vec{v}$ であることが分かります。

内積の $2$ つの式を組み合わせると、なす角も求められます。$\vec{p}=(1,0,1)$、$\vec{q}=(1,1,0)$ のとき、$\vec{p}\cdot\vec{q}=1$、$|\vec{p}|=|\vec{q}|=\sqrt2$ です。したがって $\cos\theta=\dfrac{\vec{p}\cdot\vec{q}}{|\vec{p}||\vec{q}|}=\dfrac12$ なので、$\theta=60°$ です。

---

## 図形の性質への応用

ここでは、成分（座標）を使わずに、ベクトルの性質だけから図形の辺どうしの垂直を示します。

**例題**：正四面体 $OABC$（すべての辺の長さが等しい四面体）で、辺 $OA$ と辺 $BC$ が垂直であることを示す。$\overrightarrow{OA}=\vec{a}$、$\overrightarrow{OB}=\vec{b}$、$\overrightarrow{OC}=\vec{c}$（$|\vec{a}|=|\vec{b}|=|\vec{c}|=1$）とします。辺の長さが $l$ のときは、以下に出てくる内積がすべて $l^2$ 倍になるだけなので、辺の長さを $1$ としても結論は変わりません。

辺 $OA$ と辺 $BC$ はねじれの位置にあり、交わりません。[空間図形の性質](solid-geometry.md)で見たように、ねじれの位置にある $2$ 直線のなす角は、一方の直線上の点を通り、もう一方に平行な直線を引いて測ります。$O$ を始点として $\overrightarrow{BC}$ と等しいベクトル $\overrightarrow{OD}$ をとると、直線 $OD$ は $O$ を通り $BC$ に平行です。そのため、直線 $OA$ と直線 $BC$ のなす角が $90°$ であることは、$\overrightarrow{OA}$ と $\overrightarrow{OD}$、つまり $\overrightarrow{OA}$ と $\overrightarrow{BC}$ のなす角が $90°$ であることと同じです。したがって、$\overrightarrow{OA}\cdot\overrightarrow{BC}=0$ を示せば $OA\perp BC$ がいえます。

![正四面体OABCの見取り図。辺OAは手前の辺で太い実線、辺BCは奥に隠れる辺で太い破線で示す。図の上ではOAとBCが1点で交差して見えるが、BCはOAの奥を通り、2辺は交わらないねじれの位置にある。見取り図のため図の上では直角に見えないが、空間ではOAとBCは垂直である(OA ⊥ BC)](space-vectors/images/tetrahedron-perpendicular-edges.svg)

見取り図では角の大きさが実際とは違って見えるため、図の上の $OA$ と $BC$ は直角には見えません。

正四面体はどの面も正三角形なので、例えば三角形$OAB$は正三角形で$\angle AOB=60°$です。したがって $\vec{a}\cdot\vec{b}=|\vec{a}||\vec{b}|\cos60°=1\times1\times\dfrac12=\dfrac12$ となります。

正四面体の定義（すべての辺の長さが等しい）より、$OA=OC=AC$、$OB=OC=BC$も成り立つので、三角形$OAC$、三角形$OBC$も正三角形です。よって $\angle AOC=\angle BOC=60°$ となり、同じ理由で $\vec{a}\cdot\vec{c}=\vec{b}\cdot\vec{c}=\dfrac12$ が成り立ちます。

これを使うと、位置ベクトルの差の公式$\overrightarrow{PQ}=\vec{q}-\vec{p}$（2点$P$、$Q$の位置ベクトルがそれぞれ$\vec{p}$、$\vec{q}$のとき）より$\overrightarrow{BC}=\overrightarrow{OC}-\overrightarrow{OB}=\vec{c}-\vec{b}$なので、

$$\overrightarrow{OA}\cdot\overrightarrow{BC} = \vec{a}\cdot(\vec{c}-\vec{b}) = \vec{a}\cdot\vec{c}-\vec{a}\cdot\vec{b} = \frac12-\frac12=0$$

よって $OA \perp BC$ が示せます。座標を使わずに、正四面体の定義（辺の長さがすべて等しいこと）だけから直接この結論を導けるのがベクトルの強みです。$\square$

---

## まとめ

空間座標は、平面の座標を3本目の軸に拡張したものです。空間ベクトルの成分表示・演算・内積は、いずれも平面のベクトルの自然な拡張として理解でき、空間図形の垂直性などの性質を座標に頼らず証明する道具になります。

---

## 関連ページ

- [空間図形](../../intermediate/geometry/solids.md)
