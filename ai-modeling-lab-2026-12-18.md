# FLiTo：1枚の画像から1ステップで3Dを作るAppleの新モデルと、AIメッシュ向け四角ポリリトポ「anvil」（AIモデリング検証ログ 2026-12-18）

*公開: 2026-12-18*

## 要点

- **FLiTo（Apple）** は、画像1枚から3Dを1ステップで生成するモデル。READMEの公称値は、B200で0.2秒、M5 Max搭載のMacBookで3.2秒。2026年3月に発表されたLiToの生成部分を蒸留して速くしたもので、出力は3Dガウシアンと、メッシュ（GLB）。コード・学習レシピ・重みが12月15〜17日にかけてGitHubで公開された。ただし論文のarXivリンクはまだ「TODO」のまま。
- 重みのライセンスは**非商用の研究目的に限定**。実務の量産には使えないので、社内検証や研究用途で試すものと考える。
- **anvil（CodePawl）** は、AIが出した穴あき・重なりのある三角形メッシュを、四角形だけの閉じたメッシュに作り直すリトポロジーエンジン。PyTorchなしのRust版はCPUで動くので、今回クラウドで実際に回した。約2万三角形のテスト形状が約36秒で2,663枚の四角ポリになり、本体は閉じたメッシュになった。ただし孤立した小さな面が1枚残り、角や細い突起は丸まった。

## 今日のピックアップ

### 1. FLiTo（Apple）— 画像→3Dを1ステップで

- **概要**：画像1枚から3Dを作る生成モデル。LiTo（Surface Light Field Tokenization、ICLR 2026）のトークナイザーが使う「潜在トークン」を生成し、それを3Dガウシアン（見る角度で色が変わる表現）とメッシュにデコードする。
- **何が新しいか**：多ステップの教師モデル（flow matching、25ステップ）を、1ステップまたは4ステップの生成器に蒸留した。READMEの表では、画像から3Dガウシアンまでの時間が次のとおり（背景除去と保存は含まない）。

| モデル | B200 | H100 | M5 Max |
| --- | --- | --- | --- |
| LiTo 教師（25ステップ） | 5.1 s | 6.5 s | 188 s |
| FLiTo 1ステップ | 0.2 s | 0.2 s | 3.2 s |
| FLiTo 4ステップ（DMD init） | 0.3 s | 0.4 s | 8.5 s |

- **出力**：デモ（ブラウザで使うFastAPIサーバー）では、3Dガウシアンを `.spz` / `.ply` で保存できる。「SDF mesh」ボタンでLiToのメッシュデコーダーを通したメッシュを `.glb` で書き出せる。
- **PBRメッシュ（プレビュー版）**：`--enable_pbr_mesh` を付けると、TRELLIS.2-4Bのデコーダーを使って頂点カラー型のPBR（ベースカラー・メタリック・ラフネス・アルファ）付きメッシュも出せる。READMEには「複雑な形状の部分では、つながっていない三角形の集まり（triangle soup）になりやすい」と書かれている。
- **注意点**：学習データはObjaverse／ObjaverseXLで、人や動物は少ない。そのためREADMEは「人や動物の結果は一般的な物体より劣る」と明記している。デモの背景除去に使うBRIA RMBG-2.0も非商用ライセンス。
- **リンク**：[GitHub: apple-aiml-research/ml-flito](https://github.com/apple-aiml-research/ml-flito)、[Hugging Face: apple/FLiTo](https://huggingface.co/apple/FLiTo)

### 2. anvil（CodePawl）— AIの三角形メッシュを四角ポリに

- **概要**：画像→3Dなどで出てくる「汚い三角形メッシュ」（穴・重なり・非多様体を含むもの）を読み込み、四角形だけでできた閉じたメッシュに作り直すリトポロジーエンジン。12月16日にGitHubで公開された。中身はRustのコアと、任意で使うPyTorch（CUDA／Apple SiliconのMPS）。
- **何が新しいか**：AI生成メッシュの後処理に的を絞り、「閉じた2-多様体」「100%四角形」「裏返った面なし」を目標にしている。READMEでは、Tripoで作ったアセット5個（うち2個は約29万三角形）を3,400四角形目標で処理し、Blenderの「ボクセルリメッシュ→QuadriFlow」と比べている。ただし、これらのベンチマークはすべて開発者自身の計測。
- **入出力**：`.glb` `.gltf` `.obj` `.ply` `.stl` `.off` を読み、`.glb`と四角形のままの`.obj`を書き出す。品質指標のJSONと、前後比較のPNGも出せる。
- **ライセンス**：AGPL-3.0と商用ライセンスのデュアル。UV展開とPBRベイク付きの「Anvil Pro」は商用版の機能。Blenderアドオンは外部の`anvil-pro`バイナリを呼ぶ薄いブリッジ（GPL-3.0）。
- **リンク**：[GitHub: codepawl/anvil](https://github.com/codepawl/anvil)

## 試した結果

### anvil：CPUだけで実際にリトポロジーを回した

**環境**：Linux x86_64、2コアのクラウド環境。GPUなし。Rust版コアをビルドし、PyTorchを使わない `--no-torch` モードで実行した。

1. `cargo build --release` でRustコアをビルド（約28秒）。`cargo test` は20件すべて成功。
2. テスト用の「汚い」メッシュを自作した。球・箱・円柱をブーリアンせずに重ねて1つにまとめ、頂点に小さなノイズを加え、面を2%ランダムに削ったもの。約2万三角形で、穴（開いた境界辺1,147本）がある。
3. 目標を3,400四角形にして実行した。

```bash
uv run --no-project --with numpy --with scipy --with trimesh --with scikit-image --with matplotlib \
  python src/retopo_cli.py soup.glb -o out.glb --quads 3400 --no-torch \
  --also-quad-obj --report-json report.json --preview-png preview.png
```

**anvil自身のレポート**

- 処理時間は35.9秒。そのうち約32秒が、表面を閉じる前処理（Stage 1）だった。
- 出力は2,663四角形（100%四角）。目標の3,400には届かなかった。
- 「閉じた2-多様体」「裏返った四角形0%」「内部頂点の97.3%が価数4」と報告された。

**別の方法で確認した結果**

- 出力`.obj`の面はすべて4頂点で、潰れた四角形（同じ頂点を重複して使う面）はなかった。
- trimeshで読み直すと、本体（2,662四角形）は閉じた1つのメッシュで、穴のない球と同じ位相（種数0）だった。
- ただし、**球の内側に孤立した四角形が1枚残っていた**（面積0.0023、裏表が重なった潰れた状態）。メッシュ全体の判定は「閉じていない」になる。anvilのレポートは「閉じている」としていたので、取り込み後に孤立パーツを消す処理を挟んだほうが安全。
- 前後比較の画像を見ると、球の部分は素直な格子になっている。一方で、箱の角や円柱の先は丸まり、球とのつなぎ目には流れの乱れた部分がある。レポートの「HD95（形状のずれの95パーセンタイル）」も0.16と、READMEのベンチマーク値（0.02前後）よりかなり大きかった（入力の作り方が違うので単純比較はできない）。今回の入力はわざと重なった部品を混ぜているので、条件は厳しめ。

![anvilの前後比較：左が入力の三角形メッシュ（赤は穴の縁）、右が四角ポリの出力（青・赤の点は価数4以外の頂点）](images/ai-modeling-lab/2026-12-18-anvil-preview.png)

### FLiTo：コードとREADMEを確認したが、実行はできなかった

- リポジトリはcloneできた。ただし、この環境ではHugging Faceへの接続がネットワークポリシーで遮断されているため、重みをダウンロードできない。
- さらにGPUもない。デモはCUDA（Linux）かMLX（Apple Silicon）向けなので、生成は試していない。速度や品質はすべてREADMEの公称値。
- 確認できたのは、デモの構成（FastAPIサーバー＋ブラウザUI）、出力形式、モデルごとの速度表、ライセンス条項まで。ComfyUI用のカスタムノードは、確認した範囲では見つからなかった。

## 実務での使いどころ

- **FLiTo**：Macで数秒、GPU機なら1秒未満で画像から3Dを出せる。そのため、背景オブジェクトのボリューム感の検討や、ラフなブロックアウト用の「たたき台」を大量に作る用途が考えやすい。ただし重みは非商用・研究目的に限られるので、納品物や商用アセットの元データには使えない。社内R&Dでの比較検証向き。
- **anvil → Houdini / UE**：TRELLIS系やHunyuan3D系で作った高密度メッシュを、まず四角ポリの軽いメッシュにする「前段」として使える。HoudiniならPython SOPやTOPsの「Generic Generator」から外部コマンドとして呼び出し、HDA化すれば一括処理しやすい。ライセンスがAGPLなので、社内ツールに組み込んで配布する場合は条件をよく確認したい。
- **UV展開**：オープンソース版にはUV展開は含まれない（UV展開は商用のAnvil Pro側の機能）。今回の出力も四角ポリになっただけなので、UVはHoudiniの UV Flatten／UV Layout や、Blender・RizomUVで別途行う。
- **注意点**：今回のテストでは、硬い角や細い部品は丸まりやすかった。メカやプロップのような硬い形状は、`--crease-angle` の調整や、部品ごとに分けて処理する方法を試したい。

## ローカルで試す手順

### anvil（GPU不要。NVIDIA GPUがあればCUDAで高速化）

```bash
git clone https://github.com/codepawl/anvil
cd anvil
cargo build --release --manifest-path rust_accel/Cargo.toml   # Rustが必要

# CPUのみ（PyTorchなし）
uv run --no-project --with numpy --with scipy --with trimesh --with scikit-image --with matplotlib \
  python src/retopo_cli.py input.glb -o out.glb --quads 3400 --no-torch --also-quad-obj --preview-png preview.png

# NVIDIA GPU（CUDA 12.8版PyTorch）
uv run --no-project --extra-index-url https://download.pytorch.org/whl/cu128 \
  --with "torch==2.9.1+cu128" --with numpy --with scipy --with trimesh --with scikit-image --with matplotlib \
  python src/retopo_cli.py input.glb -o out.glb --quads 3400 --device cuda --also-quad-obj
```

- READMEのベンチマークはRTX 3060での計測。VRAM要件そのものは明記されていないが、それより大きい16GBクラスのGPUなら同程度のサイズのメッシュは扱えそう（未検証）。
- Windowsでは、Rustのビルドにmsvcツールチェーンを使う。

### FLiTo（Linux＋NVIDIA GPU、またはApple Silicon Mac）

```bash
git clone --recurse-submodules --single-branch https://github.com/apple-aiml-research/ml-flito.git
cd ml-flito
PIXI_ENV=infer bash env/setup.sh                                  # Linux・デモのみの環境
pixi run -e infer python demos/flito/fastapi_flito_demo.py --port 8000
# → ブラウザで http://localhost:8000 を開き、画像をアップロード
```

- **対応環境**：公式に想定されているのはA100／H100／B200で、テストもB200のみ。家庭用のRTXで動かすには、GPUのcompute capabilityを `pyproject.toml` の `TORCH_CUDA_ARCH_LIST` に足す必要がある（例：RTX 50シリーズは12.0）。READMEでは「8.0向けのコードは後続の8.x GPUでも動く」とされているが、16GBクラスのRTXでの動作やVRAM使用量は**どこにも書かれておらず、未確認**。
- **Windows**：ネイティブ対応の記載はない。試すならWSL2上のLinux環境で、という形になる（未検証）。
- **ダウンロード量**：初回起動時に合計で約8GB（生成器3.6〜4.1GB、トークナイザー1.1GB、DINOv2、背景除去モデルなど）。`--enable_pbr_mesh` を付けると、さらにTRELLIS.2-4Bのデコーダーなどが加わる。
- **Mac**：`bash env/setup_mac.sh` のあと、同じデモを起動する。M5 Maxで1ステップ版は約3.2秒（公称値）。
- **ComfyUI**：現時点では専用ノードは見当たらない。書き出した `.glb` をComfyUIの3D系ノードやHoudiniに読み込んで使う形になる。

## 参考リンク

- [FLiTo — GitHub（apple-aiml-research/ml-flito）](https://github.com/apple-aiml-research/ml-flito)
- [FLiTo — Hugging Face（apple/FLiTo）](https://huggingface.co/apple/FLiTo)
- [LiTo — GitHub（apple/ml-lito）](https://github.com/apple/ml-lito)
- [Apple's new AI model recreates 3D objects with realistic lighting effects from a single image（9to5Mac、LiToの発表記事、2026-03-16）](https://9to5mac.com/2026/03/16/apples-new-ai-model-recreates-3d-objects-with-realistic-lighting-effects-from-a-single-image/)
- [anvil — GitHub（codepawl/anvil）](https://github.com/codepawl/anvil)
