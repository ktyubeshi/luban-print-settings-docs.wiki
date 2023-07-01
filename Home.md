# luban-print-settings-docs 日本語化作業 Wiki

## 翻訳の適用方法

下記のフォルダへこのリポジトリの内容をクローンしてください。

``
%UserProfile%\AppData\Roaming\snapmaker-luban\print-parameter-docs
``

![image](https://github.com/ktyubeshi/luban-print-settings-docs/assets/1130122/7e43cd05-7e40-4baa-a642-c34f4755825a)

リポジトリの名前と異なり、フォルダ名が "print-parameter-docs" であることに注意してください。

### 翻訳したドキュメントが表示されない時は

``
%UserProfile%\AppData\Roaming\snapmaker-luban\Logs\server.log
``

にあるログを確認してください。ドキュメントの読み込みエラーなども記録されています。

### ブランチについて

* Japanese ブランチ: 正式リリースへの反映を想定したものをコミットしたブランチです。
* Japanese-Draft ブランチ: 下訳段階(機械翻訳)のものや、実際の画面で確認前のものなど、作業中の翻訳をコミットしたブランチです。少しでも翻訳されているものを適用したい方向けです。

## 翻訳を手伝って頂ける方への注意点

日本語翻訳が他の言語と同程度になるまでの間、下訳などの作業中のものを公開することで、コミュニティでの翻訳が早く進むことを期待して Japanese-Draftブランチを運用します。
Japanese-Draft ブランチは作業中の翻訳(原文と日本語を並記したものや、中途半端な状態の翻訳) もコミットする場合があります。
あとで履歴改変を行う前提のブランチのため、このブランチをベースに作業しないでください。(変更元のコミットが高確率で消失します。)
原文と訳文が並記されている状態のものはチェリーピックで取り込んで使用して頂いても構いません。
