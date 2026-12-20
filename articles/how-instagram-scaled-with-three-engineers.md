---
title: "Instagramはエンジニア3人で1,400万ユーザーにどう伸びたのか"
emoji: "📸"
type: "tech"
topics: ["systemdesign", "instagram", "postgresql", "redis", "gearman"]
published: true
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/how-instagram-scaled-with-three-engineers/

2011年12月2日に公開されたInstagram Engineeringの記事「What Powers Instagram」によると、Instagramは公開から1年あまりで1,400万ユーザーを超えていました。エンジニアは3人です。シンプルで実績のある道具を使い、遅い処理はバックグラウンドに回していました。構成はこうです。Djangoのアプリサーバー、別ゾーンにレプリカを持つシャード化したPostgreSQL、フィード用のRedis、写真用のS3とCloudFront、そしてワーカー約200台のGearmanタスクキューです。

## 出典と、記事に出てくる数字

出典はInstagram Engineeringブログの記事1本、「What Powers Instagram: Hundreds of Instances, Dozens of Technologies」（2011年12月2日公開）です（[Instagram Engineering on Medium](https://medium.com/instagram-engineering/what-powers-instagram-hundreds-of-instances-dozens-of-technologies-adf2e22da2ad)）。私たちのキャプチャは[アーカイブされた元のTumblr記事](https://web.archive.org/web/20141204174910/http://instagram-engineering.tumblr.com/post/13649370142/what-powers-instagram-hundreds-of-instances)から撮りました。公開から1年あまりの時点のシステムを書いた記事なので、以下の数字はすべて2011年のスナップショットです。

| 記事の数字 | 何を数えているか |
|---|---|
| 1,400万以上 | ユーザー数。1年あまりで到達 |
| 3 | エンジニアの人数 |
| 25台以上 | Djangoアプリサーバー（High-CPU Extra-Large）。「ほんの数台」から増加 |
| 12 + 12 | メインのシャードクラスタ: Quadruple Extra-Largeメモリインスタンス12台と、別ゾーンのレプリカ12台 |
| 6 | Memcachedインスタンス |
| 約200 | Gearmanタスクキューを処理するPythonワーカー |
| 100台以上 | インスタンス総数。Amazon EC2上で運用と記事にあります |

## エンジニア3人、ルールは3つ

記事には、システム選びの原則が3つ書かれています。とにかくシンプルに保つこと。自分で作らず既存の道具を再利用すること。実績のある技術を選ぶこと。記事の残りの大半は、仕事ごとに既存の道具の名前を挙げていく形になっています。

![What Powers Instagramの冒頭。1年あまりで1,400万ユーザー以上、3つの原則、そしてエンジニアは3人だけという記述](https://systemdesignsimple.com/img/posts/how-instagram-scaled-with-three-engineers/principles-14-million-users-16x9.webp)

*What Powers Instagramの冒頭とOS / Hostingの節。黄色のハイライトは私たちが付けました。2026-11-22にWaybackのコピーからChromeで撮影。出典: Instagram Engineering (web.archive.org)。*

チームの小ささは、ホスティングの判断にも表れています。自前ホスティングはまだ深く検討していない、と記事にあります。理由は、エンジニアが3人しかおらず、必要なものもまだ変わり続けていたからです。

## データベースを12台に分けた方法

データの大半（ユーザー、写真のメタデータ、タグ）はPostgreSQLにあり、複数のPostgresインスタンスにシャード化されていました。シャーディングは、1つの論理データセットをシャードに分割してサーバーに分散させることです。1台が全行を持ったり、全書き込みを受けたりしなくて済みます。記事は別のシャーディング解説へリンクしていて、シャードキーの説明はここにはありません。キーとサーバーの対応付けの一般的な方法は[コンシステントハッシュ](https://systemdesignsimple.com/consistent-hashing-explained/)で扱っています。

![What Powers InstagramのData storageの節。データの大半はシャード化したPostgreSQL、メインクラスタは12台と別ゾーンのレプリカ12台、ワーキングセットをメモリに置くことが重要、Pgbouncerで接続をプール](https://systemdesignsimple.com/img/posts/how-instagram-scaled-with-three-engineers/postgres-shard-cluster-16x9.webp)

*What Powers InstagramのData storageの節。黄色のハイライトは私たちが付けました。2026-11-22にChromeで撮影。出典: Instagram Engineering (web.archive.org)。*

| 層 | 記事の説明 |
|---|---|
| シャード化したPostgreSQL | ユーザー、写真のメタデータ、タグ。メインのシャードクラスタはQuadruple Extra-Largeメモリインスタンス12台、別ゾーンにレプリカ12台 |
| レプリケーションとバックアップ | Streaming Replicationでマスターとレプリカ（起動ツールとしてrepmgrがお気に入りと記載）。EBSスナップショットを頻繁に取得し、XFSをフリーズして整合性を保つ |
| Pgbouncer | アプリサーバーからPostgreSQLへの接続をプール。性能に大きな差が出たと記事にあります |
| Redis | メインフィード、アクティビティフィード、セッション。Quadruple Extra-Largeメモリインスタンス数台で、サブシステムごとにシャード化することも |
| Memcached | キャッシュ用に6台 |
| Amazon S3 + CloudFront | 写真ファイル（数テラバイト）をS3に置き、CloudFront CDNで配信 |
| Apache Solr | ジオ検索用。メディアのエントリをシャード化したあとに導入 |

メインクラスタだけでも12 + 12 = 24台のデータベースインスタンスです。レプリカはプライマリから変更を受け取り、少し遅れて追随します。プライマリが落ちれば昇格もできます。レプリカを別ゾーンに置けば、レプリケーションの遅れとフェイルオーバーの組み方次第で、ゾーン障害でもデータが残ります。読み取り側は[1台が書き、10台が読む](https://systemdesignsimple.com/one-database-writes-ten-read/)で、引き継ぎは[メインサーバーが午前3時に死んだら](https://systemdesignsimple.com/main-server-dies-at-3am/)で扱っています。

PostgreSQLはクライアント接続ごとにサーバープロセスを1つ起動します。アプリサーバー25台以上がそれぞれ接続を開けば、すぐ積み上がります。Pgbouncerは本物の接続を少なめに開いておいて貸し出します。[PgBouncer](https://www.pgbouncer.org/features)のトランザクションモードでは、接続はコミットのたびにプールへ戻ります。

## ワーキングセットをメモリに置いた理由

ワーキングセットは、ある期間によくアクセスされるデータのことです。記事によると、AmazonのネットワークディスクであるEBSは、必要なだけのディスクシーク回数を支えられなかったそうです。だからワーキングセット全体をメモリに置くことが決定的に重要でした。Redisにも同じ理由があります。全データがメモリに収まらなければなりません。

フェイルオーバーで引き継いだマシンは、メモリが冷えた状態から始まることがあります。最初の読み取りはディスクへ行きます。記事はvmtouchを挙げていて、新しいマシンのメモリ状態を別のマシンに合わせて温めるために使っていたそうです。他のキャッシュ層も冷えます。その話は[キャッシュが隠れる5つの場所](https://systemdesignsimple.com/five-places-a-cache-can-hide/)にあります。

## タスクキューがアップロードを速く保った方法

タスクキューは、ワーカーが処理するジョブを保持します。ジョブを作ったリクエストの外で処理されることが多く、そのリクエストはジョブを待ちません。Instagramが使っていたのはGearmanです。もともとDanga Interactiveで書かれたタスクキューです。写真をTwitterやFacebookへ共有することと、新しい写真をリアルタイム購読者へ通知することがキューに入りました。

![What Powers InstagramのTask Queue and Push Notificationsの節。TwitterやFacebookへの共有はGearmanへ入り、メディアのアップロードが早く終わる。Pythonワーカー約200台、フィードのファンアウトもGearmanで実行](https://systemdesignsimple.com/img/posts/how-instagram-scaled-with-three-engineers/gearman-200-workers-16x9.webp)

*What Powers InstagramのTask Queue and Push Notificationsの節。黄色のハイライトは私たちが付けました。2026-11-22にChromeで撮影。出典: Instagram Engineering (web.archive.org)。*

記事の言い方では、キューのおかげで「メディアのアップロードが早く終わる」ようになり、遅い部分はバックグラウンドで動きます。キューを処理するPythonワーカーは常時約200台で、共有先のサービスごとに分かれていました。

フィードのファンアウトもGearmanで動いていました。ファンアウトは、1つの更新を多くの宛先へ届けることです。新しい投稿をフォロワー全員のフィードへ入れる、といった処理で、仕事量はフォロワー数と一緒に増えます。これをキューで回したおかげで、投稿の速さは、フォロワーの多いアカウントでも作りたてのアカウントでも同じに感じられました。記事はメインフィードにRedisを挙げていますが、ファンアウトがそこへどう書くかまでは書いていません。書き込み時ファンアウトと読み取り時ファンアウトの一般的な比較は[フィード設計の解説](https://systemdesignsimple.com/design-instagram-feed/)にあります。

## バックグラウンドジョブが生き延びなければならないこと

Gearmanの配信ルールは記事に書かれていません。ここから先は一般論です。仕事をリクエストの外へ移すと、失ったり繰り返したりする新しい経路が生まれます。

| 故障 | 何が起きるか | 対策 |
|---|---|---|
| レコードを保存したあと、ジョブをキューに入れる前にプロセスが死ぬ | 写真はあるのに共有されない | レコードとアウトボックス行を1つのデータベーストランザクションで書く。ワーカーがアウトボックス行をジョブに変える |
| ワーカーが仕事を終えたあと、確認応答の前に死ぬ | at-least-onceのキューがジョブをもう一度渡し、2回実行される | ジョブを冪等にする。キーは `share:<photo_id>:twitter` のように付ける。外部サービスの場合、そのサービスがキーを尊重するか、重複排除の確実な手段を用意していないと効かない |
| ジョブの到着がワーカーの処理より速い | 共有やフィード更新が数分遅れて現れる | キューの深さと最古のジョブの年齢でアラートする。まずボトルネックを探す。ワーカーを増やしても、呼び先のデータベースや外部APIに余裕がなければ効かない |

アウトボックスが埋めるのは1つの隙間です。リレープロセスがコミット済みのアウトボックス行を読み、キューに入れ、送信済みの印を付け、成功するまで再試行します。キューに入れたあと印を付ける前にリレーが落ちれば、もう一度キューに入るので、キューには重複が届くことがあります。ワーカーは再配信を処理できなければなりません。[AWSのアウトボックス解説](https://docs.aws.amazon.com/en_en/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)もそう書いています。キューに入れたファンアウトにも代償があります。フォロワーのフィードは、キューの待ち時間と処理時間の分だけ投稿より遅れます。

## トレードオフ

| 選択肢 | 向いていること | 代償 | 使う場面 |
|---|---|---|---|
| リクエストの中で仕事をする | コードがシンプルで、画面が更新された時点で結果が確定する | ユーザーが全ステップを待つ。遅い外部API1つで全アップロードが遅くなる | 仕事が短く、ユーザーが結果を必要とするとき |
| ワーカー付きタスクキュー | 応答が速い。遅い、または不安定な仕事をユーザーから離して再試行できる | アウトボックス、冪等性、滞留の監視、画面上の保留状態が必要 | 共有、メール、サムネイル、ファンアウト |
| キュー経由の書き込み時ファンアウト | フィードが非同期に用意され、投稿は速いまま | 投稿あたりの仕事がフォロワー数で増える。フォロワーが更新到着前に読むことがある | ほとんどのアカウントのフォロワー数が控えめなとき |

## 私たちの見方

チームが選んだのは、定評のある道具とホスティングされた基盤でした。技術ブログでは、メモリのサイジングとバックグラウンドジョブが設計の重要な部分として書かれています。運用が消えたわけではありません。100台を超えるインスタンスには監視、バックアップ、フェイルオーバーが要りましたし、記事の最後は、その群れを扱うDevOps担当の募集で終わっています。1,400万という数字はユーザー数で、毎秒のリクエスト数でも書き込み数でもありません。スループットについてはほとんど何も語りませんし、読み書きやレイテンシの条件が違うワークロードにも同じ設計が合うとは証明しません。持ち帰れるのは、選択の順序です。実績のある部品を先に。ワーキングセットはメモリに。遅い仕事はキューに。

![What Powers InstagramのMonitoringとYou?の節。100台以上のインスタンスをMuninでグラフ化し、記事の最後はEC2インスタンスの群れを扱うDevOps担当の募集](https://systemdesignsimple.com/img/posts/how-instagram-scaled-with-three-engineers/instance-herd-job-ad-16x9.webp)

*What Powers InstagramのMonitoringと最後の求人の節。黄色のハイライトは私たちが付けました。2026-11-22にChromeで撮影。出典: Instagram Engineering (web.archive.org)。*

Instagramに関する事実は、Instagram Engineeringの記事「What Powers Instagram」からで、2026-11-22にWayback Machineのコピーで確認しました。2011年のシステムの話です。シャーディング、プーリング、タスクキューの一般的な説明は私たちのものです。
