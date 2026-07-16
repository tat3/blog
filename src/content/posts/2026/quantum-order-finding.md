---
title: 位数発見の量子計算アルゴリズムを理解する
published: 2026-07-04
description: 位数発見の量子計算アルゴリズムを理解する
tags: ["数学", "量子計算", "アルゴリズム"]
category: 勉強
---

# 位数発見の量子計算アルゴリズムを理解する

## はじめに

量子アルゴリズムについて調べていたら何をやっているのかわからなくなってきたので具体的に値を計算してみる。

### 今回解きたい問題(位数発見)

$N, x$ に対して $x^r \equiv 1 \pmod{N}$ となる最小の正の整数 $r$ を求める。
$N = 143,\ x = 2$ なら $r = 60$ である。

## 位数発見のアルゴリズムの概要

詳細はニールセンチャンのIIを参照。ここではアルゴリズムの概要と結論のみ示す。

### 量子回路の構成

量子ビット $|0\rangle$ と $|1\rangle$ を $t$ 個ずつ用意する。前者を第1レジスタ、後者を第2レジスタと呼ぶことにする。

$t$ ビットに対して下記のように作用するユニタリ演算子 $U$ を考える。

$$
U|y\rangle = |xy \bmod N\rangle
$$

また、$H$ はアダマール演算子、$FT^{\dagger}$ を量子Fourier逆変換とする。

これらを用いて下記のような量子回路を構築する。

<svg viewBox="0 0 700 320" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;font-family:serif;margin:0 auto;display:block;" role="img" aria-label="位数発見アルゴリズムの量子回路図">
  <style>
    .wire { stroke: currentColor; stroke-width: 1.2; fill: none; }
    .box { fill: none; stroke: currentColor; stroke-width: 1.2; }
    .dot { fill: currentColor; }
    .glbl { fill: currentColor; font-size: 16px; text-anchor: middle; }
    .lbl { fill: currentColor; font-size: 16px; }
  </style>
  <!-- row1 (y=40) -->
  <line class="wire" x1="55" y1="40" x2="70" y2="40"/>
  <rect class="box" x="70" y="23" width="50" height="34"/>
  <text class="glbl" x="95" y="46">H</text>
  <line class="wire" x1="120" y1="40" x2="440" y2="40"/>
  <circle class="dot" cx="190" cy="40" r="4"/>
  <text class="glbl" x="330" y="35">&#8943;</text>
  <line class="wire" x1="510" y1="40" x2="550" y2="40"/>
  <rect class="box" x="550" y="23" width="40" height="34"/>
  <path class="wire" d="M 555 50 A 15 15 0 0 1 585 50"/>
  <line class="wire" x1="558" y1="48" x2="580" y2="28"/>
  <line class="wire" x1="590" y1="40" x2="650" y2="40"/>
  <text class="lbl" x="15" y="46">|0</text>
  <path class="wire" d="M 34 33 L 40 40 L 34 47"/>
  <!-- row2 (y=110) -->
  <line class="wire" x1="55" y1="110" x2="70" y2="110"/>
  <rect class="box" x="70" y="93" width="50" height="34"/>
  <text class="glbl" x="95" y="116">H</text>
  <line class="wire" x1="120" y1="110" x2="440" y2="110"/>
  <circle class="dot" cx="260" cy="110" r="4"/>
  <text class="glbl" x="330" y="105">&#8943;</text>
  <line class="wire" x1="510" y1="110" x2="550" y2="110"/>
  <rect class="box" x="550" y="93" width="40" height="34"/>
  <path class="wire" d="M 555 120 A 15 15 0 0 1 585 120"/>
  <line class="wire" x1="558" y1="118" x2="580" y2="98"/>
  <line class="wire" x1="590" y1="110" x2="650" y2="110"/>
  <text class="lbl" x="15" y="116">|0</text>
  <path class="wire" d="M 34 103 L 40 110 L 34 117"/>
  <!-- skipped-register indicator -->
  <circle class="dot" cx="19" cy="145" r="1.5"/>
  <circle class="dot" cx="19" cy="155" r="1.5"/>
  <circle class="dot" cx="19" cy="165" r="1.5"/>
  <!-- rowT (y=190) -->
  <line class="wire" x1="55" y1="190" x2="70" y2="190"/>
  <rect class="box" x="70" y="173" width="50" height="34"/>
  <text class="glbl" x="95" y="196">H</text>
  <line class="wire" x1="120" y1="190" x2="400" y2="190"/>
  <circle class="dot" cx="400" cy="190" r="4"/>
  <line class="wire" x1="400" y1="190" x2="440" y2="190"/>
  <line class="wire" x1="510" y1="190" x2="550" y2="190"/>
  <rect class="box" x="550" y="173" width="40" height="34"/>
  <path class="wire" d="M 555 200 A 15 15 0 0 1 585 200"/>
  <line class="wire" x1="558" y1="198" x2="580" y2="178"/>
  <line class="wire" x1="590" y1="190" x2="650" y2="190"/>
  <text class="lbl" x="15" y="196">|0</text>
  <path class="wire" d="M 34 183 L 40 190 L 34 197"/>
  <!-- FT dagger box spanning all register wires -->
  <rect class="box" x="440" y="20" width="70" height="210"/>
  <text class="glbl" x="475" y="130">FT&#8224;</text>
  <!-- vertical control lines down to the U gates -->
  <line class="wire" x1="190" y1="40" x2="190" y2="263"/>
  <line class="wire" x1="260" y1="110" x2="260" y2="263"/>
  <line class="wire" x1="400" y1="190" x2="400" y2="263"/>
  <!-- bottom register wire (y=280) -->
  <line class="wire" x1="55" y1="280" x2="165" y2="280"/>
  <rect class="box" x="165" y="263" width="50" height="34"/>
  <text class="glbl" x="190" y="286">U<tspan baseline-shift="super" font-size="10">2^0</tspan></text>
  <line class="wire" x1="215" y1="280" x2="235" y2="280"/>
  <rect class="box" x="235" y="263" width="50" height="34"/>
  <text class="glbl" x="260" y="286">U<tspan baseline-shift="super" font-size="10">2^1</tspan></text>
  <line class="wire" x1="285" y1="280" x2="330" y2="280"/>
  <text class="glbl" x="330" y="285">&#8943;</text>
  <line class="wire" x1="330" y1="280" x2="375" y2="280"/>
  <rect class="box" x="375" y="263" width="50" height="34"/>
  <text class="glbl" x="400" y="286">U<tspan baseline-shift="super" font-size="10">2^(t-1)</tspan></text>
  <line class="wire" x1="425" y1="280" x2="450" y2="280"/>
  <text class="lbl" x="15" y="286">|1</text>
  <path class="wire" d="M 34 273 L 40 280 L 34 287"/>
</svg>

この量子回路全体を $X$、$i$ ビット目の第1レジスタを制御ビットとして演算子 $A$ を作用する演算子を $\Lambda_i(A)$ とすると、

$$
X|0\rangle|1\rangle = FT^{\dagger}\,\Lambda_{t-1}\!\left(U^{2^{t-1}}\right)\cdots\Lambda_{0}\!\left(U^{2^{0}}\right)H|0\rangle|1\rangle
$$

という作用になる。ただしここで $|0\rangle, |1\rangle$ は $t$ ビットをまとめて表記している。また、どの状態に作用するかは明示的に書いていない。

### 位数発見のアルゴリズム

上記量子回路の第1レジスタを $t$ ビット分それぞれ読み、$y_j = 0, 1$ と $y = y_0 2^{t-1} + ... + y_{t-1} 2^0$ を得る。

$y/2^t$ は、$U$ の固有状態のラベルを $s\ (s = 0, \ldots, r-1)$ としたときの $s/r$ の推定値となっている。そこで

$$
\frac{y}{2^t} \approx \frac{s}{r}
$$

を最も良く近似する互いに素な $(s, r)$ の組を求めることで $r$ を得る。

この $r$ は $N, x$ の位数になっている可能性が高いが、必ず位数になっているとは限らない。
実際に $x^r \bmod N$ を計算し $1$ になれば終了、そうでなければ改めて上記を繰り返す。

:::note
実際は、測定が確率的に誤った $y$ を返すこと、真の $s, r$ が公約数を持つことがあるなどの問題がある。この記事では、後者には複数の測定で得た $r$ の最小公倍数を取るという対応を行うこととする。
:::

### アルゴリズムの適用例

$N = 21,\ x = 5$ で試す。仮に下のような結果が得られたとする。

|#|y/2^t|s/r|r|rの最小公倍数|
|--|--|--|--|--|
|1|0.3333|1/3|3|3|
|2|0.5000|1/2|2|6|
|3|1.0000|1/1|1|6|

実際、$r$ の最小公倍数 $6$ は正しい位数を与えている。

## 古典計算によるシミュレーション

量子計算の理解を深めるため、上記適用例を古典計算によって再現してみる。

また、$s/r$ の比だけから $s, r$ を正しく推定できるとは思えないのでもう少し複雑な問題で試してみる(末尾の丸め込みや確率的な不確かさのせいでそれほど都合よく約分されると思えない)。

### 測定データを再現するアルゴリズム

第2レジスタ $|1\rangle$ について下記関係式が成り立つ。

$$
|1\rangle = \frac{1}{\sqrt{r}} \sum_{s=0}^{r-1} |u_s\rangle
$$

ここで $|u_s\rangle$ は固有値 $e^{2\pi i s/r}$ を持つ $U$ の固有状態である。
よって測定によって得られる $s$ は $0, \ldots, r-1$ から一様な確率で選ばれる。

第1レジスタにアダマールゲートと $U^{2^j}$ を適用すると、第1レジスタは

$$
\frac{1}{\sqrt{2^t}} \sum_{k=0}^{2^t-1} e^{2\pi i k s / r} |k\rangle
$$

となる。
その後第1レジスタに逆Fourier変換を行う。これは古典的な逆Fourier変換で同じ値を計算できる。

測定によって状態 $|k\rangle$ が得られる確率は $|k\rangle$ の係数の二乗である。

以上をまとめると、下記の処理により測定データのサンプルを得られる。

```python
s = np.random.randint(0, r)
k = np.arange(2**t)
v = np.exp(2j*np.pi*k*s/r)
a = np.fft.fft(v) / 2**t # 下注
P = np.abs(a)**2
y = np.random.choice(2**t, p=P)
```

:::note
[numpyのFFTの定義](https://numpy.org/doc/stable/reference/routines.fft.html#implementation-details)は今回のFourier変換の定義とは符号の選び方が逆であるため`ifft()`ではなく`fft()`が適切。`1/2**t`もnumpyの定義では同係数がないことによる。
:::

### 古典計算と量子計算の比較

この方法だと`k`, `v`, `a`, `P`が長さ $2^t$ なので少なくとも $O(2^t)$ の計算が必要であり、特に`a`のFFTに $O(t 2^t)$ の計算が必要であるため計算に時間がかかる。

上記`P`は`s`に対して

$$
P_k = \bigg[\frac{1}{2^{t}} \frac{\sin(\pi 2^t (s/r - k / 2^t))}{\sin(\pi (s/r - k/2^t))}\bigg]^2
$$

であり、$s/r \approx k/2^{t}$ となる $k$ に対して鋭いピークを持つ(多分。一般には成り立たないかも)。
そのような $k$ は $s$ ごとに1個(あるいはその周辺の2, 3個)だけである。

計算機で $2^{t}$ 個の $P_k$ の分布を求めれば確実に正解の $k$ を求められるが、量子計算により自然界がいくつか($s$個)のピークから正解の $k$ を勝手に選び出してくれるため、効率的に計算できる。

### 測定データの再現

いずれも $t=16$ で計算。
数値が大きくなると $t$ を大きく設定しないと計算が不安定になるが、基本的には1-3回程度の測定で正しい位数が得られた。

$(N, x, r) = (21, 5, 6)$ の場合。

|#|s|y(測定値)|y/2^t|s/r|r|R(rの最小公倍数)|x^R≡1の検証|
|--|--|--|--|--|--|--|--|
|1|5|54613|0.8333|5/6|6|6|OK|
|2|1|10919|0.1666|1/6|6|6|OK|
|3|4|43692|0.6667|2/3|3|6|OK|
|4|5|54613|0.8333|5/6|6|6|OK|
|5|4|43689|0.6666|2/3|3|6|OK|
|6|3|32768|0.5000|1/2|2|6|OK|
|7|0|0|0.0000|0|1|6|OK|
|8|5|54614|0.8333|5/6|6|6|OK|

$(N, x, r) = (143, 2, 60)$ の場合。

|#|s|y(測定値)|y/2^t|s/r|r|R(rの最小公倍数)|x^R≡1の検証|
|--|--|--|--|--|--|--|--|
|1|10|10929|0.1668|1/6|6|6||
|2|29|31676|0.4833|29/60|60|60|OK|
|3|4|4369|0.0667|1/15|15|60|OK|
|4|50|54613|0.8333|5/6|6|60|OK|
|5|18|19661|0.3000|3/10|10|60|OK|
|6|34|37137|0.5667|17/30|30|60|OK|
|7|24|26214|0.4000|2/5|5|60|OK|
|8|53|57890|0.8833|53/60|60|60|OK|

$(N, x, r) = (607, 64, 101)$ の場合。

|#|s|y(測定値)|y/2^t|s/r|r|R(rの最小公倍数)|x^R≡1の検証|
|--|--|--|--|--|--|--|--|
|1|62|40230|0.6139|62/101|101|101|OK|
|2|26|16870|0.2574|139/540|540|54540||
|3|60|38932|0.5941|60/101|101|54540||
|4|98|63589|0.9703|98/101|101|54540||
|5|12|7786|0.1188|12/101|101|54540||
|6|3|1946|0.0297|16/539|539|29397060||
|7|43|27901|0.4257|43/101|101|29397060||
|8|81|52559|0.8020|81/101|101|29397060||

<details>
<summary>計算コード</summary>

```python
import numpy as np
from math import gcd
from fractions import Fraction

def sample_y(x, N, r, t):
    s = np.random.randint(0, r)
    k = np.arange(2**t)
    v = np.exp(2j * np.pi * k * s / r)
    a = np.fft.fft(v) / 2**t
    P = np.abs(a) ** 2
    y = np.random.choice(2**t, p=P)
    return s, y

def measure_order_candidates(N, x, r, t, trials=8):
    print(f"N={N}, x={x}, r={r}, t={t}")
    print(f"{'#':>2} {'s':>4} {'y':>7} {'y/2^t':>8} {'s/r':>10} {'r':>5} {'LCM':>8} 検証")

    cum_lcm = 1
    for i in range(1, trials + 1):
        s, y = sample_y(x, N, r, t)
        frac = Fraction(y, 2**t).limit_denominator(N)
        new_lcm = cum_lcm * frac.denominator // gcd(cum_lcm, frac.denominator)
        verified = "OK" if pow(x, new_lcm, N) == 1 else ""
        cum_lcm = new_lcm
        print(f"{i:>2} {s:>4} {y:>7} {y / 2**t:>8.4f} {f'{frac.numerator}/{frac.denominator}':>10} "
              f"{frac.denominator:>5} {cum_lcm:>8} {verified}")
    return cum_lcm

if __name__ == "__main__":
    for N, x, r, t in [(21, 5, 6, 16), (143, 2, 60, 16), (607, 64, 101, 16)]:
        measure_order_candidates(N, x, r, t)
        print()
```
</details>

## まとめ

位数発見が何をやっているかはなんとなく理解できた。
条件を満たすただ一つの整数を確率的に見つけるというのをやったことがなかったが、意外と安定して求まるのだなという印象を得た。

素因数分解は位数発見の方法が分かればそれほど難しくないので割愛。
