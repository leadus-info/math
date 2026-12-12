---
title: 三角形の性質の応用
description: "三角形の角の二等分線が対辺を辺の比に内分する性質と、3本の線が1点で交わる条件を表すチェバの定理、1直線が3辺を横切る条件を表すメネラウスの定理、それぞれの逆を扱う"
goal: "角の二等分線と辺の比の関係を理解し、チェバの定理・メネラウスの定理を導出・説明し、使えるようになる"
tags: [math, geometry, triangle]
stage: advanced
subject: 幾何
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 応用編
    path: ../index.md
  - title: 三角形の性質の応用
    path: triangle-theorems.md
requires:
  - title: 三角形
    path: triangles.md
  - title: 相似
    path: ../../intermediate/geometry/similarity.md
  - title: 三角比
    path: trigonometry.md
---

## 角の二等分線と辺の比

三角形 $ABC$ の角 $A$ の二等分線が、対辺 $BC$ と交わる点を $D$ とすると、次の関係が成り立ちます。

$$BD:DC = AB:AC$$

![角Aの二等分線ADが対辺BCをBD:DC=AB:ACに内分することを示す図。証明で用いる補助線として、頂点Cを通りADに平行な直線を引き、直線ABとの交点をEとしている](triangle-theorems/images/angle-bisector.svg)

**証明**：頂点 $C$ を通り $AD$ に平行な直線を引き、直線 $AB$ との交点を $E$ とします（上図）。

$AD \parallel EC$ より、$\angle BAD = \angle AEC$（同位角の関係）が成り立ちます。同じく $AD \parallel EC$ より、$\angle DAC = \angle ACE$（錯角の関係）が成り立ちます。仮定より $\angle BAD = \angle DAC$ なので、これら2つの等式とあわせると $\angle AEC = \angle ACE$ が得られます。

よって三角形 $ACE$ は2つの底角が等しい二等辺三角形であり、$AC=AE$ が成り立ちます。

三角形 $BEC$ において、辺 $BE$、$BC$ 上の点 $A$、$D$ が $AD \parallel EC$ を満たすので、[相似](../../intermediate/geometry/similarity.md)で見た「平行線と線分の比」の関係より $BA:BE = BD:BC$ が成り立ちます。

> [!NOTE]
> $BA:BE=BD:BC$ の変形に使う一般の性質：$a:b=c:d$ が成り立つとき、$a:(b-a)=c:(d-c)$ も成り立ちます（$a=bk$、$c=dk$（$k$は比の値）とおくと $b-a=b(1-k)$、$d-c=d(1-k)$ となり、$a:(b-a)=bk:b(1-k)=k:(1-k)$、$c:(d-c)=dk:d(1-k)=k:(1-k)$ で一致するため）。

$a=BA,\ b=BE,\ c=BD,\ d=BC$ として適用すると、$DC=BC-BD$、$AE=BE-BA$ を用いて $BA:AE = BD:DC$ が得られます。

$AE=AC$ とあわせて $BD:DC = AB:AC$ が得られます。$\square$

角 $A$ の外角の二等分線についても、同じ形の関係が成り立ちます。$AB\neq AC$ のとき、角 $A$ の外角の二等分線は、辺 $BC$ の延長上の点 $D'$ で直線 $BC$ と交わり、次の関係が成り立ちます。

$$BD':D'C = AB:AC$$

**証明**：[三角形](triangles.md)の傍心で見たように、外角の二等分線上の点は、その角をつくる2直線から等しい距離にあります。そのため、$D'$ から直線 $AB$ までの距離と直線 $AC$ までの距離は等しくなります。この距離を $h$ とすると、三角形 $ABD'$ と三角形 $ACD'$ の面積はそれぞれ $\dfrac12 AB\cdot h$、$\dfrac12 AC\cdot h$ なので、面積の比は $AB:AC$ です。一方、この2つの三角形は頂点 $A$ を共有し、底辺 $BD'$、$D'C$ が同じ直線 $BC$ 上にあるので高さが等しく、面積の比は $BD':D'C$ です。よって $BD':D'C=AB:AC$ が成り立ちます。$\square$

$AB=AC$ のときは、外角の二等分線は $BC$ と平行になり、交点はありません。角 $A$ の外角は $\angle B+\angle C=2\angle C$ で、その半分が $\angle C$ と等しく、錯角が等しくなるためです。

内角の二等分線との交点 $D$ は線分 $BC$ を $AB:AC$ に内分し、外角の二等分線との交点 $D'$ は線分 $BC$ を $AB:AC$ に外分します。内分・外分の意味は[点](point.md)で扱っています。

---

## チェバの定理

三角形 $ABC$ の内部の1点 $P$ を通る3本の直線 $AP$、$BP$、$CP$ が、それぞれ辺 $BC$、$CA$、$AB$ と点 $D$、$E$、$F$ で交わるとき、

$$\frac{BD}{DC}\cdot\frac{CE}{EA}\cdot\frac{AF}{FB} = 1$$

が成り立ちます。これを**チェバの定理**といいます。

![三角形ABCの内部の点Pを通る3本の直線AP、BP、CPが対辺と交わり、比の積が1になることを示す図](triangle-theorems/images/ceva-theorem.svg)

**証明**：三角形 $XYZ$ の面積を $[\triangle XYZ]$ と表します。

三角形の面積は[三角形](triangles.md)で見た $S=\frac12\times\text{底辺}\times\text{高さ}$ で求まるので、$D$ は辺 $BC$ 上、$P$ は線分 $AD$ 上にあることから、頂点 $A$ を共有し底辺 $BD$、$DC$ が同一直線上にあり高さが等しい三角形 $ABD$、$ACD$ の面積比は底辺の比に等しく、$[\triangle ABD]:[\triangle ACD] = BD:DC$ が成り立ちます。同様に頂点 $P$ を共有する三角形 $PBD$、$PCD$ についても $[\triangle PBD]:[\triangle PCD] = BD:DC$ が成り立ちます。

$P$ が線分 $AD$ 上にあることから、線分 $BP$ は三角形 $ABD$ を三角形 $ABP$ と $PBD$ に、線分 $CP$ は三角形 $ACD$ を三角形 $CAP$ と $PCD$ に分割するので、$[\triangle ABP] = [\triangle ABD]-[\triangle PBD]$、$[\triangle CAP]=[\triangle ACD]-[\triangle PCD]$ となります。

> [!NOTE]
> 面積比の引き算に使う一般の性質：$a:b=c:d$ が成り立つとき、$a:b=(a-c):(b-d)$ も成り立ちます（$a=bk,c=dk$ とおくと $a-c=(b-d)k$ となるため）。

$a=[\triangle ABD],\ b=[\triangle ACD],\ c=[\triangle PBD],\ d=[\triangle PCD]$ としてこの性質を適用すると

$$BD:DC = [\triangle ABD]:[\triangle ACD] = ([\triangle ABD]-[\triangle PBD]):([\triangle ACD]-[\triangle PCD]) = [\triangle ABP]:[\triangle CAP]$$

が得られます。

全く同様に、頂点 $B$、$C$ を通る2本の直線についても、$A,B,C$ を $B,C,A$ に、対応して $D,E,F$ を $E,F,D$ に読み替え、$P$ はそのまま（3直線すべての交点であるため不変）とすれば全く同じ議論で

$$CE:EA = [\triangle BCP]:[\triangle ABP], \qquad AF:FB = [\triangle CAP]:[\triangle BCP]$$

が成り立つので、3つの式を辺々掛け合わせると

$$\frac{BD}{DC}\cdot\frac{CE}{EA}\cdot\frac{AF}{FB} = \frac{[\triangle ABP]}{[\triangle CAP]}\cdot\frac{[\triangle BCP]}{[\triangle ABP]}\cdot\frac{[\triangle CAP]}{[\triangle BCP]} = 1$$

となり、途中の面積がすべて打ち消し合ってチェバの定理が得られます。$\square$

**例題**：辺$BC$、$CA$上にそれぞれ点$D$、$E$をとり、線分$AD$と$BE$の交点を通り頂点$C$を通る直線が辺$AB$と交わる点を$F$とする。線分$AD$と$BE$の交点が定理の点$P$にあたります。$BD:DC=2:1$、$CE:EA=3:2$のとき、$AF:FB$を求める。チェバの定理より $\dfrac{BD}{DC}\cdot\dfrac{CE}{EA}\cdot\dfrac{AF}{FB}=1$ なので、$\dfrac{2}{1}\cdot\dfrac{3}{2}\cdot\dfrac{AF}{FB}=1$、$3\cdot\dfrac{AF}{FB}=1$、$AF:FB=1:3$。

---

## メネラウスの定理

三角形 $ABC$ の頂点を通らない $1$ 本の直線が、辺 $BC$、$CA$、$AB$（またはその延長）とそれぞれ点 $D$、$E$、$F$ で交わるとき、

$$\frac{BD}{DC}\cdot\frac{CE}{EA}\cdot\frac{AF}{FB} = 1$$

が成り立ちます。これを**メネラウスの定理**といいます。

直線が三角形の内部を通るときは、内部に入るところと出るところで、$2$ つの辺そのものと交わります。内部を通らないときは、どの辺そのものとも交わりません。交点 $D$、$E$、$F$ は全部で $3$ 個なので、辺の延長上にあるものは $3-2=1$ 個か $3-0=3$ 個になります。

チェバの定理と同じ形の式になりますが、3本の直線が三角形の内部の1点で交わる場合と、1本の直線が三角形の辺（またはその延長）を横切る場合という状況が異なります。

![三角形ABCの辺BCの延長上の点D、辺CA上の点E、辺ABの点Fを通る直線ℓと、頂点A、B、Cから直線ℓへ下ろした垂線の足A'、B'、C'を示す図](triangle-theorems/images/menelaus-theorem.svg)

**証明**：直線 $DEF$ を $\ell$ とし、頂点 $A$、$B$、$C$ から $\ell$ に下ろした垂線の足をそれぞれ $A'$、$B'$、$C'$ とします。$D$ は直線 $BC$ と $\ell$ の交点なので、直角三角形 $BDB'$（直角は $B'$）と直角三角形 $CDC'$（直角は $C'$）を考えます。

$D$ が辺 $BC$ 上にある場合、$B$ と $C$ は点 $D$ を挟んで反対側にあり、$B'$ と $C'$ も同様に反対側にあるため、$\angle BDB'$ と $\angle CDC'$ は対頂角となり等しくなります。$D$ が辺 $BC$ の延長上にある場合（上図）、$B$ と $C$ は点 $D$ から見て同じ側にあり、$B'$ と $C'$ も同じ側にあるため、$\angle BDB'$ と $\angle CDC'$ はそもそも同一の角になり、当然等しくなります。

いずれの場合も角度が等しいので正弦の値も等しく、直角三角形の辺の比としての $\sin$ の定義（[三角比](trigonometry.md)）より $\sin\angle BDB' = \dfrac{BB'}{BD}$、$\sin\angle CDC'=\dfrac{CC'}{CD}$ なので $BD:DC = BB':CC'$ が成り立ちます。全く同様に、$A,B,C$（および対応する垂線の足 $A',B',C'$）を巡回的に $B,C,A$（$B',C',A'$）に読み替えれば $CE:EA = CC':AA'$、$AF:FB = AA':BB'$ が成り立つので、3つの式を辺々掛け合わせると

$$\frac{BD}{DC}\cdot\frac{CE}{EA}\cdot\frac{AF}{FB} = \frac{BB'}{CC'}\cdot\frac{CC'}{AA'}\cdot\frac{AA'}{BB'}=1$$

となり、メネラウスの定理が得られます。$\square$

**例題**：辺$BC$の延長上に点$D$を$BD:DC=3:1$（$D$は$C$の外側）となるようにとり、辺$CA$上に点$E$を$CE:EA=1:2$となるようにとる。直線$DE$が辺$AB$と交わる点を$F$とするとき、$AF:FB$を求める。メネラウスの定理より $\dfrac{BD}{DC}\cdot\dfrac{CE}{EA}\cdot\dfrac{AF}{FB}=1$ なので、$\dfrac{3}{1}\cdot\dfrac{1}{2}\cdot\dfrac{AF}{FB}=1$、$\dfrac{3}{2}\cdot\dfrac{AF}{FB}=1$、$AF:FB=2:3$。

---

## メネラウスの定理の使い方

メネラウスの定理の式は、三角形の頂点と、直線との交点を交互にたどって一周する順に比を並べたものです。三角形 $ABC$ の式 $\dfrac{BD}{DC}\cdot\dfrac{CE}{EA}\cdot\dfrac{AF}{FB}$ は、頂点 $B$ から交点 $D$、頂点 $C$、交点 $E$、頂点 $A$、交点 $F$ とたどって $B$ に戻っています。どの頂点から始めても、並ぶ比は同じなので積も変わりません。

この並べ方を使うと、図の中から別の三角形と直線を選んで定理を当てはめ、線分どうしの交点が線分を分ける比を求められます。

> **例題**：三角形 $ABC$ の辺 $BC$、$CA$ 上に、$BD:DC=2:1$、$CE:EA=3:2$ となる点 $D$、$E$ をとる。線分 $AD$ と $BE$ の交点を $P$ とするとき、$AP:PD$ を求める。
>
> 求めたいのは線分 $AD$ 上の比なので、$AD$ を $1$ 辺にもつ三角形 $ADC$ と、比が分かっている点 $B$、$E$ を通る直線 $BE$ を考える。直線 $BE$ は、三角形 $ADC$ の辺 $AD$ と点 $P$ で、辺 $CA$ と点 $E$ で、辺 $DC$ の延長と点 $B$ で交わる。この三角形では $D$ が頂点、$B$ が直線との交点の役割になる。
>
> 頂点 $A$ から交点 $P$、頂点 $D$、交点 $B$、頂点 $C$、交点 $E$ とたどって $A$ に戻る順に比を並べると、メネラウスの定理より
>
> $$\frac{AP}{PD}\cdot\frac{DB}{BC}\cdot\frac{CE}{EA}=1$$
>
> $BD:DC=2:1$ より、$BC=BD+DC$ は $3$ にあたるので、$DB:BC=2:3$ である。これと $CE:EA=3:2$ を代入すると
>
> $$\frac{AP}{PD}\cdot\frac{2}{3}\cdot\frac{3}{2}=1$$
>
> より $AP:PD=1:1$。

---

## 定理の逆

チェバの定理・メネラウスの定理は、どちらも逆が成り立ちます。

**チェバの定理の逆**：点 $D$、$E$、$F$ がそれぞれ辺 $BC$、$CA$、$AB$ 上にあり、

$$\frac{BD}{DC}\cdot\frac{CE}{EA}\cdot\frac{AF}{FB} = 1$$

が成り立つならば、3直線 $AD$、$BE$、$CF$ は1点で交わります。

**証明**：線分 $AD$ と $BE$ は、どちらも頂点と対辺上の点を結ぶ線分なので、三角形の内部で交わります。この交点を $P$ とし、直線 $CP$ と辺 $AB$ の交点を $F'$ とします。$P$ は三角形の内部の点なので、チェバの定理より次が成り立ちます。

$$\frac{BD}{DC}\cdot\frac{CE}{EA}\cdot\frac{AF'}{F'B} = 1$$

仮定の式と比べると、$AF':F'B = AF:FB$ です。$F'$ と $F$ はどちらも辺 $AB$ 上にあるので、$AB = AF'+F'B = AF+FB$ です。そのため $AF':AB = AF:AB$ となり、$AF' = AF$ です。よって $F'$ は $F$ と一致し、直線 $CF$ も $P$ を通ります。$\square$

**メネラウスの定理の逆**：点 $D$、$E$、$F$ が、それぞれ直線 $BC$、$CA$、$AB$ 上の頂点とは異なる点で、そのうち辺の延長上にあるものが $1$ 個か $3$ 個であるとします。このとき

$$\frac{BD}{DC}\cdot\frac{CE}{EA}\cdot\frac{AF}{FB} = 1$$

が成り立つならば、$3$ 点 $D$、$E$、$F$ は一直線上にあります。

**証明**：延長上にある点のうち $1$ つを $D$ とします（ほかの点が延長上にある場合も、文字を付け替えれば同じです）。

まず、直線 $EF$ と直線 $BC$ は平行ではありません。平行だとすると、三角形 $AFE$ と三角形 $ABC$ は相似になります。$\angle A$ が共通か対頂角で、平行線の同位角か錯角が等しいからです。相似比を $k$ とすると、$AF=k\,AB$、$AE=k\,AC$ です。$D$ が延長上にあるので、仮定より $E$、$F$ はどちらも辺上にあるか、どちらも延長上にあります。どちらも辺上なら、$FB=(1-k)AB$、$EC=(1-k)AC$ です。どちらも延長上なら、$FB$、$EC$ はそれぞれ $AB$、$AC$ のどちらも $(k-1)$ 倍か、どちらも $(k+1)$ 倍です。いずれの場合も $FB$ と $EC$ は $AB$ と $AC$ の同じ倍数なので、$AF:FB=AE:EC$ となり、$\dfrac{CE}{EA}\cdot\dfrac{AF}{FB}=1$ です。すると仮定の式から $BD=DC$ となり、$D$ は辺 $BC$ の中点になって、延長上にあることに反します。

そこで、直線 $EF$ と直線 $BC$ の交点を $D'$ とします。直線 $EF$ は頂点を通りません（通るとすると、直線 $EF$ が直線 $AB$ か $CA$ に重なり、$E$ か $F$ が頂点 $A$ になってしまいます）。メネラウスの定理より $\dfrac{BD'}{D'C}\cdot\dfrac{CE}{EA}\cdot\dfrac{AF}{FB}=1$ なので、仮定の式と比べて $BD':D'C=BD:DC$ です。

次に、$D'$ の位置を調べます。$D$ が延長上にあるので、仮定より、$E$、$F$ のうち延長上にあるものは $0$ 個か $2$ 個です。一方、メネラウスの定理の節で見たように、$D'$、$E$、$F$ のうち延長上にあるものは $1$ 個か $3$ 個です。この $2$ つが両立するのは、$D'$ も延長上にあるときだけです。

$D'$ と $D$ は、どちらも線分 $BC$ を同じ比に外分する点です。外分する点は比から $1$ つに決まるので、$D'$ は $D$ と一致します。よって $D$ は直線 $EF$ 上にあり、$3$ 点 $D$、$E$、$F$ は一直線上にあります。$\square$

---

## まとめ

角の二等分線は対辺を両側の辺の長さの比に内分し、外角の二等分線は外分します。チェバの定理は三角形の内部の1点から出る3本の線が満たす比の関係、メネラウスの定理は三角形の辺（の延長）を1本の直線が横切るときに満たす比の関係で、どちらも同じ形の式で表されます。

---

## 関連ページ

- [円の性質](circle-theorems.md)
