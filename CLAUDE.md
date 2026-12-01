# CLAUDE.md — japan-city-population-count

## このリポジトリの目的
地図上で選んだ市区町村の人口を合算する Web アプリ（`index.html` 1枚と `japan_all.geojson`）。GitHub Pages で公開中（https://mgeog.github.io/japan-city-population-count/）。

## セッションの始め方・終え方
- 最初に `HANDOFF.md` を読み、作業の終わりに更新する。

## 判断の既定値と原則
- 公開中のため、`main` には直接プッシュせず、ブランチとプルリクエストで変更する。
- `japan_all.geojson`（約21MB）を差し替えるときは、出典と加工手順を README に記す。
- 市区町村の境界・コードの対応は `mgeog/jp-municipality-crosswalk` と整合させる。
