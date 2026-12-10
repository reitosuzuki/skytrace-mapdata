# skytrace-mapdata

Offline world map data for SkyTrace (OpenStreetMap / Protomaps).

機内でも使えるフライト記録アプリ「SkyTrace」が、初回にダウンロードする世界地図のデータを置く場所です。
アプリのコードはここにはありません。

## 中身

[Releases](../../releases) に、次の 2 つのファイルを載せています。

| ファイル | 内容 |
|---|---|
| `world.pmtiles` | 世界全域のベクター地図（[PMTiles](https://github.com/protomaps/PMTiles) 形式、最大ズーム 7、約 180 MB） |
| `manifest.json` | 版・容量・SHA-256・元データ |

最新版は常に次の URL で取れます。

- https://github.com/reitosuzuki/skytrace-mapdata/releases/latest/download/manifest.json
- https://github.com/reitosuzuki/skytrace-mapdata/releases/latest/download/world.pmtiles

## 作り方

Actions の「Release world map」を手動で実行すると、[Protomaps](https://protomaps.com/) の日次ビルドから世界全域を切り出し、Releases に載せます（`.github/workflows/release-map.yml`）。

## ライセンスと出典

地図データは © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors のデータを基にしており、[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/) で提供されます。タイルの作成には [Protomaps](https://github.com/protomaps/basemaps) を使っています。

Map data © OpenStreetMap contributors, available under the Open Database License (ODbL). Tiles built with Protomaps.
