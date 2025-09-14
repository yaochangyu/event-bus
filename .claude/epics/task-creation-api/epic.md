---
name: task-creation-api
status: backlog
created: 2025-09-14T07:47:18Z
progress: 0%
prd: .claude/prds/task-creation-api.md
github: [Will be updated when synced to GitHub]
---

# Epic: Task Creation API

## Overview

實作 RESTful API 端點 `POST /api/v1/tasks`，採用 Clean Architecture 模式建立非同步任務管理系統。使用簡化的 API 合約（僅需 Name + Payload），系統自動生成完整的 Task 模型並雙重存儲於 PostgreSQL InMemory 和 ConcurrentQueue 中。整合現有的 TraceContext 追蹤系統與 Serilog 結構化日誌，並透過 Result Pattern 提供強健的錯誤處理機制。

## Architecture Decisions

### 核心架構選擇
- **Clean Architecture**: 採用 Controller → Handler → Repository 分層架構
- **Result Pattern**: 使用 `Result<T, Failure>` 處理所有業務邏輯回傳值
- **雙重儲存策略**: PostgreSQL InMemory (持久化) + ConcurrentQueue (快速存取)
- **不可變物件設計**: 使用 `record` 或 `init` 屬性確保資料不可變性

### 技術整合決策
- **TraceContext 整合**: 重用現有的追蹤內容系統，自動注入 TraceId
- **Serilog 結構化日誌**: 整合既有日誌配置，記錄完整的請求處理鏈
- **EF Core InMemory**: 使用記憶體資料庫提供快速開發與測試環境
- **BDD 測試優先**: 採用 Reqnroll.xUnit 實作 Gherkin 語法測試情境

### 設計模式應用
- **依賴反轉原則**: 透過介面抽象化依賴關係 (ITaskHandler, ITaskRepository, ITaskQueue)
- **單一職責原則**: 每個類別專注單一功能職責
- **工廠模式**: TaskId 生成使用 Guid.NewGuid() 確保唯一性

## Technical Approach

### Backend Services

#### API 層 (Controller)
```csharp
[ApiController]
[Route("api/v1/[controller]")]
public class TasksController : ControllerBase
{
    private readonly ITaskHandler _taskHandler;

    [HttpPost]
    public async Task<IActionResult> CreateTask([FromBody] CreateTaskRequest request)
    {
        var result = await _taskHandler.CreateTaskAsync(request);
        return result.ToActionResult(); // 使用專案現有的 Result 擴充方法
    }
}
```

#### 業務邏輯層 (Handler)
```csharp
public class TaskHandler : ITaskHandler
{
    private readonly ITaskRepository _repository;
    private readonly IContextGetter<TraceContext> _contextGetter;
    private readonly ILogger<TaskHandler> _logger;

    public async Task<Result<TaskResponse, Failure>> CreateTaskAsync(CreateTaskRequest request)
    {
        // 1. 取得 TraceContext
        // 2. 驗證輸入資料
        // 3. 建立完整 Task 物件
        // 4. 呼叫 Repository 儲存
        // 5. 記錄結構化日誌
        // 6. 回傳 TaskResponse
    }
}
```

#### 資料存取層 (Repository)
```csharp
public class TaskRepository : ITaskRepository
{
    private readonly DbContext _context;
    private readonly ITaskQueue _taskQueue;

    public async Task<Result<Task, Failure>> CreateTaskAsync(Task task)
    {
        // 1. 儲存至 PostgreSQL InMemory
        // 2. 加入至 ConcurrentQueue
        // 3. 處理並發安全與例外情況
    }
}
```

### Data Models and Schema

#### 領域模型
```csharp
public record Task
{
    public string TaskId { get; init; }        // Guid 生成
    public string Name { get; init; }          // 來自請求
    public string Description { get; init; }   // 預設等於 Name
    public int Priority { get; init; }         // 預設 1
    public DateTime ExecutionTime { get; init; } // 預設當前時間
    public string? Callback { get; init; }     // 預設 null
    public object Payload { get; init; }       // JSON 物件
    public string CreatedBy { get; init; }     // 預設 "system"
    public DateTime CreatedAt { get; init; }   // UTC 時間
    public string TraceId { get; init; }       // 來自 TraceContext
}
```

#### API 合約
```csharp
public record CreateTaskRequest
{
    [Required]
    public string Name { get; init; }

    [Required]
    public object Payload { get; init; }
}

public record TaskResponse
{
    public string TaskId { get; init; }
    public string Status { get; init; } = "queued";
    public string Message { get; init; } = "Task created successfully";
}
```

### Infrastructure

#### 佇列抽象化
```csharp
public interface ITaskQueue
{
    Task EnqueueAsync(Task task, CancellationToken cancellationToken = default);
    Task<Task?> DequeueAsync(CancellationToken cancellationToken = default);
    int Count { get; }
}

public class InMemoryTaskQueue : ITaskQueue
{
    private readonly ConcurrentQueue<Task> _queue = new();
    // 實作併發安全的佇列操作
}
```

#### Entity Framework 配置
```csharp
public class TaskDbContext : DbContext
{
    public DbSet<Task> Tasks { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseInMemoryDatabase("TaskCreationDb");
    }
}
```

## Implementation Strategy

### Phase 1: BDD 測試情境建立 (Days 1-2)
- 建立 `EventBus.IntegrationTest/Features/TaskCreation.feature`
- 實作 Step Definitions 類別
- 設定測試基礎設施 (不使用 Docker Testcontainers)
- 定義測試資料管理策略

### Phase 2: Clean Architecture 骨架實作 (Days 2-3)
- 建立所有介面定義 (ITaskHandler, ITaskRepository, ITaskQueue)
- 實作基本的 Controller、Handler、Repository 類別
- 設定 Entity Framework Core InMemory
- 實作基本的依賴注入設定

### Phase 3: 核心功能實作 (Days 4-5)
- 實作任務建立的完整商業邏輯
- 整合 TraceContext 系統
- 實作 Result Pattern 錯誤處理
- 完成資料庫與佇列的雙重儲存機制

### Phase 4: 測試與整合 (Days 6-7)
- 執行完整 BDD 測試套件確保通過
- 整合 Serilog 結構化日誌
- 效能測試與最佳化
- 程式碼品質檢查 (linting, typing)

## Task Breakdown Preview

高階任務類別將包含：
- [ ] **BDD 測試建立**: 撰寫完整的 .feature 檔案與測試步驟
- [ ] **Clean Architecture 實作**: 建立分層架構與介面定義
- [ ] **API 端點實作**: Controller 與路由設定
- [ ] **業務邏輯實作**: Handler 層商業邏輯與驗證
- [ ] **資料層實作**: Repository 與雙重儲存機制
- [ ] **TraceContext 整合**: 追蹤系統與日誌整合
- [ ] **錯誤處理實作**: Result Pattern 與 Failure 處理
- [ ] **測試執行與驗證**: 完整測試套件執行與品質檢查

## Dependencies

### 外部服務依賴
- **無外部服務依賴**: 使用 InMemory 儲存，避免外部依賴

### 內部團隊依賴
- **現有 TraceContext 系統**: 依賴既有的追蹤內容管理
- **Serilog 設定**: 依賴現有的結構化日誌配置
- **Result Pattern 實作**: 依賴專案既有的 Failure 類型定義

### 先決條件工作
- 確認 .NET 9 開發環境已就緒
- 驗證 Entity Framework Core 套件版本相容性
- 確認測試專案結構與相依性設定

## Success Criteria (Technical)

### 效能基準
- **API 回應時間**: < 100ms (InMemory 操作)
- **並發處理**: 支援多執行緒同時存取 ConcurrentQueue
- **記憶體使用**: 合理的記憶體佔用，無明顯洩漏

### 品質門檻
- **BDD 測試覆蓋率**: 100% 主要情境通過
- **程式碼品質**: 通過專案 linting 規則
- **架構合規性**: 符合 Clean Architecture 原則
- **錯誤處理**: Result Pattern 正確處理所有失敗情境

### 驗收條件
- POST /api/v1/tasks 端點正常運作
- 任務資料正確儲存於 PostgreSQL InMemory
- 任務正確加入 ConcurrentQueue
- TraceId 正確整合到任務記錄與日誌中
- 結構化日誌包含完整的請求處理資訊
- 所有 BDD 測試情境執行通過

## Estimated Effort

### 總體時程估算
- **開發時間**: 7 個工作日
- **測試時間**: 包含在開發時間內 (BDD 驅動開發)
- **整合測試**: 1 個工作日
- **文件整理**: 0.5 個工作日

### 資源需求
- **後端開發者**: 1 人
- **測試工程師**: 可選 (BDD 測試由開發者撰寫)
- **架構審查**: 1 次中期審查

### 關鍵路徑項目
1. **BDD 測試定義**: 影響所有後續實作
2. **Clean Architecture 設計**: 影響程式碼組織與維護性
3. **TraceContext 整合**: 影響可觀測性與除錯能力
4. **Result Pattern 實作**: 影響錯誤處理與API穩定性

### 風險評估
- **低風險**: 使用 InMemory 儲存，無外部依賴
- **中等風險**: TraceContext 整合需要理解現有系統
- **低風險**: BDD 測試可以確保功能正確性
- **緩解策略**: 採用 TDD 方法，逐步實作與驗證

## Tasks Created
- [ ] 001.md - BDD 測試情境建立 (parallel: true)
- [ ] 002.md - Clean Architecture 介面定義 (parallel: true)
- [ ] 003.md - 領域模型與合約建立 (parallel: true)
- [ ] 004.md - API Controller 實作 (parallel: false, depends_on: [002, 003])
- [ ] 005.md - TaskHandler 業務邏輯實作 (parallel: false, depends_on: [002, 003])
- [ ] 006.md - TaskRepository 資料存取實作 (parallel: false, depends_on: [002, 003])
- [ ] 007.md - InMemoryTaskQueue 實作 (parallel: true, depends_on: [002])
- [ ] 008.md - 依賴注入和啟動設定 (parallel: false, depends_on: [004, 005, 006, 007])
- [ ] 009.md - 整合測試執行與驗證 (parallel: false, depends_on: [001, 008])

Total tasks: 9
Parallel tasks: 4
Sequential tasks: 5
Estimated total effort: 24 hours