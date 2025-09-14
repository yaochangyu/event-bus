---
name: task-creation-api
description: RESTful API for creating asynchronous tasks in event-bus system using Clean Architecture
status: backlog
created: 2025-09-14T07:16:46Z
---

# PRD: Task Creation API

## Executive Summary

建立一個 RESTful API 端點，允許外部客戶端提交非同步任務到 event-bus 系統。採用 Clean Architecture 模式，使用 .NET 9 開發，結合 Result Pattern 錯誤處理機制，並整合 TraceContext 追蹤與 Serilog 結構化日誌。系統將任務資料存儲於 PostgreSQL InMemory 資料庫，並使用 ConcurrentQueue 進行任務佇列管理。

## Problem Statement

**問題**：需要一個統一且標準化的 API 介面，讓外部客戶端、內部服務及開發團隊能夠將非同步任務提交到系統中進行集中管理。

**重要性**：
- 非同步任務處理是分散式系統架構的核心需求
- 集中化的任務管理提供更好的可觀測性與可維護性
- 標準化的 Clean Architecture 設計確保程式碼品質與可擴展性

**現狀**：目前缺少任務提交機制，需要從零建立符合 Clean Architecture 原則的實作。

## User Stories

### 主要使用者角色
1. **外部客戶端**：透過 HTTP API 提交任務的第三方系統
2. **內部服務**：需要委派非同步工作的其他微服務
3. **開發團隊**：進行系統整合與測試的開發人員

### 詳細用戶旅程

**外部客戶端提交任務流程**
- 作為外部客戶端，我要能夠透過 POST /api/v1/tasks 提交任務
- 我需要提供任務名稱和負載資料，系統自動生成其他必要資訊
- 我期望收到 HTTP 202 Accepted 回應，確認任務已加入佇列
- 我需要獲得 TaskId 以便後續追蹤（雖不在此版本範圍內）

**開發團隊 BDD 測試情境**
- 作為開發者，我要能夠透過 Gherkin 語法定義測試情境
- 我需要測試成功建立任務、欄位驗證失敗等各種情境
- 我期望測試覆蓋完整的 Clean Architecture 層級互動

## Requirements

### Functional Requirements

#### FR1: 任務建立 API 端點
- **端點**：`POST /api/v1/tasks`
- **HTTP 狀態碼**：202 Accepted（任務已接受處理）
- **Clean Architecture 層級流程**：
  - Controller → Handler → Repository → Queue + Database
  - 使用 Result Pattern 處理成功/失敗情境

#### FR2: 簡化的 API 合約
**請求合約**：
```csharp
public class CreateTaskRequest
{
    public string Name { get; init; }      // 必填
    public object Payload { get; init; }   // 必填，JSON 物件
}
```

**回應合約**：
```csharp
public class TaskResponse
{
    public string TaskId { get; init; }
    public string Status { get; init; } = "queued"
    public string Message { get; init; } = "Task created successfully"
}
```

#### FR3: 完整的 Task 資料模型
系統內部使用完整的 Task 模型，儲存於 PostgreSQL InMemory：
```csharp
public class Task
{
    public string TaskId { get; init; }        // 系統生成 (Guid)
    public string Name { get; init; }          // 來自 API 請求
    public string Description { get; init; }   // 預設為 Name
    public int Priority { get; init; }         // 預設值 1
    public DateTime ExecutionTime { get; init; } // 預設為當前時間
    public string Callback { get; init; }      // 預設為空
    public object Payload { get; init; }       // 來自 API 請求
    public string CreatedBy { get; init; }     // 預設 "system"
    public DateTime CreatedAt { get; init; }   // 系統時間
    public string TraceId { get; init; }       // 來自 TraceContext
}
```

#### FR4: Clean Architecture 實作結構
```
/Controllers
  - TaskController.cs             # API 端點
/Handlers
  - TaskHandler.cs               # 業務邏輯
  - ITaskHandler.cs              # Handler 介面
/Repositories
  - TaskRepository.cs            # 資料存取
  - ITaskRepository.cs           # Repository 介面
/Infrastructure/Queue
  - ITaskQueue.cs                # 佇列抽象介面
  - InMemoryTaskQueue.cs         # 記憶體佇列實作
/Models
  - Task.cs                      # 領域模型
  - CreateTaskRequest.cs         # API 請求合約
  - TaskResponse.cs              # API 回應合約
```

#### FR5: BDD 測試情境涵蓋
完整的 .feature 檔案定義：
1. **成功建立任務情境**
2. **必填欄位驗證失敗情境**
3. **JSON Payload 格式錯誤情境**
4. **系統例外處理情境**

### Non-Functional Requirements

#### NFR1: Clean Architecture 設計原則
- **相依性倒置**：Controller 依賴 ITaskHandler，Handler 依賴 ITaskRepository
- **單一職責**：每個類別專注單一職責
- **Result Pattern**：所有 Handler 和 Repository 方法回傳 `Result<T, Failure>`
- **不可變物件**：使用 record 或 init 屬性定義資料模型

#### NFR2: 技術整合需求
- **TraceContext 整合**：自動注入 TraceId 到任務記錄中
- **Serilog 結構化日誌**：記錄任務建立事件和操作資訊
- **PostgreSQL InMemory**：使用 Entity Framework Core InMemory 提供者
- **相依性注入**：完整的 DI 容器設定

#### NFR3: 錯誤處理與可觀測性
- **Failure 物件**：使用專案標準的 `Failure` 類型
- **例外轉換**：系統例外轉換為標準 HTTP 錯誤回應
- **追蹤整合**：錯誤回應包含 TraceId 供除錯使用
- **結構化日誌**：包含請求參數、處理時間、結果狀態

#### NFR4: 效能與擴展性
- **併發安全**：ConcurrentQueue 支援多執行緒存取
- **記憶體效率**：InMemory 儲存適合開發與測試階段
- **非同步設計**：所有 I/O 操作使用 async/await 模式

## Success Criteria

### 可衡量的成果
1. **API 功能性**：POST /api/v1/tasks 端點能接收並處理任務建立請求
2. **資料完整性**：任務資料正確儲存至 PostgreSQL InMemory 與 ConcurrentQueue
3. **架構合規性**：實作符合 Clean Architecture 模式與專案慣例
4. **測試覆蓋率**：BDD 情境測試涵蓋主要使用案例與邊界條件
5. **可觀測性**：完整的結構化日誌與追蹤資訊

### 關鍵指標與驗收條件
- API 回應時間 < 100ms（InMemory 操作）
- 所有 BDD 測試情境通過
- Result Pattern 正確處理成功/失敗情境
- TraceId 正確整合到日誌與錯誤回應中
- 程式碼符合專案 linting 與 typing 標準

## Constraints & Assumptions

### 技術限制
- **記憶體儲存**：PostgreSQL InMemory 提供者資料重啟後消失
- **單機佇列**：ConcurrentQueue 不支援分散式部署
- **簡化 API**：僅接受 Name 和 Payload，其他欄位由系統生成

### 架構約束
- **Clean Architecture**：必須遵循專案既定的架構模式
- **Result Pattern**：所有業務邏輯必須使用 Result<T, Failure> 回傳
- **BDD 優先**：實作前必須先定義 BDD 測試情境

### 環境假設
- 開發環境具備 .NET 9 執行環境
- 使用專案現有的 TraceContext 與 Serilog 設定
- Entity Framework Core 已正確配置

## Out of Scope

### 明確不包含的功能
1. **任務狀態查詢**：GET /api/v1/tasks/{id} 端點
2. **批量任務建立**：單次請求多個任務
3. **任務修改刪除**：PUT/DELETE 操作
4. **持久化儲存**：真實的 PostgreSQL 資料庫
5. **任務消費者**：處理佇列任務的背景服務
6. **身份驗證**：API 安全性機制
7. **任務優先級排序**：佇列採用 FIFO 處理
8. **任務重試機制**：失敗任務的重試邏輯
9. **Docker Testcontainers**：測試使用 InMemory 服務
10. **健康檢查端點**：系統健康狀態檢查

## Dependencies

### 框架依賴
- **.NET 9**：執行環境與基礎框架
- **ASP.NET Core 9**：Web API 框架
- **Entity Framework Core**：ORM 與 InMemory 提供者
- **System.Collections.Concurrent**：ConcurrentQueue 實作

### 專案現有元件
- **TraceContext 系統**：追蹤內容管理
- **Serilog 設定**：結構化日誌配置
- **Result Pattern 實作**：CSharpFunctionalExtensions
- **Failure 類型定義**：標準錯誤處理
- **中介軟體管線**：例外處理與日誌記錄

### 測試依賴
- **xUnit 2.9.2**：單元測試框架
- **Reqnroll.xUnit 2.1.1**：BDD 測試支援
- **FluentAssertions 6.12.1**：測試斷言庫
- **Microsoft.AspNetCore.Mvc.Testing**：整合測試支援

## API Specification

### 請求範例
```http
POST /api/v1/tasks HTTP/1.1
Content-Type: application/json
X-Trace-ID: trace-12345

{
  "name": "資料處理任務",
  "payload": {
    "customerId": "C001",
    "dataType": "export",
    "format": "json"
  }
}
```

### 成功回應範例
```http
HTTP/1.1 202 Accepted
Content-Type: application/json
X-Trace-ID: trace-12345

{
  "taskId": "task-550e8400-e29b-41d4-a716-446655440000",
  "status": "queued",
  "message": "Task created successfully"
}
```

### 錯誤回應範例
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
X-Trace-ID: trace-12345

{
  "code": "ValidationError",
  "message": "Name is required",
  "traceId": "trace-12345",
  "data": {
    "field": "name",
    "error": "Name field cannot be null or empty"
  }
}
```

## BDD Test Scenarios

### Feature 檔案結構
```gherkin
# 檔案位置: EventBus.IntegrationTest/Features/TaskCreation.feature
Feature: 任務建立 API
  作為外部客戶端
  我想要透過 API 建立非同步任務
  以便將工作委派給 event-bus 系統

  Background:
    Given API 服務已啟動
    And 資料庫已初始化

  Scenario: 成功建立任務
    Given 我有有效的任務建立請求
    When 我發送 POST 請求到 "/api/v1/tasks"
    Then 回應狀態碼應為 202 Accepted
    And 回應包含有效的 TaskId
    And 任務已儲存至資料庫
    And 任務已加入佇列中

  Scenario: 必填欄位驗證失敗
    Given 我有缺少 Name 欄位的請求
    When 我發送 POST 請求到 "/api/v1/tasks"
    Then 回應狀態碼應為 400 Bad Request
    And 錯誤訊息指出 Name 為必填欄位

  Scenario: JSON Payload 格式錯誤
    Given 我有無效的 JSON Payload
    When 我發送 POST 請求到 "/api/v1/tasks"
    Then 回應狀態碼應為 400 Bad Request
    And 錯誤訊息指出 Payload 格式錯誤

  Scenario: TraceContext 整合
    Given 我有有效的任務建立請求
    And 請求包含自訂的 TraceId
    When 我發送 POST 請求到 "/api/v1/tasks"
    Then 任務記錄應包含正確的 TraceId
    And 結構化日誌應包含 TraceId 資訊
```

## Implementation Roadmap

### Phase 1: 核心架構建立 (Week 1)
1. **建立 Clean Architecture 結構**
   - 定義介面：ITaskHandler、ITaskRepository、ITaskQueue
   - 實作基本類別：Task、CreateTaskRequest、TaskResponse
   - 設定 Entity Framework Core InMemory

2. **Result Pattern 整合**
   - TaskHandler 回傳 Result<TaskResponse, Failure>
   - TaskRepository 回傳 Result<Task, Failure>
   - 控制器使用 .ToActionResult() 擴充方法

### Phase 2: BDD 測試優先開發 (Week 1-2)
1. **撰寫 BDD 測試情境**
   - 建立 TaskCreation.feature 檔案
   - 實作測試步驟定義 (Step Definitions)
   - 設定測試專案相依性

2. **Red-Green-Refactor 循環**
   - 先運行測試（Red）
   - 實作最小功能（Green）
   - 重構改善程式碼（Refactor）

### Phase 3: 技術整合與完善 (Week 2)
1. **TraceContext 整合**
   - Handler 中注入 IContextGetter<TraceContext>
   - 任務建立時記錄 TraceId
   - 錯誤回應包含追蹤資訊

2. **Serilog 結構化日誌**
   - 記錄任務建立事件
   - 包含請求參數與處理結果
   - 整合 TraceId 到日誌中

3. **最終驗證與文件**
   - 執行完整的 BDD 測試套件
   - 驗證 Clean Architecture 合規性
   - 更新 API 文件與使用說明

### 交付檢查清單
- [ ] 所有 BDD 情境測試通過
- [ ] Clean Architecture 層級實作完整
- [ ] Result Pattern 正確應用
- [ ] TraceContext 整合運作正常
- [ ] Serilog 結構化日誌記錄完整
- [ ] API 回應格式符合規格
- [ ] 程式碼通過 linting 與 typing 檢查
- [ ] PostgreSQL InMemory 與 ConcurrentQueue 正常運作

## 循序圖 (Mermaid)

### 成功建立任務流程
```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as TaskController
    participant H as TaskHandler
    participant R as TaskRepository
    participant DB as PostgreSQL InMemory
    participant Q as ConcurrentQueue
    participant TC as TraceContext
    participant Log as Serilog

    C->>Ctrl: POST /api/v1/tasks
    Ctrl->>TC: 取得 TraceId
    TC-->>Ctrl: TraceId
    Ctrl->>H: CreateTaskAsync(request)

    H->>Log: 記錄任務建立開始
    H->>H: 生成 TaskId (Guid)
    H->>H: 組合完整 Task 物件

    H->>R: CreateTaskAsync(task)
    R->>DB: 儲存任務到資料庫
    DB-->>R: Success
    R->>Q: 加入任務到佇列
    Q-->>R: Success
    R-->>H: Result<Task, Failure>.Success

    H->>Log: 記錄任務建立成功
    H-->>Ctrl: Result<TaskResponse, Failure>.Success
    Ctrl-->>C: 202 Accepted + TaskResponse
```

### 驗證失敗流程
```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as TaskController
    participant H as TaskHandler
    participant Log as Serilog
    participant TC as TraceContext

    C->>Ctrl: POST /api/v1/tasks (invalid data)
    Ctrl->>TC: 取得 TraceId
    TC-->>Ctrl: TraceId
    Ctrl->>H: CreateTaskAsync(request)

    H->>H: 驗證請求資料
    H->>Log: 記錄驗證錯誤
    H-->>Ctrl: Result<TaskResponse, Failure>.Failure

    Ctrl->>Log: 記錄錯誤回應
    Ctrl-->>C: 400 Bad Request + Failure
```