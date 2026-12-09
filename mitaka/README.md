# mitaka/

Mitaka (国立天文台) で読み込める星座線データである。Astro_Commons のデータを Mitaka の定義 JSON 形式へ変換した派生データであり、Mitaka 本体同梱のデータを含まない。

## ファイル

- `constellation_lines.json`: 星座線 (標準)、88 星座、673 線分。頂点は `HIP_<番号>` 参照方式。
- `constellation_lines_ja.json`: 星座線 (日本式)、88 星座、772 線分。
- `ATTRIBUTION.md`: 出典と変換方法。主入力は Astro_Commons の `hip/hip_constellation_line.csv` (CC BY 4.0) である。
- `validation_report_constellation_lines.md` / `validation_report_constellation_lines_ja.md`: 検証レポート。

## ライセンス

CC BY 4.0 (Astro_Commons と同じ)。出典として Astro_Commons を明記すること。

## 読み込み方法

Mitaka 1.7.4a の番組 INIT で `LoadAsterismFile()` と `DefAsterismCollection()` により読み込む。詳細は `ehjivh/Mitaka-planetarium` の仕様書を参照すること。

## 注意

- 星座境界線は再配布条件が未確認のため、このディレクトリには含めていない。
- うみへび座の 3 線分は Astro_Commons 内の 2 ファイル間で座標が一致しない。推測修正はせず、検証レポートに記録してある。
