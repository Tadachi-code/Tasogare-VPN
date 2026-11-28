# 概要
VPNと称したトラップ

## 構造
```
/
├── audio/
│   └── sound.mp3
│
├── html/
│   └── popup.html
│
├── js/
│   ├── DOMcontent.js
│   └── popup.js
│
├── images/
│   ├── mark_batsu.png
│   ├── tasogare_128.png
│   ├── tasogare_256.png
│   └── tasogare_512.png
│
├── publish/
│   ├──

```
## 使い方
chrome(又はedge)の拡張機能に.zipをそのままいれる
popupのon/offボタンは意味ない
対象URLは`./manifest.json`の
```json
[
  "content":{
    "match": [
      "https://example.com",
      "https://example2.com"
    ]
  }
]
```
のように記述。