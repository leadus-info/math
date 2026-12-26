---
title: 極限の厳密な定義
description: "関数や数列の極限をε-δ論法・ε-N論法で厳密に定義し、収束の証明の書き方、各点収束と一様収束の違い、コーシー列による収束判定を解説する"
goal: "極限をε-δ論法で厳密に定義し、収束の証明を書けるようになり、一様収束とコーシー列による収束判定を説明できるようになる"
tags: [math, analysis, limits]
stage: bachelor
subject: 解析
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 発展編
    path: ../index.md
  - title: 極限の厳密な定義
    path: epsilon-delta.md
requires:
  - title: 極限
    path: ../../advanced/analysis/limits.md
  - title: 実数
    path: ../numbers/real-numbers.md
---

## 「近づく」を数式にする

「極限」の記事では、$x$ を $a$ に近づけたときの $f(x)$ の行き先を直感的に扱いました。しかし「近づく」という言葉のままでは、答えの出ない問いがあります。

たとえば $n=1,2,3,\dots$ に対して、$[0,1]$ 上の関数 $f_n(x)=x^n$ を考えます。どの $f_n$ も連続です。ところが $n$ を大きくしたときの $x^n$ の行き先は、$0\le x<1$ では $0$、$x=1$ では $1$ となり、$x=1$ で途切れます。連続な関数が近づいていった先は連続なのか、という問いに、「近づく」という直感だけでは答えられません。

ここでは、近づき方を不等式だけで表す**ε-δ論法**を導入します。上の $x^n$ の問いには、記事の後半で答えます。

> [!IMPORTANT]
> 「近づく」という直感だけでは答えられない問いがある。近づき方を不等式で言い直すのがε-δ論法である。

---

## 関数の極限の厳密な定義

$D$ を実数の部分集合とし、$f$ を $D$ 上の関数とします。点 $a$ については、どんなに小さな $\delta>0$ をとっても、$0<|x-a|<\delta$ を満たす $x\in D$ が存在することを仮定します。この仮定がないと、下の定義の条件を満たす $x$ が $1$ つもなくなり、どんな $L$ でも極限になってしまうからです。

**定義**：$\displaystyle\lim_{x\to a} f(x) = L$ とは、

$$\forall \varepsilon > 0,\ \exists \delta > 0 \text{ s.t. } \forall x\in D,\ \bigl(0 < |x - a| < \delta \Rightarrow |f(x) - L| < \varepsilon\bigr)$$

が成り立つことです。

記号 $\forall$ は「任意の（すべての）」、$\exists$ は「ある…が存在する」、$\Rightarrow$ は「ならば」と読みます。$\forall$ と $\exists$ をまとめて量化子と呼びます。s.t. は "such that" の略で、「〜を満たす」という意味です。定義式全体は、「どんな $\varepsilon>0$ に対しても、ある $\delta>0$ が存在して、$0<|x-a|<\delta$ を満たすすべての $x\in D$ について $|f(x)-L|<\varepsilon$ が成り立つ」と読みます。

この定義は、$2$ 人のやりとりとして捉えられます。相手が「$f(x)$ と $L$ の差を $\varepsilon$ 未満にせよ」と $\varepsilon$ を指定します。こちらはそれに応じて、「$x$ と $a$ の距離を $\delta$ 未満にすればよい」と $\delta$ を答えます。どんなに小さな $\varepsilon$ を指定されても答えられるとき、極限が $L$ であるといいます。$\delta$ は $\varepsilon$ を見てから決めるので、$\varepsilon$ に応じて変わってかまいません。

条件 $0<|x-a|$ は、$x=a$ そのものを除くためのものです。そのため極限は、$f(a)$ の値にも、$a\in D$ かどうかにもよりません。

定義式の一部を置き換えると、関連する極限も同じ形で定義できます。片側極限は、続く「微分の厳密な定義」でも使います。

- 右側極限 $\displaystyle\lim_{x\to a^+}f(x)=L$：条件 $0<|x-a|<\delta$ を $0<x-a<\delta$ に置き換えたもの。左側極限 $\displaystyle\lim_{x\to a^-}f(x)=L$ は $0<a-x<\delta$ に置き換えたもの。点 $a$ の仮定も、「$a$ の右側（左側）のいくらでも近くに $D$ の点がある」と読み替える。
- $\displaystyle\lim_{x\to\infty}f(x)=L$：$\forall\varepsilon>0,\ \exists M\ \text{s.t.}\ \forall x\in D,\ \bigl(x>M\Rightarrow|f(x)-L|<\varepsilon\bigr)$。$x\to-\infty$ は $x>M$ を $x<M$ に置き換えたもの。点 $a$ の仮定の代わりに、「どんな $M$ に対しても $x>M$（$x\to-\infty$ では $x<M$）を満たす $x\in D$ がある」ことを仮定する。
- $\displaystyle\lim_{x\to a}f(x)=\infty$：$\forall M,\ \exists\delta>0\ \text{s.t.}\ \forall x\in D,\ \bigl(0<|x-a|<\delta\Rightarrow f(x)>M\bigr)$。$-\infty$ への発散は $f(x)>M$ を $f(x)<M$ に置き換えたもの。

> [!IMPORTANT]
> 先に $\varepsilon$ が与えられ、$\delta$ はその $\varepsilon$ に応じて選んでよい。極限は $x=a$ での値によらない。

---

## ε-δ論法による証明の書き方

ε-δ論法で極限を証明するときは、まず $\delta$ を探す考察を行い、それから証明本体を書きます。ここでは、考察を**下書き**、提出する本体を**証明**として分けて示します。

**例1**：$\displaystyle\lim_{x\to 3}(2x - 1) = 5$ を示す。

**下書き**：差 $|(2x-1)-5|$ を $|x-3|$ で表します。

$$|(2x-1)-5| = |2x-6| = 2|x-3|$$

これを $\varepsilon$ 未満にしたいので、$|x-3|<\varepsilon/2$ であれば十分です。

**証明**：任意の $\varepsilon>0$ に対し、$\delta=\varepsilon/2$ とおく。$0<|x-3|<\delta$ を満たす任意の $x$ について、

$$|(2x-1)-5| = 2|x-3| < 2\delta = \varepsilon$$

が成り立つ。$\square$

例1では、差がちょうど $|x-3|$ の定数倍になったので、$\delta$ を $\varepsilon$ に比例させてとれました。差に $x$ に依存する因子が残る場合は、先に $\delta$ を制限してその因子を抑えます。

**例2**：$\displaystyle\lim_{x\to 3}x^2 = 9$ を示す。

**下書き**：差を因数分解します。

$$|x^2-9| = |x+3|\,|x-3|$$

因子 $|x+3|$ は $x$ によって変わります。そこで、先に $|x-3|<1$ に制限します。このとき $2<x<4$ なので $|x+3|<7$ です。すると $|x^2-9|<7|x-3|$ となるので、$|x-3|<\varepsilon/7$ でもあれば十分です。

2つの制限 $|x-3|<1$ と $|x-3|<\varepsilon/7$ を同時に満たすため、$\delta=\min(1,\varepsilon/7)$ ととります。$\min(p,q)$ は、$p$ と $q$ のうち小さいほうを表します。

**証明**：任意の $\varepsilon>0$ に対し、$\delta=\min(1,\varepsilon/7)$ とおく。$0<|x-3|<\delta$ を満たす任意の $x$ をとる。$|x-3|<1$ より $2<x<4$ なので、$|x+3|<7$ である。また $|x-3|<\varepsilon/7$ である。よって

$$|x^2-9| = |x+3|\,|x-3| < 7\cdot\frac{\varepsilon}{7} = \varepsilon$$

が成り立つ。$\square$

> [!IMPORTANT]
> 下書きで $|f(x)-L|$ を $|x-a|$ で抑えて $\delta$ を見つけ、証明は「任意の $\varepsilon>0$ に対し $\delta=\cdots$ とおく」から書く。$x$ に依存する因子が残るときは、先に $\delta$ を制限して抑える。

---

## 数列の極限の厳密な定義

**定義**：$\displaystyle\lim_{n\to\infty} a_n = L$ とは、

$$\forall \varepsilon > 0,\ \exists N \in \mathbb{N} \text{ s.t. } \forall n\in\mathbb{N},\ \bigl(n > N \Rightarrow |a_n - L| < \varepsilon\bigr)$$

が成り立つことです。ここで $\mathbb{N}$ は $0$ を含まない自然数全体 $\{1,2,3,\dots\}$ とします。「どんな精度 $\varepsilon$ を要求されても、十分先の項からはその精度で $L$ に収まる」という意味です。関数の極限で $\delta$ を答えた部分を、ここでは番号 $N$ を答えます。

**例**：$\displaystyle\lim_{n\to\infty}\frac{1}{n}=0$ を示す。

**下書き**：$|1/n-0|=1/n$ です。$1/n<\varepsilon$、つまり $n>1/\varepsilon$ となる番号から先を考えればよいことが分かります。

**証明**：任意の $\varepsilon>0$ をとる。「実数」で証明したアルキメデス性は、任意の実数 $x>0$ と $y>0$ に対して $nx>y$ となる自然数 $n$ が存在する、という性質である。これを $x=\varepsilon$、$y=1$ に適用すると、$N\varepsilon>1$ となる自然数 $N$ が存在する。$n>N$ を満たす任意の自然数 $n$ について、

$$\left|\frac{1}{n}-0\right| = \frac{1}{n} < \frac{1}{N} < \varepsilon$$

が成り立つ。$\square$

この証明では、条件を満たす $N$ が存在することを、アルキメデス性が保証しています。

> [!IMPORTANT]
> 数列の極限では、$\delta$ の代わりに番号 $N$ を答える。$N$ がとれることは、アルキメデス性などの実数の性質で保証する。

---

## 各点収束と一様収束

集合 $E\subset\mathbb{R}$ 上の関数 $f_1,f_2,f_3,\dots$ の並びを**関数列**といい、$\{f_n\}$ と書きます。関数列が近づいていく先も、$E$ 上の関数 $f:E\to\mathbb{R}$ とします。関数列の収束には、次の $2$ 種類があります。

$$\text{各点収束：}\quad \forall x\in E,\ \forall \varepsilon>0,\ \exists N\in\mathbb{N}\ \text{s.t.}\ \forall n\in\mathbb{N},\ \bigl(n>N\Rightarrow |f_n(x)-f(x)|<\varepsilon\bigr)$$

$$\text{一様収束：}\quad \forall \varepsilon>0,\ \exists N\in\mathbb{N}\ \text{s.t.}\ \forall x\in E,\ \forall n\in\mathbb{N},\ \bigl(n>N\Rightarrow |f_n(x)-f(x)|<\varepsilon\bigr)$$

各点収束は、各 $x\in E$ を固定するごとに、数列 $\{f_n(x)\}$ が $f(x)$ に収束することです。

両者の違いは、量化子 $\forall x\in E$ が $\exists N$ の前にあるか後にあるかです。各点収束では、$N$ を $x$ ごとに選び直してかまいません。一様収束では、$1$ つの $N$ がすべての $x\in E$ で通用しなければなりません。

一様収束は、誤差の上限を使っても書けます。$n$ を固定したとき、$\displaystyle\sup_{x\in E}|f_n(x)-f(x)|$ は、すべての $x\in E$ にわたる誤差 $|f_n(x)-f(x)|$ の上限です。上限は「実数」で定義したものです。一様収束は、十分大きな $n$ でこの上限が有限になり、$n\to\infty$ のとき $0$ に収束することと同じです。すべての $x\in E$ で誤差が $\varepsilon$ 未満なら、上限は $\varepsilon$ 以下になります。逆に上限が $\varepsilon$ 未満なら、すべての $x\in E$ で誤差は $\varepsilon$ 未満です。

**例（各点収束するが一様収束しない）**：$E=[0,1]$ 上で $f_n(x)=x^n$ を考える。

**各点収束すること**：各 $x$ を固定すると、$0\le x<1$ なら $x^n\to0$、$x=1$ なら $x^n=1$ です。よって $\{f_n\}$ は次の関数 $f$ に各点収束します。

$$f(x)=\begin{cases}0 & (0\le x<1)\\ 1 & (x=1)\end{cases}$$

**一様収束しないこと**：各 $n$ に対して $x_n=(1/2)^{1/n}$ とおきます。$0<x_n<1$ なので $f(x_n)=0$ であり、

$$|f_n(x_n)-f(x_n)|=x_n^{\,n}=\frac{1}{2}$$

です。よって $\displaystyle\sup_{x\in[0,1]}|f_n(x)-f(x)|\ge\frac{1}{2}$ がすべての $n$ で成り立ち、$0$ に収束しません。したがって $\{f_n\}$ は $[0,1]$ 上で一様収束しません。量化子の言葉でいえば、$x$ を $1$ に近づけるほど必要な $N$ が大きくなり、すべての $x$ に通用する $1$ つの $N$ はとれません。

この例では、各 $f_n$ は連続ですが、極限 $f$ は $x=1$ で不連続です。この現象と一様収束との関係は、次の節「一様収束が保証すること」で扱います。

> [!IMPORTANT]
> 各点収束と一様収束の違いは $\forall x$ と $\exists N$ の順序にある。一様収束では、$1$ つの $N$ がすべての $x$ で通用する必要がある。

---

## 一様収束が保証すること

一様収束のもとでは、各点収束では失われる性質が保たれます。この節では、ここまでと同じく $\{f_n\}$ を関数列、$f$ をその極限とします。定理は区間 $I$ 上で述べます。区間の各点 $a$ では、$a$ のいくらでも近くに区間の点があるので、関数の極限の定義の仮定が満たされます。

**定理（連続性の保存）**：区間 $I$ 上の連続関数の列 $\{f_n\}$ が $I$ 上で $f$ に一様収束するならば、$f$ は $I$ 上で連続である。

ここで $f$ が点 $a$ で連続であるとは、「極限」の記事と同じく $\displaystyle\lim_{x\to a}f(x)=f(a)$ が成り立つことです。

**証明**：点 $a\in I$ と $\varepsilon>0$ をとる。誤差を $3$ つに分けて足し合わせるので、それぞれを $\varepsilon/3$ 未満にする。一様収束の定義を正の数 $\varepsilon/3$ に適用すると、ある $N$ が存在して、$n>N$ ならすべての $x\in I$ で $|f_n(x)-f(x)|<\varepsilon/3$ となる。$n=N+1$ を $1$ つ固定する。$f_n$ は $a$ で連続なので、ある $\delta>0$ が存在して、$0<|x-a|<\delta$ を満たすすべての $x\in I$ で $|f_n(x)-f_n(a)|<\varepsilon/3$ となる。このような $x$ について、三角不等式より

$$
\begin{aligned}
|f(x)-f(a)| &\le |f(x)-f_n(x)|+|f_n(x)-f_n(a)|+|f_n(a)-f(a)| \\
&< \frac{\varepsilon}{3}+\frac{\varepsilon}{3}+\frac{\varepsilon}{3}=\varepsilon
\end{aligned}
$$

が成り立つ。よって $\displaystyle\lim_{x\to a}f(x)=f(a)$ である。$\square$

節「各点収束と一様収束」の例 $f_n(x)=x^n$ では、各 $f_n$ が連続なのに、極限 $f$ は $x=1$ で不連続でした。この定理の対偶により、この収束は一様ではあり得ません。各点収束だけでは連続性は保たれないのです。これが、節「「近づく」を数式にする」で立てた問いへの答えです。

**定理（積分と極限の交換）**：有界閉区間 $[a,b]$ 上の連続関数の列 $\{f_n\}$ が $[a,b]$ 上で $f$ に一様収束するならば、

$$\lim_{n\to\infty}\int_a^b f_n(x)\,dx=\int_a^b f(x)\,dx$$

である。

**証明**：仮定より、各 $f_n$ は連続なので $[a,b]$ 上で積分できる。定理（連続性の保存）より $f$ も連続なので、積分できる。このとき

$$
\begin{aligned}
\left|\int_a^b f_n(x)\,dx-\int_a^b f(x)\,dx\right|
&\le \int_a^b |f_n(x)-f(x)|\,dx \\
&\le (b-a)\sup_{x\in[a,b]}|f_n(x)-f(x)|
\end{aligned}
$$

が成り立つ。一様収束より右辺は $n\to\infty$ のとき $0$ に収束する。$\square$

証明の最後の評価では、区間の長さ $b-a$ が有限であることを使っています。区間が有界でなければ、この評価は成り立ちません。

**参考文献**：Rudin, W. (1976). *Principles of Mathematical Analysis* (3rd ed.). McGraw-Hill.（第7章。連続性の保存は Theorem 7.12）

> [!IMPORTANT]
> 一様収束なら、連続性が極限に受け継がれ、有界閉区間上で積分と極限を交換できる。各点収束だけでは連続性は保たれない。

---

## コーシーの収束判定

数列がどんな値に収束するかを知らなくても、収束するかどうかだけを判定する方法があります。

**定義**：$\{a_n\}$ が**コーシー列**であるとは、

$$\forall \varepsilon > 0,\ \exists N\in\mathbb{N} \text{ s.t. } \forall m,n\in\mathbb{N},\ \bigl(m,n > N \Rightarrow |a_m - a_n| < \varepsilon\bigr)$$

が成り立つことです。十分先の項どうしが、互いにいくらでも近くなるという条件です。この式には収束先 $L$ が現れません。そのため、収束先を知らなくても確かめられます。

**定理（コーシーの収束判定）**：実数列 $\{a_n\}$ が収束する $\iff$ $\{a_n\}$ がコーシー列である。

**証明（⟹方向）**：$\{a_n\}$ が $L$ に収束すると仮定し、任意の $\varepsilon>0$ をとります。収束の定義は任意の正の数について成り立つので、正の数 $\varepsilon/2$ に対して適用します。$\varepsilon/2$ を使うのは、後で $2$ つの差を足し合わせて $\varepsilon$ にするためです。すると、ある $N$ が存在して、$n>N$ ならば $|a_n-L|<\varepsilon/2$ となります。$m,n>N$ のとき、三角不等式より

$$|a_m-a_n| \leq |a_m-L|+|L-a_n| < \frac\varepsilon2+\frac\varepsilon2=\varepsilon$$

よって $\{a_n\}$ はコーシー列です。$\square$

逆方向の「コーシー列ならば収束する」は、完備性の公理（上限の存在）からボルツァーノ＝ワイエルシュトラスの定理を経て導かれる定理です。証明は[実数](../numbers/real-numbers.md)の「完備性から導かれる定理」の節にある「コーシー列の収束」で扱いました。

**例**：$\displaystyle s_n=\sum_{k=1}^{n}\frac{1}{k^2}$ で定まる数列 $\{s_n\}$ が収束することを示す。

**証明**：$k\ge2$ のとき、

$$\frac{1}{k^2}<\frac{1}{k(k-1)}=\frac{1}{k-1}-\frac{1}{k}$$

である。よって $m>n\ge1$ のとき、

$$
\begin{aligned}
0<s_m-s_n=\sum_{k=n+1}^{m}\frac{1}{k^2}
&<\sum_{k=n+1}^{m}\left(\frac{1}{k-1}-\frac{1}{k}\right) \\
&=\frac{1}{n}-\frac{1}{m}<\frac{1}{n}
\end{aligned}
$$

となる。任意の $\varepsilon>0$ に対し、アルキメデス性より $N\varepsilon>1$ となる自然数 $N$ をとる。$m>n>N$ ならば

$$|s_m-s_n|<\frac{1}{n}<\frac{1}{N}<\varepsilon$$

である。$m$ と $n$ を入れ替えても $|s_m-s_n|$ は同じであり、$m=n$ なら $|s_m-s_n|=0$ である。したがって、$m,n>N$ を満たすすべての $m,n$ で $|s_m-s_n|<\varepsilon$ が成り立つ。よって $\{s_n\}$ はコーシー列であり、定理（コーシーの収束判定）より収束する。$\square$

この証明では、極限値（$\pi^2/6$ であることが知られています）を使わずに収束が分かりました。

**参考文献**：Rudin, W. (1976). *Principles of Mathematical Analysis* (3rd ed.). McGraw-Hill.

> [!IMPORTANT]
> 実数列では、収束先を知らなくても、コーシー列であることを示せば収束が分かる。

---

## まとめ

ε-δ論法は「限りなく近づく」という直感を、不等式だけを使った厳密な言葉に置き換えたものです。関数の極限・数列の極限がこの枠組みで定義され、各点収束と一様収束の違い、コーシー列による収束判定が、極限の議論をより精密にします。

---

## 関連ページ

- [微分の厳密な定義](differentiability.md)
