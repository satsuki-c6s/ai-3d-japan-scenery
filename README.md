# AI が three.js で作った日本の絶景 (厳島神社・千本鳥居・姫路城・天橋立)

同じ文を 3 つの AI モデルに渡して、three.js の 3D のページを HTML ファイル 1 枚で作らせた結果です。4 つの題材 × 3 モデルで 12 作品あります。画像を作る AI ではなく、AI が書いたコードをブラウザで開いた画面です。

ブラウザで見る: https://satsuki-c6s.github.io/ai-3d-japan-scenery/

動画 (12 作品を 40 秒ずつ画面いっぱいで流しています): https://youtu.be/zR9p_PfFEQc

作った日: 2026 年 12 月 22 日

## 作品

| 題材 | Qwen4-35B-A3B | Claude Sonnet 5.6 | Claude Opus 5.6 | 課題の文 |
|---|---|---|---|---|
| 厳島神社 | [itsukushima-qwen4.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/itsukushima-qwen4.html) | [itsukushima-sonnet56.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/itsukushima-sonnet56.html) | [itsukushima-opus56.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/itsukushima-opus56.html) | [prompt-itsukushima.txt](prompt-itsukushima.txt) |
| 千本鳥居 | [senbon-torii-qwen4.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/senbon-torii-qwen4.html) | [senbon-torii-sonnet56.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/senbon-torii-sonnet56.html) | [senbon-torii-opus56.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/senbon-torii-opus56.html) | [prompt-senbon-torii.txt](prompt-senbon-torii.txt) |
| 姫路城 | [himeji-qwen4.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/himeji-qwen4.html) | [himeji-sonnet56.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/himeji-sonnet56.html) | [himeji-opus56.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/himeji-opus56.html) | [prompt-himeji.txt](prompt-himeji.txt) |
| 天橋立 | [amanohashidate-qwen4.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/amanohashidate-qwen4.html) | [amanohashidate-sonnet56.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/amanohashidate-sonnet56.html) | [amanohashidate-opus56.html](https://satsuki-c6s.github.io/ai-3d-japan-scenery/amanohashidate-opus56.html) | [prompt-amanohashidate.txt](prompt-amanohashidate.txt) |

- 開くと自動で 40 秒の 1 周が流れます。ドラッグで見回せます
- HTML は、モデルが最後に返した `index.html` のままです。書き換えていません (ファイルの名前だけ変えました)
- three.js (0.170.0) は、各ページが jsDelivr から読み込みます。ネットにつながっている必要があります
- `images/` は、どの作品も開いてから 8 秒の画面です

| ![Qwen4-35B-A3B](images/itsukushima-qwen4.jpg) | ![Claude Sonnet 5.6](images/itsukushima-sonnet56.jpg) | ![Claude Opus 5.6](images/itsukushima-opus56.jpg) |
|---|---|---|
| ![Qwen4-35B-A3B](images/senbon-torii-qwen4.jpg) | ![Claude Sonnet 5.6](images/senbon-torii-sonnet56.jpg) | ![Claude Opus 5.6](images/senbon-torii-opus56.jpg) |
| ![Qwen4-35B-A3B](images/himeji-qwen4.jpg) | ![Claude Sonnet 5.6](images/himeji-sonnet56.jpg) | ![Claude Opus 5.6](images/himeji-opus56.jpg) |
| ![Qwen4-35B-A3B](images/amanohashidate-qwen4.jpg) | ![Claude Sonnet 5.6](images/amanohashidate-sonnet56.jpg) | ![Claude Opus 5.6](images/amanohashidate-opus56.jpg) |

(左から Qwen4-35B-A3B・Claude Sonnet 5.6・Claude Opus 5.6)

## 作らせ方

- 1 つの題材につき、1 つのモデルに 1 回だけ頼みました。良い物を選ぶための作り直しはしていません
- モデルに道具は渡していません。自分の出力を画面で見ずに書いています
- 返ってきたページを機械で点検し、動かない時だけ、点検の結果の字を返して直させる決まりにしました。直しが要ったのは 12 作品のうち 1 つ (厳島神社の Qwen4・1 回) です。最初の答えは、水面を作る所で JavaScript のエラーが出て、画面がほぼ真っ黒でした
- Qwen4-35B-A3B は家の PC で動かしました (RTX 5090・Unsloth の UD-Q4_K_M・llama.cpp b13565)。Claude の 2 つはクラウドで、Claude Code から道具なしで 1 回の返事として受け取りました

## 知っておいてほしい事

- 1 回ずつの結果です。もう一度作らせれば別の物が出ます。順位や、モデルの力の差は言えません
- 動かした場所と、重みの軽くし方がそろっていません (家の PC とクラウド)
- 本物の建物や景色と、形がどれだけ合っているかは調べていません
- 録画は RTX 5090 の PC で行いました。スマホやノート PC での動きは確かめていません
- ここまでは AI だけで作った物です。人が指示を足せば、さらに良くなる可能性があります
- 課題の文と点検は、Claude を使って用意しました。比べるモデルの 2 つと同じ会社の AI です

## ライセンス

このリポジトリのファイルは MIT ライセンスです (`LICENSE`)。three.js は MIT ライセンスで、jsDelivr から読み込みます。
https://github.com/mrdoob/three.js
