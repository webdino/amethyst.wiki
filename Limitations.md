# 制限事項
Amethyst ビルドの主な制限事項をまとめています。

## Gecko の制限事項
Amethyst に限らない制限事項については Gecko Embedded Wiki のページを参照してください。

- https://github.com/webdino/gecko-embedded/wiki/Limitations

## Amethyst (Web/HTML Viewer) 限定の制限事項
Amethyst は Web Viewer でありブラウザではないため、ブラウザの実装としてサポートするような機能には対応しない。
また、現在の Gecko のビルドの制限に起因して対応が不可能あるいは困難な機能には対応しない。

- ブラウザとしての実装ではなく Web Viewer であることによる制限
  - 複数のウィンドウやタブを必要とするコンテンツはサポートしない (複数ウィンドウサポートは WebViewer ではなくブラウザとして実装される機能)
    - 例: target 属性で別ウィンドウで開くことを指定されているリンク
    - 例: 認証画面などを別のウィンドウ・タブで開いて行うような実装をしているコンテンツ
    - 例: Presentation API はサポートしない (動作する可能性はあるが検証・保証しない)
  - ダイアログや別ウィンドウを伴う機能はサポートしない
    - 例: カラーピッカーやファイルピッカーなど、ネイティブの別ウィンドウが開かれる機能の利用はサポートしない
    - 例： 実機端末上での開発ツールの利用などはサポートしない
    - 例: サイトのセキュリティ・証明書の情報を確認する機能
    - 例: WebRTC などの実行時にユーザによる許可を確認する機能 (事前許可済みであれば利用可能とする)
  - ウィンドウサイズを変更する機能はサポートしない
    - 例: FullScreen API はサポートしない
  - Mozilla や Google のサービスの API キーやサーバへのデータ送信が必要な機能
    - 例: セーフブラウジング、証明書の検証・更新、Geolocation API、プッシュ通知 など Mozilla や Google のサーバを利用する機能
    - これらの機能を Firefox 同様に利用可能にしたい場合、Amethyst のパッチを一部外して独自にビルドする必要あり
## Amethyst (Web/HTML Viewer) 限定の制限事項 (解消予定)
現時点のビルドでは以下の制限があるが、これらについては解消できるよう開発していく方向で調整中。

- WebRTC が利用できない
  - Gecko の WebRTC 実装が一部 Firefox ブラウザの UI 部分の実装に依存しており、ブラウザの UI 部分を削除している Web Viewer では動作しない。Gecko 側の実装を変更することで WebRTC を (事前に許可するパーミッション設定を行ったサイトに対して) 利用可能なよう対応予定。
  - 詳細は次の Issue を参照: https://github.com/webdino/amethyst/issues/36
  - 参考: WebRTC パーミッション管理について: https://github.com/webdino/amethyst/wiki/WebRTC
- フォームバリデーションによる送信防止が機能しない
  - フォームバリデーション処理が動作しなくなっている。原因は調査中で、回避不能な問題ではない限り解消できるよう対応予定。
  - 詳細は次の Issue を参照: https://github.com/webdino/amethyst/issues/37
