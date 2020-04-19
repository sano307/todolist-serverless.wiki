# Element

- Table
- Item
  - 400kb 制限
- Attribute

# Primary Key

- テーブルの各項目を一意に識別
  - Partition Key
  - Partition Key X Sort Key

# Secondary Indexing

- プライマリキー以外の属性で、データに効率的にアクセスできるようにする
  - GSI
    - 全データの中から特定な Attribute を指定して検索
  - LSI
    - 特定な Partition Key の中から特定な Attribute を指定して検索

# Operation

- GetItem
  - テープルから単一の項目を検索
- Query 
  - キーを条件に特定範囲内の検索
  - 1mb 制限
- Scan
  - 全データを検索
    - 負荷が大きいのオススメしない
  - 1mb 制限
