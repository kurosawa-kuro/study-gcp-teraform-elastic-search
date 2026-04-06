# Elasticsearch / Elastic Cloud 入門

---

## Elasticsearch = JSON を入れて全文検索するエンジン

```
{"title": "検索入門", "content": "全文検索の基礎"}  ← これを入れると
"検索" で探せる。スコア付きで関連順に返る。
```

---

## RDB との違い

| | RDB | Elasticsearch |
|---|---|---|
| データ | テーブルの行 | JSONドキュメント |
| 検索 | `WHERE LIKE '%検索%'`（遅い） | 転置インデックス（速い） |
| 結果順 | 自分で `ORDER BY` | **関連度スコア順（自動）** |

---

## Elastic Cloud = Elasticsearch のマネージドサービス

サーバー構築・運用不要。Kibana（ブラウザ管理UI）も自動で付く。
Terraformで Elastic Cloud と GCP の両方を一括構築する。

<img src="image/image-1.png" width="50%">


---

## 用語

| 用語 | 一言 |
|------|------|
| インデックス | JSONの入れ物（≒テーブル） |
| ドキュメント | 1件のJSON（≒行） |
| `_score` | 関連度スコア（自動計算） |
| refresh | 投入データを検索可能にする操作 |
| Kibana | ブラウザで使える管理・可視化UI |
| Elastic Cloud | Elasticsearch + Kibana のホスティングサービス |

---

## Elastic Cloudでよく使う画面

デフォルトのトップ画面  
<img src="image/image-2.png" width="50%">

デプロイメントの種類はHostedとServerlessの2つがあり、今回はHostedで進めました  
<img src="image/image-3.png" width="50%">

ElasticsearchにアクセスするためのエンドポイントURLやユーザー名・パスワードの確認はKibanaで行います  
<img src="image/image-4.png" width="50%">

Kibanaのホーム画面です。Elasticsearch、Observability、Security、Analyticsの各機能にアクセスできます  
<img src="image/image-5.png" width="50%">

KibanaからElasticsearchのエンドポイントURLを確認できます。API Keysの発行もここから行います  
<img src="image/image-6.png" width="50%">

---

## Terraformによるデプロイ

`make deploy-all`でTerraform applyを実行し、Elastic CloudやGCPリソースを構築します  
<img src="image/image-7.png" width="50%">

デプロイ完了後、Artifact RegistryのURLやElasticsearchのエンドポイントが出力されます  
<img src="image/image-8.png" width="50%">

---

## Cloud Runでの実行

GCPコンソールのCloud Run画面からジョブの状態を確認できます  
<img src="image/image-9.png" width="50%">

Secret Managerから接続情報を取得してElasticsearchにアクセスします  
<img src="image/image-10.png" width="50%">

---

## 検索の実行

`make search Q=Cloud`でキーワード検索を実行した結果です  
<img src="image/image-11.png" width="50%">

---

## KibanaのDev Tools

KibanaのDev Toolsから直接Elasticsearchにクエリを発行して結果を確認できます  
<img src="image/image-12.png" width="50%">
