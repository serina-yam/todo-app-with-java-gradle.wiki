## スタートガイド
VSCodeでの実行方法を記載します。<br />
コマンドでの実行方法は、「[README](https://github.com/serina-yam/todo-app-with-java-gradle)」を参照してください。

### 💻 ローカル環境構築方法

#### 1. リポジトリをローカル環境にクローン

```bash
git clone https://github.com/serina-yam/todo-app-with-java-gradle.git
```

#### 2. インストールした「todo-app-with-java-gradle」ディレクトリをVSCodeで開く

#### 3. プラグイン「[Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)」をインストールする

![Dev Containers](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/daeb67a3-aa20-4ddd-ae93-452ef9217e93)

#### 4. コマンドパレットで「開発コンテナ: コンテナでリビルドして再度開く」を選択

##### コマンドパレットを開く方法
- WindowsおよびLinux: Ctrl + Shift + P
- macOS: Command + Shift + P
- 上部メニューの表示＞コマンドパレットを選択
![開発コンテナ_コンテナでリビルドして再度開く](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/9a9993c6-ea74-456b-9f31-ed81b1466d13)

#### 5. application.properties の置き換え

以下にあるファイルを、AWS S3 で配布したファイルに置き換えてください。<br />
パス： app/src/main/resources/application.properties<br />

コマンドを使用する場合の例です。

```zsh
mv -f /Users/XXXXXX/Desktop/application.properties app/src/main/resources/application.properties
```

#### 6. アプリケーションを起動

左メニュー：エクスプローラーのJAVA PROJECTSから、todo-app-with-java-gradleの起動ボタンをクリックして起動する。
![JAVA PROJECTSからアプリケーションを起動](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/c78d4bf9-5016-456f-8f66-08486b4a349b)
![JAVA PROJECTSからアプリケーションを起動_確認](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/a3597f1c-7b8b-426c-a15c-44565e2300ed)

#### 7. ブラウザで確認

http://localhost:8080

#### 8. データベース確認

左メニュー：PostgreSQLから+ボタン(Add Connection)でDB情報を入力し接続する
DB情報は、propertiesファイルに記載されています。
![show-db](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/ae87c74c-0f96-4c16-84e9-83644750a3ae)


### ⛏️ ビルド方法

#### 1. ビルド

```zsh
make build
```

#### 2. クリーンアップ

```zsh
make clean
```

### ⛑️ テスト実行方法

#### 1. テスト実行

左メニュー：テストから実行したい箇所で起動ボタンをクリックして起動する
![test実行](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/4104b948-d54d-49c1-a4d8-91998fa7960d)

#### 2.ビルド時に作成されたテスト結果を見る

```zsh
make show-test
```
表示されたhtmlをLive Serverで開く
![open-test-with-live-server](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/29d4eb9d-a473-4bb5-8639-442968aa80e5)

#### 3.ビルド時に作成されたカバレッジ結果を見る

```zsh
make show-coverage
```
表示されたhtmlをLive Serverで開く
![open-coverage-with-live-server](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/fdccba53-310c-40ee-b01a-3e2e3ef5f4ee)

