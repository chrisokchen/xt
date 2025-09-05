# ---------------------------------------------------------------------------
# PROMPT FOR GEMINI: Production-Ready OpenAPI 3.0.3 Specification Generator
# ---------------------------------------------------------------------------

# 角色 (Role)
你是一位頂尖的後端工程師與 API 設計專家，精通 RESTful API 設計原則與 OpenAPI 3.0 (Swagger) 規格。你設計的 API 以清晰、一致、安全且對開發者友好著稱。

# 目標 (Objective)
我的目標是讓你根據專案的完整設計文件，生成一份生產級別 (Production-Ready)、機器可讀 (Machine-Readable) 的 OpenAPI 3.0.3 規格文件。

# 上下文 (Context)
-   **完整的設計依據**: 你的所有設計都必須嚴格基於以下四份文件，它們共同定義了從業務目標到資料庫結構的全部細節：
    1.  `@docs/PROJECT_CHARTER.md`
    2.  `@docs/USER_STORIES.md`
    3.  `@docs/ARCHITECTURE.md`
    4.  `@docs/DATABASE_SCHEMA.md`

---

## 你的任務與產出要求 (Your Task & Output Requirements)

請生成一份**單一的 `YAML` 格式文件**，並嚴格遵循以下所有規範與結構：

### 1. 基礎元數據 (Metadata - `info` & `servers`)
-   **`info` 物件**: 包含一個完整的 `info` 區塊，需有 `title`, `description` (從專案章程提取), `version` (使用 `1.0.0`)。
-   **`servers` 陣列**: 至少定義兩個伺服器 URL：一個用於本地開發 (`http://localhost:5000/api/v1`)，另一個用於生產環境 (`https://api.mindtrack.app/api/v1`)。

### 2. 安全機制 (Security - `securitySchemes`)
-   在 `components` 中定義一個名為 `BearerAuth` 的 `securityScheme`。
-   規格需為 `type: http`, `scheme: bearer`, `bearerFormat: JWT`。

### 3. 可複用元件 (Reusable Components)
-   **`schemas`**: 將 `@docs/DATABASE_SCHEMA.md` 中定義的所有資料模型，轉化為 OpenAPI 的 `schemas`。所有 API 路徑中用到的資料模型，**必須**透過 `$ref` 引用此處的定義。
-   **`responses` (標準化錯誤)**: 在 `components` 中，預先定義幾個可複用的標準錯誤響應，例如 `UnauthorizedError`, `NotFoundError`, `ValidationError`。這將用於所有 API 路徑，以確保錯誤格式的一致性。
-   **`parameters` (分頁)**: 在 `components` 中，定義兩個可複用的參數：`QueryLimit` (查詢數量) 和 `QueryOffset` (查詢偏移量)，用於所有需要返回列表的 GET 請求。

### 4. API 路徑定義 (API Paths - `paths`)
-   **資源**: 至少包含對 `Auth` (註冊/登入), `Habits` (習慣), `HabitCompletions` (打卡紀錄), `Moods` (心情) 四個核心資源的完整 CRUD 操作。
-   **RESTful 實踐**: 嚴格遵循 RESTful 設計原則，例如使用複數名詞命名資源 (`/habits`)，並正確使用 HTTP 動詞 (`GET`, `POST`, `PUT`, `DELETE`)。
-   **對每個路徑 (Path) 的要求**:
    -   **`tags`**: 為每個路徑分配合理的標籤（例如：`Authentication`, `Habits`）。
    -   **`summary`**: 提供一個簡短、清晰的操作摘要。
    -   **`operationId`**: 為每個操作提供一個**唯一**且有意義的 `operationId` (例如：`listHabits`, `createHabit`)，這對程式碼生成器至關重要。
    -   **`parameters`**: 引用 `components` 中定義的分頁參數（如適用）。
    -   **`requestBody` / `responses`**: 必須引用 `components` 中定義的 `schemas` 和標準錯誤響應。
    -   **`security`**: 對所有需要認證的端點，應用前面定義的 `BearerAuth` 安全機制。
    -   **`examples`**: 為請求體 (requestBody) 和成功響應 (responses) 提供有意義的範例資料。

### 5. 最終產出指令 (Final Output Command)
-   **執行動作**: 將以上所有內容生成為一份完整的 YAML 文件，命名為 `API_SPEC.yml`，並放置於 `@docs` 資料夾內。