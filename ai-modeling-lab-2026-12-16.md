# Greenware：Pythonで「直せる」ゲームアセットを組み、AIエージェントにMCPで触らせる（AIモデリング検証ログ 2026-12-16）

*公開: 2026-12-16*

## 要点

- **Greenware**（Instrukt Labs、12/15にPyPIで0.1.0／0.1.1公開）は、Pythonのプログラムから3Dアセットを組み立て、GLBと「三面図シート」「計測レポート」をまとめて出すツール。CLI・Python SDK・MCPサーバーが同じ操作を共有していて、AIエージェントに「作る→見る→測る→直す」を回させる前提で作られている。
- このクラウド環境（CPU 2コア・GPUなし）で**実際にインストールして、灯籠のアセットを書いてビルドできた**。ただし最初はプレビュー画像の描画（WebGPU）で失敗し、ソフトウェアVulkan（Mesaのllvmpipe）を入れて通した。
- ByteDanceの**Seed3D 3.0**（12/14夜）は、ジオメトリ最大4K・テクスチャ最大8K、参照画像1〜6枚、**選んだパーツだけを作り直せる**部品単位の編集が目玉。即夢（Jimeng）で利用でき、APIはBytePlus経由で予定。重み公開の記載はなし。
- **charbaby**（12/14公開）は、数枚の顔写真からリグ・テクスチャ付きのリアル系キャラを作るローカル・ヘッドレスのパイプライン（コードMIT）。まだ開発途中で、本人たちも「人の目による検証は未通過」と明記している。
- **quad-retopology**（12/10公開）は、Blenderでの四角ポリのリトポを**ルールと計測スクリプトでAIに手伝わせる**Agent Skill。ゼロからのモデリングはせず、布線の良し悪しは「使う人が指示できるか」次第と正直に書かれている。

## 今日のピックアップ

### 1. Greenware（Instrukt Labs）— Pythonで組むゲームアセット＋MCP

- **概要**：`.gw.py` というPythonプログラムに `build(p)` 関数を書くと、モデル・複数方向からのビュー画像（シート）・計測レポートが出る。納品物はGLBと、マテリアル・ジョイント・コリジョン・アタッチポイント（座る位置など）のデータ。ソースをGitで管理し、差分でレビューできることを重視している。
- **何が新しいか**：
  - パラメータを変えると、支柱・アタッチ位置・コリジョンなど「関係で決まる部分」も一緒に動くように書ける。READMEの例では宇宙船のアーチ数を6→3にすると支柱の足元が曲面の甲板に合わせ直される。
  - 三角形数の予算（`targets(triangles=...)`）を決めておくと、超えたビルドは失敗扱いになり、**前回の良い成果物は残る**。
  - `--extremes` で、宣言した各パラメータの最小・最大をまとめてビルドし、1枚のシートに並べて比べられる。
  - `greenware init --harness claude-code` などで、MCP設定（Claude Codeなら `.mcp.json`）と、作成・修正・検証・リミックス・リトポ・アニメーション用のスキルが入った作業フォルダができる。Codex・Cursor・OpenCode・Copilot・Antigravityにも対応と書かれている。
  - エンジン側の取り込み（importer）はGodot・Blender・Unity・Unreal。Unrealはエディタ用Pythonパッケージを `Content/Python` に置く方式。
- **注意点**：
  - 形状はbox・cylinder・revolve・sweep・loft・ブーリアン（cut/join/intersect）などのプリミティブを組む方式で、AIが形を「生成」するモデルではない。AIの役割は、エージェントがこのコードを書いて直すこと。
  - リトポ用ヘルパー（`resample_loop`、`bridge_loops` など）は、順序の決まったループ同士をつなぐ明示的な道具で、「スキャンした体を全部四角ポリにするような設計はできない」とドキュメントに明記されている。
  - Macのエディタ取り込みと、LinuxでのUnity・Unreal取り込みは今回のリリースでは未検証とされている。プレビュー画像にはWebGPUが動くグラフィックドライバが必要。
- **ライセンス**：本体はApache-2.0、Blenderアドオンは GPL-3.0以降。サンプルの作品（宇宙船など）はCC0だが、版権キャラのファンアートは対象外。
- リンク：[GitHub](https://github.com/instruktlabs/greenware) / [PyPI](https://pypi.org/project/greenware/)

### 2. Seed3D 3.0（ByteDance Seed）— 部品単位で作り直せる画像→3D

- **概要**：12/14（月）夜に公開。画像→3D、テキスト→3D、白モデル（ジオメトリのみ）→テクスチャの3モード。参照画像は1〜6枚（前後左右・上下）。
- **何が新しいか**：ジオメトリ最大4K・テクスチャ最大8K。複雑な物体を部品に分ける判断が良くなり、隠れた面も補完する。**選んだ部品だけを、他の部品の形と位置を保ったまま作り直せる**。精度の段階（TechNodeによると5段階）を選んで、時間と品質を調整できる。デモでは、扉が開く電子レンジやキャップの外れるボトルに、エージェントが物理特性とジョイントを付けてロボットのシミュレーションに使っている。
- **注意点**：即夢（Jimeng）で利用可能、出力はGLB。APIはBytePlus経由で提供予定（時期の記載なし）。オープンソースかどうかは記事に記載がない。試した記者は「拡大すると細部はやや粗い」と書いている。
- リンク：[TechNode](https://technode.com/2026/12/15/bytedance-launches-seed3d-3-0-with-multi-view-references-and-part-level-editing/) / [科創板日報の記事（英訳転載）](https://longbridge.com/en/news/308769171)

### 3. charbaby（directed-games）— 写真からリグ付きのリアル系キャラ

- **概要**：正面・斜め・横・背面などの参照写真から、リグとテクスチャの付いたリアル系の3Dキャラを作る。ローカル・ヘッドレスで動き、出力先はThree.js/WebGPU、Blender/Cycles、Unreal Engine。
- **何が新しいか**：「画像から形を生成」するのではなく、**固定トポロジーのベースメッシュ（CC0）を写真に合わせて変形**する方式。53ボーンのスケルトン、67個のモーフ（ARKitの52個＋口形15個）を持ち、顔のフィット、4Kのスキン焼き込み、ストランドの髪、LODチェーンまでを段階（ingest → base → fit_face → skin → hair → eval）で回す。MCPサーバー（`charbaby-mcp`）と、人が3か所で承認しながら進めるエージェント用スキルも付属。
- **注意点**：READMEに「開発途中。どの部分も独立した人の目の検証をまだ通っていない」と明記。Blender 5.3とMPFB2拡張が必要、開発機はVRAM 24GB（`--cpu-only` の遅い経路もある）。髪まわりの一部（UnrealのGroom用Alembic書き出しなど）はライセンス確認が済んでおらず公開リポジトリから外されている。`LICENSES.md` には商用未確認（TEST ONLY）のモデルも並んでいるので、商用で使う前に要確認。
- リンク：[GitHub](https://github.com/directed-games/charbaby)

### 4. quad-retopology — Blenderの四角ポリリトポをAIに手伝わせるスキル

- **概要**：Codex と Claude Code 向けのAgent Skill（MIT）。既存のハイポリ・スキャン・スカルプトの上に、四角ポリを張り直して布線を整える。Blender 5.2.4 LTSで動作確認、スクリプトはBlender同梱のPythonとnumpyのみ。
- **何が新しいか**：「AIにリトポさせる」というより、**布線のルール（ループ、極点、関節の変形ループ、増減線）と、それを検証するスクリプト**をセットで渡す設計。`LOOP_*`／`ARC_*` の頂点グループでループが一周選べるかを検証し、エッジフローの滑らかさ、四角ポリの品質、元形状への密着を数値化、ワイヤー・サブディビ・ヒートマップの画像も出す。接続を変えずに頂点を面に沿って滑らせる最適化も入っている。
- **注意点**：READMEがかなり正直で、「ゼロからモデリングはしない」「布線を実際に引くのは大規模言語モデルで、結果はモデルの力と使う人の指示次第」「“きれいにリトポして”の一言ではうまくいかない」と書かれている。人体の布線を強化した実験ブランチは「良くなることも、逆に乱れることもある」とのこと。
- リンク：[GitHub](https://github.com/YILING0013/quad-retopology)

## 試した結果

このクラウド環境はCPU 2コア・メモリ約7GB・GPUなし。

### Greenware：インストールして灯籠を作った

1. **インストール**：`pip install greenware` で0.1.1が入った（Python 3.13）。`greenware discover --capabilities` で、使える形状の種類、エージェント用スキル6つ、各種の上限（1プログラム300秒まで、1メッシュ50万頂点まで、など）が一覧で出た。
2. **最初のビルドは失敗**：ドキュメントの最小例（スツール）をビルドすると `VIEW_FAILED: WebGPU could not finish the review sheets` で止まった。GPUもVulkanドライバもない環境なので、シート画像を描けなかった。
3. **ソフトウェアVulkanで解決**：`apt-get install mesa-vulkan-drivers` を入れて、`VK_ICD_FILENAMES` でllvmpipe（CPUで動くVulkan）を指定したら通った。スツールは36三角形、全体2.87秒（うち画像描画2.32秒）。
4. **自分で灯籠を書いた**：基礎・竿・中台・火袋・六角の笠・宝珠を `revolve`／`cylinder`／`box` で組み、高さと笠の幅をパラメータにした。1,012三角形、約2.5秒でGLB（約66KB）とシートが出た。

![Greenwareのシート：灯籠の6方向ビューと1.75mの人型との比較](images/ai-modeling-lab/2026-12-16-greenware-lantern-sheet.png)

5. **`--extremes` で最小・最大を比較**：最初は「PARAMSに範囲が宣言されていない」と `NOTHING_TO_VARY` で断られた。`declare.number(1.6, 1.0, 2.2)` のように範囲を宣言し直すと、5パターン（既定値と各パラメータの最小・最大）が4.3秒で並んだ。

![--extremesのシート：高さ1.0／1.6／2.2の正面と、笠の幅0.6／0.9／1.2の上面](images/ai-modeling-lab/2026-12-16-greenware-lantern-extremes.png)

   - **笠の幅0.6のとき、上から見ると中台が笠からはみ出している**のがすぐ分かった。パラメータの組み合わせで破綻する箇所を、ビルドするだけで見つけられるのは便利。
   - 全ビルドで「コリジョンがアセットの範囲からはみ出している」と警告が出た。原因は自分のプログラムで、コリジョンの箱を高さ1.6m・六角形の頂点間の幅で作ったが、実際の上端は1.54m、六角形の辺と辺の間は幅が狭いため。**書いた人のミスを数値で指摘してくれる**のは、エージェントに書かせるときにも効きそう。
6. **Python SDK**：`gw.build(..., params={"roof_width": 1.1})` → `gw.measure()` で、バウンディングボックスが幅1.1mになったことを確認できた。

**できなかったこと**：MCPサーバーをClaude Codeなどのクライアントにつないでエージェントに操作させるところ、BlenderやUnrealへの取り込みは試していない。

### quad-retopology：コードを読んだが、実行はできなかった

リポジトリを取得して、README・SKILL.md・スクリプト一覧を確認した（Python・Markdown合わせて約6,000行）。numpyだけで動く自己テスト（`scripts/selftest.py`、トーラスを使ったループ追跡・最適化・トポロジー検査など）を実行しようとしたが、この環境の実行制限で止められたため、**実行結果はなし**。Blenderでのスモークテストも未実施。

### charbaby・Seed3D 3.0

charbabyはリポジトリを取得してREADMEとライセンス一覧を読んだのみ（実行にはCUDA GPUとBlender＋MPFB2が必要）。Seed3D 3.0は公開されているのがWebサービスとニュース記事だけなので、記事の内容の確認にとどめた。

## 実務での使いどころ

- **Greenware × Houdini的な考え方**：パラメータと関係でアセットを組む発想はHDAに近い。違いは、Pythonの1ファイルでGitの差分レビューができ、三角形数の予算・コリジョン・アタッチポイントまで同じファイルで管理できる点。灯籠・ベンチ・柵・街灯のような、**バリエーションを量産したい背景小物**に向いていそう。
- **`--extremes` をQAに使う**：HDAでもパラメータの端で破綻することはよくある。最小・最大を自動で並べる仕組みは、Greenwareを使わなくても、HoudiniのPDGやComfyUIのパラメータスイープで真似できる考え方。
- **UEアセット**：GLB＋コリジョン＋ソケット（アタッチポイント）の形で出るので、UEに入れたあとの配置調整を残したまま、元のプログラムを直して再インポートする流れが想定されている（importerごとに保持できる編集はドキュメントの `engines.md` に一覧がある）。
- **リトポ**：AIに全部を任せるのはまだ難しい。quad-retopologyのように「人がループの本数や極点の位置を指示し、AIは実行と計測を担当」という分担が現実的。検証スクリプト（ループが一周選べるか、四角ポリ率など）は、リトポを外注・分担するときのチェックにも使える。
- **Seed3D 3.0の部品単位編集**：一部だけ気に入らないときに全体を作り直さずに済むので、画像→3Dで小物を作るときの手戻りが減る可能性がある。ただし出力はGLBで、トポロジーやUVがゲーム用途にそのまま使えるかは別問題（記事中でも、AIモデルは三角形数の過多やUVの断片化で手作業が残ると指摘されている）。

## ローカルで試す手順

### Greenware（GPU不要）

```sh
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1 ／ Linux: source .venv/bin/activate
python -m pip install greenware
greenware discover --capabilities
greenware init --path workshop --harness claude-code   # MCP設定とスキル入りの作業フォルダ
cd workshop
# programs/stool.gw.py を書いて
greenware build --program programs/stool.gw.py
greenware measure --bundle out/stool
greenware build --program programs/stool.gw.py --extremes 6   # PARAMSに declare.number(...) で範囲を宣言しておく
```

- 普通のGPUドライバがあるPCなら、WebGPUのシート描画はそのまま通るはず（今回は確認していない）。GPUのないLinuxサーバーでは、Mesaの `mesa-vulkan-drivers` を入れて `VK_ICD_FILENAMES` に `lvp_icd.json` を指定すると描画できた。
- Blender・Godot・Unity・Unrealへの取り込みは `greenware targets --use ...` で対象を選び、各importerを入れる。

### quad-retopology（Blender 5.2系）

```sh
git clone https://github.com/YILING0013/quad-retopology.git ~/.claude/skills/quad-retopology
python ~/.claude/skills/quad-retopology/scripts/selftest.py
blender -b --factory-startup --python-exit-code 1 --python ~/.claude/skills/quad-retopology/scripts/blender_smoketest.py -- --out ./smoke
```

- 最後に `SMOKETEST PASSED` が出れば準備完了。使うときは「肩は3周の閉ループ」「膝は開いた弧で」のように具体的に指示するのがコツ（READMEの例より）。
- 作業前に `.blend` のバックアップを取ること（READMEでも推奨）。

### charbaby（NVIDIA GPU＋Blender 5.3）

- `pip install -e ".[dev,gpu]"` → `charbaby doctor` で環境チェック → `charbaby init` / `build` / `deliver`。開発機はVRAM 24GB。16GBクラスで足りるかはREADMEに記載がなく、未確認。ComfyUIがGPUを使っていると `doctor` が `comfy_busy` で知らせてくれる。

## 参考リンク

- [Greenware（GitHub）](https://github.com/instruktlabs/greenware)
- [Greenware（PyPI）](https://pypi.org/project/greenware/)
- [ByteDance launches Seed3D 3.0（TechNode）](https://technode.com/2026/12/15/bytedance-launches-seed3d-3-0-with-multi-view-references-and-part-level-editing/)
- [ByteDance Launches Seed3D 3.0（Longbridge／科創板日報）](https://longbridge.com/en/news/308769171)
- [charbaby（GitHub）](https://github.com/directed-games/charbaby)
- [quad-retopology（GitHub）](https://github.com/YILING0013/quad-retopology)
