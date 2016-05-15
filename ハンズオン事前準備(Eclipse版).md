## はじめに
JJUG会場にはWifiがありません。  
**必ず事前に必要なツール・ソースコードを準備の上、参加お願いします。**  

大きく分けて必要な手順は下記の２つです  

1. 統合開発環境（IDE）をインストール  
1. GitHubから演習用プロジェクトのクローンしてビルド(GitHubアカウントがある方)  
OR GitHubから演習用プロジェクトのダウンロートしてビルド(GitHubアカウントがない方)  
1. 演習用プロジェクトの実行  

**やってみて不明点がある場合、**  
Java女子部のTwitter([@java_women](https://twitter.com/java_women))またはDoorkeeper([お問い合わせ](https://javajo.doorkeeper.jp/contact/new))より  
**遠慮なく**質問してください！  

## 準備１.統合開発環境（IDE）のインストール

### 1-1. インストール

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

### 1-2. 設定変更

※readme_pleiades.txtに記載されている内容より、最低限やることを抜粋しています  
pleiadesフォルダのpluginsフォルダの中身を、eclipseフォルダのpluginsフォルダに  
pleiadesフォルダのfeaturesフォルダの中身を、eclipseフォルダのfeaturesフォルダにそれぞれコピーします。  

次に、eclipse.iniの最終行に配置したファイルの一つpleiades.jarが置いてあるパスを下記の通り設定します。  

>-javaagent:"eclipseプラグインフォルダのフルパス"/plugins/jp.sourceforge.mergedoc.pleiades/pleiades.jar  

======

#### エラー？

下記のエラーが表示されて起動できない場合は、  
一旦、`[システム環境設定]`-`[セキュリティとプライバシー]`-`[一般]`で、ダウンロードしたアプリケーションの実行許可を一旦「すべてのアプリケーションを許可」に設定して、Eclipseの起動を確認してください。  

_"Eclipse.app"は壊れているため開けません。"ゴミ箱"に入れる必要があります_  

**注意**  
**Eclipseの起動が確認できたら、先ほどシステム環境設定でセキュリティ設定したものを元に戻すことを推奨します**  
**一度実行されたら、セキュリティ設定を元に戻しても以降はEclipseの起動は可能です。**  

=====

### 1-3. Springプラグインのインストール  

今回SpringBootを利用するにあたり、Spring Tool Suite(STS)プラグインのインストールします。  
Eclipseを立ち上げ画面上部のメニューから`[ヘルプ]`>`[Eclipseマーケットプレース]`を選択する。  
「STS」を検索し、Spring Tool Suite(STS) for Eclipseをインストールしてください。  
・選択されたフィーチャーはデフォルトのまま（全部選択された状態）で「確認」ボタンをクリックしてください。  
・ライセンスについては、同意しますを選択し「完了」ボタンをクリックしてください。  

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse06.png)  

インストール後は、指示に従ってEclipseを再起動してください。  

=====

## 準備２a.GitHubから演習用プロジェクトのクローンしてビルド  

**※GitHubアカウントで作業することを推奨しますが、GitHubアカウントを作成したくない方は[準備2b](https://github.com/java-women/ChatToolForBeginners/wiki/%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99(Eclipse%E7%89%88)#%E6%BA%96%E5%82%992bgithub%E3%81%8B%E3%82%89%E6%BC%94%E7%BF%92%E7%94%A8%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%88%E3%81%97%E3%81%A6%E3%83%93%E3%83%AB%E3%83%89%E3%81%99%E3%82%8Bgithub%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%8C%E3%81%AA%E3%81%84%E4%BA%BA%E5%90%91%E3%81%91)を実施してください。**

### 2a-1. GitHubアカウントの取得  
GitHubからソースコードを取得するために、GitHubアカウントが必要です。  
もし、アカウントをお持ちでなければ下記より作成してください。

https://github.com/  

=====

### 2a-2. クローンの取得  

Eclipseを開いたら画面上部のメニューから`[ファイル]`>`[インポート]`>`[Git]`>`[Gitからプロジェクト]`を選択し`[次へ]`をクリックします。  
[URIの複製]を選択し、`[次へ]`をクリックします。  

下記の通り入力して`[次へ]`をクリックします。  
URI:https://github.com/java-women/ChatToolForBeginners.git  
ユーザー：GitHubアカウント名  
パスワード：GitHubアカウントパスワード  

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse01.png)  

[次へ]をクリックします。  
master以外のチェックを外して`[次へ]`をクリックします。  

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse02.png)  

ソースコードのクローンを保管する場所を指定して`[次へ]`をクリックします。  
プロジェクトをインポートに使用するウィザートを選択で、  
`[一般的なプロジェクトしてインポート]`を指定して`[完了]`をクリックします。  

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse03.png)  

=====

### 2a-3. プロジェクトの作成  

先ほどと同じように、画面上部のメニューから`[ファイル]`>`[インポート]`>`[Git]`>`[Gitからプロジェクト]`を選択し`[次へ]`をクリックします。  
今度は、`[既存のローカル・リポジトリ]`を選択し、`[次へ]`をクリックします。  

先ほど作成した「ChatToolForBeginners」が選択できるので、選択して`[次へ]`をクリックします。  

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse04.png)  

プロジェクトをインポートに使用するウィザートを選択で、  
`[一般的なプロジェクトしてインポート]`と`[chat-tutorial]`指定して`[次へ]`をクリックします。  

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse05.png)  

プロジェクト名は、`[chat-tutorial]`であることを確認し`[完了]`をクリックします。  

### 2a-4. 演習用プロジェクトの作成

2a-3と同じ手順に従って進めてください。
最後にプロジェクトをインポートに使用するウィザートを選択で、 `[chat-exercise]`を指定して`[次へ]`をクリックします。 

プロジェクト名は、`[chat-exercise]`であることを確認し`[完了]`をクリックします。  

=====

## 準備2b.GitHubから演習用プロジェクトのダウンロートしてビルド  

**※GitHub上のソースに変更が入った場合、以下の手順を再度実施する必要があります。[準備2a](https://github.com/java-women/ChatToolForBeginners/wiki/%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99(Eclipse%E7%89%88)#%E6%BA%96%E5%82%99%EF%BC%92agithub%E3%81%8B%E3%82%89%E6%BC%94%E7%BF%92%E7%94%A8%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%B3%E3%81%97%E3%81%A6%E3%83%93%E3%83%AB%E3%83%89%E3%81%99%E3%82%8B)を推奨します。**

### 2b-1. プロジェクトの取得  

下記のリンクからプロジェクトをダウンロードしてください。  

https://github.com/java-women/ChatToolForBeginners/archive/master.zip  

ダウンロードしたZIPファイルを解凍してください。  

=====

### 2b-2. プロジェクトのビルド  

画面上部のメニューから`[ファイル]`>`[インポート]`>`[Maven]`>`[既存のMevenプロジェクト]`を選択してください。  

ルートディレクトリに、先ほど展開したフォルダから「ChatToolForBeginners/chat-tutorial/pom.xml」を選択し、`[完了]`をクリックしてください。  

## 準備3.演習用プロジェクトの実行

プロジェクトを右クリックし、`[実行]`>`[Spring Boot App]`をクリックしてください。

コンソールに下記メッセージが表示されることを確認してください。

_Application is running!_

![設定画像](https://github.com/java-women/ChatToolForBeginners/wiki/images/setupForEclipse07.png) 