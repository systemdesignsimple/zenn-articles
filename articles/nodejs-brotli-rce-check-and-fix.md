---
title: "Node.jsのBrotliデコーダーにメモリ破壊の脆弱性。CVE-2026-111497の確認と修正"
emoji: "🔒"
type: "tech"
topics: ["nodejs", "security", "brotli", "zlib", "vulnerability"]
published: true
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/nodejs-brotli-rce-check-and-fix/

影響を受けるNode.jsは、22.23.4、24.22.1、26.12.1以上へ更新します。できれば2026-11-11のセキュリティリリース、22.23.5、24.22.3、26.13.1へ。そのあと再起動し、動いている全てのプロセスを確かめます。CVE-2026-111497は、攻撃者が用意したBrotliの入力で、node:zlibが使うネイティブのデコーダーのメモリを壊す弱点です。22.x、24.x、26.xのどれかで、修正版より古いビルドがBrotliを外部から解凍するサービスは、対象です。20.x以前には修正がありません。

この記事は、自分が持つシステムや管理するシステムを守るためのものです。


## 影響を受けているか
| 系統 | 影響を受ける版 | 修正版 |
|---|---|---|
| 26.x | 26.12.1未満 | 26.12.1 |
| 24.x | 24.22.1未満 | 24.22.1 |
| 22.x | 22.23.4未満 | 22.23.4 |
| 20.x以前 | 常に（サポート終了） | 修正なし |

まず、手元のランタイムを数えます。次のコマンドは、入っているものや設定されたものを教えます。ただ、すでに動いているサービスが何を実行しているかまでは証明しません。パスを読んだり、新しい`node`を起動したりするだけだからです。

```sh
# runtime inventory only
which -a node | while read n; do echo "$n $($n -v)"; done      # every node on PATH
systemctl show -p ExecStart <service>                           # binary a unit is configured to start
docker exec <container> node -p process.versions.node           # starts a new process in the container
kubectl exec <pod> -- node -p process.versions.node             # same, per pod
```

確かな答えは、動いているプロセスの内側から取ります。すでに守っているデバッグ用やヘルスチェック用のエンドポイントに、これを足します。

```js
app.get('/internal/runtime', (req, res) => res.json({
  pid: process.pid,
  node: process.versions.node,
  execPath: process.execPath,
}));
```

[`process.versions`](https://nodejs.org/api/process.html#processversions)が報告するのは、そのコードを実行しているランタイムです。全てのレプリカと全てのワーカー（クラスターワーカー、PM2のインスタンス、Pod）で呼び、PIDやインスタンスIDを版の横に記録します。そうしないと、ロードバランサーの後ろで1つだけ修正済みのレプリカが答えて、残りを覆い隠します。

自分の入力のうち、どれがデコーダーに届くかも調べます。

```sh
grep -rnE "brotliDecompress|createBrotliDecompress|BrotliDecompress" \
  --include='*.js' --include='*.mjs' --include='*.ts' . | grep -v node_modules
```

一致がなくても安心はできません。依存関係があなたの代わりに`node:zlib`を呼びます。The Hacker Newsは、`br`応答への[`fetch()`](https://thehackernews.com/2026/10/brotli-decoder-flaw-behind-nodejs-rce.html)も経路だと[報じています](https://thehackernews.com/2026/10/brotli-decoder-flaw-behind-nodejs-rce.html)。公式の勧告が挙げるのは`node:zlib`だけです。

## 今すぐ直す
```sh
nvm install 22 && nvm alias default 22                 # resolves to 22.23.4 or newer
brew upgrade node@22                                   # Homebrew
sudo apt-get update && sudo apt-get install --only-upgrade nodejs   # NodeSource deb
sudo dnf upgrade nodejs                                # rpm based
```

```dockerfile
# 22.23.4 fixes CVE-2026-111497; 22.23.5 (2026-11-11) adds later security fixes
FROM node:22.23.5-bookworm-slim
```

コンテナは`docker build --pull`で作ります。キャッシュされたベースレイヤーを使い回さないためです。ディストリビューションがNodeを共有のシステムBrotliライブラリにリンクしている場合、修正はそのライブラリのパッケージに入ります。ディストリビューションのトラッカーでCVE-2026-111497を確認します。

ディスク上のバイナリが新しくなっても、すでに起動しているプロセスは変わりません。再起動して、各インスタンスでエンドポイントを呼びます。

```sh
sudo systemctl restart <service>
pm2 restart all
kubectl rollout restart deployment/<name> && kubectl rollout status deployment/<name>
```

終わったと言えるのは、挙げた全てのPIDやPodが、修正済みの`node`の版と、期待どおりの`execPath`で答えたときです。

## なぜ危険か
解凍は、サービスの端で動きます。上流の応答を解くHTTPクライアント、Nodeで書いたプロキシ、リクエストボディを膨らませるアップロードハンドラー。どれも、検証や業務ロジックが見る前に、信頼できないバイトをデコーダーへ渡します。そのデコーダーはネイティブコードで、アプリやその秘密情報、ソケットと同じアドレス空間に住んでいます。

欠陥は、デコーダーが1つの悪い状態をどう分類するかにあります。[Node.jsの勧告](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases#nodejs-brotli-decoder-out-of-bounds-write-permits-remote-code-execution-cve-2026-111497---high)によれば、デコーダーは無効なブロック切り替えを、入力がもっと要るという合図として扱います。解凍を続けると、8バイトの内部バッファーをあふれ、プロセスのメモリを壊すことがあります。勧告が挙げる結果は、クラッシュ、メモリの漏洩、リモートコード実行です。CISAはこのBrotliの欠陥を2026-10-27に[既知の悪用された脆弱性のカタログ](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-111497)へ追加しました。実際に悪用されている記録です。

ストリーミングで呼ぶ側は、「入力がもっと要る」と言われれば、次のチャンクを渡すのが当然の動きです。恒久的なエラーなら、ストリームはそこで終わっていました。だからこそ、信頼できないデータをストリーミングで解く経路から先に修正します。

## 私たちのラボ
[`node-brotli-check-lab.mjs`](https://github.com/systemdesignsimple/labs/blob/main/labs/security/node-brotli-check-lab/node-brotli-check-lab.mjs)を、2026-11-07 02:33 UTCに私たちのMacで動かしました。ラボはインストール済みのランタイムを変更せず、細工したBrotliデータを送ることもありません。PATH上のNode、`/usr/local/bin/node`は22.13.1で、修正版の22.23.4より古いものでした。

ラボは公式の`node-v22.23.4-darwin-arm64`ビルドを一時フォルダに落とし、SHA-256をnodejs.orgの`SHASUMS256.txt`と照合してから、同じチェックを両方のバイナリで実行しました。

| テスト | 入力 | 22.13.1 | 22.23.4 |
|---|---|---|---|
| 修正版より古いか | nodeの版 | true | false |
| Brotliの往復、同期API | 64行のJSON | ok `7a3d975` | ok `7a3d975` |
| Brotliの往復、同期API | 4096行のJSON | ok `0b20394` | ok `0b20394` |

ハッシュは、解凍した出力のSHA-256の先頭の文字です。2つのJSONは両方のビルドで往復に成功し、出力は同じでした。

同じメジャー内に留めると、変更は小さくなります。22.13.1から22.23.4へ。新しいビルドは修正版のしきい値を満たしました。スキャンでは329のソースファイルを調べ、`node_modules`を除いて、BrotliのAPIへの参照は見つかりませんでした。それでも更新します。依存関係や`fetch()`が、自分のコードがAPIを名指ししなくても`br`を解くからです。

![私たちのnode-brotli-check-labのターミナル出力: node node-brotli-check-lab.mjs を実行した結果](https://systemdesignsimple.com/img/posts/nodejs-brotli-rce-check-and-fix/lab-run.webp)

| チェック | 結果 |
|---|---|
| 修正版より古い（22.13.1） | 1/1 |
| 修正版のしきい値を満たす（22.23.4） | 1/1 |
| 両方で通った正しい往復 | 2/2 |

このキャプチャは、ラボの古いラベル（「attack inputs」「REPRODUCED」「BLOCKED」）を使っています。上の表の版の比較として読んでください。攻撃の入力は送っていません。

このラボが証明しないことも、はっきりさせます。脆弱性を再現したわけでも、修正を検証したわけでもありません。メモリ書き込みと、22.23.4でのその解消は、Node.jsの勧告にもとづきます。私たちは1台のMacで版を比べ、同期APIだけを2つのJSONで試し、あなたのコンテナや依存関係は見ていません。

## 今日更新できない場合
公式の勧告に、回避策や設定の切り替えはありません。直し方は修正版です。20.x以前は、サポートされている系統への移行です。それまでは、露出の大きさで順番を付けます。外部の上流やアップロード、第三者のメッセージからBrotliを解くサービスから先に。更新後の確認は同じです。各インスタンスの`process.versions.node`を、PIDやPod名と一緒に記録します。

## タイムラインと出典
| 日付 | 出来事 |
|---|---|
| 2026-10-21 | Node.jsが22.23.4、24.22.1、26.12.1を公開し、CVE-2026-111497を修正 |
| 2026-10-27 | CISAがCVE-2026-111497をKEVカタログに追加、期限2026-11-10 |
| 2026-11-07 | 私たちのラボの実行: 22.13.1は修正前、22.23.4は修正済み |
| 2026-11-11 | Node.jsのセキュリティリリース22.23.5、24.22.3、26.13.1（[勧告](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases)）。上の22.23.4、24.22.1、26.12.1も、この新しい版が必要です |

出典は[Node.jsの2026年10月のセキュリティリリース](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases)と、[v22.23.4のリリースノート](https://nodejs.org/en/blog/release/v22.23.4)、[`node:zlib`のドキュメント](https://nodejs.org/api/zlib.html)です。

## よくある質問
### brotliDecompressを自分で呼んでいません。影響はありますか?

あるかもしれません。HTTPクライアントやプロキシ、ボディパーサーがあなたの代わりに`node:zlib`を呼びます。The Hacker Newsは、`br`応答への`fetch()`も経路だと報じています。公式の勧告が挙げるのは`node:zlib`だけです。自分のコードが何をしていても、ランタイムを更新します。

### ネイティブアドオンを作り直す必要がありますか?

V8やNode固有のAPIを使うアドオンは、メジャーをまたぐと作り直しが要るかもしれません。[Node-APIのアドオンは互換性を保てる場合があります](https://nodejs.org/api/n-api.html#implications-of-abi-stability)。依存関係ごとに確認します。同じメジャー内のパッチリリースが、最も小さい変更です。

### イメージを固定のnodeタグにピン留めしています。それで十分ですか?

十分ではありません。`docker build --pull`で作り直し、デプロイして、動いている各インスタンスを確認します。固定タグが決めるのは意図したランタイムの版です。確かめるのは、動いているコンテナのほうです。

## 私たちの見解
私たちのラボでは、22.13.1が修正版より古く、22.23.4が修正済みでした。正しいBrotliの往復は2/2で、両方のビルドで同じ結果でした。スキャンした329のファイルに、BrotliのAPIへの直接の参照はありませんでした。それでも更新します。依存関係が、自分のコードの知らないところで`br`を解くからです。

ここでチームが滑るのは、再起動のところです。修正済みのCLIが横にあっても、長く動いている古いプロセスはそのままです。シェルから見ると直ったように見えます。だからこそ、各インスタンスのエンドポイントで確かめるのが、私たちが信頼するチェックです。

この記事は、原因と直し方だけを扱います。Node.jsの公式の勧告と、使い捨てのデータで行った自分たちのオフラインのラボにもとづきます。

関連記事: [Node.jsセキュリティ](https://systemdesignsimple.com/nodejs-security-common-vulnerabilities/)、[APT署名の確認](https://systemdesignsimple.com/apt-package-signature-flaw-check-and-fix/)、[Railsアップロードの欠陥の確認](https://systemdesignsimple.com/rails-imagemagick-upload-flaw-check-and-fix/)。どれも、動いている版を確かめる同じ習慣を使います。
