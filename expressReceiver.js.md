Glitchは5分使用されていないとスリープしてしまうため、newRelicで定期的にリクエストを投げて起こしている。

そのため、GETできるエンドポイントを作成する。

実際の処理はindex.jsに記述している。

`expressReceiver.app.get("/", (_req, res) => {
  console.log("waking");
  res.sendStatus(200);
});`