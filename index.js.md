## boltの設定

boltがslackの認証を行うため、tokenとsigningSecretが必要。

`const app = new App({
  token: TOKEN,
  receiver: expressReceiver
});`

expressReceiverは

`const expressReceiver = new ExpressReceiver({
  signingSecret: SIGNING_SECRET
});`

signingSecretを読んでいるので、以上で認証情報の設定が完了する。

## expressReceiverの設定

`expressReceiver.app.get("/", (_req, res) => {
  console.log("waking");
  res.sendStatus(200);
});`

定期リクエストのためのエンドポイントの設定。

https://github.com/GuildWorks/gbbs_slack_bolt/wiki/expressReceiver.js

## gbbsCommandの設定

`app.command("/gbbs", gbbsCommand);`

スラッシュコマンド **/gbbs** に対するイベントリスナーを設定している。
commandのイベントのため、`app.command`で受け取る。

## modalSubmitの設定

`app.view("view_modal", ({ ack, body, view, context }) => {
  ack();
  modalSubmit({ body, view, context });
});`

モーダルのsubmitに対するイベントリスナーを設定している。
viewのイベントのため、`app.view`で受け取る。

## boltの起動

`(async () => {
  await app.start(process.env.PORT || 3000);
  console.log("⚡️ Bolt app is running!");
})();`

全ての設定が終わったので、boltを起動する。