## YouTube に関するメモ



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
