## はじめに
JJUG会場にはWifiがありません。
事前に必要なツール・ソースコードを準備の上、参加お願いします。

大きく分けて必要な手順は下記の２つです

1. 統合開発環境（IDE）をインストール
2. GitHubから演習用プロジェクトのクローンしてビルドする
３. GitHubから演習用プロジェクトのダウンロートしてビルドする(GitHubアカウントがない人向け)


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

圧縮されたPleiadesファイルを展開後、readme_pleiades.txtに記載の手順に従ってeclipseにPleiadesプラグインをインストールしてください。

======
[readme_pleiades.txtに記載の内容（最低限やることを抜粋）] <br>
pleiadesフォルダのpluginsフォルダの中身を、eclipseフォルダのpluginsフォルダに
pleiadesフォルダのfeaturesフォルダの中身を、eclipseフォルダのfeaturesフォルダにそれぞれコピーします。

次に、eclipse.iniの最終行に配置したファイルの一つpleiades.jarが置いてあるパスを下記の通り設定します。

>-javaagent:"eclipseプラグインフォルダのフルパス"/plugins/jp.sourceforge.mergedoc.pleiades/pleiades.jar

======


下記のエラーが表示されて起動できない場合は、
一旦、[システム環境設定]-[セキュリティとプライバシー]-[一般]で、ダウンロードしたアプリケーションの実行許可を一旦「すべてのアプリケーションを許可」に設定して、Eclipseの起動を確認してください。<br>

_"Eclipse.app"は壊れているため開けません。"ゴミ箱"に入れる必要があります_

**注意**<br>
**Eclipseの起動が確認できたら、先ほどシステム環境設定でセキュリティ設定したものを元に戻すことを推奨します**
**一度実行されたら、セキュリティ設定を元に戻しても以降はEclipseの起動は可能です。**

準備1.5_Springプラグインのインストール

今回SpringBootを利用するにあたり、Spring Tool Suite(STS)プラグインのインストールします。
Eclipseを立ち上げ画面上部のメニューから[ヘルプ]>[Eclipseマーケットプレース]を選択する。
「STS」を検索し、Spring Tool Suite(STS) for Eclipseをインストールしてください。
・選択されたフィーチャーはデフォルトのまま（全部選択された状態）で「確認」ボタンをクリックしてください。
・ライセンスについては、同意しますを選択し「完了」ボタンをクリックしてください。

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse06.png)

インストール後は、指示に従ってEclipseを再起動してください。


## 準備２.GitHubから演習用プロジェクトのクローンしてビルドする

### GitHubアカウントの取得
GitHubからソースコードを取得するために、GitHubアカウントが必要です。
もし、アカウントをお持ちでなければ下記より作成してください。

https://github.com/

### クローンの取得

Eclipseを開いたら画面上部のメニューから[ファイル]>[インポート]>[Git]>[Gitからプロジェクト]　を選択し[次へ]をクリックします。
[URIの複製]を選択し、[次へ]をクリックします。

下記の通り入力して[次へ]をクリックします。<br>
URI:https://github.com/java-women/ChatToolForBeginners.git<br>
ユーザー：GitHubアカウント名<br>
パスワード：GitHubアカウントパスワード<br>

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse01.png)

[次へ]をクリックします。
master以外のチェックを外して[次へ]をクリックします。

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse02.png)

ソースコードのクローンを保管する場所を指定して[次へ]をクリックします。
プロジェクトをインポートに使用するウィザートを選択で、
[一般的なプロジェクトしてインポート]を指定して[完了]をクリックします。

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse03.png)

### プロジェクトの作成

先ほどと同じように、画面上部のメニューから[ファイル]>[インポート]>[Git]>[Gitからプロジェクト]　を選択し[次へ]をクリックします。
今度は、[既存のローカル・リポジトリ]を選択し、[次へ]をクリックします。

先ほど作成した「ChatToolForBeginners」が選択できるので、選択して[次へ]をクリックします。

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse04.png)

プロジェクトをインポートに使用するウィザートを選択で、
[一般的なプロジェクトしてインポート]と[chat-tutorial]指定して[次へ]をクリックします。

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse05.png)

プロジェクト名は、[chat-tutorial]であることを確認し[完了]をクリックします。

## 準備３.GitHubから演習用プロジェクトのダウンロートしてビルドする(GitHubアカウントがない人向け)

### プロジェクトの取得

下記のリンクからプロジェクトをダウンロードしてください。

https://github.com/java-women/ChatToolForBeginners/archive/master.zip

ダウンロードしたZIPファイルを解凍してください。

### プロジェクトのインポート

画面上部のメニューから[ファイル]>[インポート]>[Maven]>[既存のMevenプロジェクト]を選択してください。

ルートディレクトリに、先ほど展開したフォルダから「ChatToolForBeginners/chat-tutorial/pom.xml」を選択し、[完了]をクリック。



