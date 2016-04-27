## はじめに
JJUG会場にはWifiがありません。
事前に必要なツール・ソースコードを準備の上、参加お願いします。

大きく分けて必要な手順は下記の２つです

1. 統合開発環境（IDE）をインストール
2. GitHubから演習用プロジェクトのクローンしてビルドする

## 準備１.統合開発環境（IDE）のインストール

※作業を短略化するため必要なプラグインがパッケージング化されてる「Pleiades All in One」を利用します。
そのため、個別のJDKインストール手順は省略しています。

### windowsの場合
下記より日本語対応およびjdkが梱包されている「Pleiades All in One」のEclipseを入手してください。

http://mergedoc.osdn.jp/

入手したzipファイルを好きな作業フォルダに展開するだけでインストールは完了です。

### Macの場合
下記よりEclipseを入手しインストールしてください。

http://www.eclipse.org/downloads/

入手したtarファイルを好きな作業フォルダに展開してインストールします。

次に、下記ページ中段にある「Pleiades プラグイン・ダウンロード」より、
Pleiadesプラグインをダウンロードしてください。

http://mergedoc.osdn.jp/

圧縮されたPleiadesファイルを展開後、readmeに記載の手順に従ってeclipseにPleiadesプラグインをインストールしてください。

======
[readmeに記載の内容（最低限やることを抜粋）] <br>
pleiadesフォルダのpluginsフォルダの中身を、eclipseフォルダのpluginsフォルダに
pleiadesフォルダのfeaturesフォルダの中身を、eclipseフォルダのfeaturesフォルダにそれぞれコピーします。

次に、eclipse.iniの最終行に配置したファイルの一つpleiades.jarが置いてあるパスを下記の通り設定します。

>-javaagent:"eclipseプラグインフォルダのフルパス"/plugins/jp.sourceforge.mergedoc.pleiades/pleiades.jar

======

## GitHubから演習用プロジェクトのクローンしてビルドする

### GitHubアカウントの取得
GitHubからソースコードを取得するために、GitHubアカウントが必要です。
もし、アカウントをお持ちでなければ下記より作成してください。

https://github.com/

### ソースファイルの取得

