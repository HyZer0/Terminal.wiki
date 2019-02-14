# apt-cyg のダウンロード・インストール方法について
1. wget コマンドでgithub からapt-cyg をダウンロード
    ```
    wget https://raw.githubusercontent.com/transcode-open/apt-cyg/master/apt-cyg
    ```
1. chmod コマンドで実行権限を付与
    ```
    chmod 755 apt-cyg
    ```
1. mv コマンドでapt-cyg を/bin ディレクトリへ移動
    ```
    mv apt-cyg /usr/local/bin/
    ```
1. apt-cyg コマンドの-m オプションでupdate を実行
    ```
    apt-cyg -m ftp://ftp.iij.ad.jp/pub/cygwin/ update
    ```