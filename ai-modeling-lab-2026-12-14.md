# Grog3D：数枚の写真から「穴のない」シーンメッシュを作るMetaの新モデル（AIモデリング検証ログ 2026-12-14）

*公開: 2026-12-14*

## 要点

- **Grog3D**（Meta）は、カメラ位置不明の写真1〜数枚から、写っていない部分まで補った**シーン全体のメッシュ**を作るモデル。TRELLIS.2をベースに、VGGT-Ωの点群で生成を「接地」させるのが新しい点。
- 公式の推奨GPUは大容量（READMEは48GB以上、USAGE.mdは80GB以上と記述が分かれている）。一方で、コミュニティから**BF16版・INT8版の量子化重み**が出ており、INT8版はRTX 3060 12GBでピーク約3.5GBと報告されている（ライセンスは非商用研究のみ）。
- Tencentの**Hy3D PolyGen3.0**は、画像やハイポリから**ネイティブなクアッドの中〜ローポリ**を作るリトポ寄りのモデル。LOD段階の指定や部品分割も自動。ただしAPI／Studio提供で重みは非公開。
- **ComfyUI v0.48.0**（12/9）で、メッシュ精細化モデル**Direct3D-V3**のネイティブノードが入った。コードで実際にノード名を確認した。
- このクラウド環境（GPUなし）では、Grog3DとComfyUIのソースを取得して読むところまで。Grog3D付属のCPUテストは環境側の権限で実行できなかった。

> 今回は初回のため、対象期間を土日を含む直近数日（12/9〜12/14ごろ）に広げています。

## 今日のピックアップ

### 1. Grog3D（Meta）— 写真数枚 → 完全なシーンメッシュ

- **概要**：入力は同じサイズの写真1枚以上（または動画フレーム）。カメラ位置は不要。出力は最初の視点のカメラ座標系のシーンメッシュ（`.ply`）で、オプションでPBRテクスチャ付きGLB（2048×2048アトラス、ベースカラー・メタリック・ラフネス）。
- **何が新しいか**：「点群を出す再構成モデルは見えている所しか取れず穴が残る」「3D生成モデルは欠けを補えるが単体オブジェクト向け」という両者の弱点をつなぐ。VGGT-Ωが推定した点群とカメラを、**点→ボクセルのエンコーダ**でTRELLIS.2系の生成器に条件として流し込み、見えていない部分を生成で補う。
- **構成**：各1.35Bパラメータの3つのフローモデル（スパース構造／ジオメトリ／テクスチャ）。いずれも12ステップのEulerサンプリング。メッシュはTRELLIS.2のデコーダで取り出したあと、穴埋め・リメッシュ（最大100万面）で補修される。
- **注意点**：学習は合成シーンのみ。見えていない部分は「生成」なので実物と一致するとは限らない。スケールはメートル単位ではない。屋外は `--cull-radius` / `--drop-floaters` / `--chunks` の指定が必要。
- **ライセンス**：Grog3DとVGGT-Ωの重みは **FAIR Noncommercial Research License（非商用研究のみ）**。TRELLIS/TRELLIS.2のデコーダはMIT。
- リンク：[GitHub](https://github.com/facebookresearch/grog3d) / [Hugging Face](https://huggingface.co/facebook/grog3d) / [プロジェクトページ](https://chinmay0301.github.io/grog3d/)

### 2. Grog3DのBF16版・INT8版量子化重み（コミュニティ）

- **概要**：公式のFP32重み（23.04GB）を、BF16版で13.25GB、INT8版で8.65GBに縮めたもの。
- **何が新しいか**：段階ごとにモデルをVRAMから出し入れし、点群条件をボクセル単位で分割処理することで、ピークVRAMを大きく下げている。
  - BF16版：RTX 3090で、分割なしだとピーク17.76GB、分割ありで約5GB。公式のroom例（4視点）でジオメトリ85.4秒。FP32との形状差はChamfer平均でシーン幅の0.594%。
  - INT8版：ピーク3.49GB（分割なしでは16.81GB）。RTX 3060 12GBでジオメトリ180.7秒、テクスチャのフローまで含めて264.0秒。FP32との差は平均約0.82%。
- **注意点**：テクスチャのフロー（サンプリング）は動作確認済みだが、**GLBへのテクスチャ焼き込みは未検証**とされている。BF16版は読み込み時に `assign=True` を付けないとFP32に戻ってしまう点が明記されている。ライセンスは元と同じ非商用研究のみ。
- リンク：[BF16版](https://huggingface.co/CyberBrainLab/grog3d-bf16) / [INT8版](https://huggingface.co/CyberBrainLab/grog3d-int8)

### 3. Hy3D PolyGen3.0（Tencent Hunyuan 3D）— クアッドの中〜ローポリを直接生成

- **概要**：12/9公開。コンセプト画像1枚から、または既存のハイポリから、**ネイティブなクアッドの中〜ローポリ**を作る（画像→ローポリ、ハイポリのリトポの2系統）。15秒前後のFlash版と、約30秒のフラッグシップ版。
- **何が新しいか**：面数上限が前バージョンの2万面から6万面に。座標精度は軸あたり4096段階（従来1024）。5つの比較例でクアッド率が平均88.6%（旧版58.7%）。生成前にLOD段階を指定でき、ローポリは部品分割まで自動で行う。UVについては記事に記述なし。
- **注意点**：提供はTencent Cloud TokenHub経由のAPIとHunyuan 3D Studio。オープンソースかどうかは記事に記載がない。比較は旧バージョンとのみ。
- リンク：[AIbaseの記事](https://www.aibase.com/news/32801)

### 4. ComfyUI v0.48.0 の Direct3D-V3 ネイティブ対応

- **概要**：12/9のComfyUI v0.48.0に、粗いメッシュを参照画像に合わせて精細化する**Direct3D-V3**のノードが入った。
- **何が新しいか**：これまでは本家リポジトリ（Python 3.12 / CUDA 13.0 / FlashAttention 2のビルドが必要）で回す必要があったものが、ComfyUIのノードとして組めるようになった。Direct3D-V3自体はVAEを使わずSDFボクセルを直接拡散する方式で、512 → 1024 → 1536 の段階で精細化する。
- **注意点**：ゼロからメッシュを生成するモデルではなく、**粗いメッシュ＋正面画像（クレイレンダーや法線マップ画像が推奨）**が入力。本家READMEのDirect3D-V3のコードはMIT。粗メッシュ側にHunyuan3D-2.1などを使うと、そちらのライセンス条件がかかる。
- リンク：[Direct3D-V3](https://github.com/DreamTechAI/Direct3D-V3) / [ComfyUI v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)

## 試した結果

このクラウド環境はCPU 2コア・GPUなしなので、モデル推論そのものは回していません。

**できたこと**

1. **Grog3Dのリポジトリを取得してコードとドキュメントを確認**
   - 最終コミットは12/11。Pythonコードは約1.7万行（同梱のサードパーティ含む）。
   - `grog3d/config.py` に、3つのフローDiTの設定（1536チャンネル・30ブロック・12ヘッド）、bf16 autocastでの推論、各段階のサンプラー設定（ステップ数12、CFG 7.5など）が「学習時の値を固定したもの。変えるとモデルの振る舞いが変わる」という注記つきで並んでいる。
   - 必要VRAMの記述がREADME（48GB以上。H100/A100/A40で確認）とdocs/USAGE.md（80GB以上。H100/A100 80GBで確認）で食い違っていた。公開直後でドキュメントが揃っていない可能性がある。
   - テクスチャ焼き込みは `--bake-kernels` で `cumesh`（基準）と `trellis2-cuda`（並列UVアトラスで高速）を選べる。後者だと焼き込みが約110秒→約10秒になるとUSAGE.mdに書かれている。
2. **ComfyUI v0.48.0 を取得して Direct3D-V3 ノードを確認**
   - `comfy_extras/nodes_direct3d_v3.py` に3ノードが定義されている：`Direct3D-V3 Conditioning`（DINOv3のclip_vision・粗メッシュ・正面画像・任意のマスクを入力）、`Direct3D-V3 Upsample Stage`（前段のlatentを1024/1536段へ引き継ぐ）、`Direct3D-V3 Decode`。
   - モデル本体は `comfy/ldm/direct3d_v3/model.py`、モデル判定は `comfy/supported_models.py` に追加されている。

**できなかったこと**

- PyTorch（CPU版）を仮想環境に入れ、Grog3D付属のCPUで回せそうな単体テスト（点群のボクセル化、フィルタ処理など）を実行しようとしたが、この環境の権限設定で外部リポジトリのコード実行が止められたため未実行。
- Grog3D本体・量子化版・Direct3D-V3の推論はGPUが必要なため未実行。量子化版の数値はすべてモデルカードの記載であり、こちらでは確認していない。
- Hy3D PolyGen3.0はAPI提供のため試していない。

## 実務での使いどころ

- **背景・レイアウトのたたき台**：ロケハン写真やコンセプト写真数枚から、部屋や街角の「穴のない」メッシュを起こし、UEでのブロックアウトやカメラ検討用の仮背景にする。生成部分は実物と一致しない前提で、形のガイドとして使う。
- **Houdiniでの後処理HDA**：出力はメートル単位ではなく、最大100万面級の密なメッシュ。Houdini側で「スケール合わせ（既知の寸法で補正）→ PolyReduce → 床・壁の平面検出 → コリジョン用簡易形状」までをHDA化しておくと、毎回の持ち込みが楽になる。
- **UV**：Grog3DのGLBは2048²のアトラスに焼き込まれるが、UVは自動アトラスなので、アセットとして使うならリトポとUVの引き直しが前提。PolyGen3.0のようなクアッドリトポ系と組み合わせる流れが考えられる。
- **ComfyUIワークフロー**：Direct3D-V3ノードは「粗メッシュ＋正面画像 → 精細メッシュ」なので、既存の画像→3D（TRELLIS.2など）で作った粗メッシュを後段で精細化するワークフローに組み込める。
- **ライセンス**：Grog3Dと量子化版は**非商用研究のみ**。業務の成果物に使う前に必ず確認する。

## ローカルで試す手順（VRAM 16GBクラス向けの目安）

**Grog3D（量子化版を使う想定）**

1. Linux（WSL2を含むかは未確認）＋conda環境を用意する。公式環境はPython 3.11 / PyTorch 2.8.0 / CUDA 12.8 を自前でインストールする。

   ```bash
   git clone https://github.com/facebookresearch/grog3d.git
   cd grog3d
   conda env create -f environment.yml
   conda activate grog3d
   bash install.sh   # flash-attn等をビルド。MAX_JOBSで並列数を制限できる
   ```

2. 量子化版の重みを取得する（INT8版で8.65GB、BF16版で13.25GB）。公式重みは約25GB。
3. 量子化版のモデルカードにある段階オフロードのスクリプト（INT8版は `scripts/run_e2e_int8_3060.py`、BF16版は `scripts/run_e2e_bf16.py`）で、同梱のroom例（4視点）を回す。
4. VRAM 16GBなら、INT8版（報告ピーク約3.5GB）か、点群条件を分割したBF16版（報告ピーク約5GB）が現実的。分割なしのBF16版はピーク17.76GBと報告されており16GBを超える。
5. テクスチャ付きGLBの書き出しは量子化版では未検証とされているので、まずはジオメトリ（`.ply`）だけで確認する。

**Direct3D-V3（ComfyUI）**

1. ComfyUIを v0.48.0 以降に更新する。
2. Hugging Face `wushuang98/Direct3D-V3` から512/1024/1536の各段の重みを取得。画像条件にDINOv3 ViT-H+（ゲート付き、利用申請が必要）を使う。
3. ノードを `Direct3D-V3 Conditioning`（512）→ サンプラー → `Direct3D-V3 Upsample Stage`（1024）→ サンプラー → `Direct3D-V3 Decode` とつなぐ。粗メッシュと正面画像の向きを揃えておく。
4. 16GBクラスでは、まず512→1024段までで試す。1536段は大容量VRAMが必要とされている。本家実装ではメモリ不足時に `max_tokens` を下げる（細部は落ちる）よう案内されている。

## 参考リンク

- Grog3D：[GitHub](https://github.com/facebookresearch/grog3d) / [Hugging Face](https://huggingface.co/facebook/grog3d) / [プロジェクトページ](https://chinmay0301.github.io/grog3d/)
- Grog3D解説記事：[explainx.ai](https://explainx.ai/blog/grog3d-meta-single-photo-3d-scene-mesh-open-weights-december-2026)
- Grog3D量子化版：[BF16版](https://huggingface.co/CyberBrainLab/grog3d-bf16) / [INT8版](https://huggingface.co/CyberBrainLab/grog3d-int8)
- Hy3D PolyGen3.0：[AIbase](https://www.aibase.com/news/32801)
- Direct3D-V3：[GitHub](https://github.com/DreamTechAI/Direct3D-V3)
- ComfyUI v0.48.0：[リリース](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)
- 週次まとめ：[AI Image & Video Model News Roundup – December 12, 2026](https://www.kombitz.com/2026/12/12/ai-image-video-model-news-roundup-december-12-2026/)
