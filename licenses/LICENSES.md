# 使っている外部素材

| 素材 | 使いどころ | ライセンス | 出典 |
|---|---|---|---|
| M PLUS Rounded 1c ExtraBold（使う文字だけに絞ったもの） | 画面の文字 | SIL Open Font License 1.1 | The Rounded M+ Project Authors（npm: @fontsource/m-plus-rounded-1c） |
| Reggae One（使う文字だけに絞ったもの） | 必殺技の名前などの大きな文字 | SIL Open Font License 1.1（`OFL-ReggaeOne.txt`） | The Reggae Project Authors（npm: @fontsource/reggae-one） |
| 音楽・効果音・環境音（`public/audio/*.mp3`、`assets/audio/open-world/*.mp3`） | ゲーム中の音 | Stable Audio 3 の出力。出力の権利は利用者のもの（Stability AI Community License 第4条c-iii） | Stability AI「Stable Audio 3」公式モデル（Hugging Face: stabilityai/stable-audio-3-optimized） |

3Dモデル、テクスチャ、空は、すべてこのリポジトリのスクリプトとコードで生成しています。音の一部（コンボで上がる音階、低音の補強、音声ファイルを読めないときの代わりの音）は、その場で合成しています。

「操作と技」の見本映像（`public/guide/`）は、このゲームの画面を `tools/dev/lessons.cjs` で撮影したものです。音声は入っていません。

## Stable Audio 3 の利用条件（要点）

- 趣味・研究などの非商用は無料で使えます。
- 商用で使うときは、年間売上が100万米ドル未満なら無料ですが、Stability AI への登録（https://stability.ai/community-license）が必要です。それ以上は別の契約になります。
- 作った音を、ほかの基盤モデルの学習に使うことはできません。
- モデル本体はこのリポジトリに入れていません。入っているのは出来上がった音だけです。
