# ActionMeshV2：手持ちのメッシュを「動画どおりに動かす」Metaの新モデル（＋Claude 3D Builds）（AIモデリング検証ログ 2026-12-22）

*公開: 2026-12-22*

## 要点

- Metaの **ActionMeshV2** は、動画から動く3Dアセット（4D）を作るモデル。**自分のメッシュや3D Gaussiansを渡して、動画の動きに合わせて動かす**こともできる（{Video + 3D} → 4D）。12月21日ごろにコードと重みが公開された。
- メッシュは**トポロジー・UV・テクスチャを保ったまま**変形し、`animated.glb`（glTFスキン、またはフレームごとのモーフターゲット）として書き出される。
- 学習済みモデルはNVIDIA GPU必須で、この環境ではHugging Faceからの重みの取得もできなかったため、**推論は未実行**。代わりに、モデルが出す「128個の変形ノード」を手で作り、**リポジトリの変形・書き出し部分だけをCPUで実際に動かした**。付属のカンガルーのGLBは、テクスチャとUVを保ったまま、1,025ジョイントのスキン付きGLBになった。Blenderに読み込むとアーマチュアとアクションとして入った。
- ライセンスは **FAIR Noncommercial Research License（非商用）**。案件での利用は不可と考えておく。
- もう1件は、Anthropicが12月21日に公開した **Claude 3D Builds（ベータ）**。説明・写真・スケッチ・CADファイルから3Dモデルを作り、シミュレーションや強度の目安を確認し、STL・3MF・STEPで書き出せる。物理的な部品やモノづくり向けの機能。

## 今日のピックアップ

### 1. ActionMeshV2（Meta Reality Labs ほか）— 動画から4D、または手持ちアセットを動画どおりに動かす

- **概要**：動画（16フレーム以上）を入力に、動く3Dアセットを作る。モードは2つ。
  - **Video → 4D**：動画の最初のフレームから3Dアセットを生成し、それを動かす。メッシュの生成にはTripoSG、3D Gaussiansの生成にはTripoSplatを使う。
  - **{Video + 3D} → 4D**：手持ちのアセット（GLB・OBJのメッシュ、またはPLYの3D Gaussians）を、動画の動きに合わせて動かす。アセットは**動画の最初のフレームと同じポーズで、Y軸を上**にしておく必要がある（`--start_frame` で基準にするフレームを選べる）。
- **しくみ（README・コードから）**：アセットを「ポーズ（表面上の128個の参照ノード）」と「形の情報（identity）」に分ける。動きの拡散モデルが、動画に合わせてノードの位置と回転を、16フレームの窓を重ねながら順に生成する。メッシュの場合は、128ノードに加え、表面から選んだ点を合わせた1,024個のジョイントに、ARAP（できるだけ剛体的に動かす最適化）で動きを広げる。その後、各頂点を近くのジョイントに重み付けして動かす。
- **何が新しいか**：論文タイトルは「Self-Supervised 3D Shape Factorization for Long 4D Generation」。長い動画（READMEの例は46〜91フレーム）を扱える点と、メッシュだけでなく3D Gaussiansも扱える点が前作との違いとして打ち出されている。紹介記事では「前作のActionMeshより約11倍速い」とされているが、READMEには速度の数値がなく、ここでは確認していない。
- **出力**
  - メッシュ：`animated.glb`。既定はglTFスキン（1頂点あたり最大4ジョイント）。`--glb_format morph` を指定すると、フレームごとのモーフターゲット（正確だがファイルが大きい）になる。`--save_frames` で、フレームごとのGLBも出せる。
  - 3D Gaussians：`gaussians/frame_###.ply`（フレームごと）
  - 共通：`nodes.npz`（ノードの位置と回転）
- **注意点**：背景の切り抜きに使うRMBG-1.4は、白などの単純な背景しか扱えない。実写の動画では、先にSAM 2のデモなどで被写体を切り抜くようREADMEに書かれている。
- **ライセンス**：FAIR Noncommercial Research License v1（非商用）。
- **リンク**：[GitHub: facebookresearch/ActionMeshV2](https://github.com/facebookresearch/ActionMeshV2)、[arXiv:2612.29558](https://arxiv.org/abs/2612.29558)、[Hugging Face デモ](https://huggingface.co/spaces/facebook/ActionMeshV2)

### 2. Claude 3D Builds（Anthropic、ベータ）— 説明やスケッチから「作れる」3Dモデルを作る

- **概要**：Claudeのチャットで、説明・写真・スケッチ・CADファイルから3Dモデルを作る機能。12月21日にベータとして公開された。
- **できること（公式の変更履歴・紹介記事より）**
  - **Design**：チャットで修正を頼むほか、モデルにコメントを付けたり、寸法を自分で変えたりできる。以前のバージョンに戻すこともできる。
  - **Test**：シミュレーションと、どこが曲がったり壊れたりしそうかの「早めの見積もり」を出すストレステスト。公式は「荷重がかかる部品や安全に関わる部品は実物でも試すこと」としている。
  - **Build**：部品の一覧と組み立て手順を出す。3Dプリント用にSTLか3MF、ほかのCADソフト用にSTEPで書き出せる。
- **提供範囲**：Pro・Max・Ultraプランでベータ提供。Web、デスクトップアプリ、iOS、Androidで使える。1つの設計で、通常のチャットより多く利用枠を使う。
- **向いているもの**：実際に作る物（治具、ケース、小物、機構の試作など）。ゲームや映像のアセット制作向けではなく、CADとモノづくり寄りの機能。
- **リンク**：[Claude 変更履歴：Introducing Claude 3D Builds](https://claude.com/changelog/design-3d-parts-in-claude)、[紹介記事：Turn ideas into physical objects with Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds)

## 試した結果

### ActionMeshV2：モデルは動かせなかったので、変形と書き出しの部分をCPUで動かした

**環境**：Linux x86_64、GPUなしのクラウド環境、Python 3.13、PyTorch 2.16（CPU実行）。

**できなかったこと**

- 学習済みモデルによる推論は**未実行**。READMEはNVIDIA GPUを前提としている。さらに、この環境からはHugging Faceに接続できず、ActionMeshV2・DINOv2・TripoSGの重みを取得できなかった。
- そのため、「動画からどれだけ自然な動きが出るか」は**確認できていない**。

**やったこと**

ActionMeshV2では、モデルが出すのは「128個のノードの位置と回転」までで、そこからメッシュを動かしてGLBにする部分は、普通のPython（PyTorch・SciPy・trimesh）で書かれている。そこで、**ノードの動きを手で作り、モデルの代わりに渡した**。

1. リポジトリをcloneし、`diffusers<0.37`・`transformers<5`・`trimesh`・`scipy` を入れた（`diso` と `gsplat` はCUDAのビルドが要るので入れていない）。
2. 付属の `assets/kangaroo.glb`（4,010頂点・6,500面、UVとテクスチャ付き）を読み込んだ。リポジトリの `weld`（UVの継ぎ目で分かれた頂点をつなぐ処理）で3,252頂点にし、`select_nodes` で128個のノードを選んだ。
3. ノードの動きを手で作った。体の中ほどより上にあるノードを、高さに比例した角度（最大約34度）で、24フレームかけて横軸まわりに回転させた。
4. `MeshDeformation().solve()` で、1,024ジョイントへの展開（ARAP）を解いた。続けて `skin_glb()` と `morph_glb()` でGLBに書き出した。

**結果**

- ARAPの計算は、2コアのCPUで**約1.6秒**だった（24フレーム、1,024ジョイント）。
- スキン版のGLBには、元の `POSITION`・`NORMAL`・`TEXCOORD_0` が残り、`JOINTS_0`・`WEIGHTS_0` が足された。画像3枚とマテリアルもそのまま残っていた。ジョイントは1,025個（ルート＋1,024）で、アニメーションのチャンネルは2,048本（ジョイントごとに移動と回転）。
- ファイルサイズ：元のGLBが1.64MB、スキン版が2.99MB、モーフ版が3.96MB（24フレームの場合）。
- リポジトリの `load_animated_glb` で読み戻して比べると、スキン版とモーフ版の頂点位置の差は最大0.0024（モデルの高さの約0.2%）。スキン版が1頂点あたり4ジョイントまでに丸めている分の差と思われる。
- **Blender 5.3（bpyモジュール）に読み込んだ**。スキン版は、1,025本のボーンを持つアーマチュア、頂点グループ1,025個、アクション1つとして入った。モーフ版は、シェイプキー25個（ベース＋24フレーム）として入った。どちらもUVとマテリアルが残り、Cyclesでレンダリングするとテクスチャ付きで変形していた。
- ただし、自分で作った動きは大きく回すと**頭まわりがつぶれた**。最終フレームの辺の長さの比は、1パーセンタイルが0.55倍、99パーセンタイルが1.43倍だった。体の上半分を一律に回すという雑な動きを与えたためで、モデルが出す動きでの品質を示すものではない。言いかえると、変形の部分は渡されたノードの動きに素直に従うので、**最終的な品質はモデルが出すノードの動き次第**になる。

### Claude 3D Builds：今回は試していない

- チャット画面で使う機能で、1回の設計で利用枠を多めに使う。そのため、この自動の調査では動かさず、公式の変更履歴と紹介記事の情報整理のみ。

## 実務での使いどころ

- **手持ちアセットに動きのたたき台を付ける**：TRELLIS系やHunyuan3D系で作ったメッシュ、または手で作ったモデルを、参考動画の動きで動かす。動画の最初のフレームと同じポーズにモデルを置いておく必要があるので、ポーズ合わせの手間はかかる。
- **ゲーム用のリグの代わりにはならない**：出てくるスキンは、**階層のない1,025本のジョイント**（骨格ではなく、自由に動く点の集まり）。UEのスケルタルメッシュのように、リターゲットやIKを前提にしたキャラクターリグとしては使いにくい。プリビズ、モーションの参考、背景の動き物、頂点アニメーションとして扱うのが現実的。
- **Blenderでの扱い**：スキン版はアーマチュアとして、モーフ版はシェイプキーとして入ることを確認した。尺が短くて頂点数が少ないならモーフ版、長い尺ならスキン版、と使い分けられる。
- **Houdiniでの扱い（未検証）**：GLBをHoudiniに読み込んで、ポイントの変形をキャッシュとして扱う、または `nodes.npz`（128ノードの位置と回転）を読み込んで、別のリグやデフォーマの入力に使う、といった流れが考えられる。
- **ComfyUI**：調べた範囲では、ActionMeshV2のComfyUIノードは見つからなかった。当面はPythonのスクリプトで回すことになる。
- **商用案件での注意**：コードと重みは非商用ライセンス。社内の研究やプリビズの検討までにとどめ、成果物に使う場合はライセンスを必ず確認すること。
- **Claude 3D Builds**：ゲームや映像のアセットではなく、撮影用の小道具、治具、3Dプリントで作るケースなど、**実際に作る物**の設計向け。STLは多くのDCCツールで読めるので、形の検討をしてからDCC側に持ち込む、という使い方は考えられる。

## ローカルで試す手順

### ActionMeshV2（NVIDIA GPU、VRAM 16GBクラスは未検証）

```bash
git clone https://github.com/facebookresearch/ActionMeshV2.git
cd ActionMeshV2
git submodule update --init --recursive        # TripoSG / TripoSplat を取得
# 先に PyTorch 2.4 以上と torchvision を、CUDA のバージョンに合わせて入れる
pip install -r requirements.txt
pip install -e .
pip install diso --no-build-isolation          # CUDA拡張のビルドあり
pip install gsplat --no-binary gsplat --no-build-isolation   # 3D Gaussiansを使う場合

# 付属の例で動作確認（重みは初回にHugging Faceから自動ダウンロード）
python inference/video_to_4d.py --input assets/alien --output output/alien
python inference/video_to_4d.py --input assets/kangaroo --asset assets/kangaroo.glb --output output/kangaroo

# 手持ちのメッシュを動かす（Y軸が上、動画の最初のフレームと同じポーズにしておく）
python inference/video_to_4d.py --input my_clip.mp4 --asset my_model.glb --output output/my --low_vram
```

- **VRAMの目安**：README・紹介記事のどちらにも必要VRAMの記載はない。READMEには「メモリの少ないGPUでは `--low_vram` を付ける（結果は同じで、遅くなる）」とだけある。16GBで足りるかは**未検証**。
- **Windows**：`diso` と `gsplat` はCUDA拡張をビルドするので、Visual StudioのビルドツールとCUDA Toolkitが要る可能性が高い。手順はREADMEに書かれておらず、未検証。
- **動画の準備**：背景が白など単純でない実写の動画は、先にSAM 2などで被写体を切り抜き、透過PNGの連番にして `--input` に渡す（フォルダを渡すとファイル名順に読み込まれる）。
- **出力の確認**：`animated.glb` はBlenderやglTFビューアでそのまま再生できる。動画にしたい場合は `blender -b -P rendering/render_mesh_blender.py -- --input output/kangaroo/animated.glb` でレンダリングできる（Blender 3.5以上）。

### ノードの動きを自分で作って変形だけ試す（GPU不要）

学習済みモデルなしで、変形と書き出しの部分だけを試せる。今回のテストと同じ流れ。

```python
import sys, numpy as np, torch, trimesh
sys.path.insert(0, "ActionMeshV2")
from actionmeshv2.nodes import select_nodes
from actionmeshv2.representations.mesh.welding import weld
from actionmeshv2.representations.mesh.deformation import MeshDeformation
from actionmeshv2.representations.mesh.export import skin_glb

src = open("ActionMeshV2/assets/kangaroo.glb", "rb").read()
mesh = list(trimesh.load("ActionMeshV2/assets/kangaroo.glb", process=False).geometry.values())[0]
w = weld(mesh, 1e-3)
V = torch.as_tensor(w.mesh.vertices, dtype=torch.float32)
nodes = select_nodes(V, 128, 20000, 0)              # 128個のノード
T = 24
pos = V[nodes].repeat(T, 1, 1)                      # (T, 128, 3) ここを自分で動かす
rot = torch.eye(3).repeat(T, 128, 1, 1)             # (T, 128, 3, 3)
sk = MeshDeformation().solve(np.asarray(w.mesh.vertices), w.edges(), nodes, pos, rot)
sk = sk.for_vertices(torch.as_tensor(w.vertex_map))
open("out_skin.glb", "wb").write(skin_glb(src, sk, fps=12))
```

- 必要なパッケージ：`torch`・`numpy`・`scipy`・`trimesh`・`pillow`・`diffusers<0.37`・`transformers<5`（import の都合で必要）。

### Claude 3D Builds

- Pro・Max・Ultraプランで、チャットから「3D Buildsを使って」と頼むか、サイドバーの「Your library」または「Artifacts」で「+」→「3D Builds」を選ぶ（公式の変更履歴より）。

## 参考リンク

- [GitHub: facebookresearch/ActionMeshV2](https://github.com/facebookresearch/ActionMeshV2)（README、`actionmeshv2/` のコード、LICENSE.txt）
- [arXiv:2612.29558（ActionMeshV2）](https://arxiv.org/abs/2612.29558)
- [Hugging Face デモ：facebook/ActionMeshV2](https://huggingface.co/spaces/facebook/ActionMeshV2)
- [Bottle Rocket Content：ActionMeshV2の紹介記事](https://bottlerocketcontent.com/meta-actionmeshv2-video-to-animated-3d-mesh-animate-your-own-3d-model)
- [arXiv:2601.16148（前作 ActionMesh）](https://arxiv.org/abs/2601.16148)
- [Claude 変更履歴：Introducing Claude 3D Builds, now in beta](https://claude.com/changelog/design-3d-parts-in-claude)
- [Claude：Turn ideas into physical objects with Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds)
