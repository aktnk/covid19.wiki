以下では、インストール先のOS環境に合わせて、Node.jsのインストール手順を説明します。

## Windowsの場合
### Node.jsのダウンロード
[Node.jsのダウンロードサイト](https://nodejs.org/ja/download/) から、下記の条件を満たすWindows Installer(.msi)をダウンロードします。
* [静岡県版新型コロナウイルス感染症対策サイトのGithubリポジトリの「環境構築の手順」](https://github.com/hiroyuki-ichikawa/covid19#%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AE%E6%89%8B%E9%A0%86)に記載されたNode.jsバージョン要件:10.19.0以上
* LTS(Long Term Support)版でインストール先のOSに合わせ32bit版または、64bit版のどちらか

<img src="https://github.com/aktnk/covid19/wiki/image/nodejs_download.png" alt="Windows用インストーラのダウンロード" width="400"/>

### インストーラの起動
上記でダウンロードしたインストーラを起動し、[Next]ボタンを押下します。

<img src="https://github.com/aktnk/covid19/wiki/image/inst1.png" alt="インストーラ起動" width="300"/>

### ライセンスの確認
ライセンス条項が表示されます。内容を確認し承諾する場合は、"I accept the terms in the License Agreement"にチェックを入れて、[Next]ボタンを押下します。

<img src="https://github.com/aktnk/covid19/wiki/image/inst2.png" alt="ライセンスの承諾" width="300"/>

### インストール先の設定
インストール先を設定します（基本、デフォルトでOK）。

<img src="https://github.com/aktnk/covid19/wiki/image/inst3.png" alt="インストール先の設定" width="300"/>

### カスタム設定
インストールする機能が変更できます（基本、デフォルトでOK）。

<img src="https://github.com/aktnk/covid19/wiki/image/inst4.png" alt="インストール機能の変更" width="300"/>

### ネイティブモジュールコンパイルツールのインストール確認
ネイティブモジュールのコンパイルに必要なツールをインストールするか設定し（基本的には不要ですが、今回はインストールするように設定したため、"Automatically install the necessary tool..."にチェックを入れました ）、[Next]ボタンを押下します。

<img src="https://github.com/aktnk/covid19/wiki/image/inst5.png" alt="ネイティブモジュールコンパイルツールのインストール確認" width="300"/>

### インストール開始前の最終確認
インストールを開始する最終確認です。これまでの設定を変更する場合は[Back]ボタンを押下し、設定を変更します。変更が不要な場合は[Install]ボタンを押下します。

<img src="https://github.com/aktnk/covid19/wiki/image/inst6.png" alt="インストールの最終確認" width="300"/>

### Node.jsセットアップ完了通知
Node.jsのインストール結果が通知されます。途中でエラー等が発生しなければ、”Node.js has been successfully installed."と表示されるので、[Finish]ボタンを押下します。

<img src="https://github.com/aktnk/covid19/wiki/image/inst7.png" alt="インストール完了の通知" width="300"/>

### Node.js ネイティブモジュール用ビルドツールのインストール確認
続いて、Node.jsのネイティブモジュールのコンパイルに必要なツール群をインストールします。Python と Visual Stdio Build Tooolsがインストールされます。そして、そのインストールに使用するChocolateyと必要なWindows Updateもいくつかインストールされます。なお、ディスク容量として３GBの空きが必要です。
これらを踏まえて、ネイティブモジュールコンパイル用ツールが不要な場合には、Ctrl+Cを押下しインストール中止します。
インストールを続行する場合には、何かキーを押します。

<img src="https://github.com/aktnk/covid19/wiki/image/inst8.png" alt="ネイティブモジュールビルドツールのインストール確認" width="300"/>

### Chocolateyインストール前の確認
Chocolateyのインストールに関し注意事項が表示されます。
これらを踏まえて、ネイティブモジュールコンパイル用ツールが不要な場合には、Ctrl+Cを押下しインストール中止します。
インストールを継続する場合には、何かキーを押します。

<img src="https://github.com/aktnk/covid19/wiki/image/inst9.png" alt="Chocolateyのインストール前の確認" width="300"/>

### ネイティブモジュール用ビルドツールのインストール完了
Widows PoserShellが起動し、ビルドツールがインストールされます。
インストール後に再起動が必要です。"Type ENTER to exit:"と表示されますので、[ENTER]キーを押下し、インストールしたPCを再起動します。

<img src="https://github.com/aktnk/covid19/wiki/image/inst10.png" alt="インストール完了の通知" width="300"/>
