# Web VideoMark Wiki
short url of this page: https://urls.jp/vmw

[Web VideoMark プロジェクト](https://vm.webdino.org/) に関するドキュメント共有のための Wiki です。
実装コード自体に関しては各リポジトリの README などを参照してください。

## 設計や仕様について

- サービス毎の対応状況、制限事項は Web VideoMark サイトの仕様ページを参照
  - https://vm.webdino.org/spec
- Sodium ログ仕様は計測用のスクリプト sodium.js の READEM を参照
  - https://github.com/videomark/videomark/tree/master/packages/sodium
- Salt DB 仕様は Sodium ログからの変換ツール transformer の README を参照
  - https://github.com/videomark/sodium-transformer

## テストについて

- 試験などに使うサンプル動画例は [Sample Video](Sample-Video) ページを参照
- タブレットで計測する場合は Web VideoMark ブラウザに以下の設定をしておくとよい
  - データセーバー = オフ
  - サイトの設定 -=> すべてのサイト => メディア => 自動再生 = オン


## YouTube の Representation List 確認

note: 要更新。2020/11 現在、仕様変更により得られなくなっている

YouTube はコンソールに下記を貼り付けると用意されている Representation リストが得られる。但しこれはコンソールで簡単に確認するためのもので、Web VideoMark で実装している取得方法ではない (YouTube サーバに HTTP リクエスト送る処理は実装していない) ことに注意。

```
if (document.querySelector('#movie_player').getVideoData) {
  videoid = document.querySelector('#movie_player').getVideoData().video_id;
} else if (document.getElementById("movie_player").getPlayerResponse) {
  videoid = document.getElementById("movie_player").getPlayerResponse().videoDetails.videoId;
} else if (getPlayer) {
  videoid = getPlayer().getVideoData().video_id;
} 

info = await (await fetch("https://www.youtube.com/get_video_info?video_id="+videoid)).text()
adaptiveFmts = decodeURIComponent(info.split("&").filter(str => str.startsWith("adaptive_fmts=")).map(str => str.substring("adaptive_fmts=".length))).split(",")
itagList = adaptiveFmts.map(fmt => fmt.split("&").filter(str => str.startsWith("itag="))[0]).map(str => str.substring("itag=".length))
bitrateList = adaptiveFmts.map(fmt => fmt.split("&").filter(str => str.startsWith("bitrate="))[0]).map(str => str.substring("bitrate=".length))
sizeList = adaptiveFmts.map(fmt => fmt.split("&").filter(str => str.startsWith("size="))[0]).filter(v => v).map(str => str.substring("size=".length))
fpsList = adaptiveFmts.map(fmt => fmt.split("&").filter(str => str.startsWith("fps="))[0]).filter(v => v).map(str => str.substring("fps=".length))
console.log(itagList, bitrateList, sizeList, fpsList)
```
