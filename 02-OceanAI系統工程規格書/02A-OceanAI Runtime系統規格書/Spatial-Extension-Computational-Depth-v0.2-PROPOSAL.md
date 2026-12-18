# OceanAI Runtime Architecture — Spatial Extension & Computational Depth
# OceanAI Runtime 架構修訂提案——空間延展與深度計算

**Version｜版本：** v0.2 · Draft for Author Review｜待作者審閱  
**Date｜日期：** 2026-12-18  
**Change status｜變更狀態：** Proposed addendum only｜僅新增候選補充文件；不改既有採用版條文。  
**Authority｜權威順序：** 01 Architecture v1.1 → 02 Engineering v1.0 → 02A Runtime v1.0 → 02D Visual v1.1.

## 1. Architectural statement｜架構主句

**EN**  
Spatial Extension describes how ORT organizes and coordinates distributed ART instances and other supported runtime deployments to extend intelligent services across physical spaces. Computational Depth describes how computation and intelligence operate through Cloud, Edge, and ART. These complementary dimensions support Continuous Runtime. Visualization, analysis, and diagnostics are shared observability capabilities across both dimensions.

**ZH-TW**  
**空間延展**描述 ORT 如何組織與協同分布於不同物理空間的多個 ART，以及其他受支援的 Runtime 部署，使智能服務跨越房間、建築、校園與不同場域。**深度計算**描述計算與智能如何在 Cloud、Edge 與 ART 的不同運行層次中進行。兩個維度共同支援 **Continuous Runtime｜持續運行**。可視化、分析與診斷是貫穿兩個維度的共用可觀測性能力。

**Terminology｜用語：** Spatial Extension · Computational Depth｜空間延展 · 深度計算（候選架構用語）；Spatial Cruise｜空間巡航、Deep Ocean Computing｜深海計算（視覺系統名稱，保留）。

## 2. Architectural dimensions｜架構維度

| Dimension | Primary question | Key relationships |
|---|---|---|
| Spatial Extension｜空間延展 | How widely can services reach across physical spaces?｜服務能跨越多廣的物理空間？ | ORT ↔ distributed ART ↔ authorized cross-space services｜ORT、分散 ART、經授權跨空間服務 |
| Computational Depth｜深度計算 | Through which computing and runtime layers does intelligence operate?｜智能與計算運行於哪些層次？ | Cloud ↔ Edge ↔ ART ↔ physical execution｜雲端、邊緣、本地運行與實體執行 |
| Continuous Runtime｜持續運行 | Which services remain available under changing dependencies?｜依賴條件改變時哪些服務仍可運行？ | Local authority, validated fallback, synchronization, recovery｜本地權威、已驗證回退、同步與恢復 |

**Boundary｜邊界：** Spatial Extension 的「廣度」不以多層級描述；Computational Depth 的「深度」不等同視覺透視效果。跨場域服務需網路、權限、服務契約及實際部署支援。Cloud-only 場域仍屬受支援部署模式；不要求每個場域均有 ART。

## 3. Runtime topology｜Runtime 拓撲

```text
                ORT — System-level Runtime Architecture
                ORT —— 系統級運行架構
                             │
      Cross-space organization and service coordination
                  跨空間組織與服務協同
             ┌───────────────┼───────────────┐
             │               │               │
       Site A / ART     Site B / ART    Site C / Cloud Runtime
       場域 A / ART     場域 B / ART    場域 C / 雲端 Runtime
             │               │               │
       Edge (optional)  Edge (optional)  Cloud services
       可選邊緣計算      可選邊緣計算      雲端服務
             │               │               │
       Local devices     Local devices     Devices
       本地設備          本地設備          設備

Shared Runtime Intelligence & Observability
共用運行智能與可觀測性：Visualization / Analysis / Diagnostics
```

**EN**  
ORT is the system-level architecture, not an additional command authority over every ART. Each controlled resource retains one documented authoritative Runtime. ART serves its assigned home or school through its Hub. ORT Cloud Runtime is the separate cloud-side implementation. Edge intelligence supplies inference where deployed and does not automatically replace ART's state and command authority.

**ZH-TW**  
ORT 是系統級架構，不代表對每個 ART 額外建立一個指令權威。每項受控資源仍須保有明確的權威 Runtime。ART 透過 Hub 服務其所屬家庭或學校。ORT Cloud Runtime 是獨立的雲端實現。Edge 在部署條件下提供智能推理，不因此自動接管 ART 的狀態與指令權威。

## 4. Computing responsibilities｜計算職責

| Layer | Computing responsibilities | Boundaries |
|---|---|---|
| Cloud｜雲端 | Cross-site coordination, account and organization services, long-term analytics, AI services｜跨場域協同、帳號與組織服務、長期分析及 AI 服務 | Cloud dependency shall not be imposed on validated local functions｜已驗證本地功能不新增強制雲端依賴 |
| Edge｜邊緣 | Local inference, interpretation, sensor fusion where deployed｜本地推理、情境解讀及感測融合 | Advisory inputs must respect runtime authorization｜智能輸入須遵守 Runtime 授權 |
| ART｜本地運行 | Events, state, scenes, automation, scheduling, command routing, local service hosting｜事件、狀態、場景、自動化、排程、指令路由及本地服務 | Local authority and safe fallback remain explicit｜本地權威與安全回退須明確 |
| Devices｜設備 | Sensing, communication, physical execution｜感測、通訊與實體執行 | Device feedback is needed to confirm execution｜須以設備回饋確認執行 |

## 5. Visualization and observability｜視覺與可觀測性

**Spatial Cruise｜空間巡航**  
**EN:** Shows the spatial reach of ORT, the distribution and interconnection of ART deployments, and the scope of cross-space services.  
**ZH-TW：** 呈現 ORT 的空間延展範圍、各 ART 的分布與連接，以及跨空間服務所涵蓋的場域。

**Deep Ocean Computing｜深海計算**  
**EN:** Shows the computational depth of Cloud, Edge, and ART, including their respective processing activities and runtime dependencies.  
**ZH-TW：** 呈現 Cloud、Edge 與 ART 的計算深度，包括各層的處理活動與運行依賴關係。

**Shared Runtime Intelligence & Observability｜共用運行智能與可觀測性**  
**EN:** Visualization, analysis, health monitoring, event correlation, diagnostics, and replay support both views and the whole Runtime.  
**ZH-TW：** 可視化、分析、健康監測、事件關聯、診斷與歷史回放共同服務於兩個視角及整體 Runtime。

**Important distinction｜重要區分：** The 02D v1.1 Deep Ocean Computing visual engine is an existing read-only visualization proposal. This architecture addendum does not assert that a distributed computing engine has already been implemented.｜02D v1.1 的深海計算視覺引擎是既有唯讀視覺提案；本架構補充不宣稱分散式計算引擎已實作。

## 6. Exact amendment map｜原文件逐章修訂對照

| Source (confirmed) | Insert / revision proposal | Preservation |
|---|---|---|
| 01 A01-1 Chapter 6 §6.1 Purpose | Add the two architectural dimensions after the current purpose paragraph｜在目的段落後補入雙維度 | Preserve original functions and chapter numbering｜保留原功能及章節 |
| 01 A01-1 Chapter 6 §6.5 ORT and ART | Add distributed ART topology and cross-space service conditions｜補充分散 ART 拓撲及跨空間服務條件 | Keep system-level ORT, separate Cloud Runtime/ART codebases, one Hub's assigned site｜保留既有角色 |
| 02 Chapter 6 §6.2 Runtime Definition | Add spatial reach and computational depth to runtime description｜補入空間廣度及計算深度 | Preserve existing local-first behavior｜保留本地優先 |
| 02 Chapter 6 §6.7.1 ORT Cloud Path and ART Local Path | Clarify that cross-space services are proposed above current single-site command routes｜說明跨空間服務位於現行單場域控制路徑之上的候選能力 | Do not rewrite routing or claim cloud downlink validated｜不改現有路由、不宣稱已驗證 |
| 02A §2 Shared Model | Add site/art/runtime IDs and service authorization as future contract extensions｜將場域、ART、Runtime ID 與服務授權列為後續契約擴展 | One authoritative Runtime per controlled resource｜每項資源單一權威 |
| 02A §3 Deployment Modes | Document Cloud-only and Hub-local participation in cross-space services｜補充雲端及 Hub 部署的跨空間參與條件 | No implied automatic takeover｜不暗示自動接管 |
| 02A §15 Observability | Shared site/runtime/event provenance for both visual views｜雙視角共用場域、Runtime、事件證據來源 | Read-only, source quality and freshness｜唯讀與資料新鮮度 |
| 02D OAI-VIS-ENG-001 v1.1 | Draft v1.2 as additive dual-view specification｜擬定 v1.2 雙視角增量規格 | Preserve INT-001–008, ACC-001–016, six-card dashboard, API contracts, auth, feature switch｜保留全部原有保護條件 |

## 7. Candidate engineering requirements｜候選工程需求

- **EXT-001 / 空間拓撲：** Each visualized site must have a stable site identifier, deployment mode and runtime reference.｜每個可視場域須有穩定場域 ID、部署模式及 Runtime 參照。
- **EXT-002 / ART relation：** ART-to-ART relationships must be sourced from authorized topology or service contracts, not inferred from proximity.｜ART 間關係須依授權拓撲或服務契約，不得僅依畫面距離推斷。
- **DEP-001 / 計算層次：** Cloud, Edge and ART activity must be labeled by actual deployment and verified data.｜雲端、邊緣、ART 活動須依真實部署與可核對資料標示。
- **OBS-001 / 共用觀測：** Both views must use compatible site/runtime/event identifiers, timestamps, provenance, and freshness.｜雙視角共用可對照的 ID、時間戳、來源及新鮮度。
- **SAFE-001 / 權威與安全：** Visualization shall not execute commands or alter authoritative runtime state.｜視覺不得執行控制或改變權威 Runtime 狀態。
- **CONT-001 / 持續運行：** Loss of cross-space connectivity must not be represented as loss of all locally validated services.｜跨空間連線中斷不得被表示成全部已驗證本地服務失效。

## 8. Candidate acceptance cases｜候選驗收案例

1. Two ART sites and one Cloud-only site display distinct deployment modes without inventing ART at the Cloud-only site.｜兩個 ART 場域及一個純雲端場域正確顯示。
2. A cross-site service appears only with valid topology, authorization and connectivity evidence.｜跨場域服務具備拓撲、授權及連線證據才顯示可用。
3. Cloud unavailable: validated local ART functions remain shown as locally operating; remote services show unavailable/unknown according to evidence.｜雲端中斷時，本地已驗證功能與跨場域服務分別顯示。
4. Edge absent: no fabricated inference activity or layer.｜未部署 Edge 不得虛構推理活動。
5. Both views drill down to the same trace/event and show LIVE/REPLAY/DEMO/STALE/UNKNOWN appropriately.｜雙視角能對應同一事件，正確顯示資料品質。
6. Existing /ops/board six areas and INT-001–008 / ACC-001–016 remain unchanged and pass regression.｜原看板與既有驗收全部保留。

## 9. Decisions and evidence still required｜待決策與待驗證

- Whether *Spatial Extension* is the final English title; *Spatial Reach* remains an alternative.｜英文名稱待作者核准。
- Cross-site service contracts, authorization, topology discovery, and failure semantics are not verified by the reviewed source chapters.｜跨場域服務契約、授權、拓撲發現與故障語意尚待驗證。
- Cloud downlink, App feedback deduplication and reconnect state ordering remain open in 02 Chapter 6 §6.7.1.｜原文件三項待驗問題保持待驗。
- D01 and AT-13 in 02A remain unadopted/unexecuted.｜D01 未採用、AT-13 未執行。
- No source specification or production deployment is changed by this proposal.｜本提案不修改已採用規格或生產部署。

## 10. REVIEW.md summary｜審閱摘要

**Summary｜摘要：** Proposed integration of Spatial Extension and Computational Depth into OceanAI Runtime architecture.｜提出雙維度架構整合。  
**Completion｜完成度：** Source chapter mapping and candidate clauses completed; approval and implementation pending.｜已完成來源章節映射與候選條文，待核准與實作。  
**Quality｜品質：** EN/ZH-TW equivalence, role boundaries, read-only constraints, and provenance retained.｜維持雙語等值、角色邊界、唯讀及證據來源。  
**Problems｜問題：** Cross-space service contract and actual deployment validation incomplete.｜跨空間服務契約與部署驗證不足。  
**Inheritance｜繼承：** 01 v1.1, 02 v1.0, 02A v1.0, 02D v1.1 preserved.｜保留既有採用基準。  
**Next approval｜待核准：** Review this addendum before modifying any adopted chapter or issuing 02D v1.2.｜審閱後再修訂正式章節及 02D v1.2。

## Source references｜來源
- [MYBOOK-EDITORIAL cross-volume matrix](https://github.com/MasaWang/MYBOOK-EDITORIAL/blob/main/README.md)
- [01 Architecture Chapter 6](https://github.com/MasaWang/MYBOOK-EDITORIAL/blob/main/01-OceanAI系統架構規格書/A01-1%20OceanAI%20系統架構規格書%20v1.1/章節/chapter%206%20Runtime%20架構.md)
- [02 Engineering Chapter 6](https://github.com/MasaWang/MYBOOK-EDITORIAL/blob/main/02-OceanAI系統工程規格書/chapters/06_Runtime架構.md)
- [02A Runtime specification](https://github.com/MasaWang/MYBOOK-EDITORIAL/blob/main/02-OceanAI系統工程規格書/02A-OceanAI%20Runtime系統規格書/README.md)
- [02D visual specification](https://github.com/MasaWang/MYBOOK-EDITORIAL/blob/main/02-OceanAI系統工程規格書/02D-OceanAI深海計算運維與診斷視覺引擎工程規格書/README.md)
