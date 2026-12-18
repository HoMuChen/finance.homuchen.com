# X：循環交易、融資結構與 Neocloud

> 資料截至：2026-10-19（收集日）
> 標記：**[官方]** 公司揭露 / SEC 申報；**[報導:媒體]** 媒體引述內部文件或知情人士；**[估計:機構]** 分析師或研究機構估算
> 「投資金額」多為最高額或分期條件式；「採購承諾」多為多年期合約總價值，非已支付金額。

---

## 一、循環交易地圖

```
投資方 ──股權/擔保──▶ 模型公司 ──多年期採購承諾──▶ 投資方（雲端 / 晶片）
                                     │
                                     └─▶ 投資方認列為營收 / RPO / backlog
```

### 1.1 總表

| # | 投資方 → 被投資方 | 投資金額 | 被投資方 → 投資方採購承諾 | 時間 | 標記 | 來源 |
|---|---|---|---|---|---|---|
| 1 | **Microsoft → OpenAI** | 累計 ~$13B+（2019 起）；持股約 27% | Azure 增量 **$250B**；OpenAI 付 Microsoft 20% 營收分成至 2030（設上限）；2025 年實付 Microsoft ~$17.2B | 2019–2023 投資；2025-10-28 重組；2026-04-27 修約 | 投資 [報導]；$250B/27% [官方]；$17.2B [報導:外洩報表] | https://blogs.microsoft.com/blog/2025/10/28/the-next-chapter-of-the-microsoft-openai-partnership/ ；https://venturebeat.com/technology/microsoft-and-openai-gut-their-exclusive-deal-freeing-openai-to-sell-on-aws-and-google-cloud ；https://feedbagel.com/post/leaked-openai-spent-34-billion-in-2025-against-13-billion-in-revenue-with-a-17-b |
| 1a | ↳ Microsoft RPO 中的 OpenAI | — | 商業 RPO $625B 中約 **45%（~$281B）** 來自 OpenAI（2025-12 季）；FY26 年底 RPO $678B，排除 OpenAI 僅成長 25%，推估 OpenAI 占 ~32% | 2026-01、2026-07 | 45% [官方:Microsoft 財報會議]；32% [估計:Benzinga] | https://cloudwars.com/cloud/microsoft-q2-rpo-soars-110-led-by-openai-commitment-of-281-billion/ ；https://www.webull.com/news/15317720163771392 |
| 2 | **Amazon → OpenAI** | **$50B**（$15B + $13.7B + $21.3B，已於 2026 Q3 前完成） | AWS **$100B / 8 年**（由 2025-11 的 $38B 擴大），~2 GW Trainium | 2026-02-27 | [官方:Amazon/OpenAI、Amazon SEC 申報] | https://press.aboutamazon.com/2026/2/openai-and-amazon-announce-strategic-partnership ；https://www.pymnts.com/news/artificial-intelligence/2026/amazon-completes-50-billion-dollar-investment-openai/ |
| 3 | **Amazon → Anthropic** | 先前 $8B + 2026-04 新增 $5B（另 $20B 依商業里程碑），合計最高 ~$33B | AWS **>$100B / 10 年**，最高 5 GW；Project Rainier（~50 萬顆 Trainium2） | 2023–2024；2026-04-20 | [官方:Amazon/Anthropic]；累計 $13B [報導:次級] | https://siliconangle.com/2026/04/20/amazon-invest-25b-anthropic-part-expanded-cloud-partnership/ ；https://www.datacenterdynamics.com/en/news/amazon-invests-5bn-in-anthropic-anthropic-agrees-to-lease-5gw-of-ai-capacity/ |
| 4 | **Google → Anthropic** | 先前 >$3B（~14%，NYT）；2026-04 新增 $10B 現金（$350B 估值）+ 最高 $30B 依績效 | Google Cloud **5 GW TPU / 5 年**；另 Google+Broadcom 多 GW TPU（Broadcom 申報約 3.5 GW，2027 起，另 2026 已供 ~1 GW） | 2023–2025；2026-04-06（TPU）；2026-04-24（投資） | 投資/GW [官方:Anthropic]；3.5GW [官方:Broadcom 申報，經 TNW] | https://news.bloomberglaw.com/antitrust/google-plans-to-invest-up-to-40-billion-in-anthropic ；https://www.anthropic.com/news/google-broadcom-partnership-compute ；https://thenextweb.com/news/anthropic-google-broadcom-compute-deal |
| 4a | ↳ Google 帳面利得 | — | Alphabet Q2 2026 淨利 $112.1B（去年同期 $28.2B），大量來自 Anthropic 與 SpaceX 持股評價利得 | 2026-07-22 | [官方/報導] | https://startupfortune.com/google-cloud-grew-82-in-q2-2026-and-the-514-billion-backlog-tells-you-everything-about-who-is-winning-the-ai-race/ |
| 4a′ | ↳ 評價反轉 | — | Alphabet Q3 2026 股權證券評價損失 $8.7B（去年同期利得 $10.7B），淨利 $26.5B（−24%）；非上市股權帳面 $135.2B（2025 底 $68.7B）。未揭露是哪些持股 | 2026-10-28 | [官方] | https://www.sec.gov/Archives/edgar/data/1652044/000165204426000080/googexhibit991q32026.htm |
| 4b | ↳ Broadcom 為 Anthropic 擔保 | — | Apollo 主導 $35B 機架融資；**Broadcom 擔保最高 $29B** Anthropic 五年租賃義務；Alphabet 另擔保部分資料中心/電力融資 | 2026-08 | [報導:MLQ 轉述] | https://mlq.ai/news/googles-anthropic-compute-buildout-splits-risk-among-broadcom-wall-street-and-data-center-developers/ |
| 5 | **Microsoft + NVIDIA → Anthropic** | NVIDIA 最高 $10B、Microsoft 最高 $5B | Azure **$30B**（另可追加至 1 GW），採 NVIDIA Grace Blackwell / Vera Rubin | 2025-11-18 | [官方] | https://finance.yahoo.com/news/microsoft-nvidia-invest-anthropic-startup-113316065.html ；https://www.theregister.com/2025/11/18/anthropic_microsoft_nvidia_ai_deals/ |
| 6 | **NVIDIA → OpenAI** | 原 LOI 最高 $100B（未簽約、未撥款）→ 實際 **$30B 股權**（2026-03 輪） | 原 LOI 10 GW NVIDIA 系統；OpenAI 經 Oracle/Microsoft/CoreWeave 等間接採購 NVIDIA GPU | 2025-09-22；2026-02-27 | [官方/報導:WSJ/Fortune] | https://fortune.com/2026/02/02/jensen-huang-nvidia-ceo-on-openai-investment-never-a-commitment/ ；https://www.cnbc.com/2026/02/03/nvidia-openai-stalled-on-their-mega-deal-ai-giants-need-each-other.html |
| 6a | ↳ **NVIDIA 擔保 OpenAI 租約** | 擔保上限 **$105B**（SB Energy PORTS 園區，Ohio Pike County，~4.25 GW，9 期，首期 FY2029）；另 3.8 GW 選擇權；總最大曝險 $108.5B | OpenAI 關係企業為承租方 | 2026-08 | [官方:NVIDIA 10-Q（截至 2026-07-26）] | https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000075/nvda-20260726.htm |
| 7 | **NVIDIA → xAI** | 最高 $2B（xAI ~$20B GPU SPV 之股權部分）；並參與 2026-01 Series E | SPV 購買 NVIDIA GPU 再租給 xAI（lease-to-own） | 2025-10；2026-01 | [報導:Bloomberg，經 Sacra] | https://sacra.com/c/xai/ |
| 8 | **NVIDIA → CoreWeave** | 持股約 11–12%；2026-01-26 加碼 $2B（$87.20/股） | NVIDIA 反向：**$6.3B 未售容量回購保證**（至 2032-04）；CoreWeave 為 NVIDIA GPU 大買家 | 2023 起；2025-09；2026-01 | [官方] | https://www.computing.co.uk/news/2026/nvidia-invests-2-billion-in-coreweave ；https://sacra.com/c/coreweave/ |
| 9 | **NVIDIA → Lambda** | 投資人 | NVIDIA 向 Lambda 回租 GPU：$1.3B/4 年（1 萬台伺服器）+ $200M（8 千台）；Lambda 借 $917M 向 NVIDIA 購晶片以履約 | 2025-09 | [報導:The Information/Bloomberg] | https://thenextweb.com/news/lambda-917-million-gpu-leveraged-loan-nvidia-morgan-stanley |
| 10 | **NVIDIA 整體生態系** | 權益投資 **$99B**（非上市 $47.9B + 上市 $42.8B + 長期 $5.0B；其中 $36.9B 受短期鎖定）；另 **$25B** 投資承諾（$18B 於 2027 前） | NVIDIA 自身的 AI cloud 協議 $36B、R&D 雲端 $29B（向客戶回買算力） | 截至 2026-07-26 | [官方:NVIDIA 10-Q] | https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000075/nvda-20260726.htm |
| 11 | **AMD → OpenAI** | 認股權證最高 1.6 億股（約 AMD 10%），行使價 $0.01，依 1→6 GW 部署與股價（至 $600）歸屬 | 6 GW AMD Instinct（MI450 起，首 GW 2026 H2）。2026Q3 MI450／Helios 首次出貨認列營收，OpenAI 的第一批 Helios 機櫃已上線；Q3 開始認列權證會計影響（非現金公允價值變動 −$1.10B），但**沒有宣布歸屬**，公司會在 2027 年給歸屬時間指引（2026-11-03 財報） | 2025-10-06 | [官方:AMD 8-K/10-K/10-Q] | https://ir.amd.com/news-events/press-releases/detail/1260/ ；https://www.fool.com/investing/2026/10/05/amd-has-promised-openai-and-meta-up-to-320-million-shares-for-a-penny-each-here-s-what-that-does-to-the-share-count/ |
| 11a | **AMD → Meta** | 同類認股權證 1.6 億股 | Meta GPU 採購（GW 規模）；Meta 的第一批 Helios 機櫃也已上線（2026Q3） | 2026 | [官方:AMD 申報，經 Motley Fool；Q3 出貨為 AMD 法說] | 同上 ；https://www.sec.gov/Archives/edgar/data/0000002488/000000248826000188/q32026991.htm |
| 12 | **Oracle ↔ OpenAI** | Oracle 未投資 OpenAI 股權；為 Stargate JV 合作方 | **~$300B / 5 年**、4.5 GW，2027 起；Oracle 為此向 NVIDIA 採購 ~$40B GB200 | 2025-07/09 | [報導:WSJ]；GW [官方] | https://intuitionlabs.ai/articles/oracle-openai-300b-deal-analysis |
| 13 | **SoftBank → OpenAI** | 2026-03 輪 $30B；累計報導 $64.6B | SoftBank 子公司 SB Energy 為 OpenAI 建 Milam（1.2 GW）及 Ohio 站點並持有硬體；SoftBank 尋求 $40B 貸款支應 | 2025–2026 | [報導:Bloomberg/Dealroom] | https://news.bloomberglaw.com/tech-and-telecom-law/openai-valued-at-852-billion-after-closing-122-billion-round ；https://www.techtimes.com/articles/316807/20260519/openai-cut-stargates-spending-pledge-14-trillion-600-billion-now-renting-what-it-vowed-build.htm |
| 14 | **OpenAI/SoftBank → SB Energy** | 2026-01 合計投資 $1B | SB Energy 為 OpenAI 建 Milam 1.2 GW | 2026-01 | [報導] | https://epoch.ai/blog/openai-stargate-where-the-us-sites-stand |
| 15 | **Altman → Cerebras**（個人） | Altman 為 Cerebras 投資人 | OpenAI 向 Cerebras 採購 >$10B / 750 MW | 2026-01-14 | [報導:Bloomberg] | https://www.bloomberg.com/news/articles/2026-01-14/openai-forges-10-billion-deal-with-cerebras-for-ai-computing |
| 16 | **Anthropic → SpaceX/xAI**（競爭者間） | — | Anthropic 付 ~$1.25B/月（年化 ~$15B）至 2029-05 租 Colossus 1/2；90 天可終止 | 2026-05 | [官方:SpaceX S-1；Anthropic 確認月費] | https://letsdatascience.com/news/anthropic-signs-125b-per-month-colossus-compute-deal-c892b829 |
| 17 | Anthropic → Nscale | — | 報導 $45B 租用 Vera Rubin 算力（Nscale 為 NVIDIA 投資組合公司） | 2026 | [報導] | https://finance.yahoo.com/news/microsoft-nvidia-invest-anthropic-startup-113316065.html |
| 18 | **NVIDIA、AMD、Broadcom → Meta**（供應商認購客戶新股） | 有意認購 Meta 新股，合計最多 **$5B**；個別金額未揭露，報導稱 NVIDIA $3B、AMD $1B | Meta 是三家的 AI 晶片大客戶（AMD 最高 6GW Instinct 見第 11a 項）；認購屬於 Meta $95B 增資的一部分（見 2.7） | 2026-10-26 | 合計 [官方:Meta 聲明，經 CNBC]；個別金額 [報導:ITmedia 轉述] | https://www.cnbc.com/2026/10/26/meta-stock-offering-ai.html ；https://finance.yahoo.com/markets/stocks/articles/meta-selling-95-billion-stock-133027102.html |

### 1.2 投資 vs 採購比（「每 $1 投資換回多少採購承諾」）

| 配對 | 投資 | 採購承諾 | 倍數 |
|---|---|---|---|
| Microsoft ↔ OpenAI | ~$13B | $250B（增量） | ~19x |
| Amazon ↔ OpenAI | $50B | $100B | 2x |
| Amazon ↔ Anthropic | 最高 ~$33B | >$100B | ~3x |
| Google ↔ Anthropic | 最高 ~$43B | 5 GW TPU（金額未揭露） | 查不到 |
| Microsoft ↔ Anthropic | 最高 $5B | $30B | 6x |
| NVIDIA ↔ Anthropic | 最高 $10B | $30B Azure（NVIDIA 系統，間接） | ~3x（間接） |
| NVIDIA ↔ OpenAI | $30B 股權 + $105B 租約擔保 | 間接（經雲端） | — |

[估計:本資料庫推算]

---

## 二、融資結構

### 2.1 Meta Hyperion SPV（Blue Owl / Beignet Investor LLC）

| 項目 | 數字 | 標記 | 來源 |
|---|---|---|---|
| 結構 | Blue Owl 持 80%、Meta 持 20%；Meta 長期承租營運；債務不在 Meta 資產負債表上 | [官方/報導] | https://fortune.com/2025/10/31/metas-27-billion-bet-turns-ai-compute-into-wall-streets-hottest-new-investment/ |
| 債券 | **$27.3B**、6.581% 優先擔保票據、2049 到期（23.6 年）；S&P A+ | [官方:發行文件，經 IFR] | https://www.ifre.com/ifr-awards/2327933/financing-package-blue-owl-capitalbeignet-investors-us27.3bn-23.6-year-bond |
| 主要買家 | Pimco ~$18B；BlackRock >$3B | [報導] | 同上；https://www.npr.org/transcripts/nx-s1-5619276 |
| 規模 | Richland Parish, Louisiana，5 GW，總投資 >$50B | [報導] | https://theedgemalaysia.com/node/819893 （2026-10） |
| **二級市場** | 交易價 **91 美分**、殖利率最高 7.55%；利差 ~230bp（發行時 185bp，7 月紀錄 255bp）。2026-11-03 再查：沒有找到更新的已核實報價；另有報導稱基金估值 94.4 美分「創新低」，日期不明，和 91 美分矛盾，未採用。2026-11-07 再查：日期確認是 **2026-10-07**（TokenPost 當天報導「10 月 7 日跌到接近 91 美分，創新低」，沒有註明原始出處）；仍沒有 11 月報價。2026-11-11 再查：還是沒有。2026-11-13 再查：仍沒有 11 月報價；新找到的報導（Seeking Alpha、Finimize）都還是引用 10 月約 91 美分 | [報導:Bloomberg via The Edge, 2026-10；TokenPost 2026-10-07] | 同上；https://www.tokenpost.com/news/technology/27470 |
| Meta CDS | **2026-10-22 創紀錄 114.79bp**（Markit，單日 +7.6bp；ICE 盤中約 119.3bp）。起因是 Q3 FCF 轉負、租賃與合約承諾增至約 $825B（7 月近 $700B；口徑和 10-Q 不可取消承諾 $455B 不同）。10/26 宣布增資、沒有發大額債，之後回落；年初至 10/27 仍 +177%。同期 Amazon CDS 年初至今 +129%。2026-11-07 再查：Meta 10/22 之後沒有新高的報導；有一份 AI Weekly 摘要（約 10/31，轉述 WSJ）說 Amazon、Alphabet「處於歷史高點」，但沒有數字，而且 WSJ 原文寫的是五家「2021 年以來最高」，未採用；11/05、11/06 大跌期間找不到報價。2026-11-13 再查：AI Weekly 11/01 轉述 WSJ／Solve，說 Meta 108bp「創紀錄」，但這個數字比 Markit 10/22 的 114.79bp 低，資料源和口徑不同，不當作新紀錄；Axios 11/03 寫 Alphabet 91.6bp。11/7–11/13 這週找不到 Meta、Amazon 的報價，也沒有「創新高」的報導。空頭升級條件 1 未觸發。2026-11-19 再查：11/14–11/19 一樣沒有 Meta、Amazon 創新高的報導或報價；有報導寫 Oracle 11 月 322bp，未附日期與來源，未核實。條件 1 仍未觸發。**2026-11-30 再查：條件 1 無法確認。** 11/24–11/25 Oracle（356bp）、Alphabet、SpaceX、CoreWeave（1,314bp，隱含違約率 68%）創新高（S&P Global Market Intelligence），報導名單沒有 Meta、Amazon；另一篇寫 Oracle 377bp、SpaceX 296bp，和 356bp 不一致，未採用。SoftBank 501bp 是 2022-10 以來最高，不是紀錄。Meta 11/17–11/19 為 112bp（資料商未註明）；11/25 的擴大幅度只看到搜尋摘要，原文打不開。來源見儀表板空頭升級條件 | [報導:Markit/ICE 經 shattered.io；CNBC] | https://shattered.io/meta-credit-risk-record-high-ai-spending-cds-2026/ ；https://www.cnbc.com/2026/10/27/ai-debt-hyperscaler-earnings.html |
| 風險 | S&P 警告建設與營運期「實質信用風險」可能轉回 Meta | [官方:S&P] | 同上 |
| Meta 帳上暴險（2026-09-30） | Louisiana＋Texas 兩個合資最大損失暴險 **$68.4B**（2025 底 $46.0B）：股權 $4.7B、租賃承諾 $18.5B、未來出資 $3.7B、殘值保證上限 $41.5B；Meta 判斷殘值保證「不太可能」觸發，未認列負債 | [官方:10-Q] | https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm |

### 2.2 Oracle 發債與 CDS

| 項目 | 數字 | 標記 | 來源 |
|---|---|---|---|
| 2025-09 發債 | $18B（當時科技業最大之一） | [官方] | https://www.cnbc.com/2025/12/09/oracles-ai-fueled-debt-load-has-investors-on-edge-ahead-of-earnings.html |
| 2026-02-02 發債 | **$25B**，8 檔、3–40 年；訂單最高 $155B | [官方/報導:IFR] | https://www.ifre.com/bonds/2379081/oracle-returns-with-another-jumbo-bond-to-fund-ai-expansion |
| 2026 融資計畫 | $45–50B（債 + 股）：$5B 強制可轉換特別股（6.5%）+ $20B ATM 普通股；稱 2026 不再發債（2026-11 又發 $10B 票據，和這個說法不一致） | [官方] | https://www.ifre.com/equities/2379787/oracle-takes-bottom-up-approach-to-funding-2026-capex |
| **2026-11-02 增資＋發債** | **$20B**：$10B 普通股 + $10B 優先票據，用途「一般公司用途，可能包括資本支出、償債與未來投資」。前一週 investor day 稱 FY27–FY30 額外資本市場融資以 $20B 為限，預期 2028 下半年 FCF 轉正。當天股價 −8.8%（年初至今 −33%）；2031 到期 4.95% 債殖利率 7.276% | [官方:SEC 申報，經 CNBC] | https://www.cnbc.com/2026/11/02/oracle-files-to-sell-20-billion-in-new-stock-bonds-to-finance-ai-buildout.html |
| ATM 執行 | Q1 FY27 已出售 $20B 普通股 | [官方:Q1 FY27 財報] | https://www.oracle.com/news/announcement/q1fy27-earnings-release-2026-09-10/ |
| 專案融資 | NM Project Jupiter $18B 銀團貸款（2025-11）；$38B 貸款洽談（2025-11）；Abilene $9.6B 銀行債 + ~$5B 股本 | [報導:Reuters] | https://intuitionlabs.ai/articles/oracle-openai-300b-deal-analysis |
| 總債務 | **$125.34B（2026-08-31，主要是優先票據）**；舊報導 ~$111.6B（2025-08，含租賃，FactSet）、~$130B、~$167B（定義未明）——**並列，口徑不一** | [報導:CNBC 2026-11-02；其餘報導] | https://www.cnbc.com/2025/12/09/oracles-ai-fueled-debt-load-has-investors-on-edge-ahead-of-earnings.html ；https://startupmap.iamsterdam.com/news/note/oracle-taps-25b-bond-as-debt-hits-130b-and-rating-slips-to-junk-s-edge |
| 信評 | S&P 2026-07 降至 **BBB-**（垃圾級上一階）；Moody's Baa2 負向展望 | [官方:S&P/Moody's，經 Reuters] | https://startupfortune.com/sps-downgrade-leaves-oracle-financing-openais-bet-years-before-it-pays-off/ |
| **5 年期 CDS** | **292bp（2026-11-02）**，一年上升 265%，S&P Global MI 稱水準已接近高收益債的高端；上週盤中一度約 300bp。10/15 288bp（當時新高）、一週前 260bp；2026-07-17 198bp；降評後 ~203bp。另有報導 10/21 約 331bp，口徑不明，未採用。2026-11-11 再查：沒有 11/02 之後的報價，11/05 大跌期間也找不到。2026-11-13 再查：IFR 2658 期（11/7–13 出刊）寫「約 305bp」，沒有註明日期和資料源；從內文提到的「週一發債、週二期中選舉」推算，時點大約在 11/3–11/6。比 11/02 的 292bp 高，但 IFR 沒說是新高；SpaceX CDS 接近 300bp | [報導:S&P Global MI 經 CNBC；S&P Global MI/LSEG 數據；IFR] | https://www.securitasglobal.com/risk-perspectives/oracle-cds-record-288-basis-points-ai-debt/ ；https://finance.yahoo.com/markets/stocks/articles/oracles-default-insurance-hits-record-122137367.html ；https://www.ifre.com/topic-codes/2509450/cds-market-flashes-warning-on-ai-ratings-downgrades |
| **5 年期 CDS（2026-12-04 更新）** | **384.87bp，單日 +21.27bp，創紀錄**（前一個紀錄是 11/24–25 約 356bp，S&P Global MI）。起因是 WSJ 12/3 晚間報導 OpenAI 11 月底年化營收約 $50B，比內部 Q4 目標低約 20%（見 `data/L2_openai_others.md` 1.2）；報導說 OpenAI 約占 Oracle 合約 backlog 的一半。同日股價 $107.69 → **$97.52（−9.4%）**，三年多來最低收盤（FinMind）；CoreWeave −12.2%（$54.62 → $47.94）。另有報導寫 2031 年債殖利率創紀錄 8.47%（Tradeweb），11/02 是 7.276%；只在搜尋摘要看到，原文打不開，未核實。Seeking Alpha 另一篇寫「創紀錄 227.15bp」，沒有日期，和其他數字對不上，不採用。下一次財報 12/14 盤後 | [報導:Markit 經 Reuters，Crypto Briefing 轉述；股價 FinMind] | https://cryptobriefing.com/oracle-credit-default-swaps-record-high/ ；https://www.marketscreener.com/news/oracle-s-five-year-cds-widens-to-new-peak-bond-yield-hits-record-high-ce7851d2dc8bf524 ；https://wisevoter.com/world/us/2026/12/06/oracle-stock-falls-three-year-low-openai |
| RPO | $455B（Q1 FY26）→ $553B（Q3 FY26）→ $664B（Q1 FY27，2026-08-31）→ **$638B（Q2 FY27，2026-11-30，季減 $26B）**；約一半 36 個月內轉營收 | [官方] | https://www.oracle.com/news/announcement/q1fy27-earnings-release-2026-09-10/ |
| **Q2 FY27（2026-12-14 新增）** | 營收 $22.1B（+38%）、OCI $10.0B（+146%）；**RPO 季減 $26B**：CFO 說「依新法規移除部分合約」，大部分在季內以相同或更好條件補回，其餘 12 月初補簽，預期不會再有重大調整（法規名稱只見於報導：商務部遠端存取先進晶片的暫行最終規則；移除金額未揭露，以 $42B 新簽、$22B 認列推算約 $46B，為推算）。對 OpenAI：有信心提供算力，沒有延後或重談的說法（法說會摘要）。Microsoft 先前告知不續約的叢集，以溢價 12% 轉租他人 | [官方:新聞稿；法說會經 Investing.com、GuruFocus] | https://investor.oracle.com/investor-news/news-details/2026/Oracle-announces-Strong-Q2-Results-beating-revenue-guidance-by-nearly-1-billion/default.aspx ；https://www.investing.com/news/transcripts/earnings-call-transcript-oracle-tops-q2-2027-estimates-as-cloud-growth-accelerates-93CH-5086060 ；https://www.gurufocus.com/news/9255846/oracle-corp-orcl-q2-2027-earnings-call-highlights-cloud-infrastructure-revenue-surges-146-as-rpo-hits-638-billion |
| **Q2 FY27 現金流與融資** | CFO $6.4B、**CapEx 約 $31B（交機提前）、FCF −$24.4B**；上半年 CFO $29.5B、CapEx $59.3B。FY27 CapEx 維持 $90–95B、淨現金 CapEx 約 $70B，下半年 FCF 約 −$5B；FY28 下半年 FCF 轉正、FY29 >$30B 重申。Q2 以 $116 發 8,620 萬股（約 $10B）＋ $10B 優先票據；自稱 FY27–FY30 投資資金「已全數到位」（不含既有債務再融資）。客戶預付 $40B、客戶自備硬體 $45B、供應商融資 $25B，合計約 $110B 遞延支出。財報日收 $98.60，盤後 $99.16（+0.6%）；財報後 CDS 未查到 | [官方:新聞稿；股價 FinMind／Investing.com] | 同上 |
| Q1 FY27 現金流 | CFO $23.1B、CapEx $28.5B、**FCF -$5B**（另報 -$5.4B） | [官方] | 同上；https://www.tikr.com/blog/oracles-ai-boom-has-664-billion-in-backlog-can-its-cash-flow-catch-up-heres-what-its-numbers-are-saying |
| FY27 CapEx | 最高 $90–95B（淨現金 CapEx ≤$70B，客戶預付最高 $25B）——並列 $70B 說法 | [官方/報導] | 同上 |
| **利息負擔（Q1 FY27）**（2026-12-03 新增） | 利息費用 $1.43B（年增 55%），淨利 $4.76B → **利息約為淨利的 30%**、稅前利益的 25%；（稅前利益 + 利息）÷ 利息約 4.9 倍 | [官方:Q1 FY27 財報]；比率為計算 | https://www.oracle.com/news/announcement/q1fy27-earnings-release-2026-09-10/ |
| **$20B 融資上限已用完**（2026-12-03 新增） | investor day 說 FY27–FY30 額外資本市場融資以 $20B 為限；報導說 11/02 那筆 $20B 就把額度全部用完。Oracle 11/20 重申 FY28 下半年 FCF 轉正，並說 OpenAI 合約的資金「已全數到位」 | [報導:TIKR、FX Leaders] | https://www.tikr.com/blog/banks-are-dumping-ai-debt-hsbc-sold-stargate-loans-at-a-roughly-15-discount-bad-news-for-oracle |
| **銀行折價轉賣 Oracle 相關資料中心貸款**（2026-12-03 新增） | **HSBC** 把 $18B Project Jupiter 建設貸款中約 $300M 的部分以「80 中段」（約 85 折）賣出，Bloomberg 11/16 報導；時間在 Oracle 9 月對開發商（Blue Owl 旗下）發不可抗力通知之後。**ING** 拍賣約 $500M 資料中心貸款，其中 $25M 是 Jupiter，出價太低，11/19 截止時沒有清完（後改個別洽售）。**Société Générale** 兜售約 $300M 威斯康辛、德州 Oracle 相關貸款，報價 90 以上（FT）。Citi、JPMorgan 也在推銷 AI 貸款組合（Semafor）。Oracle 11/25 盤中 $99.34，2023-12 以來第一次跌破 $100，收 $103.88；年初至今 −46%。5 年 CDS 創紀錄 356bp | [報導:Bloomberg、FT，經 TIKR、24/7 Wall St. 轉述；原文未讀] | https://www.tikr.com/blog/banks-are-dumping-ai-debt-hsbc-sold-stargate-loans-at-a-roughly-15-discount-bad-news-for-oracle ；https://247wallst.com/investing/2026/11/26/oracle-stock-dipped-under-100-as-banks-try-to-unload-its-data-center-loans/ ；https://x.com/shanaka86/status/2125571105511579924 |
| Michael Burry 放空（2026-12-03 新增） | 2026-01 在 Substack 揭露 Oracle 賣權（1/9 收 $198.52）；7 月報導已平倉，8/6 又在 Substack 揭露以 $144.63 放空 Oracle（同時放空 Nebius）；11/09 報導仍視為持有中。Oracle 11/06 收 $116.10，比 1 月揭露時跌 42% | [報導:Finbold、Crypto Briefing、Yahoo Finance；時間軸各家說法不一] | https://finbold.com/michael-burry-has-been-short-on-oracle-for-over-a-year-heres-how-the-bet-is-doing/ ；https://finance.yahoo.com/markets/stocks/articles/michael-burry-enters-orcl-puts-215255802.html ；https://cryptobriefing.com/michael-burry-closes-oracle-short-position/ |
| 其他 | 股東集體訴訟（2026-02）；內部人出售 ~$1.87B | [報導] | https://www.techtimes.com/articles/316807/20260519/openai-cut-stargates-spending-pledge-14-trillion-600-billion-now-renting-what-it-vowed-build.htm |

> RPO 中 OpenAI 占比：Oracle **未揭露**；以 $300B 合約對 $664B RPO 粗估約 45%。[估計:本資料庫推算]

### 2.3 xAI / SpaceXAI 融資

| 項目 | 數字 | 標記 | 來源 |
|---|---|---|---|
| Series E | $20B @ $230B（2026-01；NVIDIA、Cisco、Tesla 等參與） | [報導:Sacra] | https://sacra.com/c/xai/ |
| GPU SPV（一） | ~$20B lease-to-own：$7.5B 股權（含 NVIDIA 最高 $2B）+ $12.5B 債 | [報導:Bloomberg via Sacra] | 同上 |
| GPU SPV（二） | $5.4B 購 GB200 租給 SpaceX：Apollo 主導 $3.5B 債 + Valor 主導 $1.9B 股 | [報導] | https://jinlow.substack.com/p/what-the-2056-spacex-bond-is-telling |
| SpaceX 併購 | 2026-02 全股票；xAI 估 ~$250B，合併 ~$1.25T（另有 $125B 說法，並列） | [報導:Reuters 等] | https://www.revenuememo.com/p/who-owns-xai |
| SpaceX IPO | 2026-06-12 Nasdaq（SPCX），募 ~$75B，估值 ~$1.75–1.77T | [報導] | https://en.wikipedia.org/wiki/SpaceXAI |
| 新債計畫 | ~$40B（$10B 銀行貸款 + $30B 投資級債），Apollo/Pimco；CDS 據報 194bp 紀錄 | [報導:2026-10，次級] | https://pomegra.io/news/spacex-spcx-q3-2026-earnings-first-profit-in-focus |
| 現金需求 | 2026–2027 最高 ~$120B | [估計:Morgan Stanley] | https://jinlow.substack.com/p/what-the-2056-spacex-bond-is-telling |

### 2.4 CoreWeave 債務與 backlog

| 項目 | 數字 | 標記 | 來源 |
|---|---|---|---|
| Q2 2026 營收 | $2,575M（+112% YoY） | [官方] | https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Second-Quarter-2026-Results/default.aspx |
| Q2 營業損益 | -$49M（GAAP）；調整後 +$128M | [官方] | 同上 |
| Q2 淨損 | -$626M | [官方] | 同上 |
| **Q2 利息費用（淨）** | **$640M**（= 營收的 25%）；Q3 指引 $860–940M | [官方] | 同上；https://www.cnbc.com/2026/08/11/coreweave-crwv-q2-earnings-report-2026.html |
| 總債務 | ~$35.1B（追索 $31.4B + 無追索 $3.7B；本資料庫依資產負債表加總） | [官方] | 同上 |
| 債務本金到期（2026-06-30） | 本金合計 **$35,551M**；2026 下半年 $4,413M、**2027 年 $6,184M**（兩者合計 **$10.6B 在 2027 年底前到期**）、2028 年 $4,416M、2029 年 $2,421M、2030 年 $3,221M、之後 $14,896M | [官方:10-Q] | https://www.sec.gov/Archives/edgar/data/1769628/000176962826000366/crwv-20260630.htm |
| 債務利息拆解（Q2） | 合約利息 $592M（去年同期 $250M）+ 折價攤銷 $45M − 資本化利息 $79M = 債務利息 $558M。損益表「利息費用淨額」$640M 另含融資租賃等。上半年付現利息 $806M（已扣資本化）。浮動利率每 ±100bp，季利息約 ±$30M | [官方:10-Q] | 同上 |
| Q2 融資 | 毛債務 $13.5B；$3.1B 延遲提款定期貸款；Jane Street $1B 策略投資；>$10B 無擔保債與可轉債（含首檔歐元債） | [官方] | 同上 |
| Backlog | $60.7B（2025 年底）→ ~$99B（Q1 2026）→ **~$104B（2026-06-30）**，另 Q3 初新增 >$25B；TechTimes 報 $129B（並列） | [官方] | 同上；https://www.techtimes.com/articles/324054/20260812/coreweave-q2-2026-129b-backlog-grew-296b-six-weeks-despite-50-default-odds.htm |
| 2026 指引 | 營收 $12.4–13.2B；CapEx $35–39B | [官方:財報會議] | https://www.cnbc.com/2026/08/11/coreweave-crwv-q2-earnings-report-2026.html |
| 電力 | 運轉 1.5 GW；簽約 ~3.7 GW | [官方] | 同上 |
| 違約機率 | 市場隱含違約機率約 50%（標題說法，方法未明） | [報導:TechTimes] | https://www.techtimes.com/articles/324054/20260812/coreweave-q2-2026-129b-backlog-grew-296b-six-weeks-despite-50-default-odds.htm |

### 2.5 私募信貸對資料中心放款

| 項目 | 數字 | 標記 | 來源 |
|---|---|---|---|
| 全球資料中心支出 2025–2028 | ~$2.9T；hyperscaler 自有現金流可支應 ~$1.4T，**融資缺口 ~$1.5T** | [估計:Morgan Stanley] | https://www.morganstanley.com/content/dam/msdotcom/en/assets/pdfs/Research_Bridging-Data-Center-Gap.pdf |
| 其中私募信貸 | **>$800B**（以資產基礎融資為主） | [估計:Morgan Stanley] | 同上 |
| 其中公司債 / 證券化 / 股權與 JV | ~$200B / ~$150B / ~$350B | [估計:Morgan Stanley] | 同上 |
| 表外融資與租賃結構 | ~$3T（NVIDIA、Broadcom、Amazon、Alphabet 等） | [估計:Morgan Stanley，via The Edge] | https://theedgemalaysia.com/node/819893 |
| 已發生私募信貸實際放款總額 | **查不到**權威統計 | — | — |
| 代表案例 | Meta Hyperion $27.3B（Blue Owl/Pimco）；Anthropic TPU 機架 $35B（Apollo）；xAI SPV $12.5B + $3.5B 債（Apollo）；Lambda ~$1B 短期私募債（JPMorgan 安排）；Oracle NM $18B 銀團 | [報導] | 見各節 |

### 2.6 Hyperscaler 發債總額

| 期間 | 數字 | 範圍 | 標記 | 來源 |
|---|---|---|---|---|
| 2020–2024 年均 | ~$28B | 五大（MSFT/GOOGL/AMZN/META/ORCL）美元公司債 | [估計:BofA] | https://finance.yahoo.com/news/ai-hyperscalers-drive-higher-us-225314460.html |
| 2025 | ~$121B | 同上 | [估計:BofA] | 同上 |
| 2026 YTD（至 8/10） | ~$220B | 五大 | [估計:BNP Paribas，via Reuters] | https://mlq.ai/news/hyperscaler-bond-issuance-reaches-about-220-billion-as-ai-financing-costs-rise/ |
| 2026 YTD（至 9 月） | >$180B（美元債） | 五大 + SpaceX | [估計:TwentyFour AM] | https://blog.twentyfouram.com/insights/how-hyperscaler-issuance-is-reshaping-the-treasury-curve |
| 2026 YTD | ~$250B | hyperscalers（Bloomberg） | [報導] | https://theedgemalaysia.com/node/819893 |
| 2026 全年 / 2027 預測 | $250B / $400B | | [估計:Goldman Sachs] | https://finance.yahoo.com/news/ai-hyperscalers-drive-higher-us-225314460.html |
| Amazon 2026 | >$92B 等值（多幣別，至 9 月初） | | [報導] | https://blog.twentyfouram.com/insights/how-hyperscaler-issuance-is-reshaping-the-treasury-curve |
| 發行讓價 | 中位數新發讓價 2.25bp（2025）→ 12bp（2026） | | [估計] | https://www.investing.com/analysis/ai-bond-issuance-tests-the-markets-appetite-for-longdated-tech-debt-200680972 |

> 數字因幣別、截止日、是否含 Oracle/SpaceX 而不同，請勿直接相加。

### 2.7 股權融資：缺口開始改由股東分擔（2026-11-03 新增）

| 公司 | 內容 | 時間 | 標記 | 來源 |
|---|---|---|---|---|
| Meta | 最高 **$95B**：$35B 承銷（報導明細約 $22.5B 遠期出售普通股 + 約 $12.5B 強制可轉換特別股）+ $60B ATM。2013 年後第一次發新股；用途是 AI 基礎設施與超級智慧；NVIDIA、AMD、Broadcom 有意認購合計最多 $5B（見第 18 項）。宣布當天早盤 −1.6% | 2026-10-26 | 總額 [官方:Meta 聲明，經 CNBC]；明細 [報導] | https://www.cnbc.com/2026/10/26/meta-stock-offering-ai.html ；https://siliconangle.com/2026/10/26/meta-to-sell-up-to-95b-in-stock-to-finance-ai-infrastructure-buildout/ |
| Oracle | $10B 普通股 + $10B 優先票據；FY27Q1 另已透過 ATM 出售約 $20B 普通股（見 2.2） | 2026-11-02 | [官方:SEC 申報，經 CNBC] | https://www.cnbc.com/2026/11/02/oracle-files-to-sell-20-billion-in-new-stock-bonds-to-finance-ai-buildout.html |
| Alphabet | 2026 前三季 ATM 普通股 $42.9B、強制可轉換特別股 $19.1B（股息率 6.25%），停止買回 | 2026Q3 | 見 `data/L1_hyperscalers.md` | 同左 |

- 意涵：CapEx 缺口的資金來源從「營運現金流 → 發債」再擴大到「發新股」。發新股代表 CapEx 已經超過現金流和舉債的舒適區，稀釋由股東承擔，這也是見頂檢查清單第 2 項「CapEx > CFO」的延伸。
- Meta 選擇增資、不發大額債之後，CDS 從紀錄高點回落。短期內信用市場的壓力移到股東身上，不代表缺口變小。

---

## 三、Neocloud

| 公司 | 營收 | Backlog | 客戶集中度 | 其他 | 標記 / 來源 |
|---|---|---|---|---|---|
| **CoreWeave** | FY2025 $5.13B；Q2 2026 $2.58B；2026 指引 $12.4–13.2B | ~$104B（6/30）+ >$25B（Q3 初） | **Microsoft：35%（2023）→ 62%（2024）→ 67%（2025，應收帳款 68%）**；Q1 2026 最大客戶 45%、第二大 20%（未具名）；管理層目標單一客戶 ≤35% | 大客戶合約：OpenAI 最高 $22.4B；Meta $14.2B（至 2031）+ ~$21B（2026-03，至 2032）≈ $35.2B；Anthropic（2026-04）；NVIDIA $6.3B 回購保證 | [官方:10-K/10-Q；集中度經次級彙整] https://sec-api.io/insights/coreweave-crwv-2026-revenue-analysis-top-customer-concentration-exposure ；https://www.tikr.com/blog/coreweave-revenue-doubled-to-2-1-billion-last-quarter-with-99-billion-in-contracts-already-signed ；https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000222/crwv-20260331.htm ；https://thenextweb.com/news/meta-coreweave-21-billion-ai-cloud-deal |
| **Nebius** | Q2 2026 $582.3M（+454% YoY；另報 $620M 並列）；ARR $3B（6 月底）；2026 指引營收 $3–3.4B、年底 ARR $7–9B | >$40B | Microsoft $17.4–19.4B（2025-09，Vineland NJ，>10 萬顆 GB300）；Meta $3B / 5 年（2025-11） | 調整後 EBITDA $236M（41%）；GAAP 淨損 -$190M；大單預付 50–60% CapEx | [官方/報導:Zacks] https://www.storagenewsletter.com/2026/08/20/nebius-fiscal-2q26-financial-results/ ；https://www.chartmill.com/news/external/121574/nebius-surges-34-post-q2-will-40b-backlog-power-further-growth ；https://www.datacenterdynamics.com/en/news/nebius-signs-3bn-deal-with-meta-says-current-available-capacity-is-sold-out-as-it-targets-25gw-by-end-of-2026/ |
| **Lambda** | 2026 預計 >$1.5B | $15B（6 月）→ **$50B（9 月）** | Microsoft 多十億美元合約（GB300）；NVIDIA 回租 ~$1.5B | 2026-10 擬募最高 $4B（pre $14.5B，Blackstone/Coatue）；IPO 延至 2027 | [報導:Bloomberg/WSJ] https://aiweekly.co/alerts/nvidia-backed-lambda-in-talks-for-3b-pre-ipo-round-at-12b-valuation-as-2026 ；https://letsdatascience.com/news/lambda-pursues-4-billion-pre-ipo-funding-round-909f4022 ；https://datacenterdynamics.com/en/news/microsoft-signs-multi-billion-dollar-cloud-capacity-deal-with-lambda |
| **SpaceXAI（Colossus）** | Anthropic 租金 ~$15B/年 | 至 2029-05 | Anthropic 單一大客戶（90 天可終止） | — | 見 1.1 #16 |
| Nscale | 查不到 | Anthropic $45B（報導）；Microsoft 接手 Narvik 租約 | — | NVIDIA 投資組合公司 | [報導] |

---

## 四、重複計算風險評估

### 4.1 同一筆錢被計算多次的路徑

**路徑 A：股權 → 採購 → 營收（典型循環）**
- Amazon 投資 OpenAI $50B → OpenAI 承諾 AWS $100B → AWS 認列 backlog/營收。Amazon 投出的錢，有相當比例以 AWS 營收形式回流，且同時被計為 (1) OpenAI 融資、(2) AWS backlog、(3) Amazon 的投資資產（未來以評價利得進入淨利）。
- Google 投資 Anthropic → Anthropic 買 TPU → Google Cloud 營收 + backlog $514B；Anthropic 估值上升 → Alphabet 認列鉅額評價利得（Q2 淨利 $112B vs 去年 $28B）。**同一個 Anthropic 成長故事，在 Google 帳上同時出現在營收與非營業利得兩處。**
- Microsoft ↔ OpenAI：OpenAI 2025 年付 Microsoft ~$17.2B（相當於 OpenAI 營收 $13.07B 的 132%），其資金來源大部分是外部股權融資，含 Microsoft 自身早期投資。

**路徑 B：晶片商「投資 / 擔保 / 回購」撐住客戶需求**
- NVIDIA 投資 CoreWeave + $6.3B 回購未售容量 → CoreWeave 用債務買 NVIDIA GPU → NVIDIA 認列營收。若終端需求不足，NVIDIA 自己是最後買家。
- NVIDIA 向 Lambda 回租 GPU，而 Lambda 借錢向 NVIDIA 買 GPU 來履行這份回租合約 —— **NVIDIA 同時是供應商、客戶與股東**。
- NVIDIA 為 OpenAI 的 Ohio 租約擔保最高 $105B（2026-08，10-Q 揭露）：等於 NVIDIA 以資產負債表為 OpenAI 的信用背書，以確保未來 GPU 訂單。這是原 $100B「投資」LOI 失敗後，以「擔保」形式的替代品。
- NVIDIA 權益投資已達 $99B（2026-07），且向客戶回買 $65B 雲端算力（AI cloud $36B + R&D cloud $29B）。
- AMD 以 1.6 億股（約 10%）認股權證換取 OpenAI 6 GW 訂單，另對 Meta 給同等權證 —— 實質是以股權折讓換營收。

**路徑 C：Backlog 層層堆疊**
同一筆 OpenAI 終端支出，可能同時出現在：
1. OpenAI 的「算力承諾」（$1.4T 口徑）；
2. Oracle RPO（$300B / $664B）；
3. Oracle 向 NVIDIA 的 GPU 採購（~$40B）→ NVIDIA 營收；
4. Oracle 向 Crusoe / Vantage / SB Energy 的租約；
5. 若經 CoreWeave：CoreWeave backlog + Microsoft 的 CoreWeave 採購 + Microsoft 對 OpenAI 的 RPO（Microsoft 本身是 CoreWeave 67% 營收來源，而 Microsoft 的部分算力是轉供 OpenAI）。

**粗估規模**：OpenAI 相關的 backlog/RPO 加總 —— Microsoft ~$281B + Oracle ~$300B + AWS $100B + CoreWeave $22.4B + Cerebras $10B ≈ **$700B+**，對照 OpenAI 2026E 營收 $36B 與 2026–2030 累計營收預測 $840B。也就是說，**OpenAI 未來五年預期營收幾乎全數已被既有算力承諾預先「認領」**，而這些承諾的履約能力依賴持續的外部融資（FT：現有資金 2028 年可能耗盡）。[估計:本資料庫推算]

**路徑 D：ARR 毛額 vs 淨額**
- OpenAI ARR $50B（淨額）vs $70B（以 Anthropic 毛額口徑）。若 Anthropic 的 ARR 含經 AWS Bedrock / Google Vertex / Azure 轉售的毛額，則雲端業者的 AI 營收與 Anthropic 的 ARR 之間存在重疊（同一筆客戶付款，雲端認列一次、Anthropic 再以毛額認列一次）。來源：https://finance.yahoo.com/technology/article/openais-annualized-revenue-20-billion-lower-than-prior-investor-estimates-174058048.html

**路徑 E：競爭者互為客戶**
- Anthropic 每月付 SpaceX/xAI $1.25B → 撐起 xAI 外部營收（xAI Q1 2026 AI 分部營收僅 $818M）→ 協助 SpaceX IPO 估值 → SpaceX 發債 $40B 擴建 → 更多 GPU 採購。Anthropic 資金又來自 Amazon/Google 投資。

### 4.2 風險訊號彙整

| 訊號 | 數據 | 意涵 |
|---|---|---|
| 信用市場已開始定價 | Oracle CDS 292bp（11/02，接近高收益債高端；IFR 11/7–13 那期寫約 305bp，日期未註明）、S&P BBB-；Meta CDS 10/22 創紀錄約 115–119bp（年初至今 +177%）；Meta Hyperion 債 91 美分（10/07，到 11/13 都沒有新報價）；新發讓價 2.25→12bp | 債權人要求更高補償，融資鏈最脆弱環節是 Oracle、CoreWeave、SPV；Meta 也開始被重新定價 |
| 融資轉向發新股 | Meta 最高 $95B（2013 年後首次）、Oracle $10B 股 + $10B 債、Alphabet ATM $42.9B + 特別股 $19.1B | 缺口改由股東分擔；供應商（NVIDIA、AMD、Broadcom）認購客戶新股，循環又多一層 |
| 客戶集中 | CoreWeave 67% 來自 Microsoft；Microsoft RPO 32–45% 來自 OpenAI；Oracle RPO 約 45% 估來自 OpenAI | 單一模型公司失速會同時擊中多家 |
| 承諾/營收比 | OpenAI 明確合約 ~$682B ÷ 2026E 營收 $36B ≈ 19x | 履約依賴持續融資 |
| 投資承諾縮水 | NVIDIA $100B → $30B；Stargate $1.4T → $600B（公司目標）；Abilene 擴建取消 | 早期頭條數字不應直接計入需求 |
| 晶片商轉為擔保人 | NVIDIA 擔保 $105B 租約、$6.3B 回購保證；Broadcom 擔保 Anthropic $29B 租約（2026-12 單一報導：Broadcom 對 AI 客戶算力租約的擔保會從約 $1.5B 增到 FY27 年底約 $50B，未核實，見 `L1_nvidia_tsmc.md` 1.3 節）；2026-12-17 報導：Anthropic 洽談約 $17B 債務融資購買 NVIDIA 晶片，Goldman、Apollo、Blackstone 安排，是 NVIDIA $500B 融資框架下第一筆，NVIDIA 可能承擔部分風險，尚在初期 [報導:Bloomberg，經 Reuters 轉述]；10 月 Anthropic 另有 $63B 銀行融資購買 Broadcom 晶片與網通設備 [報導，未核實] | 需求風險從模型公司轉移到供應商資產負債表 |
| 利息侵蝕 | CoreWeave Q2 利息 $640M = 營收 25%，Q3 指引更高 | neocloud 對利率與續約高度敏感 |

---

## 資料缺口

1. **各雲端 RPO 中 AI 實驗室占比**：僅 Microsoft 曾揭露 OpenAI 占 45%（一次）；Oracle、AWS、Google Cloud 未揭露。
2. **Google 對 Anthropic 累計投資與持股比例**：最新數字查不到（NYT 早期 >$3B / ~14%）。
3. **Microsoft 對 OpenAI 實際累計投資**：$13B 為常見報導數字，未見最新官方確認；2026-03 輪 Microsoft 是否參與未揭露。
4. **Google ↔ Anthropic 5 GW TPU 合約金額**：未揭露。
5. **私募信貸實際已放款總額**：僅 Morgan Stanley 前瞻估計，無實際存量統計。
6. **Oracle 總債務**：CNBC 引 2026-08-31 為 $125.34B，舊報導 $111.6B / $130B / $167B 口徑不一，仍未從 10-Q 直接核實。
7. **CoreWeave 2026 具名客戶占比**：Q1 2026 最大客戶 45% 未具名；Q2 數字查不到；OpenAI 占 backlog 比例未揭露。
8. **NVIDIA $99B 權益投資明細**：10-Q 未逐一列出 OpenAI、Anthropic、xAI、CoreWeave 等個別帳面值。
9. **AMD 權證何時歸屬**：首批 MI450／Helios 已在 2026Q3 出貨，OpenAI、Meta 的機櫃已上線；權證開始認列會計影響，但沒有宣布第一批歸屬，公司說 2027 年才給指引。首 GW 何時部署完成也沒有說（2026-11-03 財報，見 `L1_nvidia_tsmc.md` 第 12 節）。
10. **SpaceX $40B 新債與 CDS 194bp**：僅單一次級來源。
11. **Nscale–Anthropic $45B、Lambda backlog $50B**：僅報導，未見官方確認。
12. **Microsoft–OpenAI 營收分成上限金額**：未揭露。
