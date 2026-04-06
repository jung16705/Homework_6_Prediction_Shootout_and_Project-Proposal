# Week 6 作業：空間預測對決（Prediction Shootout）+ 期末專案提案

## 作業概述

本作業分為兩部分：

- **Part A（60%）**：自選兩個不同特性的降雨事件，執行 Kriging vs Random Forest 的完整內插比較
- **Part B（40%）**：期末專案提案——北北基桃颱風淹水潛勢與避難決策分析系統

## 分析事件

| 事件 | 日期 | 類型 | 分析時間點 | 有效測站數 |
|------|------|------|-----------|-----------|
| 凱米颱風 | 2024-07-25 | 登陸型強颱 | 01:30 | 149 站 |
| 丹娜絲外圍環流 | 2025-07-07 | 外圍環流型 | 07:20 | 161 站 |

## 分析方法

四種空間內插方法在 1000m 解析度網格上比較：

1. **Nearest Neighbor**：最近鄰內插
2. **IDW**（power=2）：反距離加權
3. **Ordinary Kriging**：基於 Variogram 的地統計內插
4. **Random Forest**（n_estimators=200, min_samples_leaf=3）：機器學習內插

## 檔案結構

```
├── README.md                      # 本說明文件
├── AI_LOG.md                      # AI 使用日誌
├── proposal.md                    # 期末專案提案（Markdown 版）
├── Week6_Shootout.ipynb           # 完整分析 Notebook
│
├── 原始資料/
│   ├── rain_20240725.csv          # 凱米颱風 CoLife 雨量資料
│   └── rain_20250707.csv          # 丹娜絲 CoLife 雨量資料
│
├── 
│   ├── roi_map.png                # 分析範圍（花蓮＋宜蘭）
│   ├── variogram_comparison.png   # Variogram 模型比較（雙事件）
│   ├── comparison_kaemi.png       # 凱米：四種方法 2×2 比較圖
│   ├── comparison_danas.png       # 丹娜絲：四種方法 2×2 比較圖
│   ├── diff_kaemi.png             # 凱米：Kriging vs RF 差異圖
│   ├── diff_danas.png             # 丹娜絲：Kriging vs RF 差異圖
│   ├── sigma_kaemi.png            # 凱米：Kriging Sigma Map
│   └── sigma_danas.png            # 丹娜絲：Kriging Sigma Map
│
├── GeoTIFF/
│   ├── kriging_rainfall.tif       # Kriging 降雨內插結果（EPSG:3826）
│   ├── kriging_variance.tif       # Kriging variance（EPSG:3826）
│   └── rf_rainfall.tif            # Random Forest 內插結果（EPSG:3826）
│
└── 期末提案/
    └── 期末專案提案_北北基桃淹水潛勢分析.docx
```

> 注意：實際檔案名稱請依你的 Notebook 輸出為準，上方僅為參考結構。

## 技術規格

- **座標系統**：EPSG:3826（TWD97 TM2，公尺）
- **網格解析度**：1000m
- **分析範圍**：花蓮縣＋宜蘭縣（已排除離島）
- **GeoTIFF 注意**：寫入前已使用 `np.flipud()` 處理 y 軸翻轉

## 主要發現

### 分析範圍

![分析範圍](roi_map.png)

### A1｜Variogram 模型比較

![Variogram 比較](variogram_comparison.png)

| 參數 | 凱米 | 丹娜絲 | 說明 |
|------|------|--------|------|
| Sill (mm²) | 84,153 | 1,378 | 凱米變異為丹娜絲的 61 倍 |
| Range (km) | 200 | 200 | 皆達分析範圍上限 |
| Nugget (mm²) | 4,920 | 0 | 凱米存在微尺度變異 |
| 最佳模型 | Spherical (R²=0.915) | Spherical (R²=0.967) | 皆適用 Spherical |

### A2｜四種內插方法比較

**事件 1：凱米颱風**
![凱米 2×2](interp_comparison_kaemi.png)

**事件 2：丹娜絲外圍環流**
![丹娜絲 2×2](interp_comparison_danas.png)

### A2｜Kriging vs RF 差異圖

**事件 1：凱米颱風**
![凱米差異圖](diff_kaemi.png)

**事件 2：丹娜絲外圍環流**
![丹娜絲差異圖](diff_danas.png)

### A3｜不確定性分析（Sigma Map）

**事件 1：凱米颱風**（σ mean=132.89mm, max=254.81mm）
![凱米 Sigma](sigma_kaemi.png)

**事件 2：丹娜絲外圍環流**（σ mean=13.29mm, max=31.87mm）
![丹娜絲 Sigma](sigma_danas.png)

- 均勻型降雨（丹娜絲）的 Kriging 預測信心較高
- RF 無法提供理論不確定性，僅能用各樹標準差近似

## Part B：期末專案提案

詳見 [proposal.md](proposal.md)（[Word 版](期末專案提案_北北基桃淹水潛勢分析.docx)）

- **專案名稱**：北北基桃颱風淹水潛勢與避難決策分析系統
- **研究問題**：歷史颱風事件中，北北基桃哪些低窪區域最可能發生嚴重淹水？高風險區中的避難所是否安全，應優先撤離哪些區域？
- **分析方法**：Ordinary Kriging、Random Forest、Zonal Statistics、風險疊合分析、避難所安全評估
- **內插策略**：Kriging 與 RF 並用（根據 Week 6 經驗，Kriging 提供不確定性評估，RF 加入 DEM 特徵提升山區精度）
- **Gemini SDK**：撤離決策建議、Kriging vs RF 異常值解讀、區域風險摘要自動產生

### 組員

| 姓名 | 學號 | 角色 | 負責項目 |
|------|------|------|----------|
| 陳柏仲 | R14521811 | Spatial Architect + AI UX | Kriging / RF 內插、Zonal Stats、Folium 儀表板 |
| 呂昭永 | B12208005 | Data Captain | API 串接、資料清洗、DEM 前處理、避難所圖資整理、Gemini 整合 |

## 資料來源

- **CoLife 歷史資料庫**：[https://history.colife.org.tw/](https://history.colife.org.tw/)（中央氣象署雨量站）
- **DEM 數值高程模型**：[https://data.gov.tw/](https://data.gov.tw/)（國土測繪中心，20m 解析度）
- **避難所位置**：[https://data.gov.tw/](https://data.gov.tw/)（各縣市防災資訊）
- **淹水潛勢圖**：[https://dmap.ncdr.nat.gov.tw/](https://dmap.ncdr.nat.gov.tw/)（NCDR）
- **鄉鎮界 SHP**：內政部國土測繪中心 TOWN_MOI_1140318

## AI 使用日誌

詳見 [AI_LOG.md](AI_LOG.md)，記錄本作業中使用 AI 工具的完整歷程，包含：

- 期末提案撰寫協助
- 降雨事件選擇建議
- SHP 離島過濾與 Variogram 擬合除錯
- 分析討論文字撰寫
- GitHub 上傳準備

## 環境需求

```
numpy, pandas, matplotlib, scipy, scikit-learn
pyproj, pykrige, geopandas, rasterio, shapely
```
