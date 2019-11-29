Glitchは5分使用されていないとスリープしてしまうため、newRelicで定期的にリクエストを投げて起こす。

newRelic https://synthetics.newrelic.com/

そのため、GETできるエンドポイントを作成する。

実際の処理はindex.jsに記述している。

`expressReceiver.app.get("/", (_req, res) => {
  console.log("waking");
  res.sendStatus(200);
});`

レスポンスとして常に200を返し、コンソールに`waking`が表示される。