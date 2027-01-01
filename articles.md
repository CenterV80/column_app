## 2027年1月

### TRELLIS.3はローカルPCで使える？ 重みの公開状況とGPUの条件

*公開: 2027-01-01*

[Microsoft 公式プロジェクト](https://microsoft.github.io/TRELLIS.3/)

形状生成コードとローカル用のWeb画面が公開されました。ただし、生成に必要な学習済みの重みは公開に承認が必要で、公式配布先はまだ確認できません。BF16対応のNVIDIA GPUが必要で、最低VRAMは未公表です。

[ローカル実行の条件とTRELLIS.2との違いを読む](trellis3-local.html)

## 2026年11月

### ComfyUI-LATO2 - TRELLIS.2やHunyuan3Dの高密度メッシュを200〜5000頂点のローポリに再構築するノード

*公開: 2026-11-04*

[GitHub - sakalond/ComfyUI-LATO2](https://github.com/sakalond/ComfyUI-LATO2)

TRELLIS.2やHunyuan3D、3Dスキャンなどが出す密度の高い生成メッシュを、アーティストが手作業で作ったような低ポリゴンメッシュ（頂点数200〜5000）に変換するComfyUIカスタムノード。研究モデル「LATO.2」（Meshy AI等の研究者による論文、arXiv:2607.10623、GitHub: LoHhhha/LATO.2、MITライセンス）をComfyUI上で使えるようにラップしたもので、単純な間引き（デシメーション）ではなく、元の三角形に縛られず形状に沿って辺を新しく生成し直す方式を取る。LATO.2自体は、頂点の配置を予測する「Vertex Flow」と頂点間の接続確率を予測する「Topology Flow」に処理を分解した生成モデルで、共有の粗いボクセル骨格を基準に両者を予測する仕組みという。本ノードはこれに加えて、穴がなく各辺が2面以下・面の向きが外向きに揃った閉じた単一サーフェスへの再構築、TRELLIS.2特有の内部二重サーフェス対策としてボクセルのフラッドフィルで外部から到達できない内側の壁を除去する処理、そして出力を入力と同じ位置・スケールに戻す処理を行う。入力はComfyUIネイティブの`MESH`型（TRELLIS.2やHunyuan3Dの出力）や`Load 3D`の出力、`.glb`/`.gltf`/`.obj`/`.ply`/`.stl`ファイルに対応し、出力は`MESH`とGLBファイルの両方。CUDA拡張のコンパイルが必要な通常のLATO.2実装と異なり、本ノードはo_voxel・torch_scatter・アテンション・レンダラーの移植可能な代替実装を同梱しており、Windows・Linuxの両方でビルドなしに動作するとされている。導入にはCUDA対応NVIDIA GPU（VRAM 8GB以上）、ディスク空き約13GBが必要で、ComfyUI Managerや`comfy node install comfyui-lato2`、またはgit cloneで本体を入れたあと`python install_lato2.py`を実行してLATO.2本体のコード・専用Python環境・モデル重み（LATO.2本体約3.4GB、DINOv2約1.1GB）を取得する流れ。主要ノード「LATO.2 Low-Poly Remesh」では、出力したい頂点数（`vertex_count`、200〜5000）、結果のばらつきを変える`seed`、入力の描画ビューへの追従度を決める`cfg`、内側の壁除去の有無（`remove_inner_walls`、既定オン）、サーフェス再構築の有無（`rebuild_surface`、既定オン。オフにするとLATO.2の生の面がそのまま出る）などを指定できる。実用上のヒントとして、頂点数1000〜1500は小道具・乗り物・キャラクター向け、2500以上は硬貨やボルトなど細部を保持したい場合向けとされ、配置が気に入らない場合はseedを変えて2〜3回試すことが勧められている。テクスチャ・UV・マテリアルは引き継がれず出力されないため、再構築後に別途テクスチャを付け直すかベイクする必要がある。既知の制限としては、同じ入力・同じseedでもマシンやGPUによって配置が微妙に変わる非決定性があること、辺の約10%程度で向かい合う面が接続される「折り返し」が起こり得ること（各面自体は外向きだが、3Dプリントやブーリアン演算など自己交差のないメッシュを要する用途では問題になりうる）、板と板の間のような狭い隙間は頂点が配置されず埋まってしまうことがあること、MESHのバッチ入力では最初の1つしか処理されないことが挙げられている。速度の目安はRTX 3090/4080で30〜60秒（大半は重みの読み込み時間）、非常に高密度な入力（約100万面）では内部壁の除去に1〜3分のCPU時間が追加されるという。本ノードのコード自体はGPL-3.0で、LATO.2本体の重みやDINOv2は別途それぞれのライセンス（MIT、Apache-2.0）に従う。

### H3 Ripple - アンカーフレームの編集を動画全体へ波及させるMiniMax-H3 FL2VA用LoRA

*公開: 2026-11-04*

[Hugging Face - WepeNerd/H3_Ripple](https://huggingface.co/WepeNerd/H3_Ripple)

MiniMax-H3のFL2VA（最初のフレーム・最後のフレーム・その両方を指定して生成するチェックポイント系列）向けに公開されたLoRA。既存の動画ショットから1〜2枚のアンカーフレームを選び、それを画像編集ツール（または後述のローカルQwen Image 2.1連携）で編集してから、このLoRAでその変更をショット全体へ波及（ripple）させる、という「編集伝播」専用の仕組みになっている。導入には、作者が公開するComfyUIカスタムノード群「ComfyUI-WepeNerd」（または関連パッケージ）、対応するMiniMax-H3 FL2VAの重み、H3用テキストエンコーダーとビデオVAE、そしてこのLoRA本体が必要で、LoRAファイルは`ComfyUI/models/loras/H3/`に配置する。中心となる「Ripple Clip」ノードで、対象の動画・時間範囲・サイズ／クロップ・アンカーの位置を指定する仕組みで、アンカーはタイムライン上の都合のよいタイミングに置けるとされている。ワークフローは2種類用意されており、基本の「H3 Ripple」ではアンカー画像をいったんダウンロードして外部ツールで編集しアップロードし直す必要があるのに対し、「H3 Ripple — Local Editor」ではローカルのQwen Image 2.1ノードを使って2枚のアンカーをComfyUI内で直接編集できる（このワークフローでは出力ノードが最初はミュート状態になっており、Ripple Applyの既定の伝播プロンプトはそのまま使うよう案内されている）。モデルカードが示す開始設定はLoRA強度1.0・サンプリングステップ20・CFG1で、初期サイズは0.25メガピクセル・107フレーム（24fpsで約4.46秒）とされる。既知の制約として、元映像の状態やアンカー編集同士の一貫性に結果が左右されるほか、速い動き・オクルージョン（遮蔽）・大きな視点変化があると編集をショット全体へうまく伝播させにくくなり、意図していない部分まで変化してしまうことがあるという。なお、同じ作者がLTX-2.5向けに公開している別のLoRA「LTX-Ripple」（First Frame All FramesのIC-LoRA）とは対応モデルも推奨LoRA強度（LTX側は1.35）も異なる別物で、本LoRAの推奨値はあくまでH3向けの1.0である。ベースモデルであるMiniMax-H3自体はMiniMax H3 Community License Agreementの下で提供されている。

### ComfyUI-MossPanelDataset - MOSS-Image向けに漫画のコマ割りを選ぶだけでプロンプトを自動生成するノード

*公開: 2026-11-03*

[GitHub - sepiablue-ai/ComfyUI-MossPanelDataset](https://github.com/sepiablue-ai/ComfyUI-MossPanelDataset)

OpenMOSSが公開した50億パラメータのオープンウェイト画像生成モデル「MOSS-Image」（2026年10月中旬リリース、Apache-2.0、プロンプト強化機能とバウンディングボックスによるレイアウト指定生成に対応、ComfyUI公式テンプレートの利用にはComfyUI v0.42.0以降が必要）向けに公開されたComfyUIカスタムノード。見本画像から漫画のコマ割りを選び、人物・場面・セリフを専用の入力欄に書くだけで、MOSS-Image向けのプロンプトを自動で組み立ててくれる仕組みで、配置ごとにワークフローをダウンロードし直したり、JSONや座標を手入力したりする必要がない。同梱されているのは2〜6コマの配置196種類（2コマ38種・3コマ39種・4コマ40種・5コマ40種・6コマ39種）のプレビュー画像で、コマ数・種類・名前で絞り込んだりお気に入り登録したりできる。配置を選ぶとコマ入力ノードの数が自動で増減し、コマ数を減らした際の入力内容は退避されて、コマ数を戻すと復元される仕組みも備える。人物の外見や場面説明は英語で入力する一方、セリフは描かせたい言語のまま渡し、翻訳やLLMによる変換は行わない方式。プロンプトを渡す前に内容を確認・編集できる専用ノードもあり、編集欄は有効なJSONである必要があるため、壊れている場合は該当する行と位置を示して停止するようになっている。動作にはMOSS-Imageにネイティブ対応したComfyUI（`CLIPLoader`に`moss_image`種類がある、`EmptyFlux2LatentImage`ノードがある）とPython 3.10以降が必要で、動作確認はComfyUI v0.42.0・Python 3.13の環境。モデル重み自体はリポジトリに同梱されず自動ダウンロードも行われないため、拡散モデル`moss_image_sft_int8_convrot.safetensors`・テキストエンコーダー`qwen3.5_9b_int8_convrot.safetensors`・VAE`flux2-vae.safetensors`は利用者が別途用意する必要がある。導入は`ComfyUI/custom_nodes/ComfyUI-MossPanelDataset`に`data`・`images`フォルダを含めて配置し、ComfyUIを再起動してブラウザを再読み込みするだけだが、初回のみ同梱の`make_manga.json`ワークフローを開いて一度保存する手順が必要とされる。制限としては、共通設定できる人物は2人までで1コマあたり最大2人・2発言、コマの自動増減はこのノードと専用の`MossMangaPanel`ノードの組み合わせでのみ機能し、斜め・特殊形状のコマは説明文のみで指示するため（モデルに渡す領域自体は矩形で多角形マスクは強制されない）形や比率・コマ数が実行ごとに変わることがある、人物や吹き出しは固定配置で場面に応じた最適化や吹き出しの尾の推論は行われない、誤字・文字崩れや人物の混線を防ぐ保証や後処理による補修もない、といった点が挙げられている。同梱の見本画像（約2.8MB）はMOSS-Image生成のPNGを品質90のWebPに変換したもので、コマ数は閉じた白領域の自動検査で確認されているが人間による全件確認は行われていないという。ライセンスは本プロジェクト独自のコード・配置データ・同梱見本画像がMIT、MOSS-Imageのモデル重みと公式リポジトリのコードはApache License 2.0とされ、モデル重みやComfyUI本体などの第三者実装はリポジトリに含まれないため利用前に各配布元のライセンス確認が必要と案内されている。

### ComfyUI-MiniMaxH3-Loop - 最初/最後フレーム指定もクロスフェードも使わずにMiniMax-H3でシームレスなループ動画を作るノード集

*公開: 2026-10-23*

[GitHub - pxl-pshr/ComfyUI-MiniMaxH3-Loop](https://github.com/pxl-pshr/ComfyUI-MiniMaxH3-Loop)

MiniMax-H3向けに公開された、継ぎ目のないループ動画を生成するためのComfyUIカスタムノード集。README曰く「最初/最後のフレーム指定なし、2パスなし、クロスフェードなし」という方式で、H3の潜在表現が17フレーム単位のクリップ（潜在表現では5フレーム）で構成されていることを利用し、各モデル呼び出しの前後に既定で1個分のラップ済みクリップをパディングとして付けたうえでサンプリングし、中央部分だけを採用することでループ点をなじませる仕組みになっている。パディング部分には複製したノイズではなく新しいノイズを使うことで、同じノイズを二重に使った場合に起きる白い斑点（FastH3などで確認）を避けているという。中心となるノードは、潜在表現の末尾を先頭につなげてサンプリングする「MiniMax H3 Loop」（モデルパッチ）、ループ前後の文脈を保ってデコードし1ループ分のフレーム・音声を出力する「MiniMax H3 Loop Decode」、既存のシームレスループ（Blenderレンダーの深度パスなど）をH3のループ長に合わせてControlNet用の制御動画にする「MiniMax H3 Loop Control Video」、FILMまたはRIFEでループ全体（最後のフレームから最初のフレームの間も含む）を補間する「Loop Interpolate」（ComfyUI-Frame-Interpolationが必要）の4つ。「MiniMax H3 Loop」の`views`パラメータ（既定値2）は、1ビューのままだとループ端付近で音声が通常の3〜10倍も歪むのを補正するための追加ビューで、2にするとサンプリング時間が約1.8倍になるため、Fun ControlNetを使う場合は1にするよう案内されている。導入は`ComfyUI/custom_nodes`へクローンしてComfyUIを再起動するだけだが、動作にはMiniMax-H3対応版のComfyUIに加え、ワークフロー全体の実行にはComfyUI-Frame-InterpolationとComfyUI-VideoHelperSuiteが必要。基本の接続順は「MiniMax H3 Loop→BasicGuider/BasicScheduler→SamplerCustomAdvanced→MiniMax H3 Loop Decode→Loop Interpolate→Create Video」で、動画の長さは17kフレーム+5フレーム（例：107＝4.25秒、158＝6.4秒、209＝8.5秒）にする必要がある。参照画像を使う方法（Reference to Videoに接続しプロンプト内で`<Picture 1>`と指定）が推奨されており、最初/最後のフレーム指定（fl2va）も使えるがループ点の跳ねや露出のずれが起きやすいとされる。H3は常に24fpsで生成するため、滑らかさを出すにはCreate Video側のfpsを上げるのではなくLoop Interpolateを使う必要がある。用意されているワークフローは4種類で、標準版（ref2va、25ステップ、RTX 4090で1ループ約21分、自然で写実的・速い動きにも強い）、Turbo版（ref2va+Turbo LoRA、8ステップ、約7分、同シードでも絵が変わりやすく速い動きでカクつくことがある）、FastH3版（FastH3-Omni、8ステップ、約7分、参照画像があれば25ステップ版に近い見た目だがComfyUI v0.42.0以降が必須）、Control版（ref2va+Turbo LoRA+Fun ControlNet、8ステップ、約4分、既存ループの制御動画に従って構図とタイミングを保ったまま再スタイル化）があり、下書きや動きの遅い被写体にはFastH3/Turbo、速い動きの本番用途には25ステップ版が勧められている。ControlNetでの再スタイル化を使う場合は「MiniMax H3 Loop→Apply MiniMax H3 Fun ControlNet」の順で接続する必要があり、逆順にするとエラーになるという注意点がある。プロンプトを書く際のコツとして、ループは元の位置に戻る前提のため「出来事の連続」ではなく「続いている状態」を描写し、固定カメラ・1つの大きな被写体の循環的な動き・一定の光と環境音を指定すること、タイムライン表記（`[0s-2s]`）や「その後」「最後に」といった一方向の変化を避けること、砂嵐や雨・煙などの細かい乱流テクスチャはループ点で目立ちやすいことなどが同梱のPROMPTING.mdに記載されている（ラフなアイデアをLLMに渡して詳細化する使い方も案内されている）。既知の注意点としては、FastH3-OmniはComfyUI v0.42.0以降が必須で古いバージョンではテンソルサイズ不一致のエラーになること、Turbo/FastH3は速い動きでシード依存のカクつきが出ることがあること、過去に使っていた潜在表現のシフト方式はフレームの一時的な引っかかりが原因で廃止されたことが挙げられている。ライセンスはGPL-3.0。

### MCP for Blender ケーススタディ - 1700語の長文プロンプト1本でClaude Opus 5.5が歩行ロボット蜘蛛を1時間で組み上げた記録

*公開: 2026-10-23*

[MCP for Blender - Building a walking robot spider from one prompt with MCP for Blender](https://www.mcp-for-blender.com/creations/case-studies/mechanical-spider/)

「MCP for Blender」は、Model Context Protocol経由でClaudeなどのAIにBlenderを直接操作させるためのツール（Premiumプランでは画像/テキストから3Dモデルを生成するHunyuan3D・Tripo・Hyper3D Rodinとの連携も提供）。このケーススタディは、同ツールのユーザーMuska氏が、装甲歩行脚を4本・前方に小型マニピュレーターを2本・オレンジのセンサーアイを持つ「メカ蜘蛛」（生物としての蜘蛛ではなく6脚のメカという設定）を、Claude Opus 5.5に1本の長文プロンプトだけで作らせた記録。Claudeは「Proプランの1セッション分」「Mediumのeffort設定」で稼働し、モデリング・マテリアル設定・リギング・アニメーション・ライティングに加え、タイムラプス用のビューポートカメラ移動まで自分で行い、約1時間・21ステップの工程を**一度の試行で修正なしに**完走したという。

**Blenderを開く前の3ステップ**として、Muska氏はまずMidjourneyで多数のアイデアを出し、方向性を1つに絞る（Midjourneyは発想には強いが、ディテールの一貫性には弱いという判断）。次にGPT Image 2.5・Nano Bananaでそのデザインを清書し、関節やベアリングなどのディテールを矛盾なく描き直す。最後にAffinity Photoで、各アングルのベスト画像と部位のクローズアップを1枚のコンセプトシートにまとめる。この後、MCP for Blender経由でClaude Opus 5.5をBlenderに接続し、ChatGPTの助けを借りて書いた約1700語のプロンプトを渡す、という流れ。

**プロンプトの骨子**は、まず「忠実さ」から始まる——参考画像の比例とシルエットを保ち、ありがちな「汎用的な蜘蛛ロボット」に再デザインしないこと。そのうえで「高精細で洗練されたBlenderモデルと最終アニメーションを作る」ことと「OBSで録画してYouTubeに出すビューポート映像そのものを美しく満足のいくものにする」ことを、同等に重要な2つの目標として設定している。本体のブロッキングから最終アニメーションまでを21ステップに分けた作業順、各主要パーツが通る工程（プリミティブ→プロポーション調整→ハードサーフェス加工→ベベル／ブーリアン→配置→クローズアップ確認→ビューティーオービット）、面ごとのマテリアル指定（サテン仕上げのオレンジ装甲、ブラッシュメタルのピストン、ゴム製の足先など）、光ごとのライティング指定（キー・フィル・リム・オーバーヘッドのエリアライトでまとめた、環境光や背景のない清潔なスタジオ）、そして「生物的な蜘蛛ではなく、やや重量感のある機械的な歩行」という歩行の質感まで、作り方そのものを詳細に指示する内容になっている。

Claudeはこの21ステップを順番に実行し、作業中はビューポートの隅に「現在のステップ」「全体の進行度」「このステップでの操作」を示すビルドログを自ら描き込んでいた。工程の内訳は、01〜05でボディのブロッキング・シェルパネル・側面ハウジング（球体パッチ→ソリッド化→ベベル）、06〜08で歩行脚1本を作り込んでから残り3本と前方マニピュレーターへ複製・配置（インスタンス→シャーシ周りへのラジアル配列）、09〜11で関節・ピストン・足先（バレル→ロッド→トラニオンピン、両方向に追従するよう設定）、12〜15で装甲プレート・ベント・配線・締結部品（蛇腹状コンジット→サービスループ）、16〜17で5段階に分けたマテリアル付けと発光部（アンバーLED、拡散レンズ→点灯処理）、18〜19でリグと歩行サイクル（アーマチュア→3DOF IKの脚→FKのマニピュレーター）、20〜21でスタジオライティングと最終カット（発光部へのブルーム→AgXカラーマネジメント→ビューティーパス）という流れ。脚は先に1本（ヒップ・フェムール・クレセント状シェルの曲面・厚み・ベベル）を作り込んだうえでシャーシ周りに複製し、ピストンは両端にトラニオンピンを持たせることでリグの動きに追従させている。リグは脚を3DOF（自由度3）のIK、マニピュレーターをFKで制御し、アニメーション前に足をIKで固定した状態でサスペンションとピストンのストロークを確認するテストを行った。歩行サイクルはパワーアップと軽いアンティシペーションから始まり対角歩行（ダイアゴナルゲイト）に入る構成で、足の滑り・貫通・不可能な関節回転・不安定な重心移動を避けるよう指示されていたという。

プロンプトの半分は「録画そのもの」に関する指示で占められている。ビューポートを映画のカメラのように扱い、カットではなく正面から側面へのオービット、カットではなく関節への寄り、ディテールを映したあとの全体への引きという動きを求め、マクロ（ロボット全体）・ミディアム（脚やセンサーヘッド）・マイクロ（ピストンやボルトなどの接合部）という3段階のスケールを一定のリズムで繰り返すよう指示している。Claudeは作業中、このビューポートカメラの移動も自分で行い、Muska氏はOBSで画面を録画したうえで、Claudeがバックグラウンドで数分間処理している待ち時間部分をカットしてタイムラプスに仕上げたとのこと。最終カットはビューポートの映像よりも落ち着いた、3/4スタジオ構図での約10秒のショットで、脚の動きがはっきり見える歩行、ゆるやかに追従して減速するカメラ、フェードなし・カメラ前での停止なしでフレームアウトするロボット、その後の空のスタジオでの短い静止というカット構成になっている。

Muska氏によれば、このメカ蜘蛛は修正なしの一発完成だったが、常にそうとは限らないという。形状によってはClaudeが苦戦することもあり、他の実験（メカ系など）では途中調整が必要だったとのこと。その場合のループは「Claudeがモデリング→人間が確認してフィードバック→Claudeが修正」で、ビルドの途中でもフィードバックが機能するとされ、例として「前脚の関節がシンプルすぎる」という指摘が挙げられている。また「建物も同じ手法で写真から再現できるか」という問いには、複雑さに依存するものの、プロンプトが詳細であれば標準的な建築なら十分機能するとMuska氏は答えている。記事末尾では、うまくいった要因として「まず2Dで探索・清書してからBlenderに渡す」「視点同士が矛盾しない1枚のコンセプトシートを用意する」「完成形だけでなく作り方そのものを指示する」「やってはいけないことも明記する（参考デザインの変更禁止、環境なし、フェードアウトやカメラ前での停止の禁止など）」「録画自体を目標の一つにする」「バックグラウンド処理の待ち時間は編集でカットする」という6点が挙げられている。

### obvpm Timeline - MiniMax-H3のクリップをタイムライン上で延長・接続・ループ編集するノード集

*公開: 2026-10-20*

[GitHub - chanon/comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline)

MiniMax-H3向けに公開された、生成済みの動画クリップをタイムライン上で並べ替え・トリミング・接続しながら、その続きや前後を生成できるComfyUIカスタムノード集。**生成系の機能**としては、クリップの続きを作る「Extend」、前に起きることを作る「Prepend」、2つのクリップの間をつなぐ区間を生成する「Bridge」（気に入らない区間の再生成にも使える）、最後のクリップを最初につなげてシームレスなループ動画を作る「Loop」、悪い部分を切り落として良い部分から続きを生成する「Extend from a cut」を備える。生成結果は隣のクリップとつなげて再生し、採用・削除・破棄を選べる「Result Preview」で確認でき、サンプリング中の途中経過もこのプレビュー上に表示される。**タイムライン機能**としては、ドラッグでのクリップ配置・並べ替え・トリミング、再生ヘッド位置での分割・カット、クイックプレビューとロスレスに近いフルプレビュー・書き出し、生成時のプロンプトやシード・設定・参照を復元する機能、同じ生成の別テイクを切り替える「Swap takes」、シーケンスをテキストとして出力する機能が用意されている。**アップスケール**はシーケンス全体を一度に潜在空間でアップスケール・リファインしつなぎ目の一貫性を保つ方式で、ウィンドウ単位の処理により長尺・高解像度でもVRAMに収まりやすい設計という。対応モデルはMiniMax-H3系で、既定では`minimax_h3_ref2va_pruned_int8_convrot.safetensors`やlightx2vのTurbo版8ステップモデル、ライブプレビュー用の`taeh3.safetensors`などを使う。生成済みクリップごとに潜在表現を`.mctx`ファイルとして保存し、延長時はそこから再開する設計のため、色の変化やちらつきが起きにくく、ピクセルの再エンコードなしに数日後・数か月後でもフルクオリティのまま続きを生成できるとされている。導入は`ComfyUI/custom_nodes`にクローンしてComfyUIを再起動するだけで追加の依存ライブラリは不要だが、動作にはComfyUI 0.35.0以降に加え、comfyui-obvpm・ComfyUI-KJNodes・オリジナル版のMiniMax-H3潜在アップスケーラー・ComfyUI-MiniMax-H3-Turbo・ComfyUI-Spectrum-MiniMax-H3・rgthree-comfyといった複数の関連ノードパックが必要になる。README内の互換性注意点として、潜在アップスケーラーの別フォーク（xmarre版の「Plus」）は同名ノードを登録するがウィジェット構成が異なるため非対応、kat3ri版の「MiniMax H3 Video Extend (Backported)」はComfyUIの中核関数を起動時に置き換える実装のため継ぎ目で色や明るさがずれる原因になるとして削除が推奨されており、pmhaidn版は中核関数をラップする方式で今のところ問題は報告されていないもののTurbo LoRAローダーを変更するため、Turboの挙動がおかしい場合は外して確認するよう案内されている。なお、紹介記事の一つでは40秒前後を超える連続延長で画質劣化や色味のずれが出ると報告されており、長尺シーケンスでは繋ぎ足すより新規生成のほうが良い結果になる場合があるとされる。ライセンスはGPL-3.0で、2026年9月21日の初版（0.1.0）から短期間で更新が重ねられ、直近のバージョンではH3 Live Previewノードの追加、Result Previewの再生バー刷新、短いテイクの延長対応、シンボリックリンク配下のフォルダ誤判定修正、延長接合部の音声ずれ修正、保存動画の色域（BT.709）修正など多数の改善が加えられている。

### ComfyUI-H3-Video-Upsampler - 潜在空間アップスケール＋ガイド付き再描画でMiniMax-H3動画を高画質化

*公開: 2026-10-07*

[GitHub - dntpi/ComfyUI-H3-Video-Upsampler](https://github.com/dntpi/ComfyUI-H3-Video-Upsampler)

MiniMax-H3で生成済みの動画クリップを高画質化するためのComfyUIカスタムノード。公式READMEの説明では「クリップを拡大したうえで、元の映像内容に沿った軽い再描画ステップ1回でディテールを復元する」仕組みとされ、2段階の処理で構成される。1段目はH3用のレイテントアップスケーラーによる潜在空間上の拡大、2段目は専用LoRA「h3upscale_v2_x2.safetensors」を使ったタイル単位のガイド付き再描画で、元のクリップの内容をガイドとして使うことで、新しいテクスチャを過剰に生成してしまうことを防ぐ設計になっている。導入手順は、本体を`ComfyUI/custom_nodes`にクローンし、レイテントアップスケーラーのモデルを`ComfyUI/models/latent_upscale_models`に、専用LoRAを`ComfyUI/models/loras`に配置してから、付属のサンプルワークフローを読み込んでクリップを選択するだけ。主なパラメータは、出力サイズをアスペクト比を保ったまま指定する`megapixels`、再描画の強度を決める`denoise`（テストされた推奨値は0.1）、ガイド用LoRAを指定する`lora`、VRAM消費量を調整する`tile_tokens`、プロンプトを指定する`prompt`（既定値はLoRAの学習時キャプション）の5つ。動作にはMiniMax-H3対応のComfyUI環境と関連モデルが必要で、通常のDiffusion Model Loaderでの読み込みを前提としている。オーディオVAEを併用することで音声もガイドに含めた処理が可能で、フレーム数や解像度が異なるクリップにも自動パディングで対応する。ライセンスはMIT。2026年10月6日付けで最初のリリース「0.1.0」が公開されたばかりの新しいツールで、MiniMax-H3向けには潜在空間のままアップスケールする手法がいくつか登場しているが、本ツールは「アップスケール後にガイド付きで再描画して仕上げる」工程までを一体化している点が特徴。

### MiniMax-H3 RefMod - 学習不要の参照アダプターと2パス方式のレイテントアップスケールを組み合わせたワークフロー

*公開: 2026-10-05*

[Civitai - MiniMax-H3 RefMod: Reference + 2-Pass Latent Upscale Workflow](https://civitai.com/models/2980016/minimax-h3-refmod-reference-2-pass-latent-upscale-workflow) | [GitHub - shingo257/comfyui-minimaxh3mod](https://github.com/shingo257/comfyui-minimaxh3mod)

MiniMax-H3向けに公開されたワークフローで、「RefMod」と呼ばれる参照アダプター技術と、潜在空間でのレイテントアップスケールを2パス構成で行う手法を組み合わせている。**RefMod**は、顔の特徴やキャラクターの一貫性を保つための条件付けレベルのアダプターで、毎回参照画像・動画をVAEエンコードし直す従来のRef2VAワークフローとは異なり、参照素材を一度だけ小さな`.safetensors`ファイル（1〜1.6MB程度）へ圧縮しておき、必要なときにLoRAのように読み込んで使う仕組み。学習は一切不要で、顔の再現性・体の構造の一貫性・複数キャラクターへの対応を、都度のVAEエンコード処理やプロンプト記法の制約なしに実現できるとされる。ComfyUI側は`ComfyUI-MiniMaxH3Mod`というオープンソースのノードパック（MITライセンス）が担い、画像・動画を`.safetensors`へ変換する「Extract H3 RefMod」、複数のアダプターを強度調整付きで読み込む「Load H3 RefMods」、条件付けへ注入する「Apply H3 RefMod」という3種のノードで構成される。参照素材を重ねて使いトークン上限を超える場合は、処理を損失の少ない順に2つの軽量なパスへ分割し、まず近似した重複フレームを間引いてから、残ったフレームを上限に収まるよう再サンプリングする仕組みも備える。このRefModによる参照条件付けに、生成後の仕上げとして潜在表現のまま解像度を引き上げる2パス方式のレイテントアップスケールを組み合わせたのが、このCivitaiワークフローの全体構成となっている。この2パス方式は、いわばStable Diffusionの「Hires.fix」を動画の潜在空間へ移植したような仕組みで、Stage 1では低めの解像度でシーンと動きの構造を作り込み、ノイズがゼロになるまで完全にサンプリングを実行する（予算配分はここでは少なめ）。続く学習済みのレイテントアップスケーラーが、完全にデノイズされたクリーンな潜在表現のまま空間次元を2倍に引き上げる。MiniMax-H3のVAEは約5Bパラメータと重いため、「デコード→ピクセル単位でリサイズ→再エンコード」という高コストな往復処理を避け、潜在空間のまま処理を完結させるのが狙い。最後のStage 2では、アップスケール後の潜在表現に少量のノイズを戻し、短い低シグマのスケジュールで再度サンプリングしてディテールを仕上げる（予算配分はこちらに多め）。一部のワークフローではこの2パス構成に「BUNNYH3」という名前が付けられていることもある。

### Veda Sparse Attention - MiniMax-H3のアテンション計算を90%スキップして高速化

*公開: 2026-10-05*

[GitHub - veda-sparse/Veda-on-ComfyUI](https://github.com/veda-sparse/Veda-on-ComfyUI)

MiniMax-H3向けに公開された、学習済みのスパースアテンション機構をComfyUIに統合するカスタムノード。フルモデルから蒸留した軽量な予測器を使ってアテンション計算のうち重要な上位10%だけを特定し、残り約90%の計算をスキップすることで高速化を図る仕組み。対応するのはComfyUIのネイティブMiniMax-H3実装におけるT2VA（テキストから動画）・FL2VA（最初と最後のフレーム指定）・R2VA（参照素材からの動画）の各モードで、既存のH3ワークフローに組み込む場合は、モデルローダーとLoRAローダーの後、ガイダーやサンプラーの直前に「Veda Sparse Attention (MiniMax H3)」ノードを挿入するだけでよい。性能面では、エンドツーエンドで約2.9倍、アテンション計算単体では約7.1倍の高速化を確認しており、RTX 5070での実測では8ステップの生成がComfyUI標準の342秒から130秒まで短縮されたという。既存のLoRAやチェックポイントともプラグアンドプレイで組み合わせられ、GPU上で対応可否を自動検証し、非対応の場合は標準のアテンション機構に自動フォールバックする設計。追加の依存関係インストールは不要（Triton/MLXが同梱）。対応ハードウェアはNVIDIA GPUがSM80以上（RTX 30シリーズ以降）、Apple Silicon（M3 Proで動作確認済み）。導入はComfyUI Managerで「Veda」を検索するか、ワークフローブラウザの専用テンプレートから利用できる。なお、WAN系モデルへの対応は今後の計画段階で、現時点ではMiniMax-H3に特化している。

### MiniMax H3 プロンプト共有 - 水墨×五行エネルギーの「武器なし」格闘ヒロインアクション

*公開: 2026-09-29*

澜森（@lansenai）氏のプロンプト

MiniMax-H3向けに公開された、参考画像の人物を唯一の主人公として使う長尺プロンプトの実例。実体武器を全編禁止し、すべての能力を掌・指・拳・肘・脚・地面踏み・身体回転・空間操作・五行エネルギーだけで表現するという設計が特徴で、人物の設定は「若い女性、黒灰色の乱れたショートヘア、髪が部分的に目を覆う、米灰色のゆったりした機能性アウター、黒褐色の破壊感のあるロングスカート／多層スカート裾、厚底機能性シューズ、細身で華奢でやや少年っぽい体型比率、静かで冷淡で疎遠な気質」と細かく固定し、服装・髪型の変更や突然の鎧の出現、筋肉化・セクシー化改造を禁止している。人物自身の動作は終始「軽く、静かで、抑制されていて、いくらか無頓着」に保ちつつ、極めて小さな動作一つひとつが身体のスケールをはるかに超えたエネルギー反応を引き起こす、という強いコントラストを狙っている。

**世界と美術**は、巨大で空旷で極めてミニマルな灰白の空間を舞台にし、薄灰青の空と遠くの霧がほぼ一体化した、地平線まで延びる淡色の石質／コンクリート地面を基調とする。空間内には薄霧・微小な塵埃・地面の破片・風に巻き上げられた布の残骸・少量の破壊された石柱／石板のみをスキル破壊対象として配置し、画面全体は灰白・黒・墨金の三色体系でまとめる。主人公自体は写実的な二次元映画質感を保ちながら、スキル発動の瞬間だけ霧山五行式の手描き水墨感・飛白筆触・泼墨・乾筆・宣紙の滲み・アニメーション衝撃フレームを明確に重ねる、という描写方針。

**統一特効言語**として、主人公専属のエネルギーは「墨金飛白」（黒墨を主体、暗金をエネルギーコアとする）に統一。移動のたびに黒い飛白筆触・極細の金色亀裂・半透明の水霧粒子テールを伴わせ、高速動作時は安っぽい残像の代わりに粗野な乾筆飛白・水墨速度線・風に裂かれた墨跡として引き伸ばす。手のひらに力を溜める際も通常の光球ではなく、掌の周囲に墨点・金色の細線・液状水滴・宣紙のにじみテクスチャー・環状気流を大量に浮遊させてから突然収束させる、という一貫したビジュアル語彙を定義している。

**全編の撮影ルール**では、キャラクターを正面から普通に撮るゲームスキル演出のような画は避け、超低機位・側後方追跡・地面貼り付けの高速移動・45度斜め側面構図・環回り撮影・FPV高速挿入・プッシュプルズーム・Whip Pan・Orbit・Rack Focus・極近景から極広角への瞬間切り替え・墨跡や水霧をレンズが通過するカットを多用する。人物はほぼ常に横顔・背中・3/4側身で写し、理由なく正面でポーズを取らせることを禁止している。動的表現としては全編に強い動的ブラーと水墨速度線、そしてTime Ramp（高速100%→250%→瞬間30%→再爆発300%といった変化）を組み合わせ、攻撃が命中する瞬間にはフレーム抜き・静止・水墨衝撃フレームを挟んでから即座に高速運動へ戻す。

0〜30秒の構成は7つのスキルと究極能力からなる。**スキル01「墨歩」（0〜2.5秒）**は、右後側極低機位24mm広角から始まり、少女が一歩踏み出した瞬間に黒白水墨衝撃フレームとフレーム抜きが入り、地面に爆発ではなく黒墨の輪が高速で拡散、その後身体が黒墨飛白の筆触そのものへ引き伸ばされて左→右→空中と三次折線で高速移動する。**スキル02「水鏡折空」（2.5〜6秒）**は、Time Rampを300%から25%へ落として髪やスカート裾が慣性で揺れ続ける中、右手を上げると水球の代わりに十数層の極薄透明水幕が浮遊し、握ると全水幕が折り畳まれて前方の石柱へ着弾、重衝突表現（水墨放射衝撃フレーム・0.1秒フレーム抜き・中心ネガフィルム・三層の泼墨爆発）とともに石柱が細かい石屑に圧縮されて水流に巻き取られる。**スキル03「墨掌」（6〜9秒）**は、掌前の空気が一点に塌縮して極小の墨核を作り、指を弾くとそれが爆発して飛白筆触・空気圧縮・水霧・泼墨からなる無形の墨金掌圧となり、遠方の地面に命中して大きな円形の凹陥を作る（炎や通常の爆発は一切なし）。**スキル04「流墨回身」（9〜12.5秒）**は、前技の反動でほぼ倒れかけた体勢から地面に足を点いて回転し、スカート裾が黒墨飛白とほぼ融合しながら軽い横払い蹴りを放つと、脚が通過した空間位置に半透明の墨金空間切面が発生し、0.3秒遅れて遠くの石柱が静かにずれ割れて滑落する。**スキル05「水墨墜」（12.5〜16秒）**は、回転の勢いのまま跳躍し、水滴が重力に逆らって浮かぶ中、最高点でTime Rampを15%まで落として手を軽く握ると地面全体が巨大な塌陥を起こし、暗金の環状亀裂から黒墨が噴き出す円形水墨山水式の衝撃構造ができる。**スキル06「墨蓮」（16〜20秒）**は、着地直前に浮遊停止してOrbit撮影270度、目も上げない静けさの中で水霧・黒墨飛白・暗金細線・巨大な墨跡蓮弁の4層が順に彼女を取り囲んで形成され、花弁が開くたびに周囲の瓦礫が軽い空間衝撃で浮遊する。**スキル07「五行乱流」（20〜23.5秒）**は全編最速のパートで、地面踏み→跳躍→空中転身→壁蹴り→反蹴り→再降下という連続動作の各段階で水（透明水流）・木（抽象的な枝状の飛白線）・火（金色に灼熱した墨跡）・金（暗金の幾何学的亀裂線）・土（灰白の石屑と黒墨の高速回転）と属性を切り替えつつ、常に水墨アニメーションとしての統一感を保ち、色とりどりのゲームエフェクトには決して変質させない。

**究極能力「墨界・天地倒懸」（23.5〜30秒）**では、着地寸前で全環境音・全浮遊物・全墨跡が静止し、Time Rampを300%から0%まで落としてから指を一本立てて下方へ一点すると、全画面水墨衝撃フレーム＋0.15秒フレーム抜き静止、全画面ネガフィルムと白閃、レンズの放射状振動と中心の魚眼歪曲という最高等級の演出が発動。足元に黒墨衝撃波・透明水波・暗金エネルギー環の三重リングが広がって融合し、巨大な「墨金環形衝撃波」となって世界へ拡散、数百メートル範囲の地面が破壊ではなく巨大な中国山水画そのものへと変わる。その後すべてのエネルギーが少女の身体へ逆流して環境が静まり、オープニングと呼応する低いアングルへ戻って、彼女は何事もなかったかのように歩き続け、靴の後方にだけ細い黒墨の跡が残る、という締めくくり。

**衝突エフェクトのルール**も三段階で統一されている。軽衝突は黒白水墨衝撃フレーム＋0.05秒フレーム抜き＋部分ネガフィルム＋レンズ軸方向の微振動＋墨点／水霧／金色粒子の飛沫。重衝突は水墨放射衝撃フレーム＋0.1秒フレーム抜き＋中心ネガフィルム＋レンズの急沈と瞬間振動・リバウンド＋三層の泼墨爆発＋衝突中心へ集まる水墨速度線。大招（究極技）発動時は全画面水墨衝撃フレーム＋0.15秒フレーム抜き静止＋全画面ネガフィルム＋白閃＋放射状の激しい振動＋中心の魚眼歪曲＋黒墨／水／暗金の三層環形衝撃波＋画面四周へ裂けるように広がる巨大な飛白筆触、という構成。全編を通して実体兵刃は一切登場しない。

### MiniMax H3 アニメ系動画のボケ対策まとめ

*公開: 2026-09-29*

[GitHub - Larryvrh/ComfyUI-MiniMax-H3-Turbo](https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo) | [Hugging Face - larryvrh/MiniMax-H3-Turbo-Lora（本家）](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora) | [Hugging Face - PulpCut/MiniMax-H3-Ref2VA-Turbo-INT8-ConvRot](https://huggingface.co/PulpCut/MiniMax-H3-Ref2VA-Turbo-INT8-ConvRot) | [Discussion: pruned INT8での劣化報告](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/discussions/20) | [Hugging Face - Alberto454/MiniMax-H3-Turbo-Lora-ComfyUI](https://huggingface.co/Alberto454/MiniMax-H3-Turbo-Lora-ComfyUI) | [GitHub - xmarre/Comfyui_Minimax_h3_latent_Upscaler-Plus](https://github.com/xmarre/Comfyui_Minimax_h3_latent_Upscaler-Plus) | [Discussion: アップスケールより再生成を推す意見](https://huggingface.co/Comfy-Org/MiniMax-H3/discussions/30)

MiniMax-H3でアニメ調の動画を生成する際、pruned INT8 ConvRot版＋Turbo LoRAという構成（H3単体で完結させる前提）で起きやすい「ボケ」対策をまとめた実践メモ。**原因**は、pruned版がモデル内部のAdaLN部分の形状を通常版から変えてしまっているため、Turbo LoRAの一部が効かなくなる点にある。これにより4ステップ蒸留の効果が落ち、ボケやゴーストが出やすくなる（既知の問題とのこと）。

**LoRAの読み込み**については、larryvrh製の「ComfyUI-MiniMax-H3-Turbo」Turboノード経由で読み込むのが基本で、このノードはpruned_int8を自動検出し、抜け落ちる時間条件を実行時に補ってくれる。LoRA自体は通常版の`minimax_h3_turbo_4step_ema_ckpt850.safetensors`を使い（Turboノード使用時はpruned変換版は不要）、初期のEMA版やckpt500など古いバージョンは避ける。標準ローダー＋変換版を使わざるを得ない場合は`v4_step600_ema_pruned`を試すとよいとのこと。

**ノード設定**は、`low_vram`はOFF（ONのままだと量子化モデルの出力が柔らかくなる）、スケジューラーは`simple`、ステップ数は8（pruned版で4ステップにすると甘くなりやすい）、キャッシュ系ノードは外す（4〜8ステップという短いステップ数では効果がなく、むしろ画質を落とす）という4点。

**LoRA強度**は、ぼやけ・にじみ・ゴーストが出る場合は1.05〜1.2へ上げ、逆にザラつき・粒状ノイズ・テカりが出る場合は0.8〜0.95へ下げる。1.0を基準に0.05刻みで、同じシード・同じプロンプトで比較するのがコツ。ボケとザラつきが両方出てしまう場合は、強度ではなくステップ数の方を疑うべきとのこと。

**高解像度化**については2つのアプローチが紹介されている。1つは低解像度でプロンプトや動きを確認してから、良ければ同じシードのまま目標解像度で生成し直す方法で、再エンコードによる劣化が入らないぶん線が一番きれいに残る。もう1つは時間短縮を狙う場合の「H3 Latent Upscaler」＋H3自身による低denoise値でのリファインで、同じH3モデルで描き直すため画風がブレにくいという利点がある。なお、標準の`LatentUpscaleBy`はH3の音声一体型latentに対しては正しく動かないため、H3専用のアップスケールノードを使う必要がある点に注意。

**プロンプト**の工夫としては、線と塗りの質を明示する（例: clean line art, crisp outlines, cel shading）ことが有効とされている。比較用の基準設定としては、LoRAはTurboノード経由のema_ckpt850、low_vram OFF、強度1.1、ステップ8、スケジューラーsimple、後段処理なし、という組み合わせが挙げられている。

### ComfyUI Prompt Studio - 動画・画像・音声をまたいだマルチモーダルなプロンプト作成ワークスペース

*公開: 2026-09-29*

[GitHub - tngklp/ComfyUI-Prompt-Studio](https://github.com/tngklp/ComfyUI-Prompt-Studio)

ComfyUI向けに作られた、複数モデル・複数モダリティをまたいで使えるプロンプト作成ツール。対応する生成対象は幅広く、動画はMiniMax H3（複数モードに対応）、画像はQwen Image 2.1・Krea 2・Anima、音声はMiniMax Music 3をカバーしている。使い方は、作りたい対象と生成モードを選び、参考にしたい画像（最大9枚）・動画（最大3本）・音声ファイルを追加した上で、作りたいものの方向性を示す「クリエイティブブリーフ」を書くと、そこからプロンプトを自動生成し、必要に応じて編集してコピーするという流れ。参照メディアには画像のトリミングやビデオからのフレーム抽出といった簡単な編集機能も付属する。プロンプト生成にはローカルLLM・API経由のLLMいずれも利用可能で、ビジョンモデルを使わずテキストだけでプロンプトを組み立てる「Media-blind mode」も用意されている。ComfyUI Manager経由でのインストールに加え、Windows向けスタンドアロン版やLinux向けランチャーも提供されており、ComfyUIの外でも単体ツールとして利用できる。

### MiniMax H3のVideo VAEをComfyUIで最大2倍高速化 - 技術解説と実測値

*公開: 2026-09-29*

[ComfyUI Blog - Making the MiniMax H3 Video VAE 2x Faster](https://blog.comfy.org/p/making-the-minimax-h3-video-vae-2x)

ComfyUI公式ブログに、Jukka Seppänen名義（Kijai氏の本名とのこと）でMiniMax-H3のVideo VAEを高速化した際の技術詳細が投稿された（2026年9月23日付）。成果としては、エンコードが最大約2.2倍、デコードが約1.4〜2.7倍高速化しており、1344×768・129フレームのエンコード＋デコードの往復処理が24.3秒から12.7秒まで短縮されたという。主な最適化ポイントは3つ。1つ目は「**融合エンコーダカーネル**」（デフォルトで有効）で、従来は畳み込みの合間にフレームごとの正規化・活性化関数・エッジのパディングを、数百MB単位のデータに対してそれぞれ別のパスとして実行していたが、これを次の畳み込みが必要とするメモリレイアウトへ直接書き込む1回のパスにまとめることで、出力結果を変えずに約1.5倍高速化した。2つ目は「**`--fast fp16_accumulation`に対応した畳み込み**」で、PyTorchの畳み込み処理はNVIDIAのcuDNNに投げられる仕組み上、これまでこのフラグは行列積にしか効かずエンコーダには何の恩恵もなかったが、独自実装の畳み込みではFP16累算に対応し、バイアスとスキップ接続もその中に畳み込むことで、エンコーダを約2.2倍まで高速化した。3つ目は「**INT8デコーダ**」で、int8版のVAEファイルではデコーダの重みが8bit化されており、正規化・活性化関数・スキップ接続を行列積の中に折り込むことで中間結果がメモリに出ないようにし、アテンションも8bitで計算することで、従来のint8 VAEと比べてさらに1.4倍高速化している。原文では`--fast fp16_accumulation`の効果について「FP16累算が倍速で動作するコンシューマー向けカード（consumer cards）で効く」とだけ書かれており、具体的にどのRTX世代が該当するかまでは明記されていない。実測値（RTX 5090、1344×768・129フレーム）では、デフォルトVAEのエンコードが17.5秒→11.7秒（1.5倍）、`--fast fp16_accumulation`併用で17.6秒→8.1秒（2.2倍）、デコードはデフォルトVAEが12.2秒→10.7秒（1.1倍）、同フラグ併用で10.2秒→8.2秒（1.5倍）、int8 VAEのデコードは6.7秒→4.6秒（2.7倍）という結果。品質面では、int8デコーダの再構成精度が67.7dB PSNR、高速化後のエンコーダが約68dB PSNRで、これはVAE自体が実写映像を再構成する際の精度（約38dB）と比べて誤差の影響がほぼ無視できるレベルとのこと。エンコード処理自体はint8 VAE使用時でもfp16のまま行われ、融合カーネルは計算順序を変えるだけの完全に無損失な最適化と説明されている。導入手順は、ComfyUIをv0.36.0以降に更新し、高速なエンコード・デコードを使うには起動時に`--fast fp16_accumulation`を付与、公式テンプレートライブラリで配布されているMiniMax H3のI2V/R2V/T2V向けワークフローを利用し、最速のデコードにはint8版のMiniMax-H3 VAEファイル（標準版とそのまま差し替え可能）を読み込む、という流れ。

### ComfyUI-Hyperflow - コア改造なしで導入できる8ステップLoRA「HyperFlow」

*公開: 2026-09-19*

[GitHub - Saganaki22/ComfyUI-Hyperflow](https://github.com/Saganaki22/ComfyUI-Hyperflow)

Video Rebirthが開発した8ステップ蒸留LoRA「HyperFlow」を、MiniMax-H3（動画・音声対応）向けにComfyUIで使えるようにしたノードパッケージ。ランク256・bf16形式のLoRAに加えて、時刻`t`と参照点`r`の両方を条件として使う「二重時間条件付け `(t, r)`」という仕組みを実装しているのが技術的な特徴。ComfyUI標準の重みアダプタ機構をそのまま活用しており、開発者は「ComfyUIのコアファイルは一切改造せず、専用サンプラーも不要」と明言している。LoRAの適用方法は2種類選べ、実行時にその場で適用する`bypass`（デフォルト）と、あらかじめ重みに統合しておく`merge`（VRAM効率重視）を切り替えられる。量子化済みモデルやモデルオフロードとの併用にも対応。ノードの接続フローは「Load Diffusion Model (MiniMax-H3) → ApplyHyperFlow → SamplerCustomAdvanced」というシンプルな3段構成で、`ApplyHyperFlow`ノードが学習済みの9段階シグマグリッドを出力し、そのままサンプラーに渡す形になっている。導入は`custom_nodes`にクローンし、Hugging Faceから3.6〜3.7GBの重みファイルをダウンロードしてComfyUIを再起動するだけ。

### h3-game-sprites - AI生成動画を昔ながらの2Dゲームスプライトシートに変換するエージェントスキル

*公開: 2026-09-15*

[GitHub - gary149/h3-game-sprites](https://github.com/gary149/h3-game-sprites)

動画生成AIで作った映像を、レトロな2Dゲーム用のスプライトシートに変換するエージェントスキル。1992年の格闘ゲーム「モータルコンバット」が実写俳優をデジタル化してキャラクターを作っていた手法を、動画生成モデル（H3など）で再現するというコンセプト。処理パイプラインは、動画からのフレーム抽出とクロマキー合成、キーフレームの自動選択、スプライトアトラス（複数フレームを1枚にまとめた画像）の生成という流れ。技術的な工夫として、キャラクターが必ず元の基準姿勢に戻るようにする「idle pin」機能、足の位置がフレームごとにずれていく「フットドリフト」を防ぐ処理、動きの弧の長さに基づいてキーフレームを選ぶ仕組み、歩行アニメーションが違和感なくループする「シームレスなウォークサイクル」の検出などを備える。必要環境はffmpegとPython 3（Pillow・numpy）に加えて、動画生成モデルと画像生成モデルそれぞれのAPIやローカル実行環境。付属スクリプトは、キャラクターの静止画を生成する`gen_still.py`、動画からスプライトを切り出す`sprite_cut.py`、フレームをアトラス化する`build_atlas.py`の3本立てで、8種類のアニメーションを揃えても約5ドル程度のコストで済むという。

### ComfyUI_toyxyz_test_nodes - MiniMax H3のカメラ・プロンプト作成からポーズ編集まで詰め込んだ雑多ノード集

*公開: 2026-09-15*

[GitHub - toyxyz/ComfyUI_toyxyz_test_nodes](https://github.com/toyxyz/ComfyUI_toyxyz_test_nodes)

開発者が日常的に使っているノードを集めた、ComfyUI向けの雑多なカスタムノード集。MiniMax-H3関連では、ショットやムーブ単位のタイムラインからオーディオビジュアル向けのプロンプトを組み立てる「Minimax H3 prompter」と、3Dのカメラ・キーフレームエディタで参考動画や手続き的なカメラプロンプトを作成する「minimax h3 camera」の2種類を収録（以前紹介した2D主体のCivitai版「MiniMax H3 Camera Control」とは別のツールで、こちらは3D空間でのキーフレーム編集を軸にしている）。このほか、領域マスクの生成（Visual area mask・Draw area mask）、深度画像の法線マップ変換、ノイズ除去といった画像処理系のノード、OpenPoseの各部位を個別に修正できる「Openpose Editor」と2つのポーズ間を補間する「Pose Interpolation」、SD 1.5・SDXL・Fluxなど複数モデルに対応する領域別プロンプティング用の「ComfyCouple Region/Mask」、リアルタイムでWebカメラ映像を取り込むWebcamアプリ、指定フォルダへ画像を保存する「Save image to path」、3Dモデル形式でエクスポートする「Export GLB」など、テーマを問わず幅広い実用ノードが並ぶ。導入は`custom_nodes`にクローンし、Webカメラ機能を使う場合は`CaptureCam`フォルダ内のセットアップスクリプトを実行する。GPLv3ライセンスで公開。

### MiniMax-H3 Fun ControlNet Union - Canny/Depth/HED/MLSD/Poseを1本でこなす公式ControlNet

*公開: 2026-09-15*

[Hugging Face - Comfy-Org/MiniMax-H3 (model_patches)](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/model_patches)

Alibaba PAIが公開した、MiniMax-H3向けのControlNet-Union「MiniMax-H3-Fun-Controlnet-Union」を、ComfyUIのネイティブノードでそのまま使えるよう再パッケージ・量子化したパッチファイル（`minimax_h3_fun_controlnet_union_pruned_int8_convrot.safetensors`）。約6.8GBの単一チェックポイントだけで、Canny・Depth・HED・MLSD・Poseという5種類の制御用動画による条件付けと、マスクを使った動画インペイントの両方に対応しており、条件の種類ごとにチェックポイントを切り替える必要がないのが特徴。中身は制御用のブランチのみを持つ構成で、制御用の射影層と5つの制御ブロックを、手元にある通常のMiniMax-H3トランスフォーマーの上に重ねて読み込む形で動作し、fl2va・ref2va両方のトランスフォーマーファイルで利用できる。ComfyUI側もチェックポイントの読み込みから、動画・インペイント条件付け、制御ストリームの実行、ノード統合まで一通りサポートしており、利用にはComfyUI 0.35.0以降が必要。

### MiniMax H3 Camera Control - カメラワークをドラッグ操作でプロンプト化するビジュアルエディタ

*公開: 2026-09-13*

[Civitai - Minimax H3 Camera Control](https://civitai.com/models/2928691/minimax-h3-camera-control)

MiniMax-H3向けにComfyUI内で使える、カメラワークをビジュアルに編集できるツール。名前から連想される、以前紹介したCrossView-WarpのIC-LoRAのように潜在表現を直接操作する幾何学的なカメラアダプターとは異なり、**カメラの動きをドラッグ操作で組み立て、それを説明するプロンプト文をノードが自動生成する**という仕組みである点に注意が必要。そのため、生成されたプロンプトが実際の生成結果に反映されるかはH3側の解釈次第で、角度・タイミング・スケール感が意図通りにならないこともあるとされている。操作方法は、プレビュー上の紫色のカメラアイコンをドラッグして軌道を作り、マウスホイールで距離を変更、背景をドラッグするとプレビューの見え方だけを回転できるといった直感的なUIになっている。オービット（周回）・上昇・下降・接近・離脱・静止といったプリセットも用意されており、キーフレーム間の動きをなめらかに補間する「スムーズモーション」、区間ごとの直線的な動きを保つ「リニアモーション」、キーフレーム間の平均速度をそろえる「タイミング再配分」といったオプションを選べる。

### ComfyUI-MiniMaxH3-PrefixStream - ギャラリー管理とマスク保護で長尺動画を段階生成

*公開: 2026-09-10*

[GitHub - knoic/ComfyUI-MiniMaxH3-PrefixStream](https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream)

MiniMax-H3で長時間の動画を作るためのComfyUIノードスイート。短いセグメントを段階的に生成し、直前のセグメントを次の生成の文脈として再利用していく方式で、重複部分の自動トリムと音声同期の維持にも対応する。技術面での特徴は「**Native Masked AV**」と呼ばれる仕組みで、ComfyUI標準のマスク機能をそのまま使って前セグメントの映像・音声コンテキストを保護する形を取っており、独自のマスク実装を持ち込まない「低侵襲的な設計」を掲げている。既存のH3ワークフローを大きく作り替えず、続き書き用のノードを追加するだけで導入できる点も同様の思想によるもの。生成済みのセグメントはギャラリー形式で一覧表示され、評点やタグを付けてフィルタリングしながら、履歴の中から任意のショットを選んでそこから続きを生成し直せる。インストールは`custom_nodes`にクローンして`requirements.txt`をインストールするだけで、再起動後は`MiniMaxH3/PrefixStream`カテゴリにノードが追加される。MITライセンスで公開。

### MiniMax H3 Max Director - 最長2分の文脈継続で「終わらない配信」を可能にするモード

*公開: 2026-09-10*

[fal - MiniMax H3 Max Director](https://fal.ai/models/minimax/h3-max/director)

fal.ai独自の派生モデル「H3 Max」に搭載された、自己回帰（オートリグレッシブ）方式の生成モード。ベースとなる「H3 Max」自体は、fal Researchがオープンウェイトの MiniMax-H3 をポストトレーニングし、fal の推論チームが速度重視でチューニングしたモデルで、5秒の動画を3秒未満で生成でき、公式のMiniMax-H3エンドポイント比で約35倍のスループットを実現しているという。fal独自の品質評価（人間による選好評価）では、総合品質・プロンプト理解・美観のいずれでも主要な動画生成モデル中トップにランクされているとのこと。今回紹介する「**Director**」モードは、このH3 Maxに最長2分間の文脈（コンテキスト）継続機能を追加した自己回帰版で、5秒や10秒単位で毎回ゼロから生成し直すのではなく、キャラクター・場所・シーンの詳細を連続する生成をまたいで維持できるのが特徴。実際に、観客からのプロンプトを受けてリアルタイムに展開する「終わらないサインフェルド」風のライブ配信で、盗まれたスープのレシピ本を巡る話が続く間もジェリーやクレイマー、ダイナーのセットが一貫して認識できる状態を保てたと報告されている。このDirector層はfal独自のエンジニアリングであり、MiniMax本家のオープンウェイト公開には含まれない、fal専有の機能として位置付けられている。対応解像度は480p・768pで、H3 Max本体が対応する2K出力はDirectorにはまだ来ていない。fal経由では1日5回まで15秒・768p生成を無料で試せる枠が用意されている。

### ComfyUI-MiniMax-H3-W4A4-VSA - RTX 4070狙い撃ちのW4A4量子化＋疎注意で高速化

*公開: 2026-09-10*

[GitHub - sepiablue-ai/ComfyUI-MiniMax-H3-W4A4-VSA](https://github.com/sepiablue-ai/ComfyUI-MiniMax-H3-W4A4-VSA)

MiniMax-H3の**Ref2VA**（参照素材からの動画生成）を、RTX 4070 12GBというミドルクラスGPUに絞ってピンポイントで高速化するComfyUIカスタムノード群。FC1層を重み・活性化とも4bitまで落とす**W4A4量子化**（Plain ConvRot方式）に加え、事前変換済みのINT8ゲートと固定的なpadding判定結果をキャッシュしておく「ストリーミングVSA（疎アテンション）」を組み合わせている。中心となるのは、50層分のFC1 W4A4シャードを元のINT8モデルに重ねる`H3V2PreconvertedLoader`と、CPU常駐のゲートから現在処理中のブロック分だけをGPUへ転送する`H3V2StreamingVSAPatch`の2コンポーネント。開発元の計測（832×1408解像度・124フレーム・4ステップ）では、総実行時間149.7秒（定常時22.59秒/ステップ）を記録し、従来のINT8方式より約11%、実行時変換方式より約30%高速だったという。導入は、①カスタムノードと`ComfyUI-KJNodes`・`ComfyUI-MiniMax-H3-MotionCache-FastVAE`という2つの外部ノードのインストール、②指定された拡散モデル・VSA Gate・テキストエンコーダ・映像/音声VAEの各ファイルを配置、③約5.8GBのキャッシュを生成する`convert.py`を一度だけ実行、④付属のワークフローJSONを読み込んで実行、という4段階。**注意点として、対応するのはSM8x世代（Ampere/Ada）のみでHopper/Blackwellは未対応**なうえ、検証環境ではRTX 4070の12GB VRAMに加えてシステムRAM 49GB＋16GiBのステージング領域を使っており、**12GB VRAMだけでは動作しない**。追加のLoRAやモデル編集との併用は未検証で、モデルやゲートを変更した場合はキャッシュの作り直しが必須。GPL-3.0ライセンスで公開。

### ComfyUI-Minimax-H3-Extender - 短い動画クリップを継ぎ目なく延長するノード

*公開: 2026-09-08*

[GitHub - pmhaidn/ComfyUI-Minimax-H3-Extender](https://github.com/pmhaidn/ComfyUI-Minimax-H3-Extender)

MiniMax-H3を使った動画生成を、既存の短いクリップから新しいフレームを生成する形で延長できるようにするComfyUIカスタムノード。前のクリップが持つ運動情報を引き継いで新しいフレームを生成するため、継ぎ目のスムーズな長尺動画を作りやすい。音声面では、前のクリップの音声とタイムラインを同期させたまま続きを生成でき、自動的なオーディオリサンプリングも備えているため、延長のたびに音声がズレていく問題を防止する。画質面でも、光流（オプティカルフロー）ベースの処理でフレーム間のちらつきを抑え、色補正機能で継ぎ目の明るさの変化を自然になじませる工夫がある。動作モードは、潜在表現のまま処理を継続する「潜在空間継続」と、外部の動画ファイルを読み込んで延長する「外部ビデオファイル」の2種類のワークフロー例が付属。インストールはComfyUI Manager経由のワンクリック、Comfy CLI、手動でのGitクローンの3通りに対応する。GPLv3ライセンスで公開。

### MiniMax H3 プロンプト共有 - アニメ風ファッションフィルム×ダンスの実例

*公開: 2026-09-08*

[X (@aimikoda)](https://x.com/aimikoda?s=11)

X上でMiniMax H3向けのプロンプトを共有しているaimikoda氏の投稿より。アニメ調のダンスファッションフィルムを15秒で生成するためのプロンプトで、アニメのミュージックビデオやオープニング・エンディング映像などにキャラクターを差し替えて流用できる、実践的なテンプレートとして紹介されている。以下、投稿されたプロンプト原文（英語）をそのまま掲載する。

15-second experimental anime fashion film. Use @[character reference] for the character's exact identity, outfit and rendering style. A pristine, uniform lemon-yellow cyclorama with a seamless matte floor. Flat, clean yellow throughout, free of grain, gradients and set dressing. 16:9. No text or logos.

The character performs one fast, unconventional dance phrase: ankles weave while the torso stays suspended, a wrist flick ripples through both elbows into a chest pop, knees fold into a low corkscrew pivot, then a heel swivel unwinds the body into an off-balance editorial pose. Continue through asymmetric shoulder rolls, angular arm threading around the face and a sideways glide with the head counter-rotating toward the lens. Every sharp lock immediately releases into another surprising movement. Convincing weight, precise foot contact and expressive follow-through.

Electric cyan and hot pink dominate the motion effects. Bold, opaque silhouette afterimages peel away from opposite sides of the body, replay the previous gesture a fraction late and slam back into alignment on each pose. Arm sweeps stretch them into broad curved ribbons; crossing steps weave pink and cyan trails around the ankles; rapid turns fan out overlapping screen-print impressions. At the strongest accents, oversized cyan and pink cutouts of the current pose slide across the foreground, briefly masking the lens. Keep the real character crisp and recognizable, with clean yellow visible between effect bursts.

The camera dances in counterpoint: skim backward at ankle height through advancing footwork, whip upward around an outstretched wrist into an extreme face close-up, then use the passing forearm to cut into a rotating overhead view of the low pivot. Dive to a tilted low-angle full-body composition as the character rises. Orbit opposite the sideways glide, exaggerating hands and feet near the wide lens. Accelerate between compositions and brake hard on pose locks.

Finish with a sudden forward lean toward the lens while enormous pink and cyan echoes continue leaning farther, sweeping past both sides of the camera. Snap wide: the character lands a final asymmetric pose as the colored echoes collapse precisely into the silhouette. Hard cut to black.

170 BPM broken beat, syncopated accents, fluid animation and razor-fast camera transitions. No slow motion or prolonged holds.

上記のように、被写体の指定（`@[character reference]`部分）・背景・ダンスの振り付け・モーションエフェクトの配色・カメラワーク・BPMやカット割りのテンポ感まで、要素ごとに段落を分けて細かく指定しているのが特徴。キャラクター参照部分だけ差し替えれば、同じ演出パターンを別のキャラクターにも流用できる構成になっている。

### MiniMax-H3-Semantic-Bridge - 他モデルの意味理解をMiniMax-H3に「橋渡し」するアダプター

*公開: 2026-09-07*

[Hugging Face - speach1sdef178/MiniMax-H3-Semantic-Bridge](https://huggingface.co/speach1sdef178/MiniMax-H3-Semantic-Bridge)

MiniMax-H3の標準的なFL2VA（テキスト条件付き生成）パイプライン向けに公開された、条件付け空間を変換する小型アダプター。LoRAでもチェックポイントのマージでも、パラメータを直接移植する手法でもなく、動画用トランスフォーマーに入る前のH3のネイティブな条件付け情報を変換し、学習済みの意味表現を任意の強さでH3側にブレンドし直すという仕組みを取る。開発の出発点は、異なるアーキテクチャ間で表現を転移させる実験的なプロジェクトで、その際は画像生成モデル「SenseNova U1.5」を「意味理解の教師」として利用して学習させている。ただし公開されている最終版のアダプターはスタンドアロンで完結しており、推論時にSenseNova本体を必要としない点がポイント。ComfyUI用のカスタムノード（`MiniMax_H3_Semantic_Bridge_v1.0.zip`）と、アダプター本体（`MiniMaxH3_SemanticBridge_v1.safetensors`）のほか、研究資料・プロンプトデータセット・比較検証用の動画も同梱されている。現行のv1は標準的なFL2VA・テキスト条件付き生成向けで、Ref2VA（参照素材を使う生成）には対応していない。

### ComfyUI-H3VAE_TRT - MiniMax-H3のVAEをTensorRT化して最大1.7倍高速化

*公開: 2026-09-02*

[GitHub - lihaoyun6/ComfyUI-H3VAE_TRT](https://github.com/lihaoyun6/ComfyUI-H3VAE_TRT)

MiniMax-H3のVAE（変分オートエンコーダ）を、NVIDIAのTensorRT形式に変換してComfyUI上で実行できるようにする拡張機能。TensorRT版のVAEを使うことで、通常実行と比べて最大1.7倍の速度向上が見込めるという。提供されるノードは2つで、ONNX形式のVAEをTensorRTエンジンへコンパイルする「MiniMax-H3 TRT VAE Compiler」と、コンパイル済みのエンジンを読み込んで使う「MiniMax-H3 TRT VAE Loader」に分かれている。使い方は、まずHugging Faceから`.onnx`形式のVAEファイルを入手して`ComfyUI/models/vae`に配置し、GitHubからリポジトリをクローンして依存関係をインストールしたうえで、Compilerノードで一度エンジン化してからLoaderノードで読み込んで使用する、という流れ。VRAMが限られる環境では、`w4a16_awq`デコーダの利用が推奨されている。

### X-MinimaxH3 - 単一GPU向けに最適化されたMiniMax-H3ローカル実行サービス

*公開: 2026-09-01*

[GitHub - PullMyBoots/X-MinimaxH3](https://github.com/PullMyBoots/X-MinimaxH3)

単一のNVIDIA SM89世代GPU（RTX 40シリーズ相当のAdaアーキテクチャ）向けに最適化された、MiniMax-H3をローカルで動かすためのサービス。Webコンソールと REST API を備えた、ComfyUIとは独立したスタンドアロン型のアプリケーションである点が特徴。生成モードはFL2VA（テキストのみ・最初フレーム・最後フレーム・最初＋最後フレームの指定に対応）とRef2VA（画像・映像・独立した音声を含む複数参照からの生成）の両方をサポートし、解像度はネイティブで360p〜1080p、H3のセカンドサンプリングを使えば最大1440pまで対応する。運用面では、BaseモデルとLoRAをその場で切り替えられるホットスイッチング、中断しても再開できるチェックポイント機能、GPUのキュー管理・タスク履歴・ハードウェアテレメトリの確認、そして6種類の独立したランチャー（3つのリソースプロファイルに対応）を備える。VRAMに応じたリソースプロファイルは3段階用意されており、24GB・INT8構成なら1080p×15秒、16GB・INT8構成なら実験的に1080p、8GB・W4A8構成なら720p×15秒での生成に対応する。導入はリポジトリをクローンして`setup.sh`・`run.sh`を実行するだけで、`http://127.0.0.1:8090`のコンソールからすぐに使い始められる。ComfyUIとの連携オプションも用意されている。

## 2026年8月

### Archify - コードベースをAIコーディングエージェントがそのままシステム図に変換するツール

*公開: 2026-08-27*

[GitHub - tt-a1i/archify](https://github.com/tt-a1i/archify)

コードベースやシステムの説明を、インタラクティブなシステムマップに変換するNode.js製ツール。アーキテクチャ図（コンポーネントやサービス構成）、ワークフロー図（CI/CDや承認フロー）、シーケンス図（API呼び出しや認証）、データフロー図（パイプラインやデータの流れ）、ライフサイクル図（状態遷移やリトライ）という5種類の図表に対応する。特徴的なのは、CursorやClaude Code、Codex CLIといったAIコーディングエージェント環境から「このリポジトリの実行時アーキテクチャをarchifyでマッピングして」のように指示するだけで動く点で、エージェント側が型付きのJSONを生成し、Archifyがそれを決定論的にHTML/SVGへ変換する仕組みになっている。生成された図はノード検索・上流下流の追跡・ルート検証などのインタラクションがすべて元のコードに基づいて動作し、ダーク/ライトテーマや自社ブランドマークの埋め込みにも対応した「そのままプレゼンできる」出力を目指している。PNG・SVG・WebM形式へのエクスポートに加え、マージ前のアーキテクチャ変更をBefore/Delta/Afterの3段階で比較する機能も備える。

### Qwen3.8-Flash-Next GGUF - Qwen4アーキテクチャの試作版をローカルで動かせるUnsloth量子化版

*公開: 2026-08-27*

[Hugging Face - unsloth/Qwen3.8-Flash-Next-GGUF](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF)

Qwenチームが公開した「Qwen3.8-Flash-Next」のGGUF量子化版。Qwen3.8-Flash-Next自体は、次世代アーキテクチャ「Qwen4」の実験的なプレビュー版と位置付けられているモデルで、アテンション・残差接続・埋め込み・最適化という4つの側面を刷新している。構成は125Bパラメータ（1トークンあたり6Bが活性化するMoE、いわゆる125B-A6B）に加えて51BのN-gram埋め込みを備え、MoE層は512エキスパートの中からtop-10をルーティングする形式に1つの共有エキスパートを組み合わせている。アテンション機構は、履歴を効率よく圧縮するGated DeltaNet（GDN）と、マイクロブロック単位で重要な文脈を軽量なインデクサで選び出すQwen Sparse Attention（QSA）を組み合わせたハイブリッド構成。オプティマイザにはMuonを採用。コンテキスト長はネイティブで262,144トークン、最大100万トークンまで拡張可能。今回配布されているGGUFファイルは72.5GBで、Unslothの「Dynamic」手法による量子化により、他の量子化版と比べて高い精度を保っているとされる。

### MiniMax H3 Director Cut Studio - Premiere Pro風タイムラインで動画を企画・生成する統合スタジオ

*公開: 2026-08-27*

[GitHub - karuvanan/MiniMax-H3-Director-Cut-Studio](https://github.com/karuvanan/MiniMax-H3-Director-Cut-Studio)

Adobe Premiere Proに着想を得た、PySide6製の動画編集・生成スタジオアプリ。Shot・Dialogue・Marker・Ending Holdといった要素をマルチトラックのタイムライン上に配置してプロンプトごと計画・生成できるのが特徴。「Design」ページでは、LM Studio経由でテキストプロンプトから構造化された動画の企画案を自動生成し、Z-Imageでコンセプト参考画像を作成、BLIPによる視覚解析を経てから本生成に進むというAI主導のワークフローを備える。15秒を超える長尺動画にも対応した「Shot-aware Smart Long Render」機能では、動画を自動的に分割・生成・再合成し、既存セグメントはキャッシュして編集した箇所だけを再生成することで効率化を図っている。また、Whisperによる音声認識とBLIPによる画像理解を組み合わせて素材（メディアプール）の内容を自動解析する「AI enrichment」機能もあり、詳細な視覚・音声コンテキストを抽出できる。動画生成そのものはComfyUI経由でMiniMax-H3のRef2VAモデルを呼び出す構成で、LM StudioやFFmpegとも連携する。

### MiniMax-H3-Acc-LoRAs - Alibaba製、FL2V・Ref2V対応の加速LoRA

*公開: 2026-08-27*

[Hugging Face - alibaba-pai/MiniMax-H3-Acc-LoRAs](https://huggingface.co/alibaba-pai/MiniMax-H3-Acc-LoRAs) | [Hugging Face - aptech0081/MiniMax-H3-Acc-LoRAs-ComfyUI](https://huggingface.co/aptech0081/MiniMax-H3-Acc-LoRAs-ComfyUI/tree/main)

AlibabaがMiniMax-H3向けに公開した加速LoRA群。larryvrhのTurbo-Loraと同様、通常より大幅に少ないステップ数で動画を生成できるようにするもので、**FL2VA**（最初と最後のフレーム指定）・**Ref2VA**（参照素材利用）の両モードに対応するチェックポイントが用意されている。単純なLoRAではなく、ランク64の基幹LoRAに加えて、モダリティごとに32個の区間別最終層射影を持つ「**PDD（Parallel Decoding Distillation）**」ヘッドバンクを組み合わせた構成になっているのが技術的な特徴で、これによりCFG（Classifier-Free Guidance）不要で8ステップ（設定によっては4ステップ）での音声付き動画生成を実現している。公式にはDiffusersのMiniMax-H3 ModularPipeline（diffusers 0.40.0以上が必要）を使い、`predict_t2v.py`や`predict_ref2v.py`にモデルパスとLoRAパスを指定して実行する形。ComfyUIで使う場合は、このAlibaba公式チェックポイントをそのまま読み込める専用のカスタムノードパック（`ComfyUI-MiniMax-H3-PDD-Acc`）が別途必要で、FL2VAはfl2va用、Ref2VAはref2va用のUNET（bf16・int8-convrotいずれのビルドも可）と組み合わせて使う。なお`aptech0081/MiniMax-H3-Acc-LoRAs-ComfyUI`は、このAlibaba公式チェックポイントをComfyUIの標準的なLoRAキー形式へあらかじめ変換済みの配布版で、使うノードパックは同じ`ComfyUI-MiniMax-H3-PDD-Acc`のまま、毎回の実行時に発生するメモリ上での変換処理を省略できる。各ファイルのsafetensorsメタデータには変換元ファイルのSHA256ハッシュや変換内容が記録されており、出どころを追跡できるようになっている。

### ComfyUI-MAINodes - 低VRAM環境でも長尺のブレ補正を可能にするメモリ最適化を追加

*公開: 2026-08-21*

[GitHub - matlowai/ComfyUI-MAINodes](https://github.com/matlowai/ComfyUI-MAINodes)

MiniMax-H3向けのカスタムノードパックで、2つの主要機能を持つ。1つ目の「**Motion Lab**」は、動画内で動きが速すぎてブレてしまう区間を、時間軸を引き伸ばした（スローモーションの）クロックで生成し直し、その後で実時間に圧縮して戻す「デローピング（de-rope）」という手法でブレを修正する仕組み。学習は不要で、生成後の後処理として機能する。2つ目の「**Contact-Sheet diffusion**」は、1枚の参照画像から同じ被写体の5つの異なる視点をまとめて生成できる機能で、ターンアラウンド用のLoRAと組み合わせて使うことを想定している。直近のアップデートでは、低VRAM環境での長時間処理を可能にするメモリ最適化が実施された。従来、長尺のデローピング処理はH3ブロックが系列全体のQKVやSwiGLUテンソルを一括で保持する仕様のため、96GB VRAM環境でもOOM（メモリ不足）になることがあったが、「H3 Streamed Blocks」と呼ばれる、各DiTブロックの計算をトークンをチャンク（分割）しながら行う仕組み（int8・W4A8での量子化演算により通常版とビット単位で同一の結果を保証）を導入したことで、16GB VRAMの環境でも同等の処理速度で動作するようになったという。あわせて、レビュー用に含まれていた約400MBのメディアファイルを別リポジトリ（MAINodes-media）へ分離し、履歴からも削除することで、クローンサイズを約100MBまで軽量化。加えて、デローピング処理時に口の動きと音声の同期がズレる問題の修正も行われたとのこと。GPL-3.0-or-laterライセンスで公開。

### Minimax-h3-Turbo-SLA - スパース＋リニアアテンションで約2.5倍高速化する4ステップLoRA

*公開: 2026-08-21*

[Hugging Face - lightx2v/Minimax-h3-Turbo-SLA](https://huggingface.co/lightx2v/Minimax-h3-Turbo-SLA)

MiniMax-H3向けに公開された、4ステップに蒸留したFL2V（最初と最後のフレーム指定）用のLoRAチェックポイント。単に蒸留してステップ数を減らすだけでなく、**SLA（Sparse-Linear Attention）**と呼ばれる、アテンション計算を疎（スパース）かつ線形にする手法を組み合わせているのが特徴で、アテンションのスパース率は85%に達する。開発元であるLightX2Vの検証環境（RTX 5090）では、視覚品質を維持しつつ約2.5倍の推論高速化を確認したという。配布されているのはLoRAの重みのみで、推論には元のMiniMax-H3本体が別途必要。LightX2Vネイティブ環境向けと、ComfyUIでも扱えるBF16チェックポイントの両方が用意されている。

### LTX-2.5でVideoDecodeが遅い問題への対処法 - VAE設定とVRAMクリーンで高速化

*公開: 2026-08-21*

(サイト運営者による実践メモ)

LTX-2.5でVideoDecodeの処理が遅くなる問題に対する、実際に効果が確認された対処法。①video-vaeを`conv-bf16`に変更する、②VAEDecode（Tiled）の設定を`tile_size=512`・`temp_size=2048`にする、③VAEDecodeノードの直前に「Clean VRAM Used」ノードを挟む、という3点を組み合わせることで、体感できるレベルで高速化したとのこと。VAEのタイル処理設定やVRAMの明示的な解放が絡む問題のため、同様に生成が重いと感じている場合は試す価値がある組み合わせ。

### Minimax_h3_latent_Upscaler - VAEを経由せず潜在表現のまま高速アップスケール

*公開: 2026-08-20*

[Hugging Face - LBH-123-AI/Minimax_h3_latent_Upscaler](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/tree/main/workflow_templates)

MiniMax-H3の24チャンネル潜在表現（latent）を対象にした、ニューラルネットベースの潜在空間アップスケーラー。低解像度で動画を生成したあと、この学習済みアップスケーラーで潜在表現の空間解像度だけを引き上げ（時間方向の次元は保持）、目的の解像度で再サンプリング・リファインして細部を復元するというパイプラインを想定している。最大の狙いは、約5Bパラメータと重いMiniMax-H3のVAEを介した「デコード→ピクセル空間でアップスケール→エンコード」という往復処理を丸ごとスキップできる点で、生成時間を節約しつつ、単純な潜在表現の補間では起きやすいゴースト（二重像）アーティファクトも避けられるとしている。対応する拡大率は1.0〜4.0倍（0.1刻みで連続的に指定可能、デフォルトは2.0倍）。低解像度潜在表現と高解像度の正解データのペアを約8万件用意し、モダリティや拡大率のバランスを取りながら学習したとのこと。アーキテクチャは3D畳み込みをベースに時間方向の畳み込みとトライリニア補間を組み合わせたもので、LTX-2.3 Spatial UpscalerやTtl/ComfyUi_NNLatentUpscaleで先行していた潜在空間アップスケーリングの考え方を踏襲している。チェックポイントはfp16・bf16・fp32の複数形式で配布。

### ComfyUI「App Mode」「App Builder」「ComfyHub」- ワークフローをインストール不要のWebアプリに変換

*公開: 2026-08-19*

[CGinterest](https://cginterest.com/2026/03/12/comfyui%E3%80%81%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%83%AD%E3%83%BC%E3%82%92web%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AB%E5%A4%89%E6%8F%9B%E3%81%99%E3%82%8B%E6%96%B0%E3%81%97%E3%81%84%E3%83%84%E3%83%BC/)

ComfyUIが、複雑なノードのワークフローを、インストール不要のシンプルなWebアプリとして使えるようにする新機能群を発表した。中心となる「**App Mode**」は、既存のComfyUIとは別のアプリケーションを作るのではなく、その場でUIだけを切り替える仕組みで、バックエンドやキュー管理は通常のComfyUIと共通のまま動く。「**App Builder**」は、そのApp Mode画面の見た目を設定するためのインターフェースで、ワークフロー内のどのノードの入力をアプリの入力欄として見せるか、どのノードの出力をアプリの出力として見せるかを選んで組み立てられる。作成したアプリは、ワークフロー設定・App Modeのレイアウト・ノードの紐づけといった必要な情報がすべてURL内にエンコードされる形で、URL1本を共有するだけで他の人にも使ってもらえる。これらの機能を軸にした共有プラットフォーム「**ComfyHub**」も合わせて発表されており、ノードの繋ぎ方を知らない人でも、作られたワークフローをアプリ感覚で使い回せるようにすることを狙いとしている。

### MAI-Code-1.1-Flash - コスト4分の1でGitHub Copilotのコーディング性能を強化

*公開: 2026-08-19*

[Microsoft News](https://news.microsoft.com/source/asia/features/mai-code-1-1-flash-br-better-faster-at-a-quarter-of-the-cost/?lang=ja)

Microsoftが、コーディング特化モデル「MAI-Code」の新版「MAI-Code-1.1-Flash」を公開した。6月のMicrosoft Buildで発表した前バージョンと比べて、コード品質の向上に加えてトークン効率が25%改善し、コストは4分の1に抑えられている。性能面では、GitHub Copilot CLI上のTerminal-Bench 2.1で22%、.NET関連タスクで15%の改善を確認。GitHub Copilot上ではトークンの出力速度が25%速くなり、タスク完了に必要なトークン数も25%削減されたという。料金は入力100万トークンあたり0.20ドル・キャッシュ済み入力は0.02ドル・出力は1.20ドルで、前バージョン「MAI-Code-1-Flash」（入力0.75ドル・キャッシュ0.075ドル・出力4.50ドル）から大幅に引き下げられている。加えて、コーディング作業の一環として画像を解析・理解できるネイティブなビジョン対応も新たに搭載。すでにGitHub Copilotの本番環境に投入されている。

### LTX-2.5 Pixel Spatial Upscaler - 低解像度で作った動画を高解像度に「生成的に」アップスケール

*公開: 2026-08-15*

[Hugging Face - Lightricks/LTX-2.5-22b-IC-LoRA-Pixel-Spatial-Upscaler](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Pixel-Spatial-Upscaler)

LTX-2.5（22B）向けに公開された、動画をアップスケールするIC-LoRA。現時点では2倍（2x）版が公開されている。単純な補間で解像度を上げるアップスケーラーとは異なり、低解像度の映像を参照にしながら細部を新たに合成する「生成的（generative）」なアップスケーラーである点が特徴。仕組みとしては、ノイズ除去中の潜在表現と一緒に参照動画を文脈（コンテキスト）として読み込ませるIC-LoRAの手法を用いており、学習時にはターゲットとなる高解像度クリップを縮小したものを参照として使うことで、低解像度の参照映像を同じシーンの高解像度レンダリングへ写像する対応関係を学習している。推奨される使い方は、まず約280pという低い基準解像度で構図やモーションに納得がいくまで動画を生成し、その完成したクリップを参照として2倍アップスケーラーに読み込ませ、最終的な高解像度出力を得るという2段階のワークフロー。ComfyUIのワークフローで使えるsafetensors形式のチェックポイントとして配布されている。

### awesome-minimax-H3 - MiniMax-H3関連リソースをまとめたキュレーションリスト

*公開: 2026-08-15*

[GitHub - wildminder/awesome-minimax-H3](https://github.com/wildminder/awesome-minimax-H3)

テキスト・画像・動画・オーディオを理解し、最大2K解像度・15秒の動画を生成できるオムニモーダルモデル「MiniMax-H3」まわりのリソースを一箇所にまとめた、いわゆる「Awesomeリスト」形式のリポジトリ。公式チェックポイント（BF16・INT8など複数精度、最初と最後のフレームを指定するFL2VAモード、参照素材を使うRef2VAモード）はもちろん、サンプリングを高速化するターボ（加速LoRA、約5倍高速化）、ConvRot・NVFP4・INT4といった各種量子化版、llama.cpp系ツール向けのGGUF形式、スタイル系・実験系のLoRA、個別のテキストエンコーダやVAE・Tiny Autoencoderといったコンポーネント単位のファイルまで幅広く整理されている。それぞれHugging Faceへの直接ダウンロードリンクが張られているほか、ComfyUI用カスタムノードやチュートリアル・技術ガイドへのリンクも網羅。これまで本ページで個別に紹介してきたGGUF量子化版、Turbo-Lora、ClipProjといったMiniMax-H3関連ツール群を俯瞰して探すのに便利な、いわば「索引」的な一覧。

### ComfyUI-MiniMax-H3-Image-Studio - 動画生成モデルを「画像生成」用途に転用するノード

*公開: 2026-08-15*

[GitHub - astropuzzo/ComfyUI-MiniMax-H3-Image-Studio](https://github.com/astropuzzo/ComfyUI-MiniMax-H3-Image-Studio)

本来は動画生成モデルであるMiniMax-H3を、画像生成に特化した実用ツールとして使えるようにするComfyUIカスタムノード群。テキストから画像（T2I）、画像から画像（I2I）、参照画像を使った編集（REF2VA）という3つの生成モードに対応する。仕組みとしては、5/9/13/20フレームという複数のフレーム数プロファイルで短い動画を生成させたうえで、その中から最適な1枚の静止画を自動的に選び出すという、動画モデルならではのアプローチを取っている。高速処理向けの「LightX v0.1」アダプターにも対応し、GPUメモリ効率を考慮した設計になっているという。動作にはComfyUI 0.30.0以上が必須で、追加のPython依存関係は不要（ComfyUIが提供するPyTorchをそのまま利用）。GitHubからのクローンのほか、ComfyUI Manager経由でのインストールにも対応している。開発者自身も「実験的でAI支援により開発された」上級者向けツールと位置付けている。

### LTX-2.5 オープンウェイト公開 - ネイティブ4K HDR・マルチショット対応

*公開: 2026-08-13*

[LTXモデルページ](https://ltx.io/model/ltx-2-5) | [Hugging Face - Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5/tree/main)

LTX-2.3の後継にあたる、Lightricksのオープンウェイト動画・音声生成モデル「LTX-2.5」の本体が公開された。ローカル実行とファインチューニングを前提に設計されており、テキスト・画像・動画を入力として、同期した高精細な映像と音声を生成できる。目玉機能は3つ。1つ目は**ネイティブマルチショット**で、1回の生成だけでキャラクター・環境・照明・声・スタイルを保ったまま複数のカットをつなげて出力できる。2つ目は**ネイティブ4K HDR**で、最大50fpsの同期音声付きでプロの仕上げ作業にも耐える高解像度HDR出力に対応。3つ目は、複雑なシーンほど計算リソースを重点的に割り当てる「Diffusion Fidelity Rendering」と、通常のVAEデコードの代わりに使う「Diffusion Video Decoder」で、顔のシャープさや画面上の文字の可読性を保ちつつ、素早い動きでも滲みが出にくいという。構成は22Bパラメータの蒸留済みトランスフォーマーに加え、テキストエンコーダにはLTX-2.3から採用されているGemma系列を継承しつつ**Gemma 3 12B→Gemma4-12B**へと更新したもの（投影層付き）を採用し、映像用・音声用それぞれのVAEを備える。配布形式も特徴的で、1つの巨大なファイルにまとめるのではなく、コンポーネントごとに`.safetensors`を分割した「Comfyに揃えた」パック形式を採用しており、蒸留トランスフォーマーが46.2GB、音声VAEが365MB、映像VAEが1.47GBという内訳になっている。動作要件はPython 3.12以上・CUDA 12.7以上・PyTorch 2.7系を推奨、VRAM 16GB以上のGPUであればローカルで動作するとされる。公開初日からComfyUI・Hugging Face・LTX APIに加えてRunwayでも利用可能。ライセンスは「LTX-2.x Community License」で、年間売上1,000万米ドル未満の事業者であれば商用・本番利用も無償・透かしなし・クリップ課金なしで可能。

### LTX-2.5 プロンプトガイド - シングルショット/マルチショットの書き分け方

*公開: 2026-08-13*

[LTX Blog - LTX-2.5 Prompt Guide](https://ltx.io/blog/ltx-2-5-prompt-guide)

Lightricksが公開した、後継モデル「LTX-2.5」（LTX-2.3の後継にあたる22Bパラメータのオープンウェイト音声・動画基盤モデルで、ネイティブなマルチショット生成・4K HDR出力・公式ComfyUIワークフローに対応）向けの公式プロンプトガイド。プロンプトに盛り込むべき要素として、ショットの種類・シーンや照明・アクション・キャラクターの詳細・カメラワーク・音声の6点を挙げている。構成は大きく2パターンに分かれ、**シングルショット**は1つの場面を時系列に沿った1つの段落として書き、地の文で描写しない限りショットリストや番号付きのビート、脚本のようなスラッグライン（場面見出し）は使わないのが基本。**マルチショット**（2〜4カット）の場合は、カット間の明示的な転換表現、カットごとのフレーミングの再提示、カットをまたいだ音声の連続性を文章内で示す必要がある。プロンプトの長さの目安は、シンプルな単一ショットなら4〜8文程度、脚本調の長めのシーンならさらに長くてもよいが、いずれの文も具体的な視覚・音声情報を追加するものであるべきとしている。セリフを書く際は「悲しそうに」のようなラベルではなく身体的な感情の手がかりを現在形で描写し、セリフ自体は鍵カッコで囲むことが推奨されている。

### ClipProj-MiniMax-H3 - テキストエンコーダを32B→4Bに置き換えてVRAM使用量を1/3に

*公開: 2026-08-10*

[Hugging Face - NicoLab28/ClipProj-MiniMax-H3](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3) | [GitHub - nicolab28/ComfyUI-ClipProj](https://github.com/nicolab28/ComfyUI-ClipProj)

MiniMax-H3が標準で使うQwen3-VL-32Bのテキストエンコーダを、はるかに小さいQwen3-VL-4Bに置き換えるための「投影行列（projection matrices）」を公開したプロジェクト。拡散モデル本体やVAE、サンプラーには一切手を加えず、テキストエンコーダ部分だけをVRAM 15.7GBから**5.2GB**まで削減できるのが最大の特徴。仕組みとしては、Qwen3-VLシリーズはサイズが違ってもトークナイザーが共通（151,936トークン）であることを利用し、大きいモデルと小さいモデルの隠れ状態を位置ごとに対応づける線形変換をリッジ回帰だけで学習（勾配降下やエポック、学習率といった通常のニューラルネット学習は不要）することで、小さいモデルでも同等の条件付けベクトルを再現できるようにしている。公開者自身も「動作する検証段階のプロダクト（proof of concept）」と位置付けているが、実機で計測した結果として実際に良好な動画が生成できることを確認済み。利用には専用のComfyUIカスタムノード`ComfyUI-ClipProj`が必要で、投影行列ファイルは`ComfyUI/models/clip_projections/`に配置する。

### MiniMax H3、Apache 2.0ライセンスへの移行を検討 - 制限撤廃へ

*公開: 2026-08-10*

[PC Watch](https://pc.watch.impress.co.jp/docs/news/2131995.html)

MiniMaxが、動画生成AI「MiniMax H3」のライセンスを、現行の「MiniMax H3 Community License」から**Apache 2.0**へ移行することを検討していると報じられた。現行ライセンスには、商用利用自体は可能なものの年間売上2,000万米ドルを超える企業は事前の書面承認が必須、UI上での目立つクレジット表記が義務付け、さらに米国・EU・英国・韓国の4地域は利用対象から除外され利用申請が必要、といった制約があった。Apache 2.0への移行が実現すれば、こうした売上規模やクレジット表記、地域制限がすべて撤廃され、開発者や企業が自社サービスへより柔軟に組み込めるようになる。移行の実施時期については、著作権まわりの課題が解決され次第検討するとされている。

### MiniMax-H3公式skills - プロンプト作成術をテンプレート化した公式スキル集

*公開: 2026-08-10*

[GitHub - MiniMax-AI/MiniMax-H3 (skills)](https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills)

MiniMax公式が、MiniMax-H3向けのプロンプトノウハウをテンプレート集として整理・公開したディレクトリ。内容は大きく2種類で、1つはT2VA・I2VA・FL2VA・L2VA・Ref2VAという5つの生成モードに対応した構造化プロンプトの書き方を支援する「h3-prompt-writing」スキル、もう1つはミニマリスト商品広告・3Dアニメーション短編・ペーパークラフトのストップモーション・ブランド販促ビデオ・字幕付きミュージックビデオ・協力ゲーム紹介・ペーパーコラージュ説明動画・手描きとライブアクションの融合動画という、スタイル別に特化した8つの動画生成スキルで構成されている。各スキルは英語・中国語の二言語対応。導入は専用のスキルCLIを使い、`npx skills add https://github.com/MiniMax-AI/MiniMax-H3`のようなコマンドで全スキルをまとめて取り込める。プロンプトを一から考えるのではなく、用途別のテンプレートから始めたい場合に参考になる公式リソース。

### LTX-2.3 GGUF 最新動向まとめ - 主要配布元の比較と量子化レベルの選び方

*公開: 2026-08-07*

[Hugging Face - QuantStack/LTX-2.3-GGUF](https://huggingface.co/QuantStack/LTX-2.3-GGUF) | [Hugging Face - unsloth/LTX-2.3-GGUF](https://huggingface.co/unsloth/LTX-2.3-GGUF) | [GitHub - city96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF)

Lightricksが開発した音声・動画生成の基盤モデル「LTX-2.3」（22Bパラメータ、AVTransformer3DModelアーキテクチャ）は、コミュニティによってGGUF量子化版が複数公開されており、コンシューマー向けGPUでのローカル推論を可能にしている。配布元として実績・ダウンロード数で主流なのは2つ。**QuantStack/LTX-2.3-GGUF**はアップストリームの重みを素直に変換したもので、Q2_K（12.4GB）〜Q8_0（25.5GB）まで幅広いビット精度でdev版・蒸留版の両方を収録し、とにかく最小サイズを優先したい場合に向く。**unsloth/LTX-2.3-GGUF**は「Dynamic 2.0」という手法で重要なレイヤーだけ高精度にアップキャストしてから量子化しており、同じビット数でも画質面で有利な傾向がある。蒸留版LoRAをdev版の出力に重ねてリファインするワークフロー例も公開している。dev版は20ステップ以上必要な代わりに高品質な最終出力向き、蒸留版は4〜8ステップで生成できる分ドラフトやdev版出力の高速リファイン向きという住み分け。量子化レベルの目安としては、Q2_Kは動作確認・テスト用途で実運用には不向き、Q3_K_S/MはVRAMが厳しい環境向け、**Q4_K_M**はオリジナルに近い品質を保ちながらメモリ使用量を大幅削減できる「実用的な最低ライン」として人気が高く、Q5〜Q6はVRAMに余裕がある場合のさらなる高品質選択、Q8_0はほぼフル精度で25.5GB。実運用の目安は、画質重視でVRAMに余裕があればunsloth版Q4_K_M以上、VRAMが12GB前後と厳しければQuantStack版Q4_K_S/M、下書き・動作確認用途なら蒸留版のQ2_K〜Q3_K。注意点として、ファイル名だけで判断するとLTX-2.0（19B、旧アーキテクチャ）とLTX-2.3（22B、AVTransformer3DModel）を取り違えやすい（LTX-2.0 19B fp8は約23.5GB、LTX-2.3 22B GGUF Q4は約17.8GB）ため、ファイル名の「2.3」表記とモデルカードのアーキテクチャ表記を必ず確認することが推奨されている。ComfyUI環境での実行にはcity96氏の`ComfyUI-GGUF`ノードパックが必要。

### MiniMax-H3-Turbo-Lora - サンプリングを4ステップに短縮するLoRAとComfyUI高速化ノウハウ

*公開: 2026-08-07*

[Hugging Face - larryvrh/MiniMax-H3-Turbo-Lora](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora) | [Discussion: For ComfyUI users](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora/discussions/6) | [GitHub - kijai/ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton) | [GitHub - xmarre/ComfyUI-Spectrum-MiniMax-H3](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3)

MiniMax-H3向けに公開された、通常20ステップ前後かかるサンプリングを**わずか4ステップ**まで圧縮できるLoRA。映像と同期したステレオ音声を含めて生成でき、サンプリング時間ベースでおよそ5倍の高速化が見込める。bf16で約744MBのLoRAをベースモデルに標準的な低ランク更新として適用する仕組みで、公開者自身も「まだ学習途中のデモ版で、EMA（移動平均）も十分成熟していない」と位置付けているプレビュー版だが、それでもベースモデルの4ステップ生成と比べてディテールや音声の同期精度が明確に向上しているという。技術的な注意点として、MiniMax-H3は映像用（shift 12）と音声用（shift 3）で異なるフロースケジュールを使っており、4ステップのような超低ステップ数では音声側のスケジュールを大きく踏み越えてノイズが破綻しやすい。ComfyUIコミュニティのディスカッションでは、この問題への対処法として、LoRAをComfyUI用に変換するスクリプトの利用、「Power LoRa Loader」ノードで解像度720×720・4〜6ステップ・Euler-betaサンプラーを使う設定などのノウハウが共有されている。

さらにRTX4080クラスのGPUでの実践報告として、**①Patch Sage Attention KJ → ②Patch Sol-Attn → ③Spectrum Apply MiniMax H3** の順にノードを繋ぐと生成速度が上がる、という組み合わせも共有されている（③①②の順でも動作するとの報告あり）。ここでいう「Spectrum Apply MiniMax H3」は、`ComfyUI-Spectrum-MiniMax-H3`が提供するノードで、計算コストの高いH3トランスフォーマーの評価をChebyshevリッジ回帰による特徴量予測で一部スキップする仕組み。ウォームアップと終盤は通常通り実行しつつ、中間ステップで「予測」と「実際の実行」を交互に行うことで、20ステップ実行時にトランスフォーマー評価を30〜35%程度削減できるとされる。履歴スナップショットは最大8個までRAM/VRAMに保持する設計でメモリ効率にも配慮されているが、ネイティブ実行とは出力が変わる場合があり、特に目や指など小さく動く部分の品質低下が報告されているため、品質重視の場合は有効・無効を比較しての確認が推奨されている。

### ComfyUI-MiniMax-H3-Promptor - 画像・動画を見て「シネマ級」のプロンプトを自動生成するカスタムノード

*公開: 2026-08-06*

[GitHub - 1038lab/ComfyUI-MiniMax-H3-Promptor](https://github.com/1038lab/ComfyUI-MiniMax-H3-Promptor)

MiniMax H3向けに、映画制作レベルのプロンプトを自動生成するComfyUIカスタムノード群。「ビジュアル分析」と「プロンプト生成」を別ノードに分離しているのが設計上の特徴で、まず`H3_Vision_Analyzer`ノードが最大4枚の画像や動画を同時に解析し、その分析方法自体もJSONベースのプリセット（`vision_prompts.json`を編集すれば独自の分析戦略も追加可能）でカスタマイズできる。出力言語は英語・中国語に対応し、解析にはOpenAI・Ollama・Gemini・Claudeを使い分けられる。続く`H3_Promptor`ノードは、その解析結果からText-to-VideoやVideo-to-Videoなど6種類の生成モードを自動判別し、構造化されたショットリストと、動画の長さ（4〜15秒）に正確に対応したプロンプトを組み立てる。分析とテキスト処理を分けることで、API呼び出しのコストを抑えつつ柔軟にカスタマイズできる構成になっている。GPL-3.0ライセンスで公開。

### Mayz.love Gallery「Prompts to remix」- プロンプトと生成動画をセットで公開するギャラリー

*公開: 2026-08-06*

[Mayz.love Gallery - item 24](https://mayz.love/gallery?item=24)

動画生成AIに使ったプロンプトと、そこから実際に生成された動画をセットで公開しているギャラリーサイト「Mayz.love」の一項目。「Prompts to remix（リミックス用のプロンプト）」と題されており、公開されているプロンプトをそのまま流用したり、一部を書き換えたりして自分の生成にリミックス（再利用）できるのがコンセプト。完成した動画だけでなく、そこに至るプロンプトの書き方自体が共有される形式のため、動画生成AIのプロンプト作りのアイデア集・参考事例として眺めるのに向いている。

### Hunyuan3D-Buffalo 1.0 - 理解・生成・編集を1つに統合したTencentの3Dマルチモーダルモデル

*公開: 2026-08-06*

[プロジェクトページ](https://tencent-hunyuan.github.io/Hunyuan3D-Buffalo1.0/)

Tencentが公開した、3Dコンテンツの「理解」「テキストからの生成」「指示に基づく編集」「パーツ単位の生成」を単一のアーキテクチャに統合したマルチモーダルモデル。仕組みとしては、自己回帰型のマルチモーダル理解モデル「Hunyuan3D-VLM」と、拡散モデルベースの3D生成バックボーン（Hunyuan3D-2.1から初期化した3D-DiT）を組み合わせており、高レベルな言語・画像理解の結果を統一的な条件付けインターフェース経由で3D生成・編集に反映できる。学習には合計8,700万件規模という大規模な3Dマルチモーダルデータセットを構築しており、内訳は理解タスク用2,500万件、テキストから3D生成用のペア5,000万件、Nano3D-v2で生成した編集ペア1,200万件。テキストからの3D生成や3D編集のベンチマークで最先端級の性能を達成しつつ、3D理解やパーツ単位の生成でも高い能力を示しているのが特徴。

### MiniMax-H3-experimental - Kijaiによるプルーニング＋W4A8量子化の実験的軽量版

*公開: 2026-08-06*

[Hugging Face - Kijai/MiniMax-H3-experimental](https://huggingface.co/Kijai/MiniMax-H3-experimental)

ComfyUIノード開発者のKijaiが公開した、MiniMax-H3（33Bパラメータのオムニモーダル動画生成モデル）を軽量化する実験的なチェックポイント。公開されているファイル「minimax_h3_fl2va_pruned_w4a8_mixed.safetensors」（12.5GB）は、モデルをプルーニング（不要な部分を削減）したうえで、**W4A8混合量子化**（重みを4bit、活性化を8bitに落とす非対称int8量子化方式）を適用したもの。通常のfp8やNVFP4量子化よりもさらに踏み込んだビット幅を採用しており、CUDAの専用デコードカーネルやTritonでの実行、コードブックを使ったグループ量子化などによって精度低下を抑えつつサイズと必要VRAMを削減する狙いがある。まだ「experimental」を冠する開発中の成果物で、Comfy-Org/comfy-kitchen側でもW4A8対応の実装が並行して進められている。低スペックなGPUでもMiniMax-H3をローカルで動かしたいユーザーにとって、今後の軽量化の方向性を示す一例。

### MiniMax H3 高速生成のヒント - EasyCache + Patch Sol Attention + Patch Sage Attention KJ

*公開: 2026-08-05*

[GitHub - kijai/ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | [GitHub - kijai/ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton)

ComfyUIノード開発者のKijaiが紹介した、MiniMax H3の生成時間を短縮するためのノード組み合わせ。ワークフローに **EasyCache**（拡散モデルの計算結果をステップ間でキャッシュ・再利用し、冗長な計算をスキップする仕組み。ComfyUIにはネイティブ実装も存在する）、**Patch Sol Attention**（以前紹介したスパースアテンション手法Sol-Attnを、ワークフロー内から有効化できるパッチノードとして提供するもの）、**Patch Sage Attention KJ**（アテンション計算を量子化して高速化する「SageAttention」を、ComfyUI再起動なしでワークフロー内から切り替えられるようにするノード。`ComfyUI-KJNodes`に収録）の3つを追加するだけで、GPU全体の演算効率を底上げできる。実際にコミュニティでは、1メガピクセル・5秒の動画生成がEasyCache＋Sage Attentionの組み合わせで6分から2分半まで短縮されたという報告もあり、Sage Attention単体でも約25%の高速化が確認されている。3つとも既存のワークフローにノードを追加するだけで導入でき、モデルの再学習や設定ファイルの変更は不要。

### MiniMax-H3_GGUFs - ComfyUIでそのまま使えるMiniMax-H3のGGUF量子化版

*公開: 2026-08-04*

[Hugging Face - realrebelai/MiniMax-H3_GGUFs](https://huggingface.co/realrebelai/MiniMax-H3_GGUFs/tree/main)

MiniMaxが公開したオープンウェイト動画生成モデル「MiniMax-H3」を、ComfyUIで扱いやすいGGUF形式に量子化して配布しているリポジトリ。合計約38.6GB分のファイルが公開されており、動画生成本体を担うUNet（MiniMax-H3-FL2VA系のGGUF各種）、テキストエンコーダ（qwen3vl_32b_minimax_h3）、VAEがそれぞれ個別ファイルとして用意されている。GGUFはもともとllama.cpp系のツール向けに使われてきた量子化フォーマットで、モデルサイズと必要VRAMを抑えつつ動かせるのが利点。ComfyUI-GGUFなどのローダーノードと組み合わせることで、フル精度版では厳しいスペックのマシンでもMiniMax-H3をローカル実行しやすくなる。ベースモデルはComfy-Org/MiniMax-H3で、配布元はMiniMaxとのライセンス契約に基づいて公開していると明記している。

### ComfyUI-SolAttn_triton - 動画生成を最大3.5倍高速化するスパースアテンション実装

*公開: 2026-08-04*

[GitHub - kijai/ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton)

論文「Sol-Attn」をベースにした、ComfyUI向けの高速アテンション実装。Sol-Attnは学習不要（training-free）のスパースアテンション手法で、クエリごとの閾値ルーティング・スパース計算・近似補正を1回のオンラインsoftmaxパスの中で統合している点が特徴。重要度の低いブロックをオンチップで選別しつつ、閾値未満のスコアも一部再利用することでロングテールの寄与を捨てすぎないようにしており、これにより速度と品質のトレードオフを改善している。論文ベースでは動画生成で最大2.1倍、動画編集で最大2.3倍の高速化、カーネル融合やキャッシュと組み合わせるとWan 2.1-14Bで3.48倍、HunyuanVideo-13Bで5.08倍まで高速化できると報告されている。本リポジトリはTriton実装で、RTX 4090/5090で動作確認済み、MiniMax H3での利用に最適化されている。初回実行時はコンパイルのため時間がかかる仕様で、start/end percentやtauといったパラメータで品質と速度のバランスを調整できる。現時点では「work in progress」の実験的なプロジェクト。

### Claude of Duty - アートアセット一切なし、コードだけで動くブラウザFPS

*公開: 2026-08-03*

[GitHub - mshumer/Claude-of-Duty](https://github.com/mshumer/Claude-of-Duty)

Three.jsとWebGL2で作られた、ブラウザで動くファーストパーソンシューティングゲーム。最大の特徴は「アートアセットが一切ない」ことで、テクスチャ・メッシュ・アニメーション・音声のすべてを実行時にコードから手続き的に生成している。全体は約55,000行のコードで構成され、HDRレンダリングパイプラインや影のマッピングを含むレンダリングシステム、マテリアルシステム、空の表現、ワールド生成、物理演算、プレイヤー操作、武器システム、エフェクト、AI、UI、オーディオという11のサブシステムに分かれている。スクリーンショット取得・パフォーマンスプロファイリング・画像差分検査といった開発ツール群も同梱されており、これらを使った最適化でfpsを12〜17から28〜30まで改善した実績もある。`npm install && npm run dev` ですぐに起動でき、WASD移動・マウス照準・左クリック射撃という標準的なFPS操作で遊べる。

### MiniMax H3、ComfyUIにネイティブ対応 - Partner Nodes経由で公式ワークフロー公開

*公開: 2026-08-03*

[ComfyUI公式ドキュメント](https://docs.comfy.org/tutorials/video/minimax/minimax-h3)

MiniMaxの動画生成モデル「H3」が、ComfyUIから直接呼び出せる公式ワークフローとして公開された。Partner Nodes経由でAPIアクセスがすでに利用可能で、テキストから動画、画像から動画、リファレンス動画からの生成（Omni Reference）まで一通りのワークフロー例がComfyUI公式ドキュメントに用意されている。特徴は生成される動画すべてにネイティブなステレオ音声が付く点、最大2K・5〜15秒・24fpsで出力できる点、そしてキャラクター・シーン・セリフ・声を後から部分的に編集できる点。各ワークフローはResolution Selectorノードで出力サイズを一括制御できる作りになっている。モデル本体はHugging FaceのComfy-Orgリポジトリでホストされており、ネイティブなオープンウェイト対応（ローカルでのGPU実行）も近日公開予定とアナウンスされている。

### LTX2.3-22B IC-LoRA CrossView-Warp - 1本の動画から視点を自由に動かすIC-LoRA

*公開: 2026-08-01*

[Hugging Face - Cseti/LTX2.3-22B_IC-LoRA-CrossView-Warp](https://huggingface.co/Cseti/LTX2.3-22B_IC-LoRA-CrossView-Warp) | [GitHub - ComfyUI-CrossViewWarp](https://github.com/cseti007/ComfyUI-CrossViewWarp)

LTX-Video 2.3（22B）向けに公開されたIC-LoRAで、1本の動画とカメラのオフセット（ずらし量）を入力するだけで、あたかも別の位置から撮影したかのような視点違いの映像を生成できる。通常のLoRAがモデルの重みを書き換えてスタイルなどをグローバルに変化させるのに対し、IC-LoRA（In-Context LoRA）は参照データを「文脈（コンテキスト）」として入力し、元のシーンのアイデンティティを保ちながら狙った変換だけを行う手法。今回のケースでは、元動画を新しい視点へ深度情報を使って再投影（ワープ）し、元のカメラでは写っていなかった部分をマゼンタ色の穴として明示した「条件動画」を作り、それを参照コンテキストとしてIC-LoRAに読み込ませることで視点変換を実現している。専用のComfyUIカスタムノード「ComfyUI-CrossViewWarp」も同時公開されており、被写体を囲む3Dの球体UI上でカメラの位置をドラッグして直感的に操作できるほか、右クリックでキーフレームを打てば滑らかなカメラワークも生成可能。学習データの範囲に対応する形で、水平方向は±45度、垂直方向は+30度/−15度あたりが安定して機能する目安（黄色ゾーンの±65度までは画質が落ちつつも動作）。ただし現状はv0.9のプルーフオブコンセプト（技術検証)段階と位置付けられている。

### Mage-VL - 圧縮動画ストリームをそのまま読めるMicrosoftの軽量マルチモーダルモデル

*公開: 2026-08-01*

[Mage 公式サイト](https://microsoft.github.io/Mage/) | [GitHub - microsoft/Mage](https://github.com/microsoft/Mage)

Microsoftが公開した、画像・動画理解向けのコーデックネイティブなマルチモーダル基盤モデル。最大の特徴は、動画をいったん全フレームにデコードしてから処理する従来型とは違い、H.264/HEVCなどの**圧縮済みコーデックストリームをそのまま**読み込める点。専用のビジュアルエンコーダ「Mage-ViT」はゼロから学習されており、Iフレームのパッチは保持しつつ、コーデックがビットを割いたPフレームのパッチだけを選択的に使うことで、視覚トークン数を75%以上削減している。デコーダにはQwen3-4Bを採用し、全体で4Bパラメータというコンパクトなサイズながら、静止画タスクではQwen3-VL-4Bに匹敵し、動画タスクでは自社の15B規模のPhi-4-reasoning-visionを上回る性能を報告。従来コーデック動画に加え、ニューラルコーデック(DCVC-RT)や、イベント駆動型のストリーミング実況にも対応する。推論速度は最大3.5倍高速化されており、Apache-2.0ライセンスでHugging Faceに公開されている。

### ComfyUI-ModelResolver - 足りないモデルを自動で見つけてくれるカスタムノード

*公開: 2026-08-01*

[GitHub - 21omen/ComfyUI-ModelResolver](https://github.com/21omen/ComfyUI-ModelResolver)

ComfyUIのワークフローで「モデルが見つかりません」というエラーに悩まされがちな問題を解決するカスタムノード。ミュート・バイパス・未接続のノードを無視して、実際に実行に必要なモデルだけを解析する賢いグラフ解析が特徴。CivitaiとHugging Faceの両方を横断的に自動検索し、複数ソースで同じファイルが見つかった場合はSHA256ハッシュで重複を排除してくれる。ダウンロード完了時にはSHA256/MD5のチェックサム検証も行われるため、壊れたファイルや偽物を掴む心配がない。`custom_nodes/`に配置すれば、ワークフロー内の「Model Resolver」パネルから欠落モデルの確認・検索・ダウンロードまで一気通貫で完結する。

## 2026年7月

### 高速・省メモリなVAEデコーダ「PrunaVAED」登場、LTX-2.3向けにComfyUIも即対応

*公開: 2026-07-31*

[Hugging Face - PrunaAI/PrunaVAED](https://huggingface.co/PrunaAI/PrunaVAED) | [ComfyUI Wiki](https://comfyui-wiki.com/ja/news/2026-07-28-pruna-vaed-ltx-vae-decoder)

PrunaAIが公開した、LTX-2.3系列の動画生成モデル向けVAEデコーダ。既存のデコーダをプルーニング（枝刈り）・再学習・蒸留することで効率化した「差し替えるだけで使える」高速版デコーダで、conv_inからup_blocks.0まではオリジナルとビット単位で同一の出力を保ちつつ、up_blocks.1以降を軽量化しているのが技術的なポイント。効果は**デコード速度が約1.7〜2.1倍、ピークVRAM使用量が約50%削減**と大幅な改善でありながら、潜在表現(latent)自体には手を加えていないため画質はオリジナルとほぼ変わらない。diffusersのLTX-2.3蒸留2段階パイプラインに対応しているほか、ComfyUIでも公開直後から利用可能になっている。

### MiniMax-H3 - タスクとモダリティの境界を壊すオープン動画生成モデル

*公開: 2026-07-31*

[MiniMax公式ブログ](https://www.minimax.io/blog/minimax-h3) | [ModelScope](https://modelscope.cn/models/MiniMax/MiniMax-H3/summary)

MiniMaxが公開したオープンウェイトの動画生成モデル。最大の特徴は、テキスト・画像・動画・オーディオを1つのモデルで同時に理解し、映像と音声が揃った完成クリップを1回の生成で出力できる点。最大2K解像度・最長15秒・24fps（映画やテレビと同じフレームレート）でネイティブなステレオ音声付き動画を生成できる。既存動画の一部だけ編集したり、あるクリップのモーションを別のクリップへ転送したりする編集機能も搭載。価格は2K出力で1秒あたり0.14ドル、768pで0.10ドルと比較的低コストで、広告・ブランディング・EC・プロダクトデザイン・UI/UX・ゲーム制作など幅広い用途を想定している。
