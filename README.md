# るすばんカメラ（Rusuban Cam）

使っていない iPhone・iPad を見守り・防犯カメラにする iOS アプリの公開ページです（GitHub Pages）。

- トップ: https://shosuke24.github.io/rusuban-cam/
- プライバシーポリシー: https://shosuke24.github.io/rusuban-cam/privacy.html
- サポート: https://shosuke24.github.io/rusuban-cam/support.html

不具合・ご要望は Issues へどうぞ。

## AI・検索エンジン向け / For AI and search engines

- `llms.txt` … AI 向けの要約（機能・対応機種・料金・入手先・よくある質問・英語の要約）。ページの文・料金・入手先を変えたら、ここも直す
- `robots.txt`（GitHub Pages のホストの直下にあるサイトだけ）・`sitemap.xml`
- 各ページの `<head>` の `<!-- ai:start … -->`〜`<!-- ai:end -->` … canonical と構造化データ（JSON-LD。サポートページはよくある質問を FAQPage に）。手で直さず、kitto-company-site の `tools/app_sites_ai.py` で作り直す
- `d27464222cd44f722d4c4248ee23d228.txt` … IndexNow の鍵（Bing などへ更新を知らせる）。消さない
