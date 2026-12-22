# Davinci3D：AIエージェントにBlenderで「寸法どおりの部品」を作らせ、数値で検証するMCPサーバー（＋World Labs Martel）（AIモデリング検証ログ 2026-12-23）

*公開: 2026-12-23*

## 要点

- **Davinci3D** は、Claude CodeやCodexなどのAIエージェントに、Blenderでミリ単位の部品を作らせるMCPサーバー。12月21日にGitHubで公開された（v0.1.0）。エージェントにPythonを書かせるのではなく、**44個の型付きコマンド**（`solid.box`、`feature.hole_pattern`、`feature.fillet` など）で組ませる。できあがりを**スクリーンショットではなく数値**（外形寸法・体積・閉じているか・穴の数・最小肉厚・部品どうしの干渉）で確かめるのが特徴。
- 公式に動作確認されているのはApple Silicon Macだけ。今回は、pipで入る **Blender 5.2 のPythonモジュール（bpy）** を `blender` コマンドの代わりに呼ぶ小さなラッパーを自作し、**Linux（CPUのみ）のヘッドレスモードで動かした**。付属のハンドスピナーのデモは**25項目のチェックをすべて通過**し、付属のテスト「command_coverage」も**64件すべて通過**した（17秒）。
- 自分でもREADMEの例（4つ穴のプレート）を作り、パラメーター `L` を60→80mmに変えると穴の位置も追従することを数値で確認した。途中で失敗するバッチは丸ごと取り消された。一方、**「期待値（expect）に合わない」だけの場合は取り消されず、そのまま残る**ことも確認した。
- もう1件は、World Labsが12月21日に発表した **Martel**。画像1枚（または上から見た地図）から、**10m四方のブロックを約1分で**生成し、街全体のような広い3D空間を作る。出力は3D Gaussian Splattingと、**PBRマテリアル付きの三角形メッシュ**。現時点では「研究の取り組み（research exploration）」とされ、提供形態は書かれていない。

## 今日のピックアップ

### 1. Davinci3D — BlenderをAIエージェント向けの「CADっぽい道具」にするMCPサーバー

- **概要**：MCPサーバー（Python）と、Blenderアドオンの2つでできている。Blenderが開いていればそのウィンドウで組み立てる様子が見え（ライブモード）、開いていなければバックグラウンドのBlenderで処理する（ヘッドレスモード）。成果物は `.blend`、STL・GLBなどの書き出し、プレビュー画像、レンダリング画像や動画で、プロジェクトフォルダにまとめて保存される。
- **何が新しいか**：READMEは、既存のBlender MCPサーバー（公式のBlender Lab MCPや、利用者の多いmcp-for-blender）を「エージェントがPythonを書き、スクリーンショットで確認する方式」と整理している。そのうえで、Davinci3Dの違いを次のように説明している（比較は開発者が12月20日時点で両者のコードを見て書いたもの）。
  - **型付きのミリ単位コマンド**：44個の厳選コマンドは、実行前に引数を検査する。Blenderの約2,000個のオペレーターも同じ検索から呼べる。
  - **名前付きパラメーター**：長さを `"L/2 - edge"` のような式で書ける。`L` を変えると、それを使っている形状が作り直される。
  - **トランザクション**：複数の手順を1回のバッチで送り、途中で失敗したら全部取り消して、失敗した手順を返す。
  - **数値によるチェック**：外形寸法、体積、閉じた形か（watertight）、genus（貫通穴の数）、穴の測定、最小肉厚、部品間の距離。干渉とクリアランスは [Manifold](https://github.com/elalish/manifold) で厳密に計算する。STLは書き出したファイルを読み直して確かめる。
  - **任意のPython実行は既定でオフ**：環境変数 `DAVINCI3D_ALLOW_PYTHON=1` で起動したときだけ使える。
- **得意分野**：READMEは「寸法があるもの」（部品、ケース、マウント、3Dプリント用の形、その製品カット）向けと書き、アートやシーン作りは既存のMCPサーバーのほうが向いているとしている。
- **既知の制限（README）**：動作確認はApple Silicon Mac（Metal）のみで、LinuxとWindowsのコードは書かれているが未テスト。フィレットとチャンファーは元の立体の辺にかかり、穴や切り欠きの辺にはかからない。ポケットとスロットは上面か下面からしか切れない。
- **ライセンス**：サーバーはMIT、BlenderアドオンはGPL-3.0以降。
- **リンク**：[GitHub: lordamdal/davinci3d](https://github.com/lordamdal/davinci3d)

### 2. Martel（World Labs）— 画像1枚から、歩き回れる広い3D空間を作る

- **概要**：画像1枚、または上から見た地図（トップダウンマップ）から、広い3D空間を作る生成モデル。12月21日にWorld Labsのブログで発表された。
- **しくみ（公式ブログより）**：まず範囲全体の粗いボクセルのレイアウトを作り、そこに細かいブロックを埋め、最後に見た目（アピアランス）を生成する。形状と見た目のモデルは、同社のAtlasの重みから始めた**140億パラメーターの拡散Transformer**。
- **何が新しいか**：画像1枚から**10mのブロックを約1分**で作り、エリア全体をまとめてレイアウトできる。すべての視点を同じ3Dシーンから描くので、歩き回って戻ってきても物の位置が変わらない（ブログの言う「persistent」）。地図を編集すると変わった部分だけを作り直し、残りはそのまま保つ。レイアウトの外側へ、ブロック単位で世界を広げることもできる。
- **出力**：3D Gaussian Splatting（生成時のライティングが焼き込まれる）と、**PBRマテリアル付きの三角形メッシュ**（ライティングを変えられる）。ブログには「一般的な3Dツールで開いて編集できる」とあるが、ファイル形式の名前は書かれていない。メッシュが物ごとに分かれているかどうかも書かれていない。
- **注意点**：ブログ上の位置づけは「研究の取り組み」。製品として使えるのか、APIや料金があるのか、重みが公開されるのかは書かれていない。技術レポート（PDF）は公開されているが、今回は読めなかった。
- **リンク**：[World Labs ブログ: Martel](https://worldlabs.ai/blog/martel)

## 試した結果

### Davinci3D：Linuxのヘッドレスモードで動かした

**環境**：このクラウド環境（Linux、GPUなし）。Blender本体はダウンロードできなかった（配布サイトへの接続がネットワークの設定で止められた）。代わりに、PyPIにある **`bpy` 5.2.0**（Blender 5.2 LTSをPythonモジュールにしたもの）を入れた。

**やったこと**：

1. `uv sync` でサーバーの依存関係（manifold3d、mcp、numpy、pillow）を入れ、同じ仮想環境に `bpy==5.2.0` を入れた。
2. Davinci3Dはヘッドレスモードで `blender -b --factory-startup --python <スクリプト>` を起動する。そこで、この引数を受け取って `bpy` を読み込み、同じスクリプトを実行するだけの**小さなラッパー**を自分で書き、`BLENDER_PATH` でそれを指定した。**これは公式の手順ではない**。本物のBlenderでの動作とは違う可能性がある。
3. `davinci3d doctor` は「Blender 5.2.0 LTS」を認識し、ヘッドレスで使える状態と判定した。

**結果**：

| 試したこと | 結果 |
|---|---|
| 付属デモ（7部品のハンドスピナー、レンダリングなし） | 25/25 のチェックが通過。全体で約14秒 |
| 書き出したSTLの読み直し（本体） | 14,188三角形、76.7654 × 70.5 × 7.0 mm、閉じた形、1シェル、体積 9138.392 mm³、genus 4（貫通穴4つ）。READMEの表の値と一致 |
| 付属テスト `tests/command_coverage.py` | **64/64 通過（17秒）**。全コマンド、書き出し（OBJ・glTF・FBX・USD・STL）、`run_python` が既定でオフであること、ターンテーブル用レンダリングジョブの中断を含む |

**自分で作ったもの：READMEの例の取り付けプレート**

MCPクライアントからエージェントと同じ呼び方で、次のバッチを送った（60 × 40 × 8 mm、端から6mmの位置にΦ5.5の穴を4つ、角をR4で丸める）。

```json
{"steps": [
  {"id": "param.set", "params": {"values": {"L": 60, "W": 40, "T": 8, "hole_d": 5.5, "edge": 6}}},
  {"id": "solid.box", "params": {"name": "Plate", "size": ["L", "W", "T"], "anchor": "min"}},
  {"id": "feature.hole_pattern", "params": {"name": "MountHoles", "target": "Plate", "diameter": "hole_d",
    "grid": [2, 2], "origin": ["edge", "edge"], "pitch": ["L - 2*edge", "W - 2*edge"]}},
  {"id": "feature.fillet", "params": {"name": "Corners", "target": "Plate", "radius": 4, "edges": "vertical"}}],
 "expect": {"object": "Plate", "bbox_mm": [60, 40, 8], "closed": true, "genus": 4}}
```

- 4手順が20msで終わり、`expect` の3項目（外形・閉じているか・genus 4）がすべて通過した。体積は 18,330.402 mm³、203面。
- `L` を80にするバッチを送ると、外形が80 × 40 × 8 mmになり、genusは4のまま（穴が端からの距離を保って移動した）。
- **途中で失敗するバッチ**（1手順目で箱を作り、2手順目で存在しない物体にフィレット）を送ると、`"rolled_back": true` と失敗した手順・理由（`no object named 'Nope'`）が返った。1手順目の箱も残っていなかった。
- **引数の型が違う場合**（`size` に `"big"` を渡す）は、実行前に `"nothing_was_run": true` と「`[expr x3]` が必要」というエラーが返った。
- **注意したい挙動**：手順はすべて成功したが `expect` と合わない場合（板厚を12mmに変えたのに、期待値は8mmのまま送った）は、**取り消されなかった**。返事は `"expect_failed": true` と「設計はそのまま残した。期待値と実測値を比べて、次のバッチで直すように」という内容。READMEの「全部適用されるか、全部取り消されるか」は、手順が失敗したときの話だと理解しておくのがよい。
- STLを書き出すと、ファイルを読み直した結果（796三角形、閉じた形、genus 4）が返った。GLBも書き出せた（GLBの単位はメートル）。

![Davinci3Dで作ったプレート（L=80、T=12）のプレビュー：左がアイソメ、右が上面。4つの貫通穴とR4の角丸](images/ai-modeling-lab/2026-12-23-davinci3d-plate.jpg)

**できなかったこと**：

- 本物のBlenderアプリでの実行と、Blenderのウィンドウで組み立てを見るライブモード。
- Cycles・EEVEEでの製品カットのレンダリング（今回はレンダリングなしのデモと、ワークベンチのプレビューだけ）。
- Claude Codeのプラグインとして入れて、エージェントに自然文で設計させること。今回はエージェントが送るのと同じJSONを、自分で書いて送った。

### Martel：今回は試していない

研究段階の発表で、試せるツールや重みの案内がブログになかった。

## 実務での使いどころ

- **ハードサーフェスの小物・治具・3Dプリント用パーツ**：撮影用のマウント、ケース、展示用の台座など「はまる・入る」が大事な物を、エージェントに寸法付きで作らせ、数値で合否を出させる。外形・穴・肉厚のチェック結果がJSONで残るので、出来を確認するときに画像を見比べる必要が減る。
- **バリエーション展開**：長さや穴径をパラメーターにしておけば、「80mm版と100mm版も」といった依頼を数値の変更だけで回せる。HoudiniのHDAでパラメーターを公開するのに近い考え方を、Blender上でエージェントにやらせる形になる。
- **UE・リアルタイム向けには一手間**：書き出しはSTL・OBJ（mm）、GLB、FBX、USD。ただしCAD寄りの形状なので、ゲームアセットにするにはUV展開やリトポ、LODは別途必要。フィレットが穴の辺にかからない点も、見た目重視のモデルでは物足りない場合がある。
- **パイプラインの安全性**：任意のPython実行が既定でオフで、保存先がプロジェクトフォルダに限られるのは、社内でエージェントにBlenderを触らせるときの安心材料になる。
- **Martel**：背景・環境づくりのたたき台として注目しておく価値がある。PBR付きメッシュが本当にDCCやUEに持ち込める形で出てくるのか、提供形態が分かってから判断したい。

## ローカルで試す手順

### Davinci3D（GPU不要。公式に確認されているのはApple Silicon Macのみ）

必要なもの：Blender 5.2 LTS、[uv](https://docs.astral.sh/uv/)、Claude CodeまたはCodex。

**Claude Codeのプラグインとして入れる（READMEの手順）**

```
/plugin marketplace add lordamdal/davinci3d
/plugin install davinci3d@davinci3d
/reload-plugins
```

`/mcp` で `plugin:davinci3d:davinci3d` がつながっているか確認する。プラグインには、MCPサーバー、`/davinci3d:design` スキル、「完了と言う前に数値チェックを求める」フックが入る。設計はClaude Codeを起動したフォルダの `./designs/<プロジェクト名>/` に保存される。

**clone して使う（Codex、またはプラグインなしのClaude Code）**

```bash
git clone https://github.com/lordamdal/davinci3d.git
cd davinci3d/server
uv sync
uv run davinci3d doctor                    # Blender 5.x が見つかるか確認
uv run davinci3d setup --dir ~/my-designs  # Claude Code 用の .mcp.json を作る
# Codex の場合: uv run davinci3d setup --client codex
```

- **Blenderの場所**：既定では、macOSは `/Applications/Blender.app`、Windowsは `Program Files\Blender Foundation\Blender 5.*`、Linuxは `PATH` 上の `blender` を探す。違う場所なら環境変数 `BLENDER_PATH` で指定する。WindowsとLinuxは未テストとされているので、`doctor` の結果を必ず見る。
- **ライブモード（任意）**：`uv run --project <cloneしたフォルダ>/server davinci3d install-addon` でアドオンを入れてからBlenderを開くと、サイドバー（Nパネル）にDavinci3Dタブが出て、組み立てる様子が見える。アドオンは 127.0.0.1 だけで待ち受け、起動ごとのトークンで接続を確認する。
- **最初に頼む例（README）**：「60 × 40 × 8 mmの取り付けプレートに、端から6mmの位置にM5用の穴を4つ、角はR4。チェックしてSTLを書き出し、ターンテーブル動画をレンダリングして」。

### 今回と同じ方法（Blender本体なし、Linux・CPU）で試す場合

公式の手順ではない。Python 3.13の仮想環境に `bpy==5.2.0` を入れ、`blender -b --factory-startup --python-exit-code 1 --python <スクリプト> [-- 引数]` を受け取って `bpy` を読み込み、`runpy` でスクリプトを実行するだけのラッパーを `BLENDER_PATH` に指定した。レンダリングジョブは `.blend` を開いてから実行する形なので、ラッパー側で `bpy.ops.wm.open_mainfile` を呼ぶ必要がある。

## 参考リンク

- [GitHub: lordamdal/davinci3d](https://github.com/lordamdal/davinci3d)
- [Show HN: Davinci3D（紹介記事）](https://wpnews.pro/news/show-hn-davinci3d-ai-agents-build-parts-in-blender-checked-to-0-02-mm)
- [Manifold（干渉チェックに使われているライブラリ）](https://github.com/elalish/manifold)
- [PyPI: bpy（BlenderのPythonモジュール）](https://pypi.org/project/bpy/)
- [World Labs ブログ: Martel: A Persistent 3D World Generator](https://worldlabs.ai/blog/martel)
- [Futurum: World Labs' Martel Turns a Single Image Into an Editable 3D World](https://futurumgroup.com/insights/world-labs-martel-turns-a-single-image-into-an-editable-3d-world/)
