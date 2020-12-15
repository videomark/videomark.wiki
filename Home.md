# Web VideoMark Wiki
short url of this page: https://urls.jp/vmw

[Web VideoMark プロジェクト](https://vm.webdino.org/) に関するドキュメント共有のための Wiki です。
実装コード自体に関しては各リポジトリの README などを参照してください。

## 設計や仕様について

- サービス毎の対応状況、制限事項は Web VideoMark サイトの仕様ページに記載
  - https://vm.webdino.org/spec
  - 各サービスに関するメモは [YouTube](YouTube) などサービス名毎のページに記載
- Sodium ログ仕様は計測用のスクリプト sodium.js の READEM を参照
  - https://github.com/videomark/videomark/tree/master/packages/sodium
- Salt DB 仕様は Sodium ログからの変換ツール transformer の README を参照
  - https://github.com/videomark/sodium-transformer

## テストについて

- 試験などに使うサンプル動画例は [Sample Video](Sample-Video) ページに記載
- タブレットで計測する場合は Web VideoMark ブラウザに以下の設定をしておくとよい
  - データセーバー = オフ
  - サイトの設定 -=> すべてのサイト => メディア => 自動再生 = オン
