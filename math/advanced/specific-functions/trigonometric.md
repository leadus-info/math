---
title: 三角関数
description: "単位円上の点の座標として定義される三角関数sin・cos・tanと、正弦と余弦の2乗の和が1になるなどの基本性質・周期性、加法定理から導かれる2倍角・半角の公式、正弦と余弦の1次結合を1つの正弦にまとめる合成を扱う"
goal: "三角関数が単位円から定義されることを理解し、基本性質・加法定理・合成を使って値や式を扱えるようになる"
tags: [math, specific-functions, trigonometric]
stage: advanced
subject: 具体的な関数
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 応用編
    path: ../index.md
  - title: 三角関数
    path: trigonometric.md
requires:
  - title: 三角比
    path: ../geometry/trigonometry.md
  - title: 円
    path: ../geometry/circles.md
  - title: 点
    path: ../geometry/point.md
---

## 円の上を動く点

「三角比」では、原点を中心とする半径 $1$ の半円上の点の座標として、$0°\leq\theta\leq180°$ の範囲で $\cos\theta$、$\sin\theta$ を定義しました。\
しかし、角どうしを足したり引いたりすると、$120°+90°=210°$ や $30°-60°=-30°$ のように、この範囲を外れる角がすぐに現れます。\
この記事では角の和や差についての公式を扱うため、どんな角に対しても $\cos\theta$、$\sin\theta$ が決まるように定義を広げます。

原点を中心とする半径 $1$ の円を単位円といいます。\
単位円上の点 $(1,0)$ から出発し、円周に沿って角 $\theta$ だけ回った位置の点を考えます。\
$\theta$ が正のときは反時計回りに、負のときは時計回りに回ります。\
$\theta$ が $360°$ より大きいときは、$1$ 周以上回ることになります。\
この点の座標を $(\cos\theta,\sin\theta)$ と定めます。\
$0°\leq\theta\leq180°$ では、この点は「三角比」で使った半円上の点と同じなので、値も「三角比」の定義と一致します。

$$\tan\theta = \frac{\sin\theta}{\cos\theta} \quad (\cos\theta \neq 0)$$

以降ではラジアンで角度を表すため、度との対応を確認しておきます。**ラジアンと度の変換**：$\pi \text{ rad} = 180°$（$1 \text{ rad} \approx 57.3°$）\
角をラジアンという実数で表すので、$\sin\theta$、$\cos\theta$ は任意の実数 $\theta$ について値が決まります。

| 角度 | $0°$ | $30°$ | $45°$ | $60°$ | $90°$ |
|------|------|-------|-------|-------|-------|
| $\sin$ | $0$ | $\frac{1}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{3}}{2}$ | $1$ |
| $\cos$ | $1$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{1}{2}$ | $0$ |

---

## 基本性質

$$\sin^2\theta + \cos^2\theta = 1$$

単位円の方程式 $x^2 + y^2 = 1$ がそのままこの形になります。

単位円上で角度を $-\theta$ にすると、点は $x$ 軸に関して対称な位置に移ります（反射）。そのため $x$ 座標（$\cos$）は変わらず、$y$ 座標（$\sin$）の符号だけが反転します。

$$\sin(-\theta) = -\sin\theta \quad \text{（奇関数）}, \qquad \cos(-\theta) = \cos\theta \quad \text{（偶関数）}$$

> [!NOTE]
> 奇関数とは $f(-\theta)=-f(\theta)$ を満たす関数、偶関数とは $f(-\theta)=f(\theta)$ を満たす関数のことです。

**周期**：$\sin(\theta + 2\pi) = \sin\theta$、$\cos(\theta + 2\pi) = \cos\theta$（周期 $2\pi$）。$y = \sin\theta$ のグラフは山と谷が繰り返す波の形になります。音の振動・光の波・電流の変化——自然界の周期的な現象の多くは、三角関数の組み合わせで表せます。

---

## 加法定理

単位円上の2点間の距離を2通りの方法で表すことで、加法定理を導けます。角度 $\alpha$ の点を $\mathrm{P}=(\cos\alpha, \sin\alpha)$、角度 $\beta$ の点を $\mathrm{Q}=(\cos\beta, \sin\beta)$ とします。

まず、通常の2点間の距離の公式から

$$\mathrm{PQ}^2 = (\cos\alpha-\cos\beta)^2+(\sin\alpha-\sin\beta)^2$$

を展開し、基本性質 $\sin^2\theta+\cos^2\theta=1$ で整理すると

$$\mathrm{PQ}^2 = 2-2(\cos\alpha\cos\beta+\sin\alpha\sin\beta)$$

となります。一方、$\mathrm{P}$、$\mathrm{Q}$ をどちらも角度 $-\beta$ だけ回転させても2点間の距離は変わりません（回転不変性）。回転後は角度 $\alpha-\beta$ の点と角度 $0$ の点 $(1,0)$ になるので、同じ整理から

$$\mathrm{PQ}^2 = 2-2\cos(\alpha-\beta)$$

も成り立ちます。2つは同じ $\mathrm{PQ}^2$ を表すので、両者は等しく

$$\cos(\alpha-\beta) = \cos\alpha\cos\beta+\sin\alpha\sin\beta$$

が得られます。$\cos(\alpha+\beta)=\cos(\alpha-(-\beta))$ とみなし、この式で $\beta$ を $-\beta$ に置き換えると

$$\cos(\alpha+\beta) = \cos\alpha\cos(-\beta)+\sin\alpha\sin(-\beta)$$

となります。ここに基本性質の偶関数・奇関数の性質（$\cos(-\beta)=\cos\beta$、$\sin(-\beta)=-\sin\beta$）を代入すると

$$\cos(\alpha+\beta) = \cos\alpha\cos\beta-\sin\alpha\sin\beta$$

が得られます。

$\sin(\alpha+\beta)$ は、$\sin\theta=\cos\left(\theta-\dfrac{\pi}{2}\right)$ という関係を使って導けます。この関係は、既に導出した $\cos(\alpha-\beta)=\cos\alpha\cos\beta+\sin\alpha\sin\beta$ に $\alpha=\theta$、$\beta=\dfrac{\pi}{2}$ を代入し、最初の表の値 $\cos\dfrac{\pi}{2}=0$、$\sin\dfrac{\pi}{2}=1$ を使うと

$$\cos\left(\theta-\frac{\pi}{2}\right)=\cos\theta\cos\frac{\pi}{2}+\sin\theta\sin\frac{\pi}{2}=\sin\theta$$

のように、任意の実数 $\theta$ について成り立つことが分かります。まず、この関係に $\theta=\dfrac{\pi}{2}-\beta$ を代入すると

$$\sin\left(\frac{\pi}{2}-\beta\right) = \cos\left(\left(\frac{\pi}{2}-\beta\right)-\frac{\pi}{2}\right) = \cos(-\beta) = \cos\beta$$

が得られます。次に、$\sin(\alpha+\beta)=\cos\left((\alpha+\beta)-\dfrac{\pi}{2}\right)=\cos\left(\alpha-\left(\dfrac{\pi}{2}-\beta\right)\right)$ と変形し、既に導出済みの $\cos(\alpha-\beta)=\cos\alpha\cos\beta+\sin\alpha\sin\beta$（$\beta$ を $\dfrac{\pi}{2}-\beta$ に読み替えて適用）を使うと

$$\sin(\alpha+\beta) = \cos\alpha\cos\left(\frac{\pi}{2}-\beta\right)+\sin\alpha\sin\left(\frac{\pi}{2}-\beta\right)$$

となります。ここで、$\cos$ が偶関数であることから $\cos\left(\dfrac{\pi}{2}-\beta\right)=\cos\left(\beta-\dfrac{\pi}{2}\right)$ です。これは、最初の関係 $\sin\theta=\cos\left(\theta-\dfrac{\pi}{2}\right)$ に $\theta=\beta$ を代入した式 $\sin\beta=\cos\left(\beta-\dfrac{\pi}{2}\right)$ の右辺と一致するので、$\cos\left(\dfrac{\pi}{2}-\beta\right)=\sin\beta$ が分かります。これと先ほど求めた $\sin\left(\dfrac{\pi}{2}-\beta\right)=\cos\beta$ を代入すると、次が得られます。

$$\sin(\alpha + \beta) = \sin\alpha\cos\beta + \cos\alpha\sin\beta$$

$\cos(\alpha+\beta)$ を導いたときと同じように、この式で $\beta$ を $-\beta$ に置き換え、$\cos(-\beta)=\cos\beta$、$\sin(-\beta)=-\sin\beta$ を使うと、次が得られます。

$$\sin(\alpha-\beta) = \sin\alpha\cos\beta - \cos\alpha\sin\beta$$

ここまでに導いた $4$ つの式をまとめて、**加法定理**といいます。$\alpha$、$\beta$ はどんな実数でも成り立ちます。

$$
\begin{aligned}
\sin(\alpha+\beta) &= \sin\alpha\cos\beta+\cos\alpha\sin\beta \\
\sin(\alpha-\beta) &= \sin\alpha\cos\beta-\cos\alpha\sin\beta \\
\cos(\alpha+\beta) &= \cos\alpha\cos\beta-\sin\alpha\sin\beta \\
\cos(\alpha-\beta) &= \cos\alpha\cos\beta+\sin\alpha\sin\beta
\end{aligned}
$$

**例**：$\dfrac{5\pi}{12}=\dfrac{\pi}{4}+\dfrac{\pi}{6}$ です（度で表すと $75°=45°+30°$）。加法定理と最初の表の値を使うと、次のように求められます。

$$\sin\frac{5\pi}{12}=\sin\frac{\pi}{4}\cos\frac{\pi}{6}+\cos\frac{\pi}{4}\sin\frac{\pi}{6}=\frac{\sqrt2}{2}\cdot\frac{\sqrt3}{2}+\frac{\sqrt2}{2}\cdot\frac{1}{2}=\frac{\sqrt6+\sqrt2}{4}$$

**2倍角の公式**（$\beta = \alpha$ を代入）：

$$\sin 2\alpha = 2\sin\alpha\cos\alpha, \qquad \cos 2\alpha = \cos^2\alpha - \sin^2\alpha$$

**半角の公式**：

$$\sin^2\frac{\alpha}{2} = \frac{1 - \cos\alpha}{2}, \quad \cos^2\frac{\alpha}{2} = \frac{1 + \cos\alpha}{2}$$

半角の公式は、2倍角の公式と基本性質 $\sin^2\theta+\cos^2\theta=1$ から導けます。

まず $\sin^2\dfrac{\alpha}{2}$ について、$\cos2\alpha=\cos^2\alpha-\sin^2\alpha$ に $\cos^2\alpha=1-\sin^2\alpha$ を代入すると

$$\cos2\alpha = (1-\sin^2\alpha)-\sin^2\alpha = 1-2\sin^2\alpha$$

これを $\sin^2\alpha$ について整理すると $\sin^2\alpha=\dfrac{1-\cos2\alpha}{2}$。ここで $\alpha$ を $\dfrac{\alpha}{2}$ に置き換えると、次が得られます。

$$\sin^2\frac{\alpha}{2}=\frac{1-\cos\alpha}{2}$$

このとき $\cos\left(2\times\dfrac{\alpha}{2}\right)=\cos\alpha$ となっています。

$\cos^2\dfrac{\alpha}{2}$ も同じ手順で導けますが、代入する式は先ほど（$\sin^2\dfrac{\alpha}{2}$の導出）とは異なります。$\cos2\alpha=\cos^2\alpha-\sin^2\alpha$ に、今度は $\sin^2\alpha=1-\cos^2\alpha$ を代入すると

$$\cos2\alpha = \cos^2\alpha-(1-\cos^2\alpha) = 2\cos^2\alpha-1$$

これを $\cos^2\alpha$ について整理すると $\cos^2\alpha=\dfrac{1+\cos2\alpha}{2}$。ここでも $\alpha$ を $\dfrac{\alpha}{2}$ に置き換えると、次が得られます。

$$\cos^2\frac{\alpha}{2}=\frac{1+\cos\alpha}{2}$$

このとき $\cos\left(2\times\dfrac{\alpha}{2}\right)=\cos\alpha$ となっています。

**例**：$\cos\dfrac{\pi}{8}$ を求めます。半角の公式で $\alpha=\dfrac{\pi}{4}$ とすると、次のようになります。

$$\cos^2\frac{\pi}{8}=\frac{1+\cos\frac{\pi}{4}}{2}=\frac{1}{2}\left(1+\frac{\sqrt2}{2}\right)=\frac{2+\sqrt2}{4}$$

半角の公式で分かるのは $2$ 乗の値なので、平方根をとるときは角の位置から符号を決めます。\
$\dfrac{\pi}{8}$（$22.5°$）は $0$ と $\dfrac{\pi}{2}$ の間の角なので、単位円上の点の $x$ 座標は正で、$\cos\dfrac{\pi}{8}>0$ です。\
よって $\cos\dfrac{\pi}{8}=\dfrac{\sqrt{2+\sqrt2}}{2}$ です。

---

## 三角関数の合成

$a\sin\theta + b\cos\theta$ のように $\sin$ と $\cos$ が混ざった式も、加法定理を逆向きに使うと、1つの $\sin$ にまとめられます。$\sqrt{a^2+b^2}\sin(\theta+\varphi)$ を加法定理で展開すると

$$\sqrt{a^2+b^2}\sin(\theta+\varphi) = \sqrt{a^2+b^2}\cos\varphi\,\sin\theta + \sqrt{a^2+b^2}\sin\varphi\,\cos\theta$$

となります。これが $a\sin\theta+b\cos\theta$ と一致するように $\sin\theta$、$\cos\theta$ の係数を比較すると、$\sqrt{a^2+b^2}\cos\varphi=a$、$\sqrt{a^2+b^2}\sin\varphi=b$、すなわち

$$\cos\varphi = \frac{a}{\sqrt{a^2+b^2}}, \qquad \sin\varphi = \frac{b}{\sqrt{a^2+b^2}}$$

この $2$ 式は、分母の $\sqrt{a^2+b^2}$ が $0$ でないとき、つまり $a$、$b$ の少なくとも一方が $0$ でないときに限って意味をもちます。\
以下では、この場合を考えます。

この $2$ 式の $2$ 乗の和は $\cos^2\varphi+\sin^2\varphi=\dfrac{a^2+b^2}{a^2+b^2}=1$ となり、これは「基本性質」で確認した $\sin^2\theta+\cos^2\theta=1$ の関係と一致します。これは、点 $\left(\dfrac{a}{\sqrt{a^2+b^2}}, \dfrac{b}{\sqrt{a^2+b^2}}\right)$ が単位円上の点であることを意味します。「円の上を動く点」で見たように、$\theta$ を $0$ から $2\pi$ まで動かすと、単位円上のすべての点が $(\cos\theta,\sin\theta)$ の形で表されるので、この点に対応する角 $\varphi$ が存在します。この $\varphi$ をとれば、$a$、$b$ の少なくとも一方が $0$ でないとき、次の式が成り立ちます。

$$a\sin\theta + b\cos\theta = \sqrt{a^2+b^2}\,\sin(\theta+\varphi)$$

**例**：$\sin\theta+\cos\theta$ を合成する。$\sqrt{1^2+1^2}=\sqrt2$ で、$\cos\varphi=\sin\varphi=\dfrac{1}{\sqrt2}$ より $\varphi=\dfrac{\pi}{4}$（$=45°$）。よって $\sin\theta+\cos\theta=\sqrt2\sin\left(\theta+\dfrac{\pi}{4}\right)$。

この形にすると、最大値・最小値や周期といった $a\sin\theta+b\cos\theta$ の性質が、単一の $\sin$ の性質としてそのまま読み取れます。具体的には、最大値は $\sqrt{a^2+b^2}$、最小値は $-\sqrt{a^2+b^2}$、周期は $2\pi$ です。

---

## まとめ

三角関数は単位円上の点の座標として定義される周期関数です。$\sin^2\theta+\cos^2\theta=1$ という基本性質と加法定理を使うと、様々な角度の値を計算したり式を変形したりできます。また、加法定理を逆向きに使う三角関数の合成によって、$a\sin\theta+b\cos\theta$ の形の式を1つの $\sin$ にまとめ、その最大値・最小値や周期を調べられます。

---

## 関連ページ

- [微分](../analysis/derivatives.md)
