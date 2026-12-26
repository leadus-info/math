---
title: 準同型・同型
description: "群の構造を保つ写像である準同型・同型を定義し、核・像を用いて準同型定理を証明し、その応用として巡回群が整数全体またはnを法とする剰余類全体と同型であることを証明する"
goal: "準同型・同型を理解し、準同型定理を証明し、巡回群の分類を証明できるようになる"
tags: [math, algebra, abstract]
stage: bachelor
subject: 代数
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 発展編
    path: ../index.md
  - title: 準同型・同型
    path: abstract-homomorphisms.md
requires:
  - title: 群
    path: abstract-groups.md
---

## 準同型・同型

$G$、$H$ を群とします。写像 $\varphi: G \to H$ が、任意の $a, b \in G$ に対して $\varphi(ab) = \varphi(a)\varphi(b)$ を満たすとき、$\varphi$ を**群準同型**といいます。左辺の $ab$ は $G$ の演算で、右辺の $\varphi(a)\varphi(b)$ は $H$ の演算で計算します。演算を足し算で書く群では、その群の側の積を和に読み替えます。たとえば $G=(\mathbb{Z},+)$ なら、条件は $\varphi(k+l)=\varphi(k)\varphi(l)$ です。また、$G$、$H$ の単位元をそれぞれ $e_G$、$e_H$ と書きます。

- **核**：$\ker \varphi = \{g \in G : \varphi(g) = e_H\}$（正規部分群。後述の補題(c)で証明）
- **像**：$\mathrm{Im}\, \varphi = \{\varphi(g) : g \in G\}$（$H$ の部分群。後述の補題(d)で証明）

全単射な準同型を**同型写像**といいます。$G$ から $H$ への同型写像が存在するとき、$G$ と $H$ は**同型**であるといい、$G\cong H$ と書きます。

同型写像 $\varphi: G \to H$ の逆写像 $\varphi^{-1}: H \to G$ も準同型です。実際、任意の $x, y \in H$ について、

$$
\varphi\bigl(\varphi^{-1}(x)\varphi^{-1}(y)\bigr) = \varphi\bigl(\varphi^{-1}(x)\bigr)\varphi\bigl(\varphi^{-1}(y)\bigr) = xy = \varphi\bigl(\varphi^{-1}(xy)\bigr)
$$

です。$1$ つ目の等号は $\varphi$ が準同型であることによります。$\varphi$ は単射なので、両端を比べて $\varphi^{-1}(x)\varphi^{-1}(y)=\varphi^{-1}(xy)$ が得られます。$\varphi^{-1}$ は全単射でもあるので、$H$ から $G$ への同型写像です。したがって、$G\cong H$ ならば $H\cong G$ です。

同型な群は、元の呼び方の違いを除いて全く同じ演算構造を持ちます。そのため、代数的に区別できません。

次の補題の証明では、部分集合が部分群であることを次の判定法で確かめます。群 $G$ の部分集合 $S$ が、$e_G$ を含み、演算で閉じ（$a, b \in S$ ならば $ab \in S$）、逆元で閉じる（$a \in S$ ならば $a^{-1} \in S$）ならば、$S$ は $G$ の部分群です。理由は次の通りです。

- 演算で閉じるので、$G$ の演算は $S$ の上の二項演算になります。
- 結合律は $G$ の任意の元について成り立つので、$S$ の元についてもそのまま成り立ちます。
- $e_G$ は $G$ の単位元なので、$S$ の元に対しても単位元として働きます。
- $S$ の各元の逆元は、逆元で閉じることから $S$ に入ります。

この判定法は、$G$ を $H$ に読み替えれば $H$ の部分集合にもそのまま使えます。

**補題（準同型の基本性質）**：群準同型 $\varphi: G \to H$ について次が成り立ちます。

(a) $\varphi(e_G) = e_H$

(b) 任意の $g \in G$ に対し $\varphi(g^{-1}) = \varphi(g)^{-1}$

(c) $\ker\varphi$ は $G$ の正規部分群である

(d) $\mathrm{Im}\,\varphi$ は $H$ の部分群である

(e) $\varphi$ が単射であることと、$\ker\varphi = \{e_G\}$ であることは同値である

**証明**：(a) $\varphi(e_G) = \varphi(e_G e_G) = \varphi(e_G)\varphi(e_G)$ なので、両辺に左から $\varphi(e_G)^{-1}$ を掛けると $e_H = \varphi(e_G)$。

(b) (a)より $\varphi(g)\varphi(g^{-1}) = \varphi(gg^{-1}) = \varphi(e_G) = e_H$。よって $\varphi(g^{-1})$ は $\varphi(g)$ の逆元、すなわち $\varphi(g^{-1}) = \varphi(g)^{-1}$。

(c) (a)より $e_G \in \ker\varphi$。$k_1, k_2 \in \ker\varphi$ ならば $\varphi(k_1 k_2) = \varphi(k_1)\varphi(k_2) = e_H$ なので演算で閉じ、$k \in \ker\varphi$ ならば(b)より $\varphi(k^{-1}) = \varphi(k)^{-1} = e_H$ なので逆元も含みます。部分群の判定法より、$\ker\varphi$ は $G$ の部分群です。

次に正規性を示します。前提記事「群」の定義では、正規部分群は任意の $g \in G$ について $gHg^{-1} = H$ を満たす部分群です。そこで、任意の $g \in G$ について $g(\ker\varphi)g^{-1} \subseteq \ker\varphi$ と $\ker\varphi \subseteq g(\ker\varphi)g^{-1}$ の両方を示します。

まず $g(\ker\varphi)g^{-1} \subseteq \ker\varphi$ を示します。任意の $g \in G$、$k \in \ker\varphi$ について、

$$
\begin{aligned}
\varphi(gkg^{-1}) &= \varphi(g)\varphi(k)\varphi(g^{-1}) \\
&= \varphi(g)\varphi(k)\varphi(g)^{-1} \\
&= \varphi(g)e_H\varphi(g)^{-1} \\
&= e_H
\end{aligned}
$$

です。$1$ つ目の等号は準同型の定義を $2$ 回使ったもの、$2$ つ目は補題(b)、$3$ つ目は $k \in \ker\varphi$ によります。よって $gkg^{-1} \in \ker\varphi$ となり、$g(\ker\varphi)g^{-1} \subseteq \ker\varphi$ が任意の $g \in G$ について成り立ちます。

次に $\ker\varphi \subseteq g(\ker\varphi)g^{-1}$ を示します。$g \in G$ と $k \in \ker\varphi$ を任意に取ります。いま示した包含 $g(\ker\varphi)g^{-1} \subseteq \ker\varphi$ を、$g$ の代わりに $g^{-1}$ について使います。$(g^{-1})^{-1} = g$ なので、$g^{-1}kg \in \ker\varphi$ が得られます。一方、結合律と $gg^{-1} = g^{-1}g = e_G$ より $g(g^{-1}kg)g^{-1} = k$ です。つまり $k$ は、$\ker\varphi$ の元 $g^{-1}kg$ を左から $g$、右から $g^{-1}$ で挟んだ形をしているので、$k \in g(\ker\varphi)g^{-1}$ です。

この両方の包含 $g(\ker\varphi)g^{-1} \subseteq \ker\varphi$ と $\ker\varphi \subseteq g(\ker\varphi)g^{-1}$ から $g(\ker\varphi)g^{-1} = \ker\varphi$ となるので、$\ker\varphi$ は $G$ の正規部分群です。

(d) (a)より $e_H \in \mathrm{Im}\,\varphi$。$\varphi(g_1), \varphi(g_2) \in \mathrm{Im}\,\varphi$ ならば $\varphi(g_1)\varphi(g_2) = \varphi(g_1 g_2) \in \mathrm{Im}\,\varphi$ なので演算で閉じ、(b)より $\varphi(g)^{-1} = \varphi(g^{-1}) \in \mathrm{Im}\,\varphi$ なので逆元も含みます。部分群の判定法より、$\mathrm{Im}\,\varphi$ は $H$ の部分群です。

(e) まず、$\ker\varphi = \{e_G\}$ ならば $\varphi$ が単射であることを示します。$a, b \in G$ が $\varphi(a) = \varphi(b)$ を満たすとすると、

$$
\begin{aligned}
\varphi(ab^{-1}) &= \varphi(a)\varphi(b^{-1}) \\
&= \varphi(a)\varphi(b)^{-1} \\
&= \varphi(a)\varphi(a)^{-1} \\
&= e_H
\end{aligned}
$$

です。$1$ つ目の等号は準同型の定義、$2$ つ目は(b)、$3$ つ目は仮定 $\varphi(a) = \varphi(b)$ によります。よって $ab^{-1} \in \ker\varphi = \{e_G\}$ なので $ab^{-1} = e_G$ です。この両辺に右から $b$ を掛けると $a = b$ となるので、$\varphi$ は単射です。

逆に、$\varphi$ が単射ならば $\ker\varphi = \{e_G\}$ であることを示します。(a)より $\varphi(e_G) = e_H$ なので $e_G \in \ker\varphi$ です。$g \in \ker\varphi$ とすると $\varphi(g) = e_H = \varphi(e_G)$ で、$\varphi$ が単射なので $g = e_G$ です。したがって $\ker\varphi = \{e_G\}$ です。$\square$

> 例：$\{1,-1\}$ は掛け算について群をなします（単位元は $1$ で、各元の逆元は自分自身です）。写像 $\varphi:(\mathbb{Z},+)\to(\{1,-1\},\times)$ を $\varphi(k)=(-1)^k$ で定めます。
>
> $\mathbb{Z}$ の演算は足し算なので、準同型の条件は $\varphi(k+l)=\varphi(k)\varphi(l)$ です。これは $(-1)^{k+l}=(-1)^k(-1)^l$ から成り立ちます。
>
> 核は $(-1)^k=1$ となる整数 $k$ 全体、つまり偶数全体 $2\mathbb{Z}$ です。像は $\{1,-1\}$ 全体です。
>
> $\varphi(0)=\varphi(2)=1$ なので $\varphi$ は単射でなく、同型写像ではありません。

> [!IMPORTANT]
> 群準同型は単位元と逆元を保ちます。核 $\ker\varphi$ は正規部分群、像 $\mathrm{Im}\,\varphi$ は部分群であり、核が $\{e_G\}$ であることと単射であることは同値です。

---

## 準同型定理

**準同型定理（第一同型定理）**：群準同型 $\varphi: G \to H$ に対し、剰余類 $g\ker\varphi$ に $\varphi(g)$ を対応させる写像 $G/\ker\varphi \to \mathrm{Im}\,\varphi$ は、矛盾なく定まる全単射な準同型である。したがって $G / \ker \varphi \cong \mathrm{Im}\, \varphi$ である。

**証明**：$K = \ker\varphi$ とします。前節の補題(c)より $K$ は $G$ の正規部分群なので、商群 $G/K$ が矛盾なく定義されます。写像 $\psi: G/K \to \mathrm{Im}\,\varphi$ を $\psi(gK) = \varphi(g)$ で定義します。

*well-defined性*：$gK = g'K$ とすると、$g' = g'e_G \in g'K = gK$ なので、ある $k \in K$ を用いて $g' = gk$ と書けます。左から $g^{-1}$ を掛けると $g^{-1}g' = k \in K$、すなわち $\varphi(g^{-1}g') = e_H$。前節の補題(b)より $\varphi(g^{-1}) = \varphi(g)^{-1}$ なので $\varphi(g)^{-1}\varphi(g') = e_H$ となり $\varphi(g) = \varphi(g')$。したがって $\psi$ は代表元の取り方によらず定まります。

*準同型であること*：$\psi((gK)(g'K)) = \psi(gg'K) = \varphi(gg') = \varphi(g)\varphi(g') = \psi(gK)\psi(g'K)$。$1$ つ目の等号は商群の演算の定義 $(gK)(g'K) = (gg')K$ により、$3$ つ目の等号は $\varphi$ が準同型であることによります。

*単射性*：$\psi(gK) = e_H$ とすると $\varphi(g) = e_H$、すなわち $g \in K$。これは $gK = K$（$G/K$ の単位元）を意味するので、$\ker\psi = \{K\}$（$G/K$ の単位元のみ）です。$\psi$ が準同型であることは既に示した通りなので、前節の補題(e)を $\psi$ に適用すると $\psi$ は単射です。

*全射性*：$\mathrm{Im}\,\varphi$ の任意の元は、ある $g \in G$ を用いて $\varphi(g)$ と書けるので、$\psi(gK) = \varphi(g)$ よりその元は $\psi$ の像に含まれます。

以上より $\psi$ は全単射な準同型、すなわち同型写像なので $G/K \cong \mathrm{Im}\,\varphi$。$\square$

> 例：$\varphi(k)=(-1)^k$ で定めた準同型 $\varphi:(\mathbb{Z},+)\to(\{1,-1\},\times)$ では、核が $2\mathbb{Z}$、像が $\{1,-1\}$ です。したがって準同型定理より $\mathbb{Z}/2\mathbb{Z}\cong\{1,-1\}$ です。
>
> 同型写像は $[0]\mapsto 1$、$[1]\mapsto -1$ で、偶数の類を $1$ に、奇数の類を $-1$ に送ります。

> [!IMPORTANT]
> 群準同型 $\varphi$ について $G/\ker\varphi\cong\mathrm{Im}\,\varphi$ が成り立ちます。剰余類 $g\ker\varphi$ に $\varphi(g)$ を対応させる写像がこの同型を与えます。

---

## 巡回群の分類

群 $G$ と $g \in G$ に対し、整数乗 $g^n$ を次のように定めます。$g^0 = e_G$ とします。正の整数 $n$ については、$g^n$ は $g$ を $n$ 個掛けたものです。負の整数 $n$ については、$g^n = (g^{-1})^{-n}$ とします。

この定め方のもとで、任意の整数 $k$、$l$ について指数法則 $g^{k+l} = g^k g^l$ が成り立ちます。$k$、$l$ が同符号または一方が $0$ のときは、掛ける $g$（または $g^{-1}$）の個数を数えれば分かります。異符号のときは、隣り合う $g$ と $g^{-1}$ が打ち消し合い、残る個数が $|k+l|$ になることから分かります。

$g \in G$ に対し、$\langle g \rangle = \{g^n \mid n \in \mathbb{Z}\}$ と書きます。群 $G$ が、ある $g \in G$ によって $G = \langle g \rangle$ と書けるとき、$G$ を**巡回群**といいます。

有限群 $G$ の要素数 $|G|$ を $G$ の**位数**といいます。

分類の証明では、$\mathbb{Z}$ の部分群の形を使います。

**補題（$\mathbb{Z}$ の部分群）**：$\mathbb{Z}$ の任意の部分群 $S$ は、ある整数 $m \geq 0$ によって $S = m\mathbb{Z}$ と書ける。

**証明**：$S = \{0\}$ なら $m = 0$ とすればよいので、$S \neq \{0\}$ とします。このとき $S$ は $0$ でない元 $k$ を含みます。$S$ は逆元で閉じるので $-k \in S$ であり、$k$ と $-k$ の一方は正なので、$S$ は正の元を含みます。$S$ の正の元のうち最小のものを $m$ とします。

$m$ の整数倍は、$m$ または $-m$ を何回か足し合わせて得られるので、すべて $S$ に入ります。よって $m\mathbb{Z} \subseteq S$ です。

逆に、$k \in S$ を任意に取り、$k = qm + r$（$q$ は整数、$0 \leq r < m$）と割り算をします。$m\mathbb{Z} \subseteq S$ より $qm \in S$ です。$S$ は足し算と符号の反転で閉じるので、$r = k - qm \in S$ です。$m$ は $S$ の正の元のうち最小なので、$0 \leq r < m$ より $r = 0$ です。よって $k = qm \in m\mathbb{Z}$ となり、$S \subseteq m\mathbb{Z}$ です。$\square$

**命題**：巡回群 $G$ について、$G$ が位数 $n$ の有限群ならば $\mathbb{Z}/n\mathbb{Z} \cong G$ であり、$G$ が無限群ならば $\mathbb{Z} \cong G$ である。

**証明**：$G = \langle g \rangle$ とし、写像 $\varphi: \mathbb{Z} \to G$ を $\varphi(k) = g^k$ で定めます。$\mathbb{Z}$ の演算は足し算なので、示すべき条件は $\varphi(k+l) = \varphi(k)\varphi(l)$ です。

$$
\varphi(k+l) = g^{k+l} = g^k g^l = \varphi(k)\varphi(l)
$$

の $2$ つ目の等号は指数法則によるので、$\varphi$ は準同型です。$G = \langle g \rangle$ より、$G$ の元はすべて $g^k$ の形なので、$\varphi$ は全射です。

$\ker\varphi$ は補題(c)より $\mathbb{Z}$ の部分群です。したがって補題（$\mathbb{Z}$ の部分群）より、ある整数 $m \geq 0$ によって $\ker\varphi = m\mathbb{Z}$ と書けます。以下、この $m$ で場合を分けます。

- $m = 0$ のとき：$\ker\varphi = \{0\}$ なので、補題(e)より $\varphi$ は単射です。全射でもあるので、$\varphi$ は $\mathbb{Z}$ から $G$ への同型写像であり、$\mathbb{Z} \cong G$ です。$G$ は $\mathbb{Z}$ と全単射で対応するので、無限群です。
- $m > 0$ のとき：準同型定理より $\mathbb{Z}/m\mathbb{Z} \cong G$ です。$\mathbb{Z}/m\mathbb{Z} = \{[0], [1], \ldots, [m-1]\}$ の $m$ 個の類は、どの $2$ つも差が $m$ の倍数にならないので互いに異なります。同型写像は全単射なので、$G$ は有限群で $|G| = m$ です。

$m \geq 0$ なので、どちらか一方の場合が必ず起こります。$G$ が無限群なら、$m > 0$ の場合は $G$ が有限になるので起こらず、$m = 0$ の場合にあたるので $\mathbb{Z} \cong G$ です。$G$ が位数 $n$ の有限群なら、$m = 0$ の場合は $G$ が無限になるので起こりません。よって $m > 0$ の場合にあたり、$m = |G| = n$ なので $\mathbb{Z}/n\mathbb{Z} \cong G$ です。$\square$

巡回群の分類は、準同型定理と $\mathbb{Z}$ の部分群の補題から従います。

> [!NOTE]
> $G = \langle g \rangle$ のとき、$g^k = e_G$ となる整数 $k$ 全体は $\ker\varphi = m\mathbb{Z}$ です。したがって、$G$ が無限群（$m = 0$）なら、$g^k = e_G$ となる正の整数 $k$ はありません。$G$ が位数 $n$ の有限群（$m = n$）なら、$g^k = e_G$ となる最小の正の整数 $k$ は $n$ です。

> [!IMPORTANT]
> 巡回群 $G = \langle g \rangle$ は、準同型 $k \mapsto g^k$ の核 $m\mathbb{Z}$ によって決まり、$m = 0$ なら $\mathbb{Z}$ と、$m > 0$ なら $\mathbb{Z}/m\mathbb{Z}$ と同型です。

**参考文献**（準同型定理・巡回群の分類）：Lang, S. (2002). *Algebra* (3rd ed.). Springer.

---

## まとめ

準同型は群の構造を保つ写像で、$G/\ker\varphi \cong \mathrm{Im}\,\varphi$ という準同型定理は、$\psi(gK)=\varphi(g)$ がwell-defined・準同型・全単射であることを順に確かめることで証明できます。この定理を $\varphi(k)=g^k$ に適用し、$\mathbb{Z}$ の部分群が $m\mathbb{Z}$ の形に限ることと合わせると、巡回群がすべて $\mathbb{Z}$ か $\mathbb{Z}/n\mathbb{Z}$ と同型であることが分かります。

---

## 関連ページ

- [抽象代数](abstract.md)
