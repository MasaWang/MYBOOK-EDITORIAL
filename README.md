# MYBOOK｜OceanAI / Artibird 文件庫

本庫收錄 OceanAI / Artibird 相關文件,各自獨立成資料夾。以下依**文件層級**排列：架構 → 工程 → 產品 → 書稿。

## 核心命名（固定）

| 名稱 | 定位 |
|------|------|
| **OceanAI** | **系統名** — 系統級智慧架構、Runtime、雲端／邊緣、系統規格書 |
| **Artibird** | **硬體產品名** — Gate、Hub、Sync、Switch 等實體產品與產品規格書 |

- 系統規格書歸 **OceanAI**；Artibird **沒有**系統規格書，僅有產品規格書。
- 工程規格書標題若出現「OceanAI / Artibird」，表示系統如何整合 Artibird **硬體產品**，不是把 Artibird 當成另一套系統名。

## 📂 文件總覽

### 架構層

| 文件 | 說明 | 入口 |
|------|------|------|
| **01-OceanAI系統架構規格書** | 系統架構、Runtime 與治理規格書 v1.1,架構層,中英對照 | [01-OceanAI系統架構規格書/README.md](01-OceanAI系統架構規格書/README.md) |

### 工程層

| 文件 | 說明 | 入口 |
|------|------|------|
| **02-OceanAI系統工程規格書** | 系統工程規格書 v1.0，19 章。其下 02A–02H 是 Runtime、雲端共用服務、時間、視覺引擎、智能系統架構、雲端運行、運行智能體與研究計劃，不取代 v1.0 | [02-OceanAI系統工程規格書/README.md](02-OceanAI系統工程規格書/README.md) |

### 產品層（Artibird｜僅產品規格書）

| 文件 | 說明 | 入口 |
|------|------|------|
| **03-Artibird產品工程規格書** | Artibird 全系列產品工程規格書（Gate–Vision）。另有 Hub 系列、Gate 與 Sync 工程審閱草案 v0.1 | [03-Artibird產品工程規格書/README.md](03-Artibird產品工程規格書/README.md) |
| **04-Artibird產品商業規格書** | Artibird 全系列產品商業規格書（Gate–Vision）。另有 Hub 系列商業審閱草案 v2.0 與彙整稿 v2.3 | [04-Artibird產品商業規格書/README.md](04-Artibird產品商業規格書/README.md) |
| **05-Artibird產品型錄** | Artibird 產品型錄 v1.0,產品層與應用組合,中英對照 | [05-Artibird產品型錄/README.md](05-Artibird產品型錄/README.md) |
| **06-Artibird SKU與型號命名規範** | SKU 結構、型號命名與治理規範 v1.0,中英對照 | [06-Artibird SKU與型號命名規範/README.md](06-Artibird%20SKU與型號命名規範/README.md) |

### 書稿

| 文件 | 說明 | 入口 |
|------|------|------|
| **07-OceanAI系統架構** | 《OceanAI 系統架構》敘事書稿（書稿版 + 新書稿版），中英對照 | [07-OceanAI系統架構/README.md](07-OceanAI系統架構/README.md) |
| **08-OceanAI系統** | 《OceanAI 系統》工程敘事整合版《讓空間協同為一 / Make spaces work as one》 | [08-OceanAI系統/README.md](08-OceanAI系統/README.md) |
| **09-書稿-OceanAI:智慧之海-IP** | 《OceanAI：智慧之海》英中書稿，六部 24 章，後審候選 | [新版全書目錄](./09-%E6%9B%B8%E7%A8%BF-OceanAI%3A%E6%99%BA%E6%85%A7%E4%B9%8B%E6%B5%B7-IP/README_%E5%85%A8%E6%9B%B8%E5%BE%8C%E5%AF%A9%E5%80%99%E9%81%B8_2026-12-16.md) |

## 跨冊文件關係矩陣

文件金字塔（規格由上而下約束；書稿不反向約束規格）：

```
L1  架構規格    01-OceanAI系統架構規格書 v1.1
L2  工程規格    02-OceanAI系統工程規格書 v1.0，其下 02A–02H
L3  產品規格    Artibird 產品工程／商業規格書、型錄、SKU 規範（無 Artibird 系統規格書）
L4  敘事書稿    07-OceanAI系統架構、08-OceanAI系統、09-書稿-OceanAI:智慧之海-IP
```

**文件線分工**

| 名稱 | 定位 | 系統規格書 | 產品規格書 |
|------|------|-----------|-----------|
| **OceanAI** | 系統名 | 架構規格書 v1.1、工程規格書 v1.0 | — |
| **Artibird** | 硬體產品名 | **無** | 產品工程規格書、產品商業規格書、型錄、SKU 規範 |

> 工程規格書正式標題含「OceanAI / Artibird」，表示**OceanAI 系統如何整合 Artibird 硬體產品**；該冊仍屬 OceanAI 系統工程規格，Artibird 不是系統名。

| 資料夾 | 正式名稱 | 層級 | 類型 | 版本 | 上游依賴 | 下游／關聯 | 用途 |
|--------|----------|------|------|------|----------|------------|------|
| [01-OceanAI系統架構規格書](01-OceanAI系統架構規格書/README.md) | OceanAI 系統架構規格書 | L1 架構 | 規格書 | v1.1 | — | L2 工程規格、L3 產品規格 | 架構原則、模型、治理、驗證框架 |
| [02-OceanAI系統工程規格書](02-OceanAI系統工程規格書/README.md) | OceanAI 系統工程規格書（正式標題含 Artibird 整合語意） | L2 工程 · 一級 | 規格書 | v1.0 | L1 v1.1 | L3 產品工程規格、02A–02H | 系統—產品整合、Runtime、設備模型、測試 |
| [03-Artibird產品工程規格書](03-Artibird產品工程規格書/README.md) | Artibird 產品工程規格書 | L3 產品 | 規格書 | 各產品 v1.0；Hub 系列、Gate 與 Sync 草案 v0.1 | L1、L2 | 型錄、商業規格 | 單品硬體／韌體／連接／測試。三份草案不取代 A01 |
| [04-Artibird產品商業規格書](04-Artibird產品商業規格書/README.md) | Artibird 產品商業規格書 | L3 產品 | 規格書 | 各產品 v1.0；Hub 系列草案 v2.0、v2.3 | L2、L3 工程 | 型錄、對外文案 | 面向客戶語言（受宣稱邊界約束）。v2.3 不取代 v1.0-Final 或 v2.0 |
| [05-Artibird產品型錄](05-Artibird產品型錄/README.md) | Artibird 產品型錄 | L3 產品 | 型錄 | v1.0 | L3 工程／商業 | 銷售、渠道 | 產品組合與應用場景 |
| [06-Artibird SKU與型號命名規範](06-Artibird%20SKU與型號命名規範/README.md) | SKU 與型號命名規範 | L3 產品 | 治理 | v1.0 | L3 工程規格 | 全產品線 | SKU／型號命名治理 |
| [07-OceanAI系統架構](07-OceanAI系統架構/README.md) | OceanAI 系統架構 | L4 書稿 | 敘事章節 | 書稿版＋新書稿版 | L1 概念同源 | [08-OceanAI系統](08-OceanAI系統/README.md) 整合單檔 | 架構敘事書稿；**不是規格書** |
| [08-OceanAI系統](08-OceanAI系統/README.md) | OceanAI 系統（讓空間協同為一） | L4 書稿 | 敘事整合 | Prose | L1/L2 概念同源 | 書稿版章節 | 對外白皮書／工程敘事單檔 |
| [09-書稿-OceanAI:智慧之海-IP](./09-%E6%9B%B8%E7%A8%BF-OceanAI%3A%E6%99%BA%E6%85%A7%E4%B9%8B%E6%B5%B7-IP/README_%E5%85%A8%E6%9B%B8%E5%BE%8C%E5%AF%A9%E5%80%99%E9%81%B8_2026-12-16.md) | OceanAI: Ocean of Intelligence｜《智慧之海》 | L4 書稿 | 哲學專書 | 24 章後審候選 | OceanAI 思想脈絡 | — | 智慧架構哲學；不替代 L1–L3 規格 |

**易混淆對照（勿合併）**

| A | B | 關係 |
|---|---|------|
| 01-OceanAI系統架構規格書 | 07-OceanAI系統架構 | 規格 v1.1 ≠ 敘事書稿 |
| 02-OceanAI系統工程規格書 | 08-OceanAI系統 | 工程規格 v1.0 ≠ 敘事整合版 |
| 01-OceanAI系統架構規格書 v1.1 | 02-OceanAI系統工程規格書 v1.0 | 架構層在上；工程層展開整合與 Runtime |
| Artibird | 系統規格書 | **Artibird 無系統規格書**；僅產品規格書 |

## 結構說明

- 每份文件都拆分為易讀的章節 Markdown,並各自附章節目錄 `README.md`。
- 各資料夾同時保留 `完整版.md`(單一大檔)與原始 `.docx` 來源。
