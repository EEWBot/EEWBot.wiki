## 注意点（必ずお読みください）

- バージョン`2.5.0`より、緊急地震速報に[Project DM-D.S.S](https://dmdata.jp/)を利用します。
- 利用にあたって、**Project DM-D.S.Sの[再配信ポリシー](https://dmdata.jp/docs/eew#%E5%86%8D%E9%85%8D%E4%BF%A1%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC)に違反する可能性があります。** 最新の再配信ポリシーを確認し、必ず必要な許可を得て使用してください。
  - 緊急地震速報の二次配信は、サービスにより推奨されていない行為であることをご留意ください。
  - 開発者による公式インスタンスは、法人契約を利用しています。

## Project DM-D.S.Sについて
- 緊急地震速報（予報）と緊急地震速報（警報）の両方を配信するには、緊急地震（予報）区分`eew.forecast`の契約が必要です。
  - 緊急地震（警報）区分`eew.warning`を追加契約する必要はありません。
- 初期設定ではWebSocket接続数を1、`dmdataMultiSocketConnect`を有効にすると2消費します。
- 残り接続数に関わらず、WebSocket接続試行時に、同一IDのEEWBotの残っているWebSocket接続を終了します。
  - 同じBotアカウントを使い（同じBotトークンを使い）EEWBotを多重起動すると、正常にWebSocketに接続できなくなります。
- [注意点](Botをホストする#注意点必ずお読みください)にも記載しています通り、サービスの許可が必要な場合、許可を得ずに使用しないでください。

APIキーには以下の許可が必要です
- `contract.list`
- `socket.start`
- `socket.list`
- `socket.close`
- `eew.get.forecast` (`eew.forecast`契約の場合)
- `eew.get.warning` (`eew.warning`契約の場合)

許可ドメイン(リファラ)を設定した場合、config.jsonの項目`dmdataOrigin`を設定してください。

## Javaバージョン
||8|11|17|
|-|-|-|-|
|~2.3.x|✅|❌|❌|
|2.4.x|✅|✅|✅|
|2.5.x~|❌|✅|✅|

## 環境変数
いずれも設定は任意です。  
設定すると、config.jsonの内容より優先されます。
|||
|-|-|
|`TOKEN`|Discord Bot トークン|
|`DMDATA_API_KEY`|Project DM-D.S.SのAPIキー|
|`DATA_DIRECTORY`|Botが永続化する必要のあるファイルを保存するベースディレクトリのパス|
|`CONFIG_DIRECTORY`|Botが設定ファイルを生成/読み込むベースディレクトリのパス|

## config.json
|項目|説明|
|-|-|
|`token`|Discord Botのトークン|
|`enableKyoshin`|強震モニタから情報を取得するフラグ<br>（互換性維持目的の設定であり、**可能な限り使用せず、Project DM-D.S.Sに移行してください**）|
|`kyoshinDelay`|強震モニタを取得する間隔（秒）|
|`quakeInfoDelay`|地震情報を取得する間隔（秒）|
|`dmdataAPIKey`|Project DM-D.S.SのAPIキー|
|`dmdataOrigin`|Project DM-D.S.Sにリクエストするオリジン（`https://`または`http://`から始まるURL）|
|`dmdataMultiSocketConnect`|Project DM-D.S.SにWebSocketを二重で接続するフラグ<br>有効にするとWebSocket接続数を2消費し、東京エンドポイントと大阪エンドポイントに同時接続します|
|`nptServer`|時刻同期に使用するNTPサーバのアドレス|
|`defaultLanuage`|言語設定（現在機能していません）|
|`systemChannel`|Botが配信の高速化のために使用するテキストチャンネルのID|
|`debug`|デバッグモードの有効化フラグ|
