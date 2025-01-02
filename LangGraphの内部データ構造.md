# LangGraphの内部データ構造


- [[LangGraph] CheckpointとStoreの使い方](https://zenn.dev/pharmax/articles/26be245e159590)

## LangGraphのデータ構造

### 内部データ構造

LangGraphは以下の主要なコンポーネントで構成されている。

| コンポーネント | 説明 |
|----------------|------|
| **State**      | エージェントの現在の状態を保持するデータ構造で、各ノード間で共有・更新される。 |
| **Node**       | グラフ内の各ステップや処理を表す要素で、特定のアクションやチェックポイントとして機能する。 |
| **Edge**       | ノード間の接続を表し、遷移の条件やアクションを定義する。条件付きエッジなどで、特定のロジックに基づいて遷移を制御可能。 |
| **Graph**      | State、Node、Edgeを組み合わせて構成される全体のワークフローを管理する。 |

---

### 動作の意図

LangGraphはLLM（大規模言語モデル）を活用したエージェントの複雑なワークフローを管理・構築することを目的としている。以下の機能を提供する。

- **ステートマシンの構築**  
  エージェントの状態遷移を明確に定義し、複数エージェントが協調して動作するマルチエージェントシステムの構築を容易にする。

- **データの永続化**  
  CheckpointerとStoreを用いてエージェントの状態やデータを保存・復元し、長期的な対話や複数セッションにまたがるデータ管理を実現する。

- **柔軟なワークフロー設計**  
  ノードとエッジを組み合わせることで、条件分岐や並列処理などの複雑なワークフローを柔軟に設計可能。

## PostgreSQLのテーブル定義とworkflowの関係について

langgraphのテーブル構造的には下記のテーブルがあることがわかっている。参考リンクをもとにまとめた。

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

## PostgreSQLのテーブル定義と内部データ構造の対応表

LangGraphのデータ構造は、PostgreSQLのテーブル構造に基づいて次のように整理される。

| 分類             | PostgreSQLテーブル         | LangGraphの内部データ構造 | 説明 |
|------------------|-------------------------|----------------------------|------|
| **Agent管理**   | `assistant`            | **Agent**                | LangGraphのエージェントの基本情報を管理するテーブル。 |
|                  | `assistant_versions`    | **Agent Versioning**      | Agentのバージョン情報や更新リリースを管理する。 |
| **Stateと変更管理** | `store`                | **Store (長期記憶)**      | アプリケーションやユーザーのデータを保存し、複数の会話にわたって必要なタイミングでアクセスする。LangChainの文脈では「長期記憶」と位置づけられる。 |
|                  | `checkpoints`           | **Checkpointer Metadata (短期記憶)** | Checkpointerは特定のグラフの状態をスナップショットとして保存し、必要に応じてその状態を復元する機能を提供する。LangChainの文脈では「短期記憶」として、1回の会話内で必要な情報を保持する役割を担う。 |
|                  | `checkpoint_blobs`      | **Checkpointer Blobs**    | Checkpointの詳細なデータを保存する。 |
|                  | `checkpoint_writes`     | **Checkpointer Logs**     | Checkpointの変更書き込み操作を記録する。 |
| **Workflow実行管理** | `run`                  | **Workflow Execution**  | Workflowの実行ログを保存する。 |
|                  | `cron`                 | **Workflow Scheduling**   | 定期実行が必要なタスクを管理する。 |
| **データ構造管理** | `schema_migrations`     | **Schema Migrations**   | LangGraphのスキーマ変更履歴を管理する。 |
| **スレッド管理** | `thread`               | **Thread Management** | 各会話（スレッド）単位で管理され、`thread_id`というユニークIDを使って状態を管理する。スレッド内では前のLLM実行の内容を記憶した状態で次のLLMの実行が可能となる。 |

## 解説

1. **Agent管理の分類**
   - `assistant`と`assistant_versions`はLangGraphのAgentの基本情報を管理し、バージョニングを使用した更新管理を支援する。

2. **Stateと変更管理の分類**
   - `store`は「長期記憶」として、複数の会話にわたる情報を保存・共有する役割を果たす。
   - `checkpoints`は「短期記憶」として、1回の会話内での状態保存や復元を可能にする。

3. **Workflow実行管理の分類**
   - `run`と`cron`は、LangGraph内のWorkflowの実行と時間ベースのスケジュールを管理する。

4. **データ構造管理の分類**
   - `schema_migrations`はスキーマ変更を管理し、LangGraphの進化に対応する。

5. **スレッド管理の分類**
   - `thread`は各会話（スレッド）単位で管理され、`thread_id`を用いてユニークに識別される。同一スレッド内では前のLLM実行結果を引き継いだまま次のLLM実行を可能にする。

## 参考リンク

[[LangGraph Concepts: Memory](https://langchain-ai.github.io/langgraph/concepts/memory/)](https://langchain-ai.github.io/langgraph/concepts/memory/)