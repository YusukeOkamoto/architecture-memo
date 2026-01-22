# CQRS アーキテクチャ図解

この図は、書き込み（Command）と読み取り（Query）を分離し、それぞれの責務に最適化したスタックを採用した構成を示しています。

```mermaid
graph LR
    subgraph "Client Layer (Frontend)"
        UI[Web/Mobile App]
    end

    subgraph "Write Side (Command) - '堅牢な城'"
        REST[REST API]
        DDD[Domain Model / DDD Logic]
        WDB[(Write DB - RDB)]
        
        UI -- "1. 状態変更の要求 (JSON)" --> REST
        REST --> DDD
        DDD -- "2. ビジネスルール検証 & 保存" --> WDB
    end

    subgraph "Synchronization (Projection)"
        Bus{Event Bus / Sync}
        DDD -- "3. 更新イベント発行" --> Bus
        Bus -- "4. リードモデルへ投影" --> RDB
    end

    subgraph "Read Side (Query) - '柔軟な窓口'"
        GQL[GraphQL API]
        SD[Schema-Driven Logic]
        RDB[(Read DB - NoSQL/RDB)]
        
        UI -- "6. 必要なデータだけ取得 (Query)" --> GQL
        GQL --> SD
        SD -- "5. 最適化されたデータ取得" --> RDB
    end

    style DDD fill:#f9f,stroke:#333,stroke-width:2px
    style GQL fill:#61dafb,stroke:#333,stroke-width:2px
    style Bus fill:#fff4dd,stroke:#d4a017,stroke-dasharray: 5 5
```

### アーキテクチャの解説

| 構成要素 | 技術スタック | 特徴と役割 |
| :--- | :--- | :--- |
| **書き込み側** | REST + DDD | **「真実」の保護**。不変のビジネスルール（在庫がマイナスにならない等）を厳格に適用します。RESTは操作（Command）を明確にするのに適しています。 |
| **読み取り側** | GraphQL + スキーマ駆動 | **「利便性」の提供**。画面の要件（企画やUI変更）に合わせて柔軟にデータを返します。スキーマを先に定義することでフロントエンドとの並行開発を容易にします。 |
| **同期層** | プロジェクション | **「計算」の事前処理**。書き込み時に「残数」や「集計結果」を計算してリードモデルに保存しておくことで、読み取り時の負荷を最小化します。 |
| **データ分離** | Write DB / Read DB | 書き込みは正規化された堅牢な構造、読み取りは非正規化された（JOIN不要な）高速な構造を採用できます。 |

---

### 数年後の変更に強い理由
* **ドメインモデルの純粋性**: UIで「残数をこう見せたい」という要望が変わっても、左側のDDDロジックを修正する必要はありません。
* **リードモデルの使い捨て**: 新しい企画で全く別の集計が必要になったら、新しいリードモデル（テーブル）を追加し、プロジェクションロジックを一つ増やすだけで対応できます。既存の書き込みフローには一切影響を与えません。
