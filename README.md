# Chatterjee の「新しい相関係数」ξ を Julia で確かめる

Chatterjee (2021) の相関係数 $\xi_n$ と、Lin & Han (2023) の改良版 $\xi_{n,M}$ を Julia で実装し、シミュレーションで性質を確かめたノートブックです。

- ノートブック：[xi_correlation.ipynb](xi_correlation.ipynb)（出力・図つき）
- 元記事：大澤裕一「『新しい相関係数』のその後」（note, 2026-12-14） https://note.com/hirokazuohsawa/n/nb4cf120f2516

## 内容

1. $\xi_n$ の定義と実装（同順位なし版・一般形）
2. 元記事の図 2 の順位列で $\xi_n$ を計算する
3. 直線・放物線・正弦曲線・独立の 4 例でピアソンの $r$ と比べる
4. 非対称性 $\xi(X,Y)\neq\xi(Y,X)$
5. 独立のときの漸近正規性 $\sqrt{n}\,\xi_n \to N(0, 2/5)$ と p 値
6. ノイズの大きさと $\xi_n$
7. Lin & Han (2023) の改良版 $\xi_{n,M}$ と検出力（元記事の図 3-3 の再現）
8. 【深掘り】ちょうどよい $M$ はいくつか
   - 帰無分布のばらつきを「差の項」と「端の項」に分解
   - 原論文（arXiv:2108.06828v1）の定義・分散公式・検定統計量 $\xi^\pm_{n,M}$ との照合
   - 4 つの検定（元記事の片側 $\xi_{n,M}$、論文の $\xi^\pm_{n,M}$、差だけ、端だけ）の比較
9. ブートストラップの落とし穴（通常のブートストラップとサブサンプリング）

## 動作環境

- Julia 1.13.5（macOS, Apple M1）
- Random, Statistics, StatsBase, Distributions, Plots
- グラフの日本語表示に [PlotsGRBackendFontJaEmoji](https://github.com/ujimushi/PlotsGRBackendFontJaEmoji.jl)（General レジストリ外）

```julia
using Pkg
Pkg.add(["Plots", "StatsBase", "Distributions"])
Pkg.add(url = "https://github.com/ujimushi/PlotsGRBackendFontJaEmoji.jl")
```

ノートブック全体の実行には数分かかります（モンテカルロ・シミュレーションが多いため）。

## 参考文献

- S. Chatterjee (2021), A New Coefficient of Correlation, *JASA* 116(536), 2009–2022.
- Z. Lin and F. Han (2023), On boosting the power of Chatterjee's rank correlation, *Biometrika* 110(2), 283–299. arXiv:2108.06828.
- H. Shi, M. Drton and F. Han (2022), On the power of Chatterjee's rank correlation, *Biometrika* 109(2), 317–333.
