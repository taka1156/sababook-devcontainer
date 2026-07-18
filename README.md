# SaBA Dev Container環境

書籍『［作って学ぶ］ブラウザのしくみ──HTTP、HTML、CSS、JavaScriptの裏側』を動かすための環境です。

以下のリポジトリを参考に、VSCodeのDev Containerで起動できるようにしたものです。

https://github.com/sbleru/sababook

## 前提条件

- Docker / Docker Compose
- Visual Studio Code
- VSCode拡張機能 [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## 起動方法

1. このリポジトリをクローンする

   ```bash
   git clone <このリポジトリのURL>
   cd <このリポジトリのディレクトリ>
   ```

2. VSCodeで開く

   ```bash
   code .
   ```

3. コマンドパレット（`Cmd/Ctrl + Shift + P`）から `Dev Containers: Reopen in Container` を選択する

4. コンテナのビルドが完了するまで待つ（初回のみ時間がかかります）

## ブラウザアプリケーションの実行

1. ブラウザで [http://localhost:6080](http://localhost:6080) にアクセスし、「接続」ボタンを押しておく

2. VSCodeのターミナル（コンテナ内）で、実行したい章のシミュレーターを起動する

   ```bash
   # 章番号は適宜置き換える（例: ch0）
   ./run_on_docker.sh ch0/saba
   ```

3. アプリケーションを起動する

   ```bash
   saba
   ```

4. noVNC画面上でWasabiOSの起動・動作が確認できれば成功

> Webページの表示確認（Addressバーに`test.html`を入力するなど）は、対応する章まで進んでから追記予定です。

## 補足

- Rustのツールチェーンは書籍のサンプルコードとの互換性を優先し、バージョンを固定しています
- `docker-compose.yml`でQEMUのKVMアクセラレーションが使えるよう `/dev/kvm` へのデバイスアクセスと `privileged: true` を設定しています。KVMが使えない環境（Docker Desktop on Mac/Windowsなど）では、この設定を削除しないとコンテナが起動しない可能性があります
