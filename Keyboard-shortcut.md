## debug用途のキーボード・ショートカットについて
従来より開発効率を高めるために「戻る」機能については、キーボードのバックスペースキーで利用できるようにしています。<br>
Webviewer78より、その他のショートカットに対応しました。

あくまで開発時のdebug用途になりますので、製品版では使用しないようにお願いいたします。


## 対応ショートカット

### 戻る

### 進む

### リロード

### スーパーリロード

### 拡大
### 縮小
### 拡縮リセット
### about:xxx
### 終了
### フルスクリーン有効・解除

## 有効にする方法
有効にする方法は2通りあります。
- 設定エディター (about:config ページ)から有効にする<br>
about:configの詳細な情報はこちらを参照<br>
[Firefox の設定エディター](https://support.mozilla.org/ja/kb/about-config-editor-firefox)
- profile設定から有効にする

### about:configから有効にする
1. `webviewer about:config`を実行し、Webviewerを起動する。
2. 検索バーに後述する prefs 設定を入力し検索をする<br>
終了を有効にしたい場合は、`webviewer.quit.enable`を入力し検索
3. false(デフォルト)をtrueに変更
4. Webviewerを再起動

`webviewer.quit.enable`を有効にした場合は、再起動後から「Ctrl+q」で終了が使用可能になります。


### profile設定から有効にする


## 対応ショートカットと設定の対応