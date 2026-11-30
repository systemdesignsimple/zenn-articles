---
title: "Webhookとポーリング: ジョブの完了をどう知るか"
emoji: "🔔"
type: "tech"
topics: ["webhook", "github", "polling", "rate-limit", "system-design"]
published: true
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/webhooks-vs-polling-how-the-job-tells-you-its-done/

ポーリングとWebhookの違いは、向きです。ポーリングは「終わった?」と何度も聞きに行くこと。Webhookは、終わったときにサーバーがHTTPで知らせてくれることです。GitHub Actionsの実行を2件、1秒に1回ポーリングすると、1時間で7,200件のリクエストになります。認証済みユーザーの上限は1時間5,000件なので、この2件だけで超えてしまいます。


## ポーリングとWebhookの違いは何か
GitHub Actionsのワークフロー実行は、いつ終わるか呼ぶ側には分かりません。ポーリングでは、`GET /repos/{owner}/{repo}/actions/runs/{run_id}`を数秒おきに送り、statusがcompletedになるのを待ちます。実行が終わってから次の確認までの間だけ、結果を知るのが遅れます。失敗したポーリングやバックオフ、レート制限の待ち時間があれば、さらに遅れます。

Webhookは向きを逆にします。URLを登録してイベントを選ぶと、そのイベントが起きたときにサーバーがそのURLへHTTP POSTを試みます。実行全体なら`workflow_run`を購読します。completedの配信は、成功でも失敗でも届くので、ハンドラーは`workflow_run.conclusion`を読みます。実行には複数のジョブがあり得て、ジョブごとに`workflow_job`イベントがあります。

## GitHubのレート制限にポーリングは何回入るか
GitHubの[レート制限のページ](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)によれば、認証済みユーザーは1時間5,000件のリクエストを使えます。そのユーザーのリクエストは同じ枠を分け合います。GitHub Enterprise Cloudの組織が持つGitHub Appがユーザーの代わりに出すリクエストは15,000件です。installation tokenとActionsの`GITHUB_TOKEN`は別の枠があります。

```text
# polling-arithmetic (arithmetic, not a measurement)
1 poll per second  = 3,600 requests per hour, per run watched
2 runs at once     = 7,200 per hour  > 5,000
1 poll every 10 s  = 360 per hour per run; 13 runs = 4,680, 14 runs = 5,040
assumes: every poll counts, one token, nothing else spending its budget
```

ポーリングする側は二次制限にも当たります。GitHubによれば変わることがあり、1つのRESTエンドポイントで1分あたり900ポイントなどがあります。一部のエンドポイントのポイント単価は公開されていません。

正しく認可された条件付きリクエストで304 Not Modifiedが返れば、プライマリレート制限には数えません。GitHubの[RESTのベストプラクティス](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)にあるとおり、保存した`etag`を`if-none-match`に入れ、有効な`Authorization`ヘッダーを付けます。

![GitHub Docs、Best practices for using the REST API、Avoid pollingの節: APIをポーリングする代わりにWebhookイベントを購読すること、どうしてもポーリングするならx-poll-intervalヘッダーを守ること](https://systemdesignsimple.com/img/posts/webhooks-vs-polling-how-the-job-tells-you-its-done/github-docs-avoid-polling.webp)

GitHub Docs、「Best practices for using the REST API」、Avoid polling。2026年11月19日にChromeでキャプチャ。出典は[docs.github.com](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)。

どうしてもポーリングするなら、`x-poll-interval`ヘッダーがあるときは、その秒数以上は待ちます。304でも遅れは残ります。実行が確認の直後に終われば、次の確認まで結果は分かりません。

## 私たちのシミュレーション: 200件のジョブ
私たちのラボのスクリプト`labs/sd-44/compare-polling-vs-webhook-delay.mjs`は、シード44のシミュレーションです。シミュレーション時計の上で動かし、GitHubは呼びません。200件のジョブが2秒から30秒で終わり、各ネットワークホップは50ミリ秒プラスマイナス20ミリ秒、10シミュレーション分で止めます。再試行する行は、1秒、2秒、4秒、8秒のあとに再試行する汎用の送信側です。GitHub自体は再試行しません。フォールバックの行は、各ジョブを60秒おきにポーリングし、そのポーリングは必ず成功します。中央値とp95の遅れは、10シミュレーション分以内に分かった結果だけの数字です。2026年11月19日の再実行の結果は次のとおりです。

| 方法 | 1ジョブあたりの試行回数 | 「まだ」の答え | 中央値の遅れ(分かった結果) | p95の遅れ(分かった結果) | 10分後に不明(200件中) |
|---|---|---|---|---|---|
| 1秒おきにポーリング | 16.75 | 94% | 0.568秒 | 0.978秒 | 0 |
| 10秒おきにポーリング | 2.09 | 52% | 4.555秒 | 8.851秒 | 0 |
| Webhook | 1.00 | 0% | 0.050秒 | 0.068秒 | 0 |
| Webhook、5%の呼び出しが欠落、再試行なし | 1.00 | 0% | 0.051秒 | 0.069秒 | 13 |
| WebhookのURLがダウン、送信側の再試行だけ | 5.00 | 0% | なし | なし | 200 |
| WebhookのURLがダウン、再試行と60秒おきのポーリング | 6.00 | 0% | 43.745秒 | 56.823秒 | 0 |

1秒ポーリングは速いですが、1ジョブあたり16.75件のリクエストを送り、その94%は「まだ終わっていない」という答えです。Webhookは1ジョブあたり1回の配信で、中央値の遅れは0.050秒でした。ただし、5%の呼び出しが欠落して再試行がなければ、200件のうち13件の結果が10分後も分かりませんでした。URLがダウンして送信側の再試行だけだと、200件すべて不明です。60秒おきのポーリングを足すと、すべて分かりますが、中央値の遅れは43.745秒になります。

## GitHubのWebhookを受け取るには
GitHubの[Webhookのベストプラクティス](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)では、10秒以内に2XXを返さないと、その配信は失敗として記録されます。だから、署名を確認し、耐えなければならない障害(プロセスのクラッシュ、ノードの損失)に耐えるストレージに配信を保存してから、2XXを返します。実際の作業はあとで別のワーカーがやります。HTTPSを使い、Webhookシークレットは必ず設定します。

`X-Hub-Signature-256`のHMACは、生の本文だけを対象にします([配信の検証](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries))。`X-GitHub-Delivery`と`X-GitHub-Event`は署名の外です。だから、奪われた本文と署名は、別の配信IDやイベント名で送り直しても検証を通ります。あとから来た配信のIDを借りれば、その実行が重複として落とされることもあります。

私たちのデモは、署名された本文から決めます。`action: "completed"`で`workflow_run`オブジェクトがある本文は、イベントヘッダーが何と言っても保存します。ヘッダーが食い違えば、アラートとして記録します。重複排除のキーは、同じ本文から取る`workflow_run.id`と`run_attempt`です。再実行ではattemptが新しくなります。attempt番号が有効でない完了本文は、番号を推測しません。調整ジョブや人が確認するための隔離テーブルに入れます。2XXは、挿入がコミットされてから返します。ストレージが失敗すれば500です。

```js
// excerpt from the lab's github-webhook-receiver.mjs: the decisions that matter
req.on('end', () => {
  const raw = Buffer.concat(chunks);
  if (!signatureOk(raw, req.headers['x-hub-signature-256'])) return res.writeHead(401).end();
  const body = JSON.parse(raw);                       // 400 on bad JSON in the full file
  const run = body.workflow_run;                      // decide from the SIGNED body
  if (body.action !== 'completed' || !run?.id) return res.writeHead(204).end();
  const attempt = run.run_attempt;
  if (!Number.isInteger(attempt) || attempt < 1) {
    park.run(deliveryId, raw.toString('utf8'));       // quarantine, reconcile via the API
    return res.writeHead(202).end('quarantined');      // (500 if this insert fails, in the full file)
  }
  const runKey = `${run.id}:${attempt}`;              // one row per run attempt
  try {
    // INSERT ... ON CONFLICT (run_key) DO NOTHING; commits before we answer
    const { changes } = insert.run(runKey, deliveryId, raw.toString('utf8'));
    res.writeHead(202).end(changes === 1 ? 'saved' : 'duplicate');
  } catch {
    res.writeHead(500).end(); // nothing committed: GitHub records a failure, redeliver later
  }
});
// a separate worker reads unprocessed rows, does the work, then marks each row done
```

## 配信が失敗したらどうなるか
GitHubの[失敗した配信のページ](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries)は、失敗した配信を自動で再配信しないと書いています。過去3日分の配信は再配信できます。手でやるか、最近の配信を一覧にして、状態がOKでないものをREST APIで再配信するスクリプトを定期実行します。MarketplaceとSponsorsの配信には、そうしたエンドポイントがありません。再配信も失敗することがあるので、繰り返し失敗したらアラートを出します。

長い停止に備えて、気になる実行の調整ジョブも用意します。実行を始めたとき、あるいは最初に見たときに実行IDを記録し、数分おきに`GET /repos/{owner}/{repo}/actions/runs/{run_id}`で開いた実行を取り、completedになるまで続けます。再実行では同じIDで`run_attempt`が上がるので、選んだ窓のあいだ再確認リストに残します。この設計は、記録した実行だけを確認します。ほかの実行を見つけるには、Webhookか人か、別のAPI一覧ジョブが必要です。

## 私たちの見解
数少ないチェックなら、ポーリングで十分です。1件のビルドを待つスクリプトや、1分おきに更新するダッシュボードのような場合です。1秒に1回ポーリングする実行が1件あるだけで、1時間5,000件の枠の72%を使います。実行が多かったり、遅れの目標がきつかったり、トークンを分け合っていたりすれば、Webhookでその確認のほとんどをなくせます。

代わりに、受け取る側のコストが増えます。署名の確認、実行ごとにキーを付けた挿入を2XXの前にコミットすること、冪等なワーカー、再配信スクリプト、調整ジョブです。未処理の行がワーカーの処理より速くたまっても、キューがバーストを吸収するあいだ、受け取る側は10秒以内に答え続けます。

## FAQ
### Webhookはポーリングより速いですか?

成功したWebhookのほうが早く届くことはありますが、配信の遅れとポーリングの間隔によります。ポーリングは、間隔1回分までの待ち時間にリクエスト時間を足したものが遅れになります。私たちのシード付きシミュレーションでは、1例であって一般則ではありませんが、10秒おきのポーリングは中央値の遅れが4.555秒、Webhookは0.050秒でした。

### GitHubは失敗したWebhook配信を再試行しますか?

いいえ。GitHubは失敗した配信を自動で再配信しません。手で再配信するか、状態がOKでない配信を見つけてREST APIで再配信するスクリプトを定期実行します。

### 304 Not Modifiedの応答はGitHubのレート制限に数えますか?

プライマリレート制限には数えません。条件付きリクエストが有効なAuthorizationヘッダーで出され、答えが304である場合です。変わったデータを200で返すポーリングは数えられます。

この記事は、一般的なパターンと、2026年11月19日に確認したGitHubの公開ドキュメント、それに私たち自身のシード付きシミュレーション(シミュレーション時計の上)をもとにしています。特定の会社の非公開システムの話ではありません。シミュレーションの数字は、私たちが選んだ設定によるもので、設定が変われば変わります。実際のトラフィックも、GitHub APIの呼び出しも使っていません。
