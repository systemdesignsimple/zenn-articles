---
title: "AIの返事が少しずつ表示される理由: ストリーミングと、終わりを知る方法"
emoji: "🌊"
type: "tech"
topics: ["llm", "streaming", "sse", "claude", "openai"]
published: true
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/why-ai-replies-in-pieces-streaming/

AIの返事が少しずつ表示されるのは、生成されたテキストをアプリが届いた順に画面へ出しているからです。ClaudeとOpenAIのAPIは、そのテキストをserver-sent eventsで送れます。ストリームの最後にはイベントが来て、アプリはそれを見て「なぜ止まったのか」を知ります。

## なぜ少しずつ届くのか

テキストを作る仕事と、届ける仕事は別です。届け方はアプリ側が選びます。ストリーミングは、返事がまだ作られている途中から小さなイベントで送る方式で、終わりが存在する前に先頭を表示できます。[OpenAIのストリーミングガイド](https://developers.openai.com/api/docs/guides/streaming-responses?api-mode=responses)にはデフォルトの動きが書かれています。ストリーミングを求めなければ、APIは出力全体を作ってから、1つのHTTPレスポンスでまとめて返します。出力が長いとその待ち時間が効いてきます。ストリーミングなら、残りが生成されている間に先頭の表示や処理を始められます。

![OpenAI APIドキュメント「Streaming API responses」の冒頭。デフォルトではモデルの出力全体を生成してから1つのHTTPレスポンスで返し、ストリーミングでは全体の生成中に先頭を表示し始められると書かれている](https://systemdesignsimple.com/img/posts/why-ai-replies-in-pieces-streaming/openai-default-whole-output-16x9.webp)

*OpenAI APIドキュメント、Streaming API responsesの冒頭段落。2026-11-22にChromeで私たちが撮影しました。出典: [developers.openai.com](https://developers.openai.com/api/docs/guides/streaming-responses?api-mode=responses)。*

有効化はリクエストの設定1つです。

| API | 設定 | 方式 |
|---|---|---|
| Claude Messages API | `"stream": true` | Server-sent events |
| OpenAI Responses API | `stream=True` | Server-sent events |

Server-sent events（SSE）は、長く開いたままのHTTPレスポンス用のテキスト形式です。イベントは `field: value` の行が数行で、空行で終わります。WebSocketや独自の方式を使うアプリもありますし、返事全体をためてから後でアニメーションするアプリもあります。画面で少しずつ見えるだけでは、どの方式かは分かりません。

## 1片は単語なのか

そうとは限りません。Claude Messages APIでは、各片はデルタ、つまり `index` で指定されたコンテンツブロックへの差分更新です。[Claudeのストリーミングページ](https://platform.claude.com/docs/en/build-with-claude/streaming)のサンプルでは、テキストの片は `content_block_delta` で、その `text_delta` に入っているのは `"ello frien"` です。単語の区切りにはなっていません。届いた片はそのままつなげてください。空白を足してはいけません。

ツールの入力も分割されて届きます。ページのツール利用サンプルでは、入力は部分的なJSON文字列で届き、ためておいて `content_block_stop` が来てからJSONとして解析するよう書かれています。

## アプリは終わりをどう知るのか

完了イベントはプロバイダごとに違います。Claudeのストリーミングページには、Messages APIのストリームがたどる流れが載っています。

1. `message_start`。contentが空のMessageオブジェクトが入ります。
2. コンテンツブロックが並びます。各ブロックは `content_block_start`、任意の数の `content_block_delta`、`content_block_stop` です。
3. `message_delta` が1つ以上。最終Messageへのトップレベルの変更が入ります。
4. 最後に `message_stop` イベント。

![Claude Platform Docs「Streaming messages」ページのEvent typesの節。message_start、content_block_startとcontent_block_deltaとcontent_block_stopを持つコンテンツブロック、message_delta、そして最後のmessage_stopという流れが書かれている](https://systemdesignsimple.com/img/posts/why-ai-replies-in-pieces-streaming/claude-event-flow-16x9.webp)

*Claude Platform Docs、Streaming messagesのEvent types。2026-11-22にChromeで私たちが撮影しました。出典: [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/streaming)。*

基本サンプルの終わりはこうなります（サンプル全体は `message_start` から始まります）。

```text
event: content_block_stop
data: {"type": "content_block_stop", "index": 0}

event: message_delta
data: {"type": "message_delta", "delta": {"stop_reason": "end_turn", "stop_sequence":null}, "usage": {"output_tokens": 15}}

event: message_stop
data: {"type": "message_stop"}
```

| イベント | アプリが知ること |
|---|---|
| `content_block_stop` | ブロック1つが完了。ツール入力なら、ここでJSONを解析できる |
| `message_delta` | `stop_reason` などのトップレベルの変更（基本サンプルでは `end_turn`、ツールサンプルでは `tool_use`）。usageのトークン数は累計 |
| `message_stop` | ストリームの最後のイベント |
| `ping` | 返事については何も分からない。何回でも来うる |
| `error` | ストリームの途中で何かが失敗した。例えば `overloaded_error` で、ページによるとストリーミングなしなら通常はHTTP 529になる |

新しいイベントタイプが追加される可能性も、ページに注意書きがあります。OpenAI Responses APIはイベント名が違います。ガイドに挙がっている主なものは `response.created`、`response.output_text.delta`、`response.completed`、`error` です。

## クライアントはストリームをどう読むのか

ネットワークが渡してくるのはバイト列で、読み取りの区切りはイベントの区切りと合いません。1回の読み取りが `data:` 行の途中で終わることもあれば、次に3つのイベントが丸ごと入っていることもあります。[SSEの解析ルール](https://html.spec.whatwg.org/multipage/server-sent-events.html#event-stream-interpretation)はプレーンテキストを行ごとに処理します。JSONはClaude APIが `data` フィールドに入れているもので、形式自体が要求しているわけではありません。

要点はシンプルです。バイト列はストリーミングUTF-8で復号し、未完成の行は次の読み取りに回します。コロンで始まる行はコメントなので飛ばします。他の行は最初のコロンで分け、空行が来たらイベントを確定させます。dataバッファが空なら何も確定させません。そのうえで、ClaudeのイベントならdataをJSONとして解析し、`type` と `index` で適用します。公式SDKや実績のあるSSEパーサーがこの辺りを処理してくれるので、自前で書くのは理由があるときだけにしましょう。

APIと画面の間にあるものが、バイトを止めてしまうこともあります。レスポンスをバッファするリバースプロキシ（nginxは [`proxy_buffering`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffering) がデフォルトで有効です）があると、配送が遅れたりまとまったりして、テキストが大きな塊で、あるいは最後に一気に出てきます。遅れがどこにあるかを見るには、最初の `content_block_delta` の時刻をサーバーとクライアントの両方で記録し、経路上の各プロキシのバッファ設定を確認します。

## 壊れ方

| 何が壊れるか | 見え方 | 見つけ方と直し方 |
|---|---|---|
| プロキシやミドルウェアのバッファリング | テキストが塊で、あるいは一気に届く | 時計を合わせたうえで最初のイベント時刻をサーバーとクライアントで比べ、プロキシ設定を確認する。その経路ではバッファリングを切る（nginxは `X-Accel-Buffering: no` レスポンスヘッダーも受け付ける） |
| 読み取り1回をイベント1つとして解析する、全フレームをJSONとして解析する | ランダムなJSON解析エラー、テキストの欠落 | 行ごとに解析し、コメントとdataのないフレームは飛ばす |
| `message_stop` の前に接続が閉じる | 文の途中で止まった返事が、終わったように見える | 未完了として扱い、再試行や続きを提案する |
| ストリーム途中の `error` イベント | 部分的なテキストの後に何も来ない | 部分的なテキストのそばにエラーを出す。完了扱いにしない |
| `stop_reason` が `max_tokens` | トークン上限で切れたテキスト | 返事が切り捨てられたことをユーザーに伝える |

途中で切れたストリームについては、届いた分を残して続きのリクエストを送るのがClaudeページの復旧アドバイスです。Claude 4.5以前のモデルでは、部分的な応答を新しいassistantメッセージの先頭として入れます。Claude 4.6以降では、部分的な応答と続きの指示を入れたuserメッセージを送ります。ツール利用やthinkingのブロックは部分復旧できないので、直近のテキストブロックから再開します。

## 私たちの見方

答えを待っている人がいるなら、最初の言葉が早く見えることは、パーサーや追加の処理、難しくなるモデレーションに見合うことが多いです。どんなリクエストにも、待ち・失敗・キャンセルがあります。ストリーミングはそこに部分的な出力を足します。画面に出たテキストが、完成した返事にならないかもしれない、という状態です。私たちが最初にテストしたいバグは、部分的な返事が完成したように表示されることです。テキストが現れる様子を誰も見ていないなら、SDKにメッセージ全体を集めさせて、その作業は省きましょう。

*本記事は公開APIドキュメントと一般的なストリーミングの仕組みを説明したもので、特定の会社やアプリの非公開システムではありません。*
