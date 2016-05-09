# 作成中
# はじめに
JJUG会場にはWifiがありません。
事前に必要なツール・ソースコードを準備の上、参加お願いします。

大きく分けて必要な手順は下記の3つです

1. Javaのインストール 
2. Gitのインストール 
3. 統合開発環境（IDE）のインストール
4. GitHubから演習用プロジェクトのクローンしてビルドする
5. GitHubから演習用プロジェクトのダウンロートしてビルドする(GitHubアカウントがない人向け)

## 準備1．Javaのインストール

### Javaのダウンロド

下記より、最新のJDKを入手してください。

http://www.oracle.com/technetwork/java/javase/downloads/index.html

※5/5時点では"Java SE 8u92"が最新です。

### Javaのインストール

入手したインストーラを実行してください。

基本的にはデフォルト設定のままで大丈夫です。

### 環境変数の設定

### Windowsの場合

[Windowsキー+X]>[コントロールパネル]>[システムとセキュリティ]>[システム]>[システムの詳細設定]　を選択します。

[システムのプロパティ]モーダルで[環境変数]をクリックしてください。

[システム環境変数]欄の[新規]をクリックし、下記を入力して[OK]をクリックしてください。

```
変数名：JAVA_HOME
変数値：[Javaインストールディレクトリ]
```

[システム環境変数]欄から[Path]を選択し、[編集]をクリックしてください。

[新規]をクリックし、下記を入力して[OK]をクリックしてください。

```
%JAVA_HOME%\bin
```

### Macの場合
[~/.bashrc]を開き、下記を末尾に追記してください。

```
JAVA_HOME=[Javaインストールディレクトリ]
export JAVA_HOME
Path=%Path%;%JAVA_HOME%
export Path
```

## 準備2．Gitのインストール

### Windowsの場合

下記より、インストーラをダウンロードして実行してください。

基本的にはデフォルト設定のままで大丈夫です。

https://git-scm.com/

### Macの場合

下記のコマンドを実行してください。

```command
brew install git
```

## 準備3.統合開発環境（IDE）のダウンロード

下記より、インストーラをダウンロードしてください。

https://www.jetbrains.com/idea/#chooseYourEdition

※Community版を入手してください。

## 準備3．統合開発環境（IDE）のインストール

### Windowsの場合

準備1で入手したファイルを実行してください。

基本的にはデフォルト設定のままで大丈夫です。

### Macの場合

準備1で入手したファイル開いてIntelliJ IDEAをアプリケーションフォルダにドラッグ&ドロップしてください。

## 準備4.GitHubから演習用プロジェクトのクローンしてビルドする

※GitHubアカウントで作業することを推奨しますが、GitHubアカウントを作成したくない方は手順5を実施してください。

### GitHubアカウントの取得
GitHubからソースコードを取得するために、GitHubアカウントが必要です。

もし、アカウントをお持ちでなければ下記より作成してください。

https://github.com/

### Gitの設定

IntelliJを起動したら画面上部のメニューから[File]>[Settings]　を選択します。

[Version Control]>[Git]　を選択します。

[Path to Git executable]　に準備2でインストールしたGitのパスを設定し、[OK]をクリックしてください。

### クローンの取得

IntelliJを起動したら画面上部のメニューから[File]>[New]>[Project from Version Control]>[GitHub]　を選択します。

[Login to GitHub]モーダルに登録したGiHubのログインIDとパスワードを入力し、[Login]をクリックします。

[Clone Repository]モーダルに下記を設定し、[Clone]をクリックしてください。

```settings
Git Repository URL：https://github.com/java-women/ChatToolForBeginners.git
Parent Directory：[任意のディレクトリ]
Directory Name：ChatToolForBeginners
```

[Import Project]モーダルで[Import project from external model]>[maven]を選択し、[Next]をクリックしてください。

[Search for projects recursively]にチェックを入れ、[Next]をクリックしてください。

その後は、デフォルト設定のまま進めてください。

### プロジェクトのJava設定

[File]>[Project Structure]を選択してください。

[New]>[JDK]を選択し、手順1でインストールしたJavaのパスを設定し、[OK]をクリックしてください。

## 準備5.GitHubから演習用プロジェクトのダウンロートしてビルドする

### プロジェクトの取得

下記のリンクからプロジェクトをダウンロードしてください。

https://github.com/java-women/ChatToolForBeginners/archive/master.zip

ダウンロードしたZIPファイルを解凍してください。

### プロジェクトのビルド

chat-tutorial\pom.xml をIntelliJでに開いてください。

自動でビルドが行われます。

※GitHub上のソースが変更になった場合、再度本手順を実施する必要があるため、GitHubアカウントでの作業を推奨します。

