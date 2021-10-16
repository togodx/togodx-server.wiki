Welcome to the TogoDX server wiki!

## 開発メモ

* [[v0.0]] 2021-08-06
* [[v0.1]] 2021-08-23
* [[v0.2]] 2021-08-25 
* [[v0.3]] 2021-09-03
* [[v0.4]] 2021-09-10
* [[v0.5]] 2021-09-15
* [[v0.6]] 2021-10-05 SQLite3版
* [[v0.7]] 2021-10-16 PostgreSQL版

## 関連リソース

* [公開環境](https://togodx.dbcls.jp/human/)
* [テスト環境](http://ep.dbcls.jp/togodx-server/build/)
* [開発環境](http://togodx-dx-server-dev.s3-website-ap-northeast-1.amazonaws.com/)
  * [togodx-config-human](https://github.com/togodx/togodx-config-human)の`develop`ブランチで[togodx-app](https://github.com/togodx/togodx-app)の`develop`ブランチを自動デプロイ
  * config や app (UI) をいじった場合、まずここで確認して、問題なければ以下の手順で本番環境に反映されます
    * app で develop -> main へのPR作ってマージしてリリースする (optional)
    * actions の Deployment: dx-server (https://github.com/togodx/togodx-config-human/actions/workflows/deploy.dx-server.yaml) を実行する
    * バックエンドはep6.dbcls.jp/human(TogoDX-server公開版)
* 旧[production](http://togodx-production.s3-website-ap-northeast-1.amazonaws.com/)
* 旧[dev-production](http://togodx-dev-production.s3-website-ap-northeast-1.amazonaws.com/)
* 旧[dev-dev](http://togodx-dev-dev.s3-website-ap-northeast-1.amazonaws.com/)
