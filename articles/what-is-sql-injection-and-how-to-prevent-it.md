---
title: "SQLインジェクションとは何か。防ぐのはバインド変数、PHPのラボで検証"
emoji: "🔒"
type: "tech"
topics: ["security", "sql", "php", "pdo", "owasp"]
published: true
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/what-is-sql-injection-and-how-to-prevent-it/

SQLインジェクションは、アプリがユーザー入力をSQLの文に貼り付けて作る弱点です。データベースは入力の一部を値ではなくSQLとして読みます。直し方は、SQLの型を固定し、値はバインドAPIから渡すことです。

この記事は、自分が持つアプリや管理するアプリを守るためのものです。

この記事はOWASPの推奨をPHPに当てはめたものです。メールとidの値をバインドし、並べ替えの選択肢をアプリのコードで絞り、データベースの権限を絞ります。もとにしたのは[OWASP SQLインジェクション防止チートシート](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)で、MITREはこの弱点を[CWE-89](https://cwe.mitre.org/data/definitions/89.html)として記録しています。


## SQLインジェクションの仕組み
データベースは、SQLの文を解析してクエリの形を決めます。どのテーブルか、どんな条件か、SELECTがいくつか。入力をその文に連結すると、入力も解析に参加します。入力の中の引用符が文字列リテラルを閉じ、そのあとがSQLの演算子や句として読まれます。

プレースホルダーは、パーサーの見え方を変えます。SQLiteでは、準備がSQLの型をバイトコードにコンパイルし、`?`の場所にパラメーターの枠を作ります。バインドはその枠に値を渡します。実行中にSQLiteが文を再コンパイルしても、バインドした文字列は値のままで、SQLの演算子や句にはなりません。バインドは型や範囲については何も言わないので、検証は別にします。

PDOはバインドした値を2つの方法で扱います。ネイティブの準備では、型をデータベースに送り、値はあとから別に送ります。エミュレーションでは、PDOが自分で値を引用符で囲み、クライアント側で最終的なSQL文字列を作ってから送ります。切り替えは[PDO::prepare](https://www.php.net/manual/en/pdo.prepare.php)の`PDO::ATTR_EMULATE_PREPARES`です。PDOはPHPの標準のデータベース層で、MySQLやPostgreSQL、SQLiteなどを1つのAPIで扱います。

## PHPでの直し方
危険な書き方です。リクエストのメールアドレスがSQLの文の一部になります。

```php
// search.php (unsafe)
$email = $_GET['email'];
$rows = $pdo->query("SELECT id, email FROM users WHERE email = '$email'")->fetchAll();
```

直した書き方です。クエリにプレースホルダーを置き、値は`execute`から渡します。

```php
// search.php (fixed)
$pdo = new PDO('mysql:host=localhost;dbname=app;charset=utf8mb4', $user, $pass, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_EMULATE_PREPARES => false,   // native prepares
]);
$stmt = $pdo->prepare('SELECT id, email FROM users WHERE email = ?');
$stmt->execute([$_GET['email']]);
$rows = $stmt->fetchAll();
```

MySQLのドライバーはデフォルトでエミュレーションします。つまりPDOが値を引用符で囲み、クライアント側でSQL文字列を作ります。DSNにcharsetを書くと、その引用符付けが接続と一致します。ドライバーがネイティブの準備に対応しているなら、そちらを使います。上のようにエミュレーションを切ると、型と値は別々に届きます。

同じ型はほかの言語にもあります。node-postgresの`$1`と、Javaの`PreparedStatement`です。詳しくは[Node.jsセキュリティ](https://systemdesignsimple.com/nodejs-security-common-vulnerabilities/)を見てください。Pythonのプレースホルダーはドライバーで違うので、`paramstyle`を確認します([PEP 249](https://peps.python.org/pep-0249/#paramstyle))。

## テーブル名やORDER BYには使えない
使えません。プレースホルダーは値の場所に立ちます。テーブル名や列名、`ASC`のようなキーワードは、値をバインドする前に決める構造です。コードのほかがパラメーターを使っていても、ここだけ文字列で組み立てたSQLが残りがちです。

```php
// unsafe: the sort column comes straight from the request
$sql = "SELECT id, email FROM users ORDER BY " . $_GET['sort'];
```

リクエストを、自分のコードが持つ小さなトークンの集合に写し、それ以外は拒否します。この例では、自分のソースに書いた文字列だけがSQLの文に届きます。

```php
$columns = ['email' => 'email', 'newest' => 'created_at'];
$dirs    = ['asc' => 'ASC', 'desc' => 'DESC'];
$col = $columns[$_GET['sort'] ?? 'email'] ?? null;
$dir = $dirs[$_GET['dir'] ?? 'asc'] ?? null;
if ($col === null || $dir === null) { http_response_code(400); exit; }
$rows = $pdo->query("SELECT id, email FROM users ORDER BY $col $dir")->fetchAll();
```

## エスケープでは防げない
OWASPは、手でエスケープすることを強くすすめていません。エスケープの規則はデータベースとその設定で変わります。チートシートによれば、MySQLの`NO_BACKSLASH_ESCAPES`モードではバックスラッシュのエスケープが切れます。エスケープが効くのは引用符の中だけです。数値のパラメーターには、エスケープする引用符がありません。

```php
// unsafe even with escaping: "1 OR 1=1" contains no quote
$id = addslashes($_GET['id']);
$notes = $pdo->query("SELECT body FROM notes WHERE owner = $id")->fetchAll();
```

```php
// fixed
$stmt = $pdo->prepare('SELECT body FROM notes WHERE owner = ?');
$stmt->execute([$_GET['id']]);
```

idが数字だけか調べるのは、悪いリクエストを早くはねるので役に立ちます。ただ、バインドの上に重ねる2層目として扱います。

## ORMとストアドプロシージャは安全か
Laravelのクエリビルダーは値をバインドします。`whereRaw`はバインドを別に受け取ります([Laravelのrawメソッド](https://laravel.com/docs/12.x/queries#raw-methods))。ストアドプロシージャは別に点検します。呼び出しの引数をバインドし、内部の動的SQLにある値もパラメーター化します。ORMは、メソッドの呼び出しからSQLを書いてくれる仕組みで、LaravelのEloquentがその例です。

```php
// Laravel, unsafe: interpolated raw SQL
User::whereRaw("email = '$email'")->get();

// Laravel, fixed: bindings passed separately
User::whereRaw('email = ?', [$email])->get();
```

## 最小権限のデータベースアカウント
最小権限は、インジェクションの弱点が届く範囲を狭めます。弱点そのものは残ります。実行時のアカウントには、クエリに要る操作とテーブルだけを与えます。上の読み取り専用のメール検索なら、与える権限は1つです。

```sql
-- app-user.sql
GRANT SELECT ON app.users TO 'app'@'localhost';
```

ホストの部分(ここでは`'localhost'`)は、アプリがどこからつなぐかに合わせます。

## 私たちのラボ
[sql-injection-lab.mjs](https://github.com/systemdesignsimple/labs/blob/main/labs/security/sql-injection-lab/sql-injection-lab.mjs)を2026-11-06にこのMacで動かしました。PHP 8.5.2、メモリー内のSQLiteデータベース、使い捨てのユーザー3人とメモ3件です。各入力を、文字列で組み立てたクエリとPDOのプリペアドステートメントに1回ずつ送りました。スクリプトは返った行数を数え、フィールドの値は出しません。

![私たちのsql-injection-labのターミナル出力: node sql-injection-lab.mjs を実行した結果](https://systemdesignsimple.com/img/posts/what-is-sql-injection-and-how-to-prevent-it/lab-run.webp)

*私たちのsql-injection-labの実行結果です。下のテキストは同日のはじめの実行のもので、リポジトリに保存した実行結果(last-run.txt、2026-11-06 10:57 UTC)も同じ行数です。*

```text
# node labs/security/sql-injection-lab/sql-injection-lab.mjs, 2026-11-06 10:13 UTC
sql-injection-lab PHP 8.5.2 · 2026-11-06 · string-built SQL vs PDO prepared statements

test                       input                                                  unsafe   prepared
search by email (rows)     a@example.test                                         1        1
search by email (rows)     x' OR '1'='1                                           3        0
search by email (rows)     x' UNION SELECT 0, role, pw_hash, 0 FROM users --      3        0
notes of user id (rows)    1                                                      1        1
notes of user id (rows)    1 OR 1=1                                               3        0
```

UNIONの入力は、検索が自分のフィールドに用意した枠に、roleとpw_hashの列を入れて3行返しました。数字の場合も、引用符を1つも使わずにメモ3件を返しました。これが、エスケープでは防げない理由です。

プリペアドステートメントの列では、バインドした`1`がユーザー1のメモに一致しました。`owner`はINTEGER affinityなので、SQLiteがテキストの`'1'`を比較の前に数値の1に変えるからです([SQLiteの比較規則](https://www.sqlite.org/datatype3.html#type_conversions_prior_to_comparison))。`1 OR 1=1`はまともな数値ではないのでテキストのままで、整数には一致せず、0行です。

バインドは、ここでの全てのケースを直しました。残る危険は、自分のコードがまだ文字列で組み立てているSQLにあります。点検の時間はそこに使います。このラボはクエリの動きだけを調べ、性能は測っていません。

## 修正チェックリスト
| SQLと入力が出会う場所 | 直し方 |
|---|---|
| WHERE、INSERT、UPDATEの値 | プレースホルダーとバインド変数 |
| MySQLを使うPDO | DSNに`charset`を書く。ネイティブの準備には`ATTR_EMULATE_PREPARES => false` |
| テーブル名、列名、ORDER BY、ASC/DESC | 許可リストの固定トークンに写し、それ以外は拒否する |
| ORMのrawヘルパー | 値をバインドとして渡す |
| ストアドプロシージャ | パラメーター付きの静的なSQLを使うか、動的SQLの内部でも値をバインドする。構造の選択は固定トークンに写す |
| データベースアカウント | アプリのクエリに要る操作とテーブルだけを与える |
| エラー | ログに残す。SQLのエラーをユーザーに見せない |

どこまで守れるかも、はっきりさせます。

| 防御 | 守る範囲 | 残る穴 |
|---|---|---|
| バインド変数 | バインドする全ての値 | 識別子、キーワード、ほかに残る文字列のSQL |
| 許可リストへの写し替え | 並べ替えの列、方向、テーブルの選択 | 値(それはバインドする) |
| 入力の検証 | 形の悪いリクエストを早くはねる | 文字列のSQLに入った、形のよい入力 |
| 最小権限 | 見落とした弱点が届く範囲 | 弱点そのもの |

## 自分のアプリを試す
コードの中で、変数からSQLを作っている場所を探します。次の検索はわかりやすい例を拾います。変数やヘルパー関数で組み立てるクエリは、目で読む必要があります。

```sh
# query strings that interpolate or concatenate variables
grep -rnE "(query|exec|prepare|whereRaw|selectRaw|DB::raw)\(\s*\"[^\"]*\\\$" --include=*.php .
grep -rnE "(SELECT|INSERT|UPDATE|DELETE)[^;]*['\"]\s*\.\s*\\\$" --include=*.php .
grep -rnE "ORDER BY[^;]*\\\$" --include=*.php .
```

引用符と、常に真になる条件を自分のデータ層に送り、余分な行が返らないことを確かめる単体テストを書きます。

```php
// tests/UserSearchTest.php
public function testSearchTreatsInputAsData(): void
{
    $this->assertCount(0, $this->repo->findByEmail("x' OR '1'='1"));
    $this->assertCount(0, $this->repo->notesOf('1 OR 1=1'));
    $this->assertCount(1, $this->repo->findByEmail('a@example.test'));
}
```

CIには静的チェッカーを入れます。[Psalmのセキュリティ解析](https://psalm.dev/docs/security_analysis/)(`vendor/bin/psalm --taint-analysis`)は、リクエストのデータを追ってSQLの呼び出しに入るのを見ます。[BanditのB608](https://bandit.readthedocs.io/en/latest/plugins/b608_hardcoded_sql_expressions.html)は、Pythonの文字列で組み立てたSQLに印を付けます([Pythonセキュリティ](https://systemdesignsimple.com/python-security-common-vulnerabilities/))。自分のリポジトリにかけます。

## 私たちの見解
SQLインジェクションは、古い弱点です。直し方も古くから決まっています。バインド変数を使うこと。それだけです。私たちのラボでは、細工した入力が文字列で組み立てたSQLから3行を引き出し、プリペアドステートメントからは0行でした。数字の入力は引用符なしで3行返しました。エスケープではここは守れません。

残る作業は、コードの中にまだある文字列のSQLを探すことです。ORDER BYやテーブル名は、プレースホルダーでは守れません。許可リストに写すしかありません。値をバインドし、構造は自分のコードが持つトークンに絞り、権限は要るものだけにする。この3つをそろえると、1つの見落としが全体の漏洩にはなりにくくなります。

この記事は、原因と直し方だけを扱います。OWASPのチートシートと、使い捨てのデータで行った自分たちのオフラインのラボにもとづきます。
