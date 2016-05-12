# はじめに  
JJUG会場にはWifiがありません。  
**事前に必要なツール・ソースコードを準備の上、参加お願いします。**  

大きく分けて必要な手順は下記の4つです  

1. Javaのインストール 
1. Gitのインストール 
1. 統合開発環境（IDE）のインストール
1. GitHubから演習用プロジェクトのクローンしてビルド(GitHubアカウントがある方)  
OR GitHubから演習用プロジェクトのダウンロートしてビルド(GitHubアカウントがない方)
1. 演習用プロジェクトの実行

**やってみて不明点がある場合、**  
Java女子部のTwitter([@java_women](https://twitter.com/java_women))またはDoorkeeper([お問い合わせ](https://javajo.doorkeeper.jp/contact/new))より  
**遠慮なく**質問してください！  

## 準備1．Javaのインストール  

### 1-1. Javaのダウンロード  

下記より、最新のJDKを入手してください。  

http://www.oracle.com/technetwork/java/javase/downloads/index.html  

※5/5時点では"Java SE 8u92"が最新です。それ以上のバージョンであればOKです。  

=====

### 1-2. Javaのインストール  

入手したインストーラを実行してください。  

基本的にはデフォルト設定のままで大丈夫です。  

=====

### 1-3. 環境変数の設定  

#### Windowsの場合  

`[Windowsキー+X]`>`[コントロールパネル]`>`[システムとセキュリティ]`>`[システム]`>`[システムの詳細設定]`　を選択します。  

`[システムのプロパティ]`モーダルで`[環境変数]`をクリックしてください。  

`[システム環境変数]`欄の`[新規]`をクリックし、下記を入力して`[OK]`をクリックしてください。  

```
変数名：JAVA_HOME
変数値：[Javaインストールディレクトリ]
```

`[システム環境変数]`欄から`[Path]`を選択し、`[編集]`をクリックしてください。  

`[新規]`をクリックし、下記を入力して`[OK]`をクリックしてください。  

```
%JAVA_HOME%\bin
```

#### Macの場合
`~/.bashrc`を開き、下記を末尾に追記してください。  

```
JAVA_HOME=[Javaインストールディレクトリ]
export JAVA_HOME
Path=%Path%;%JAVA_HOME%
export Path
```

=====

## 準備2．Gitのインストール  
**※GitHubアカウントを使ってプロジェクトをクローンする場合(該当手順:[4a](https://github.com/java-women/ChatToolForBeginners/wiki/%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99(IntelliJ-IDEA%E7%89%88)#%E6%BA%96%E5%82%994agithub%E3%81%8B%E3%82%89%E6%BC%94%E7%BF%92%E7%94%A8%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%B3%E3%81%97%E3%81%A6%E3%83%93%E3%83%AB%E3%83%89)【推奨】)は必要です。**  

#### Windowsの場合  

下記より、インストーラをダウンロードして実行してください。  

基本的にはデフォルト設定のままで大丈夫です。  

https://git-scm.com/  

#### Macの場合  

下記のコマンドを実行してください。  

```command
brew install git
```

## 準備3.統合開発環境（IDE）のインストール  

### 3-1. IDEのダウンロード

下記より、インストーラをダウンロードしてください。  

https://www.jetbrains.com/idea/#chooseYourEdition  

※Community版を入手してください。  

### 3-2． IDEのインストール  

#### Windowsの場合  

準備1で入手したファイルを実行してください。  

基本的にはデフォルト設定のままで大丈夫です。  

#### Macの場合  

準備1で入手したファイル開いてIntelliJ IDEAをアプリケーションフォルダにドラッグ&ドロップしてください。  

## 準備4a.GitHubから演習用プロジェクトのクローンしてビルド  

**※GitHubアカウントで作業することを推奨しますが、GitHubアカウントを作成したくない方は[準備4b](https://github.com/java-women/ChatToolForBeginners/wiki/%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99(IntelliJ-IDEA%E7%89%88)#%E6%BA%96%E5%82%994bgithub%E3%81%8B%E3%82%89%E6%BC%94%E7%BF%92%E7%94%A8%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%88%E3%81%97%E3%81%A6%E3%83%93%E3%83%AB%E3%83%89%E3%81%99%E3%82%8B)を実施してください。**  

### 4a-1. GitHubアカウントの取得  
GitHubからソースコードを取得するために、GitHubアカウントが必要です。  

もし、アカウントをお持ちでなければ下記より作成してください。  

https://github.com/  

### 4a-2. Gitの設定  

IntelliJを起動したら画面上部のメニューから`[File]`>`[Settings]`を選択します。  

`[Version Control]`>`[Git]`を選択します。  

`[Path to Git executable]`に準備2でインストールしたGitのパスを設定し、[OK]をクリックしてください。  

### 4a-3.クローンの取得  

IntelliJ IDEAを起動したら画面上部のメニューから`[File]`>`[New]`>`[Project from Version Control]`>`[GitHub]`を選択します。  

`[Login to GitHub]`モーダルに登録したGiHubのログインIDとパスワードを入力し、`[Login]`をクリックします。  

`[Clone Repository]`モーダルに下記を設定し、`[Clone]`をクリックしてください。  

```settings
Git Repository URL：https://github.com/java-women/ChatToolForBeginners.git
Parent Directory：[任意のディレクトリ]
Directory Name：ChatToolForBeginners
```

`[Import Project]`モーダルで`[Import project from external model]`>`[maven]`を選択し、`[Next]`をクリックしてください。  

`[Search for projects recursively]`にチェックを入れ、`[Next]`をクリックしてください。  

その後は、デフォルト設定のまま進めてください。  

### 4a-4. プロジェクトのJava設定  

`[File]`>`[Project Structure]`を選択してください。  

`[New]`>`[JDK]`を選択し、手順1でインストールしたJavaのパスを設定し、`[OK]`をクリックしてください。  

## 準備4b.GitHubから演習用プロジェクトのダウンロードしてビルド  

**※GitHub上のソースに変更が入った場合、以下の手順を再度実施する必要があります。[準備4a](https://github.com/java-women/ChatToolForBeginners/wiki/%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99(IntelliJ-IDEA%E7%89%88)#%E6%BA%96%E5%82%994agithub%E3%81%8B%E3%82%89%E6%BC%94%E7%BF%92%E7%94%A8%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%B3%E3%81%97%E3%81%A6%E3%83%93%E3%83%AB%E3%83%89)を推奨します。**

### 4b-1. プロジェクトの取得  

下記のリンクからプロジェクトをダウンロードしてください。  

https://github.com/java-women/ChatToolForBeginners/archive/master.zip  

ダウンロードしたZIPファイルを解凍してください。  

### 4b-2. プロジェクトのビルド  

chat-tutorial\pom.xml をIntelliJ IDEAで開いてください。  

自動でビルドが行われます。  

## 準備5.演習用プロジェクトの実行  

画面右側の`[Maven Projects]`>`[chat-tutorial]`>`[Plugins]`>`[spring-boot]`>`[spring-boot:run]`をクリックしてください。