# Marmor（仮称）
論文PDFを読みながら単語を集め、練習するツール。PC版Chrome向け。

## 起動
- 公開: このフォルダの全ファイルをGitHub Pagesなどに置く
- 手元で試す: このフォルダで `python3 -m http.server` を実行し、http://localhost:8000 を開く

## 操作
- クリック・ドラッグ：調べる ／ 右クリック：登録・解除

## 練習
- 今日：○の語は次回から出ない
- 過去：かるた（数字キー1〜6でも回答可）

## データ
- 記録は利用者のブラウザ内に保存
- 英和辞書: EJDict-hand（パブリックドメイン）
- 類語: WordNet 3.1（LICENSE-WordNet.txt）

## ライセンス
アプリ本体は MIT License（LICENSE）。次のものはそれぞれのライセンスに従います。
- dict.js：EJDict-hand（パブリックドメイン）
- syn.js：WordNet 3.1（LICENSE-WordNet.txt を同梱して配布）
- PDF.js（CDNから読み込み）：Apache License 2.0
- IM Fell English、Shippori Mincho B1（Google Fonts）：SIL Open Font License 1.1
