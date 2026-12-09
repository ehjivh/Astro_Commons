# stellarium/

Stellarium（25.4 で確認したスカイカルチャ形式）で使える星座線データと、季節別観望天体のスクリプトである。Interstellar Console（ISC）専用の設定ファイルではなく、Stellarium 単体で利用できる形に作成した。

## スカイカルチャ（星座線）

- `misato_standard/index.json`: 標準の結び方。88星座、673線分
- `misato_japanese/index.json`: 日本式の結び方（藤井旭氏の結び方に基づく Astro_Commons の日本式データ）。88星座、772線分

いずれも Astro_Commons の `hip/hip_constellation_line.csv` / `hip/hip_constellation_line_ja.csv`（CC BY 4.0）から生成し、線分の多重集合が入力と一致することを検証済みである。星座名は Astro_Commons の `constellation/name/name.csv`（ラテン語名・日本語名）による。線と名称のみで、星座絵・説明文は含まない。

### 導入方法

1. フォルダ（`misato_standard` または `misato_japanese`）ごと、Stellarium のユーザーデータディレクトリ配下の `skycultures/` へコピーする（Windows では `%APPDATA%\Stellarium\skycultures\`）
2. Stellarium を起動し、表示設定の「星空の文化」で該当カルチャを選択する

注意：`index.json` は最小構成であり、Stellarium 実機での読込確認は未実施である。確認結果は本 README に追記する。

## スクリプト

`scripts/` 配下の `.ssc` は、Stellarium のユーザーデータディレクトリ配下の `scripts/` へコピーし、スクリプトコンソールから実行する。

- `setConstellationAll.ssc` / `unsetConstellationAll.ssc`: 全星座の選択・解除
- `setEclipticConstellationAll.ssc`: 黄道星座の選択
- `objects_spring.ssc` ほか6件: 季節別の観望天体を1件ずつ選択していくツアー（各5秒）。ISC の季節別観望天体リストから生成した

## ライセンス

- スカイカルチャのデータ（`index.json`）: CC BY 4.0（出典は Astro_Commons）
- スクリプト（`scripts/`）: GPLv3。Copyright (C) 2025-2026 Misato Observatory
