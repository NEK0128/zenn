---
title: "テーブルに画像が保存できる時代が来た —— DatabricksのFILE型で写真検索する"
emoji: "🧳"
type: "tech"
topics: ["Databricks", "UnityCatalog", "Genie", "AI", "非構造化データ"]
published: false
publication_name: "ivry"
---

こんにちは、IVRyでデータエンジニアとして働いている松田健司（[@ken_3ba](https://x.com/ken_3ba)）です。趣味はビリヤードで、プロの試合にも出ているぐらい割とガチでやっています。

突然ですが、穴がないビリヤードって知っていますか？

ビリヤードと聞くと、ポケットに球を落とすナインボールを思い浮かべる人が多いはずです。私は普段ポケットの種目をやっていますが、穴のない台を使うスリークッションという競技もあります。

手球を2つの球に当てると1点ですが、2つ目の球に当たるまでに、手球をクッション（台の縁）に3回以上入れる必要があります。言葉にすると簡単そうですが、角度と回転と力加減を合わせないとまず当たらず、激ムズです。

![穴のないスリークッション用の青い台。赤・黄・白の3つの球が置かれている](/images/databricks-file-type-lost-and-found/three-cushion.jpg =400x)
*スリークッションの台。ポケットが無く、球は3つだけ*

今回はDatabricksの新しい列型「FILE型」を試してみました。

Databricksのリリースノートを読んでいたら、テーブルの列に画像を格納できるという記事を見つけました。
これまでテーブルで扱えるのは数値や文字列といった構造化データだけでしたが、画像も直接扱えるようになるみたいで衝撃を受けました。
SQLで画像を絞り込んだり、AIにそのまま渡したりでき、かなり夢が広がるアップデートなので、実際に手を動かして調べてみました。

# TL;DR

- FILE型は、画像・PDF・音声などの非構造化ファイルを「ガバナンス付きの参照」としてテーブルの列に持てる新しい型（2026年12月時点でBeta）。
- 忘れ物の写真をFILE型でテーブルに登録し、`ai_query`の`files =>`引数で写真を渡して説明文と検索タグを生成した。生成した内容はすべて正しかった。
- Genieに自然言語で「うちわ」「会社のノベルティっぽいもの」と聞くと、該当する忘れ物が返ってきた。回答には写真を開くリンクも付けた。

# FILE型とは

FILE型は、2026年8月にBetaとして発表された新しい列型です。公式ドキュメントでは次のように説明されています。

> The `FILE` type stores a governed reference to an unstructured file, with metadata such as path and size.

https://docs.databricks.com/aws/en/unstructured/file

ポイントは、ファイル本体をテーブルに埋め込むのではなく、**参照とメタデータ**を持つことです。
ファイルの実体はUnity Catalogボリュームに置かれ、テーブルにはその参照とメタデータだけが入ります。

ボリュームはテーブルと同じくカタログとスキーマの下に作れる、ファイル置き場です。ボリュームにファイルを置くだけで、`list_files`でそのままFILE型の値として読めます。テーブルと同じスキーマにファイルを並べて置けるので使いやすいです。

## FILE型が持つメタデータ

FILE型の値は、次のフィールドを持つ構造体です。

| フィールド | 中身 | 例 |
| -- | -- | -- |
| `uri` | ファイルの場所 | `/Volumes/main/lost_and_found/filespace/<UUID>` |
| `size` | ファイルサイズ（バイト） | `1874264`（約1.8MB） |
| `content_type` | ファイルの種類（MIMEタイプ） | `image/jpeg` |
| `checksum` | ファイルが同じものかを確かめる値。`<種類>:<値>`の形式で、種類はETAG・MD5・SHA-256など | `ETAG:"…"` |

メタデータは`photo.size`のようにSQLで取り出せます。ファイル本体を読まずに、サイズや種類で絞り込めるのが利点です。

## これまでの持ち方との違い

これまで非構造化データをテーブルで扱う方法は、大きく2つありました。

- BINARY型: ファイルのバイト列をそのまま格納する
- STRING型: ファイルのパスを文字列で持つ

BINARY型は、ファイルの中身をそのままテーブルのデータファイルに入れます。サイズやパスだけ見たいときでも読むたびにファイル全体が読み出されます。デフォルトで64KBまでの小さいファイル向けになります。

STRING型は、ファイルのパスを文字列で持つだけです。サイズなどのメタデータは無く、テーブルから見るとパスはただの文字です。

## STRING型とFILE型の違い

違いがいちばん出るのは、権限のところになります。

- **STRING型**: テーブルから取り出したパスを使って、ボリュームのファイルを直接開く。チェックされるのはボリュームの権限だけで、テーブルの権限はまったく関係しない
- **FILE型**: テーブルの列の値を通してファイルを開く。ボリュームの権限に加えて、テーブル側の権限や行フィルタ・列マスクでも制御できる

STRING型だと、行フィルタはパスの文字列を隠しているだけです。ファイルそのものは守っていないので、結局ボリュームの権限もフォルダを分けるなどして、テーブルと同じ粒度でそろえ続ける必要があります。

## FILE MANAGEDとFILE EXTERNAL

FILE型には2つのモードがあります。

- **FILE MANAGED**: INSERTしたファイルを、テーブル用に宣言した管理ストレージ（FileSpaceと呼ばれるUnity Catalogのボリューム）にコピーする。ML学習やRAGなど、テーブル経由でファイルを扱う用途に推奨されている
- **FILE EXTERNAL**: 既存のボリューム上のファイルを参照するだけ。コピーはされず、行を消してもファイルは残る

FILE型でも、ファイルの中身を読むにはボリューム側の権限が要り、この点はSTRING型と同じです。必要な権限はモードによって次のように変わります。

| 操作 | 必要な権限 |
| -- | -- |
| メタデータ（パスやサイズ）を見る | テーブルの`SELECT`だけ |
| FILE EXTERNALの中身を読む | ボリュームの`READ VOLUME` |
| FILE MANAGEDの中身を読む | テーブルとFileSpaceのボリュームの両方 |

また、公式ブログによるとFILE型の列には行フィルタ・列マスクやABAC（属性ベースのアクセス制御）が効きます。つまり「誰がどの行のファイルを見られるか」をテーブル側で決められるのがFILE型の利点です。メタデータは全員に見せて、中身はボリューム権限を持つ人だけ、という分け方もできます。

# FILE型を実際に試してみる

ここからは、実際にFILE型を検証します。

私は失くし物や忘れ物をよくする人間です。今年だけでもAirPodsを3回紛失しました。財布も無事に見つかってはいるものの、人生で二桁ぐらいは失くしている落とし物体質です。

そして社内でも落とし物はけっこう多いです。そこで、同じように困っている人を救えたらと思い、**写真から落とし物を検索できる仕組み**をDatabricksだけで作れるか検証しました。

やりたいことは次の流れです。

1. 写真をFILE型でテーブルに登録する
2. AIで写真に説明を付ける
3. SQLとGenieで検索する

GenieはDatabricksの機能で、自然言語でデータに質問できます。最終的には「うちわある？」と聞いたら、写真を開けるリンク付きで返ってくるところを目指します。

```mermaid
flowchart LR
    A[落とし物の写真] -->|list_files + INSERT| B[台帳テーブル<br/>photo FILE MANAGED]
    B -->|ai_query| C[説明テーブル<br/>品目・色・検索タグ]
    B --> D[ビュー]
    C --> D
    D --> E[SQLで検索]
    D --> F[Genieで自然言語検索]
```
*写真の登録からGenieでの検索までの流れ*

FILE型はBetaのため、ワークスペース管理者がPreviewsページで「File type」を有効にすると使えます。写真は忘れ物に見立てていくつか用意しました。

![IVRyのロゴと「Work is FAN!」の文字が入ったカラフルなうちわ](/images/databricks-file-type-lost-and-found/uchiwa.jpg =400x)
*検証に使った写真の1枚。社内イベントのうちわ*

# 1. 写真をFILE型でテーブルに登録する

## ボリュームのファイルを一覧する

まず写真をUnity Catalogのボリュームに置き、`list_files`で一覧します。

```sql
create volume if not exists main.lost_and_found.photos;
create volume if not exists main.lost_and_found.filespace;

select path, size, modification_time, file
from list_files('/Volumes/main/lost_and_found/photos/');
```

`list_files`が返す`file`列は、すでにFILE EXTERNAL型の値になっています。この時点では`file.size`と`file.checksum`はNULLで、サイズは別の`size`列に入っていました。

## FILE MANAGEDの台帳テーブルを作る

次に、写真をFILE MANAGEDの列で持つ台帳テーブルを作ります。FILE MANAGEDの列を使うときは、ファイルのコピー先になるボリュームをテーブルプロパティ`databricks.filespace-preview`で指定する必要があります。

```sql
create or replace table main.lost_and_found.lost_items (
    item_id bigint not null comment '忘れ物の連番',
    source_file_name string comment 'アップロード時の元ファイル名',
    found_at timestamp comment '登録日時',
    photo file managed comment '忘れ物の写真（FILE 型）'
)
tblproperties (
    'databricks.filespace-preview' = '/Volumes/main/lost_and_found/filespace/'
);

insert into main.lost_and_found.lost_items
select
    row_number() over (order by path),
    regexp_extract(path, '([^/]+)$', 1),
    modification_time,
    file
from list_files('/Volumes/main/lost_and_found/photos/');
```

これだけで、写真が手軽にテーブルに入りました。

INSERTすると、写真はFileSpaceにコピーされます。コピー後のファイル名はUUIDになり、拡張子も付きません。このとき`size`と`checksum`（ETAG）にも値が入ります。

そのため、FILE型の値からは元のファイル名（`uchiwa.jpg`など）が分からなくなります。あとで元の写真をたどれるように、元のファイル名を`source_file_name`列に別に持たせました。

```sql
select item_id, source_file_name, photo.uri, photo.size, photo.content_type, photo.checksum
from main.lost_and_found.lost_items
order by item_id;
```

INSERT後に見ると、`size`と`checksum`が埋まっていることを確認できます。

# 2. AIで写真に説明を付ける

## files引数で写真を渡す

写真が入ったので、AIに説明を付けてもらいます。`ai_query`の`files =>`引数にFILE列を渡し、`responseFormat`でJSON schemaを指定して構造化出力にしました。モデルはDatabricksのFoundation Model APIで提供されている`databricks-claude-sonnet-4-6`を使っています。

```sql
create or replace table main.lost_and_found.lost_item_descriptions as
with described as (
    select
        item_id,
        ai_query(
            'databricks-claude-sonnet-4-6',
            '忘れ物センターの台帳に登録するため、写真に写っている忘れ物を日本語で記述してください。机や床など背景は無視し、中心にある忘れ物だけを対象にしてください。',
            files => photo,
            responseFormat => '{"type":"json_schema","json_schema":{"name":"lost_item","schema":{"type":"object","properties":{"category":{"type":"string","description":"品目（財布、キーケース、本、傘など）"},"color":{"type":"string","description":"主な色"},"brand":{"type":"string","description":"読み取れるブランド名。不明なら空文字"},"features":{"type":"string","description":"持ち主確認に使える特徴（付属物、文字、傷など）"},"description":{"type":"string","description":"一文の説明"},"search_tags":{"type":"string","description":"問い合わせ者が使いそうな検索語をカンマ区切りで10〜20個。品目の言い換え、英語・カタカナ表記、上位分類（貴重品, ガジェット, 企業ノベルティ など）、用途を含める"}},"required":["category","color","brand","features","description","search_tags"]},"strict":true}}'
        ) as raw_json
    from main.lost_and_found.lost_items
)
select
    item_id,
    raw_json:category::string as category,
    raw_json:color::string as color,
    nullif(raw_json:brand::string, '') as brand,
    raw_json:features::string as features,
    raw_json:description::string as description,
    raw_json:search_tags::string as search_tags
from described;
```

8枚の処理は約15秒で終わりました。生成された内容を写真と目視で照合したところ、8件とも正しかったです。

| 写真 | AIの判定 |
| -- | -- |
| 1 | コインケース（鍵2本付き） |
| 2 | Apple AirPods Proの充電ケース |
| 3 | IVRyのロゴ入りうちわ |
| 4 | Databricksロゴのステンレスタンブラー |
| 5 | Logicoolのトラックボールマウス |
| 6 | 三つ折り財布 |
| 7 | ダークブラウンの革の二つ折り財布 |
| 8 | 本 |

先ほどのうちわは、次のように記述されました。扇面の文字までしっかり読み取っています。

| 列 | 値 |
| -- | -- |
| category | うちわ |
| color | 黒（柄・骨）／マルチカラー（扇面） |
| brand | IVRY（アイブリー） |
| description | 「IVRY（アイブリー）」のロゴと「Work is FAN!」のキャッチコピーが印刷されたカラフルな企業ノベルティうちわ（黒プラスチック製骨・柄）。 |
| search_tags | うちわ, 団扇, ファン, 扇子, IVRY, アイブリー, ノベルティ, 企業グッズ, 販促品, イベントグッズ, 夏グッズ … |

`search_tags`は、あとでGenieの検索を補うために追加した列です。

## prompt側に渡したときの失敗

ここで1つハマりました。FILE列を`files =>`ではなく、promptの位置に渡すと画像を見てくれません。

| 書き方 | 結果 |
| -- | -- |
| `ai_query(model, '指示', files => photo)` | ○ 画像を見て回答する |
| `ai_query(model, photo)` | × メタデータのJSONが文字列として渡るだけ |

promptに渡した場合、モデルには`uri`や`size`が入ったJSONの文字列が届くだけです。モデルからは「ファイル参照オブジェクトです」という回答が返ってきました。FILE列を画像としてAIに見せたいときは`files =>`を使います。

ちなみに`ai_parse_document`にもFILE列をそのまま渡せます。本の表紙を読ませたところ、日本語のタイトルも出版社のロゴも正しくOCRできました。

# 3. SQLとGenieで検索する

## 検索用のビューを作る

台帳と説明を結合したビューを作ります。ここで`photo`列をFILE型にCASTし直しているのは、SQLエディタで画像をプレビューするためです。

```sql
create or replace view main.lost_and_found.lost_item_catalog as
select
    items.item_id,
    items.found_at,
    descriptions.category,
    descriptions.color,
    descriptions.brand,
    descriptions.features,
    descriptions.description,
    descriptions.search_tags,
    cast(
        named_struct(
            'uri', items.photo.uri,
            'offset', items.photo.offset,
            'size', items.photo.size,
            'content_type', items.photo.content_type,
            'checksum', items.photo.checksum
        ) as file
    ) as photo
from main.lost_and_found.lost_items as items
left outer join main.lost_and_found.lost_item_descriptions as descriptions
    using (item_id);
```

## SQLで検索する

まずは素直にSQLで検索します。

```sql
select item_id, category, color, brand, photo
from main.lost_and_found.lost_item_catalog
where category like '%うちわ%';
```

うちわの行が返ってきます。結果の`photo`列はリンクになっていて、クリックするとSQLエディタのプレビューペインに写真が表示されます。

![SQLエディタの結果で、photo列がFileSpaceのパスへのリンクとして表示されている](/images/databricks-file-type-lost-and-found/sql-result.png)
*`photo`列はリンクとして表示される*

![リンクをクリックすると、SQLエディタのプレビューペインにうちわの写真が表示される](/images/databricks-file-type-lost-and-found/sql-preview.png)
*リンクをクリックすると、プレビューペインに写真が表示される*

## FILE MANAGEDのプレビュー問題

ただ、最初からプレビューできたわけではありません。FILE MANAGEDのテーブルをそのままSELECTすると、`photo`列はJSONの文字列として表示され、リンクになりませんでした。

型を調べると、FILE MANAGEDの列は型名が`blob`になっていました（`SHOW CREATE TABLE`でも`photo BLOB`）。SQLエディタは`blob`をFILE型だと判断できず、中身をJSONの文字列のまま表示します。FILE EXTERNALの列は型名が`file external`なので、問題なくリンクになります。

そこで、先ほどのビューでは`named_struct`でメタデータを詰め直し、`as file`でFILE型にCASTしています。作り直しているのは参照だけで、ファイル自体はFileSpaceに置いたままです。

`to_file(photo.uri)`でもFILE型にはなりますが、`content_type`はパスの拡張子から推測されます。FileSpaceのファイルには拡張子が無いので、`application/octet-stream`になってしまいます。CASTなら元の`image/jpeg`が残ります。

## Genieで自然言語検索する

次に、このビューだけを参照するGenieスペースを作り、自然言語で聞いてみました。

| 質問 | 結果 |
| -- | -- |
| うちわの写真があるか見て | ○ うちわを返した |
| AirPodsをなくした | ○ 1件返した |
| 鍵がついたままの小物入れ | ○ コインケースを返した |
| 青い傘 | ○ 0件（実際に無いので正しい） |
| 会社のノベルティっぽいもの | × 0件（うちわがあるのに取りこぼした） |

Genieは質問を、説明文に対する部分一致（`like '%...%'`）のSQLに変換していました。そのため、説明文に「ノベルティ」という語が無いと見つかりません。

そこで、AIに言い換えや上位分類を`search_tags`として生成させ、Genieの指示に「search_tagsも検索対象にする」と書き足しました。これで「会社のノベルティっぽいもの」に対し、うちわが返るようになりました。

副作用もあります。「パソコン周り」と聞くと、マウスに加えて本も返ってきました。本のタグに「コンピュータ」が含まれていたためです。タグを増やすほど拾える範囲は広がりますが、関係ないものも混ざります。今回の件数ならまあ許せる範囲ですが、件数が増えたらタグの付け方は見直しが必要そうです。

## Genieの回答から写真を開く

検索はできましたが、落とし物探しなら一緒に写真も見たいところです。ところが、FILE列（`photo`）を結果に含めると、クエリ自体は成功するもののGenieが結果を扱えず、`photo`を外して再実行してしまいました。

そこで、ビューにCatalog Explorerで写真をプレビューするURLの列を追加しました。Catalog Explorerのボリューム画面で写真をクリックすると、URLに`filePreviewPath`が付きます。このURLを開けば、写真1枚のプレビューが表示されます。

```sql
-- lost_item_catalog に追加した列
concat(
    'https://<workspace-host>/explore/data/volumes/main/lost_and_found/photos?o=<workspace-id>&filePreviewPath=',
    url_encode(items.source_file_name)
) as photo_url
```

Genieの指示には、`photo`列は使わず、`photo_url`を「写真を開く」というリンクにして回答に含めるよう書きました。これで「うちわの写真があるか見て」と聞くと、回答のリンクから別タブでうちわの写真を確認できるようになりました。

![Genieが「うちわの忘れ物：1件ヒット」と回答し、品目・色・ブランド・説明の下に「写真を開く」リンクを表示している](/images/databricks-file-type-lost-and-found/genie-photo-link.png)
*Genieの回答。末尾の「写真を開く」から写真を確認できる*

:::message alert
`filePreviewPath`は公式ドキュメントに記載のないUIのURL形式です。仕様変更で動かなくなる可能性があります。また、リンク先はFILE MANAGEDのコピーではなく原本のボリュームなので、開けるかどうかはボリュームの権限だけで決まります。テーブル側の行フィルタは効かない点に注意してください。
:::

# まとめと今後

FILE型を使うと、写真の登録・`ai_query`での説明付け・Genieでの自然言語検索と写真の確認までが、ほぼSQLだけで作れました。

今回は検索のために、`ai_query`で説明文と検索タグを生成してから部分一致で探しました。ただ、公式ブログのロードマップには、テーブル自体にベクトル・全文検索・ポイントルックアップのインデックスを持たせて検索する機能が今後追加予定と書かれています。

> Search and retrieve directly from the table, with vector, full-text, and point-lookup indexes on the table itself

https://www.databricks.com/blog/introducing-file-type-native-column-type-multimodal-data

これが入れば、説明文やタグを自前で作る手間すら要らなくなりそうで、とても待ち遠しいです。

また、IVRyは電話の音声データを扱っている会社です。FILE型は画像だけでなく音声も対象なので、通話の録音をFILE型で持ってAI関数にかければ、文字起こしや要約、検索まで同じテーブルの上で完結できるはずです。こちらも夢が広がります。

さらに、ここまでできればDatabricks Appsで画面を付けるだけで、落とし物検索サービスが本当に簡単に作れそうです。少し前までは、画像を扱う検索サービスを作るとなるとストレージ・DB・検索エンジン・画像認識を別々に用意する必要がありました。それがDatabricks一本でできるのだから、本当に便利ですね。

以上、FILE型を利用した忘れ物検索システムのプロトタイプでした！
最後までブログを見てくださりありがとうございます！

# 参考リンク

- [Introducing FILE type（Databricks公式ブログ）](https://www.databricks.com/blog/introducing-file-type-native-column-type-multimodal-data)
- [FILE type and unstructured data（Databricks公式ドキュメント）](https://docs.databricks.com/aws/en/unstructured/file)
- [FILE functions quickstart（Databricks公式ドキュメント）](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-file-functions-quickstart)

---

IVRyではキャリア登録やカジュアル面談の機会をご用意しています。ご興味のある方はぜひ以下よりお申し込みください。

https://herp.careers/v1/ivry/wmZiOSAmZ4SQ
