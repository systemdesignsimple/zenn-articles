---
title: "垂直スケーリングと水平スケーリング: 大きなサーバー1台か、小さなサーバー8台か"
emoji: "🎲"
type: "tech"
topics: ["systemdesign", "aws", "retry", "backend"]
published: true
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/vertical-vs-horizontal-scaling/

垂直スケーリングは、1台のマシンにCPUやメモリを足すことです。水平スケーリングは、ロードバランサーの後ろに同じサービスのインスタンスを増やすことです。どちらが速いかは、実は測ってみないと分かりません。私たちのラボでシミュレーションしてみたところ、スループットはほぼ互角で、大きく差がついたのはサーバーが止まったときでした。

## 私たちのラボで比べた2つの形

私たちのラボ（[`labs/sd-18`](https://github.com/systemdesignsimple/labs/tree/main/labs/sd-18)）は、仮想時間で動く離散イベントシミュレーションです。各リクエストは平均5 msのCPU時間（Erlang-2分布）とストアの読み取り1回を必要とし、到着はポアソン過程です。コストは全部、私たちが選んだ仮定の数字です。

```text
vertical:   1 instance, 8 cores, one shared queue
            store in-process behind one mutex, mean hold 0.4 ms, core held while waiting
            assumed contention: +3% CPU per request per extra core
horizontal: 8 one-core instances, round robin
            LB hop 0.3 ms each way; separate store, 0.25 ms hop each way, 0.15 ms per read
            +0.3 ms CPU to encode and decode the store reply
```

下の数字は、短い窓のチェック（エラーなし、p95が200 ms以下、バックログの増加がコア数か窓内到着の2%の大きい方以下）を通過した一番高いステップの完了レートです。長期的に持続できる容量の推定ではありません。

| コア数 | 垂直 done/s | 水平 done/s |
|---|---|---|
| 2 | 342 | 371 |
| 4 | 661 | 747 |
| 8 | 1,198 | 1,413 |
| 8（コストをそろえた場合） | 1,617 | 1,579 |

ここが大事なところです。ベースラインの差の大半は、私たちが選んだコストから来ています。コストをそろえた実行では、両方に同じ非同期ストアを与え、競合もホップもエンコードもなしにしました。各リクエストは5 msのコア時間で、どちらも上限は 8 / 5 ms = 1,600/s です。結果は2.4%以内の差に収まりました。垂直の1,617が上限を1%超えているのは、3秒の窓ではサービス時間のランダムさと窓の開始時のバックログが効くためです。シードは1つで信頼区間もないので、私たちは引き分けと見ています。

![One tall big server rack on the left with a small in-process store database under it; on the right a load balancer box and a rail leading to eight small server racks sharing one store database](https://systemdesignsimple.com/img/vertical-vs-horizontal-scaling/b01.webp)

*私たちのラボの2つの設計。ストアを同じプロセスに持つ大きなサーバー1台か、ロードバランサーの後ろで1つのストアを共有する小さなサーバー8台か。*

## 大きなサーバー1台を止めるもの

共有ミューテックスは、リクエストをまたいでストアへのアクセスを直列化します。平均0.4 msの保持時間は、それだけで2,500 reads/sという上限を作ります。

「コアが増えるごとに+3%」は、[Universal Scalability Law](https://www.perfdynamics.com/Manifesto/USLscalability.html)のσ項をCPU時間だけに当てた、簡略化した競合モデルです。8コアでは各リクエストのCPUは 5 × (1 + 0.03 × 7) = 6.05 ms で、そこにロック保持の0.4 msが加わります。

| 競合 | リクエストあたりの最小占有 | 上限 | ラボの短い窓 |
|---|---|---|---|
| 0% | 5.400 ms | 1,481/s | 1,398/s |
| 1.5% | 5.925 ms | 1,350/s | 1,289/s |
| 3%（ベース） | 6.450 ms | 1,240/s | 1,198/s |
| 6% | 7.500 ms | 1,067/s | 1,027/s |

競合の仮定を動かすだけで大きなサーバーは371/s動き、ベースラインの差215/s全体より大きくなります。実機では競合はメモリ帯域、NUMA、コア間を行き来するキャッシュライン、ガベージコレクションから来ます。見つけ方は、コア数を変えて負荷テストすることです。あと、垂直方向の一番硬い天井、つまりプロバイダーが売る一番大きなインスタンスは、このラボでは無視しています。

## キューは1つか、8つか

8コアに1つのキューで供給すると、仕事がどこかで待っているのに空いているコア、という状態が起きません。指数分布の5 msサービスではこうなります。

```text
load       util   P(wait) M/M/8   P(wait) split M/M/1   mean wait M/M/8   mean wait split
599 /s     0.37   0.013           0.374                 0.01 ms           2.99 ms
839 /s     0.52   0.074           0.524                 0.10 ms           5.51 ms
1,200 /s   0.75   0.357           0.750                 0.89 ms           15.00 ms
1,500 /s   0.94   0.807           0.938                 8.07 ms           75.00 ms
```

キューを共有すると、待ちの確率も平均の待ち時間も下がります。ただ、この表はラボのレイテンシを予測するものではありません。ラボはばらつきの小さいErlang-2サービスとラウンドロビンを使っていて、どちらも差を縮めます。least-connectionsやpower-of-two-choicesのような振り分けは、共有の利点の一部を取り戻します。詳しくは[Google SREのロードバランシングの章](https://sre.google/sre-book/load-balancing-datacenter/)が参考になります。

## インスタンスが止まったら何が起きるか

私たちのラボでは、8コアのベースラインを839 req/s（1,198の70%）で10秒流し、4秒の時点でインスタンスを1つ止め、3秒後に再起動します。クライアントはリトライしません。

大きなサーバーは、処理中のものを全部失い、再起動まで到着を全部拒否します。処理中の仕事はLittleの法則で 839/s × 6.45 ms ≈ 5.4 と近似でき、ラボでは5を失いました。

```text
one big server   expected ≈ 839/s × 3 s + 5 in flight ≈ 2,522
                 lab: 2,543 of 8,413 failed = 30.23%
1 of 8 small     checks every 250 ms from 125 ms, eject after 2 misses
                 misses at 4.125 s and 4.375 s, ejected 375 ms after the kill
                 expected ≈ 839/s ÷ 8 × 0.375 s + 1 in flight ≈ 40
                 lab: 45 of 8,387 failed = 0.54%
```

N台のうち1台を失うコストは、検知までの時間だけ、およそトラフィックの1/Nです。250 ms間隔のチェックで2回外す設定なら、検知はクラッシュのタイミング次第で約250から500 msの間に入ります。

生き残った側に余裕も要ります。均等に負荷がかかったインスタンスが使用率uで1台の喪失に耐えるのは、`u × N / (N − 1) < 1` のときだけです。私たちのテストでは生き残った7台は約64%で動いていました。8台が95%で動いていると、1台失った瞬間に必要な使用率は 0.95 × 8 / 7 ≈ 109% になり、容量を超えます。

![One of eight small servers stopped with a red X; a failure card shows a bar reaching only 0.54% of all requests and a dotted line from the load balancer to the stopped server labelled out after 2 missed health checks](https://systemdesignsimple.com/img/vertical-vs-horizontal-scaling/b06.webp)

*小さなサーバー8台のうち1台を止めても、10秒のテストで失敗したのは0.54%でした。*

レプリカが可用性を上げるのは、障害があっても使えるコピーが残り、そこへ振り分けられるときだけです。ロードバランサーと共有ストアは全インスタンスと直列に並んでいて、このラボでは止めていません。[AWS Well-Architectedの信頼性の柱](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)は、全レイヤーに障害計画を求めています。

## 水平に広げるためにアプリに求められること

交換可能なWebレプリカなら、健康なインスタンスのどれでも、どのリクエストでも捌けるはずです。

| 状態 | 移す先 |
|---|---|
| セッション | 共有ストアか署名付きクッキー。スティッキーセッションは、そのインスタンスが止まると壊れます |
| アップロード | オブジェクトストレージ |
| プロセス内キャッシュ | ローカルキャッシュは使えますが、スケールや振り分けの変化でコールドミスや重複が起きます |
| cronジョブ | キューかロック。ないとN回動きます |
| データベース | 読み取りレプリカ。書き込みは大きなプライマリかパーティショニングが要ります |

インスタンスがステートレスになれば、オートスケーラーが台数を決められます。KubernetesのHPAの基本式は、要求CPUの60%を狙います。8ポッドが平均90%なら、基本式は ceil(8 × 90 / 60) = 12 を求めます（[Kubernetes HPA docs](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)）。レプリカはノードをまたいで、必要ならゾーンもまたいで広げてください。耐えたい障害のあとも容量が残るようにするのが先です。

## ラボを動かす

Node.js 22、標準ライブラリのみ、実時間で約0.3秒です。

```sh
node labs/sd-18/run.mjs
```

```text
matched store, vertical 8 core   | ... 1617 done/s ...
matched store, horizontal 8 x 1  | ... 1579 done/s ...
kill vertical at 839 req/s: 2543/8413 failed, in flight at kill 5 (lost 5) ...
kill horizontal at 839 req/s: 45/8387 failed, in flight at kill 4 (lost 1) ...
```

シードは固定なので、出力は正確に繰り返します。`contentionPerExtraCore`や`lockHoldMs`を変えると垂直の行が動き、`healthEveryMs`や`healthFailsToEject`を変えると水平のkill行が動きます。

![Terminal output of our sd-18 lab run: node run.mjs](https://systemdesignsimple.com/img/posts/vertical-vs-horizontal-scaling/lab-run.webp)
*私たちのsd-18ラボ実行後のターミナル。スループットの行と2つのkill行が見えます。*

## 私たちの見方

私たちのモデルでは、スループットの勝者は決められませんでした。結果は仮定したコストに従ったので、どちらの設計を信じる前に、自分のサービスで競合とストアのコストを測ってください。クラッシュの計算の方が堅いです。N台のうち1台は、生き残った側に余裕があれば、検知までの時間だけおよそトラフィックの1/Nで済みます。唯一のサーバーは、再起動まで全部を失います。

典型的なWebプロダクトなら、私たちはステートレスな層を、広げたレプリカとN − 1の余裕で水平に広げ、データベースはパーティショニングが要るまでレプリカ付きで上に伸ばします。負荷が余裕を持って収まり、数秒の停止が許容できるなら、1台のマシンも立派な選択です。

この記事は一般的なスケーリングのパターン、公開ドキュメント、そして私たち自身のキューイングシミュレーションを説明するものです。どの企業の非公開システムも説明していません。ラボの数字はすべて、仮定したコスト、シード1つ（1818）、Apple M2 Pro 1台、Node v22.13.1で実行した仮想時間のシミュレーションから来ています。どのマシンやクラウドやサーバーのベンチマークでもありません。
