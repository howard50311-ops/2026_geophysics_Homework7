# HW7 中英對照

## 8-2

**English:** Given the following data for a gravity station:

**中文：** 給定以下某重力測站的資料：

| English | 中文 |
| --- | --- |
| Latitude: 48.1195° N | 緯度：北緯 48.1195° |
| Longitude: 12.1878° E | 經度：東經 12.1878° |
| Elevation: 487.9 m | 高程：487.9 m |
| Observed gravity: 980,717.39 mGal. | 觀測重力：980,717.39 mGal。 |

**a) English:** Calculate the: i) theoretical gravity; ii) free air correction; iii) Bouguer correction; iv) free air gravity anomaly; and v) Bouguer gravity anomaly.

**a) 中文：** 計算：i) 理論重力；ii) 自由空氣修正；iii) 布格修正；iv) 自由空氣重力異常；以及 v) 布格重力異常。

**b) English:** Suppose that the gravity station in (a) had exactly the same latitude, longitude and observed gravity, but it was located on the surface of the ocean, over a water depth of 487.9 m. Recompute the free-air and Bouguer gravity anomalies.

**b) 中文：** 假設 (a) 中的重力測站具有完全相同的緯度、經度和觀測重力，但其位於海洋表面，且下方水深為 487.9 m。重新計算自由空氣重力異常和布格重力異常。

---

## 作業內容說明：需要用到的知識

### 1. 本題在做什麼

題目給定一個重力測站的緯度、經度、高程與觀測重力，要求逐步進行重力資料改正（gravity reduction），最後得到：

1. **理論重力（theoretical / normal gravity）**
2. **自由空氣修正（free-air correction）**
3. **布格修正（Bouguer correction）**
4. **自由空氣重力異常（free-air gravity anomaly）**
5. **布格重力異常（Bouguer gravity anomaly）**

第 (b) 部分再把同一個測站換到海洋表面、水深 487.9 m 的情境，重新計算自由空氣與布格重力異常，用意是比較陸地與海洋情境下修正項（特別是密度差與高程為零）的差異。

### 2. 需要用到的知識與公式

#### (1) 單位與基本概念

- 重力單位常用 **mGal（毫伽）**：1 Gal = 1 cm/s²，1 mGal = 10⁻⁵ m/s²。
- 地表正常重力約為 980,000 mGal，題目給定的觀測重力 980,717.39 mGal 屬於這個量級。
- 需區分「觀測重力」與「扣除已知效應後剩下的重力異常（gravity anomaly）」。

#### (2) 理論重力：正常重力公式（normal gravity）

- 理論重力主要由**緯度**決定，反映地球橢球形狀與自轉離心力的影響。
- 常用的國際公式（Somigliana 公式／IGF1980 形式）為概念上：

  γ(φ) = γe × (1 + k sin²φ) / √(1 − e² sin²φ)

  或近似寫作 γ ≈ 978032.7 × [1 + 0.0053024 sin²φ − 0.0000059 sin²(2φ)] mGal，其中 φ 為緯度。
- **注意：** 不同課本採用的常數可能略有差異，計算時應寫明採用哪一個公式。
- **經度通常不直接進入理論重力公式**（假設地球為旋轉橢球體時，正常重力只隨緯度變化），經度在本題中主要是標示測站位置。

#### (3) 自由空氣修正（free-air correction, FAC）

- 測站高程愈高，距地心愈遠，重力愈小；自由空氣修正就是把觀測重力改正到共同的基準面（通常是海平面）。
- 假設測站與基準面之間是空氣（無質量），近似梯度約為 −0.3086 mGal/m，因此：

  FAC ≈ +0.3086 × h（h 為高程，單位 m，結果為 mGal）

- 本題 (a) 中 h = 487.9 m，故 FAC 約為 +150.6 mGal。

#### (4) 布格修正（Bouguer correction）

- 測站與基準面之間的**岩石薄板（slab）**會對測站產生向下的引力，使觀測重力偏大，布格修正要移除這一層岩石的效應。
- 採用無限大薄板近似，公式為：

  BC = 2πGρh，實用形式約為 BC ≈ 0.04193 × ρ × h

  其中 ρ 為岩石密度（g/cm³），h 為高程（m），BC 單位為 mGal。
- 常用的地殼岩石密度假設約為 **ρ = 2.67 g/cm³**（2670 kg/m³），但試題或課本若另有規定，應依其規定。
- 本題 (a) 中布格修正約為 0.04193 × 2.67 × 487.9 mGal。

#### (5) 重力異常的計算流程與正負號

- 自由空氣重力異常：

  ΔgFA = gobs − γ + FAC

- 布格重力異常：

  ΔgB = gobs − γ + FAC − BC = ΔgFA − BC

- 也就是說，布格異常等於在自由空氣異常的基礎上，再扣除測站下方岩石薄板的引力。

#### (6) 海洋情境（第 b 部分）的差異

- 測站位於**海洋表面（相當於基準面）**，高程 h = 0，所以自由空氣修正為 0，ΔgFA = gobs − γ。
- 下方 487.9 m 是**海水層**而非岩石層，密度約為 **ρwater ≈ 1.03 g/cm³**（1030 kg/m³），與陸地的岩石密度 2.67 g/cm³ 不同。
- 海洋布格修正的正負號與密度取法，依課本對「移除水層」或「以岩石取代水層」的定義而定，是本題最容易出錯的地方，計算前應先確認課程講義的約定。

#### (7) 本題不需要（或資料不足）的修正

- **地形修正（terrain correction）**：需要測站周圍地形資料，題目未給，通常假設為零或忽略。
- **潮汐修正、漂移修正、Eötvös 修正（移動測站）**：也未給資料，不在本題計算範圍內，可視為已包含在觀測值中或忽略。

### 3. 解題步驟總整理

| 步驟 | 項目 | 需要的資料 |
| --- | --- | --- |
| i | 理論重力 γ | 緯度 φ |
| ii | 自由空氣修正 FAC | 高程 h |
| iii | 布格修正 BC | 高程 h、岩石密度 ρ |
| iv | 自由空氣重力異常 ΔgFA | 觀測重力、γ、FAC |
| v | 布格重力異常 ΔgB | ΔgFA、BC |
| b | 海洋情境重算 | 海面（FAC = 0）、水深、海水密度 |
