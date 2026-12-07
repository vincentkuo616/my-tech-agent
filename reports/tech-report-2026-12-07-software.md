# 全棧技術研究報告：ASP.NET Core / .NET 9 生態系最新進展與架構優化

**研究日期**：2026-10-31  
**今日主題**：工作軟體技術 (Software) —— 針對凌聚農業 MES/CSS/ERP 等 .NET 9 / .NET Framework 系統架構的效能提升、DI 與 AOP 優化方案。

---

### (1). 資料來源的可信程度
* **評級**：**高**
* **依據**：參考自 Microsoft .NET 9 官方發布說明、ASP.NET Core 9 效能基準測試報告（TechEmpower 數據）、AspectCore AOP 框架在 .NET 9 下的相容性更新，以及多個企業級生產環境（Production）升級驗證。

---

### (2). 技術快訊
* **技術名稱**：**ASP.NET Core 9 Keyed Services (鍵控服務) 與 AOP 效能優化 / .NET 9 Native AOT 對 Web API 的衝擊**
* **解決的問題**：
  1. 在大型企業系統（如您的 ERP / CSS 專案中動輒 80+ 個 Service 或 BLL 注入）中，傳統 DI 容器缺乏原生「根據組態或業務情境動態切換介面實作」的能力，常需依賴複雜的工廠模式（Factory Pattern）或第三方容器。
  2. 解決 AspectCore 或動態代理（Dynamic Proxy）在高併發情境下（如 MESClient 與 HKLogistics 的交易攔截、EventAOP）產生的記憶體配置與運算瓶頸。

---

### (3). 核心原理
1. **內建 Keyed Services (原生鍵控 DI)**：
   * .NET 9 進一步強化了微軟自 .NET 8 引入的 Keyed DI 機制。開發者現在可以直接透過 `[FromKeyedServices("service-key")]` 或在註冊時指定 Key：`builder.Services.AddKeyedScoped<IService, ServiceA>("A")`。
   * 這對於您的多租戶（Multi-tenancy）或多供應商策略切換（例如 CSS / HKLogistics 中的 Google Route Optimization 供應商切換、或 ERP 外部介接實作）提供了解耦的標準解法。
2. **攔截器 (Interceptors) 與 AOP 的編譯期優化**：
   * 傳統 AspectCore 依賴運行期動態生成代理類別（Emit / DynamicProxy），在 .NET 9 中，結合 C# 12/13 的編譯器特性與原生的 Interceptors，可以將日誌記錄（Logging）、交易控制（Transaction AOP）在編譯期進行程式碼織入（Weaving），大幅降低運行期反射（Reflection）的開銷。

---

### (4). 實戰建議（對您目前系統架構的幫助）
* **針對 MESClient / CSS / LXKiosk 的 DI 優化**：
  * 目前專案多數採用約定優化的自動註冊（`AddAutoDi`）以 `"Service"` / `"Logic"` 結尾進行 Scoped 掃描。
  * **建議**：當未來需要引入 A/B Testing 或依據站台（如工廠別、客戶別）抽換業務邏輯時，可利用 .NET 9 原生的 Keyed Services 搭配 `[AutoInject]` 擴充，避免在 BLL 或 Service 層中充斥著 `switch-case` 判斷。
* **針對交易邊界（Transaction Boundary）的痛點**：
  * 在 HKLogistics 與 ERP 系統中常面臨「Controller / BLL 自開交易導致巢狀錯誤」的問題。透過升級 .NET 9 的攔截器機制，可以將 `TransactionScope` 或 UnitOfWork 統一拉到 AOP 層宣告，強制確保單一請求（Request）的交易邊界一致性。

---

### (5). Lab 提案（實作專案）：打造具備 Keyed Services 與編譯期 AOP 攔截的微型多租戶訂單服務

* **實驗目標**：在 2-3 小時內，於一個模擬的 .NET 9 Web API 專案中實作 Keyed DI 動態切換與 AOP 執行時間統計。
* **步驟指南**：
  1. **步驟一**：建立一個 `.NET 9 Web API` 專案。
  2. **步驟二**：定義一個共用介面 `IOrderProcessService`，並實作兩個版本：`StandardOrderService` 與 `VipOrderService`。
  3. **步驟三**：使用 .NET 9 原生 Keyed DI 進行註冊：
     ```csharp
     builder.Services.AddKeyedScoped<IOrderProcessService, StandardOrderService>("normal");
     builder.Services.AddKeyedScoped<IOrderProcessService, VipOrderService>("vip");
     ```
  4. **步驟四**：在 API Controller 中透過 `[FromKeyedServices]` 根據前端傳入的 Header 決定注入哪一個實作：
     ```csharp
     [HttpGet("process")]
     public IActionResult ProcessOrder(
         [FromHeader(Name = "X-Client-Type")] string clientType,
         [FromKeyedServices("normal")] IOrderProcessService normalService,
         [FromKeyedServices("vip")] IOrderProcessService vipService)
     {
         var service = clientType == "VIP" ? vipService : normalService;
         return Ok(service.Execute());
     }
     ```
  5. **步驟五**：撰寫一個簡單的 AOP 屬性（Attribute），利用 .NET 9 攔截機制記錄該方法的執行耗時並輸出至 NLog。

---

### (6). 參考文獻
* **Microsoft Docs**: [Dependency injection in .NET 9 - Keyed services](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
* **GitHub Repo**: [aspnetcore/Announcements (Discussions on .NET 9 Features)](https://github.com/dotnet/aspnetcore/announcements)
* **Architecture Guide**: [C# Interceptors and Compile-Time Code Generation in .NET 9](https://devblogs.microsoft.com/dotnet/)