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

Auto LoaderはDatabricksの機能の一つで、新しいファイルがクラウドストレージに到着するとストリーミング処理できる機能です。弊社ではAWSのS3を利用しており、そこにファイルがおかれると1時間に一度のマイクロバッチが動き、前回の続きからデータを読むことができます。特徴的なのがファイルのスキーマが変わったら自動でスキーマ推論し拡張する機能（Schema Evolution)があり、また、設定するのも以下のように数行ででき、非構造化データのような様々なファイルフォーマットに対応しているのでとても便利な機能です。ただし、append onlyなので注意が必要です。

```python
df = spark.readStream.format("cloudFiles") \
  .option("cloudFiles.format", "json") \
  .load("/Volumes/catalog_name/schema_name/volume_name/path") \
  .writeStream \
  .option("checkpointLocation", "<path-to-checkpoint>") \
  .start()
```

詳しくは公式ドキュメントの[Auto Loaderとは](https://docs.databricks.com/aws/ja/ingestion/cloud-object-storage/auto-loader/)を参照してください。

DatabricksのパイプラインはSpark Declarative Pipelines（旧称Delta Live Tables）を利用しています。watermarkなどの細かい設定なども自由にやってくれる優れもので、宣言的にSQLなどでパイプラインを簡易にかけるのが特徴的です。ただ、弊社ではPySparkでは書いています笑

詳しくは公式ドキュメントの[Spark Declarative Pipelines](https://docs.databricks.com/aws/en/ldp/concepts/spark-declarative-pipelines)を参照してください。

# 遅かったバッチの中身

対象のパイプラインは、SDPを利用してS3上に毎秒大量に生成されるJSONファイルを1時間ごとのマイクロバッチで[Auto Loader](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/)で取り込んでいました。

ある日バッチの実行時間を調査したところ想定以上に時間がかかっていたので、毎時間そんなにファイルが生成されるのかーと思って確認しました。2025年7月29日 18:05に始まったランで取り込まれたのは2,698ファイルで、それに31分35秒かかっていました。

![2025年7月29日 18:05開始のラン。ストリーミングテーブルの更新に31分35秒かかり、2,698件を取り込んでいる](/images/auto-loader-incremental-listing-out-of-order/pipeline-run.png)
*2025年7月29日 18:05開始のラン*

そして、ジョブの実行をみたところ最初のバッチ（18:06:18開始）だけで29.66分かかっており、データを処理する後続のバッチは十数秒〜2分弱で完了していました。

![バッチの実行時間推移。最初のバッチだけ29.66分と突出して長い](/images/auto-loader-incremental-listing-out-of-order/batch-duration.png)
*同じランのバッチ一覧。最初のバッチだけ突出して長い*

これまでに溜まったS3上のファイルを、毎回すべて読み直しているのではないかと考えました。Databricksのサポートに問い合わせたところ、バッチの`durationMs`の内訳を共有していただけました。見ると、処理のほとんどがある1つのフェーズに集中していました。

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

UIで見た結果と同じく、次に読み込むべきファイルを特定する`latestOffset`のフェーズだけで約29.16分（1,749,935ms）を占めていました。クエリ自体の処理（`addBatch`など）は数秒で終わっていて、時間を食っていたのはやはりファイルを探す部分です。

# ディレクトリリスティングの2つのモード

Auto Loaderが新規ファイルを検出する方式には2つあります。クラウドの通知サービス経由でイベント駆動的に検出する**ファイル通知モード**（`useNotifications`）と、対象ディレクトリを定期的にリストして差分を検出する**ディレクトリリスティングモード**です。

このうちディレクトリリスティングモードは、内部でさらに2方式に分かれます。

- **Incremental Listing**: 前回のチェックポイントからの差分だけを効率的に取得する
- **バックフィル（Full Listing）**: 対象ディレクトリ全体を毎回リストする

なお、Incremental Listingは現在非推奨（deprecated）で、Databricks Runtime 17.3以上ではデフォルトで無効です。公式ドキュメントでは、代わりにファイルイベントを使ったファイル通知モードが推奨されています。今回の事象は、まだデフォルトで自動判定（`auto`）が有効だった頃のものです。

Incremental Listingのほうが明らかに効率的なので、Auto Loaderは可能な限りこちらを使おうとします。ただし[公式ドキュメント](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/directory-listing-mode)にはこうあります。

> For files to be lexically ordered, new files that are uploaded need to have a prefix that is lexicographically greater than existing files.

つまりIncremental Listingは、新しく到着するファイルのパスやファイル名が辞書順（lexical order）で既存のファイルより大きくなっている、という前提に立っています。今回のケースでは、この前提が崩れていました。対象バッチのログに、Auto Loaderが差分方式を使うかどうか判定した結果が残っていました。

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

<!-- TODO: 画像 - IncrementalListingUtilsのログ出力（マスキング済み） -->
<!-- ![IncrementalListingUtilsのログ。outOfOrderFileRatioが閾値を大きく超えている](/images/auto-loader-incremental-listing-out-of-order/incremental-listing-log.png) -->

閾値5%に対して実際の比率は約80%でした。Auto Loaderからすれば、このディレクトリのファイルはほとんど辞書順どおりに追加されていない、差分だけを見るには信頼できないデータです。その結果`useIncrementalListing: false`、つまりIncremental Listingは使われず、自動的にバックフィルに切り替わっていました。

# なぜout-of-orderなファイルが増えたか

Incremental Listingは、前回リストした最後のパスより辞書順で後ろだけをリストすることで、差分を効率よく取得します。新しいファイルほどパスが辞書順で後ろに来る、append-onlyな状態を前提にした最適化です。

ところが今回のデータソースでは、過去に作成済みのファイルが後から上書きされるケースがありました。上書きされたファイルは、パスは古いままで更新時刻だけが新しくなります。Auto Loaderから見ると「新しく変更されたのに、パスは前回リストした位置より前にある」ファイルです。これが大量に発生したため、out-of-orderなファイルの比率が閾値を大きく超えていました。

# バックフィルが積み上がる仕組み

Incremental Listingが使えないと判断されると、Auto Loaderはチェックポイントの範囲に対してディレクトリ全体を舐める、バックフィルに切り替わります。これが前のセクションで見た`useIncrementalListing: false`の結果です。

該当バッチのログでは、実際に広い時間範囲を対象にディレクトリ全体がリストされていました。

```
DirListingFileEventFetcher: Listing directory: s3://<bucket>/<prefix>/.
Ignoring files older than 4 Jun 2025 09:56:05 GMT
Ignoring files newer than 28 Jul 2025 17:11:40 GMT
```

<!-- TODO: 画像 - Update履歴でCanceledが並んでいる画面（マスキング済み） -->
<!-- ![バックフィルによってキャンセルされたUpdateが繰り返し発生している様子](/images/auto-loader-incremental-listing-out-of-order/update-history.png) -->

このケースでは約2か月分の期間を対象に、ディレクトリ配下のファイルを毎回リストしていました。1時間に数千件のファイルが生成される構成なので、このリスティング自体に数十分かかるのも無理はありません。取り込む新規ファイルが1時間分しかなくても、それを見つけるための探索コストは、ディレクトリ全体のファイル数にほぼ比例して増えていきます。

`modifiedAfter`オプションで「前日以降のファイルだけ」に絞り込んでいても、この問題は解消しません。`modifiedAfter`は更新時刻が指定時刻より後のファイルだけを取り込むフィルタです。S3のリストAPIはプレフィックスでしか絞り込めないため、リストする対象そのものは狭まりません。

# 対応の方向性

ファイルパスの並び順という前提が崩れている以上、ディレクトリリスティングモードを使い続ける限り同じ問題は繰り返されます。方向性は大きく2つです。

ソース側で既存ファイルを上書きせず、新しいパスに書き足す（append-only）運用に見直すか、ディレクトリリスティングに頼らない**ファイル通知モード**（[`cloudFiles.useNotifications = true`](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-notification-mode)）に切り替えるかです。

ファイル通知モードは、クラウドストレージのイベント通知（S3であればS3イベント通知とSQS）を使って新規ファイルを検出する方式です。ディレクトリ全体を舐める必要がないため、今回のようなout-of-orderの影響を受けません。

ただし、対象のストレージに既に別用途のイベント通知が設定されている場合、Auto Loader用の通知設定と衝突することがあります。公式ドキュメントでも、1つのバケット・コンテナに対して複数のファイル通知ストリームを流す場合の回避策として、次のように案内されています。

> If you must run more file-notification-based Auto Loader streams than allowed by these limits, you can use file events or a service such as AWS Lambda, Azure Functions, or Google Cloud Functions to fan out notifications from a single queue that listens to an entire container or bucket into directory-specific queues.

([Auto Loader file notification mode - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-notification-mode)より)

今回のケースでは、SNSによるファンアウトを使って既存の通知先とAuto Loader用のキューの両方に配信する構成にするなど、通知経路自体の見直しが必要になることもある、という回答にとどまりました。

# 最終的にはパーティション分割で回避した

ソース側の運用変更もファイル通知モードへの切り替えも、今回はすぐには実現できませんでした。append-onlyな構造にするにはデータを生成している側のプロダクトの実装を変える必要があり、ファイル通知モードは別の通知設定との兼ね合いで時間がかかる見込みだったためです。

そこで応急処置として、ディレクトリリスティングの対象範囲そのものを狭める方法を取りました。Auto Loaderは、読み込み対象のパスをワイルドカードではなく複数のプレフィックスを列挙する形で指定できます。日付でパーティションが切られているディレクトリ構造であれば、直近数日分のプレフィックスだけを明示的に指定することで、ディレクトリリスティングの対象ファイル数そのものを減らせます。

```python
from datetime import datetime, timedelta, timezone

today = datetime.now(timezone.utc)
days_to_scan = 3
prefixes = [
    (today - timedelta(days=i)).strftime("%Y/%m/%d")
    for i in range(days_to_scan)
]
path_glob = "{" + ",".join(prefixes) + "}"

df = (
    spark.readStream.format("cloudFiles")
    .option("cloudFiles.format", "json")
    .load(f"s3://<bucket>/<prefix>/{path_glob}/")
)
```

これはout-of-orderなファイルが発生する根本原因を解決するものではありません。あくまで、バックフィルが走る対象ディレクトリ自体を小さく保つことで、1回あたりのリスティングコストを抑える応急処置です。恒久対応としては、引き続きファイル通知モードへの切り替えを検討しています。

# まとめ

Auto Loaderのディレクトリリスティングモードは、ファイルの更新時刻がほぼ新着順であることを前提に、Incremental Listingで効率的に差分を検出します。更新時刻の並びが崩れているファイルが一定比率を超えると、Incremental Listingは自動的に無効化され、ディレクトリ全体を舐めるバックフィルに切り替わります。新規ファイルが少数でも、ディレクトリ内の総ファイル数に応じてリスティング自体に時間がかかり、バッチの実行時間を押し上げるのはこのためです。

ストリーミングパイプラインの実行時間のうち、クエリ自体ではなくファイルを探すフェーズが大半を占めているときは、`latestOffset`の所要時間と、Auto LoaderのSparkログに出る`IncrementalListingUtils`の判定結果を確認してみると、原因の切り分けに役立ちます。

# 参考リンク

- [Configure Auto Loader for production workloads - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/production)
- [Auto Loader file detection modes - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-detection-modes)
- [Configure Auto Loader streams in directory listing mode - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/directory-listing-mode)
- [Auto Loader file notification mode - Databricks Documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-notification-mode)
- [Where is DLT? - Databricks Documentation](https://docs.databricks.com/aws/en/ldp/where-is-dlt)
