# sand3d 1.8.0：AIが書く3Dプログラムに「UV展開とテクスチャ」が入った（＋Dust 9B、Comfy Tatami）（AIモデリング検証ログ 2026-12-21）

*公開: 2026-12-21*

## 要点

- **sand3d** は「LLMに書かせるための3Dモデリング用Pythonライブラリ」。BlenderのPythonモジュール（`bpy`）の上で動き、部品・関節・素材を短いコードで書く。12月18日に出た **1.8.0** で、**UV展開（`unwrap`）**、**タイルできる手続き型パターン（`pattern`）**、**ノーマル・ラフネス・カラーをマップに焼く `texture`** が入った。ポリゴンを増やさずに細かい凹凸を出せる。
- 今回はクラウド（GPUなし）で `pip install` から実際に動かした。自分で書いた石柱のプログラムは **336三角形＋PNGマップ3枚（ベースカラー／メタリック・ラフネス／ノーマル）** のGLBになり、寸法違いの2本を同じテクスチャ密度で出せた。
- このsand3dのコードを画像や文章から書くAIが、Sandflowの **Dust（2B／4B／9B）**。12月15日に重みとComfyUIノードが出た。ただし重みは**非商用（CC BY-NC 4.0）**。また、ComfyUIノードの実行環境は**sand3d 1.7.0に固定**されていて、1.8.0のテクスチャ機能はまだそこでは使えない。
- ComfyUI公式の **Comfy Tatami**（12月16日）は、平らなテクスチャ画像1枚からPBRマップ5枚（ベースカラー・ノーマル・ハイト・ラフネス・AO）を推定するLoRA群。Apache-2.0で商用利用可。ただし**メタルネスは出ない**。

## 今日のピックアップ

### 1. sand3d 1.8.0（Sandflow）— AI向け3DモデリングPythonにUV展開とテクスチャ

- **概要**：3Dオブジェクトを短いPythonプログラムとして書くライブラリ。`extrude`・`revolve`・`loft`などの形状、`hole`・`fillet`などの編集、`joint`による関節、`material`による素材をすべて `s3d.<動詞>` の形で呼ぶ。READMEは「同じ部品をBlender Python・CadQuery・FeatureScriptで書くより2〜6倍少ないトークンで書ける」としている（開発元の計測）。
- **書き出し**：GLB・URDF・USDA・IFC・OBJ・STLに1行で書き出せる。単位はミリメートル。
- **何が新しいか（1.8.0、2026-12-18）**：CHANGELOGによると、追加されたのは次のとおり。
  - `unwrap`：部品・グループ・アセンブリのメッシュを、**1枚のアトラスに同じスケールで**並べる。`by="build"` を指定すると、`sweep`・`loft`・`revolve` などで作った形を、作ったときの経路に沿って1本の帯として開く。
  - `pattern`：シード付きでタイルできるパターン。`perlin`・`ridged`・`turbulence`・`cells`・`creases`・`strands`・`bubbles`・`stripes` の8種類があり、数値のように足し算や掛け算で組み合わせられる。
  - `texture`：1タイル分の高さ（ノーマルマップとして焼く）、カラーランプ、ラフネスランプを作り、`material(texture=)` で部品に着せる。
  - `material(coat=)`：クリアコート（0〜1）。
  - テクスチャのマップを持てるのは**GLBだけ**。ほかの形式ではテクスチャの平均色になり、警告が出る。
- **ライセンス**：Apache-2.0。動作環境はPython 3.13（bpy 5.2）またはPython 3.11（bpy 4.5）。
- **リンク**：[GitHub: Sandflow-ai/sand3d](https://github.com/Sandflow-ai/sand3d)、[ドキュメント](https://sand3d.sandflow.ai/)

### 2. Dust 2B／4B／9B（Sandflow）— 画像や文章からsand3dのコードを書くモデル

- **概要**：1〜4枚の画像、または短い文章から、sand3dのプログラムを書く言語モデル。メッシュを直接出すのではなく、**部品名と寸法の入った編集できるPython**を出す。数値を変えて実行し直せば、別バリエーションができる。
- **何が新しいか**：紹介記事によると、ベースはQwen 3.5。11万点を超える3Dアセットで学習し、強化学習も行っている。9Bは、論文のベンチマーク（3DCodeBench）で、評価したオープンモデルの中で最高のスコアを出した。1回で実行できるプログラムになる割合（ビルド率）は99.5%（いずれも開発元の論文の数値）。
- **得意・不得意**：硬い工業製品、植物、岩、地形、CAD部品は得意。動物・クリーチャー・人物はうまくいかないことが多い。画像テクスチャは出ず、色と素材の指定のみ。
- **ComfyUI**：公式ノード `comfyui-dust`（ComfyUI 0.47以上）がある。ノードは `Dust Views` → `Dust Generate (Image/Text)` → `Sand3D Execute` → `Save 3D Model` の順につなぐ。生成されたプログラムは「信頼できないコード」として扱われ、許可されたモジュールだけを使えるよう検査してから、別プロセスで実行される。
- **ライセンス**：コードはApache-2.0、**重みはCC BY-NC 4.0（非商用）**。
- **リンク**：[GitHub: Sandflow-ai/comfyui-dust](https://github.com/Sandflow-ai/comfyui-dust)、[論文 arXiv:2612.20963](https://arxiv.org/abs/2612.20963)、[ComfyUI Wikiのニュース](https://comfyui-wiki.com/en/news/2026-12-16-dust)

### 3. Comfy Tatami（Comfy Org）— テクスチャ画像1枚からPBRマップ5枚

- **概要**：平らな（真上から見た）テクスチャ画像から、ベースカラー・ノーマル・ハイト・ラフネス・AOの5枚を推定する。中身は、Qwen-Image-Edit-2509をベースにしたMarigold V2のLoRAを、マップごとにファインチューニングした5つのLoRA。2026年12月16日公開。
- **何が新しいか**：Comfy Orgとして初めて公開した重み。ライセンスはApache-2.0で、公式ブログは「商用利用可」としている。学習データは、Megascansの3,543素材とMatSynthの2,869素材。
- **注意点**：
  - **メタルネスは出ない**。公式ブログは「金属はいまのところ自分でメタルネスを描いて」としている。
  - ノーマルは**DirectX形式**（公式ブログより）。Blenderで使うときは緑チャンネルの反転が要る。
  - 2kでの使用が最も良く、全景写真には向かない（その場合はMarigold V2を推奨）。
- **ワークフロー**：ComfyUI 0.49.0以上が必要。テンプレートは「Image to Material」と「Text to Material」の2つ。Text to Materialは、MiniMax H3 Imageで2048pxのシームレステクスチャを作ってからTatamiにかける。
- **リンク**：[公式ブログ](https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material)、[Hugging Face: Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami)、[ComfyUI Wikiの解説](https://comfyui-wiki.com/en/news/2026-12-17-comfy-tatami)

### 4. ComfyUI v0.49.0 のシームレスタイリングノード

- **概要**：`Seamless Tiling`・`Seamless Tiling (VAE)`・`Offset Image` が追加され、画像生成モデルでタイルできるテクスチャを作りやすくなった。Tatamiの公式ブログでは、Flux.1（Kontext含む）、Qwen Image系、Z-Image、MiniMax H3 Imageなどで使えるとしている。
- **リンク**：[公式ブログ（Tatamiの記事内）](https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material)

## 試した結果

### sand3d 1.8.0：インストールして、テクスチャ付きGLBを書き出した

**環境**：Linux x86_64、GPUなしのクラウド環境、Python 3.13。

1. `uv pip install sand3d==1.8.0` でインストールした。bpy 5.2.6 LTSも一緒に入り、`import sand3d, bpy` まで問題なく通った。Blender本体のインストールは不要。
2. READMEの最初の例（穴あきブラケット）を実行した。GLBが出力された（1,220三角形）。
3. テクスチャガイドの例（革の財布）を実行した。3,906三角形のGLBに、PNGマップが2枚入った（メタリック・ラフネスとノーマル）。
4. **自分でプログラムを書いた**。Dustが書くようなコードを想定し、ゲーム用の石柱を作った。

```python
import sand3d as s3d

def stone_post(w=200, h=900, cap_h=80):
    body = s3d.extrude("body", s3d.rect(w, w, r=6), h)
    cap = s3d.extrude("cap", s3d.rect(w*1.3, w*1.3, r=10), cap_h)
    s3d.chamfer(cap, 15, edges="top")
    cap = s3d.at(cap, z=h)
    post = s3d.group("stone_post", body, cap)
    rough = s3d.pattern("cells", 40, octaves=2).warp(s3d.pattern("perlin", 30), 0.5)
    tex = s3d.texture(300, px=1024, height=1.5*rough,
                      color=(rough, "#6b6a64", "#9a988f"), roughness=(rough, 0.6, 0.95))
    s3d.material(post, "rock", texture=tex)
    s3d.unwrap(post)          # UV展開は最後に1回
    return post

for w, h in ((200, 900), (320, 600)):
    s3d.export(stone_post(w, h), f"post_{w}x{h}.glb")
```

**結果**

- 2本とも **336三角形**。PNGマップが3枚（ベースカラー、メタリック・ラフネス、ノーマル）入ったGLBになった。ファイルサイズは約1.4MB。
- 太さと高さを変えても、テクスチャの模様の大きさは同じだった。`unwrap` が「同じスケールで並べる」ので、寸法違いのバリエーションを作っても模様が伸び縮みしない。
- 処理時間は、1本目が約5.7秒、2本目は約0.3秒。2本目が速いのは、同じテクスチャ設定の焼き込みを使い回しているように見えるが、仕組みはコードで確認していない。
- GLBをBlender（bpy）に読み込み直し、Cyclesでレンダリングして見た目を確認した。

![sand3d 1.8.0で書き出したGLBのレンダリング：左と中央が寸法違いの石柱（どちらも336三角形）、右がテクスチャガイドの革の例](images/ai-modeling-lab/2026-12-21-sand3d-textures.png)

**気づいたこと**

- 書き出し時に「Draco」「MeshOptimizer」のライブラリが見つからないというエラーログが出た。ただし、GLBは正常に書き出せた（圧縮機能が使えないだけと思われる）。
- `cells` パターンをそのまま使うと、石というより斑点模様に見える。それらしく見せるには、テクスチャガイドのレシピ（`warp` の重ね方など）を詰める必要がある。
- READMEの最初の例（ブラケット）は素材を指定していないので、GLBにマテリアルが入らない。

### Dust：コードは読んだが、モデルは動かせなかった

- このクラウド環境からはHugging Faceに接続できず、重みをダウンロードできなかった。そのため **Dustの推論は未実行**。
- ComfyUIノードのコードを読んで、次のことがわかった（2026-12-16時点のコミット）。
  - `Sand3D Execute` が初回に作る実行環境は **sand3d 1.7.0に固定**されている（`execute/requirements.lock`）。
  - 生成コードの許可リスト（`execute/policy.py`）は「sand3d 1.7.0の公開語彙」とされている。`pattern`・`texture`・`unwrap` は含まれておらず、`export` は禁止されている。
  - つまり、**ComfyUIでDustを回しても、1.8.0のテクスチャ機能はまだ使えない**。テクスチャを付けたい場合は、Dustが出したプログラムを手元のsand3d 1.8.0環境に持ってきて、`material(texture=)` と `unwrap` を書き足す流れになる。

### Comfy Tatami：今回は試していない

- ベースモデルだけで19.09GBあり、CPUのクラウド環境では動かせないため、情報整理のみ。

## 実務での使いどころ

- **プロップのバリエーション量産**：柵、柱、棚、箱、配管などのハードサーフェスを、寸法を引数にした関数として書いておく。その上で、幅・高さ・本数を変えてGLBをまとめて出せる。1.8.0から、ローポリのままノーマル・ラフネスのマップを持てるので、UEにそのまま入れて背景の数合わせに使いやすくなった。
- **Houdiniとの使い分け**：やっていることはHDAのパラメトリックなモデリングに近い。ただし、sand3dの強みは「LLMが短く書ける」ことと「部品名・関節がそのまま残る」こと。HoudiniのHDAに置き換えるものではない。AIにたたき台を書かせる段階に向いている。
- **UV展開**：`unwrap` は「平面・壁・円錐を開いて、1枚のアトラスに同じスケールで並べる」方式。ゲーム用のきれいなUVレイアウトを置き換えるものではなく、タイリング素材を貼るための実用的なUVと考えるのがよい。
- **Tatamiとの組み合わせ**：写真や生成画像からTatamiでPBRマップを作り、sand3dやDustで作った形にUEやBlenderで貼る、という分担ができる。ただし、メタルネスは自分で用意する必要がある。また、ノーマルがDirectX形式なので、UEならそのまま使えるが、Blenderでは緑チャンネルを反転する。
- **商用案件での注意**：sand3dとTatamiはApache-2.0だが、**Dustの重みは非商用**。案件の成果物にDustの出力を使う場合は、ライセンスを必ず確認すること。

## ローカルで試す手順

### sand3d 1.8.0（GPU不要）

```bash
# Python 3.13（推奨）または 3.11。3.12にはbpyのwheelがない
uv venv -p 3.13 sand3d-env
source sand3d-env/bin/activate     # Windows: sand3d-env\Scripts\activate
uv pip install sand3d==1.8.0       # bpy 5.2 も一緒に入る
python my_prop.py                  # 上の石柱の例などを実行 → GLBができる
```

- LLMに書かせるときは、リポジトリの `docs/api.md` をシステムプロンプトに入れる（README推奨）。テクスチャを使う場合は `docs/guides/textures.md` も渡す。
- テクスチャ付きで書き出したい場合は、形状の編集をすべて終えてから `material(..., texture=...)` を指定し、**最後に1回だけ `unwrap`** を呼ぶ。出力はGLBにする。

### Dust（ComfyUI、VRAM 16GBクラス）

1. ComfyUIを0.47.0以上にする。システムRAMは32GBが必要。Windowsの場合は、Visual C++再頒布可能パッケージ（x64）も入れておく。
2. ComfyUI Managerで「Dust (Sandflow)」を入れる。または、`custom_nodes` に `git clone https://github.com/Sandflow-ai/comfyui-dust comfyui_dust` してから `pip install -r comfyui_dust/requirements.txt` を実行する。
3. Hugging Faceの `Sandflow/dust-research-v1-comfyui` から、`dust-research-v1-9b_int8_convrot.safetensors` を `models/text_encoders/` に置く。READMEの目安は、RTX 30以降なら12GB以上。8〜9GBのカードなら4B、8GB未満やCPUなら2B。
4. テンプレートの「Extensions → comfyui_dust → dust_image_to_glb」を開く。白背景で斜め上から写した物体の画像を入れて実行すると、`output/3d/` にGLBが出る。
5. 初回の `Sand3D Execute` では、実行用のPython環境（約410MB）がダウンロードされる。

### Comfy Tatami（ComfyUI）

1. ComfyUIを0.49.0以上にする。
2. テンプレート「3D & Textures → Comfy Tatami: Image to Material」を開き、不足モデルのダイアログに従ってダウンロードする（合計で約30GB）。
3. 必要なファイルは、ベースモデル `qwen_image_edit_2509_int8_convrot.safetensors`（19.09GB）、5つのLoRA（各1.59GB）、Marigold V2のVAEとembeddings。
4. 必要VRAMは公式に記載がない。ベースモデルのファイルだけで16GBを超えるので、16GBクラスではComfyUIのオフロードに頼ることになりそうだが、**未検証**。
5. タイルさせるテクスチャでは `Seamless Tiling` をオンにし、タイルしない写真ではオフにする。

## 参考リンク

- [GitHub: Sandflow-ai/sand3d](https://github.com/Sandflow-ai/sand3d)（README、CHANGELOG 1.8.0、docs/guides/textures.md）
- [sand3d ドキュメント](https://sand3d.sandflow.ai/)
- [GitHub: Sandflow-ai/comfyui-dust](https://github.com/Sandflow-ai/comfyui-dust)
- [arXiv:2612.20963（Dust）](https://arxiv.org/abs/2612.20963)
- [AlphaSignal：Dust 9Bの論文紹介](https://alphasignal.ai/paper/sandflow-s-dust-9b-beats-a-2-8t-model-at-turning-images-into-3d-code)
- [ComfyUI Wiki：Dust 9B](https://comfyui-wiki.com/en/news/2026-12-16-dust)
- [Comfy Org公式ブログ：Comfy Tatami](https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material)
- [Hugging Face: Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami)
- [ComfyUI Wiki：Comfy Tatami](https://comfyui-wiki.com/en/news/2026-12-17-comfy-tatami)
