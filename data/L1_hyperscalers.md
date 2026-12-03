# L1｜五大雲端 / AI 基礎設施業者：CapEx、雲端營收、現金流、RPO

> 更新日期：2026-10-30
> 對象：Microsoft（MSFT）、Amazon（AMZN）、Alphabet（GOOGL）、Meta（META）、Oracle（ORCL）
> 期間：2024Q1 至最新已公布季度（日曆季度）。五家都已公布 **2026Q3**：META（2026-10-21）、GOOGL（2026-10-28）、MSFT FY27Q1（2026-10-28）、AMZN（2026-10-29）；ORCL 為 **FY27Q1（2026 年 6–8 月，標 2026Q3）**，2026-09-10 公布。跨公司比較自本版起更新到 2026Q3。
> 原始資料：`data/L1_hyperscalers.csv`（750 筆長格式資料，每列附 source_url / source_date / quality）。
> 單位：USD 十億（bn），百分比另註。

---

## 0. 口徑與季度對應

| 公司 | 財年 | 日曆季度對應 | CapEx 口徑：`capex_cash_ppe`（現金） | CapEx 口徑：`capex_incl_finance_leases`（含租賃） |
|---|---|---|---|---|
| MSFT | 7 月起 | FY24Q3 = 2024Q1 … FY26Q4 = 2026Q2 | Additions to property and equipment | 公司公布的「capital expenditures including finance leases」 |
| AMZN | 日曆年 | 相同 | Purchases of property and equipment（gross，未扣 proceeds / incentives） | 現金 + 10-Q 揭露的 property acquired under finance leases |
| GOOGL | 日曆年 | 相同 | Purchases of property and equipment | 現金 + 融資租賃取得的使用權資產（自行加總） |
| META | 日曆年 | 相同 | Purchases of property and equipment, net | 公司公布的「capex incl. principal payments on finance leases」 |
| ORCL | 6 月起 | FY24Q3（2023/12–2024/02）= 2024Q1；FY24Q4（3–5 月）= 2024Q2；FY25Q1（6–8 月）= 2024Q3 … FY27Q1 = 2026Q3 | Capital expenditures | 只有部分季度可拆出融資租賃 |

- 本文跨公司加總**主要用現金口徑**，因為五家都有、定義最一致。含租賃口徑另列，作為上限參考。
- MSFT 兩種口徑差距最大：大型資料中心常以融資租賃取得。單季的現金 + 融資租賃不一定等於公司公布的含租賃數字，差額來自付款時點，例如 FY26Q2 是 29.9 + 6.7 ≠ 37.5。
- 雲端營收口徑：
  - MSFT：到 2026Q2 為 Intelligent Cloud（採 2024-08 分部重編後口徑），另以 `cloud_revenue_alt` 記 Microsoft Cloud。**FY27（2026Q3）起 MSFT 改組分部**，Intelligent Cloud 取消，改為 Agents and Infra（Azure + Microsoft 365 cloud + 應用）與 Devices and Consumer，同時首次以金額揭露 Azure 營收（`azure_revenue`）。Intelligent Cloud 序列因此中斷，指標 B 的 MSFT 主口徑自 2026Q3 起改用 Microsoft Cloud（有完整歷史），Azure 只能算 run-rate 版。CSV 的 2026Q3 `cloud_operating_income`／`cloud_op_margin` 是 Agents and Infra，不能和舊序列比較。
  - AMZN：AWS。
  - GOOGL：Google Cloud。2026Q2 起含 TPU 系統銷售。
  - ORCL：Cloud services（含 SaaS）；另以 `cloud_revenue_alt` 記 OCI。
  - META 無公有雲，不適用。
- MSFT D&A：FY27 起現金流量表重編，「depreciation, amortization, and other」的去年同期由 $13.061bn 改為 $8.147bn。2026Q3 的 $11.744bn 不能直接和 2025Q3 舊值比較。
- FCF：
  - 本文跨公司比較一律用 **CFO − 現金 CapEx**。
  - Amazon 自己公布的 FCF 會扣除 proceeds 與 incentives，所以 CSV 的 `fcf` 欄比本文的值略高。
  - Meta 自己公布的 FCF 會扣融資租賃本金，所以比本文的值略低。

---

## 1. 最新一季摘要（2026Q3，五家都已公布；ORCL 為 FY27Q1）

| 指標 | MSFT（FY27Q1） | AMZN | GOOGL | META | ORCL（FY27Q1） |
|---|---|---|---|---|---|
| 現金 CapEx | 39.4 | 77.3 | 51.4 | 33.9 | 28.5 |
| 含租賃 CapEx | 45.2 | 78.7 | 待 10-Q | 34.9 | 30.0 |
| 總營收 | 92.3 | 201.9 | 127.6 | 64.6 | 19.3 |
| 營業利益 | 45.9 | 28.1 | 40.6 | 13.0 | 6.7 |
| 雲端營收 | Azure 33.2（MS Cloud 63.9；Agents and Infra 76.8） | AWS 46.0 | GC 30.7 | — | Cloud 11.6（OCI 7.4） |
| 雲端成長 YoY | Azure +48% | +39.3% | +102.6% | — | OCI +121% |
| 雲端營業利益率 | Agents and Infra 52.8%（新分部，不可比） | 38.7% | 36.2% | — | 未揭露 |
| CFO | 58.0 | 42.4 | 42.3 | 32.8 | 23.1 |
| FCF（CFO − 現金 CapEx） | 18.6 | **−34.8** | −9.1 | −1.2 | −5.4 |
| D&A | 11.7 | 20.9 | 8.4 | 7.2 | 3.4 |
| RPO / backlog | 677（commercial RPO） | 578（AWS backlog，法說） | Cloud backlog 561 | — | 664 |

**2026Q2 對照**（舊版摘要）：現金 CapEx MSFT 35.8／AMZN 54.2／GOOGL 44.9／META 30.1／ORCL 16.5；FCF 19.6／−8.8／−5.9／1.7／−1.9；RPO 678／496／519.5（總 RPO）／—／638。

**MSFT FY27Q1（2026-10-28）**：營收 $92.3bn（+19%），營業利益 $45.9bn（+21%）。來源：[新聞稿（8-K Ex.99.1）](https://www.sec.gov/Archives/edgar/data/789019/000119312526436122/msft-ex99_1.htm)、[10-Q](https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm)、[法說逐字稿（Motley Fool）](https://www.fool.com/earnings/call-transcripts/2026/10/29/microsoft-msft-q1-2027-earnings-call-transcript/)。
- **Azure**：首次以金額揭露，$33.17bn，去年同期 $22.38bn，年增 48%（Q2 為 43%），高於公司自己 44–45% 的指引。FY26 全年 Azure $101.9bn。Q2 指引 49–50%（固定匯率）。
- **CapEx 低於預期**：含租賃 $45.2bn（融資租賃 $7.4bn、現金 $39.4bn），約四分之三是 CPU、GPU 等短耐用資產。原因是**第三方 GPU-as-a-Service 產能交付延後**，部分延到 FY27 下半年。CY2026 由約 $175bn 下修為**約 $170bn**，這是交付延後，不是需求轉弱；Q2 預計超過 $50bn，FY27 下半年再加速。
- **RPO 季持平**：commercial RPO $677bn，Q2 是 $678bn，年增 73%。12 個月以後才認列的部分年增 98%。這是 2025Q4 OpenAI 大單入帳後第一次季減；本季沒有揭露排除 OpenAI 的成長率。
- **現金流**：CFO $58.0bn，FCF $18.6bn（去年同期 $25.7bn）。CFO 表示 FY27 仍會維持 FCF 為正。
- **融資**：本季償還 $4.85bn 債務，買回 $4.4bn。CFO 在法說說債市「還沒用」，但 **10/29 隨即遞交 10 個年期的公司債初步公開說明書（424B2，金額未填）**，這會是 MSFT 本輪 AI 投資第一次大規模發債。

**AMZN 2026Q3（2026-10-29）**：營收 $201.9bn（+12%；Prime Day 移到 Q2，影響約 4 個百分點），營業利益 $28.1bn（利益率 13.9% 創新高）。EPS $1.89 低於預期，盤後跌約 8–11%。來源：[新聞稿（8-K Ex.99.1）](https://www.sec.gov/Archives/edgar/data/1018724/000101872426000038/amzn-20260930xex991.htm)、[法說逐字稿（Investing.com）](https://www.investing.com/news/transcripts/earnings-call-transcript-amazon-q3-2026-misses-eps-as-shares-fall-after-hours-93CH-4985489)。
- **AWS**：營收 $45.98bn，年增 39.3%，近五年最快；年化 run-rate $184bn。營業利益 $17.8bn，利益率 38.7%（Q2 39.4%）。Jassy 預期 2027、2028 年 AWS 都成長 40% 以上。
- **Backlog $578bn**（Q2 $496bn，季增 $82bn），年增三位數；大型合約常預訂數百 MW 到 1GW，能見度到 2027–2028，部分到 2029。
- **CapEx 創單季新高**：現金 CapEx（扣 proceeds 後）$75.9bn，總額 $77.3bn，Q2 是 $54.2bn。2026 全年維持約 $220bn；前三季已花 $172.2bn，**Q4 隱含只剩約 $48bn**，比 Q3 少約 $28bn。公司沒有說明，可能是 Q3 提前付款或 Q4 指引偏保守。2027 年「顯著更多」。
- **FCF**：單季 −$34.8bn（公司口徑 −$33.5bn），TTM −$42.4bn（去年同期 +$14.8bn）。
- **發債**：Q3 長期借款 $48.1bn，前三季合計 $115.1bn（2025 年同期 $0.7bn）。現金與有價證券 $114.2bn，比 2025 年底 $123.0bn 還少。
- **AI**：AI 營收三位數成長（沒有給金額），推論已占 AWS AI 營收一半以上；Graviton、Trainium 的營收承諾各增加 20 倍以上；Trainium 2027 年底開始對外銷售。短期 Trainium 產能售價比上半年高。
- **毛利**：Olsavsky 說 AI 服務利潤率低於 AWS 核心業務，記憶體等零組件漲價仍是逆風；不提供 AWS 利益率指引。

**MSFT TTM（2025Q4–2026Q3）**：現金 CapEx $135.9bn、CFO $195.9bn、FCF $60.0bn，CapEx/CFO 69%（含租賃 79%）。
**AMZN TTM**：現金 CapEx $215.2bn、CFO $168.3bn、FCF −$46.9bn，CapEx/CFO 128%。

**META 2026Q3（2026-10-21）**：營收 $64.6bn（+26% YoY）、GAAP 營業利益 $13.0bn（−37%）、CFO $32.8bn、現金 CapEx $33.9bn、含租賃 CapEx $34.9bn、公司口徑 FCF −$2.1bn。營業利益含 $9.89bn 青少年心理健康訴訟和解費用；剔除此費用約為 $22.9bn。2026 CapEx 指引收窄至 $135–145bn（前次 $130–145bn），Q4 營收指引 $73–76bn；2027 預期持續積極投資，尚未提供金額。來源：[Meta Q3 2026 官方財報](https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-Reports-Third-Quarter-2026-Results/default.aspx)。

META TTM（2025Q4–2026Q3）：現金 CapEx $104.4bn、含租賃 $108.0bn、CFO $133.1bn、現金口徑 FCF $28.7bn；現金 CapEx/CFO 為 78%。

META 2026Q3 補充（[10-Q](https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm)，2026-10-22）：
- **Q4 隱含 CapEx**：前三季含租賃 CapEx $85.8bn，全年指引 $135–145bn → Q4 需 **$49–59bn**（Q3 為 $34.9bn）。全年總費用 $175–179bn 含 $9.9bn 法律費用，剔除後 $165–169bn 與前次相同。
- **資產負債**：帳面負債 $83.7bn（長期 $80.9bn＋一年內到期 $2.7bn），現金＋有價證券 $82.45bn（不含受限現金 $13.1bn），**已轉為淨負債約 $1.2bn**。Q3 沒有買回庫藏股（2025 前三季 $26.2bn），股利 $1.36bn。
- **和解結構**：協議最高約 $18.59bn。確定支付約 $13.3bn（$12.7bn 分 10 年＋約 $0.5bn 相關州和解＋$75m 費用），本季認列 $9.89bn。另約 $5.3bn 須 YouTube、TikTok 等同業負擔同等義務才需支付，尚未認列。款項分年付，CFO 尚未反映。
- **表外承諾（季增幅很大）**：不可取消承諾 $454.5bn（Q2 $349.3bn，+$105bn），其中 2027 到期 $121.4bn（Q2 $81.7bn）；尚未起租租賃 $355.7bn（Q2 $279.0bn）；或有雲端產能購買義務最高 $14.7bn；$10.8bn 貨幣基金轉為採購合約 escrow 的受限現金（2028–2030 釋出）。
- **合資暴險**：Louisiana＋Texas 兩個合資（各持股 20%，不併表）最大損失暴險 $68.4bn（2025 底 $46.0bn），其中殘值保證上限 $41.5bn（2025 底 $28.1bn）。

**GOOGL 2026Q3（2026-10-28）**：營收 $127.6bn（+25% YoY），營業利益 $40.6bn（+30%，利益率 31.8%）。現金 CapEx $51.4bn，CFO $42.3bn，FCF −$9.1bn，已連兩季為負。來源：[Alphabet Q3 2026 新聞稿（8-K Ex.99.1）](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000080/googexhibit991q32026.htm)、[法說逐字稿（Investing.com）](https://www.investing.com/news/transcripts/earnings-call-transcript-alphabet-q3-2026-profit-miss-sparks-10-afterhours-drop-93CH-4981037)。

- **Google Cloud**
  - 營收 $30.7bn，年增 +103%，季增 +24%；營業利益 $11.1bn，利益率 36.2%。
  - TPU 系統銷售是「重要貢獻」，但金額沒有揭露。CFO 說至今只有部分系統銷售認列為營收，更多會在 2027 年認列。
  - TPU 是一次性的產品銷售，不是經常性雲端訂閱，所以 +103% 的成長品質比純雲端服務低。
- **Backlog 與承諾**
  - Cloud backlog $561bn（Q2 $513.9bn），略多於 55% 會在 24 個月內認列（Q2 時略多於 50%）。
  - 未來採購承諾 $924bn，Q2 是 $707bn，一季增加 $217bn。
  - 總 RPO 要等 10-Q。
- **CapEx 指引**
  - 2026 全年維持 $195–205bn。前三季已花 $132.0bn，所以 Q4 需要 $63–73bn，比 Q3 的 $51.4bn 再增加 23–42%。
  - 2027 年「顯著增加」，細節 Q4 法說再給。
  - CNBC 摘要提到 2027 年超過 $300bn，但逐字稿沒有這個數字，不採用。
- **FCF 轉負的原因**
  - CapEx、TPU 存貨備料（存貨從年初 $2.4bn 增加到 $13.3bn）、歐盟罰款付款。
  - Kurian 說，TPU 只在簽約後才採購零件。
- **產能**
  - Q3 末開始使用第三方算力，Q4 擴大使用。CFO 預期近期毛利率會因此承壓。
- **淨利下滑來自持股評價**
  - 淨利 $26.5bn，年減 24%。原因是股權證券評價損失 $8.7bn，去年同期是利得 $10.7bn。
  - Q2 的大額評價利得（淨利 $112bn）本季部分反轉。
  - 盤後股價跌約 10%（$322 → $288）。
- **融資：2026 年起由買回轉為對外籌資**
  - 2026 年前三季：
    - 發債淨額約 $85.2bn，償還 $8.9bn。
    - ATM 普通股 $42.9bn；Q3 發行 $12.4bn，剩餘額度 $27.6bn。
    - 強制可轉換特別股 $19.1bn，股息率 6.25%。
    - 買回庫藏股 0。2025 年同期買回 $39.8bn。
  - 長期負債 $125.1bn，2025 底為 $46.5bn；現金與有價證券 $265.1bn，仍是淨現金約 $140bn。
  - 籌資明顯多於當期缺口，看起來是在為 2027 年的 CapEx 預先籌資。

GOOGL TTM（2025Q4–2026Q3）：現金 CapEx $159.8bn，CFO $179.6bn，FCF $19.7bn（與公司公布一致），CapEx/CFO 89%（2026Q2 為 71%）。

GOOGL 指標 B @2026Q3 為 0.49（Q2 0.43），B_rr 0.76，增量營收 / TTM CapEx 0.25。改善有一部分來自 TPU 一次性銷售，不全是雲端訂閱。

GOOGL D&A：PP&E 折舊 $8.4bn，占營收 6.6%（Q2 5.9%）；TTM D&A / TTM CapEx 17.5%（Q2 19%），缺口仍在擴大。

---

## 2. 五家合計 CapEx 走勢（現金口徑）

| 季度 | MSFT | AMZN | GOOGL | META | ORCL | **合計（現金）** | 合計（含租賃口徑） |
|---|---|---|---|---|---|---|---|
| 2024Q1 | 11.0 | 14.9 | 12.0 | 6.4 | 1.7 | **46.0** | 49.4 |
| 2024Q2 | 13.9 | 17.6 | 13.2 | 8.2 | 2.8 | **55.6** | 61.4 |
| 2024Q3 | 14.9 | 22.6 | 13.1 | 8.3 | 2.3 | **61.2** | 67.5 |
| 2024Q4 | 15.8 | 27.8 | 14.3 | 14.4 | 4.0 | **76.3** | 84.0 |
| 2025Q1 | 16.7 | 25.0 | 17.2 | 12.9 | 5.9 | **77.8** | 83.7 |
| 2025Q2 | 17.1 | 32.2 | 22.4 | 16.5 | 9.1 | **97.3** | 108.0 |
| 2025Q3 | 19.4 | 35.1 | 24.0 | 18.8 | 8.5 | **105.8** | 124.3 |
| 2025Q4 | 29.9 | 39.5 | 27.9 | 21.4 | 12.0 | **130.7** | 140.6 |
| 2026Q1 | 30.9 | 44.2 | 35.7 | 19.0 | 18.6 | **148.4** | 152.0 |
| 2026Q2 | 35.8 | 54.2 | 44.9 | 30.1 | 16.5 | **181.5** | 190.5 |
| **2026Q3** | 39.4 | 77.3 | 51.4 | 33.9 | 28.5 | **230.4** | 240.2* |

**TTM CapEx**

| TTM 截至 | MSFT | AMZN | GOOGL | META | ORCL | **合計（現金）** | 合計（含租賃口徑） |
|---|---|---|---|---|---|---|---|
| 2024Q4 | 55.6 | 83.0 | 52.5 | 37.3 | 10.7 | **239.1** | 262.3 |
| 2025Q2 | 64.6 | 107.7 | 67.0 | 52.2 | 21.2 | **312.6** | 343.2 |
| 2025Q4 | 83.1 | 131.8 | 91.4 | 69.7 | 35.5 | **411.5** | 456.6 |
| 2026Q1 | 97.2 | 151.0 | 109.9 | 75.7 | 48.2 | **482.1** | 524.9 |
| 2026Q2 | 115.9 | 173.0 | 132.4 | 89.3 | 55.7 | 566.4 | 607.4 |
| **2026Q3** | 135.9 | 215.2 | 159.8 | 104.4 | 75.7 | **691.0** | **723.3*** |

\* GOOGL 2026Q3 融資租賃待 10-Q，暫以現金口徑代入。

- **最新 TTM 合計 CapEx：現金口徑 $691bn，含租賃口徑約 $723bn。** 年增約 93%（2025Q3 TTM 為 $357bn），Q2 時是年增 81%，**還在加速**。
- 2026Q3 單季 $230.4bn，季增 27%，已等於 2024 全年合計（$239bn）的 96%。主要來自 AMZN（季增 $23bn）與 ORCL（FY27Q1 季增 $12bn）。
- ORCL 欄位：2026Q2 為 FY26Q4，2026Q3 為 FY27Q1。

---

## 3. 指標 B：Δ年度化雲端營收 ÷ Δ年度 CapEx（TTM）

**定義**
- **B（主指標）** = （本期 TTM 雲端營收 − 一年前 TTM 雲端營收）÷（本期 TTM 現金 CapEx − 一年前 TTM 現金 CapEx）。
- **B_rr**（run-rate 版）：分子改為（本季雲端營收 − 去年同季）× 4。
- **增量營收 / TTM CapEx**：分子同 B，分母改為當期 TTM CapEx。意思是每投入 $1 CapEx，換到多少新增年營收。

| 公司（雲端口徑） | B @2025Q4 | B @2026Q1 | B @2026Q2 | **B @2026Q3** | B_rr @2026Q3 | 增量營收 / TTM CapEx @2026Q3 |
|---|---|---|---|---|---|---|
| MSFT（Intelligent Cloud，舊主口徑） | 0.90 | 0.79 | 0.61 | —（分部取消） | — | — |
| **MSFT（Microsoft Cloud，2026Q3 起主口徑）** | 1.38 | 1.19 | 0.89 | **0.75** | 0.88 | 0.37 |
| MSFT（Azure，只能算 run-rate 版） | — | — | — | — | 0.64 | — |
| AMZN（AWS） | 0.43 | 0.44 | 0.49 | **0.41** | 0.55 | 0.18 |
| GOOGL（Google Cloud；2026Q2 起含 TPU 系統銷售） | 0.40 | 0.39 | 0.43 | **0.49** | 0.76 | 0.25 |
| ORCL（Cloud services；2026Q3 為 FY27Q1） | 0.25 | 0.23 | 0.28 | **0.26** | 0.37 | 0.16 |
| ORCL（OCI，參考） | 0.19 | 0.18 | 0.23 | — | — | — |
| 四家雲端合計（舊口徑：MSFT 用 Intelligent Cloud） | 0.48 | 0.46 | 0.47 | — | — | — |
| **四家雲端合計（新口徑：MSFT 用 Microsoft Cloud）** | 0.58 | 0.54 | 0.53 | **0.49** | — | **0.24** |

- 2026Q3 四家合計（新口徑）：TTM 雲端營收增加 $142.1bn，TTM CapEx 增加 $292.1bn。
- 舊版的含租賃口徑 B @2026Q2：MSFT 0.55、AMZN 0.47、GOOGL 0.43、ORCL 0.27。2026Q3 因 GOOGL 租賃待 10-Q，暫不計算。
- Microsoft Cloud 含 M365 商用雲，B 值天生比 Intelligent Cloud 高；新口徑四家合計的**水準**不能和舊口徑的 0.47 比，只能看**趨勢**。

**解讀**
- 四家合計（新口徑）**B 從 0.58 → 0.54 → 0.53 → 0.49，連三季下滑**。每多花 $1 年度 CapEx，同期只帶來約 $0.49 的新增年度雲端營收。
- 2026Q3 只有 GOOGL 改善（含 TPU 一次性銷售）。AMZN 從 0.49 掉到 0.41，因為 CapEx 季增 $23bn 遠快於 AWS 營收；MSFT 從 0.89 掉到 0.75。
- 從當期 TTM CapEx 來看，每 $1 CapEx 對應約 $0.24 的新增年營收。若雲端營業利益率約 35–40%，回收期非常長。
- 這是上限偏低的估計：
  - CapEx 有相當比例要到 1–3 年後才產生營收，資料中心外殼可用 15–25 年。
  - RPO 暴增（見 §6）代表營收落後於投資。
- 營收其實在加速（Azure 48%、AWS 39%、GC 103%），B 仍下滑，代表 **CapEx 加速得更快**。
  - run-rate 版 B 在 2026Q2 回升到 0.68–0.70，2026Q3 AMZN 又回落到 0.55；GOOGL 0.76 最高。
  - ORCL 最低，約 0.26。
- 限制：
  - AMZN、GOOGL 的 CapEx 不只用在雲端：AMZN 含零售物流，GOOGL 含 Search / DeepMind 自用算力。分母偏大，B 會偏低。
  - MSFT Intelligent Cloud 含非 Azure 的伺服器產品。
  - META 自用 AI，沒有雲端營收，不計入。

---

## 4. CapEx ÷ CFO 與 FCF 趨勢

**TTM CapEx（現金）÷ TTM CFO**

| TTM 截至 | MSFT | AMZN | GOOGL | META | ORCL | 五家合計 |
|---|---|---|---|---|---|---|
| 2024Q4 | 44% | 72% | 42% | 41% | 53% | — |
| 2025Q2 | 47% | 89% | 50% | 51% | 102% | 61% |
| 2025Q4 | 52% | 94% | 56% | 60% | 159% | — |
| 2026Q1 | 57% | 102% | 63% | 61% | 205% | — |
| 2026Q2 | 63% | 107% | 71% | 69% | 174% | 82% |
| **2026Q3** | **69%** | **128%** | **89%** | **78%** | **161%** | **95%** |

MSFT 若用含租賃口徑，2026Q2 與 2026Q3 都是 79%。ORCL 2026Q3 為 FY27Q1 的 TTM。

**TTM FCF（CFO − 現金 CapEx）**

| TTM 截至 | MSFT | AMZN | GOOGL | META | ORCL | 五家合計 |
|---|---|---|---|---|---|---|
| 2024Q4 | 70.0 | 32.9 | 72.8 | 54.1 | 9.5 | 239.3 |
| 2025Q2 | 71.6 | 13.5 | 66.7 | 50.1 | −0.4 | 201.5 |
| 2025Q4 | 77.4 | 7.7 | 73.3 | 46.1 | −13.2 | 191.3 |
| 2026Q2 | 67.0 | −11.6 | 53.3 | 41.0 | −23.7 | 125.9 |
| **2026Q3** | 60.0 | **−46.9** | 19.7 | 28.6 | **−28.7** | **32.7** |

AMZN 用自己的口徑計算，TTM FCF 2026Q2 為 −$7.6bn，2026Q3 為 −$42.4bn。

**五家合計單季 FCF（CFO − 現金 CapEx）**

| 季度 | 2024Q1 | 2024Q2 | 2024Q3 | 2024Q4 | 2025Q1 | 2025Q2 | 2025Q3 | 2025Q4 | 2026Q1 | 2026Q2 | 2026Q3 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 金額 | 58.5 | 58.9 | 61.8 | 60.0 | 42.4 | 37.3 | 61.4 | 50.2 | 9.5 | 4.8 | **−31.8** |

- **2026Q3 單季，五家合計 CapEx $230.4bn 對 CFO $198.6bn，比率 116%，合計 FCF −$31.8bn，第一次轉負。** 只有 MSFT（+18.6）為正，其中 AMZN 一家就是 −$34.8bn。
- 2026Q2 時比率是 97%、合計 FCF 約 +$5bn；該季 GOOGL、AMZN、ORCL 為負，META 只有 +1.7。
- TTM 合計 FCF 由 $125.9bn 降到 $32.7bn，CapEx/CFO 95%。
- ORCL 從 2024Q4（FY25Q2）起每季 FCF 為負；FY27Q1 的 CFO 還含有大額客戶預付款。

---

## 5. 折舊（D&A）占營收比，以及伺服器耐用年限政策

**單季 D&A ÷ 總營收**

| 季度 | MSFT* | AMZN | GOOGL** | META | ORCL | 五家合計 |
|---|---|---|---|---|---|---|
| 2024Q1 | 9.7% | 8.2% | 4.2% | 9.3% | 11.7% | 7.8% |
| 2024Q4 | 9.8% | 8.3% | 4.4% | 9.2% | 10.7% | 7.8% |
| 2025Q2 | 14.7% | 9.1% | 5.2% | 9.1% | 10.7% | 9.3% |
| 2025Q4 | 11.3% | 9.1% | 5.3% | 9.0% | 13.1% | 8.7% |
| 2026Q2 | 12.2% | 10.0% | 5.9% | 10.5% | 14.8% | 9.6% |
| **2026Q3** | 12.7%† | 10.4% | 6.6% | 11.1% | 17.4% | **10.2%** |

\* MSFT 用的是現金流量表的「depreciation, amortization and other」，含其他項目，季度間波動大（2025Q3 一度為 16.8%）。
\*\* GOOGL 只計 PP&E 折舊，不含無形資產攤銷。
† MSFT FY27 起現金流量表重編，2026Q3 與之前各季口徑不同（見 §0）。

**TTM D&A ÷ TTM 現金 CapEx**（數字越低，代表尚未進入損益表的折舊越多）

| 公司 | 2024Q4 | 2026Q2 | 2026Q3 |
|---|---|---|---|
| MSFT | 48% | 37% | 31% |
| AMZN | 64% | 43% | 37% |
| GOOGL | 29% | 19% | 18% |
| META | 42% | 25% | 24% |
| ORCL | 56% | 17% | 14% |

五家的折舊都遠低於當期 CapEx，未來 2–3 年折舊占營收比仍會持續上升。ORCL 與 GOOGL 這個缺口最大。

**伺服器耐用年限政策**
- **MSFT**：伺服器自 FY23 起由 4 年改為 6 年，至今維持 6 年。CFO 在 2025Q1 表示不打算變更。自 FY27（2026-07）起，資料中心與辦公建物由 15 年延長為 25 年，公司稱對 FY27 營業利益影響很小。
- **AMZN**：2024-01 伺服器由 5 年延長為 6 年，減少 2024 年 D&A $3.2bn。2025-01 又把部分伺服器與網路設備由 6 年縮短為 5 年，理由是 AI/ML 技術迭代，增加 2025 年 D&A $1.4bn。2024Q4 另有約 $0.92bn 的提前報廢加速折舊。**這是五家中唯一縮短耐用年限的。**
- **GOOGL**：2023-01 起伺服器與網路設備改為 6 年，至 2026Q2 未見變更。
- **META**：2025 會計年度起，部分伺服器與網路設備由 4–5 年延長為 5.5 年，預估減少 2025 年折舊約 $2.9bn。
- **ORCL**：10-K 只寫 PP&E 耐用年限 1–40 年，沒有見到伺服器年限變更的揭露。

---

## 6. RPO / backlog 與 AI 實驗室占比

| 季度 | MSFT commercial RPO | AWS backlog | Google（總 RPO） | ORCL RPO | 合計 |
|---|---|---|---|---|---|
| 2024Q1 | 235 | 157.7 | 72.5 | 80.2 | 545 |
| 2024Q4 | 298 | 177 | 93.2 | 97.3 | 666 |
| 2025Q2 | 368 | 195 | 108.2 | 137.8 | 809 |
| 2025Q3 | 392 | 200 | 157.7 | 455.3 | 1,205 |
| 2025Q4 | 625 | 244 | 242.8 | 523.3 | 1,635 |
| 2026Q1 | 627 | 364 | 467.6 | 552.6 | 2,011 |
| 2026Q2 | 678 | 496 | 519.5 | 638.0 | 2,332 |
| **2026Q3** | **677** | **578**（法說） | **561**（Cloud backlog；總 RPO 待 10-Q） | **664.0**（FY27Q1） | **約 2,480** |

- 四家合計 RPO 由 2025Q3 的 $1.21tn 增至 **約 $2.48tn（約 2.1 倍）**，約為五家 TTM CapEx 的 3.6 倍（2026Q2 為 4.1 倍）。
- 2026Q3 季增約 $150bn，主要是 AWS（+$82bn）、Google Cloud backlog（+$47bn）與 ORCL（+$26bn）。**MSFT commercial RPO 首次季持平**（678 → 677），12 個月以後的部分年增 98%。
- RPO 認列速度慢：
  - ORCL 只有 12% 會在 12 個月內認列，34% 在 13–36 個月內認列。
  - GOOGL 略多於 50% 會在 24 個月內認列；2026Q3 為略多於 55%。

**AI 實驗室占比**

| 公司 | 揭露內容 | 品質 |
|---|---|---|
| MSFT | 2025Q4（FY26Q2）揭露 commercial RPO 中約 **45% 來自 OpenAI（約 $281bn）**。之後只揭露「排除 OpenAI 後 RPO 年增 25%」。 | official |
| AMZN | 10-Q 揭露 OpenAI 原有 $38bn 承諾，2026Q1 再擴大 $100bn（8 年）；2026Q2 Anthropic 擴大逾 $100bn（10 年）。公司沒有揭露占比。若兩者全數已入帳，約占 $496bn 的 **~48%**，此為本研究估算。CFO 表示 Q1 的 $364bn 尚未納入 Anthropic 合約。Anthropic S-1 確認 AWS 承諾至少 $110bn（2026-05 ～ 2036-04）。2026Q3 backlog $578bn，Jassy 稱「分散良好」，同季新簽 Meta、NVIDIA、OpenAI 等合約；OpenAI＋Anthropic 約占 41% [估計]。 | official（金額）/ estimate（占比） |
| GOOGL | 公司未揭露。The Information 報導 Anthropic 五年約 $200bn（Reuters 無法證實），約占 2026Q1 Cloud backlog $462bn 的 **~43%**，2026Q3 backlog $561bn 的約 36%（未計入之後的新合約）。2026Q3 法說時 Kurian 只說和 Anthropic 有直接合作，也透過 Broadcom 合作，沒有給金額。未來採購承諾 $707bn（2026-06-30）→ $924bn（2026Q3 法說）。 | estimate |
| ORCL | 公司未揭露單一客戶占比。媒體報導 OpenAI 約 $300bn / 5 年合約，約占 2025Q3 RPO $455bn 的 **~66%**。公司表示 FY26Q3–Q4 的 RPO 增量主要來自「客戶預付 GPU 或自備 GPU」的大型 AI 合約，累計 $75bn。 | estimate / official |

**結論：** RPO 暴增有很大一部分來自少數 AI 實驗室，主要是 OpenAI 與 Anthropic。客戶集中度風險要對照 `X_circular_financing.md`：投資換採購、預付 GPU 等安排都在那份檔案追蹤。

---

## 7. CapEx 指引彙整（2026 / 2027）

| 公司 | 2025 實際（現金口徑，CY） | 2026 指引 | 2027 說法 | 品質 |
|---|---|---|---|---|
| MSFT | FY26（2025/07–2026/06）現金 $115.9bn；含租賃約 $145bn | CY2026 原本約 **$190bn**，其中約 $25bn 來自零組件漲價。部分租賃由融資租賃改列營業租賃後，帳面約 $175bn。**FY27Q1 法說再下修為約 $170bn**，原因是第三方 GPU 產能交付延後；FY27Q1 實際 $45.2bn（原指引 > $50bn），FY27Q2 > $50bn。 | FY27（2026/07–2027/06）會年增，下半年加速；沒有給金額 | official（指引）/ reported（法說引述） |
| AMZN | 2025 約 $131.8bn | 年初約 **$200bn**；2026Q2 上調至約 **$220bn**，理由是記憶體成本與產能需求；2026Q3 新聞稿維持約 $220bn（前三季 $172.2bn，Q4 隱含約 $48bn） | 「顯著更多」（2026Q3），沒有給數字；產能短缺延續到 2027，計畫 2027 年底電力容量比 2025 年翻倍 | official |
| GOOGL | 2025 約 $91.4bn | $175–185bn → $180–190bn → **$195–205bn**（2026Q3 維持；Q4 隱含 $63–73bn） | 會「顯著增加」，Q4 法說給細節（2026Q3 逐字稿） | official（首次與 2026Q3）/ reported（兩次上調） |
| META | 2025 為 $72.2bn（含租賃） | $115–135bn → $125–145bn → $130–145bn → **$135–145bn** | 沒有給數字；2026Q3 稱將持續積極投資，未提供 2027 金額 | official |
| ORCL | FY26（2025/06–2026/05）實際 $55.7bn，高於 $50bn 指引 | FY27（2026/06–2027/05）：自有約 **$70bn**，另有 $20–25bn 預期由客戶償付，合計約 **$90–95bn** | — | reported |

- **2026 年五家指引合計約 $785–835bn**（MSFT 下修 $5bn 後）。這是混合口徑：MSFT 含租賃、AMZN 為現金、ORCL 用 FY27。相較 2025 年約 $410–460bn，再增加 75–85%。
- 2026 年內的指引調整幾乎都是上調；唯一的下修是 MSFT（$175bn → $170bn），原因是**供給端**交付延後，不是需求轉弱。MSFT、AMZN、META 都提到記憶體與零組件漲價推高 CapEx，也就是一部分增幅是價格，不是新增算力。
- **2027 年說法（2026Q3 財報季）**：GOOGL「顯著增加」、AMZN「顯著更多」、MSFT FY27 下半年加速、META「持續積極投資」。四家都沒有給金額，還無法套用見頂修正規則（> 35% 或 < 15%）。
- 表外與融資補充：
  - **META**（2026Q3 10-Q）：Louisiana（Hyperion，約 $27bn，2029 起租）與 Texas（El Paso／BlackRock，約 $14bn，2028 起租）兩個合資都不併表，合計殘值保證上限 $41.5bn，最大損失暴險 $68.4bn（2025 底 $46.0bn）。不可取消承諾 $455bn（Q2 $349bn）。尚未起租的租賃約 $356bn（Q2 $279bn）。2026-05 發行 $25bn 公司債，帳面負債 $83.7bn，已轉為淨負債約 $1.2bn。
  - **GOOGL**（2026Q3 新聞稿）：2026 前三季發債 $85.2bn、ATM 普通股 $42.9bn、強制可轉換特別股 $19.1bn，停止買回（2025 同期 $39.8bn）。長期負債 $125.1bn（2025 底 $46.5bn），仍有淨現金約 $140bn。未來採購承諾 $924bn。
  - **AMZN**（2026Q3 新聞稿）：前三季長期借款 $115.1bn（Q3 $48.1bn；2025 同期 $0.7bn）。現金與有價證券 $114.2bn，低於 2025 年底的 $123.0bn。
  - **MSFT**：2026-10-29 遞交多個年期的公司債初步公開說明書（424B2，金額未填）。FY27Q1 償還 $4.85bn。
  - **ORCL**：FY26 發債 $43bn、股權 $5bn。FY27Q1 透過 ATM 出售約 $20bn 普通股。期末借款約 $125bn。尚未起租的資料中心租賃承諾 $288bn。

---

## 8. 產能受限與 AI run-rate

**產能受限說法**
- **MSFT**：2024Q1 起每一季都說「需求高於可用產能」。預期受限時間一路延後：先是到 H1 FY25，後來改為 FY26 年底，最新說法是至少整個 2026 年。最近兩季各新增約 1GW。FY27Q1：需求仍超過供給；第三方 GPU-as-a-Service 交付延後到 FY27 下半年，壓低了本季 CapEx。
- **AMZN**：Trainium2 全數被訂滿，Trainium3 預計 2026 年中前幾乎全部被預訂。Jassy 稱 2026 年產能不足以滿足需求，並延續到 2027（2026Q2）。2026Q3：短期 Trainium 產能售價比上半年高；大型合約提前預訂數百 MW 到 1GW，能見度到 2027–2029。
- **GOOGL**：CEO 稱算力暫時受限，雲端營收「本可更高」（2026Q1）。2026Q2 表示會擴大租用第三方算力作為過渡。2026Q3 末開始實際使用第三方算力，Q4 擴大，CFO 預期近期利潤率承壓；Kurian 稱如果有更多產能，「可以服務多得多的需求」。
- **META**：CFO 稱目前算力供給受限，預期在可預見的未來持續；市場對算力的出價是 Meta 成本的數倍（2026Q2）。
- **ORCL**：每季都說「需求成長快於供給」。FY27Q1 新簽 AI 合約逾 $30bn；GPU 利用率 97.9%（報導）。

**AI 營收 run-rate**
- **MSFT**：AI 業務 run-rate 在 2024Q4 超過 $13bn（+175%），2026Q1 超過 $37bn（+123%）。2026Q2 只說 Azure 年營收超過 $100bn，沒有更新 AI run-rate。FY27Q1 起揭露 Azure 金額：單季 $33.2bn，年化約 $133bn。
- **AMZN**：AWS AI 業務 run-rate 超過 $25bn，三位數成長（2026Q2）。自研晶片業務 run-rate 也超過 $25bn。2026Q3 沒有更新金額，只說 AI 營收三位數成長、推論占 AWS AI 營收一半以上；AWS 整體 run-rate $184bn。
- **GOOGL**：沒有 AI 專屬 run-rate。Cloud 整體 run-rate 在 2025Q2 超過 $50bn、2025Q4 超過 $70bn；2026Q3 單季 $30.7bn，年化約 $123bn（含 TPU 系統銷售）。第一方模型 API 每分鐘約 320 億 token，一年成長 4 倍以上；Gemini App 使用者 10 億。
- **META / ORCL**：沒有揭露。

### 8.1 電力限制（2026-11-03 新增）

為什麼要追：電力決定 CapEx 能多快變成上線的算力。CapEx 放緩時要先分辨原因：
- **供給受限**（電力、供氣、電網設備、晶片交付跟不上）：需求被攤到更多年，週期拉長、高點較低，不是見頂。
- **需求飽和**（「消化產能」、客戶延後或取消）：才是見頂檢查清單第 1、3 項真正要抓的訊號。

**缺口估計**（各家方法差很多，只看量級）

| 來源 | 估計 | 標記 | 來源網址 |
|---|---|---|---|
| Morgan Stanley（2026-11 報導的最新版） | 2028 年前美國資料中心用電需求 97GW（原估 68GW）；未緩解缺口約 70GW；計入自建發電（燃氣輪機、Bloom 燃料電池）與核電共址後，淨缺口約 32–33GW（需求的 34%）；2029 年可能擴大到 68–72GW。供給端：2026–2028 新增燃氣輪機與引擎約 19GW、燃料電池約 6GW | [報導:經 Crypto Briefing、TokenPost] | https://cryptobriefing.com/morgan-stanley-70-gw-data-center-power-shortfall/ ；https://www.tokenpost.com/news/technology/45976 |
| Morgan Stanley（較早版本） | 淨缺口 32GW、43GW、49GW、57GW 等版本並存 | [報導] | https://fourweekmba.com/ai-morgan-stanleys-net-us-data-center-power-gap-hits-43-gw/ ；https://mgrid.org/2026/03/13/us-data-centers-49-gw-power-shortfall-2028-morgan-stanley/ |
| 早晨財經速解讀（2026-11-03） | 2026 年需求 97GW 對供給 82GW；2028 年 180GW 對 137GW，缺口 43GW | 找不到原始出處，未採用 | https://www.youtube.com/watch?v=0ekTT_culAY |

**延宕與阻礙**

| 項目 | 內容 | 標記 | 來源網址 |
|---|---|---|---|
| 大型案延宕 | FT 統計 2026 年至少 47 個美國大型資料中心案延宕、撤回或被擋 | [報導:FT 轉述] | https://www.utilitydive.com/news/the-data-center-boom-continues-apace-but-projects-face-mounting-obstacles/830496/ |
| 延宕比例 | Sightline Climate 估 30–50% 的案子至少延到 2027 年，原因是電力、社區反對、電網設備短缺 | [估計:Sightline Climate] | https://www.eenews.net/articles/data-center-construction-delays-grow-report/ |
| 反向證據 | SemiAnalysis 統計到 300 多個地方暫停令，但它追蹤的開發案中只有 3 個實質延宕 | [報導，出處未逐一核對] | — |
| 地方暫停令 | Georgia 多個郡、州層級考慮暫停到 2028；New Mexico Grant County 一年期 | [報導] | https://newmarketpitch.com/blogs/news/data-center-states-blocking |
| **2026-11-03 期中選舉地方公投**（2026-11-07 新增） | 資料中心相關的地方公投約 41–45 項（各家統計不同），只有一項不是限制或禁止：North Dakota Harwood 否決對工業案（含資料中心）加審。Ohio 占 21 項；其他還有 Illinois、California、Florida、Nevada、New Jersey、Wisconsin 等。CNBC 出口民調：56% 選民說資料中心是投票的「關鍵」或「主要」因素。民主黨同時拿下國會兩院，報導說翻轉了 5 個州長席位 | [報導:Newsweek、Tom's Hardware、CBS；出口民調經 CNBC 轉述] | https://www.newsweek.com/map-shows-how-data-center-measures-fared-across-10-states-12670558 ；https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-comprehensively-defeated-at-us-midterm-elections-45-measures-put-on-the-ballot-as-americans-overwhelmingly-vote-against-developments ；https://www.cbsnews.com/news/midterm-election-results-data-center-buildout-artificial-intelligence-texas/ |
| **2026-11-05 市場反應** | 標普 500 −4.36%、Nasdaq −5.52%（單日跌點紀錄，−1,422 點）、NVIDIA −9.26%、Amazon −2.19%；費半據報 −12.3%（未核對原始報價）。報導的原因是擔心資料中心建設放慢、各州對資料中心反彈。11/06 晶片股反彈；台股 11/06 加權 −4.5%、台積電 −4.7% | [報導:StockTitan 引 CNBC；Motley Fool；Kingy AI] | https://www.stocktitan.net/articles/stock-market-today-live-november-5-2026 ；https://www.fool.com/investing/2026/11/05/nasdaq-composite-shattered-single-session-point-loss-record-3-reasons-elevator-down-moves-just-beginning/ ；https://kingy.ai/blog/ai-stock-selloff-november-2026/ |

**Oracle Project Jupiter（OpenAI Stargate，New Mexico Doña Ana County，約 2.45–2.5GW）**

| 項目 | 內容 | 標記 | 來源網址 |
|---|---|---|---|
| 不可抗力通知 | 2026-09-24 Bloomberg 首報：Oracle 發出不可抗力通知，園區若趕不上 2028 年啟用可延後付款；Oracle 稱不是退出，雙方仍一致 | [報導:Bloomberg] | https://news.bloomberglaw.com/ip-law/oracle-cites-force-majeure-to-shield-itself-on-big-data-center ；https://thenextweb.com/news/oracle-force-majeure-project-jupiter-new-mexico |
| 原因 | 園區用 Bloom 燃氣燃料電池供電；Energy Transfer 的 17 英里供氣管線兩度被州土地辦公室拒絕路權（2026-03、07-14），管線延後約 6 個月到 **2027-02-01** | [報導] | 同上 |
| 待決事項 | 原本州空氣許可要在 2026-11-23 前決定；Green Chile 管線還要 FERC 核准 | [報導] | 同上 |
| **空氣許可延期**（2026-11-11 新增） | 11/03 申請人 Yucca Growth Infrastructure 和州環境部空品局聯合聲請取消 12/7 公聽會，空品局說需要更多時間審 10 月的修正；**申請人明確放棄 11/23 決定期限**。11/06 聽證官 James Browning 准許取消，要等空品局交出修正建議才重排，沒有新期限；空品局每週更新卷宗，11/19 起約每兩週開狀態會議；同時駁回環團再次聲請駁回申請。**許可沒有核准也沒有否決**，下一個可查的里程碑是空品局的修正建議。歸類不變：供給受限 | [報導:Organ Mountain News 2026-11-05、Microgrid Media 2026-11-08] | https://www.organmountainnews.com/project-jupiter-air-permit-deadline-waived-hearing-delay-2026/ ；https://microgridmedia.com/project-jupiter-air-permit-hearing-delayed/ |
| 市場反應 | 當天 Oracle −4%、Blue Owl −4%、Bloom −6% | [報導] | 同上 |
| **貸款折價轉賣**（2026-12-03 新增） | HSBC 把 $18B Jupiter 建設貸款中約 $300M 的部分以約 85 折賣出（Bloomberg 11/16）；ING 拍賣的 $500M 資料中心貸款含 $25M Jupiter，出價太低沒有清完。銀行是用價格表態，不是違約；但 Jupiter 的債有了參考價，代表市場開始替延後風險打折。細節見 `data/X_circular_financing.md` 2.2 | [報導:Bloomberg，經 TIKR、24/7 Wall St.] | https://www.tikr.com/blog/banks-are-dumping-ai-debt-hsbc-sold-stargate-loans-at-a-roughly-15-discount-bad-news-for-oracle |

Jupiter 屬於 Oracle 對 OpenAI 約 $300B／4.5GW 的合約（見 `data/L2_openai_others.md`）。延後的原因是供氣，不是 OpenAI 融資，所以先歸在供給受限。

**每季法說的電力與產能標記**（每季財報後補一列）

標記：供給（電力）／供給（晶片、設備）／供給（未說明）／需求（消化產能、客戶延後）／未提。

| 季度 | MSFT | AMZN | GOOGL | META | ORCL |
|---|---|---|---|---|---|
| 2026Q3 | 供給（晶片：第三方 GPU 交付延後） | 供給（未說明；產能短缺延續到 2027） | 供給（未說明；擴大租用第三方算力） | 供給（未說明） | 供給（電力：Jupiter 供氣） |

**判讀（2026-11-03）**
- 五家目前的延遲都屬於供給受限，沒有一家說「消化產能」。
- 對台積電是兩面的：短期 CapEx 執行延後（例如 MSFT 下修 CY2026），晶圓需求可能遞延；但需求被攤到更多年，週期拉長。
- 要注意的轉折有兩個：
  - 缺口估計開始下修，或延宕案件減少，代表瓶頸解除，CapEx 執行會加速。
  - 雲端業者開始用「電力」當理由下修 2027 CapEx。這時要對照 RPO 和雲端營收成長，確認是不是在包裝需求放緩。
- 通膨面：CPI 電價年增（2026-09 為 +4.4%，整體 CPI +3.7%）見 `tools/macro.py` 報告。
- **2026-11-07 補充：選舉結果歸在供給受限，不是需求飽和。** 地方公投幾乎全數通過限制，阻力從電力、供氣擴大到社區反對和監管。這會讓建設更慢、週期更長，但沒有任何雲端業者或 AI 實驗室說要少買算力。要盯的是 2027 年 1–2 月的 CapEx 指引：如果下修理由寫的是「選址、許可」，同樣要對照 RPO 和雲端營收成長，確認不是在包裝需求放緩。11/05 美股的跌幅（Nasdaq −5.5%）比 11/06 台積電的 −4.7% 大，市場先反映的是估值，不是訂單。

---

## 9. 關鍵觀察（2026Q3 更新）

1. **投資仍快於營收，而且差距擴大。** 五家 TTM CapEx 年增約 93%，達 $691–723bn，年增率還在上升（Q2 為 81%）。雲端營收也在加速（Azure 48%、AWS 39%、GC 103%），但四家合計 B（新口徑）連三季下滑到 0.49。
2. **現金流緩衝用完了。** 2026Q3 單季五家合計 CapEx/CFO 116%，FCF −$31.8bn，第一次轉負；只剩 MSFT 為正。AMZN TTM FCF −$46.9bn。資金改由發債補：AMZN 前三季借 $115bn、GOOGL 發債＋增資＋特別股約 $147bn、META 2026-05 發債 $25bn、MSFT 10/29 啟動發債。這正是檢查清單第 2 項的「CapEx > CFO」。
3. **需求訊號仍強，但開始出現分歧。** RPO 合計約 $2.48tn，AWS 與 Google Cloud 季增明顯；但 MSFT commercial RPO 首次季持平。MSFT 45%、ORCL 估約 66%、AWS 估約 41–48%、Google Cloud 估約 36–43% 的 backlog 來自 OpenAI／Anthropic（見 L2 檔）。
4. **2027 年還會再增加。** 四家都說 2027 年 CapEx 再增加，只是都還沒給金額。MSFT 的下修是供給延遲，不是需求。這對台積電 2027 年需求是正面的，但成長的錢越來越多來自債市與股市，不是 CFO。
5. **市場開始懲罰「花太多」。** GOOGL 盤後 −10%、AMZN −8–11%，兩家營收都不差，跌的原因是 FCF 轉負和 2027 再加碼。
6. **折舊壓力正在累積。** TTM D&A 只占 TTM CapEx 的 14–37%，五家合計 D&A 占營收比由 9.6% 升到 10.2%。伺服器耐用年限 5.5–6 年（AMZN 已部分縮短為 5 年）若證明太長，會進一步侵蝕利潤。

---

## 10. 資料缺口與待補

| 項目 | 缺口 |
|---|---|
| 2026Q3 財報 | 五家都已補入：META（新聞稿＋10-Q）、GOOGL（新聞稿＋法說）、MSFT（新聞稿＋10-Q＋法說）、AMZN（新聞稿＋法說） |
| AMZN 2026Q3 10-Q | 尚未發布：backlog 官方數字（目前用法說的 $578bn）、OpenAI／Anthropic 承諾更新 |
| MSFT 發債金額 | 10/29 初步公開說明書金額未填，待最終定價 |
| GOOGL 2026Q3 10-Q | 尚未發布：融資租賃（`capex_incl_finance_leases`）、總 RPO、TPU 系統銷售金額（若有揭露）、歐盟罰款金額待補 |
| META 2026Q3 法說會 | 逐字稿尚未取得，`capacity_constrained` 與 2027 CapEx 口頭說法待補 |
| MSFT 融資租賃金額 | 2024Q1–2025Q1（FY24Q3–FY25Q3）缺 |
| MSFT D&A 口徑 | 現金流量表項目含「other」，不是純折舊；未從 10-Q 附註拆出純 PP&E 折舊 |
| MSFT 日期 | FY26Q3、FY26Q4 的 source_date 為推定 |
| MSFT 雲端口徑 | 2024Q1–Q2 的 Intelligent Cloud 為重編後數字，與當時原始新聞稿不同（FY24Q4 原始為 $28.5bn） |
| ORCL 雲端利益率 | OCI 營業利益率未揭露，所以沒有 ORCL 雲端利益率 |
| ORCL 融資租賃 | FY25Q1–Q3、FY26Q2–Q3 缺 |
| ORCL 雲端營收精度 | FY24Q3/Q4 只有新聞稿四捨五入到 0.1bn 的值 |
| ORCL CapEx 指引 | FY27 指引沒有逐字稿原文佐證，為 reported |
| GOOGL 指引與法說會引述 | 2026 年兩次上調與產能受限說法來自二手轉述（Motley Fool、TIKR 等），沒有官方逐字稿佐證。2026Q3 的說法引自 Investing.com 逐字稿 |
| GOOGL 早期指引 | 2024Q2–Q4 沒有 CapEx 指引列 |
| META 2024 指引 | 2024Q1–Q3 與 2025Q1 的指引數字未逐一回查原始新聞稿，已降為 reported |
| AMZN 指引與 run-rate | 2025Q2 法說會對 H2 2025 的 run-rate 指引無法確認；2025Q4 以前沒有 AWS AI run-rate；2024 年沒有產能受限的說法 |
| AI 實驗室占比 | 只有 MSFT 有正式揭露一次，其他均為本研究估算或媒體報導，請謹慎使用 |
| 2027 CapEx | 五家都沒有給金額 |
| 分母限制 | 指標 B 的分母（CapEx）含非雲端用途，五家都沒有揭露雲端專屬 CapEx |

## 主要來源

- 各公司 IR 新聞稿：microsoft.com/investor、ir.aboutamazon.com、abc.xyz/investor、investor.atmeta.com、investor.oracle.com
- SEC 10-Q / 10-K（含 XBRL）
- 法說會逐字稿（Seeking Alpha、Motley Fool 等轉載）
- 每一列的確切 URL 與日期見 CSV
