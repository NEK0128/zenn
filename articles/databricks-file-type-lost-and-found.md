---
title: "テーブルに画像が保存できる時代が来た —— DatabricksのFILE型で写真検索する"
emoji: "🧳"
type: "tech"
topics: ["Databricks", "UnityCatalog", "Genie", "AI", "非構造化データ"]
published: false
publication_name: "ivry"
---

こんにちは、IVRyでデータエンジニアとして働いている松田健司（[@ken_3ba](https://x.com/ken_3ba)）です。趣味はビリヤードで、プロの試合にも出ているぐらい割とガチでやっています。

<ここにいつものビリヤードの話を入れる>

今回はDatabricksの新しい列型「FILE型」を試してみました。

Databricksのリリースノートを読んでいたら、テーブルの列に画像を格納できるという記事を見つけました。
これまでテーブルで扱えるのは数値や文字列といった構造化データだけでしたが、画像も直接扱えるようになるみたいで衝撃を受けました。
SQLで画像を絞り込んだり、AIにそのまま渡したりでき、かなり夢が広がるアップデートなので、実際に手を動かして調べてみました。

# TL;DR

- FILE型は、画像・PDF・音声などの非構造化ファイルを「ガバナンス付きの参照」としてテーブルの列に持てる新しい型（2026年12月時点でBeta）。
- 忘れ物の写真をFILE型でテーブルに登録し、`ai_query`の`files =>`引数で写真を渡して説明文と検索タグを生成した。生成した内容はすべて正しかった。
- Genieに自然言語で「うちわ」「会社のノベルティっぽいもの」と聞くと、該当する忘れ物を返し、回答の中に写真まで表示できた。ただし表示には非公式の経路を使っており、ハマりどころもいくつかあった。

# FILE型とは

FILE型は、2026年8月にBetaとして発表された新しい列型です。公式ドキュメントでは次のように説明されています。

> The `FILE` type stores a governed reference to an unstructured file, with metadata such as path and size.

https://docs.databricks.com/aws/en/unstructured/file

ポイントは、ファイル本体をテーブルに埋め込むのではなく、**参照とメタデータ**を持つことです。
ファイルの実体はS3などのクラウドストレージ上のUnity Catalogボリュームに置かれ、テーブルにはその参照とメタデータだけが入ります。

ボリュームはテーブルと同じくカタログとスキーマの下に作れる、ファイル置き場です。ボリュームにファイルを置くだけで、`list_files`でそのままFILE型の値として読めます。テーブルと同じスキーマにファイルを並べて置けるので使いやすいです。

## FILE型が持つメタデータ

FILE型の値は、次のフィールドを持つ構造体です。サンプル用の項目ではなく、どのFILE型の値にも付いています。例として、うちわの写真をFILE MANAGEDの列にINSERTしたあとの値を載せます。

| フィールド | 中身 | 例 |
| -- | -- | -- |
| `uri` | ファイルの場所 | `/Volumes/main/lost_and_found/filespace/<UUID>` |
| `size` | ファイルサイズ（バイト） | `1874264`（約1.8MB） |
| `content_type` | ファイルの種類（MIMEタイプ） | `image/jpeg` |
| `checksum` | ファイルが同じものかを確かめる値。`<種類>:<値>`の形式で、種類はETAG・MD5・SHA-256など | `ETAG:"…"` |

ドキュメントに載っているのはこの4つです。

実際の値には、ドキュメントに載っていない`offset`と`inline`というフィールドもありました。`inline`は、今回見た値ではすべてNULLでした。名前からすると、`offset`はファイル内の読み始め位置、`inline`は小さなファイルの中身を直接持つための欄のように見えます。ただ、どちらもドキュメントに説明がないので推測です。

メタデータは`photo.size`のようにSQLで取り出せます。ファイル本体を読まずに、サイズや種類で絞り込めるのが利点です。今回の検証でも、メタデータは次の場面で効いてきました。

- `content_type`: SQLエディタで画像としてプレビューされるかどうかを決めていた（後述）
- `size`と`checksum`: FILE MANAGEDの列にINSERTしたときに自動で埋まった。`list_files`で読んだ直後はNULLだった

## これまでの持ち方との違い

これまで非構造化データをテーブルで扱う方法は、大きく2つありました。

| 持ち方 | 中身 |
| -- | -- |
| BINARY | ファイルのバイト列をそのまま格納する |
| STRING | ファイルのパスを文字列で持つ |

### BINARYで持つ場合

BINARYは、ファイルの中身をそのままテーブルに入れます。そのため、サイズやパスだけ見たいときでも毎回ファイル全体を読むことになります。大きなファイルを入れると、処理が遅くなりメモリも圧迫します。ドキュメントでも、デフォルトで64KBまでの小さいファイル向けとされています。

### STRINGでパスを持つ場合

STRINGは、ファイルのパスを文字列で持つだけです。サイズなどのメタデータは無く、テーブルとファイルは文字列でゆるくつながっているにすぎません。

困るのは権限です。テーブルの権限はUnity Catalogで、パスの先にあるファイルの権限はストレージ側のフォルダ単位で、別々に管理されます。

たとえば、社員の顔写真のパスを持つテーブルに行フィルタをかけ、「自分の写真の行だけ見える」ようにしたとします。テーブルの行は絞れても、ファイル自体はフォルダ単位の権限で守られているだけです。そのフォルダを読める人なら、他の人の写真もパスを指定すれば開けてしまいます。逆に、テーブルは見えるのにフォルダの権限が無くて写真を開けない、ということも起きます。結局、テーブルとストレージの2か所の権限を手作業でそろえ続けることになります。

## FILE型で権限管理がどう変わるか

FILE型でも、ファイルの中身を読むにはボリューム側の権限が必要です。ここだけ見るとSTRINGと変わらないように見えます。違いは、テーブルの権限がファイルへのアクセスの判定に入ることです。ドキュメントには次のように書かれています。

| 操作 | 必要な権限 |
| -- | -- |
| メタデータを見る | テーブルの`SELECT`だけ |
| FILE EXTERNALの中身を読む | ボリュームの`READ VOLUME` |
| FILE MANAGEDの中身を読む | テーブルとFileSpaceのボリュームの両方 |

STRINGのパスは、テーブルから見るとただの文字列です。テーブルの権限はファイルの読み取りに一切関係しません。

FILE型では、ファイルはテーブルの列の値としてUnity Catalogに管理されます。公式ブログによると、FILE列にも行フィルタ・列マスクやABAC（属性ベースのアクセス制御）が効くそうです。さきほどの顔写真の例なら、テーブルの行フィルタで見えない行のファイルは、テーブル経由では読めないことになります。FILE MANAGEDの中身を読むにはテーブルとボリュームの両方の権限が要るので、テーブル側の制御がファイルの読み取りにも効きます。ただし、FileSpaceのボリュームを直接読める人がテーブルを通さずにファイルを開けるかは確認できていません。ボリュームの権限は必要な人に絞っておくのが無難です。

もう1つの違いは、メタデータと中身で権限を分けられることです。「どんなファイルがあるかは全員に見せ、中身は一部の人だけ」という設定が、テーブルの`SELECT`とボリュームの権限の組み合わせでできます。

まとめると、ボリュームの権限が要る点はSTRINGと同じです。そのうえで、行や列の単位の制御をテーブル側の1か所で書けば、ファイルにもその制御が効くようになるのがFILE型の利点です。なお、今回の検証では権限を絞ったユーザーからの見え方までは確かめていないので、このあたりはドキュメントとブログの記述にもとづく説明です。

## FILE MANAGEDとFILE EXTERNAL

FILE型には2つのモードがあります。

- **FILE MANAGED**: INSERTしたファイルを、テーブル用に宣言した管理ストレージ（FileSpaceと呼ばれるUnity Catalogのボリューム）にコピーする。ML学習やRAGなど、テーブル経由でファイルを扱う用途に推奨されている
- **FILE EXTERNAL**: 既存のボリューム上のファイルを参照するだけ。コピーはされず、行を消してもファイルは残る

公式ドキュメントでは「クエリするうえでは両者に違いはない」とされています。ただ、後で書くように表示まわりでは差が出ました。

## AI関数との連携

FILE型の値は、`ai_parse_document`や`ai_query`といったAI関数や、ユーザー定義関数（UDF）にそのまま渡せます。「写真をテーブルに入れて、SQLでAIに説明させる」が1つのクエリで書けるのが今回いちばん試したかったところです。

# 忘れ物を検索できる仕組みを作ってみる

ここからが検証です。

私は失くし物や忘れ物をよくする人間です。今年だけでもAirPodsを3回紛失しました。財布も無事に見つかってはいるものの、人生で二桁ぐらいは失くしている落とし物体質です。

そして社内でも落とし物はけっこう多いです。そこで、同じように困っている人を救えたらと思い、**写真から落とし物を検索できる仕組み**をDatabricksだけで作れるか検証しました。

やりたいことは次の流れです。

1. 写真をテーブルに登録する
2. AIで写真に説明を付ける
3. SQLとGenieで検索する

GenieはDatabricksの機能で、自然言語でデータに質問できます。最終的には「うちわある？」と聞いたら写真付きで返ってくるところを目指します。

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

検証環境はDatabricks SQL Warehouse（DBSQL 2026.48）です。FILE型はワークスペース管理者がPreviewsページで「File type」を有効にすると使えます。写真は忘れ物に見立てて用意しました。

![IVRyのロゴと「Work is FAN!」の文字が入ったカラフルなうちわ](/images/databricks-file-type-lost-and-found/uchiwa.jpg =400x)
*検証に使った写真の1枚。社内イベントで配られたうちわ*

# 1. 写真をテーブルに登録する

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

次に、写真をFILE MANAGEDの列で持つ台帳テーブルを作ります。FileSpaceはテーブルプロパティ`databricks.filespace-preview`で指定します。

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

これだけで、写真がテーブルに入りました。SQLだけで完結するのは手軽です。

INSERTすると、ファイルはFileSpaceに**UUIDの名前・拡張子なし**でコピーされ、`size`と`checksum`（ETAG）が埋まります。逆に言うと、元のファイル名はFILEの値からは消えます。あとで原本をたどれるよう、元のファイル名は`source_file_name`列に別で持たせました。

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
| 1 | PRADAのコインケース（鍵2本付き） |
| 2 | Apple AirPods Proの充電ケース |
| 3 | IVRyのロゴ入りうちわ |
| 4 | Databricksロゴのステンレスタンブラー |
| 5 | Logicoolのトラックボールマウス |
| 6 | BALENCIAGAの三つ折り財布 |
| 7 | ダークブラウンの革の二つ折り財布 |
| 8 | 本『検索システム』（講談社） |

先ほどのうちわは、次のように記述されました。扇面の文字までしっかり読み取っています。

| 列 | 値 |
| -- | -- |
| category | うちわ |
| color | 黒（柄・骨）／マルチカラー（扇面） |
| brand | IVRY（アイブリー） |
| description | 「IVRY（アイブリー）」のロゴと「Work is FAN!」のキャッチコピーが印刷されたカラフルな企業ノベルティうちわ（黒プラスチック製骨・柄）。 |
| search_tags | うちわ, 団扇, ファン, 扇子, IVRY, アイブリー, ノベルティ, 企業グッズ, 販促品, イベントグッズ, 夏グッズ … |

`search_tags`は、あとでGenieの検索を補うために追加した列です（理由は後述）。

## prompt側に渡したときの失敗

ここで1つハマりました。FILE列を`files =>`ではなく、promptの位置に渡すと画像を見てくれません。

| 書き方 | 結果 |
| -- | -- |
| `ai_query(model, '指示', files => photo)` | ○ 画像を見て回答する |
| `ai_query(model, '指示', files => cast(photo as binary))` | ○ 実行計画では`loadfilecontent(photo)`になる |
| `ai_query(model, photo)` | × メタデータのJSONが文字列として渡るだけ |

promptに渡した場合、モデルには`uri`や`size`が入ったJSONの文字列が届くだけです。モデルからは「ファイル参照オブジェクトです」という回答が返ってきました。FILE列を画像としてAIに見せたいときは`files =>`を使います。

ちなみに`ai_parse_document`にもFILE列をそのまま渡せます。本の表紙を読ませたところ、日本語のタイトルも出版社のロゴも正しくOCRできました。

## 生成結果の揺れ

同じプロンプトで再生成すると、表記が揺れました。たとえば「コインケース（小銭入れ）」が、次の実行では「コインケース（キーホルダー付き）」になります。ビューの中で毎回`ai_query`を呼ぶと、検索結果が実行のたびに変わってしまいます。生成結果はテーブルに保存して確定させる方が安全です。

# 3. SQLとGenieで検索する

## 検索用のビューを作る

台帳と説明を結合したビューを作ります。ここで`photo`列をFILEにCASTし直しているのは、SQLエディタで画像をプレビューするためです（理由は後述）。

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
where category like '%財布%';
```

財布の行が返ってきます。結果の`photo`列はリンクになっていて、クリックするとSQLエディタのプレビューペインに写真が表示されます。

<!-- TODO: スクショ「SQLエディタでphoto列のリンクをクリックすると写真がプレビューされる」を images/databricks-file-type-lost-and-found/ に置いて差し込む -->

## FILE MANAGEDのプレビュー問題

ただ、最初からプレビューできたわけではありません。FILE MANAGEDのテーブルをそのままSELECTすると、`photo`列はJSONの文字列として表示され、リンクになりませんでした。

型を調べると、FILE MANAGEDは内部の型名が`blob`になっていました。`SHOW CREATE TABLE`でも`photo BLOB`と表示されます。一方、FILE EXTERNALの型名は`file external`で、こちらはSQLエディタでリンクになります。

| photo列 | 型名 | SQLエディタの表示 |
| -- | -- | -- |
| FILE MANAGEDをそのまま | blob | JSONの文字列 |
| FILE EXTERNAL | file external | リンク。クリックでプレビュー |
| FILE MANAGEDをFILEにCAST | file | リンク。クリックでプレビュー |

そこで、先ほどのビューのようにメタデータを保ったまま`cast(named_struct(...) as file)`でFILEに戻しました。`to_file(photo.uri)`でもFILE型にはなります。ただしFileSpaceのファイルには拡張子が無いため、`content_type`が`application/octet-stream`になり、画像として扱われません。CASTなら`image/jpeg`が残ります。

## Genieで自然言語検索する

次に、このビューだけを参照するGenieスペースを作り、自然言語で聞いてみました。

| 質問 | 結果 |
| -- | -- |
| うちわの写真があるか見て | ○ うちわを返した |
| AirPodsをなくした | ○ 1件返した |
| 鍵がついたままの小物入れ | ○ PRADAのコインケースを返した |
| 青い傘 | ○ 0件（実際に無いので正しい） |
| 会社のノベルティっぽいもの | × 0件（うちわとタンブラーがあるのに取りこぼした） |

Genieは質問を、説明文に対する部分一致（`like '%...%'`）のSQLに変換していました。そのため、説明文に「ノベルティ」という語が無いと見つかりません。

そこで、AIに言い換えや上位分類を`search_tags`として生成させ、Genieの指示に「search_tagsも検索対象にする」と書き足しました。これで「会社のノベルティっぽいもの」に対し、うちわとタンブラーの2件が返るようになりました。

副作用もあります。「パソコン周り」と聞くと、マウスに加えて本『検索システム』も返ってきました。本のタグに「コンピュータ」が含まれていたためです。タグを増やすほど拾える範囲は広がりますが、関係ないものも混ざります。今回の件数ならまあ許せる範囲ですが、件数が増えたらタグの付け方は見直しが必要そうです。

## Genieの回答に写真を表示する

検索はできましたが、落とし物探しなら写真も見たいところです。ここがいちばん苦戦しました。

| 方法 | 結果 |
| -- | -- |
| FILE列（photo）を結果に含める | × クエリ自体は成功するが、Genieが結果を扱えずphotoを外して再実行する |
| Files API（`/api/2.0/fs/files/...`）のリンク | × 401。トークン認証のみでブラウザのログインでは開けない |
| `/ajax-api/2.0/fs/files/...`のリンク | △ ログイン状態で通るが、`application/octet-stream`なのでダウンロードになる |
| Catalog Explorerの`filePreviewPath`付きURLのリンク | ○ 別タブで写真がプレビューされる |
| `/ajax-api/2.0/fs/files/...`をMarkdownの画像として埋め込む | ◎ 回答の中に写真が表示される |

最終的には、ビューに画像URLの列を追加しました。そしてGenieの指示に「photo列はSELECTしない。photo_image_urlを`![写真](URL)`の形で回答に埋め込む」と書きました。

```sql
-- lost_item_catalog に追加した列
concat(
    'https://<workspace-host>/ajax-api/2.0/fs/files/Volumes/main/lost_and_found/photos/',
    url_encode(items.source_file_name)
) as photo_image_url
```

Genieの画面はワークスペースと同じドメインです。そのため、画像の読み込みにログインのCookieが付き、`/ajax-api/`の認証が通るようです。直接開くとダウンロードになるURLでも、画像として埋め込めば描画されました。

これで「うちわの写真があるか見て」と聞くと、Genieの回答の中にうちわの写真が表示されるようになりました。

<!-- TODO: スクショ「Genieの回答の中にうちわの写真が表示される」を images/databricks-file-type-lost-and-found/ に置いて差し込む -->

:::message alert
`/ajax-api/`と`filePreviewPath`は、どちらも公式ドキュメントに記載のないUI内部の経路です。仕様変更で動かなくなる可能性があるので、本番の仕組みに組み込むのはおすすめしません。また、画像URLはFILE MANAGEDのコピーではなく原本のボリュームを指しているので、原本を消すと表示が切れます。
:::

# ハマりどころ

検証中に引っかかった点をまとめます。

- **元のファイル名が消える**: FILE MANAGEDにINSERTするとUUID名・拡張子なしでコピーされる。元のファイル名は別の列に持つ
- **list_filesのsizeとchecksumがNULL**: `list_files`の`file`列では`file.size`と`file.checksum`がNULL。サイズは別の`size`列を見る
- **FILE MANAGEDの型名がblob**: SQLエディタでプレビューされない。ビューでFILEにCASTし直す
- **ai_queryはfiles引数に渡す**: promptに渡すとメタデータのJSONが文字列で渡るだけ
- **生成結果が揺れる**: `ai_query`の結果はテーブルに確定させる
- **孤児ファイルが残る**: Betaの間はFileSpaceの自動ガベージコレクションが無い。`create or replace table`で作り直したところ、参照されないファイルが8件残った。公式ドキュメントでは、不要ファイルを特定・削除するノートブックを手動で実行する方法が案内されている

なお、テーブルの`SELECT`権限だけを持ちボリュームの権限を持たない人からの見え方や、AI/BIダッシュボードでの表示は今回まだ検証できていません。

# まとめと今後

FILE型を使うと、写真の登録・`ai_query`での説明付け・Genieでの自然言語検索と写真表示までが、ほぼSQLだけで作れました。落とし物体質の自分としては、社内の落とし物台帳として本当に使いたくなる仕上がりです。

今回は検索のために、`ai_query`で説明文と検索タグを生成してから部分一致で探しました。ただ、公式ブログのロードマップには、テーブル自体にベクトル・全文検索・ポイントルックアップのインデックスを持たせて検索する機能が今後追加予定と書かれています。

> Search and retrieve directly from the table, with vector, full-text, and point-lookup indexes on the table itself

https://www.databricks.com/blog/introducing-file-type-native-column-type-multimodal-data

これが入れば、説明文やタグを自前で作る手間すら要らなくなりそうで、とても待ち遠しいです。

また、IVRyは電話の音声データを扱っている会社です。FILE型は画像だけでなく音声も対象なので、通話の録音をFILE型で持ってAI関数にかければ、文字起こしや要約、検索まで同じテーブルの上で完結できるはずです。こちらも夢が広がります。

さらに、ここまでできればDatabricks Appsで画面を付けるだけで、落とし物検索サービスが本当に簡単に作れそうです。少し前までは、画像を扱う検索サービスを作るとなるとストレージ・DB・検索エンジン・画像認識を別々に用意する必要がありました。それがSQLとGenieでここまでできるのだから、AIが出てきて本当に便利な世の中になりましたね。

# 参考リンク

- [Introducing FILE type（Databricks公式ブログ）](https://www.databricks.com/blog/introducing-file-type-native-column-type-multimodal-data)
- [FILE type and unstructured data（Databricks公式ドキュメント）](https://docs.databricks.com/aws/en/unstructured/file)
- [FILE functions quickstart（Databricks公式ドキュメント）](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-file-functions-quickstart)

---

IVRyではキャリア登録やカジュアル面談の機会をご用意しています。ご興味のある方はぜひ以下よりお申し込みください。

https://herp.careers/v1/ivry/wmZiOSAmZ4SQ
