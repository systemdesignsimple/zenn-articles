---
title: "AGIはいつ来るのか: 予測がみんな違う理由"
emoji: "🤖"
type: "tech"
topics: ["agi", "ai-forecasts", "metr", "metaculus", "ai-evaluation"]
published: true
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/when-will-agi-happen/

AGIがいつ来るのか、誰にも分かりません。公開されている予測は、それぞれ違う定義を使っています。2026年11月5日に読んだところ、Metaculusの一般AIの問いは中央値が2030年9月15日でした。2024年12月の研究者調査の集計では、人の助けなしにすべての仕事を人より上手に安くこなす機械が50%になるのは2042年です。「AGIはいつ来るのか」という答えを比べるときは、1つひとつについて4つ書き出してください。目指す能力、日付、付いている確率、どうやって確かめるかです。


## AGIとは何か
AGIは汎用人工知能のことで、幅広い思考の仕事を少なくとも人と同じくらい上手にこなすAIシステムです。各グループがそれぞれ自分の合格テストを書いていて、そのテストはかなり違います。

| 誰が | 用語 | 平易な言葉での到達点 |
|---|---|---|
| Dario Amodei、Anthropic | Powerful AI | ほとんどの分野でノーベル賞受賞者より賢く、数時間から数週間ひとりで働く |
| Sam Altman、OpenAI | Superintelligence | 人の能力をはるかに超える。正式な定義はなし |
| AI Impacts調査 | HLMI | 人の助けなしに、すべての仕事を人より上手に安くこなす機械 |
| AI Impacts調査 | FAOL | すべての職業が完全に自動化できる |
| DeepMind、Levels of AGI | 段階 | Emerging(未熟練の人くらい)からSuperhumanまで([arXiv 2311.02462](https://arxiv.org/abs/2311.02462)) |

## 予測は何と言っているか
Metaculusは、人が日付に確率分布を付けて答え、サイトがそれをまとめる予測サイトです。2026年11月5日に読んだところ、初めて公開される一般AIシステムについての問いは、コミュニティの中央値が2030年9月15日でした([Metaculus Q5121](https://www.metaculus.com/questions/5121/date-of-artificial-general-intelligence/))。中央値とは、予測の確率の半分がその日付より後にあるという意味です。

![初めての一般AIシステムについてのMetaculusのライブ予測、中央値は2030年9月15日、2026年11月5日に読んだ](https://systemdesignsimple.com/img/posts/when-will-agi-happen/metaculus-agi-forecast.webp)

Metaculusのライブ予測、2026年11月5日に読んだもの。出典は[Metaculusの問い5121](https://www.metaculus.com/questions/5121/date-of-artificial-general-intelligence/)。

| 出典、いつ言ったか | 目標 | 予測 |
|---|---|---|
| Amodei、2024年10月([エッセイ](https://www.darioamodei.com/essay/machines-of-loving-grace)) | Powerful AI | 早ければ2026年、ずっと長くかかる可能性も |
| Anthropic、2025年3月([声明](https://www.anthropic.com/news/anthropic-s-recommendations-ostp-u-s-ai-action-plan)) | Powerful AI | 2026年後半か2027年初め |
| Altman、2024年9月([エッセイ](https://ia.samaltman.com/)) | Superintelligence | 数千日以内の可能性 |
| Bengio、2023年6月([FAQ](https://yoshuabengio.org/2023/06/24/faq-on-catastrophic-ai-risks/)) | 超人的知能 | 5年から20年、95%区間 |
| Sutskever、2025年11月([ポッドキャスト](https://www.dwarkesh.com/p/ilya-sutskever-2)) | 人間のような学習、そのあと超人的に | 5年から20年 |
| Metaculus Q5121、2026年11月5日に読んだ | 一般AI、厳しい条件 | 中央値は2030年9月15日 |
| AI Impacts調査、2024年12月 | HLMI | 50%が2042年 |
| AI Impacts調査、2024年12月 | FAOL | 50%が2098年 |

調査はトップのAI学会の著者に聞き、1,580件の回答を得ました。付録Eによれば、HLMIは有効な当てはめが985件、FAOLは456件です([ESPAI 2024](https://aiimpacts.org/wp-content/uploads/2026/09/ESPAI2024.pdf))。「平均の集計」は、回答者ひとりひとりの3つの確率と年のペアに曲線を当てはめ、その曲線を平均し、平均が50%を横切る場所を読みます。回を重ねるごとにHLMIの日付は、2061年(2016年)から2059年(2022年)、2047年(2023年)、2042年(2024年)へと動いてきました。HLMIとFAOLは、すべての仕事とすべての職業というほぼ同じ到達点を指すのに、50%の日付は56年も離れています。2つの問いは、違う回答者に違う言い回しと順番で出され、なぜ差が出たのかは著者にもまだ分からないと書かれています。

## 測れるもの: METRのタイムホライズン
予測は判断です。METRのタイムホライズンは、狭い範囲の仕事についての測定です。AIエージェントが50%の成功率で終える、自己完結したソフトウェアタスクの長さを、人の専門家の分数で表したものです。2025年3月の論文では、2019年以降、約7か月で倍になっていました([arXiv 2503.14499](https://arxiv.org/abs/2503.14499))。2026年1月のTime Horizon 1.1では、タスクが170件から228件に増え、2023年以降のデータで倍加時間は約131日、2024年以降では約89日と当てはめられ、Claude Opus 4.5は約320分、信頼区間は170分から729分と出ています([METR Time Horizon 1.1](https://metr.org/blog/2026-01-29-time-horizon-1-1/))。

![時間とともに50%の成功率でこなせるAIエージェントのタスクの長さを示すMETRのグラフの一部](https://systemdesignsimple.com/img/posts/when-will-agi-happen/metr-time-horizons.webp)

出典: METR、[time horizonsダッシュボード](https://metr.org/time-horizons/)より。

各タスクには、人の時間を測った基準があります。エージェントは、新しい環境のスナップショットからタスクを数回走らせ、モデルを呼び、ツールを使い、結果を足していくハーネスの中で動きます。コンテキストはステップごとに増えます。なぜなら、[エージェントは呼び出すたびに履歴を送り直す](https://systemdesignsimple.com/why-an-ai-agent-re-sends-its-history/)からです。採点者が各実行を合格か不合格かで判定し、すべての実行にタスクの長さに対するロジスティック曲線を当てはめます。

繰り返しの試行はタスクの難しさを共有するので、誤差の幅は、タスクをその実行ごとまとめて取り直す必要があります。12タスク×8回の実行を96回の独立した試行として扱うと、区間は証拠が示すよりずっと狭く見えてしまいます。

## 数字が教えてくれないこと
METRは、16時間を超える見積もりはそのタスク集では信頼できないこと、タスクは主に自己完結したソフトウェア、機械学習、セキュリティの仕事であること、結果はAIがすべての仕事を自動化できるという意味ではないことを警告しています([time horizons](https://metr.org/time-horizons/))。METRはタスク集を改訂し、2026年3月には測定の間違いも直しているので、1つのモデルでもバージョンによって数字が違うことがあります。調査の回答率は約10%で、2024年12月の収集です。2025年と2026年のモデルのほとんどが出る前です。DeepMindのLevels of AGIの論文は、2023年のチャットボットの一部をEmerging AGIに置きましたが、これは例示の、おおよその評価で、2026年のシステムについては何も言っていません。どの数字も、バージョンと収集した日付と定義を一緒に持ち歩いてください。

## 私たちの見解
計画を立てるときは、測った能力のほうが、どんなAGIの日付よりも役に立ちます。METRの条件のもとでは、エージェントは専門家が数時間かかる自己完結したソフトウェアタスクを、半分くらいの確率で終え、その傾向は上がり続けています。AIには範囲のはっきりしたタスクと明確なチェックを与え、出力にはレビューアを付け、長く残る知識はツールが読めるファイルやドキュメントに置いてください。モデルが固定なら、修正はコンテキストの中にしか生きません。だからこそ、[長い会話はあなたの名前を忘れる](https://systemdesignsimple.com/my-chat-forgot-my-name/)し、アプリは事実をモデルの外に置いて[100ページから必要な1行を取り出す](https://systemdesignsimple.com/how-ai-finds-one-line-in-100-pages/)のです。

Anthropicの、強力なAIが2026年後半から2027年初めに来るという予測は、これから数か月で確かめられる初めての研究機関の予測です。AGIの主張を読むときは、テストが何か、誰が走らせたか、どんなデータでやったかを見てください。

## さらに読む
- [Metaculusの問い5121](https://www.metaculus.com/questions/5121/date-of-artificial-general-intelligence/): ライブの予測と、決着の条件の全文。
- [ESPAI 2024](https://aiimpacts.org/wp-content/uploads/2026/09/ESPAI2024.pdf): 調査の方法、HLMIとFAOLの言い回し、回答数、著者の限界。
- [METR Time Horizon 1.1](https://metr.org/blog/2026-01-29-time-horizon-1-1/): ホライズンの測り方、期間ごとの倍加の当てはめ、誤差の幅。
- [Machines of Loving Grace](https://www.darioamodei.com/essay/machines-of-loving-grace): Amodeiの強力なAIの定義、2024年10月。

ここにある予測は、元の日付とともに示した予測であって、達成した能力の主張ではありません。私たちは、各人と各社の見方を、その人の公開された文章や録音から説明し、どの会社の非公開のシステムについても主張しません。数字は2026年11月5日に読みました。
