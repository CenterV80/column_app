# MiniMax H3で原画のタッチはどこまで残る？ 同じカットを12通りのR2Vで比較

*公開: 2026-12-31*

横顔の人物がこちらを振り向き、カメラに向かって手を伸ばす。開いた指の間から目が見える。約5秒のこの動きに、原画の淡い髪の色と、細い茶色の輪郭線を残したかった。

最も判断に迷ったのは、画風参照の強度を0.50から0.70に上げたときだ。冒頭の髪は少し明るくなった。ところが3秒を過ぎると、手首が不自然に折れ、カメラは顔に寄ってくれない。**最初の1枚だけで選ぶと、欲しかった動きを失ってしまう。**

そこで、同じ原画と同じ乱数の種（Seed）で生成した12本を見比べた。追加学習は行っていない。

**比較動画は各約5.17秒、音声なし。** 同じフレーム番号の映像を並べ、24fpsで再生する。各動画は再生ボタンを押すとループする。

[通常生成とRoPE](#video-rope) ｜ [手法別](#video-methods) ｜ [参照枚数](#video-references) ｜ [強度別](#video-strength) ｜ [層とステップ](#video-window)

## 原画を圧縮するだけでタッチは消えるのか

まず、画風の見本にした1枚を、動画生成に使うH3のVAEで圧縮し、そのまま画像に戻した。VAEは画像を計算しやすい数値の配列（latent）に変換し、画像に戻す部分だ。今回は原画と動画が同じ576×1024なので、この1枚は縮小せずに比較できる。

髪と顔、後ろの回廊を含む範囲を切り出した。平均輝度は明るさ、標準偏差はその範囲内での明暗のばらつきの目安になる。

[![原画とVAE復元では髪の内側が淡く、通常生成とUntwisting RoPEでは影が濃い](images/minimax-h3-r2v-style/vae.png)](images/minimax-h3-r2v-style/vae.png)

**図1　圧縮と生成の差**　左から原画、VAE復元、通常生成（OFF）、Untwisting RoPE（ON）。耳の後ろの毛束と上まぶたの線を見比べてほしい。画像を選ぶと拡大できる。

| 同じ位置の切り出し | 平均輝度 | 標準偏差 |
|---|---:|---:|
| 原画 | 166.1 | 35.2 |
| VAEで圧縮・復元 | 163.8 | 35.2 |
| 通常のR2Vの冒頭 | 134.8 | 42.1 |

復元画では髪の細い線も、光の中に溶ける回廊の陰影もよく残った。通常生成では髪の裏側の影や目の線が濃くなった。少なくともこの原画の変化を、静止画のVAE圧縮だけでは説明しにくい。新しい角度でも同じタッチを描けるかは、もう一つの問題だ。

<figure class="comparison" id="video-rope">
  <figcaption><strong>動画1　通常生成とUntwisting RoPE</strong><br>左が通常生成、右がUntwisting RoPE。手が目の前を通る瞬間に、髪の影とまぶたの線を見比べてほしい。</figcaption>
  <video controls playsinline muted loop preload="metadata" width="868" height="828" aria-label="通常生成とUntwisting RoPE（無音）" src="videos/minimax-h3-r2v-style/rope.mp4#t=0.001"></video>
  <a href="videos/minimax-h3-r2v-style/rope.mp4">動画1を単独で開く（MP4・2.4 MB）</a>
</figure>

## 画風を参照する仕組みを変える

R2Vは参照画像を手本に動画を作る方法だ。今回は①全身と衣装、②顔の向きと表情、③背景と光と画風の3枚を渡した。指定時刻に絵を固定する決め絵は使っていない。

試した処理は三つ。どれも原画から画風だけを完全に分離できるわけではない。

- **Untwisting RoPE** は、画面上の位置が一致することをどれだけ重視するかを調整する。髪が動いたとき、原画の別の位置にある髪も参考にしやすくする狙いだ。
- **Style Attention** は、位置情報を加える前の特徴を使って参照先を探し、その結果を通常のAttentionの出力に混ぜる。強度0.70は、対象の層とステップで、この混合の比率を70%にする指定だ。画風が70%再現されるという意味ではない。
- **AdaIN** は、生成側の特徴量の平均と標準偏差を、参照側に近づける。今回のStyle AnchorではAttentionの出力に作用する。完成画像の明るさを直接合わせる処理とは効き方が違う。

## 3枚をまとめて参照するとどうなるか

まず通常生成を基準に、Untwisting RoPEと、Style Anchorの二つの機能を試した。以下の輝度はすべて冒頭の同じ範囲で測った値だ。

| 条件 | 平均輝度 | 生成時間 |
|---|---:|---:|
| 通常生成 | 134.8 | 560秒 |
| Untwisting RoPE | 133.7 | 600秒 |
| AdaIN 0.10のみ | 135.4 | 573秒 |
| Style Attention 0.26のみ | 133.1 | 581秒 |
| 0.26 ＋ AdaIN 0.10 | 133.7 | 591秒 |
| 0.50 ＋ AdaIN 0.10 | 138.1 | 591秒 |

[![原画・通常版と、3枚を参照したAdaIN、Style Attention、併用2条件の冒頭](images/minimax-h3-r2v-style/all.png)](images/minimax-h3-r2v-style/all.png)

**図2　3枚すべてを画風参照にした結果**　上段は左から原画、通常生成、AdaINのみ。下段は左からStyle Attentionのみ、強度0.26と0.50でそれぞれAdaINを併用した結果。

原画の淡い線に近づいたと判断できるほどの差は見えなかった。一方、約3.9秒で通常版は手が目に重なり、Style Attention 0.26だけを使った版はまだ両目が見えた。手を伸ばすタイミングまで変わっている。

<figure class="comparison" id="video-methods">
  <figcaption><strong>動画2　AdaINとStyle Attention</strong><br>左からAdaINのみ（A）、Style Attentionのみ（B）、両方を併用（C）。約3.9秒で止めると、手のひらと目の重なり方が分かる。</figcaption>
  <video controls playsinline muted loop preload="metadata" width="1304" height="828" aria-label="AdaINとStyle Attention（無音）" src="videos/minimax-h3-r2v-style/methods.mp4#t=0.001"></video>
  <a href="videos/minimax-h3-r2v-style/methods.mp4">動画2を単独で開く（MP4・3.5 MB）</a>
</figure>

## 画風の見本を3枚目に絞る

全身と顔の設定画には白い背景があり、回廊の光の中で描かれた3枚目とは塗りも違う。そこでStyle Anchorに参照先を選ぶ機能を追加した。**通常のR2Vには引き続き3枚とも渡し、追加のStyle AttentionとAdaINだけが3枚目を見る**ようにした。以下はAdaINを0.10に固定した結果だ。

[![原画と通常生成の下に、3枚すべてを参照した版と3枚目だけを参照した版を並べた比較](images/minimax-h3-r2v-style/single.png)](images/minimax-h3-r2v-style/single.png)

**図3　画風参照を切り替える**　上段は原画と通常生成。中段は強度0.26、下段は0.50。同じ段の左が3枚すべて（All）、右が画風の見本だけ（#3）。

<figure class="comparison" id="video-references">
  <figcaption><strong>動画3　画風参照を3枚から1枚へ</strong><br>左列は3枚すべて、右列は3枚目のみ。上段は強度0.26、下段は0.50。左右で指が開くタイミングを比べられる。</figcaption>
  <video controls playsinline muted loop preload="metadata" width="652" height="1248" aria-label="画風参照を3枚から1枚へ（無音）" src="videos/minimax-h3-r2v-style/references.mp4#t=0.001"></video>
  <a href="videos/minimax-h3-r2v-style/references.mp4">動画3を単独で開く（MP4・3.0 MB）</a>
</figure>

| 強度 | 平均輝度 | 生成時間 | 映像で目についた変化 |
|---|---:|---:|---|
| 0.26 | 132.1 | 583秒 | 3秒付近で指が早く開く |
| 0.50 | 141.0 | 581秒 | 終盤まで天窓の格子が残り、顔に寄る |
| 0.70 | 144.9 | 583秒 | 冒頭は明るくなるが、後半で手首が折れたように見える |
| 1.00 | 比較外 | 583秒 | 腕が顔に重なり、人物の大半が画面外へ出る |

1.00では、対象の層で通常のAttention出力を参照側の出力にすべて置き換える。実際の映像では同じ位置に顔がなく、輝度を比べる意味も失われた。背景の色が好みに近くても、人物の動きを必要とするこのカットには使いにくい。

<figure class="comparison" id="video-strength">
  <figcaption><strong>動画4　強度を上げたときの動き</strong><br>左から強度0.50、0.70、1.00。右端では冒頭から腕が顔に重なり、途中で人物がほとんど見えなくなる。</figcaption>
  <video controls playsinline muted loop preload="metadata" width="1304" height="828" aria-label="強度を上げたときの動き（無音）" src="videos/minimax-h3-r2v-style/strength.mp4#t=0.001"></video>
  <a href="videos/minimax-h3-r2v-style/strength.mp4">動画4を単独で開く（MP4・3.3 MB）</a>
</figure>

## 強度0.70のまま、効かせる場所と時期を変えた

次に、強度を下げずに動きを取り戻せるかを試した。**層**はモデル内で順に処理する場所、**ステップ**はノイズから映像を作っていく反復の何回目かを表す。層だけを絞った版と、最初の6ステップを外した版を作り、先ほどの0.70と比べた。

| 条件 | 層 | ステップ | 平均輝度 | 標準偏差 | 生成時間 |
|---|---|---|---:|---:|---:|
| 先ほどの0.70 | 12〜32 | 1〜13 | 144.9 | 39.4 | 583秒 |
| 層を限定 | 22〜32 | 1〜13 | 143.9 | 41.9 | 572秒 |
| 開始を遅らせる | 12〜32 | 7〜13 | 137.1 | 42.1 | 571秒 |

[![原画と強度0.70の3条件で、横顔の輪郭、髪の影、回廊の明るさを比較](images/minimax-h3-r2v-style/window.png)](images/minimax-h3-r2v-style/window.png)

**図4　強度0.70での冒頭**　左から原画、基準版（F）、22〜32層に絞った版（G）、7〜13ステップに絞った版（H）。

**層を絞った版**では、3秒ごろに手首を伸ばして腕を上げ、約3.9秒には両目がこちらを向いた。5秒ではカメラも顔に寄った。ただ、指先は左側へ抜けてしまい、指の隙間から目が見える構図には届かなかった。

**開始を遅らせた版**も顔に寄ったが、最後まで横を向いたままだった。4秒前後には髪の束が手の前を横切る。目元の輪郭も濃く、冒頭の明るさは通常生成に近づいた。

[![基準版では手首が曲がり、層を絞ると人物が正面を向き、開始を遅らせると横顔が続く](images/minimax-h3-r2v-style/motion.png)](images/minimax-h3-r2v-style/motion.png)

**図5　振り向きと手の位置**　上から基準版（F）、層を絞った版（G）、開始を遅らせた版（H）。左から3秒、約3.9秒、5秒。同じ強度でも最後に視線が向く先が変わった。

<figure class="comparison" id="video-window">
  <figcaption><strong>動画5　層とステップを絞った結果</strong><br>左から基準版（F）、層を限定（G）、開始を遅らせた版（H）。最後の1秒で、視線の向きとカメラの寄りに注目してほしい。</figcaption>
  <video controls playsinline muted loop preload="metadata" width="1304" height="828" aria-label="層とステップを絞った結果（無音）" src="videos/minimax-h3-r2v-style/window.mp4#t=0.001"></video>
  <a href="videos/minimax-h3-r2v-style/window.mp4">動画5を単独で開く（MP4・3.7 MB）</a>
</figure>

ここで面白いのは、追加処理を入れた回数だ。層を絞ると11層×13回で143回、開始を遅らせると21層×7回で147回。回数はほぼ同じで、人物の向きは大きく変わった。実行ログでも、各条件で指定した範囲と3枚目の参照先を確認した。

## このカットでどれを選ぶか

3枚目だけを画風参照にした強度0.70の中なら、**22〜32層、1〜13ステップ**を選ぶ。基準版と冒頭の平均輝度が1しか違わず、振り向きとカメラの寄りが戻ったからだ。一方、標準偏差は原画から遠ざかり、髪の影や目元の線もまだ濃い。

12本を通じて、原画の淡いタッチと、指越しにこちらを見る動きを両方安定して再現できる設定は見つからなかった。今回確認できたのは、一つのカットと一つのSeedで、画風参照の調整が手の軌道や構図にも及んだことだ。ローカル生成全般の限界や、学習データにこの画風が含まれているかまでは判断できない。

同じ検証をするなら、最初に「冒頭の髪の影」「3秒で手首が伸びるか」「5秒で指と目がどこにあるか」を決めておきたい。この3点を同じ時刻で並べておくと、冒頭が少し似ていても後半の失敗を見落とさずに済む。

## 比較条件と読み方

- ComfyUI 0.46.0、MiniMax H3 Ref2VA（pruned W6A8）、動画VAEはINT8 ConvRot。参照画像のサイズ設定は `match`。
- 576×1024、24fps、124コマ（約5.17秒）。全条件で同じプロンプト、参照画像の順序、Seedを使用。サンプラーは `res_multistep`、スケジューラーは `simple`、20ステップ。Turbo LoRAとSol-Attnはオフ。
- Untwisting RoPEは画像のみ、空間軸のみ。高周波側0.95→1.00、低周波側1.00→1.05、β=2、適用範囲0〜90%。Style Anchorとは別に試した。
- Style Anchorのブロック番号は0始まりで両端を含む。ステップ数は1始まり。通常の適用範囲はノイズ量を表すσが1.00〜0.88。開始を0.97に遅らせた条件では、今回の設定で7〜13ステップ目に相当した。動画の7〜13コマ目という意味ではない。
- 静止画と動画冒頭の左上を原点に、横0〜319、縦180〜574の範囲を8ビットのグレースケールに変換。値域は0〜255。範囲には髪や顔のほか背景も含むため、構図や光の位置でも数値は動く。線の細さや画風の一致度を採点した値ではない。
- 各条件は1回。生成時間は投入から保存までを秒単位で丸めた参考値で、読み込み時間も含む。全124コマの縮小一覧と同時刻の抜き出しを目視した。

## 参考資料

- [Untwisting RoPEの論文](https://arxiv.org/abs/2602.05013) と [MiniMax H3対応のComfyUI実装](https://github.com/xmarre/ComfyUI-Untwisting-RoPE)
- [AdaINの原論文](https://arxiv.org/abs/1703.06868)
- [H3 Late-Block Style Anchorの元コード](https://github.com/Kentskooking/ComfyUI-MiniMaxH3-Experiment/blob/ea1caaaf40046cf40dd656de92daff62dc108d62/sampling/style_anchor.py)（参照番号を選ぶ機能は今回の検証用に追加）
- [関連記事　MiniMax H3で絵コンテに追従させたい](minimax-h3-storyboard-follow.html)
