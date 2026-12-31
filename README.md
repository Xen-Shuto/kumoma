# 雲間飛行

行き先は、空で決める。

**[▶ ブラウザで遊ぶ](https://xen-shuto.github.io/kumoma/)**

![タイトル画面。滑走路に停めた赤と白の飛行機と、パイロットの少女](screenshots/title.jpg)

小さな飛行機で浮島のあいだを飛び、気になった島に降りて歩き、また飛び立つゲームです。敵も制限時間もありません。

> ある日、突然重力が狂った。<br>
> 地上は崩壊して宙へと舞い、浮遊島となった。<br>
> 海や地上があった場所は、雲海の遥か下。

## 遊び方

ブラウザで[公開ページ](https://xen-shuto.github.io/kumoma/)を開くと、そのまま遊べます。インストールは不要です。

- WebGL 2 に対応した、新しめのブラウザが必要です。
- 最初に約 30 MB を読み込みます。
- PC ではキーボードとマウス、スマホではタッチで操作します。
- 効果音は、はじめは OFF です。タイトル画面か、右上のスピーカーのボタンで ON にできます。
- 動きが重いときは、一時停止の「設定」で画質を「軽量」にしてください。

### はじめての飛行

1. 「はじめから」を選ぶと、家の前に立っています。滑走路の飛行機まで歩き、**E** で乗ります。
2. **Space** で離陸します。
3. 島に近づいて着陸の案内が出たら、**E** を押すと自動で着陸します。途中でもう一度押すと、やめられます。
4. 止まったら **E** で降りて、島を歩けます。

スマホでは、画面に出るボタンを押します。

![雲海の上を飛ぶ飛行機。右に出発した飛行場の島、まわりに灯台の方角を示す黄色い矢印](screenshots/flight.jpg)

## 操作

### 空

| 操作 | PC | スマホ |
|---|---|---|
| 機首を上げる ／ 下げる | S・↓ ／ W・↑ | 下 ／ 上へドラッグ |
| 旋回 | A・← ／ D・→ | 左右へドラッグ |
| 加速 | Space を長押し | 右下の「加速」を長押し |
| 減速 | Shift を長押し | － |
| 宙返り | L | 右上のループのボタン |
| 帰還方向（選んだ行き先）を向く | R | 「帰還方向へ」 |
| 着陸 | E | 画面に出るボタン |

### 地上

| 操作 | PC | スマホ |
|---|---|---|
| 走る | WASD | 画面の左側を大きくドラッグ |
| 歩く | Shift を押しながら WASD | 画面の左側を小さくドラッグ |
| 見回す | ドラッグ・矢印キー | 画面の右側をドラッグ |
| ジャンプ | Space | 「ジャンプ」 |
| 乗り降り・話しかける・看板を読む | E | 画面に出るボタン |
| 仲間と交代（拠点の島だけ） | C | 「仲間と交代」 |

### 共通

| 操作 | PC | スマホ |
|---|---|---|
| 視点の切り替え | V | 右上の目のボタン |
| 一時停止 | Esc・P | 右上の一時停止ボタン |

## 旅の手がかり

島の並びは、「はじめから」を選ぶたびに変わります。

- **灯台**: 近くを飛ぶと、ほかの灯台の方角が矢印で出ます。まずは北の灯台を目指すのがおすすめです。
- **立て看板**: 緑の光の灯台には、立て看板があります。歩いて近づいて読むと、まだ見つけていない島のだいたいの方角が分かります。
- **仲間**: 空のどこかの島に、旅に加わってくれる少女たちがいます。見かけたら、歩いて話しかけてみてください。仲間になると交代でき、飛行機を使わず自分で空を飛べます。
- **行き先**: 見つけた主な場所は、一時停止の「旅」に並びます。選ぶと、方位に印が出ます。

矢印に出ない島もあります。気になる影が見えたら、寄り道してみてください。

## 記録

- 灯台や拠点などの主な場所に着陸すると、自動で記録します。小さな島では記録しません。
- 「続きから」を選ぶと、最後に記録した場所から再開します。
- 記録は 1 つだけです。「はじめから」で新しい旅を始めると、前の記録は消えます。
- 記録はブラウザの中に残ります。サイトのデータを消すと、記録も消えます。
- 一時停止の「旅」から、記録を文字列として書き出せます。別のブラウザで読み込むと、続きを遊べます。

## 手元で動かす

`index.html` をダブルクリックしても動きません。このファイルのあるフォルダで Python 3 の簡易サーバーを起動してください。

```
python -m http.server 8000
```

ブラウザで <http://localhost:8000/> を開くと遊べます。

## ライセンス

フリーウェア（独自ライセンス） © 2026 Xen-Shuto

- **できること**: スクリーンショットの投稿、実況動画の公開、ライブ配信。動画と配信は収益化もできます。
- **禁止すること**: ゲーム本体の無断再配布と、モデル・画像などの素材を取り出して使うこと。
- **キャラクター原案**: ふっとらさん（@futtora）、さとーさん（@satos73）。原案のあるキャラクターの権利は各原案者にあり、本作での設定や描写は公式設定ではありません。

くわしくは [LICENSE](LICENSE) をご覧ください。

### License (English)

Freeware (Custom License) © 2026 Xen-Shuto

- **You may** share screenshots, publish gameplay videos and livestream gameplay. Videos and livestreams may be monetized.
- **You may not** redistribute the game without permission, or extract models, images or other assets from it and use them.
- **Original character designs**: ふっとら (@futtora) and さとー (@satos73). The rights to the characters they designed belong to them. Settings and portrayals in this game are not official canon.

See [LICENSE](LICENSE) for the full terms.

### 使用しているもの / Third-party software and data

次のものには、それぞれの MIT License が適用され、上の禁止事項は及びません。<br>
The following are covered by their own MIT Licenses, and the prohibitions above do not apply to them.

- 描画: [three.js](https://threejs.org/)（MIT License）
- 登場人物の歩きと走りの動き: なべさん（[@nabe_ai_dev_pt](https://x.com/nabe_ai_dev_pt)）の [Gait Motion Lab](https://github.com/na-bey/gait-motion-lab)（MIT License）の動作データ（F01・P10）をもとに、ゲームに合わせて調整

<details>
<summary>three.js のライセンス全文</summary>

```
The MIT License

Copyright © 2010-2026 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

</details>

<details>
<summary>Gait Motion Lab のライセンス全文</summary>

```
MIT License

Copyright (c) 2026 Gait Motion contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
