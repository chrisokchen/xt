### 文件標題: 資料庫綱要定義文檔
- **文件版本**: v1.0.0
- **作者**: Gemini (資料庫管理員)

---

## 1. 設計原則與選型

-   **正規化 (Normalization)**: 本次資料庫設計遵循**第三正規化 (3NF)**。我們將確保所有非主鍵欄位都完全依賴於主鍵，消除遞移依賴，從而保證資料的完整性並最大限度地減少數據冗餘。

-   **資料庫引擎**: 確認 MVP 階段使用 **SQLite**。選擇理由如下：
    1.  **輕量級與零配置**: SQLite 是一個無伺服器的資料庫引擎，直接讀寫磁碟檔案，無需獨立的伺服器進程，極大地簡化了開發環境的設定與部署。
    2.  **易於整合**: 與 Python 內建良好，非常適合 Flask 應用在開發和測試階段快速迭代，是敏捷開發的理想選擇。

---

## 2. 資料表定義

#### 2.1. `users`
-   **用途說明**: 儲存使用者的核心帳號資訊，用於認證與識別。
-   **欄位詳解**:

| 欄位名稱      | 資料類型 (SQLite) | 約束/索引                      | 欄位描述                 |
| :------------ | :---------------- | :----------------------------- | :----------------------- |
| `id`          | `INTEGER`         | `PRIMARY KEY AUTOINCREMENT`    | 使用者的唯一識別碼       |
| `email`       | `TEXT`            | `UNIQUE`, `NOT NULL`, `INDEX`  | 使用者登入的電子郵件     |
| `password_hash` | `TEXT`            | `NOT NULL`                     | 加密後的用戶密碼         |
| `created_at`  | `TEXT`            | `NOT NULL`                     | 帳號建立時間 (ISO 8601)  |

#### 2.2. `habits`
-   **用途說明**: 儲存由使用者定義的、需要追蹤的習慣項目。
-   **欄位詳解**:

| 欄位名稱     | 資料類型 (SQLite) | 約束/索引                      | 欄位描述                 |
| :----------- | :---------------- | :----------------------------- | :----------------------- |
| `id`         | `INTEGER`         | `PRIMARY KEY AUTOINCREMENT`    | 習慣的唯一識別碼         |
| `user_id`    | `INTEGER`         | `FOREIGN KEY (users.id)`, `NOT NULL` | 關聯到所屬的使用者       |
| `name`       | `TEXT`            | `NOT NULL`                     | 習慣的名稱 (例如：每日運動) |
| `created_at` | `TEXT`            | `NOT NULL`                     | 習慣建立時間 (ISO 8601)  |

#### 2.3. `habit_records`
-   **用途說明**: 記錄使用者在特定日期完成了哪個習慣，實現多對多的追蹤關係。
-   **欄位詳解**:

| 欄位名稱      | 資料類型 (SQLite) | 約束/索引                                     | 欄位描述                     |
| :------------ | :---------------- | :-------------------------------------------- | :--------------------------- |
| `id`          | `INTEGER`         | `PRIMARY KEY AUTOINCREMENT`                   | 紀錄的唯一識別碼             |
| `habit_id`    | `INTEGER`         | `FOREIGN KEY (habits.id)`, `NOT NULL`         | 關聯到對應的習慣             |
| `record_date` | `TEXT`            | `NOT NULL`                                    | 完成習慣的日期 (格式: YYYY-MM-DD) |
| `created_at`  | `TEXT`            | `NOT NULL`                                    | 紀錄建立時間 (ISO 8601)      |
| -             | -                 | `UNIQUE (habit_id, record_date)`              | 確保同一天同個習慣只能打卡一次 |

#### 2.4. `mood_records`
-   **用途說明**: 記錄使用者在特定日期的心情分數。
-   **欄位詳解**:

| 欄位名稱      | 資料類型 (SQLite) | 約束/索引                                   | 欄位描述                     |
| :------------ | :---------------- | :------------------------------------------ | :--------------------------- |
| `id`          | `INTEGER`         | `PRIMARY KEY AUTOINCREMENT`                 | 紀錄的唯一識別碼             |
| `user_id`     | `INTEGER`         | `FOREIGN KEY (users.id)`, `NOT NULL`        | 關聯到所屬的使用者           |
| `score`       | `INTEGER`         | `NOT NULL`                                  | 心情分數 (例如 1-5)          |
| `record_date` | `TEXT`            | `NOT NULL`                                  | 記錄心情的日期 (格式: YYYY-MM-DD) |
| `created_at`  | `TEXT`            | `NOT NULL`                                  | 紀錄建立時間 (ISO 8601)      |
| -             | -                 | `UNIQUE (user_id, record_date)`             | 確保使用者一天只能記錄一次心情 |

---

## 3. 實體關係圖 (Entity-Relationship Diagram - ERD)

```mermaid
erDiagram
    users {
        INTEGER id
        TEXT email
        TEXT password_hash
        TEXT created_at
    }
    habits {
        INTEGER id
        INTEGER user_id
        TEXT name
        TEXT created_at
    }
    habit_records {
        INTEGER id
        INTEGER habit_id
        TEXT record_date
        TEXT created_at
    }
    mood_records {
        INTEGER id
        INTEGER user_id
        INTEGER score
        TEXT record_date
        TEXT created_at
    }

    users ||--o{ habits : 定義
    users ||--o{ mood_records : 記錄
    habits ||--o{ habit_records : 完成
```

---

## 4. 關聯文字說明

-   **users 與 habits**: 一對多 (One-to-Many)。一個使用者可以定義多個不同的習慣。
-   **users 與 mood_records**: 一對多 (One-to-Many)。一個使用者可以有多筆每日心情記錄。
-   **habits 與 habit_records**: 一對多 (One-to-Many)。一個已定義的習慣可以有多筆完成紀錄。

---

## 5. 資料庫填充腳本 (Seeding Script)

```sql
-- 清理舊資料 (可選)
DELETE FROM mood_records;
DELETE FROM habit_records;
DELETE FROM habits;
DELETE FROM users;

-- 插入範例使用者
INSERT INTO users (id, email, password_hash, created_at) VALUES
(1, 'user1@example.com', 'hashed_password_1', '2025-09-05T10:00:00Z'),
(2, 'user2@example.com', 'hashed_password_2', '2025-09-05T11:00:00Z');

-- 為 user1 插入範例習慣
INSERT INTO habits (id, user_id, name, created_at) VALUES
(1, 1, '每日運動 30 分鐘', '2025-09-05T10:05:00Z'),
(2, 1, '閱讀 15 分鐘', '2025-09-05T10:05:00Z');

-- 為 user1 插入習慣完成紀錄
INSERT INTO habit_records (habit_id, record_date, created_at) VALUES
(1, '2025-09-03', '2025-09-03T20:00:00Z'),
(1, '2025-09-04', '2025-09-04T20:00:00Z'),
(2, '2025-09-04', '2025-09-04T21:00:00Z');

-- 為 user1 插入心情紀錄
INSERT INTO mood_records (user_id, score, record_date, created_at) VALUES
(1, 5, '2025-09-03', '2025-09-03T22:00:00Z'), -- 運動了，心情好
(1, 3, '2025-09-04', '2025-09-04T22:00:00Z'); -- 沒運動，心情普通

```
