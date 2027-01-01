# ASTM B843 / ISO 15589-1 / EN 12496 Buried Pipeline, Well Casing & Soil Resistivity Magnesium Sacrificial Anode Bed Sizing Calculator

[![Live Engineering Calculator](https://img.shields.io/badge/Live_Calculator-ASTM_B843_%26_ISO_15589--1-0369a1)](https://dongdongddd2.github.io/astm-b843-magnesium-anode-calculator/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Space-0f172a)](https://cathpro-astm-b843-magnesium-calculator.hf.space/)
[![Open Dataset](https://img.shields.io/badge/Open_Dataset-58_Magnesium_SKUs_JSON-0284c7)](./astm_b843_magnesium_skus.json)
[![Direct Foundry RFQ](https://img.shields.io/badge/WhatsApp_Foundry_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890)

**Ordering a prepackaged 32D5 for a buried pipeline?** CathPro supplies the factory-filled M1C anode with a copper lead and backfill as `PKG-HP-32D5`. The bare casting is `HP-32D5`. The nominal filled bag measures Ø203 × 711 mm. See the [model table](https://www.cathprocp.com/models/hp-32d5-magnesium-anode.html#mdl-dimensions) and [factory process, packing calculator and quotation request](https://dongdongddd2.github.io/astm-b843-m1c-az63b-9d3-17d3-32d5-48d5-prepackaged-magnesium-calculator/).

Zero-dependency, browser-native onshore cathodic protection (CP) groundbed sizing calculator and open 58-SKU specification dataset comparing **ASTM B843 M1C High-Potential (`-1.72 V` vs CSE)** and **ASTM B843 AZ63B / H1C Standard-Potential (`-1.52 V` vs CSE)** magnesium sacrificial anodes for **buried oil, gas & water transmission pipelines, urban gas distribution networks, storage tank exterior soil rings, and well casings**.

- **Live Web Calculator (GitHub Pages)**: <https://dongdongddd2.github.io/astm-b843-magnesium-anode-calculator/>
- **Static App Mirror (Hugging Face Space)**: <https://cathpro-astm-b843-magnesium-calculator.hf.space/>
- **Machine-Readable 58-SKU Dataset**: [`./astm_b843_magnesium_skus.json`](./astm_b843_magnesium_skus.json)
- **Unlocked Engineering Excel Workbook**: [`./CathPro_ASTM_B843_Buried_Pipeline_Magnesium_Anode_Sizing_2026.xlsx`](./CathPro_ASTM_B843_Buried_Pipeline_Magnesium_Anode_Sizing_2026.xlsx)
- **Foundry Engineering & Specifications**: <https://www.cathprocp.com/magnesium-anode-manufacturer-china.html>

---

## 1. Governing Engineering Equations (ASTM B843, ISO 15589-1, Dwight & Sunde)

### 1.1 Coated Pipeline Surface Area, Current Demand & Total Charge Demand

For a buried pipeline of outer diameter $\text{OD}$ ($\text{m}$) and protected length $L$ ($\text{m}$) over design life $t_f$ ($\text{years}$):

$$A = \pi \cdot \text{OD} \cdot L \quad (\text{m}^2)$$

$$I_{\text{req,mean}} = A \cdot f_{cm} \cdot i_{\text{bare}}, \qquad I_{\text{req,EOL}} = A \cdot f_{cf} \cdot i_{\text{bare}} \quad (\text{A})$$

$$Q_{\text{total}} = \frac{I_{\text{req,mean}} \cdot t_f \cdot 8760}{1000} \quad (\text{kAh})$$

where $f_{cm}$ and $f_{cf}$ are the mean and end-of-life coating breakdown factors (per **ISO 15589-1**), and $i_{\text{bare}}$ is the bare-steel soil current density ($10\text{ to }25\;\text{mA/m}^2$ typical in aerated/anaerobic soils).

### 1.2 Single Prepackaged Anode Resistance (H.B. Dwight, 1936 + 75/20/5 Chemical Backfill)

Prepackaged magnesium anodes (`HP 9D3`, `HP 17D3`, `HP 20D2`, `HP 32D3`, `HP 32D5`, `HP 48D5`, `HP 60 lb 4x4x60`, `AZ63B 17D3`, `AZ63B 32D5`) are factory-packed in permeable cotton bags filled with **75% hydrated gypsum ($\text{CaSO}_4\cdot 2\text{H}_2\text{O}$) + 20% Wyoming bentonite + 5% anhydrous sodium sulfate ($\text{Na}_2\text{SO}_4$)** ($\rho_{\text{bf}} \approx 50\;\Omega\cdot\text{cm} = 0.50\;\Omega\cdot\text{m}$ when wetted).

Given compacted backfill column diameter $d_c$ ($\text{m}$), active backfill column length $L_c$ ($\text{m}$), bare ingot equivalent diameter $d_a$ ($\text{m}$), ingot length $L_a$ ($\text{m}$), and Wenner 4-pin native soil resistivity $\rho$ ($\Omega\cdot\text{m} = \rho_{\Omega\cdot\text{cm}} / 100$):

1. **Internal Backfill Annulus Resistance**:
   $$R_{\text{int}} = \frac{\rho_{\text{bf}}}{2 \pi L_a} \ln\!\left(\frac{d_c}{d_a}\right)$$
2. **Vertical Borehole Anode-to-Earth Resistance (H.B. Dwight, 1936)**:
   $$R_v = \frac{\rho}{2 \pi L_c} \left[ \ln\!\left(\frac{8 L_c}{d_c}\right) - 1 \right] + R_{\text{int}}$$
3. **Horizontal Trench Anode-to-Earth Resistance at Burial Depth $h$ ($\text{m}$) (Exact Dwight/Sunde Image Integral)**:
   $$R_h = \frac{\rho}{2 \pi L_c} \left[ \ln\!\left(\frac{2 L_c + \sqrt{4 L_c^2 + d_c^2}}{d_c}\right) + \frac{d_c - \sqrt{4 L_c^2 + d_c^2}}{2 L_c} + \ln\!\left(\frac{L_c + \sqrt{L_c^2 + 4 h^2}}{2 h}\right) + \frac{2 h - \sqrt{L_c^2 + 4 h^2}}{L_c} \right] + R_{\text{int}}$$

### 1.3 E.D. Sunde Parallel Multi-Anode Bank Crowding Resistance & Cable Loop

When $N_b \ge 2$ vertical prepackaged anodes are grouped in a distributed groundbed bank at center-to-center spacing $S$ ($\text{m}$), mutual potential crowding increases bank resistance per **E.D. Sunde (1949)** / **AMPP SP0169**:

$$R_N = \frac{\rho}{2 \pi N_b L_c} \left[ \ln\!\left(\frac{8 L_c}{d_c}\right) - 1 + \frac{2 L_c}{S} \ln(0.656 \, N_b) \right] + \frac{R_{\text{int}}}{N_b}$$

Adding individual copper lead wire resistance $R_{\text{lead}}$ and shared header cable resistance $R_{\text{hdr}}$:

$$R_{\text{bank}} = R_N + \frac{R_{\text{lead}}}{N_b} + R_{\text{hdr}}, \qquad R_{a,\text{eff}} = N_b \cdot R_{\text{bank}}$$

### 1.4 Net Driving Voltage, M1C vs AZ63B Soil Window, Actual Life & Dual Governing Count

| Alloy Grade (ASTM B843) | Open-Circuit Potential vs $\text{Cu/CuSO}_4$ (CSE) | Driving $\Delta E$ (Aerobic $-0.85\;\text{V}$) | Driving $\Delta E$ (Anaerobic SRB $-0.95\;\text{V}$) | Recommended Soil Resistivity $\rho$ |
| :--- | :---: | :---: | :---: | :--- |
| **M1C High-Potential (HP Mg-Mn)** | $-1.72\;\text{V}$ | **$0.87\;\text{V}$** | **$0.77\;\text{V}$** | $1,500\text{ to }10,000+\;\Omega\cdot\text{cm}$ (Warning $< 800\;\Omega\cdot\text{cm}$: $<-1.20\;\text{V}$ IR-free coating disbondment risk) |
| **AZ63B / H1C Standard (Mg-6Al-3Zn)** | $-1.52\;\text{V}$ | **$0.67\;\text{V}$** | **$0.57\;\text{V}$** | $500\text{ to }3,500\;\Omega\cdot\text{cm}$ (Warning $> 3,500\;\Omega\cdot\text{cm}$: insufficient driving voltage) |

- **Single-Anode Soil-Driven Current Output**:
  $$I_a = \frac{|E_c - E_a|}{R_{a,\text{eff}}} \quad (\text{A}) \qquad \big[I_{a,\text{mA}} = 1000 \cdot I_a\big]$$
- **Actual Anode Service Life at Soil-Driven Output**:
  $$t_{\text{actual}} = \frac{u \cdot Q_{\text{unit}} \cdot 1000}{I_a \cdot 8760} \quad (\text{years})$$
- **Dual Governing Anode Quantity & Distributed Pipeline Spacing**:
  $$N_{\text{charge}} = \left\lceil \frac{Q_{\text{total}}}{u \cdot Q_{\text{unit}}} \right\rceil, \qquad N_{\text{current}} = \left\lceil \frac{I_{\text{req,EOL}}}{I_a} \right\rceil, \qquad \mathbf{N_{\text{gov}} = \max\!\big(N_{\text{charge}},\; N_{\text{current}}\big)}$$

  $$N_{\text{beds}} = \left\lceil \frac{N_{\text{gov}}}{N_b} \right\rceil, \qquad N_{\text{installed}} = N_{\text{beds}} \cdot N_b, \qquad S_{\text{pipeline}} = \frac{L}{N_{\text{beds}}}$$

---

## 2. Worked 25-Year 24-Inch Transmission Pipeline Groundbed Example

- **Pipeline**: $24\text{-in}$ ($\text{OD} = 0.6096\;\text{m}$), $L = 10,000\;\text{m}$ ($10\;\text{km}$) $\Rightarrow A = 19,151.1\;\text{m}^2$
- **Coating & Demand**: 3LPE ($f_{cm} = 1.2\%$, $f_{cf} = 2.0\%$), $i_{\text{bare}} = 15\;\text{mA/m}^2$, $t_f = 25\;\text{yr}$
  - $I_{\text{req,mean}} = 19,151.1 \times 0.012 \times 0.015 = \mathbf{3.447\;\text{A}}$
  - $I_{\text{req,EOL}} = 19,151.1 \times 0.020 \times 0.015 = \mathbf{5.745\;\text{A}}$
  - $Q_{\text{total}} = 3.447 \times 25 \times 8.760 = \mathbf{754.94\;\text{kAh}}$
- **Soil & Groundbed**: $\rho = 2,800\;\Omega\cdot\text{cm}$ ($28\;\Omega\cdot\text{m}$), $E_c = -0.85\;\text{V vs CSE}$, Vertical banks of $N_b = 2$ anodes at $S = 3.0\;\text{m}$, $3.0\;\text{m}$ `#12 AWG` lead + $8.0\;\text{m}$ `10 mm²` header cable, $u = 0.85$:

The calculator uses abbreviated references for the assemblies in this example. Use the [packaged order codes](https://www.cathprocp.com/prepackaged-magnesium-anodes.html#hp-32d5) for listed configurations. For an unlisted configuration such as AZ63B-32D5, send a drawing to check availability and request a quote. Weights and crate counts below are planning assumptions. Bag totals exclude the export crates.

| Calculator reference | Alloy & Supply Form | Dimensions (Body / Bag $\text{mm}$) | Example unit gross ($\text{kg}$) | Unit Cap. ($\text{kAh}$) | $R_{a,\text{eff}}$ ($\Omega$) | $I_a$ ($\text{mA}$) | $N_{\text{charge}}$ / $N_{\text{current}}$ | **Installed Qty ($N_b=2$)** | **Example bag total ($\text{kg}$)** |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`HP-32D5`** | M1C Prepackaged Bag | $140\times 127\times 521$ / $\varnothing 203\times 711$ | $33.6$ | $15.95$ | $15.52$ | $56.1$ | $56$ / $103$ | **104 pcs** ($52$ beds @ $192\;\text{m}$) | **3,494.4 kg** ($3$ crates) |
| **`HP-32D3`** | M1C Slim Long Bag | $89\times 95\times 1149$ / $\varnothing 165\times 1346$ | $33.6$ | $15.95$ | $11.40$ | $76.3$ | $56$ / $76$ | **76 pcs** ($38$ beds @ $263\;\text{m}$) | **2,553.6 kg** ($2$ crates) |
| **`HP-48D5`** | M1C Heavy Bag | $140\times 146\times 787$ / $\varnothing 203\times 965$ | $45.0$ | $23.98$ | $13.06$ | $66.6$ | $38$ / $87$ | **88 pcs** ($44$ beds @ $227\;\text{m}$) | **3,960.0 kg** ($3$ crates) |
| **`HP-60-4X4X60`** | M1C Long Arid Bag | $102\times 102\times 1524$ / $\varnothing 178\times 1626$ | $56.0$ | $29.92$ | $9.89$ | $87.9$ | $30$ / $66$ | **66 pcs** ($33$ beds @ $303\;\text{m}$) | **3,696.0 kg** ($3$ crates) |
| **`AZ63B-32D5`** | AZ63B Standard Bag | $140\times 146\times 470$ / $\varnothing 203\times 711$ | $33.6$ | $15.95$ | $15.51$ | $43.2$ | $56$ / $134$ | **134 pcs** ($67$ beds @ $149\;\text{m}$) | **4,502.4 kg** ($4$ crates) |

**Engineering Takeaway**: At $\rho = 2,800\;\Omega\cdot\text{cm}$, end-of-life current output ($5.745\;\text{A}$) governs over $25\text{-year}$ charge mass across all $32\text{–}60\;\text{lb}$ models. Switching from stubby **`HP-32D5`** ($\varnothing 203 \times 711\;\text{mm}$ bag, $104\;\text{pcs} = 3,494.4\;\text{kg}$ gross) to slender long **`HP-32D3`** ($\varnothing 165 \times 1346\;\text{mm}$ bag, $76\;\text{pcs} = 2,553.6\;\text{kg}$ gross) cuts effective Dwight+Sunde groundbed resistance by **26.5%** and reduces required anode stations from $52$ to $38$. In this example, both the station count and the combined weight of the filled bags decrease by 26.9%. Excavation requirements and packed shipping weights depend on the site layout and packing plan.

---

## 3. Public Weight Basis & US Destination Trade Compliance

1. **Gross weight and packing.** The quote specifies the finished bag weight for the chosen cable and backfill. Confirm the number of bags per crate and the shipping weight against the packing plan. Each fumigation-free plywood crate is limited to 1,500 kg including the crate itself.
2. **United States Destination Compliance**: United States destination shipments of magnesium anodes are supplied strictly on **`FOB Qingdao`** or **`EXW Jiaozuo`** terms (US import AD/CVD duties for importer's account). Non-US international destinations support `EXW Jiaozuo`, `FOB Qingdao`, `CFR`, and `CIF`.

---

## 4. Direct Foundry Engineering & Quotation Desk

- **Direct Foundry WhatsApp**: [+86 159 7878 1890](https://wa.me/8615978781890)
- **Engineering RFQ Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
- **CathPro Magnesium Anode Foundry**: <https://www.cathprocp.com/magnesium-anode-manufacturer-china.html>
- **Prepackaged Magnesium Anodes (`17D3` / `20D2` / `32D5` / `48D5`)**: <https://www.cathprocp.com/prepackaged-magnesium-anodes.html>
- **Full Magnesium Anode Specifications**: <https://www.cathprocp.com/magnesium-anode-specifications.html>
- **Cathodic Protection Test Stations**: <https://www.cathprocp.com/cathodic-protection-test-stations.html>
