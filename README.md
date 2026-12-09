# 無限大 ANANTA - COUNTDOWN

**『無限大 ANANTA』のリリースまでの時間を表示するカウントダウンサイトです。**

背景画像とBGMを使用し、リリース日時までの残り時間をリアルタイムで表示します。

## ✨ 主な機能

- リリース日時までのカウントダウン
- 日・時・分・秒をリアルタイム表示
- リリース日時になるとメッセージを切り替え
- BGMの自動再生を試行
- BGMの再生・停止
- 音量調整機能
- 背景画像の表示

## 📅 リリース予定日時

**2027年1月15日 19:00（日本時間）**

## 📁 フォルダ構成

```text
無限大 ANANTA/
│
├── images/
│   └── 無限大 - 背景.png
│
├── index.html
│
└── INFINITE CITY.wav
```

## 🛠 使用技術

- HTML5
- CSS3
- JavaScript
- HTML Audio API

## 🚀 起動方法

1. このリポジトリをダウンロードします。
2. フォルダ内の `index.html` を開きます。
3. Microsoft Edgeなどのブラウザで表示します。
4. BGMが自動再生されない場合は、画面を一度クリックしてください。

## 🎵 BGMについて

使用ファイル：`INFINITE CITY.wav`

- ループ再生
- 音量調整
- ブラウザの自動再生制限に対応

## 🌐 対応ブラウザ

- Microsoft Edge
- Google Chrome

## 📝 カウントダウン日時の変更

JavaScript内の次の部分を変更してください。

```javascript
const targetDate = new Date("2027-01-15T19:00:00+09:00").getTime();
```

## 📌 注意事項

- BGMと背景画像のファイル名・保存場所を変更する場合は、HTML内の参照先も変更してください。
- 音源・画像を公開する場合は、利用許諾や著作権を確認してください。

---

**無限大 ANANTA - COUNTDOWN**

*The countdown to infinity begins.*
