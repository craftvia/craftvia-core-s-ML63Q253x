# CraftVia Core-S ML63Q253x

[English](README.md) · [CraftVia共通ドキュメント](https://github.com/craftvia/craftvia-docs)

この文書は[英語版README](README.md)の日本語訳です。

![CraftVia Core-S ML63Q253x v1 Rev0の3D CADレンダリング](docs/images/3D_PCB1_2026-12-01.webp)

*Rev0のCAD画像 · [表面](docs/images/2D_PCB1_front_2026-12-01.webp) · [裏面](docs/images/2D_PCB1_back_2026-12-01.webp)*

CraftVia Core-S ML63Q253xは、25.4 mm角のCore-S v1マイコン基板です。Rev0の標準構成では、ROHM ML63Q2537-NNNTB（TQFP48）、安定化された3.3 V入力、40 MHzのHXT水晶、32.768 kHzのXT水晶を使用します。

ML63Q2537は、ロームのSolist-AI™マイコンです。内蔵のAIアクセラレータ「AxlCORE-ODL」は、オンデバイスでの学習と推論に対応します。[ローム製品情報](https://www.rohm.co.jp/products/micon/solist-ai/ml63q2500-group/ml63q2537-nnntb_tray_-product)

Rev0は2026年11月30日（JST）に試作製造用として凍結し、試作基板を発注済みです。実機検証は未実施です。標準構成は `external_hxt_xt` で、ML63Q2534および内蔵クロック構成は候補です。

## 仕様

[ルートのCore定義YAML](core-s-ml63q253x-v1-rev0.yaml)が外部仕様の正本です。接点の割り当て、電源範囲、クロック構成、補助GPIO、開発用アクセスを定義します。基板製造と部品実装には凍結済みのCAD・製造データを使用します。

N1～N3はリセットとSWD用です。通常時はN4（BRMPN）を駆動しないでください。N7/N8はCANコントローラーのロジック信号で、CANバスへの接続には外付けトランシーバーが必要です。ホスト側でこれらの接点につながるUSB経路は分離してください。

## Rev0製造データ

- [編集可能なEasyEDAプロジェクト](source/CraftVia-Core-S-ML63Q253x-v1-Rev0/)と[プロジェクトアーカイブ](source/CraftVia-Core-S-ML63Q253x-v1-Rev0.epro2)
- 25.4 mm角、4層、板厚1.60 mm（公称）の基板用[Gerber ZIP](fabrication/Gerber.zip)
- 標準構成の[SMT用BOM](assembly/BOM.csv)、[部品座標](assembly/CPL.csv)、[組立図](assembly/Assembly.pdf)
- [回路図](docs/Schematic.pdf)、[PCBレイヤー図](assembly/PCB-Layers.pdf)、[SHA-256チェックサム](SHA256SUMS.txt)

BOMと部品座標は上面SMTの19点が対象です。J1～J7は手実装、C10とJ8はDNP、TP1～TP5は部品を取り付けないテスト接点です。発注前に発注先の製造・実装プレビューを確認してください。

## ライセンス

ハードウェア設計ファイルには[CERN-OHL-P-2.0](LICENSE)が適用されます。ドキュメントのライセンスは[CraftViaライセンスガイド](LICENSES/README.ja.md)、CraftViaの名称・標章の使用は[商標ポリシー](LICENSES/TRADEMARK_POLICY.ja.md)を参照してください。

Solist-AI™は、ローム株式会社の商標または登録商標です。
