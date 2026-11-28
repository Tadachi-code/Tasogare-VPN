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
│   ├── NAudio.Asio.dll
│   ├── NAudio.Core.dll
│   ├── NAudio.Midi.dll
│   ├── NAudio.Wasapi.dll
│   ├── NAudio.WinMM.dll
│   ├── NAudio.dll
│   ├── study.deps.json
│   ├── study.dll
│   ├── study.exe
│   ├── study.pdb
│   └── study.runtimeconfig.json
│
└── manifest.json


```
## 使い方
- chrome(又はedge)の拡張機能に.zipをそのままいれる。
- popupのon/offボタンは意味ない。
- 対象URLは`./manifest.json`の
```json
[
  "content_scripts": [
    {
      "matches": [
        "https://example.com",
        "https://examples2.com"
      ],
      "js": ["js/DOMcontent.js"]
    }
  ]
]
```
のように記述。
## publishについて
`study.exe`で音量をMaxにする(Winのみ対応)
対応規格
- midi
- asio
- wasapi