<p align="right">
  <a href="README.md"><kbd>简体中文</kbd></a> &nbsp; <a href="README.en.md"><kbd>English</kbd></a> &nbsp; <kbd><b>日本語</b></kbd>
</p>

![七里ヶ浜ウォーキングシミュレーター](logo.png)

# 七里ヶ浜ウォーキングシミュレーター

七里ヶ浜 V5.4 をベースにした散策体験と Blender シーン素材。Godot 製 Windows 実行版と Blender プロジェクトをまとめて公開しています。引き継ぎ資料は含まれていません。

![海辺のシーン](docs/beach_anime.png)

## ダウンロード

| 内容 | ファイル | サイズ |
| --- | --- | --- |
| Blender シーン | [Shonan_V5.4_Blender.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Blender.zip) | 1.84 GB |
| ゲーム本体（exe / pck / 説明 / スクリーンショット / Credits） | [Shonan_V5.4_Game_Core.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Core.zip) | 328 MB |
| ゲームデータ A（data 直下のファイル） | [Shonan_V5.4_Game_Data_A.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Data_A.zip) | 1.63 GB |
| ゲームデータ B + マップ（data サブフォルダ / map） | [Shonan_V5.4_Game_Data_B_Map.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Data_B_Map.zip) | 1.49 GB |

3 つの Game 圧縮ファイルを**同じフォルダ**に解凍すると、完全な `Shonan_V5.4_动画漫游` フォルダが復元されます。Blender パックは単体で解凍できます。

![校門のシーン](docs/gate_anime.png)

## 操作

- `从海滩开始.cmd`：海を望むカメラ位置から開始。`Shonan.exe`：オリジナルの西門から開始。
- WASD で移動、マウスで見回す、ホイールで視野を調整、ホイール押し込みでリセット。
- F6 でアニメ調 / 従来のシェーディングを切り替え、F で画質切替、F3 でフレームレート表示、G はグレースケール確認（通常プレイ時はオフのまま）。
- N でフリーフライト（Space で上昇、Ctrl で下降）、H で UI 非表示、B でツアー、F7 で次の地点へ、Esc で一時停止後 Q で終了。

## Blender シーン

`Shonan_V5.4.blend` を開くと、画像はすべてプロジェクトにパック済みです。単位はメートル、X が東、Y が北、Z が上。テンキー 0 でカメラビューに切替、タイムラインにフレーム番号を入力して各地点を確認できます：20 海岸、40 校名、60 教室、80 西門、100 駅前、120–160 線路沿い、180 河口、220 線路沿い全景。

## 再現範囲と今後の展開

![七里ヶ浜の実際の範囲](docs/map-coverage.jpg)

シーンは七里ヶ浜駅、七里ヶ浜高校、鎌倉高校前駅の間にある実際の海岸と鉄道沿線を下敷きにし、東は Pacific DRIVE-IN 付近まで、さらに東へ約 150 m、北東には斜面と住宅を背景として確保しています。地図の緑線は現在探索できる範囲（約 0.28 km²）、金線は今後地形・斜面・街並みの輪郭を補うことが推奨される外周で、現時点では歩行可能区域ではありません。青い点は既存の単体モデル、オレンジの丸は部分的な改修候補、ピンクは V4 で既に独立した詳細モデルがある箇所です。背景地図は国土地理院の地理院タイル、道路網は OpenStreetMap contributors、建物は本プロジェクトの 666 件のモデルリストに基づいています。

このプロジェクトをオープンソースにしたのは、ここで止まってほしくないからです。続けてくださる方がいれば、金線に沿って外周の地形・斜面・街並みを補い、歩ける範囲を東や北東へ広げ、七里ヶ浜全体を少しずつつなげていってください。上記の出典ライセンスと免責事項を守っていただければ、改変・補完・再配布を歓迎します。この海岸を、より多くの人がゆっくり歩き切れますように。

## 制作とクレジット

制作：本人と友人の JJ。補助モデル：GPT 6.3 Astra。

本作は非公式の作品であり、沿線の各機関・鉄道・駅・学校などが関与または承認していることを示すものではありません。地理データは神奈川県の航空レーザー測量データ（CC BY 4.0）、PLATEAU 3D 都市モデル、国土地理院の地理院タイルに基づいています。素材と空は Poly Haven（CC0）より。フォントおよび Godot のライセンス全文はゲームパック内の `Credits/` にあります。現地のナビゲーション、施工測量、商用素材として使用しないでください。

カバーはフラットベクター風のイラスト（AI 支援で生成、人物と制服は公式設定を参考にした非公式のファンアート）です。スクエアアイコンは純粋なベクター再描画で、構図は 663highland 氏が撮影した七里ヶ浜高校の写真（CC BY-SA 4.0、Wikimedia Commons）を参考にしており、同じく CC BY-SA 4.0 で共有しています。

## 免責事項

- 本作は非公式の個人作品であり、沿線の機関・鉄道・駅・学校などの関与や承認を示すものではありません。標識と名称は場所の識別のみを目的としています。
- 個人の学習・研究・鑑賞および非営利の体験に限ります。権利者の許諾なく、商業利用・商用素材・商業配布に使用することはできません。
- シーンは芸術的な近似であり、現地のナビゲーション、乗車案内、施工測量、線路の安全判断、または任意の時点における実際の状態の証明として使用しないでください。
- 添付ファイルは元のプロジェクトと Godot のエクスポートファイルであり、インストーラー、バンドルソフト、悪意のあるスクリプトは含まれていません。`Shonan.exe` は Godot ゲーム本体ですので、ダウンロード後にご自身でセキュリティスキャンを行うことをお勧めします。
- 地理データと素材の出典はパック内の `Credits/` を参照してください：神奈川県航空レーザー測量データ（CC BY 4.0）、PLATEAU、国土地理院、Poly Haven（CC0）など。

リリースページ：[v2.0.0](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/tag/v2.0.0)
