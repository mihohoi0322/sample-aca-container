# Hello World コンテナー

Nginxで静的HTMLを配信し、`/` にアクセスすると「Hello World」を表示します。
非rootで動く `nginxinc/nginx-unprivileged:stable-alpine` を使用し、コンテナー内の `0.0.0.0:8080` でHTTPを受け付けます。
アプリのフレームワークやビルド処理はありません。

## ローカルでビルド

Dockerを起動し、このリポジトリのルートで実行します。
Azure Container Apps向けに `linux/amd64` を指定します。
Apple Siliconなどの別アーキテクチャでは、Dockerのエミュレーション対応が必要です。

```sh
docker build --platform linux/amd64 -t sample-aca-container:local .
```

## 起動と動作確認

ホスト側のポートはlocalhostだけに公開します。
ポート8080が使用中なら `127.0.0.1:18080:8080` などに変更し、確認用URLも合わせて変更してください。

```sh
docker run --detach --platform linux/amd64 \
  --name sample-aca-container \
  --publish 127.0.0.1:8080:8080 \
  sample-aca-container:local

curl --fail --include --retry 5 --retry-all-errors --retry-delay 1 \
  http://127.0.0.1:8080/
```

HTTPステータス `200 OK` と、本文の `<h1>Hello World</h1>` を確認します。
起動直後の接続失敗に備えて、確認コマンドは最大5回再試行します。
ブラウザーでも同じURLを開けます。

## 停止と削除

```sh
docker stop sample-aca-container
docker rm sample-aca-container
```

## レジストリへの発行例

以下は手動で発行する場合の参考例です。
このリポジトリには、Azureへのデプロイ、レジストリへの自動プッシュ、インフラ構築、CI/CDの処理は含めていません。

既存のAzure Container Registryと、そのレジストリへのプッシュ権限、Azure CLIでのログインが必要です。
`myregistry` は既存レジストリのリソース名に置き換えてください。
ログインサーバー名は推測せず、レジストリから取得します。
`docker push` はリモートのレジストリを変更するため、発行するときだけ実行してください。

```sh
ACR_NAME=myregistry
LOGIN_SERVER=$(az acr show --name "$ACR_NAME" --query loginServer --output tsv)
az acr login --name "$ACR_NAME"
docker tag sample-aca-container:local "$LOGIN_SERVER/sample-aca-container:v1"
docker push "$LOGIN_SERVER/sample-aca-container:v1"
```

## Azure Container Appsで使う場合

発行した `ログインサーバー名/sample-aca-container:v1` をイメージとして指定します。
非公開レジストリの場合は、Container Appにイメージをプルする権限を設定してください。
ACRではマネージドIDを使い、レジストリの権限モードに応じたプル権限を付与できます。

HTTPイングレスを有効にし、外部公開が必要なら外部からのトラフィックを許可します。
**ターゲットポート**は `8080` に設定します。
公開URLのHTTPS接続はContainer Apps側で終端するため、このコンテナーはHTTPのまま使用します。
デプロイ後は公開URLの `/` で「Hello World」を確認してください。

ここに記載したAzure側の操作は手順の説明のみで、実行していません。
