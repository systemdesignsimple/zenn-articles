---
title: "Azure APIMの秘密情報が漏れた。修正は済んだが、鍵のローテーションが要る"
emoji: "🔑"
type: "tech"
topics: ["azure", "security", "apim", "secret", "cloud"]
published: true
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/azure-apim-classic-secrets-check-and-fix/

MicrosoftはAzure API Management Classicの欠陥を11月19日に塞ぎました。でも、それ以前に盗まれた秘密情報は今も使えます。鍵を盗まれた側が、自分でローテーションするまでです。


## 公式発表
ノルウェーの国家安全保障局、NSMは11月20日に通知を出し、11月23日に更新しました。NSMによれば、正体不明の攻撃者がAzure API Management、APIMのアクセストークンや秘密情報、Named Valuesを狙いました。NSMはすべてのAPIM利用者に、秘密情報とNamed Valuesが漏れたものとして扱い、すべてのトークンと秘密情報をローテーションし、各インスタンスの後ろにどんな情報があるか整理するよう求めています。悪用の範囲はまだはっきりしません。欠陥を最初に見つけたのは、ノルウェーのエネルギー業界でした。

Microsoft自身のアドバイザリは公開されていません。Azure Service Healthのアドバイザリで、追跡IDはMZK9-GH0。影響を受けた顧客に送られ、BleepingComputerとThe Registerが引用しています。Microsoftは11月18日に欠陥を見つけ、翌日に緩和したとしています。アドバイザリによれば、見つける前に、Classicインスタンスに保存された秘密情報へ権限のない者が届く状態でした。Microsoftは11月19日に不正なアクセス経路を閉じ、Microsoftが管理する鍵は必要に応じてローテーションしたと言います。ただ、修正は「修正の配備より前にアクセスされた可能性のある資格情報を自動では無効化しない」とも警告しています。

Microsoftのローテーションガイドは11月21日に公開されました。順番は、発行元で代替を作り、API Managementを更新し、APIをテストしてから、古い秘密情報を失効させることです。API Managementの値を更新しただけでは、発行元にある古い資格情報は失効しません。

## 何が漏れたのか
Azure API Managementは、会社のAPIの前に立つサービスです。鍵やサインイン、トラフィックを扱います。Classicティアのインスタンス、Developer、Basic、Standard、Premiumには、会社の鍵の大部分が入っていることがあります。Microsoftのアドバイザリが挙げる、漏れた可能性のあるものです。Named Valuesの秘密情報、IDプロバイダーとOpenID Connectのクライアントシークレット、サブスクリプションキー、直接の管理APIトークンです。これらの資格情報は、権限しだいでほかのシステムも開けます。1つのインスタンスの漏洩が、多くのシステムの漏洩につながります。

Microsoftによれば、この欠陥は、推奨する設定になっていないClassicインスタンスの特定の管理機能へ権限のない者が届くもので、そこからサービスが保存する秘密情報を読めました。APIM v2ティアは影響を受けないので、漏洩はClassicを使い続けている顧客に限られます。

NSMの通知には、ノルウェーのエネルギー企業2社が名指しされています。Equinorは11月17日に進行中のサイバー攻撃を開示し、11月20日に止まったと発表しました。データの窃取や改ざんの形跡はないとしています。Skagerak Energiは11月18日に攻撃の試みを報告し、影響はありませんでした。問題になるのは11月18日から19日の間です。その前に取られたものは、持ち主がローテーションするまで有効なままです。

## 5分で確認する
まず、インスタンスを探します。AzureポータルかAzure CLIで一覧を出します。対象はClassicティアだけです。Developer、Basic、Standard、Premiumです。V2は対象外です。テストと開発のインスタンスも数えます。忘れられがちなのは、たいていそちらのほうです。

次に、更新が入っているか確認します。NSMの確認方法はこうです。https://your-gateway-hostname/internal-status-0123456789abcdef を開き、RuntimeVersionを読みます。0.52系は31936以上、0.53系は31938以上なら修正済みです。それより低い数字は、まだ脆弱なままです。NSMは、その場合はプロバイダーに直接連絡するよう求めています。

それから、インスタンスが何を持っているか一覧にします。サブスクリプションキー、秘密情報入りのNamed Values、バックエンド資格情報、OAuth 2.0とOpenID Connectのクライアントシークレット、接続文字列、ポリシーに貼り付けた秘密情報です。資格情報1つずつに、どのシステムを開くかを書き添えます。

最後に、それらの資格情報がどこにつながるか追います。Anders Kristiansenが、この件のハンティングクエリを公開しています。AzureActivityでnamedValues/listValue、subscriptions/listSecrets、tenant/listSecrets、identityProviders/listSecretsを探し、ポリシーやNamed Values、IDプロバイダー、ユーザー、ポータル設定への書き込みも見ます。これらのクエリはKristiansenのもので、Microsoftのものではありません。出発点として扱います。見知らぬ呼び出し元や見知らぬアドレスから秘密情報が読まれていたら、取られたものとして扱います。

## 正しい順番でローテーションする
順番を間違えると、自分のAPIを壊しながら、古い秘密情報は生きたまま残ります。まず、発行元で代替の資格情報を作ります。IDシークレットならEntra IDで、バックエンド資格情報ならバックエンドで、サブスクリプションキーなら呼び出し元をまずセカンダリキーに移します。

次に、API Managementを新しい秘密情報で更新し、APIをテストします。Key Vaultに裏付けられたNamed Valuesなら、代替品をKey Vaultに置いて更新します。秘密情報をAPIM内に置くNamed Valuesなら、値を置き換えて、Key Vaultへの移行を検討します。

最後に、古い秘密情報を失効させます。この手順を飛ばす人が多いのですが、ここが一番大事です。APIMの値を更新しただけでは、発行元にある古い資格情報は失効しません。先週コピーされたサブスクリプションキーやクライアントシークレットは、発行元が殺すまで今週も使えます。

ローテーションが済んだら、秘密情報をAPIMから出せるところは出します。鍵の代わりにマネージドIDを、APIM内に置く秘密情報の代わりにKey Vaultに裏付けられたNamed Valuesを使います。

## 私たちの見解
穴は塞がりました。でも、すでにコピーされた鍵には何も変わっていません。盗まれた鍵は、持ち主が殺すまで動き続けます。Microsoftは1日で自分の側を直しましたが、本当の修正は、APIM Classicの持ち主が1つずつ手で回すローテーションです。忘れられたテスト用インスタンスが、今も生きたコピーを持っている可能性が一番高いです。漏れた秘密情報が、穴が塞がったあとも危ない理由は、[AIに偽のパスワードを漏らされたか](https://systemdesignsimple.com/did-the-ai-leak-my-fake-password/)と[パスワードは漏れているか](https://systemdesignsimple.com/is-my-password-leaked-how-the-check-works/)に書きました。

## 正直な評価
実際に悪用された欠陥で、CVEもなく、公開された技術的な詳細もありません。だから普通のパッチより確認が難しいです。Azure API ManagementをClassicティアで使っているなら、秘密情報は漏れたものとして扱い、RuntimeVersionをNSMのしきい値と比べ、Microsoftの順番で全ての資格情報を今日ローテーションしてください。ローテーションで終わりにしないこと。それらの資格情報が開くすべてのシステムのログを調べることが、誰かが使ったかどうかを教えてくれます。

この記事は、2026年11月24日に確認したNSMの通知とMicrosoftのアドバイザリの要約です。Microsoftのアドバイザリ自体は非公開で、BleepingComputerとThe Registerの引用にもとづきます。ハンティングクエリはAnders Kristiansenが公開したもので、Microsoftの指示ではありません。
