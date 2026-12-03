---
title: "Auto LoaderのIncremental Listingが効かない理由 —— out-of-orderなファイルとバックフィルの関係"
emoji: "🐌"
type: "tech"
topics: ["Databricks", "DeltaLake", "Spark", "AWS", "データエンジニアリング"]
published: false
publication_name: "ivry"
---

こんにちは、IVRyでデータエンジニアとして働いている松田健司（[@ken_3ba](https://x.com/ken_3ba)）です。

実はビリヤードを題材にした映画があり、1986年に「ハスラー2」というタイトルで上映されました。主演はポール・ニューマンとトム・クルーズで若い頃のトム・クルーズがイケイケな感じがとても面白いのでぜひ見てみてください。ちなみに、「ハスラー」という言葉は、ビリヤードでわざと下手なふりして大金がかかった時に本気出して金を巻き上げる詐欺師的な言葉なので気をつけてくださいね。

![映画「ハスラー2」の日本版ポスター](/images/auto-loader-incremental-listing-out-of-order/the-color-of-money.jpeg =300x)
*映画「ハスラー2」（原題: The Color of Money、1986年）の日本版ポスター*

ビリヤードの小話はここまでにして、今回はDatabricksのAuto Loaderについてお話しします。

弊社では、AWSのS3上のJSONファイルをDatabricksのAuto Loaderで取り込むストリーミングパイプラインを運用しています。あるとき、このパイプラインの実行時間が想定より長く、コストも膨らんでいることに気づきました。

差分更新自体はできていて、実際に新しく取り込まれるファイル数もわずかにも関わらず、想定より時間がかかっていました。最初は何が原因なのか見当がつきませんでしたが、Databricksサポートに問い合わせて原因を調査したところ、無事にわかり解決しました。

今回は、Auto Loaderの取り込みが遅くなっていた要因調査と解決策を、実際の事例とともに紹介します。


# TL;DR

- Auto Loaderのディレクトリリスティングモードには、差分のみを見る**Incremental Listing**と、対象ディレクトリ全体を舐める**バックフィル**の2種類がある。
- Incremental Listingを使うには、新しいファイルのパスが既存ファイルより辞書順で後ろに来る（append-only）必要がある。既存ファイルの上書きなどでこの前提が崩れると、自動的にバックフィルへ切り替わる。
- バックフィルに切り替わると、取り込むファイルが少なくても、ディレクトリ全体のリスティングに時間がかかり、バッチ全体の実行時間を押し上げる。

# Auto Loaderとパイプラインについて

[Auto Loader](https://docs.databricks.com/aws/ja/ingestion/cloud-object-storage/auto-loader/)はDatabricksの機能の一つで、新しいファイルがクラウドストレージに到着するとストリーミング処理できる機能です。弊社ではAWSのS3を利用しており、そこにファイルがおかれると1時間に一度のマイクロバッチが動き、前回の続きからデータを読むことができます。特徴的なのがファイルのスキーマが変わったら自動でスキーマ推論し拡張する機能（Schema Evolution）があり、また、設定するのも以下のように数行ででき、非構造化データのような様々なファイルフォーマットに対応しているのでとても便利な機能です。ただし、append onlyなので注意が必要です。

```python
df = spark.readStream.format("cloudFiles") \
  .option("cloudFiles.format", "json") \
  .load("/Volumes/catalog_name/schema_name/volume_name/path") \
  .writeStream \
  .option("checkpointLocation", "<path-to-checkpoint>") \
  .start()
```

Databricksのパイプラインは[Spark Declarative Pipelines（旧称Delta Live Tables）](https://docs.databricks.com/aws/en/ldp/concepts/spark-declarative-pipelines)を利用しています。watermarkなどの細かい設定なども自由にやってくれる優れもので、宣言的にSQLなどでパイプラインを簡易にかけるのが特徴的です。ただ、弊社ではPySparkで書いています笑

# 遅延していたバッチ処理の中身

対象のパイプラインは、SDPを利用してS3上に毎秒大量に生成されるJSONファイルを1時間ごとのマイクロバッチでAuto Loaderで取り込んでいました。

ある日バッチの実行時間を調査したところ想定以上に時間がかかっていたので、毎時間そんなにファイルが生成されるのかーと思って確認したところ、2025年7月29日 18:05に始まったランで取り込まれたのは2,698ファイルで、それに31分35秒かかっていました。

![2025年7月29日 18:05開始のラン。ストリーミングテーブルの更新に31分35秒かかり、2,698件を取り込んでいる](/images/auto-loader-incremental-listing-out-of-order/pipeline-run.png)
*2025年7月29日 18:05開始のラン*

そして、ジョブの実行をみたところ最初のバッチ（18:06:18開始）だけで29.66分かかっており、データを処理する後続のバッチは十数秒〜2分弱で完了していました。

![バッチの実行時間推移。最初のバッチだけ29.66分と突出して長い](/images/auto-loader-incremental-listing-out-of-order/batch-duration.png)
*同じランのバッチ一覧。最初のバッチだけ突出して長い*

結果を見る限り、これまでに溜まったS3上のファイルをすべて読み込んでいるのではないかと考えました。Databricksのサポートに問い合わせたところ、以下の内訳を共有していただけました。見ると、処理のほとんどがある1つのフェーズに集中していました。

```
"durationMs": {
  "addBatch": 2009,
  "commitBatch": 435,
  "commitOffsets": 109,
  "getBatch": 255,
  "latestOffset": 1749935,
  "queryPlanning": 327,
  "triggerExecution": 1757083,
  "walCommit": 92
}
```

UIで見た結果と同じく、次に読み込むべきファイルを特定する`latestOffset`のフェーズだけで約29.16分（1,749,935ms）を占めていました。クエリ自体の処理（`addBatch`など）は数秒で終わっていて、時間を食っていたのはやはりファイルを探す部分でした。Auto Loaderは新規のファイルだけを対象にしていると思っていたのですが、結果を見るとすべてのファイルを読み込んでいそうだったので、引き続きサポートに問い合わせました。

# Auto Loaderの新規ファイル検出モードについて

Auto Loaderが新規ファイルを検出する方式には2つあります。クラウドの通知サービス経由でイベント駆動的に検出する**ファイル通知モード**と、対象ディレクトリを定期的にリストして差分を検出する**ディレクトリリスティングモード**です。

問い合わせた結果、このうちディレクトリリスティングモードは、内部でさらに2方式に分かれると教えていただきました。

- **Incremental Listing**: 前回のチェックポイントからの差分だけを効率的に取得する
- **バックフィル（Full Listing）**: 対象ディレクトリ全体を毎回リストする

Incremental Listingのほうが明らかに効率的なので、Auto Loaderは可能な限りこちらを使おうとします。ただし[公式ドキュメント](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/directory-listing-mode)にはこうあります。

> For files to be lexically ordered, new files that are uploaded need to have a prefix that is lexicographically greater than existing files.

つまりIncremental Listingは、新しく到着するファイルのパスやファイル名が辞書順で既存のファイルより大きくなっている、という前提で、前回リストした最後のパスより後ろだけを見れば差分がわかる、という仕組みです。

なお、Incremental Listingは現在非推奨で、Databricks Runtime 17.3以上ではデフォルトで無効です。公式ドキュメントでは、代わりにファイルイベントを使ったファイル通知モードが推奨されています。

# Incremental Listingが使われなかった理由

今回のケースでは、この辞書順の前提が崩れており、バックフィルの方式が選択されていました。サポートからは、対象バッチでAuto Loaderが差分方式を使うかどうか判定した結果のログも共有していただきました。

```
IncrementalListingUtils: Checked whether or not to use incremental listing.
numBackfills: 11, [minBackfillsRequired: 5]
outOfOrderFileRatio: 0.8031932790244798, [outOfOrderFileThreshold: 0.05]
useIncrementalListing: false
autoDetectResult: 2
```

| 項目 | 意味 |
|---|---|
| `numBackfills: 11` | このストリームで過去にバックフィルが11回発生している |
| `outOfOrderFileRatio: 0.803` | 新しく見つかったファイルの約80%が、辞書順で既存ファイルより後ろに来ていない |
| `outOfOrderFileThreshold: 0.05` | Incremental Listingを使うには、out-of-orderなファイルの比率が5%未満である必要がある |
| `useIncrementalListing: false` | 閾値を大きく超えているため、Incremental Listingが無効化された |
| `autoDetectResult: 2` | 自動判定ロジックがIncrementalモードを「使用不可」と判断したことを示す内部値 |

閾値5%に対して実際の比率は約80%でした。

out-of-orderなファイルが増えた原因は、データソース側で過去に作成済みのファイルが後から上書きされるケースがあったことです。上書きされたファイルは、パスは古いままで更新時刻だけが新しくなります。Auto Loaderから見ると「新しく変更されたのに、パスは前回リストした位置より前にある」ファイルです。こうしたファイルが大量に発生したため、Auto Loaderはこのディレクトリを差分だけを見るには信頼できないと判断し、`useIncrementalListing: false`、つまり自動的にバックフィルに切り替えていました。

# バックフィルが積み上がる仕組み

Incremental Listingが使えないと判断されると、Auto Loaderはチェックポイントの範囲に対してディレクトリ全体を舐める、バックフィルに切り替わります。

該当バッチのログでは、実際に広い時間範囲を対象にディレクトリ全体がリストされていました。

```
DirListingFileEventFetcher: Listing directory: s3://<bucket>/<prefix>/.
Ignoring files older than 4 Jun 2025 09:56:05 GMT
Ignoring files newer than 28 Jul 2025 17:11:40 GMT
```

このケースでは約2か月分の期間を対象に、ディレクトリ配下のファイルを毎回すべてリストしていました。取り込みたい新規ファイルは直近1時間分だけなのに、それを見つけるために2か月分のファイル一覧を取得していたことになります。リストにかかる時間はディレクトリ内のファイル数にほぼ比例するので、ファイルが溜まるほどバッチは遅くなっていきます。

それなら`modifiedAfter`オプションで「前日以降のファイルだけ」に絞ればよいのでは、と思うかもしれませんが、これも効きません。`modifiedAfter`は、リストで見つかったファイルの中から、更新時刻が指定時刻より後のものだけを取り込むフィルタです。S3のリストAPIはプレフィックスでしか絞り込めないため、リストする範囲そのものは2か月分のまま変わりません。

# 対応の方向性

ファイルパスの並び順という前提が崩れている以上、ディレクトリリスティングモードを使い続ける限り同じ問題は繰り返されます。

方向性は大きく以下の2つです

1. ソース側で既存ファイルを上書きせず、append-onlyで新しいパスに書き足す
2. ディレクトリリスティングに頼らない**ファイル通知モード**にきりかえる

1は既存のプロダクト側の方で修正が必要で今回は2を試すことにしました。

ファイル通知モードとは、クラウドストレージのイベント通知（AWSであればS3イベント通知とSQS）を使って新規ファイルを検出する方式です。ディレクトリ全体を舐める必要がないため、今回のようなout-of-orderの影響を受けません。

ただし、対象のストレージに既に別用途のイベント通知が設定されている場合、Auto Loader用の通知設定と衝突することがあります。公式ドキュメントでも、1つのバケット・コンテナに対して複数のファイル通知ストリームを流す場合の回避策として、次のように案内されています。

> If you must run more file-notification-based Auto Loader streams than allowed by these limits, you can use file events or a service such as AWS Lambda, Azure Functions, or Google Cloud Functions to fan out notifications from a single queue that listens to an entire container or bucket into directory-specific queues.

([Auto Loader file notification mode - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-notification-mode)より)

今回のケースでは、SNSによるファンアウトを使って既存の通知先とAuto Loader用のキューの両方に配信する構成にするなど、通知経路自体の見直しが必要になり、大掛かりになるため別の方法を取ることにしました。

# 最終的には読み込むパスを前日分に絞って回避した

最終的に暫定対応として、Auto Loaderが読み込むパスそのものを狭める方法を取りました。対象のS3バケットは`年/月/日/`の形で日付ごとにディレクトリが分かれています。そこで、バケット全体ではなく、前日（日本時間）のディレクトリだけを`load()`に渡すようにしました。リストする対象が1日分のディレクトリだけになるので、バックフィルに切り替わっても2か月分を舐めることはなくなります。

```python
from datetime import datetime, timedelta, timezone

import dlt
from pyspark.sql.functions import col, current_timestamp

JST = timezone(timedelta(hours=9))
yesterday_jst = datetime.now(JST) - timedelta(days=1)

# 前日の日付ディレクトリだけを読み込み対象にする（例: s3://<bucket>/2025/7/29/）
source_path = (
    f"s3://<bucket>/{yesterday_jst.year}/{yesterday_jst.month}/{yesterday_jst.day}/"
)


@dlt.table(name="raw_logs")
def raw_logs():
    return (
        spark.readStream.format("cloudFiles")
        .option("cloudFiles.format", "json")
        # ディレクトリリスティングモードのまま使う
        .option("cloudFiles.useNotifications", "false")
        .option("pathGlobFilter", "*.json")
        .option("cloudFiles.schemaLocation", "<schema-location>")
        .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
        .option("cloudFiles.inferColumnTypes", "true")
        .load(source_path)
        .withColumn("_metadata_load_timestamp", current_timestamp())
        .withColumn("metadata_file_path", col("_metadata.file_path"))
    )
```

ポイントは2つです。

- 読み込むパスは、パイプラインが起動するたびにその時点の前日の日付で組み立てます。1時間ごとのランでは、毎回1日分のディレクトリだけがリストの対象になります。
- 月と日はゼロ埋めしていません（`2025/07/29/`ではなく`2025/7/29/`）。ソース側のディレクトリ名に合わせているためです。

これはout-of-orderなファイルが発生する根本原因を解決するものではありません。リストする範囲を1日分に保つことで、1回あたりのリスティングコストを抑える暫定対応です。恒久対応としては、引き続きファイル通知モードへの切り替えを検討しています。

# まとめ

Auto Loaderのディレクトリリスティングモードは、ファイルの更新時刻がほぼ新着順であることを前提に、Incremental Listingで効率的に差分を検出します。更新時刻の並びが崩れているファイルが一定比率を超えると、Incremental Listingは自動的に無効化され、ディレクトリ全体を舐めるバックフィルに切り替わります。新規ファイルが少数でも、ディレクトリ内の総ファイル数に応じてリスティング自体に時間がかかり、バッチの実行時間を押し上げるのはこのためです。

ストリーミングパイプラインの実行時間のうち、クエリ自体ではなくファイルを探すフェーズが大半を占めているときは、`latestOffset`の所要時間と、Auto LoaderのSparkログに出る`IncrementalListingUtils`の判定結果を確認してみると、原因の切り分けに役立ちます。

# 参考リンク

- [Configure Auto Loader for production workloads - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/production)
- [Auto Loader file detection modes - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-detection-modes)
- [Configure Auto Loader streams in directory listing mode - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/directory-listing-mode)
- [Auto Loader file notification mode - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-notification-mode)
- [Where is DLT? - Databricks Documentation](https://docs.databricks.com/aws/en/ldp/where-is-dlt)
