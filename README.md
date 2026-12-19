# sokuryo

iOS アプリ「測量士補」(測量士補試験の学習アプリ)の公開情報(サポート・プライバシーポリシー・利用規約)。GitHub Pages(公開リポジトリ taaaaho/sokuryo の `main` ブランチの `/docs`)で公開している(2026-12-19 公開)。App Store のアプリ ID は 6849127442。

- サポート: https://taaaaho.github.io/sokuryo/
- プライバシーポリシー: https://taaaaho.github.io/sokuryo/privacy.html
- 利用規約: https://taaaaho.github.io/sokuryo/terms.html

アプリ本体は `../sokuryo`。アプリの設定画面はこの3つの URL を開く(`sokuryo/Sankaku/Settings/TweaksScreen.swift` の `SiteLinks`)。

## 直すとき

- ページは手書きの HTML(`docs/*.html`)と `docs/style.css`。ビルドは要らない。`docs/icon.png` はアプリのアイコンを 256px に縮めたもの(`sokuryo/Scripts/make_icon.py` を直したら作り直す)
- App Store へのリンク(`https://apps.apple.com/jp/app/id6849127442`)とスマートアプリバナー(`apple-itunes-app`)は `docs/index.html` にある
- 価格(¥980)・問題数(10回280問・一問一答650問・計算ドリル21種類)・無料の範囲(55問など)を変えたら、`docs/index.html` の冒頭・表・FAQ(本文と JSON-LD の両方)と `sokuryo/app_store_listing.md` を直す
- 「試験の基本」の表は、毎年12月の受験案内(国土地理院 https://www.gsi.go.jp/LAW/SHIKEN/ の「令和◯年 測量士・測量士補試験について」)で確かめて書き換える。受験者と合格率の表も、6月の合格発表のあとに1行足す
- 国土地理院の名前は、試験の説明・出典・「関係がない」の注記にだけ書く。アプリの名前・見出しに使わない(`sokuryo/app_store_listing.md` 0章)

本アプリは個人が制作した非公式の学習アプリで、国土地理院とは関係がなく、その承認や推奨を受けたものではありません。
