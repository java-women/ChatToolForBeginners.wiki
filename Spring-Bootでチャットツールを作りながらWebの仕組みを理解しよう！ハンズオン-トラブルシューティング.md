このページは、Spring Bootでチャットツールを作りながらWebの仕組みを理解しよう！ハンズオンの環境構築、作業中に発生しそうなトラブルと解決法を集めたページです。

**※書きかけ※**

# 環境構築編

## Ecilpseのダウンロードファイルを解凍したら、エラーとなる

パスが長すぎるため解凍時にエラーとなる場合があります。

→「C:\Eclipse」のような浅い階層に展開する

→「pleiades-e4.5-java-jre_20160312.zip」→「pleiades.zip」のように圧縮ファイルのファイル名を短くする

→Lhaplus等のツールではなく、Windows標準の解答ツールを使用する


## プロジェクトをインポートしたらコンパイルエラーが発生

→Javaのバージョンは1.8になっていますか？

・IntelliJの場合

　「File」→「Settings」を選択

　「Build,Extention,Deployment」→「BuildTools」→「Maven」→「Runner」を選択

　「JRE」の指定内容を確認

・Eclipseの場合

　※書きかけ※

## 「pom.xml」からMavenを起動すると、エラーになる

→Javaのバージョンは1.8になっていますか？



## プロジェクトを実行できない

・「実行」→「Spring Boot App」が表示されない

　→SpringBootのインストールは済んでいますか？

　　下記の「1-3. Springプラグインのインストール」を参照

　　https://github.com/java-women/ChatToolForBeginners/wiki/%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99(Eclipse%E7%89%88)



# アプリ実行編

## 直前の変更が反映されない

※書きかけ※

## チャットツールの「Send」ボタンが動作しない

※書きかけ※