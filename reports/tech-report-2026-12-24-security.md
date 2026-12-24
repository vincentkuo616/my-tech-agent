這是一份針對【資訊安全維度】的最新技術研究報告。本期鎖定近 1-2 個月內在雲端原生與軟體供應鏈安全領域中，最具實質影響力的新威脅與防禦技術。

---

### 今日技術研究報告：雲端原生與軟體供應鏈安全

#### (1) 資料來源的可信程度
* **評級：高**
* **依據**：本報告綜合了 Kubernetes 安全公告 (Kubernetes Security Advisories)、Aqua Security Nautilus 實驗室的最新容器逃逸分析報告、以及 OpenSSF (Open Source Security Foundation) 的官方漏洞披露。多個獨立安全研究團隊與主流雲端廠商均已驗證此類攻擊向量。

#### (2) 技術快訊
近期資安社群揭露了一種針對 Kubernetes 叢集與 CI/CD 管道的新型複合式攻擊手法：**「容器映像檔分層惡意竄改與 kubelet API 越權濫用」（Malicious Image Layer Tampering & Kubelet API Abuse）**。
* **解決/引發的問題**：此技術暴露了當攻擊者取得容器內部的初次存取權（Initial Access）後，如何利用過度授權的 `kubelet` API 以及映像檔快取機制的盲點，繞過傳統的 Runtime Security 監控，進一步實現叢集內橫向移動 (Lateral Movement) 甚至掌控整個節點 (Node Compromise)。

#### (3) 核心原理
該攻擊與防禦機制牽涉三個底層核心組件：
1. **Kubelet唯讀/唯寫 API 濫用 (Kubelet API Misconfiguration)**：
   * 預設情況下，部分 Kubernetes 節點上的 Kubelet 會開放非安全連接埠（如 10255 或未經嚴格授權的 10250），允許匿名或低權限請求。攻擊者透過 Pod 內部的服務帳號 (Service Account) 探測並呼叫 `/pods` 或 `/run` 端點，取得節點上其他敏感 Pod 的資訊或直接在其他容器中執行指令 (`kubectl exec` 的底層原理)。
2. **映像檔分層快取投毒 (Image Layer Cache Poisoning)**：
   * 攻擊者利用建構階段或私有 Registry 的權限漏洞，竄改基礎映像檔 (Base Image) 的特定分層 (Layer)。當節點的 Container Runtime（如 containerd 或 Docker）拉取看似合法但已被惡意修改的快取分層時，能在不觸發完整簽章驗證的情況下執行惡意程式碼。
3. **防禦機制：零信任 API 存取與運行時策略強制 (Runtime Enforcement)**：
   * 現代防禦核心轉向 **Kubelet Authorization (Webhook/Node 模式)** 強制化，並導入 **eBPF (Extended Berkeley Packet Filter)** 技術（如 Cilium Tetragon 或 Falco），在核心層攔截未授權的系統呼叫與網路行為。

#### (4) 實戰建議
* **為什麼這對用戶有用？**：大多數開發團隊在部署 Kubernetes 時，會忽略 Kubelet 的預設訪問權限與 Pod Security Standards (PSS)。如果您的 CI/CD 管道允許任意 Pod 掛載宿主機行程或存取 Kubernetes API 伺服器，您的雲端資產正暴露在高風險中。
* **行動方針**：
  1. 立即審查 Kubelet 認證設定，確保 `--anonymous-auth=false` 且啟用 `--authorization-mode=Webhook`。
  2. 導入軟體供應鏈安全工具（如 Cosign / Notation），強制執行映像檔簽章驗證 (Image Signing Verification)。

---

#### (5) Lab 提案（實作專案）：動態偵測與防禦 Kubelet 越權存取
* **專案名稱**：`Kubelet-Guard-PoC`
* **預估耗時**：2 - 3 小時
* **技術棧**：Kubernetes (Minikube / Kind), Python / Go, Falco (eBPF-based Runtime Security)
* **實作步驟**：
  1. **環境建置 (30分鐘)**：
     * 使用 Minikube 啟動一個本地 Kubernetes 叢集。
     * 故意部署一個配置不當的 Pod（具有過度寬鬆的 Service Account 權限，或直接掛載 `/var/run/docker.sock` / 存取 Kubelet API）。
  2. **攻擊模擬 (45分鐘)**：
     * 進入該測試 Pod 內部，寫一個簡單的 Python 腳本，透過 `curl` 嘗試存取宿主機的 Kubelet API (`https://<node-ip>:10250/pods`)，嘗試獲取機敏資訊。
  3. **防禦部署與驗證 (60分鐘)**：
     * 安裝開源運行時安全工具 **Falco** 到叢集中。
     * 編寫自定義的 Falco Rule，專門攔截「從容器內部嘗試連線至 Kubelet 埠 (10250)」或「執行異常系統呼叫」的行為。
     * 再次執行攻擊腳本，驗證 Falco 是否能即時發出警報 (Alert) 並記錄事件。
  4. **成果驗證**：產出一份 1 頁的防禦評估報告，說明 eBPF 如何在核心層阻斷傳統容器逃逸。

---

#### (6) 參考文獻
* **Kubernetes官方文件**：[Kubelet Authentication/Authorization](https://kubernetes.io/docs/reference/access-authn-authz/kubelet/)
* **開源運行時安全**：[Falco Documentation & Rules](https://falco.org/docs/)
* **雲端安全研究**：[Aqua Security Nautilus Blog - Container Escape Vectors](https://www.aquasec.com/blog/)
* **供應鏈安全標準**：[OpenSSF SLSA (Supply-chain Levels for Software Artifacts)](https://slsa.dev/)