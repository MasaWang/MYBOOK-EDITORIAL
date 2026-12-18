# 6. Runtime Architecture

# 6. Runtime 架構

---

## 6.1 Purpose

## 6.1 目的

## EN

This chapter defines the Runtime Architecture of OceanAI. It describes how runtime behavior is structured to process events, route commands, maintain state, execute scenes, evaluate automations, enforce priorities, support local continuity, integrate with cloud services, incorporate Edge-assisted interpretation, and handle failure conditions.

The purpose is to provide a detailed blueprint for system intelligence operation within coordinated environments, ensuring predictability, governability, and traceability.

## ZH-TW

本章定義 OceanAI 的 Runtime 架構，說明如何透過 Runtime 組織事件處理、指令路由、狀態維護、場景執行、自動化判斷、優先級套用、本地延續、雲端整合、Edge 輔助解讀與故障處理。

其目的是提供系統智慧在協同環境中運作的詳細藍圖，確保可預測性、可治理性與可追溯性。

---


### Spatial Extension and Computational Depth｜空間延展與深度計算

**EN**  
Spatial Extension describes how the OceanAI Runtime (ORT) architecture organizes and coordinates distributed ArtiOS Runtime (ART) deployments, extending authorized services across physical spaces. Computational Depth describes how computing and intelligence participate across Cloud, Edge, and ART. The two dimensions support Continuous Runtime; visualization, analysis, and diagnostics serve both dimensions as shared observability capabilities. Cloud-only sites remain supported, and each controlled resource retains one documented authoritative Runtime.

**ZH-TW**  
空間延展描述 OceanAI Runtime（ORT）架構如何組織與協同分布於不同物理空間的 ArtiOS Runtime（ART），讓經授權的服務跨越不同場域。深度計算描述 Cloud、Edge 與 ART 等層次如何參與計算與智能處理。兩個維度共同支援持續運行；可視化、分析與診斷是兩個維度共用的可觀測性能力。純雲端場域仍屬受支援部署模式，每項受控資源仍須保有明確的權威 Runtime。

---

## 6.2 Runtime Functions

## 6.2 Runtime 功能

## EN

Runtime functions define what the system actively performs during operation. These functions include:

- **Local service hosting:** Hosting runtime services and ArtiOS modules within Hub.
    
- **Event handling:** Processing device, sensor, interaction, and cloud/Edge events.
    
- **State management:** Maintaining device, scene, and system states.
    
- **Command routing:** Delivering commands from App, Panel, Switch, Cloud, Edge, or automation logic to devices.
    
- **Scene execution:** Running pre-defined multi-device coordinated behaviors.
    
- **Automation execution:** Evaluating conditional rules based on time, state, events, and sensor data.
    
- **Data synchronization:** Syncing state, configuration, logs, and lifecycle data with Cloud.
    
- **Offline behavior:** Ensuring supported local functions operate even when cloud is unavailable.
    
- **Edge participation:** Receiving AI-assisted insights for local decision-making where deployed.
    

## ZH-TW

Runtime 功能定義系統在運作期間的主動行為，包括：

- **本地服務承載：** 在 Hub 中承載 Runtime 服務與 ArtiOS 模組。
    
- **事件處理：** 處理來自設備、感測器、互動、雲端與 Edge 的事件。
    
- **狀態管理：** 維護設備、場景與系統狀態。
    
- **指令路由：** 將 App、Panel、Switch、Cloud、Edge 或自動化邏輯的指令傳送至設備。
    
- **場景執行：** 執行預定義的多設備協同行為。
    
- **自動化執行：** 根據時間、狀態、事件與感測數據判斷條件規則。
    
- **數據同步：** 將狀態、配置、日誌與生命週期數據同步至雲端。
    
- **離線行為：** 確保受支援本地功能在雲端不可用時仍能運作。
    
- **Edge 參與：** 在部署條件下接收 AI 輔助洞察，用於本地決策。
    

---

## English Table

|Runtime Function|Description|
|---|---|
|Local service hosting|Hosts runtime services and ArtiOS modules|
|Event handling|Processes events from devices, sensors, panels, switches, cloud, and Edge|
|State management|Maintains device, scene, and system states|
|Command routing|Routes commands from all sources to target devices|
|Scene execution|Executes multi-device coordinated behaviors|
|Automation execution|Evaluates rules and triggers conditional actions|
|Data synchronization|Syncs states, configurations, logs, and lifecycle data|
|Offline behavior|Supports local functions without Internet or cloud|
|Edge participation|Provides AI-assisted input for local runtime decision-making|

## 中文表

|Runtime 功能|說明|
|---|---|
|本地服務承載|承載 Runtime 服務與 ArtiOS 模組|
|事件處理|處理來自設備、感測器、Panel、Switch、雲端與 Edge 的事件|
|狀態管理|維護設備、場景與系統狀態|
|指令路由|將各來源指令路由至目標設備|
|場景執行|執行多設備協同行為|
|自動化執行|評估規則並觸發條件性動作|
|數據同步|同步狀態、配置、日誌與生命週期數據|
|離線行為|支援無 Internet 或雲端時的本地功能|
|Edge 參與|提供 AI 輔助輸入以支援本地 Runtime 決策|

---

## 6.3 Runtime Priority Model

## 6.3 Runtime 優先級模型

## EN

The Runtime Priority Model defines the precedence of actions and commands within OceanAI to ensure safety, responsiveness, and correct coordination.

**Priority Levels:**

1. **Safety / Fail-Safe:** Overrides all other commands.
    
2. **Local Manual Control:** Switch, Panel, App commands executed locally.
    
3. **Local Automation:** Hub / ArtiOS automation and scene rules.
    
4. **Edge-Assisted Logic:** Decisions influenced by Edge AI.
    
5. **Cloud Command:** Remote or cloud-initiated commands.
    
6. **Background Sync / Logging:** Non-critical system updates and analytics.
    

## ZH-TW

Runtime 優先級模型定義 OceanAI 中動作與指令的優先順序，以確保安全、響應速度與正確協同。

**優先級層級：**

1. **安全 / 故障安全：** 覆蓋所有其他指令。
    
2. **本地手動控制：** Switch、Panel、App 的本地執行指令。
    
3. **本地自動化：** Hub / ArtiOS 自動化與場景規則。
    
4. **Edge 輔助邏輯：** Edge AI 影響的決策。
    
5. **雲端指令：** 遠端或雲端發起的指令。
    
6. **背景同步 / 日誌：** 非關鍵系統更新與分析。
    

---

## English Table

|Priority|Source|Description|
|---|---|---|
|1|Safety / Fail-Safe|Safety overrides all other actions|
|2|Local Manual Control|Switch, Panel, App local commands|
|3|Local Automation|Hub / ArtiOS rules and scenes|
|4|Edge-Assisted Logic|Decisions assisted by Edge AI|
|5|Cloud Command|Remote or cloud-initiated commands|
|6|Background Sync|Logging, analytics, non-critical updates|

## 中文表

|優先級|來源|說明|
|---|---|---|
|1|安全 / 故障安全|安全覆蓋所有其他動作|
|2|本地手動控制|Switch、Panel、App 本地指令|
|3|本地自動化|Hub / ArtiOS 規則與場景|
|4|Edge 輔助邏輯|Edge AI 輔助的決策|
|5|雲端指令|遠端或雲端發起指令|
|6|背景同步|日誌、分析與非關鍵更新|

---

## 6.4 Runtime Continuity and Failure Behavior

## 6.4 Runtime 延續性與故障行為

## EN

Runtime continuity ensures that essential local functions continue when components fail or cloud services are unavailable. Degraded behavior must be defined per layer, component, and function. Failures are handled deterministically, maintaining safety, state consistency, and limited functionality where possible.

**Example:**

- Hub unavailable → Local device commands may degrade, essential automations continue where possible.
    
- Edge unavailable → Edge-assisted suggestions stop, runtime continues with basic local logic.
    
- Cloud unavailable → Local scenes, state, and automation continue per local-first design.
    

## ZH-TW

Runtime 延續性確保當組件故障或雲端服務不可用時，關鍵本地功能仍可繼續運作。降級行為必須依層級、組件與功能定義。故障處理必須是確定性的，並在可能條件下維持安全、狀態一致性與有限功能。

**範例：**

- Hub 不可用 → 本地設備指令可能降級，核心自動化在可能條件下繼續。
    
- Edge 不可用 → Edge 輔助建議停止，Runtime 使用基本本地邏輯繼續。
    
- 雲端不可用 → 根據本地優先設計，本地場景、狀態與自動化繼續。
    

---

## 6.5 ORT and ART

## 6.5 ORT 與 ART

## EN

OceanAI Runtime (ORT) is the system-level runtime architecture. ORT Cloud Runtime is its cloud-side implementation and serves all managed sites. ART is the local ArtiOS Runtime implementation on an Artibird Hub and serves the school or home assigned to that Hub. The two implementations have separate codebases and follow the same scene execution logic.

One ORT architecture can cover multiple ART deployments.

## English Table

|Term|Role|
|---|---|
|ORT — OceanAI Runtime|System-level runtime architecture. It covers cloud runtime, local runtime, and their collaboration.|
|ORT Cloud Runtime|The cloud-side runtime implementation of ORT. It has its own codebase and serves all managed schools and homes.|
|ART — ArtiOS Runtime|The local ArtiOS Runtime implementation on an Artibird Hub. It has its own codebase and serves the one school or home assigned to that Hub.|

## ZH-TW

OceanAI Runtime（ORT）是系統級運行架構。ORT Cloud Runtime 是其雲端實現，服務所有已納管場域。ART 是 Artibird Hub 上的本地 ArtiOS Runtime 實現，服務 Artibird Hub 所屬的學校或家庭。兩套實現各有自己的程式碼，遵循相同的場景運行邏輯。

同一套 ORT 架構可以涵蓋多個 ART 部署。

## 中文表

|術語|角色|
|---|---|
|ORT — OceanAI Runtime|系統級運行架構。涵蓋雲端運行、本地運行，以及兩者之間的協作。|
|ORT Cloud Runtime|ORT 的雲端 Runtime 實現。有自己的程式碼，服務所有已納管的學校與家庭。|
|ART — ArtiOS Runtime|Artibird Hub 上的本地 ArtiOS Runtime 實現。有自己的程式碼，服務該 Hub 所屬的一所學校或一個家庭。|

---

### 6.5.1 System-Level Cloud Runtime and Local-First ART｜系統級雲端 Runtime 與本地優先 ART

**EN**

OceanAI provides the system-level intelligence architecture for intelligent spaces. OceanAI Runtime (ORT) is the system-level Runtime architecture operating in the Cloud, providing runtime services and cross-space coordination for managed sites. ArtiOS Runtime (ART) is the Local-First Runtime implementation operating on an Artibird ART Hub, serving the home or school assigned to that Hub. ORT and ART have independent codebases and follow a common runtime model and scene execution logic.

ART prioritizes supported local control, state management, scenes, and automation. When Cloud connectivity is unavailable, validated local functions continue while the required Hub, local network, access, and devices remain available. Cloud services support cross-site coordination, synchronization, and enhancement without automatically replacing local execution authority.

**ZH-TW**

OceanAI 提供面向智能空間的系統級智能架構。OceanAI Runtime（ORT）是**運行於 Cloud 的系統級 Runtime 架構**，為已納管場域提供運行服務與跨空間協同。ArtiOS Runtime（ART）是**運行於 Artibird ART Hub 的本地優先 Runtime**，服務該 Hub 所屬的一個家庭或一所學校。ORT 與 ART 各有獨立程式碼，並遵循共同的 Runtime 模型與場景執行邏輯。

ART 優先承擔受支援的本地控制、狀態管理、場景與自動化。雲端連線中斷時，只要 Hub、區域網路、設備接入及相關設備仍具備必要條件，已驗證的本地功能便可持續運行。雲端服務支援跨場域協同、同步及能力增強，不因此自動取代本地執行權威。

---
### 6.5.2 ORT Operations Agent｜ORT 運行智能體

**EN**

The ORT Operations Agent is the operations-intelligence component associated with the Cloud-based system-level ORT. It uses authorized Runtime evidence, including events, logs, health signals, and incident records where available, to support monitoring, triage, diagnostics, and reviewable reports. Its observations and recommendations do not independently change the authoritative Runtime or authorize automatic recovery. The currently documented GitHub AI incident-triage workflow is an evidenced implementation path; its live deployment status and its exact equivalence to the ORT Operations Agent require operational verification.

**ZH-TW**

ORT Operations Agent（ORT 運行智能體）是與雲端系統級 ORT 配合的運行智能組件。它在資料及權限允許的範圍內，使用 Runtime 事件、日誌、健康訊號與故障紀錄等證據，支援運行監控、故障分診、診斷及可審閱報告。其觀察與建議不自行改變權威 Runtime，也不授權自動恢復。GitHub 現有 AI 故障分診工作流程具有可核對的實作文件；其實際上線狀態，以及是否與 ORT Operations Agent 完全對應，仍須以運行證據核實。

---
## 6.6 Chapter Conclusion

## 6.6 章節結論

## EN

This chapter defines the Runtime Architecture of OceanAI. It provides a detailed description of runtime functions, priority handling, continuity, degraded behavior, failure handling, and the roles of ORT and ART.

The next chapter (Chapter 7) will define the **System Data Model**, explaining how devices, spaces, users, events, commands, states, telemetry, and context are represented and interrelated.

## ZH-TW

本章定義 OceanAI 的 Runtime 架構，詳細描述 Runtime 功能、優先級處理、延續性、降級行為、故障處理，以及 ORT 與 ART 的角色。

下一章（第七章）將定義 **系統數據模型**，說明設備、空間、用戶、事件、指令、狀態、遙測與上下文如何被表示與相互關聯。