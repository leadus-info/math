---
title: 微分の厳密な定義
description: "微分可能性を極限を用いて厳密に定義し、微分可能ならば連続であることと、絶対値関数が連続だが微分不可能であることをε-δ論法で証明したうえで、偏微分・全微分・ヤコビ行列による多変数への拡張と連鎖律の証明を扱う"
goal: "微分可能ならば連続であることを証明し、連続だが微分不可能な例を証明つきで説明し、偏微分・全微分・ヤコビ行列による多変数への一般化を扱えるようになる"
tags: [math, analysis, derivatives]
stage: bachelor
subject: 解析
hierarchy:
  - title: 数学
    path: ../../index.md
  - title: 発展編
    path: ../index.md
  - title: 微分の厳密な定義
    path: differentiability.md
requires:
  - title: 微分
    path: ../../advanced/analysis/derivatives.md
  - title: 極限の厳密な定義
    path: epsilon-delta.md
  - title: 行列の積
    path: ../linear-algebra/matrices-product.md
  - title: 微分の応用
    path: ../../advanced/analysis/derivatives-applications.md
---

## 微分可能性と連続性

**定義**：$f: \mathbb{R} \to \mathbb{R}$ が $x_0$ で微分可能であるとは、

$$f'(x_0) = \lim_{h \to 0} \frac{f(x_0+h) - f(x_0)}{h}$$

がε-δ論法の意味で存在することです。

極限の中の分数 $\dfrac{f(x_0+h) - f(x_0)}{h}$ を**差分商**といいます。差分商は、前提記事「微分」で平均変化率と呼んだものと同じです。

> [!NOTE]
> この記事では、記述を簡単にするため、関数の定義域を $\mathbb{R}$ や $\mathbb{R}^n$ 全体としています。しかし、微分可能性や連続性は、その点の近くでの値だけで決まります。そのため、$x_0$ を含むある開区間で定義された関数にも、極限の定義で考える $x_0$ から距離 $\delta$ 未満の点がすべてその開区間に入るように $\delta$ を小さくとれば、この記事の定義と定理がそのまま当てはまります。例えば、$x_0>0$ での $\sqrt{x}$ や $\ln x$ がそうです。後で扱う多変数の場合も同様です。

**定理**：$f$ が $x_0$ で微分可能ならば、$f$ は $x_0$ で連続である。

前提記事「微分」では、極限の積の性質を使ってこの定理を示しました。ここではε-δ論法の定義だけから、連続性の $\delta$ を具体的に作ります。

**証明**：上の定義の極限 $f'(x_0)$ が存在するとします。示すことは、任意の $\varepsilon>0$ に対して $\delta>0$ があり、$|h|<\delta$ ならば $|f(x_0+h)-f(x_0)|<\varepsilon$ となることです。これが $x_0$ での連続性です。

定義の極限で $\varepsilon=1$ とすると、ある $\delta_1>0$ があって、$0<|h|<\delta_1$ ならば

$$\left|\frac{f(x_0+h)-f(x_0)}{h}-f'(x_0)\right|<1$$

が成り立ちます。このとき三角不等式より

$$\left|\frac{f(x_0+h)-f(x_0)}{h}\right|\le\left|\frac{f(x_0+h)-f(x_0)}{h}-f'(x_0)\right|+|f'(x_0)|<1+|f'(x_0)|$$

です。両辺に $|h|$ を掛けると、$0<|h|<\delta_1$ のとき

$$|f(x_0+h)-f(x_0)|<\bigl(|f'(x_0)|+1\bigr)|h|$$

となります。

そこで

$$\delta=\min\left\{\delta_1,\ \frac{\varepsilon}{|f'(x_0)|+1}\right\}$$

とおきます。$0<|h|<\delta$ ならば、$|h|<\delta_1$ と $|h|<\dfrac{\varepsilon}{|f'(x_0)|+1}$ がともに成り立つので、

$$|f(x_0+h)-f(x_0)|<\bigl(|f'(x_0)|+1\bigr)|h|<\bigl(|f'(x_0)|+1\bigr)\cdot\frac{\varepsilon}{|f'(x_0)|+1}=\varepsilon$$

です。$h=0$ では $|f(x_0+h)-f(x_0)|=0$ なので、やはり $\varepsilon$ より小さくなります。よって $|h|<\delta$ ならば $|f(x_0+h)-f(x_0)|<\varepsilon$ であり、$f$ は $x_0$ で連続です。$\blacksquare$

---

## 逆は成り立たない：連続だが微分不可能な例

「微分可能性と連続性」の節の定理の逆、すなわち「連続ならば微分可能」は成り立ちません。最も基本的な反例は $f(x) = |x|$ です。

**命題**：$f(x) = |x|$ は $x=0$ で連続だが微分可能でない。

**証明**：まず連続性を示します。任意の $\varepsilon>0$ に対して $\delta=\varepsilon$ ととれば、$|h|<\delta$ のとき $\bigl||h|-0\bigr|=|h|<\varepsilon$ です。よって $f$ は $x=0$ で連続です。

次に微分可能でないことを示します。$x=0$ での差分商は

$$\frac{f(0+h)-f(0)}{h}=\frac{|h|}{h}=\begin{cases}1 & (h>0)\\ -1 & (h<0)\end{cases}$$

です。

この差分商の $h\to0$ での極限 $L$ が存在すると仮定します。極限の定義で $\varepsilon=1$ とすると、ある $\delta>0$ があって、$0<|h|<\delta$ ならば $\left|\dfrac{|h|}{h}-L\right|<1$ が成り立ちます。$h=\delta/2$ と $h=-\delta/2$ はどちらも $0<|h|<\delta$ を満たすので、

$$|1-L|<1,\qquad |-1-L|<1$$

です。すると三角不等式より

$$2=|1-(-1)|\le|1-L|+|L-(-1)|=|1-L|+|-1-L|<1+1=2$$

となり、$2<2$ という矛盾が生じます。よって差分商の極限は存在せず、$f$ は $x=0$ で微分可能ではありません。$\blacksquare$

グラフで見ると、$f(x)=|x|$ は $x=0$ で折れ曲がっています。差分商が $h>0$ では $1$、$h<0$ では $-1$ をとり、接線の傾きが左右で食い違うため、ただ $1$ つの接線が定まりません。

> [!TIP]
> $f(x)=|x|$ が微分可能でないのは、$x=0$ の $1$ 点だけです。一方で、どの点でも連続でありながら、どの点でも微分可能でない関数も存在します。例えば
>
> $$f(x)=\sum_{n=0}^{\infty}a^n\cos(b^n\pi x)\quad(0<a<1,\ b\text{ は奇数},\ ab>1+3\pi/2)$$
>
> がそうです。この関数はワイエルシュトラス関数と呼ばれます。式に添えた条件は、ワイエルシュトラスが最初に示したときのものです。
>
> 連続であることと、どの点でも微分可能でないことの証明は、参考文献に譲ります。
>
> **参考文献**：Weierstrass, K. (1895). Über continuirliche Functionen eines reellen Arguments, die für keinen Werth des letzteren einen bestimmten Differentialquotienten besitzen. In *Mathematische Werke*, Bd. 2, 71–74. Mayer & Müller.（$1872$ 年のベルリン科学アカデミーでの講演。一次資料）\
> Hardy, G. H. (1916). Weierstrass's non-differentiable function. *Transactions of the American Mathematical Society*, 17(3), 301–325.（この余弦級数がどの点でも微分可能でないことを、より弱い条件 $ab\ge 1$ のもとで証明している）

---

## 偏微分

$1$ 変数の微分を、複数の変数を持つ関数 $f: \mathbb{R}^n \to \mathbb{R}$ に一般化します。$\mathbb{R}^n$ の点を $x=(x_1,\ldots,x_n)$ と書きます。第 $i$ 成分だけが $1$ で、他の成分が $0$ のベクトルを $e_i$ と書きます。

**定義**：点 $x$ における $f$ の $x_i$ についての**偏微分**を

$$\frac{\partial f}{\partial x_i}(x) = \lim_{t\to 0} \frac{f(x + te_i) - f(x)}{t}$$

で定めます。これは、他の変数を固定して $x_i$ だけを動かしたときの微分です。

「微分可能性と連続性」の節の定理で見たとおり、$1$ 変数では微分可能なら連続でした。しかし多変数では、すべての偏微分が存在しても $f$ が連続であるとは限りません。例えば、$f(0,0) = 0$、$(x,y) \neq (0,0)$ のとき $f(x,y) = \dfrac{xy}{x^2+y^2}$ で定める関数を考えます。原点での偏微分は

$$\frac{\partial f}{\partial x}(0,0) = \lim_{t\to 0}\frac{f(t,0)-f(0,0)}{t} = \lim_{t\to 0}\frac{0}{t} = 0$$

となり、同様に $\dfrac{\partial f}{\partial y}(0,0) = 0$ も存在します。しかし $y=x$ に沿って原点に近づくと $f(x,x) = \dfrac{x^2}{2x^2} = \dfrac{1}{2}$（$x\neq 0$）となり、$f(0,0)=0$ に収束しません。よって $f$ は原点で連続ではありません。

> [!IMPORTANT]
> すべての偏微分が存在しても、関数が連続とは限らない。偏微分の存在は、$1$ 変数の微分可能性に代わる条件としては弱すぎる。

---

## 全微分可能性

偏微分の存在よりも強い条件として、全微分可能性を考えます。

$1$ 変数の微分可能性の定義は差分商、つまり $h$ で割る形をしています。多変数では $h$ がベクトルになり、ベクトルでは割れないので、この形のままでは持ち込めません。

そこで、$1$ 変数の定義を割り算を使わない形に書き直します。数 $a$ に対して $r(h)=f(x_0+h)-f(x_0)-ah$ とおくと、$h\neq0$ のとき

$$\frac{r(h)}{h}=\frac{f(x_0+h)-f(x_0)}{h}-a$$

です。右辺は差分商から $a$ を引いたものなので、「$f$ が $x_0$ で微分可能で $f'(x_0)=a$」は「$\dfrac{r(h)}{h}\to0$」と同じ条件です。さらに $\left|\dfrac{r(h)}{h}\right|=\dfrac{|r(h)|}{|h|}$ なので、次のように言い換えられます。

$$f \text{ が } x_0 \text{ で微分可能で } f'(x_0)=a \iff f(x_0+h)=f(x_0)+ah+r(h),\quad \lim_{h\to0}\frac{|r(h)|}{|h|}=0$$

この形なら、$ah$ を行列とベクトルの積に、$|h|$ をベクトルの長さに置き換えて、多変数に持ち込めます。

**定義**：$f:\mathbb{R}^n\to\mathbb{R}$ が点 $x$ で**全微分可能**であるとは、$1\times n$ 行列 $A=(a_1\ \cdots\ a_n)$ があって、

$$f(x+h)=f(x)+Ah+r(h),\qquad \lim_{h\to0}\frac{|r(h)|}{\|h\|}=0$$

が成り立つことです。

ここで $h=(h_1,\ldots,h_n)$ は $\mathbb{R}^n$ のベクトルで、縦ベクトルとみます。$Ah=a_1h_1+\cdots+a_nh_n$ は行列の積です。$\|h\|=\sqrt{h_1^2+\cdots+h_n^2}$ は $h$ の長さです。$r(h)$ は、$f(x+h)-f(x)-Ah$ として定まる量です。$A$ は点 $x$ ごとに決まります。

多変数の極限は、前提記事「極限の厳密な定義」の極限の定義で、変数の側の距離 $|x-a|$ をベクトルの長さに置き換えて定めます。例えば $\displaystyle\lim_{h\to0}F(h)=L$ とは、任意の $\varepsilon>0$ に対して $\delta>0$ があり、$0<\|h\|<\delta$ ならば $|F(h)-L|<\varepsilon$ となることです。値がベクトルの場合は、値の側の $|F(h)-L|$ も長さ $\|F(h)-L\|$ に置き換えます。多変数の関数の連続性も、同じ置き換えで定めます。

全微分可能性について調べる前に、行列とベクトルの積の長さを評価しておきます。$m\times n$ 行列 $M$ の $(i,j)$ 成分を $M_{ij}$ とし、成分の絶対値の和を $C_M=\sum_{i,j}|M_{ij}|$ とします。このとき、どのベクトル $v\in\mathbb{R}^n$ についても

$$\|Mv\|\le C_M\|v\|$$

が成り立ちます。ベクトルの長さは成分の絶対値の和以下です（両辺を $2$ 乗して比べるとわかります）。また、各成分について $|v_j|\le\|v\|$ です。この $2$ つから、次のように示せます。

$$\|Mv\|\le\sum_{i=1}^m\left|\sum_{j=1}^n M_{ij}v_j\right|\le\sum_{i=1}^m\sum_{j=1}^n|M_{ij}|\,\|v\|=C_M\|v\|$$

**定理**：$f$ が点 $x$ で全微分可能ならば、$f$ は $x$ で連続である。

**証明**：定義の極限で $\varepsilon=1$ とすると、ある $\delta_1>0$ があって、$0<\|h\|<\delta_1$ ならば $|r(h)|<\|h\|$ です。$Ah$ は成分が $1$ つのベクトルなので、行列による長さの評価から $|Ah|\le C_A\|h\|$ です。よって $0<\|h\|<\delta_1$ のとき

$$|f(x+h)-f(x)|=|Ah+r(h)|\le|Ah|+|r(h)|<(C_A+1)\|h\|$$

です。あとは「微分可能性と連続性」の節の証明と同じく、任意の $\varepsilon>0$ に対して $\delta=\min\left\{\delta_1,\ \dfrac{\varepsilon}{C_A+1}\right\}$ ととれば、$\|h\|<\delta$ ならば $|f(x+h)-f(x)|<\varepsilon$ となります。$\blacksquare$

これは、$1$ 変数の「微分可能ならば連続」に対応する定理です。したがって、「偏微分」の節の反例の関数 $\dfrac{xy}{x^2+y^2}$ は原点で連続でないので、原点で全微分可能でもありません。

**定理**：$f$ が点 $x$ で全微分可能ならば、すべての偏微分 $\dfrac{\partial f}{\partial x_i}(x)$ が存在し、$A$ の第 $i$ 成分 $a_i$ に一致する。

**証明**：定義の式で $h=te_i$（$t\neq0$）とおきます。次の $3$ つが成り立ちます。

- $te_i$ は第 $i$ 成分だけが $t$ のベクトルなので、$\|te_i\|=|t|$ です。
- 行列の積 $A(te_i)$ を計算すると第 $i$ 成分だけが残るので、$A(te_i)=a_it$ です。
- $t\to0$ のとき $te_i\to0$ なので、$\left|\dfrac{r(te_i)}{t}\right|=\dfrac{|r(te_i)|}{\|te_i\|}\to0$ です。

定義の式を $t$ で割ると

$$\frac{f(x+te_i)-f(x)}{t}=\frac{a_it+r(te_i)}{t}=a_i+\frac{r(te_i)}{t}$$

となり、$t\to0$ で右辺は $a_i$ に近づきます。$\blacksquare$

したがって、全微分可能なとき、$A$ は偏微分を並べた行列

$$A=\left(\frac{\partial f}{\partial x_1}(x)\ \cdots\ \frac{\partial f}{\partial x_n}(x)\right)$$

としてただ $1$ つに定まります。

ただし、連続で、すべての偏微分が存在するだけでは、全微分可能とは限りません。

$f(0,0)=0$、$(x,y)\neq(0,0)$ のとき $f(x,y)=\dfrac{x^2y}{x^2+y^2}$ で定める関数を考えます。

$\dfrac{x^2}{x^2+y^2}\le1$ なので $|f(x,y)|\le|y|\le\|(x,y)\|$ です。よって任意の $\varepsilon>0$ に $\delta=\varepsilon$ をとれば、$\|(x,y)\|<\delta$ で $|f(x,y)-f(0,0)|<\varepsilon$ となり、$f$ は原点で連続です。

$t\neq0$ のとき $f(t,0)=0$、$f(0,t)=0$ なので、原点での偏微分はどちらも $0$ です。

原点で全微分可能だとすると、偏微分が $A$ の成分になるという上の定理より $A=(0\ \ 0)$ で、$r(h)=f(h)$ です。$h=(t,t)$（$t\neq0$）とすると

$$\frac{|r(h)|}{\|h\|}=\frac{|f(t,t)|}{\sqrt2\,|t|}=\frac{|t|/2}{\sqrt2\,|t|}=\frac{1}{2\sqrt2}$$

です。$t\to0$ でも $0$ に近づかないので、$f$ は原点で全微分可能ではありません。

> [!IMPORTANT]
> 全微分可能ならば、$1$ 変数の微分可能性と同じく連続であり、近似に使う行列 $A$ は偏微分を並べたものとしてただ $1$ つに定まる。

---

## $C^1$ 級と全微分可能性

全微分可能であることを確かめるための十分条件を示します。

$\mathbb{R}^n$ の部分集合 $U$ が次を満たすとき、$U$ を**開集合**といいます。$U$ のどの点 $x$ についても、ある $\rho>0$ があって、$\|q-x\|<\rho$ を満たす点 $q$ がすべて $U$ に入ります。$\mathbb{R}^n$ 全体は、どの $\rho>0$ をとってもこの条件を満たすので、開集合です。

開集合 $U$ のすべての点で、$f$ の偏微分 $\dfrac{\partial f}{\partial x_1},\ldots,\dfrac{\partial f}{\partial x_n}$ がすべて存在して連続なとき、$f$ は $U$ 上で **$C^1$ 級** であるといいます。

**定理**：$f$ が開集合 $U$ 上で $C^1$ 級ならば、$f$ は $U$ の各点で全微分可能である。

**証明**：点 $x\in U$ をとり、開集合の定義の $\rho>0$ をとります。$A=\left(\dfrac{\partial f}{\partial x_1}(x)\ \cdots\ \dfrac{\partial f}{\partial x_n}(x)\right)$、$r(h)=f(x+h)-f(x)-Ah$ とおきます。示すことは $\dfrac{|r(h)|}{\|h\|}\to0$ です。以下では $0<\|h\|<\rho$ とします。

$x$ から $x+h$ へ、座標を $1$ つずつ動かして進みます。$p_0=x$、$p_j=p_{j-1}+h_je_j$（$j=1,\ldots,n$）とおくと $p_n=x+h$ なので、

$$f(x+h)-f(x)=\sum_{j=1}^n\bigl(f(p_j)-f(p_{j-1})\bigr)$$

です。$p_{j-1}+se_j-x=(h_1,\ldots,h_{j-1},s,0,\ldots,0)$ なので、$s$ が $0$ と $h_j$ の間にあれば $\|p_{j-1}+se_j-x\|\le\|h\|<\rho$ で、点 $p_{j-1}+se_j$ は $U$ に入ります。

$p_{j-1}$ と $p_j$ は第 $j$ 成分だけが違います。そこで $1$ 変数の関数 $\varphi_j(s)=f(p_{j-1}+se_j)$ を考えます。$f(p_j)-f(p_{j-1})=\varphi_j(h_j)-\varphi_j(0)$ です。$\varphi_j$ の差分商は

$$\frac{\varphi_j(s+t)-\varphi_j(s)}{t}=\frac{f\bigl((p_{j-1}+se_j)+te_j\bigr)-f(p_{j-1}+se_j)}{t}$$

です。右辺は、点 $p_{j-1}+se_j$ での $x_j$ についての偏微分の定義に現れる分数です。$s$ が $0$ と $h_j$ の間にあれば、この点は $U$ に入るので、$C^1$ 級の仮定からこの偏微分が存在します。よって $\varphi_j$ はその $s$ で微分可能で、$\varphi_j'(s)=\dfrac{\partial f}{\partial x_j}(p_{j-1}+se_j)$ です。

平均値の定理を使うには、$0$ と $h_j$ を両端とする閉区間で $\varphi_j$ が連続で、その内側の開区間で微分可能であればよいです。$\varphi_j$ はこの閉区間のすべての点で微分可能で、微分可能な関数は連続なので、どちらの仮定も満たされます。よって前提記事「微分の応用」の平均値の定理より、$h_j\neq0$ のとき、$0$ と $h_j$ の間のある $c_j$ について

$$\varphi_j(h_j)-\varphi_j(0)=\varphi_j'(c_j)\,h_j$$

です。$q_j=p_{j-1}+c_je_j$ とおくと、これは $f(p_j)-f(p_{j-1})=\dfrac{\partial f}{\partial x_j}(q_j)\,h_j$ と書けます。$h_j=0$ のときは $c_j=0$、つまり $q_j=p_{j-1}$ とすれば、両辺が $0$ となって同じ式が成り立ちます。

これを $r(h)$ に代入すると

$$
\begin{aligned}
r(h)&=\sum_{j=1}^n\frac{\partial f}{\partial x_j}(q_j)\,h_j-\sum_{j=1}^n\frac{\partial f}{\partial x_j}(x)\,h_j\\
&=\sum_{j=1}^n\left(\frac{\partial f}{\partial x_j}(q_j)-\frac{\partial f}{\partial x_j}(x)\right)h_j
\end{aligned}
$$

です。各 $j$ で $|h_j|\le\|h\|$ なので、

$$\frac{|r(h)|}{\|h\|}\le\sum_{j=1}^n\left|\frac{\partial f}{\partial x_j}(q_j)-\frac{\partial f}{\partial x_j}(x)\right|$$

です。

$p_{j-1}+se_j-x$ の式で $s=c_j$ とすると、$q_j-x=(h_1,\ldots,h_{j-1},c_j,0,\ldots,0)$ です。$|c_j|\le|h_j|$ なので、$\|q_j-x\|\le\|h\|$ です。

任意の $\varepsilon>0$ をとります。各偏微分 $\dfrac{\partial f}{\partial x_j}$ は $x$ で連続なので、ある $\delta_j>0$ があって、$\|q-x\|<\delta_j$ ならば $\left|\dfrac{\partial f}{\partial x_j}(q)-\dfrac{\partial f}{\partial x_j}(x)\right|<\dfrac{\varepsilon}{n}$ です。

$\delta=\min\{\rho,\delta_1,\ldots,\delta_n\}$ とします。$\rho$ を入れるのは、ここまでの式が $0<\|h\|<\rho$ のときに成り立つものだからです。$0<\|h\|<\delta$ ならば $\|q_j-x\|<\delta_j$ なので、$\dfrac{|r(h)|}{\|h\|}$ の評価の右辺の各項は $\dfrac{\varepsilon}{n}$ 未満です。よって $\dfrac{|r(h)|}{\|h\|}<\varepsilon$ となり、$f$ は $x$ で全微分可能です。$\blacksquare$

> [!IMPORTANT]
> 開集合上で偏微分がすべて存在して連続（$C^1$ 級）ならば、その各点で全微分可能である。

---

## ヤコビ行列

ここまでは、値が $1$ つの数である関数 $f:\mathbb{R}^n\to\mathbb{R}$ を考えました。次に、値がベクトルである関数 $f:\mathbb{R}^n\to\mathbb{R}^m$ を考えます。$f$ を成分で $f=(f_1,\ldots,f_m)$ と書きます。各 $f_i$ は $\mathbb{R}^n$ から $\mathbb{R}$ への関数です。

$f$ が点 $x$ で全微分可能であることは、「全微分可能性」の節の定義で $A$ を $m\times n$ 行列に、$r(h)$ を $\mathbb{R}^m$ のベクトルに替えて、

$$f(x+h)=f(x)+Ah+r(h),\qquad \lim_{h\to0}\frac{\|r(h)\|}{\|h\|}=0$$

が成り立つことと定めます。

$r(h)$ の第 $i$ 成分を $r_i(h)$、$A$ の第 $i$ 行を $A_i$ とすると、この式の第 $i$ 成分は $f_i(x+h)=f_i(x)+A_ih+r_i(h)$ です。各 $|r_i(h)|$ は $\|r(h)\|$ 以下です。また、$\|r(h)\|$ は $|r_1(h)|+\cdots+|r_m(h)|$ 以下です。したがって、$\dfrac{\|r(h)\|}{\|h\|}\to0$ は、すべての $i$ について $\dfrac{|r_i(h)|}{\|h\|}\to0$ となることと同じ条件です。つまり、$f$ が全微分可能であることと、各成分 $f_i$ が全微分可能であることは同値です。

各 $f_i$ に「全微分可能性」の節の定理（全微分可能ならば偏微分が存在して $A$ の成分に一致する）を適用すると、$A$ の第 $i$ 行は $\left(\dfrac{\partial f_i}{\partial x_1}(x)\ \cdots\ \dfrac{\partial f_i}{\partial x_n}(x)\right)$ です。よって $A$ は、$(i,j)$ 成分が $\dfrac{\partial f_i}{\partial x_j}(x)$ の $m\times n$ 行列です。この行列を、$f$ の点 $x$ における**ヤコビ行列**といい、$Jf(x)$ と書きます。

$$Jf(x)=\begin{pmatrix}\dfrac{\partial f_1}{\partial x_1}(x) & \cdots & \dfrac{\partial f_1}{\partial x_n}(x)\\ \vdots & & \vdots\\ \dfrac{\partial f_m}{\partial x_1}(x) & \cdots & \dfrac{\partial f_m}{\partial x_n}(x)\end{pmatrix}$$

行は成分 $f_i$ に、列は変数 $x_j$ に対応します。

また、各成分 $f_i$ が $C^1$ 級なら、「$C^1$ 級と全微分可能性」の節の定理（$C^1$ 級なら全微分可能）より各 $f_i$ は全微分可能です。上で見たとおり、$f$ の全微分可能性は各成分の全微分可能性と同値なので、$f$ も全微分可能です。

具体例として $f(x,y) = (x^2y,\ x+y)$（$f: \mathbb{R}^2 \to \mathbb{R}^2$）を考えます。各成分は多項式で、その偏微分も多項式なので連続です。よって $f$ は $\mathbb{R}^2$ 上で $C^1$ 級で、全微分可能です。各成分の偏微分は $\dfrac{\partial f_1}{\partial x}=2xy$、$\dfrac{\partial f_1}{\partial y}=x^2$、$\dfrac{\partial f_2}{\partial x}=1$、$\dfrac{\partial f_2}{\partial y}=1$ なので、ヤコビ行列は

$$Jf(x,y) = \begin{pmatrix} 2xy & x^2 \\ 1 & 1 \end{pmatrix}$$

です。

> [!IMPORTANT]
> $f:\mathbb{R}^n\to\mathbb{R}^m$ が全微分可能なとき、近似に使う行列 $A$ は、偏微分を並べたヤコビ行列 $Jf(x)$ である。

---

## 連鎖律

全微分可能な写像を合成すると、合成した写像のヤコビ行列は、それぞれのヤコビ行列の積になります。

**定理（連鎖律）**：$f:\mathbb{R}^n\to\mathbb{R}^m$ が点 $x$ で、$g:\mathbb{R}^m\to\mathbb{R}^p$ が点 $f(x)$ で全微分可能ならば、$g\circ f$ は $x$ で全微分可能で、

$$J(g\circ f)(x)=Jg(f(x))\,Jf(x)$$

が成り立つ。

右辺は、$g$ のヤコビ行列を点 $f(x)$ で、$f$ のヤコビ行列を点 $x$ で求めて掛けたものです。前提記事「行列の積」で見たように、行列の積は順序を入れ替えると一般に値が変わります。右辺の積の順序は、合成 $g\circ f$ の順序（$f$ が先、$g$ が後）に対応させて書きます。

$g$ が点 $f(x)$ の近くでだけ定義されている場合も、連鎖律は成り立ちます。$f$ の各成分は $x$ で全微分可能なので、「全微分可能性」の節の定理より $f$ は $x$ で連続です。そのため $\|h\|$ が十分小さければ、$f(x+h)$ は $g$ が定義された範囲に入り、以下の証明がそのまま使えます。

**証明**：$y=f(x)$、$P=Jf(x)$、$Q=Jg(y)$ とおきます。$P$ は $m\times n$ 行列、$Q$ は $p\times m$ 行列です。また、$k(h)=f(x+h)-f(x)$ とおきます。$f$ は $x$ で、$g$ は $y$ で全微分可能なので、

$$k(h)=Ph+r_f(h),\qquad g(y+k)=g(y)+Qk+r_g(k)$$

と書けて、$h\to0$ で $\dfrac{\|r_f(h)\|}{\|h\|}\to0$、$k\to0$ で $\dfrac{\|r_g(k)\|}{\|k\|}\to0$ です。

$f(x+h)=y+k(h)$ なので、$g$ の式で $k=k(h)$ とすると、行列の積の分配法則より

$$
\begin{aligned}
g(f(x+h))&=g(y)+Q\bigl(Ph+r_f(h)\bigr)+r_g(k(h))\\
&=g(f(x))+QPh+R(h)
\end{aligned}
$$

となります。ここで $R(h)=Q\,r_f(h)+r_g(k(h))$ です。示すことは $\dfrac{\|R(h)\|}{\|h\|}\to0$ です。これが示せれば、$g\circ f$ は $x$ で全微分可能で、そのヤコビ行列は $QP$ です。

$R(h)$ の第 $1$ 項 $Q\,r_f(h)$ を評価します。「全微分可能性」の節の行列による長さの評価から $\|Q\,r_f(h)\|\le C_Q\|r_f(h)\|$ なので、

$$\frac{\|Q\,r_f(h)\|}{\|h\|}\le C_Q\,\frac{\|r_f(h)\|}{\|h\|}\to0$$

です。

次に、$k(h)$ の大きさを評価します。$\dfrac{\|r_f(h)\|}{\|h\|}\to0$ なので、ある $\delta>0$ があって、$0<\|h\|<\delta$ ならば $\|r_f(h)\|\le\|h\|$ です。このとき

$$\|k(h)\|\le\|Ph\|+\|r_f(h)\|\le C_P\|h\|+\|h\|=(C_P+1)\|h\|$$

です。この評価が成り立つのは $0<\|h\|<\delta$ の範囲です。特に、$h\to0$ のとき $k(h)\to0$ です。

$R(h)$ の第 $2$ 項 $r_g(k(h))$ を評価します。$h\neq0$ でも $k(h)=0$ となることがあるので、$\|k\|$ で割る式はそのままでは使えません。そこで

$$\varepsilon_g(k)=\begin{cases}\dfrac{\|r_g(k)\|}{\|k\|} & (k\neq0)\\ 0 & (k=0)\end{cases}$$

とおきます。$g$ の式で $k=0$ とすると $r_g(0)=0$ なので、すべての $k$ で $\|r_g(k)\|=\varepsilon_g(k)\,\|k\|$ が成り立ちます。この書き方なら、$k(h)=0$ となる場合も区別せずに扱えます。$0<\|h\|<\delta$ ならば、$k(h)$ の大きさの評価より

$$\frac{\|r_g(k(h))\|}{\|h\|}=\varepsilon_g(k(h))\,\frac{\|k(h)\|}{\|h\|}\le(C_P+1)\,\varepsilon_g(k(h))$$

です。$h\to0$ のとき $k(h)\to0$ です。$\varepsilon_g(k)$ は $k\to0$ で $0$ に近づき、$\varepsilon_g(0)=0$ なので、$\varepsilon_g(k(h))\to0$ です。よって右辺は $0$ に近づきます。

以上の $2$ つの評価から、

$$\frac{\|R(h)\|}{\|h\|}\le\frac{\|Q\,r_f(h)\|}{\|h\|}+\frac{\|r_g(k(h))\|}{\|h\|}\to0$$

です。よって $g\circ f$ は $x$ で全微分可能で、そのヤコビ行列は $QP=Jg(f(x))\,Jf(x)$ です。$\blacksquare$

連鎖律の計算例として、「ヤコビ行列」の節の例 $f(x,y) = (x^2y,\ x+y)$ と、$g(u,v) = (u+v^2,\ uv)$（$g: \mathbb{R}^2 \to \mathbb{R}^2$）の合成 $g\circ f$ を考えます。$g$ の成分も多項式なので、$g$ も $\mathbb{R}^2$ 上で $C^1$ 級で全微分可能です。各成分の偏微分は $\dfrac{\partial g_1}{\partial u}=1$、$\dfrac{\partial g_1}{\partial v}=2v$、$\dfrac{\partial g_2}{\partial u}=v$、$\dfrac{\partial g_2}{\partial v}=u$ なので、ヤコビ行列は

$$Jg(u,v) = \begin{pmatrix} 1 & 2v \\ v & u \end{pmatrix}$$

です。$f$ の第 $1$ 成分 $u=x^2y$、第 $2$ 成分 $v=x+y$ を代入すると、

$$Jg(f(x,y)) = \begin{pmatrix} 1 & 2(x+y) \\ x+y & x^2y \end{pmatrix}$$

となります。

連鎖律より、$J(g\circ f)(x,y)=Jg(f(x,y))\,Jf(x,y)$ です。右辺の $2$ つの行列を掛けます。

$$J(g\circ f)(x,y) = \begin{pmatrix} 1 & 2(x+y) \\ x+y & x^2y \end{pmatrix}\begin{pmatrix} 2xy & x^2 \\ 1 & 1 \end{pmatrix}$$

積の各成分は、次のとおりです。

$$
\begin{aligned}
(1,1)\text{ 成分} &: 1\cdot 2xy+2(x+y)\cdot 1=2xy+2x+2y\\
(1,2)\text{ 成分} &: 1\cdot x^2+2(x+y)\cdot 1=x^2+2x+2y\\
(2,1)\text{ 成分} &: (x+y)\cdot 2xy+x^2y\cdot 1=3x^2y+2xy^2\\
(2,2)\text{ 成分} &: (x+y)\cdot x^2+x^2y\cdot 1=x^3+2x^2y
\end{aligned}
$$

よって

$$J(g\circ f)(x,y) = \begin{pmatrix} 2xy+2x+2y & x^2+2x+2y \\ 3x^2y+2xy^2 & x^3+2x^2y \end{pmatrix}$$

です。

直接計算しても確かめられます。合成した写像は

$$g(f(x,y)) = \bigl(x^2y+(x+y)^2,\ x^2y(x+y)\bigr) = (x^2y+x^2+2xy+y^2,\ x^3y+x^2y^2)$$

です。第 $1$ 成分を $x$、$y$ で偏微分すると $2xy+2x+2y$、$x^2+2x+2y$ です。第 $2$ 成分を $x$、$y$ で偏微分すると $3x^2y+2xy^2$、$x^3+2x^2y$ です。これらを並べた行列は、連鎖律で求めた $J(g\circ f)(x,y)$ と一致します。

> [!IMPORTANT]
> 全微分可能な写像の合成は全微分可能であり、そのヤコビ行列は、それぞれのヤコビ行列を対応する点で求めて掛けた積 $Jg(f(x))\,Jf(x)$ になる。

**参考文献**：Spivak, M. (1965). *Calculus on Manifolds*. W. A. Benjamin.（連鎖律（Theorem 2-2）、偏微分が連続なら全微分可能であること（Theorem 2-8））

> [!TIP]
> 全微分可能性の定義は、ベクトルの長さ $\|h\|$ と、$h$ について線形な近似 $Ah$ だけを使って書かれています。ここで線形とは、$A(h+h')=Ah+Ah'$、$A(ch)=c\,Ah$ を満たすことです。そのため、長さが定められた無限次元の空間（例えば関数を要素とする空間）の間の写像にも、同じ形の定義を考えられます。これを**フレシェ微分**といいます。ただし無限次元では、$A$ が線形でも、$h\to0$ のとき $Ah\to0$ となるとは限らないので、これを $A$ の条件に加えます。有限次元では、行列による長さの評価 $\|Ah\|\le C_A\|h\|$ からこの条件は自動的に成り立ちます。そのため、ヤコビ行列による全微分可能性は、フレシェ微分の $\mathbb{R}^n$ から $\mathbb{R}^m$ への場合にあたります。\
> **参考文献**：Dieudonné, J. (1960). *Foundations of Modern Analysis*. Academic Press.（第 $8$ 章）

---

## まとめ

微分可能ならば連続であることは、ε-δ論法の定義から連続性の $\delta$ を具体的に作って証明できます。逆は成り立ちません。$f(x)=|x|$ は $x=0$ で連続ですが、差分商が $h>0$ で $1$、$h<0$ で $-1$ をとるため、微分可能ではありません。

多変数関数では、すべての偏微分が存在しても連続とは限りません（$f(x,y)=xy/(x^2+y^2)$ が反例）。より強い条件である全微分可能性のもとでは、$f$ は連続で、すべての偏微分が存在し、行列 $A$ の各成分が偏微分に一致します。偏微分が連続な $C^1$ 級の関数は全微分可能であり、ヤコビ行列を用いた連鎖律 $J(g\circ f)(x) = Jg(f(x))\,Jf(x)$ が成り立ちます。

---

## 関連ページ

- [リーマン積分](riemann-integral.md)
