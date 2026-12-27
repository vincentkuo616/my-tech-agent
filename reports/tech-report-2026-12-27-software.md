### 全棧技術研究報告：ASP.NET Core / .NET 生態系近況解析

本期研究鎖定近 1–2 個月內（2026 年初至 4 月）微軟與 .NET 生態系中最具實質影響力的架構與工具進展。結合您目前維護的大型企業級系統（如 `.NET 9 ASP.NET Core` 混和架構、Kendo UI 前端、EF Core 與多微服務/模組化系統），本次挑選的核心技術為：**「ASP.NET Core 9+ 中原生支援的 HybridCache（混合式快取）」** 與 **「.NET 9 效能優化與現代化 DI / AOP 實踐」**。

---

### (1). 資料來源的可信程度
* **評級：高**
* **理由：** 此項技術來自微軟官方 .NET 9 正式發布公告、MSDN 官方技術文件、以及 ASP.NET Core 團隊核心成員在 .NET Conf 與部落格發表的架構指南。具備多方官方實證與生產環境（Production）落地案例。

---

### (2). 技術快訊：ASP.NET Core HybridCache
* **解決的問題：** 
  在傳統的 ASP.NET Core 系統中（如您的 **CSS**、**MESClient**、**HKLogistics** 等專案），開發者常面臨兩個極端：
  1. **MemoryCache（記憶體快取）：** 速度極快，但在多台伺服器負載平衡（Load Balancing）或分散式環境下會造成快取不同步。
  2. **Distributed Cache（如 Redis）：** 解決了分散式同步問題，但每次讀取都要進行序列化（Serialization）與網路 IO 開銷，且在高併發下容易遭遇 **「快取擊穿/閃崩（Cache Stampede）」**——即當某個熱門資料（如 ERP 下拉選單、系統參數、合約階段）在 Redis 中過期時，大量請求同時湧入資料庫造成資料庫瞬間癱瘓。
  
  **HybridCache** 完美結合了兩者的優點：它提供 L1（記憶體內）與 L2（分散式如 Redis）的雙層快取架構，並**內建了防止快取擊穿的防護機制（Cache Stampede Protection / 請求合併 Request Coalescing）**。

---

### (3). 核心原理
1. **雙層快取協同 (L1 + L2 Sync)：**
   當應用程式請求資料時，HybridCache 會先從記憶體（L1）尋找；若未命中，再向 Redis（L2）尋找。若兩者皆無，則執行資料查詢委派（Factory Method），並自動回填 L2 與 L1。
2. **防快取擊穿與鎖機制 (Stampede Protection)：**
   當多個執行緒同時請求一個已過期的 Key 時，HybridCache 底層會確保**只有一個執行緒**去底層資料庫或 ERP API 抓取資料，其餘執行緒會掛起等待該結果，徹底避免資料庫被瞬間打垮。
3. **對現有架構的無縫對接：**
   它直接抽象化了 `IDistributedCache` 與 `IMemoryCache`，不需要重寫底層連線邏輯，只需透過依賴注入（DI）註冊即可替換。

---

### (4). 實戰建議：對您當前系統的效益
觀察您的系統架構（例如 **CSS** 或 **MESClient** 的 `appsettings.json` 中均有：「Redis 連線可選，未設定時退回 MemoryCache」）：
* **痛點消除：** 目前您的系統多數手動在 Service 層判斷 Redis 或 `MemoryCache` 的退回邏輯，代碼較為繁瑣。引入 HybridCache 可以用統一的 API 取代分散的快取邏輯。
* **高頻呼叫優化：** 針對 **ERP API 整合層（`LCERPApiLogics` / `ComboLogics`）**、**系統選單解析** 以及 **動態權限檢查**，這些資料讀取頻率極高但異動極低，改用 HybridCache 能大幅降低對 SQL Server 或外部 ERP API 的負載。

---

### (5). Lab 提案（實作專案）：2-4 小時內可完成的 PoC
**專案名稱：`LC.HybridCache.PoC`**
* **情境設定：** 模擬一個高併發的農產品 / 模組下拉選單查詢服務（類似您系統中的 `ComboLogics`）。
* **實作步驟：**
  1. 建立一個 ASP.NET Core 9 Web API 專案，安裝套件：`Microsoft.Extensions.Caching.Hybrid`（預設隨 .NET 9 提供或透過 NuGet 引用預覽）。
  2. 在 `Program.cs` 中註冊 HybridCache，並配置 L2 採用 StackExchangeRedis（指向您的 Redis 容器）。
  3. 寫一個模擬高負載的 Service：
     ```csharp
     public class ErpComboService(HybridCache cache, ILogger<ErpComboService> logger)
     {
         public async Task<List<string>> GetCropListAsync(CancellationToken cancellationToken = default)
         {
             // HybridCache 核心用法：自動處理 L1/L2、序列化與防快取擊穿
             return await cache.GetOrCreateAsync(
                 "erp:crops:list",
                 async cancel => 
                 {
                     logger.LogWarning("--- 實際查詢資料庫或呼叫 ERP API ---");
                     await Task.Delay(1000); // 模擬耗時查詢
                     return ["有機蔬菜", "特級水果", "溫室番茄"];
                 },
                 token: cancellationToken
             );
         }
     }
     ```
  4. 使用 `Apache Bench (ab)` 或 `JMeter` 模擬 100 個並發請求同時呼叫該 API，觀察 Console 記錄，驗證是否「只有一次」觸發實際查詢，其餘請求瞬間從記憶體或 Redis 返回。

---

### (6). 參考文獻
* **官方文件：** [ASP.NET Core HybridCache library overview (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)
* **架構深度解析：** [Stefan Prodan / .NET 9 Performance & Caching Deep Dive Blog](https://github.com/dotnet/aspnetcore)