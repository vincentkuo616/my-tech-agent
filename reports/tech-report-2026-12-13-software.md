你好！我是全棧技術研究員與實踐專家。針對今日指定的 **【工作軟體技術 (Software)】** 領域，我為你鎖定了近 1-2 個月內（2026年初至今）在 .NET 生態系與企業級架構中最具實質影響力的新進展：**「Microsoft.Extensions.AI (MEAI)」與「语义核心 Semantic Kernel 1.x 企業級整合模式」**。

有鑒於你目前維護的系統架構（如 `.NET 9 ASP.NET Core` 的 MESClient、CSS、LXKiosk，甚至是 `.NET Framework 4.7.2` 的 ERP 系統中都有導入 AI 助理、Gemini 呼叫或 MCP Server 的需求），微軟官方最新推出的這套標準化 AI 抽象層，能徹底解決目前各地圖騰化、重複造輪子的 LLM 呼叫邏輯。

以下是今日的技術研究報告：

---

# 📋 技術研究報告：.NET 9 企業級 AI 抽象化革命 — Microsoft.Extensions.AI (MEAI) 與 Semantic Kernel 實戰整合

### (1). 資料來源的可信程度
* **評級：高**
* **理由：** 此技術由微軟官方團隊（.NET Product Team 與 Semantic Kernel 團隊）於 .NET 9 生態系中正式主導推出，並在 .NET Conf 與官方部落格大量發布，已有許多全球頂尖開源專案與企業級架構進行實作與驗證，屬於官方長期支援（LTS）的重要戰略演進。

---

### (2). 技術快訊：簡述該技術解決了什麼問題
過去在 ASP.NET Core 專案（如你的 **CSS 專案中的 AiServices** 或 **ERP 專案的 AI 助理端點**）中串接大語言模型（LLM）時，開發者往往需要直接依賴特定廠商的 SDK（例如 `Google.GenerativeAI` 或 `Azure.AI.OpenAI`）。這導致：
1. **廠商綁定（Vendor Lock-in）**：若想從 Google Gemini 換成 OpenAI 或本地端 Ollama，程式碼必須大幅重構。
2. **缺乏標準化介面**：聊天記錄管理、Function Calling（函式呼叫）、Token 計算、Middleware 攔截（如記錄 NLog 稽核或 APM 監控）在每個專案中都必須重複實作。

**Microsoft.Extensions.AI (MEAI)** 就像當年的 `Microsoft.Extensions.Logging` 一樣，為 .NET 生態系定義了統一的 `IChatClient` 與 `IEmbeddingGenerator` 介面，讓開發者能以統一的寫法無縫切換任何 LLM 供應商，並原生支援 DI 注入與 AOP 攔截。

---

### (3). 核心原理：結構化說明運作機制
MEAI 的架構設計極為輕量且符合現代 .NET 慣例：
1. **統一抽象層 (Unified Abstractions)**：
   * `IChatClient`：定義了 `CompleteAsync` 與 `CompleteStreamingAsync`。無論背後接的是 OpenAI、Gemini 還是本地 Ollama，呼叫端程式碼完全一致。
   * `ChatOptions`：標準化的參數傳遞（如 Temperature、MaxTokens、Tools 定義）。
2. **中介軟體管線 (Middleware Pipeline)**：
   * 類似 ASP.NET Core 的 Middleware，MEAI 允許你在 `IChatClient` 外層包裝裝飾者（Decorator），例如 `.UseLogging()`、`.UseOpenTelemetry()` 或自訂的**資安遮罩 Middleware**（在送往 LLM 前自動過濾機敏資料）。
3. **與 Semantic Kernel 的無縫橋接**：
   * MEAI 作為底層通訊標準，而 **Semantic Kernel (SK)** 則作為高階的代理人（Agent）與記憶體管理框架。SK 1.x 已全面原生支援 MEAI 的 `IChatClient`。

---

### (4).實戰建議：為什麼這對用戶有用？
審視你目前維護的系統架構：
* **CSS 專案 (ASP.NET Core .NET 9)** 中的 `AiServices` 目前直接依賴 Google Gemini REST API。未來若業務需求需要導入本地端資安模型（Ollama）或備援 OpenAI，改動成本極高。
* **ERP 專案** 的 AI 助理端點正準備擴充功能。
* **實戰方針**：建議在共用基礎層（如 `LC.Core` 或 `Domain`）引入 `Microsoft.Extensions.AI` 套件。將現有的 LLM 呼叫封裝為實作 `IChatClient` 的服務，並利用 DI 自動註冊。這樣不僅能統一 NLog 日誌記錄，還能直接與現有的 AspectCore AOP 結合，完美記錄每次 AI 互動的成本與耗時。

---

### (5). Lab 提案（實作專案）：2-4 小時內可完成的小型專案練習
**專案名稱**：`LC.AI.GatewayPoC` (基於 MEAI 的多模型切換與日誌攔截器)

* **目標**：建立一個 ASP.NET Core Web API 專案，實作能透過設定檔動態切換 AI 供應商，並記錄 AOP 稽核日誌。
* **步驟指南**：
  1. **建立專案**：建立一個 .NET 9 Web API 專案，安裝 NuGet 套件：
     ```bash
     dotnet add package Microsoft.Extensions.AI.OpenAI
     dotnet add package Microsoft.Extensions.AI.Abstractions
     ```
  2. **註冊 DI 服務 (Program.cs)**：
     ```csharp
     // 透過 MEAI 統一註冊 IChatClient，支援依環境切換
     builder.Services.AddChatClient(provider => 
         new OpenAIClient(builder.Configuration["OpenAI:ApiKey"])
             .AsChatClient("gpt-4o-mini")
     ).UseLogging(); // 原生內建日誌攔截
     ```
  3. **撰寫業務 Service**：
     ```csharp
     public class SmartContractService(IChatClient chatClient)
     {
         public async Task<string> AnalyzeAsync(string prompt)
         {
             var response = await chatClient.CompleteAsync(prompt);
             return response.Message.Text;
         }
     }
     ```
  4. **驗證**：透過 Postman 測試 API，觀察 Console 或 NLog 是否自動記錄了 AI 的 Token 消耗與往返時間，並嘗試將底層切換為 Ollama 本地模型，驗證業務程式碼是否**完全不用修改**。

---

### (6). 參考文獻
* **官方 GitHub Repo**：[dotnet/ai (Microsoft.Extensions.AI)](https://github.com/dotnet/ai)
* **官方宣佈文件**：[.NET Blog: Introducing Microsoft.Extensions.AI Preview](https://devblogs.microsoft.com/dotnet/introducing-microsoft-extensions-ai-preview/)
* **Semantic Kernel 整合指南**：[Microsoft Learn: Semantic Kernel and Microsoft.Extensions.AI](https://learn.microsoft.com/en-us/semantic-kernel/)