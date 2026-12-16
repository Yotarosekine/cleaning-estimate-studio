# SNB 清掃見積

清掃見積・作業時間算出ツールの GitHub Pages 版です。

## 公開サイト

https://yotarosekine.github.io/cleaning-estimate-studio/

## 主な機能

- Excel・CSV・PDF資料の取込、図面の範囲・縮尺計測
- 清掃仕様書案、種別別の基準時間、松竹梅の時間倍率
- 月実働日数の直接入力、器具数優先のトイレ積算、各作業最低5分
- 清掃・移動・ロボット保守工数、原価・値引き・粗利益の計算
- 人員配置確認、見積書PDF、社内用Excel、CSV出力
- この端末での案件保存・版履歴・原価表の保存
- ChatGPTと相談用ファイルを交換する、追加のAI APIを使わない確認手順
- Foxitで編集した範囲注釈付きPDFの再取込

## 保存先と原価表

GitHub Pages版はブラウザ内の保存領域を使用します。案件、アップロード資料、内部委託原価はリポジトリに含めません。ブラウザの保存データを消すと端末履歴も消えます。定期的に「見積データを保存」で保管してください。別の端末へ引き継ぐ際は図面の原本も保管してください。

ログイン保存・利用者別の非公開原価表は既存サイトで利用できます。保存場所は別です。

https://snb-cleaning-estimate-studio.foamymonkey.chatgpt.site/

## 公開設定

Settings → Pages → Deploy from a branch → main / (root)

`index.html`、`favicon.svg`、`.nojekyll`で動作します。PDF・Excel等の読取ライブラリはcdnjsから読み込みます。
