## 概要
![service-image](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/5ce7ec25-6cf2-46e5-a812-9a74401ac9a4)

<!-- ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/serina-yam/todo-app-with-java-gradle) -->
<!-- ![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/serina-yam/todo-app-with-java-gradle/build-and-test.yml?logo=github&label=CI%2FCD&color=%23008080) -->

Todoを管理できるアプリです。

元々は、Javaを学習して2年目のときに、使用したことがないGradleの学習と業務で使用していたThymeleafの理解を深めるために作成しました。<br />
今回は、その追加実装をしたものになります。

## サービス構成図

![Diagram](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/afbeebf7-02c7-4f0c-8ec2-0aaaa597e1c1)


## 使用技術一覧
**フロントエンド:** JavaScript

- フォーマッター: Prettier
- テンプレードエンジン: Thymeleaf
- CSSフレームワーク: Bootstrap

**バックエンド:** Java 17

- フォーマッター: Prettier
- テストフレームワーク: JUnit 5
- 主要パッケージ: Spring Boot, Jacoco

**DB:** postgreSQL

**CI / CD:** GitHub Actions

**認証:** Spring Security 5

**ローカル実行環境:** Docker / Docker Compose

## 技術選定理由
理由や躓いた点はZennにまとめています。

[Java(gradle) × postgreSQL × Dockerで作成したTodoアプリを作成するまで〜技術選定理由・躓いた点まとめ〜](https://zenn.dev/serina_yam/articles/e4ccceb7444ab9)

## 主要対応一覧

### 機能

- GitHub・Googleアカウントを利用したログイン機能
- ユーザー名, パスワードでのユーザー登録 / ログイン機能
- Todoの取得 / 追加 / 更新 / 削除機能

### 画面

- ログイン画面
- ユーザー登録画面
- 一覧画面
- Todo追加画面

## ER図

![er](https://github.com/serina-yam/todo-app-with-java-gradle/assets/64587946/9e7e028a-a2fe-4948-bb49-8fac2b029535)

## 画面遷移図

[Figma 画面遷移図](https://www.figma.com/file/HELA6mNzMQI2FZv8zYIKP2/Todo-App-with-Java-Gradle?type=design&node-id=58%3A113&mode=design&t=crSMdl516BU72YLb-1)