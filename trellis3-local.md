# TRELLIS.3はローカルPCで使える？ 重みの公開状況とGPUの条件

*公開: 2027-01-01*

**公式の公開ファイルだけでは、まだ手元のPCで3Dモデルを生成できません。** Microsoftは形状を生成する推論コードとブラウザ用の画面を公開しましたが、[公式READMEの「Pretrained Weights」](https://github.com/microsoft/TRELLIS.3#-pretrained-weights)によると、学習済みの重みは公開に承認が必要な段階です。公式のダウンロード先は確認できませんでした。

## GitHubからダウンロードすると、どこまで進める？

環境を用意してコードを入れるところまでは進められます。止まるのは、生成に使うモデルを読み込むところです。

たとえば公式のWebデモは、手元のPCで次のコマンドを実行して起動する仕組みです。

```bash
python app.py --checkpoint "$TRELLIS3_CHECKPOINT"
```

ここで指定するのは、**学習済みの重みと推論用の設定一式が入ったフォルダ**です。リポジトリにある `configs/shape.json` に書かれているのはモデルの構造だけです。このファイルを指定しても、学習結果が入っていないので生成は始まりません。

## 手元のGPUで動く？ 何GBあればいい？

[公式の導入手順](https://github.com/microsoft/TRELLIS.3#️-installation)で確認できる条件を整理しました。

- **GPU** はBF16形式の計算に対応したNVIDIA製。最低VRAM容量は記載されていません。16GBや24GBのカードでどの解像度まで生成できるかは未確認です。
- **OSと実行環境** はLinuxとPython 3.12。公式の手順はUbuntu向けです。WindowsやMacでそのまま動くという案内はありません。
- **開発環境** はCUDA版のPyTorchとtorchvision、対応するCUDA Toolkit、CuMeshをビルドするC++コンパイラ、描画用のMesa EGLが必要です。

よく目にする「VRAM 24GB以上」は[前作TRELLIS.2の公式要件](https://github.com/microsoft/TRELLIS.2#️-installation)です。.3用にGPUを買うなら、重みの公開後に、使いたい解像度でのピークVRAMと生成時間を確認してから判断するのがよさそうです。

## 画像を外部に送らずに使える？

公式実装は画像処理もローカルで行い、外部の画像APIは使いません。ただし、初回には補助モデルの取得が必要です。

[Qwen3-VL](https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct)、[DINOv3](https://huggingface.co/facebook/dinov3-vitl16-pretrain-lvd1689m)、[RMBG-2.0](https://huggingface.co/briaai/RMBG-2.0)を使います。後ろの2つはHugging Faceでアクセスを申請し、実行環境で `hf auth login` を済ませます。この申請で入手できるのは補助モデルだけです。

業務で使う場合はライセンスにも注意。TRELLIS.3のコードはMITですが、背景除去に使うRMBG-2.0の公開重みは非商用向けです。

## TRELLIS.3で何が変わる？

たとえば、マグカップの形は気に入ったけれど、取っ手だけ角ばった形に変えたい。TRELLIS.3では取っ手の周辺を指定し、カップ本体の形を残したまま、その範囲を作り直せます。全体を作るときも一部分を直すときも、同じモデルを使います。

[研究ページ](https://microsoft.github.io/TRELLIS.3/#workflows)では、AIエージェントが途中結果を見て次に直す場所を決める例も紹介されています。市場の街並みなら、先に道がつながるように複数の街区をまとめて作り、その後で店先を一軒ずつ作り込む、という手順です。

**今回公開されたコードの範囲は形状生成です。** 研究デモのようにエージェントが修正を繰り返す工程まで、公開のWeb画面から試せるわけではありません。

- 入力はテキストのみ、画像のみ、または両方。同じ物体の正面や側面、細部のアップなどを最大8枚まで組み合わせられます。
- 形状の解像度は512³、1024³（初期値）、2048³。これは3D空間をどれだけ細かく分けるかを示す数値です。
- 出力はテクスチャの付いていないメッシュ（`mesh.ply`）と確認用の動画・静止画などです。[論文](https://arxiv.org/html/2612.49085v1)でも、材質の生成は今後の課題に挙げられています。

## 今すぐローカルで試すなら

画像から色や金属感、表面の粗さまで付いた3D素材を作りたいなら、[TRELLIS.2](https://github.com/microsoft/TRELLIS.2)にはすでに[公式の学習済みモデル](https://huggingface.co/microsoft/TRELLIS.2-4B)があり、PBRマテリアル付きのGLBを書き出せます。

TRELLIS.3を待つ場合は、まず[公式README](https://github.com/microsoft/TRELLIS.3)の「Pretrained Weights」に本体の配布先と利用条件が掲載されたかをチェックしてください。この記事は公開資料に基づく調査で、実機での生成テストは行っていません。
