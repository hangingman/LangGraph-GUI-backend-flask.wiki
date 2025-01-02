# LangGraphの内部データ構造


- [[LangGraph] CheckpointとStoreの使い方](https://zenn.dev/pharmax/articles/26be245e159590)

## LangGraphのデータ構造

## PostgreSQLのテーブル定義とworkflowの関係について

langgraphのテーブル構造的には下記のテーブルがあることがわかっている

```
assistant
assistant_versions
checkpoint_blobs
checkpoint_writes
checkpoints
cron
run
schema_migrations
store
thread
```