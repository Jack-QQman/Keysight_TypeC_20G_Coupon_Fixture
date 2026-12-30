# Keysight Type-C 20 Gbps High-Impedance Tap Coupon Fixture

針對 **DisplayPort 2.1 UHBR20（20 Gbps/lane）** 與 **USB4 Gen3（20 Gbps/lane）** 實體層除錯所規劃的自製 Type-C Pass-through 量測治具（Coupon Fixture），目標是在 **Source ↔ Sink 實際連線進行 Link Training 的案發現場**，搭配現有 **Keysight MX0025A（25 GHz）＋ MX0105A（21 GHz 差動 SMA）** 主動探棒系統，以最低干擾擷取高速波形與 Sideband 觸發訊號。

> **目前階段**：架構定案與 3D 概念設計完成（`v0.2`），待開立獨立 KiCad 10 專案進行原理圖與 6 層 PCB Layout。  
> **既有參考原型**：本設計沿用 [Jack-QQman/PCB_DPC_Fixture](https://github.com/Jack-QQman/PCB_DPC_Fixture) 內已完成實板驗證的 `04_Direct_Board`（`B04 R2P Thru` 公對母直通板）連接器 Footprint 與 6 層 1.6 mm 疊構規格。

---

## 目錄結構

```text
.
├── README.md                                  # 專案總覽與快速導覽
├── docs/
│   └── 設計討論與架構評估_v0.1.md              # 完整工程討論紀錄、阻抗計算、料表選型與避坑清單
├── 3d_concept/
│   ├── typec_coupon_3d_v0.1.html              # 互動 3D（v0.1）：路線 A vs 路線 B 接法對比（瀏覽器直開）
│   └── route_b_4lane_3d_concept_v0.2.html     # 互動 3D（v0.2）：B04 改版 4 對全拉 8-SMA 後掠雙翼概念
└── reference/
    ├── 01_LeCroy_TF-USB-C-HS_Coupon.png       # 參考對標：Teledyne LeCroy USB-C / USB4 Coupon
    ├── 02_Keysight_MX0025A_25GHz_Amp.png      # 現有儀器：Keysight MX0025A 25 GHz 探棒放大器
    └── 03_Keysight_MX0105A_21GHz_SMA_Head.png # 現有儀器：Keysight MX0105A 21 GHz 差動 SMA 探頭
```

> **說明**：`PCB_DPC_Fixture/` 本機參考目錄（245 MB）已列於 `.gitignore` 排除，避免重複上傳大型檔案，原始資料請直接參考 [Jack-QQman/PCB_DPC_Fixture](https://github.com/Jack-QQman/PCB_DPC_Fixture)。

---

## 參考設備與對標治具

| LeCroy `TF-USB-C-HS` 對標治具 | Keysight `MX0025A` 25 GHz 放大器 | Keysight `MX0105A` 21 GHz SMA 探頭 |
| :---: | :---: | :---: |
| ![LeCroy Coupon](reference/01_LeCroy_TF-USB-C-HS_Coupon.png) | ![MX0025A](reference/02_Keysight_MX0025A_25GHz_Amp.png) | ![MX0105A](reference/03_Keysight_MX0105A_21GHz_SMA_Head.png) |

---

## 核心定案規格摘要（路線 B｜4 對全拉）

| 項目 | 設計決策 | 工程理由 |
| :--- | :--- | :--- |
| **原型繼承** | 基於 `04_Direct_Board`（一公一母直通） | 單對公母轉接避免雙母座造成雙 E-Marker 衝突；已驗證 `CM010` 公頭 + `UJ40` 母座 |
| **疊構沿用** | 既有 **6 層 1.6 mm** 全通孔疊構 | 外層 `L1/L6` 已有 `85 Ω (5.3/5.0/5 mil)` 與 `50 Ω (5.3/6.5 mil)` 參數；1.6 mm 直配標準 Edge-Launch SMA |
| **監看通道數** | **4 對全拉（8 顆 Edge-Launch SMA）** | 一次涵蓋 DP UHBR20 全 4 Lane 或 USB4 雙向全通道 |
| **取樣拓撲** | 0201 Flip-Chip $R_{\text{tap}}$ + 0201 100 nF 寬頻隔直電容 | 零 Stub 緊貼主線；電容放於 $R_{\text{tap}}$ 之後保護 Rx Detect；支援 `200 Ω` (−14.7 dB) / `450–500 Ω` (−20.4 dB) 替換實測 |
| **4-Lane 公平性修正** | **`L3 / L4` 鏡像對稱全等長**（見討論紀錄第四節） | 利用 6 層板 `L1-L2-L3` 與 `L6-L5-L4` 上下鏡像對稱，讓 8 條取樣線結構、過孔 Stub（31 GHz）與線長 100% 物理全同 |
| **機構保護** | 後掠雙翼 + 北端公頭前凸 12 mm + 四角 M3 銅柱 | 筆電/EVB 插拔零機殼干涉，並由銅柱承重保護 DUT 母座 |

---

## 互動 3D 概念檔使用方式

下載或 Clone 本專案後，直接以 Chrome / Safari / Edge 開啟下列檔案即可 360° 互動操作（支援淺色 / 深色主題切換與 `v0.1` / `v0.2` Release Note 檢視）：

- `3d_concept/typec_coupon_3d_v0.1.html`：路線 A（`MX0100A` 直焊）與路線 B（電阻 Tap + `MX0105A`）結構對比
- `3d_concept/route_b_4lane_3d_concept_v0.2.html`：基於 `04_Direct_Board` 改版的 4 對全拉 8-SMA 後掠雙翼 3D 概念與 6 層疊構爆炸檢視

---

## 後續實作里程碑

- [x] 現況問題根因分析（雙 Wilder DPC + SMA-Tee + MX0105A 阻抗失配與 Stub）
- [x] 路線 A vs 路線 B 頻域阻抗與 SNR 評估
- [x] 盤點 `PCB_DPC_Fixture` (`04_Direct_Board`) 與 6 層 1.6 mm 疊構相容性
- [x] 互動 3D 概念設計（`v0.1` 雙路線對比、`v0.2` 4 對全拉後掠雙翼）與 `L3/L4` 鏡像等長修正分析
- [ ] （可選）`v0.3` 互動 3D 更新：呈現 `L3/L4` 上下鏡像 8 條全等長佈局
- [ ] 建立獨立 KiCad 10 專案，鎖定 SMA 型號並完成原理圖改造
- [ ] 6 層 PCB Layout（85 Ω 主線 + 零 Stub $R_{\text{tap}}$ + Anti-pad + 8 條全等長 50 Ω 穿線 + VNA 校準線）
- [ ] SI / DRC / DFM 檢查、Gerber / BOM 輸出與打樣量測驗證
