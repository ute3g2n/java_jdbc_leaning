# java_jdbc_leaning

TechAcademy の JDBC 学習用に作成した Java / Maven プロジェクトです。  
MySQL の `world` データベースを使って、JDBC の基本接続、`Statement`、`PreparedStatement`、DAO 分離の流れを段階的に確認できます。

## 開発環境

- Java 11
- Maven
- MySQL
- JDBC Driver: `mysql-connector-java:8.0.23`

## プロジェクト構成

- `src/dbSample/DbConnectSample01.java`
  JDBC で MySQL に接続し、国データを取得する基本サンプルです。
- `src/dbSample/DbConnectSample02.java` - `src/dbSample/DbConnectSample05.java`
  JDBC の利用パターンを段階的に学ぶためのサンプルです。
- `src/dbSample/DbConnectSample06.java`
  `CountryDAO` を利用して国名検索を行うサンプルです。
- `src/dbSample/Review06.java`
  `PreparedStatement` を使って `person` テーブルを検索する復習用コードです。
- `src/dbSample/dao/CountryDAO.java`
  `country` テーブルへの検索処理を担当する DAO です。
- `src/dbSample/entity/Country.java`
  国情報を保持するエンティティです。
- `src/dbSample/util/DatabaseManager.java`
  DB 接続の共通処理です。

## 実行前の準備

1. MySQL を起動します。
2. `world` データベースを利用できる状態にします。
3. 必要に応じて、ソース内の接続先・ユーザー名・パスワードを自分の環境に合わせて修正します。

現状、接続情報はコード内に直接書かれています。

- URL: `jdbc:mysql://localhost/world?useSSL=false&allowPublicKeyRetrieval=true`
- User: `root`
- Password: `your_password`

学習用コードとしては動かしやすいですが、公開リポジトリでは本来 `.env` や設定ファイル分離に寄せるのが安全です。

## ビルド

```bash
mvn compile
```

## 補足

- Eclipse で作成された設定ファイルやビルド成果物は `.gitignore` で除外しています。
- 文字コードの影響で、一部ソースコメントが環境によって文字化けして見える場合があります。
