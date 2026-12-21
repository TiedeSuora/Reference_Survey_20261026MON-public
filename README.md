# Reference_Survey_20261221MON-public
Reference_Survey_20261221MON-public


FHE Vector Search Feasibility Study

進捗報告資料案（2026-12-18）

対象期間：2026-12-03 ～ 2026-12-11

目的：Query と DB の両方を暗号化した状態でのベクトル検索方式について、CKKS を中心に実現可能性を検討する。

⸻

Slide 1. 関連技術の調査・比較

CKKS による暗号化 Top-k 検索に向けた技術調査

準同型暗号における比較・Ranking・Top-k 抽出の効率化を目的として、関連文献を調査した。

文献	主な技術・特徴	本検討での位置づけ
NOMOS (2026)	CKKS による k-NN、Gap Amplifier、Sorting を回避した Top-k 抽出	検索方式の主要な参考文献
Mazzone (2025)	比較行列による全ペア並列比較、Ranking	基本アルゴリズム・実装の参考
Rovida (2026)	非線形関数の近似方法の改良、乗算深度の削減	近似演算の効率化・精度改善
Azogagh (2025)	TFHE による Blind Counting Sort	他の暗号方式として参考
Zhao (2025)	AHE による内積ベースの類似度検索	片側暗号化の場合の参考

調査結果

•	CKKS の SIMD 演算を活用する並列比較方式に着目した。
•	NOMOS、Mazzone、Rovida の3件を重点的な検討対象とする。
•	TFHE、AHE を利用した方式は比較検討候補とし、現段階では CKKS に注力する。
•	Engorgio の詳細調査は後続課題とする。

⸻

Slide 2. 調査結果に基づく技術検討方針

Sorting を必要としない Top-k 抽出方式

比較・交換型 Sorting Network に対し、全ペアの比較を並列化し、Ranking を経由して Top-k を抽出する方式を検討する。

Mazzone (2025)
    |
    | 全ペア並列比較・Ranking
    |
    +----------------------------+
    |                            |
    v                            v
NOMOS (2026)                Rovida (2026)
    |                            |
    | k-NN への応用             | 非線形関数の近似改良
    | Gap Amplifier             | Scaled Sigmoid
    | Top-k 抽出                | sinc 関数の活用
    |                            |
    +-------------+--------------+
                  |
                  v
       CKKS / OpenFHE による技術検討
       近似 Ranking・Top-k 抽出
       Recall・演算コストの評価

各文献から着目する技術

•	Mazzone：比較行列の生成と並列 Ranking
•	NOMOS：検索処理全体の構成、Sorting を必要としない Top-k 抽出
•	Rovida：比較関数・Indicator 関数等の効率的な近似

初期段階では小規模データを用いて基本処理を検証し、クラスタリングなどの大規模化手法は後続課題とする。

⸻

Slide 3. Sorting を行わない Ranking の原理

自分より小さい要素の個数を数える

ある要素の順位を知るためには、データ全体を並べ替える必要はない。自分より小さい要素の個数が分かれば、順位を算出できる。

例：距離ベクトル d（小さい距離ほど上位、同値なし）

$$
d=(0.6,\ 0.2,\ 0.8,\ 0.4)
$$

要素	距離	自分より小さい要素	個数	Rank
d1	0.6	0.2, 0.4	2	3
d2	0.2	なし	0	1
d3	0.8	0.6, 0.2, 0.4	3	4
d4	0.4	0.2	1	2

同値がない場合、i 番目の要素の順位は次式で与えられる。

$$
r_i=1+\sum_{j=1}^{n}\mathbf{1}_{{d_j<d_i}}
$$

ここで、Indicator は条件が真なら 1、偽なら 0 を返す。

$$
r=(3,\ 1,\ 4,\ 2)
$$

元のデータ配置は一度も変更されていない。得られるのは元の要素順に対応した Rank Vector である。

元のデータ:  0.6  0.2  0.8  0.4
小さい個数:    2    0    3    1
Rank:          3    1    4    2

⸻

Slide 4. 行列演算による並列 Ranking

Step 1. ReplR / ReplC

距離ベクトル d を行として複製した A と、列として複製した B を生成する。

$$
A=\begin{pmatrix}
0.6&0.2&0.8&0.4\
0.6&0.2&0.8&0.4\
0.6&0.2&0.8&0.4\
0.6&0.2&0.8&0.4
\end{pmatrix}
$$

$$
B=\begin{pmatrix}
0.6&0.6&0.6&0.6\
0.2&0.2&0.2&0.2\
0.8&0.8&0.8&0.8\
0.4&0.4&0.4&0.4
\end{pmatrix}
$$

Step 2. Difference Matrix

$$
X=A-B
$$

$$
X=\begin{pmatrix}
0&-0.4&0.2&-0.2\
0.4&0&0.6&0.2\
-0.2&-0.6&0&-0.4\
0.2&-0.2&0.4&0
\end{pmatrix}
$$

$$
X_{ij}=d_j-d_i
$$

すべての要素間の差分を行列として生成する。

Step 3. Comparison Matrix

理想的な比較関数を考える。

$$
P(x)=\begin{cases}
1 & (x>0)\
1/2 & (x=0)\
0 & (x<0)
\end{cases}
$$

$$
C_{ij}=P(X_{ij})
$$

$$
C=\begin{pmatrix}
0.5&0&1&0\
1&0.5&1&1\
0&0&0.5&0\
1&0&1&0.5
\end{pmatrix}
$$

Step 4. Rank Vector

比較行列 C の各列の和を求める。e をすべての成分が 1 の行ベクトルとする。

$$
eC=(2.5,\ 0.5,\ 3.5,\ 1.5)
$$

対角成分が 0.5 であるため、さらに 0.5 を加える。

$$
r=eC+\frac12e
$$

$$
r=(3,\ 1,\ 4,\ 2)
$$

重複値がある場合、この式は同順位の平均順位（Fractional Ranking）を与える。厳密に k 個を選択するためには、必要に応じて同順位の処理を別途検討する。

⸻

Slide 5. 並列 Ranking の特徴と OpenFHE による基礎検証

方式の特徴

•	データ全体を並べ替える必要がない。
•	自分より小さい要素の個数から順位を算出する。
•	各ペアの比較が独立しているため、SIMD 演算による並列比較が可能になる。
•	比較総数の増加と引き換えに、比較深度を削減する。

比較項目	比較・交換型（Bitonic Sort）	並列 Ranking
基本操作	比較・交換	比較・加算
比較演算の依存関係	複数段の逐次依存	全ペアの比較が独立
比較回数	O(n log^2 n)	O(n^2)
比較深度	O(log^2 n)	O(1)
データの並べ替え	あり	なし
SIMD 並列化	各段で可能	全ペア比較を並列化可能

比較深度は逐次的な比較段数を指し、CKKS の総乗算深度や総実行時間とは異なる。比較関数の評価深度、Rotation、鍵切替、Packing などのコストも考慮する必要がある。

OpenFHE による基礎検証

距離ベクトル d
      |
      +---- ReplR ---- A
      |
      +---- ReplC ---- B
                       |
                 X = A - B
                       |
                 C = P(X)
                       |
             r = eC + 0.5e

実施内容（2026-12-07 前後）：

•	ReplR / ReplC の動作確認
•	4 x 4 の差分行列の生成
•	多項式による比較関数の SIMD 一斉評価
•	比較結果から順位を算出する基本原理の確認

比較関数の例（正規化された入力 x を [-1, 1] とする）：

$$
P(x)=\frac12+\frac34x-\frac14x^3
$$

理想的な比較関数の代わりに多項式近似を利用する。CKKS では複数の差分値に同じ多項式を一斉に適用できる。

メリット・デメリット

•	メリット：比較演算の逐次依存を削減し、SIMD 並列性を活用できる。
•	デメリット：O(n^2) の比較要素、暗号文数、メモリ消費量、近似誤差の累積。
•	大規模データでは比較行列のブロック分割・Packing 方式の設計が必要となる。

比較回数の最小化だけでなく、比較深度の削減を重視する。

⸻

Slide 6. Ranking から Top-k 抽出へ

Indicator 関数による検索対象の選択

Rank Vector に対して Indicator 関数を適用することで、データ全体を並べ替えることなく Top-k 集合を抽出できる。

理想的な整数順位に対する Indicator：

$$
I_k(r)=\begin{cases}
1 & (r\le k)\
0 & (r>k)
\end{cases}
$$

例：n = 4、k = 2（理想比較・同順位なし）

要素	d1	d2	d3	d4
距離	0.6	0.2	0.8	0.4
Rank	3	1	4	2
Indicator	0	1	0	1

選択対象は d2、d4。これは Top-2 の集合を示すマスクであり、選択結果自体の Sorting や暗号化された結果の圧縮は別の処理である。

基礎検討（2026-12-09）

•	Ranking から Top-k 判定を行うための簡易 Indicator 関数を検討した。
•	CKKS では、理想的な Indicator を多項式で近似する必要がある。
•	近似比較で得られる Rank は一般に実数値となるため、判定境界付近で誤選択が起こり得る。
•	Top-k 境界付近の近似誤差をどう扱うかが次の検討課題となる。

⸻

Slide 7. 近似 Ranking における Recall 改善

Top-(k+alpha) による候補集合の拡張

近似比較による順位誤差を考慮し、k 個よりも多くの候補を抽出する方式を検討する。

真の順位（距離の小さい順）
  1  2  3  4  5 | 6  7  8  9  10
  <--- Top-5 --->

近似 Rank に基づく順序（説明用）
  1  2  3  4  6 | 5  7  8  9  10
  <--- 5候補 --->
  <------ 7候補 ------>

5候補: 真の Top-5 のうち4件を含む
7候補: 真の Top-5 の全5件を含む

上図の数値は候補拡張の効果を示す模式例であり、実測値ではない。また、順序は説明上のもので、実装で Sorting することを意味しない。

真の Top-k 集合を T_k、抽出した候補集合を S とする。

$$
\mathrm{Recall@}k=\frac{|T_k\cap S|}{k}
$$

候補抽出方法	候補数	真の Top-5 の含有数	候補集合の Recall@5
Top-5	5	4	80%
Top-(5+2)	7	5	100%

候補数を増やすと Recall は改善し得るが、Precision や後段処理のコストとのトレードオフがある。最終的に k 個へ絞るための方式は別途検討する。

基礎検討（2026-12-11）

•	平文数値実験による、近似 Ranking と候補拡張の影響の検討
•	比較関数の近似誤差と Rank の変動
•	Top-k 境界付近の距離分布・局所密度
•	Recall を維持するための追加候補数 alpha とマージンの設定

今後の検討項目

•	OpenFHE 上での Rank / Indicator / Top-k 処理の統合検証
•	近似精度・Recall・実行時間・暗号文数の評価
•	比較行列のブロック分割と Packing の最適化
•	候補拡張・マージン設定による Recall とコストのバランス評価

⸻

参考文献

1.	Li et al., NOMOS: Secure Non-Interactive kNN under CKKS, 2026. https://eprint.iacr.org/2026/2262
2.	Federico Mazzone et al., Efficient Ranking, Order Statistics, and Sorting under CKKS, USENIX Security 2025. https://www.usenix.org/conference/usenixsecurity25/presentation/mazzone
3.	Lorenzo Rovida et al., Lightweight Sorting in Approximate Homomorphic Encryption, 2026 (初稿 2025). https://eprint.iacr.org/2025/1150
4.	Sofiane Azogagh et al., A non comparison oblivious sort and its application to k-NN, PoPETs 2025. https://petsymposium.org/popets/2025/popets-2025-0093.php
5.	Dongfang Zhao, A Note on Efficient Privacy-Preserving Similarity Search for Encrypted Vectors, 2025. https://arxiv.org/abs/2502.14291

⸻

資料作成時の確認メモ（報告スライドへの転記不要）

•	文献の公開情報およびこれまでの会話の概要に基づく整理。共有会話の全文・実験コード・ログは今回再確認していない。
•	OpenFHE で確認した範囲と平文実験・理論検討の範囲を区別した。暗号化環境での Top-k 一連処理の完成は主張していない。
•	Slide 3～4 の数値例は同一の距離ベクトルを使用した説明用の厳密計算。Slide 7 の Recall は候補拡張を示す模式例であって、実測結果ではない。
•	Top-(k+alpha) は追加候補を許容した選択を表す。約 k+alpha 個を目指す閾値緩和と厳密に k+alpha 個の選択は区別する。
•	12月11日の詳細な理論・実験結果については既存の個別 Markdown / HTML 資料を参照する。

