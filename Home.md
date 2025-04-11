Welcome to the local-setting wiki!

このプロジェクトは開発環境の設定・構築を自動化することを目的としています。

### How to Bulid umechan 
プロジェクト毎の開発環境の設定と自動化の手順

現時点では下記環境を想定して実装が行われています。<br/>
下記以外での環境の自動化を希望する場合はissuの作成とSlackの[#umechan](https://beenos.slack.com/archives/C055W51K9GQ)チャンネル宛にご連絡ください。
* 言語: php, mysql
* 環境: Docker

***

<details>
<summary style="font-size: medium">ディレクトリ構成</summary>

```
umechan
└── src
    ├── app
    │   ├── commands (localSetting.shから呼ばれる機能を実装したシェルを配置)
    │   │   └──  modules (プロジェクト毎に初期設定、更新、削除機能を実装したシェルを配置)
    │   ├── helpers (フレームワークや同階層を用いた高度な機能を実装)
    │   └── lib (oo-bash-frameworkからインポート)
    │       ├── oo-bootstrap.sh (import)
    │       ├── Array (import)
    │       ├── String (import)
    │       ├── TypePrimitives (import)
    │       ├── UI (import)
    │       ├── util (import)
    │       └── util-ume（上記importした内容以外で必要なbashコマンドの拡張機能を実装）
    ├── config (プロジェクト毎に環境構築に必要な情報をjson形式の設定ファイルを実装)
    └── resource (非機能要件の各種ファイルを配置)
```
</details>

***

<details>
<summary style="font-size: medium">コード規約</summary>

* 変数名はスネークケース
* 関数名はキャメルケース（SSHやAWSなどの固有名詞を除く）
  * util-ume
    * bashコマンドをベースとした関数の拡張機能の実装を目的とする
    * 上記の理由から基本的にはclass化しない
    * ファイル名はコマンド名や機能に準ずる1語で命名する

  * helpers機能
    * `util`ディレクトリの機能や同階層のシェルを複合的に使用し、より高度な操作を目的とする
    * helpers機能は`commands`ディレクトリで使用されることを前提とする
    * ファイル名はキャメルケースで、機能に準ずる1-2語で命名する
      * モジュール固有のファイルに関しては語数の制限はない

  * commands機能
    * `util`、`helpers`ディレクトリの機能を複合的に使用し、より高度な独立した操作を目的とする
    * `localSetting.sh`で使用されることを前提とする
    * ファイル名はキャメルケースで、機能に準ずる1-2語で命名する
      * モジュール固有のファイルに関しては語数の制限はない
    * BOOTSTRAPをsourceした、bashファイルを作成する。
    * `util/exception`を必ずimportする
    * モジュール固有のファイルは`modules`ディレクトリに配置する
  * resourceファイル
    * 機能外のファイルを配置する
    * モジュール固有のファイルは`modules`ディレクトリに配置する
      * alias名は下記を参考に、、、
        * dejima => .alias_dejima
        * apollo-shopping => .alias_apollo-shopping

</details>

***

<details>
<summary style="font-size: medium">実装手順</summary>

<h4>1.リポジトリのクローン</h4>

下記手順にて当該プロジェクトをクローンする

``` shell
# ホームディレクトリに移動
cd ~

# workspaceディレクトリを作成して移動
mkdir ~/workspace && cd ~/workspace

# githubのdejima/umechanからクローン
git clone git@github.com:dejima/umechan.git
```


<h4>2. 設定ファイルを作成する</h4>
<section>
- src/config配下にプロジェクト名.jsonを作成
  - プロジェクト名はキャメルケースとする
  - プロジェクト名.jsonに必要設定を下記を参考に追記
<details>
<summary style="font-size: small">Jsonの形式</summary>

   ```json
   {
      "git": { // gitに関する情報
        "remote_domain": "dejima/apollo-shopping.git",
        "remote_branch": "dev",
        "skip": { // gitでskipしたいフォルダやファイルに関する情報
          "dir": "",
          "target_list": [
            "docker/.env",
            "docker/docker-compose.yml"
          ]
        }
      },
      "docker": {
        // Docker関連設定: コンテナのドメイン名やディレクトリ構成、シェルの種類などを指定
        "domain": "apollo_shopping", // Dockerコンテナ内で使うプロジェクト名や区別用ドメイン
        "dir": {
          "default": "docker", // Dockerファイルのある場所
          "yml": "docker",     // docker-compose.ymlファイルのある場所
          "archive": "src/app", // docker-compose.ymlとappコンテナにデプロイされるディレクトリが異なる場合に設定
          "deploy": {
            "repository": "src",
            "container": "app/"
          }
        },
        "shell_type": "/bin/sh", // Dockerコンテナで実行するシェルの種類
        "env": { // Dockerコンテナ実行時に利用する環境変数
          "APOLLO_SHOPPING_HTTP_PORT": 8100, // Webサーバとして利用するポート
          "APOLLO_SHOPPING_DB_PORT": 3506, // MySQLコンテナなどDBを動かす際のポート
          "APOLLO_SHOPPING_DB_APOLLO_PORT": 3606 // 別のApollo用データベースポートや連携時に利用するポート
        },
        "config": {
          "app_port": "APOLLO_SHOPPING_HTTP_PORT",
          "db_port": "APOLLO_SHOPPING_DB_PORT"
        },
        "local": [ // appコンテナの疎通チェックに関する情報
          {
            "end_point": "http://localhost:8100",
            "response_code": 404
          }
        ]
      },
      "database": {
        // DBに関する設定: 環境ごとの接続情報やユーザ/パスワードを定義
        "default": {
          "root": {
            "user": "root",
            "password": "apollo"
          },
          "admin": {
            "user": "apollo",
            "password": "apollo"
          },
          "host": "db",
          "using": "buyee",
          "charset": "utf8mb4",
          "collation": "utf8mb4_unicode_ci"
        },
        "inspector": {
          "admin": {
            "user": "buyee_deploy",
            "password": ""
          },
          "host": "host.docker.internal:37060",
          "using": "buyee"
        },
        "port_forward": { // リモート(本番やステージング、AWS)とローカルをつなぐためのSSHポートフォワード設定
          "stg": {
            "local_port": 33060,
            "profile": "buyee-stg",
            "server": "ec2-user@18.182.48.147",
            "secret_id": "apollo-shopping-stg",
            "ssh_key_path": "stg/apollo-stg-bastion.pem"
          },
          "prd": {
            "local_port": 34060,
            "profile": "buyee-prd",
            "server": "ec2-user@13.230.58.40",
            "secret_id": "apollo-shopping-prd",
            "ssh_key_path": "prd/apollo-prd-bastion.pem"
          },
          "aws": {
            "keys": {
              "user": "DB_USERNAME_APOLLO",
              "password": "DB_PASSWORD_APOLLO",
              "remote": {
                "host": "DB_HOST_APOLLO",
                "port": "DB_PORT_APOLLO"
              },
              "using": "DB_DATABASE_APOLLO"
            }
          }
        }
      }
    }
   ```
</details>
</section>

<h4>3. aliasファイルの作成</h4>
- src/resource/modules配下にプロジェクト名のディレクトリを作成
- .alias_プロジェクト名のファイルを作成し必要なaliasを設定
  - プロジェクト名はgitリポジトリのドメイン名とする
    - dejima/apollo-shopping.git => apollo-shopping
  - apollo-shoppingをベースとする

<h4>4. hooksファイルの作成</h4>
- src/resource/modules/プロジェクト名配下にhooksディレクトリを作成
  - プロジェクト名はキャメルケースとする
  - `pre-pus`hや`pre-commit`などの必要なファイルを設置する

<h4>5. 必要な場合のみ、その他プロジェクト固有の何かしら</h4>
- その他プロジェクト固有の設定ファイルやシェルがあれば、src/resource/modules/プロジェクト名配下に設置
  - プロジェクト名はキャメルケースとする

<h4>6. 必要な場合のみ、tSSH関連の設定shellを実装する</h4>
- src/app/helpers/ssh配下にプロジェクト名.shを作成
  - プロジェクト名、関数名はキャメルケースとする
    - apolloをベースとするが初期設定機能はdejimaを参考にする

<h4>7. 必要な場合のみ、tool関連の設定shellを実装する</h4>
- src/app/helpers/tool配下にプロジェクト名.shを作成
  - プロジェクト名、関数名はキャメルケースとする
    - apolloをベースとする

<h4>8. 環境構築shellを実装する</h4>
- src/app/commands/modules配下にプロジェクト名.shを作成
  - プロジェクト名、関数名はキャメルケースとする
  - プロジェクト名.shに環境構築必要なコマンドを設定
    - apollo-shoppingをベースとする

</details>
