---
title: 當銀行業務跑進「機器速度」，舊流程與舊風控接得住嗎？
subtitle: 麥肯錫《2026 全球銀行業年度報告：精準與速度》深度導讀
date: 2026-12-13
language: zh-Hant-TW
og_image_alt: 傳統銀行金庫與現代人之間穿梭的 AI 代理軌道概念圖
sources:
  - type: 報告（11 月完整版）
    title: Global Banking Annual Review 2026: Precision with speed (November 2026, 51 pp.)
    url: https://www.mckinsey.com/industries/financial-services/our-insights/global-banking-annual-review#/
  - type: 報告（5 月預覽版）
    title: Global Banking Annual Review 2026: Precision with speed (May 2026 Preview, 28 pp.)
    url: https://www.mckinsey.com/~/media/mckinsey/industries/financial%20services/our%20insights/global%20banking%20annual%20review/global-banking-annual-review-2026-precision-with-speed_final.pdf
  - type: 監理文件
    title: NYDFS Industry Letters — Request for Information Regarding Consumer-Facing Agentic AI (2026-12-03)
    url: https://www.dfs.ny.gov/industry_guidance/industry_letters
  - type: 台灣監理
    title: 金融監督管理委員會（2026-10-13 發布《金融業運用代理AI安全諮詢文件》）
    url: https://www.fsc.gov.tw/ch/index.jsp
---

# 當銀行業務跑進「機器速度」，舊流程與舊風控接得住嗎？

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

2025 年，全球銀行業賺進 1.3 兆美元淨利，年增 7%，再次拿下所有產業的第一名；銀行帳上還多留了約 9,000 億美元的餘裕自由現金流（5 月預覽版依當時樣本初估為 8,530 億美元）。但打開資本市場的估值表，銀行業的本淨比（P/B）與本益比（P/E）依舊排在所有產業最後一名；依 5 月預覽版數據，有形股東權益報酬率（ROTE）也開始從 2024 年的 12.4% 滑落到 2025 年的 11.8%。

投資人高興領了股利，卻不買單長期的成長故事。過去銀行靠著「高利率」與「客戶懶得搬家」賺錢；但當 AI 代理把搜尋、比價、轉帳與開發速度全部推向**機器速度（machine speed）**，銀行真正要煩惱的，是原本的審批流程、資安邊界和資本配置撐不撐得住接下來的連鎖衝擊。

這篇導讀整合麥肯錫 [2026 年 5 月預覽版（28 頁）](https://www.mckinsey.com/~/media/mckinsey/industries/financial%20services/our%20insights/global%20banking%20annual%20review/global-banking-annual-review-2026-precision-with-speed_final.pdf)與 [2026 年 11 月完整版（51 頁）](https://www.mckinsey.com/industries/financial-services/our-insights/global-banking-annual-review#/)，沿著「效率加速 → 入口轉移 → 流程斷層 → 風控重寫」拆解報告的實證數據，並在文末補上報告發布後近一個月的產業動向與台灣金融資安對照。

[[GH_INDEX_CARDS_SLOT]]

## 1. 獲利創高之後，銀行的錢從哪裡賺？

先把帳面拆開來看。截至 2025 年，全球金融系統中介的資金總量達到 468 兆美元，但**停留在銀行資產負債表內的比重，已經從 2022 年的 44% 降到 2025 年的 40%**。真正撐起獲利的，是交易銀行與通路分銷——這兩塊佔銀行總營收 47%，卻貢獻了 **57% 的獲利**；相較之下，傳統資產負債表業務佔營收 53%，僅貢獻 43% 獲利。

麻煩的是，新進者切的也正是這幾塊。

[[MCK_CHART:g7q4m2xe]]

麥肯錫用兩個指標幫全球銀行業畫了一張新地圖（見上圖）：縱軸是「金融去中介程度」（表外零售投資、保險與機構管理資產佔表內外總業務量的比率），橫軸是「核心銀行成本率」（營業費用佔平均資產比率，越往右成本越低）。

- **北美與西歐澳紐**：美國去中介程度超過七成（72.0%），仰賴資本市場與財富管理；北歐的瑞典、芬蘭則把表外比重拉高到約六成到六成六，同時維持約 0.89%–0.98% 的低成本率。
- **東亞及太平洋（含台灣）**：整體高度依賴資產負債表存放款與企業融資，但營運成本極低。在 11 月版圖的精確數據中，**台灣的去中介程度是東亞最高（44.3%），核心成本率僅 0.79%，低於星、韓，高於日、中**，呈現「成本精簡、表外投資商品比重不低」的結構。
- **環球全能銀行退場**：過去十年花旗退出 13 個消費金融市場、匯豐縮減據點，全球前 20 大市值銀行（不含陸銀）中的「全球型全能銀行」從 2005 年 10 家、2015 年 6 家，縮水到 2025 年只剩 **4 家**，改由星展（DBS）、BBVA、OTP 這類區域平台銀行補上。

與此同時，純網銀（Neobank）與成熟金融科技公司已經跨過實驗期。全球前 1,000 大 Fintech 佔千強銀行與 Fintech 總營收的比例，從 2021 年 10% 升至 2025 年 **17%**，總市值卻已達千強銀行的 **37%**；美國 2025 年銀行執照申請件數也從前一年 1 件跳升到 **21 件**。依 11 月完整版數據，Revolut 客戶達 8,000 萬戶（ROE 約 35%，5 月版揭露員工約 1.2 萬人）、Nubank 客戶達 1.47 億戶（ROE 逾 30%，5 月版揭露員工約 1 萬人），客戶做到這麼大，ROE 還能有三成以上。

[[MCK_CHART:x4t9h2mf]]

## 2. 為什麼這一次，銀行沒有 15 年寬限期了？

過去二十年，銀行業在網路與智慧型手機浪潮裡總是走得比零售、媒體慢，卻沒出大事，背後有一個結構性的保護傘——報告稱之為**「技術寬限期悖論（grace period paradox）」**。

在傳統銀行裡，貢獻最多營收與獲利的是 55 歲以上的高價值客群；這群人數位化速度同樣偏慢，讓銀行可以從容地花 **15 年**才讓 45% 的美國勞動人口轉進數位銀行。但這個緩衝帶把銀行拖進另一個成本泥淖：實體分行只收掉兩到三成，電話客服、網銀、App、AI 聊天機器人卻一層層疊上去。結果美國銀行業的科技支出高於接下來四個產業的總和，2010 至 2022 年的全要素生產力（TFP）卻排在所有產業後段班。

[[MCK_CHART:k3r8v5ny]]

**這一次沒有寬限期了。**生成式 AI 只花兩年就讓 45% 的美國勞動人口採用（2025 年升至 55%），而且年長族群與年輕族群幾乎同步上車。歐洲 2025 年零售銀行調查（n=21,000）也顯示，Fintech 在淨滿意度領先傳統銀行 24 個百分點（39 vs. 15），連長期被銀行視為護城河的「信任分數」也被以 8.3 比 7.9 反超。

## 3. 客戶還在銀行開戶，做決定的已經是外部 AI

![外部 AI 代理站在客戶與銀行之間](images/illustration-agent-intermediary-16x9.webp)
*圖：當外部 AI 代理站在客戶與銀行之間接手比較與決策，傳統金庫正退居背景的資金軌道。*

麥肯錫在 2026 年 6 月針對 13 國、46,000 名零售銀行客戶做的調查，直接畫出入口轉移的幅度：

[[MCK_CHART:b4n8w3ct]]
- 92% 受訪者知道生成式 AI，**23% 已經用來處理銀行與理財問題**。
- 在這群用 AI 處理財務的人裡面，**74% 直接使用 ChatGPT、Claude 或 Gemini**，是銀行自家聊天機器人（37%）的兩倍。
- 在受訪的 AI 使用者裡，**72% 願意授權 AI 代理執行至少一項金融任務**，但大多數人希望代理「動手前先詢問」，且**把自動授權上限壓在 500 美元**。
- **信任還在，但耐心有限**：在 AI 使用者當中，62% 仍優先想用主往來銀行提供的 AI 工具；不過約半數坦言，如果自家銀行的 AI 不夠好用，就可能改用第三方金融 App。

> 重點：交易最終還是回到銀行帳上結算，但決定「錢放哪個帳戶、怎麼搬移資金」的對話，越來越常在銀行系統外面發生。

這直接打中銀行最依賴的利潤池。全球零售銀行約有六成營收來自淨利息收入，過去全靠客戶「懶得天天比利率」的惰性紅利；但 AI 代理能即時監測餘額、自動把閒錢掃進高息帳戶，繳費前再自動撥回支票帳戶。報告引述前一年模型指出，只要 **5% 到 10%** 的支票存款因此搬動，全產業存款獲利就可能掉 **20%**。

更現實的是，許多銀行宣布要「封鎖外部 AI 代理」，但麥肯錫旗下 QuantumBlack 實測發現，現在有些代理已能模擬人類滑鼠點擊行為，連金融機構最新的防禦牆都偵測不到。面對這層新中介，目前浮現兩種早期做法：被動透過 Plaid 這類介面當外部 AI 的**資料來源（Data Source）**，或是像西班牙 BBVA 主動把產品查詢做進 ChatGPT 裡當成**新門市（Storefront）**；報告另提出生成式引擎優化（GEO）與銀行系認證機制（例如假想的「Sign in with Zelle」）等可能的守法。

至於穩定幣，報告則給出相對冷靜的數字對照：市場喊出 2030 年達 4 兆美元的預測，但目前全球流通量約 3,000 億美元、2025 年實質支付活動約 4,000 億美元，與全球整體金流相比仍小；不過隨著使用增加，企業未來可能不必保留那麼多用於跨境支付的現金緩衝。

## 4. 跨產業八成受訪者變快了，為何只有 6% 認為 AI 顯著貢獻獲利？

鏡頭轉回銀行內部。麥肯錫追蹤 52 個 Agentic AI 案例，估算出的回報數字很誘人：平均投資回收期約 **10 個月**、三年期 ROI 約 **2.9 倍**——例如某銀行投 3,000 萬美元用代理做主機程式碼現代化，預計年省 2,500 萬美元；另一家投 3,200 萬美元自動化內控系統，預計年省 5,000 萬美元。

但換成跨產業的「2026 State of AI」調查，卻出現一個明顯落差：**80% 跨產業受訪者看到個人生產力提升，卻只有 6% 認為 AI 對息前稅前利潤（EBIT）產生顯著貢獻。**

![跨產業八成受訪者變快，為何只有 6% 認為顯著貢獻獲利？](images/fig-value-gap-zh.svg)
*圖：個人省下的零碎時間若沒有接上流程重設，就進不了損益表；銀行真正的門檻在於建置機構智慧三層護城河。*

單一工作變快了，整條流程沒跟著改：
1. **零碎時間不能變現**：代理把單項作業時間壓縮約 60%，但員工每天省下一兩小時零碎時間，沒辦法直接轉成成本下降。
2. **報告變快，委員會還是禮拜四才開**：授信備忘錄幾分鐘寫完，依然得卡在每週一次的人工審查會。跨產業中僅約四分之一導入生成式 AI 的企業真正重設計過營運流程。
3. **只算使用人數，不看業務成果**：許多銀行只追蹤「多少員工用了 AI」，沒有重組角色。麥肯錫 2026 年 5 月針對 334 位產品與工程主管的調查顯示，**有重設角色與工作流的團隊，成為頂尖加速器的比例達 40%，沒改組織的團隊只有 27%**。

當所有銀行都能買到同一顆前沿大模型，報告用 F1 車隊比喻：就算大家用同一具賓士引擎，決定冠軍的是底盤、遙測數據與進站換胎速度。對銀行來說，這座底盤叫做**「機構智慧（Institutional Intelligence）」**的三層結構：
- **資料層（Data）**：Customer 360、Credit 360 這類代理可直接調用的可靠資料產品（48% 受訪銀行高管把「資料就緒度」排在導入障礙第一名）。
- **脈絡層（Context）**：在資料送進模型之前，先把客戶帳戶、法律義務與存取權限映射清楚，讓所有代理看到同一套事實。
- **判斷力編碼（Judgment, encoded）**：把資深授信官沒寫進作業手冊的經驗轉成可重用規格——例如星展銀行（DBS）2026 年 8 月把這三層架構推給約 1,500 名企業金融行員，讓代理直接草擬可送審的授信報告。

組織節奏也得跟著改。領先銀行把兩週一次的 Sprint 與繁瑣會議儀式，縮成 1 到 2 天的短循環搭配代理夜間執行，並成立專門拆解端到端任務的**「Agentic Mission Factory（代理任務工廠）」**。

「一人代理公司（one-person agentic company）」也值得銀行留意：這類靠少數人類把關、其餘交給代理運作的極簡新創，未來同時會是銀行的企金客戶、對手與內部挑戰者單位的藍圖。

## 5. 業務跑進「機器速度」，WORTH 控制平面怎麼接住？

當代理開始夜間自動寫程式、跨系統查帳甚至發起支付，風險與成本的性質也跟著突變。

首先是算力帳單。麥肯錫指出，代理式工作負載會讓 **token、算力與 AI 維運支出最高達到人力成本的 20%**。許多人想靠「把簡單問題導向小模型」省錢，卻容易撞上一個架構悖論：**要判斷這筆查詢簡不簡單，往往得先用昂貴的前沿大模型看過才知道**，這時再轉給小模型可能就不划算。所以帳要用 AI FinOps 管，路由怎麼兼顧品質和成本，得在架構設計時決定。

更迫切的是安全邊界。**FBI 在 2025 年首度將 AI 相關犯罪單獨列項統計，回報損失約 9 億美元。**過去的對話詐騙受限於駭客人工精力，現在機器的邊際對話成本不到一美分，攻擊方可能同時發動百萬條個人化對話，防禦方卻還用人工速度回應。而在銀行內部，一個擁有帳戶或支付「寫入權限」的代理，本質上就是新型態的內部人——但現行替人類員工設計的四眼覆核（four-eyes）與事後抽樣稽核，完全追不上機器速度。

![機器速度風險與「WORTH」單一控制平面](images/fig-worth-plane-zh.svg)
*圖：將權限、可觀測性、負責任 AI、Token 成本與幻覺控制整合成單一控制平面 WORTH，並對照外部犯罪與金管會諮詢文件。*

報告建議用一個包覆銀行 8 層技術架構（L1–L8）的單一控制平面，把成本、安全與合規管起來——**WORTH**：
- **W（Walls 權限牆）**：嚴格區分讀取與寫入權限，讀帳可以自動做，動撥資金或高風險變更必須等人類簽核。
- **O（Observability & orchestration 可觀測與協調）**：每一次代理執行都要留下完整日誌與可重播軌跡，中央控制台隨時能限流或復原。
- **R（Responsible & resilient AI 負責任與韌性 AI）**：輸入與輸出皆經合規、偏誤與安全檢核，一旦控制失效立即切回安全備援。
- **T（Tokenomics 經濟治理）**：每條工作流按 token、模型與工具呼叫計價，在品質達標的前提下路由到最省成本的模型。
- **H（Hallucination control 幻覺控制）**：輸出前對照核准來源檢查，找不到依據與引用的回答一律攔截不放行。

## 6. 三速組織與資本配置的四個槓桿

銀行不可能、也不該把所有部門都推到新創的速度。報告從 2016–2025 年全球近 30 萬項金融產品整理出的趨勢顯示，銀行與 Fintech 約 **70%** 的新點子集中在熱門領域，其中約 **10%** 屬於動能高、滲透低且實績有限的區間，AI 與數位資產明顯偏在這一塊——如果用同一套節奏管核心帳務與高風險實驗，不是創新卡住，就是核心系統出事。

[[MCK_CHART:p6w2c9ha]]

因此，銀行需要**「三速組織（Multispeed Banking）」**：
- **Fast（日常業務，報告預期成功率 >90%）**：核心系統現代化、客服與營運副駕，直接嵌進既有流程與合規框架內加速。
- **Faster（孵化與加速器，預期成功率約 50%）**：獨立戰情室與外部結盟，開發代理對代理交易、Agentic 商務、AI 理財顧問與代幣化商品。
- **Fastest（種子與研發，預期成功率約 20%）**：在實驗室／沙盒環境中進行小額多案押注，探索自主金融、主權 LLM、智慧合約與量子計算應用。

而在業務全面 AI 化的同時，報告第三章認為，有件事銀行能做、也該做得比 AI 新創好：**資本管理**。

[[MCK_CHART:u9p6w3rb]]

過去十年，全球銀行業 ROE 從 10% 升到 13%，營收與成本改善貢獻了 2.0 個百分點，風險密度下降貢獻 1.8 個百分點，降低備抵呆帳貢獻 0.3 個百分點，提高資本比率則拖累 1.2 個百分點。

但接下來，監管與 AI 正在重寫各產品線的風險報酬結構。麥肯錫估算，2025 到 2028 年，全球銀行業平均 ROE 光靠產業與監管順風，就有機會升至 **15.3%**（+2.3 個百分點）；五個主要市場中只有英國的風險調整後報酬預期下滑，而主動配置資本足以把跌幅補回來。報告指出，透過以下四個槓桿主動管理資本的銀行，可望再多拿 **1.4 個百分點 ROE 溢價，達到 16.7%**（報告預估區間為 15–18%）：
1. 修正既有投組的風險權數資產（RWA）精準度。
2. 新承作透過定價與結構化內建資本效率。
3. 主動把資本輪動到高報酬產品與區域。
4. 用 AI 工具擴大報酬率。

[[MCK_CH3_MORE_CHARTS]]

## 7. 後續發展：報告發布後的一個月（2026-11-17 → 12-13）

這份完整報告於 2026 年 11 月 17 日發布後不到一個月，市場與監理端有兩件事和報告的提醒對得上：

1. **支付基建延續報告提到的代理布局**：延續報告裡提到的支付網標準化方向，Visa 透過 [Visa Intelligent Commerce](https://usa.visa.com/about-visa/newsroom/press-releases.html) 與 Agentic Ready 計畫讓發卡、收單與商戶測試代理發起的交易驗證與代幣化，Stripe 與 Mastercard、OpenAI 也相繼推進代理金流與錢包授權架構。
2. **監理機關開始徵詢意見**：2026 年 12 月 3 日，[紐約州金融服務署（NYDFS）](https://www.dfs.ny.gov/industry_guidance/industry_letters)正式發布面向消費者的 Agentic AI 徵詢意見書（*Request for Information Regarding Consumer-Facing Agentic AI*），公開徵求意見至 2027 年 2 月 16 日，徵詢各界針對代理誤判或未經授權交易的責任歸屬、消費者授權驗證與網路安全防護的意見。

## 8. 各家怎麼看這份報告：共識、工程盲點與方法論保留

麥肯錫的報告發布後（包含 5 月預覽版與 11 月完整版），銀行分析師、Fintech 觀察家、系統架構廠商與亞太媒體很快給出不同角度的回應。把這些聲音擺在一起看，能幫我們抓出報告裡沒明說的限制與落地摩擦：

- **商業模式共識：1.3 兆獲利掩蓋了「慣性稅」瓦解**
  英國金融科技評論人 Chris Skinner 在 [*The Finanser*](https://thefinanser.com/2026/06/mckinseys-global-banking-review-2026-richer-than-ever-and-more-threatened-than-ever)（2026-06）直指，這份報告最大的價值在於戳破帳面假象——銀行過去的高獲利，很大一部份來自客戶懶得比價搬錢的「轉換摩擦」（customer inertia）；一旦代理式 AI 能自動跨行搬運資金、重談利率，銀行就會從「關係生意」退回「即時比價市場」。他也補了一句重話：「你不可能在笨拙的基礎設施上，蓋出智慧銀行（you cannot build intelligent banking on dumb infrastructure）。」

- **方法論保留：52 個案例的 ROI，別忘了誰在賣顧問案**
  在 [CFA Society UK 投資專業社群討論](https://connect.cfauk.org/discussion/mckinsey-co-global-banking-annual-review-nov-2026-ai-disruption-dividend)（2026-11）中，評論者肯定 74% 客戶轉向通用模型、以及 5–10% 活存搬移就可能吃掉 20% 存款獲利的風險拆解；但同時明確提醒讀者，報告中「平均 10 個月回收、三年期 ROI 2.9 倍」的數字，樣本只有 **52 個代理式 AI 案例**，且麥肯錫本身就是販售銀行轉型顧問服務的機構，存在潛在利益衝突（conflict of interest），解讀這些樂觀回報基準時，不能當成產業平均值照單全收。

- **工程落地卡點：模型沒卡關，卡住的是核心整合層與資料血緣**
  報告不斷強調「速度」，但企業軟體與架構顧問端看的是舊系統怎麼接。SAP 在 2026 年 11 月底的[銀行轉型架構評論](https://www.sap.com/belgie/blogs/why-every-banking-transformation-runs-through-the-integration-layer)指出，多數銀行 AI 專案停在試點，問題往往不在模型能力，而在老舊核心系統與資料層打不通；他們反對高風險的全面汰換核心（rip-and-replace），主張改用 API 與事件驅動整合層做混合現代化。德國資料架構顧問 [SIMO GmbH](https://simo-online.com/en/blog/future-of-banking-mckinsey)（2026-12）則從歐盟 EU AI Act 監理現場補充：銀行手上有乾淨、可稽核的歷史資料確實是先發優勢，但前提是業務架構與資料血緣先理清，否則「機器速度」只會放大合規風險。

- **亞太與台灣現場：存款保衛戰、預算紀律，以及「單點百花齊放」**
  新加坡 [*The Business Times*](https://www.businesstimes.com.sg/wealth/wealth-investing/future-of-finance-2026/banks-enter-critical-era-ai-adoption)（2026-11）與 [*Asian Banking & Finance*](https://asianbankingandfinance.net/banking-technology/in-focus/banks-lose-tech-adjustment-grace-period-ai-adoption-surges)、印度 [*Fortune India*](https://www.fortuneindia.com/technology/ais-rapid-rise-leaves-banks-with-little-time-to-protect-deposits-as-customer-behaviour-shifts/174659)（2026-12）都把焦點放在「預算紀律與存款防線」：深口袋大型銀行能直接砸資本建代理基建，但區域與中型銀行必須在有限預算下守住高利敏感存款；*The Business Times* 也並陳 BCG 的產業估計（預估到 2030 年，全球零售銀行光靠 AI 就有機會創造每年 3,700 億美元的潛在獲利），顯示兩大顧問巨頭對長期規模有共識，但執行門檻全在組織調整。回到台灣，[*TechOrange 科技報橘*](https://techorange.com/2026/12/12/global-banking-annual-review/)（2026-12-12）在解讀這份報告時點出一個貼近本土的現象：台灣金融業目前的 AI 導入多半還停在「單點百花齊放」（各自做客服、內部摘要或輔助寫程式），距離麥肯錫要求「由上而下重構端到端流程與全量即時風控」，還有一段組織治理的路要補。

## 9. 延伸對照：台灣金融與資安合規實務

把麥肯錫這份報告拉回台灣的金融與資安現場，兩個結構對照特別值得注意：

- **台灣在區域座標上的機會與壓力**：從 11 月版的〈2026 全球銀行業區域業務模式圖〉來看，台灣去中介程度達 44.3%、核心成本率僅 0.79%，代表台灣銀行業底盤精簡、表外管理資產比重在東亞並不低；不過這次消費者調查的 13 國不含台灣，外部 AI 對本地客戶黏性的實際衝擊仍待觀察。
- **WORTH 控制平面與金管會 2026/10 諮詢文件互相呼應**：[金管會於 2026 年 10 月 13 日發布《金融業運用代理AI安全諮詢文件》](https://www.fsc.gov.tw/ch/index.jsp)徵求外界意見，兩個重點與麥肯錫 WORTH 方向相近：
  - **把代理 AI 視為「具行動能力的非人類身分」**：對應 WORTH 的 `Walls` 與 `Observability`，參考零信任原則（不預設信任、持續驗證、最小權限、全程可追溯）。
  - **三軸風險分級採「就高不就低」**：從「資料敏感度」「動作影響」「能力邊界／可擴散性」三個維度定級。本文建議的做法是，唯讀查詢與草擬分析可放在低風險區；一旦代理要跨系統呼叫工具、改動資料或觸發金流，就必須拉高到強制人工覆核與獨立監控的高風險層級。

台灣金融機構接下來得練的是：流程變快之後，零信任和追溯紀錄仍要守得住。

## 製作說明

本導讀由 AI 模型整理，未經人工逐句校稿：Codex（`gpt-6.1-terra`）整理來源、撰寫主文與繪圖／生圖，Claude Code（`sonnet`）與 AGY 協助事實查證、外部評論彙整與總編輯審查。內容整合 2026 年 5 月預覽版與 11 月完整版兩份英文報告（5 月版撰寫時，樣本銀行僅約 60% 公布 2025 年財報），部分細節已節略；圖表係依原報告數據轉譯為繁體中文，僅供研究導讀使用。

## 來源清單

- [Global Banking Annual Review 2026: Precision with speed](https://www.mckinsey.com/industries/financial-services/our-insights/global-banking-annual-review#/)，McKinsey & Company，2026-11-17（含 51 頁完整版報告與互動圖表）。
- [Global Banking Annual Review 2026: Precision with speed (May 2026 Preview, 28 pp.)](https://www.mckinsey.com/~/media/mckinsey/industries/financial%20services/our%20insights/global%20banking%20annual%20review/global-banking-annual-review-2026-precision-with-speed_final.pdf)，McKinsey & Company，2026-05。
- [NYDFS Industry Letters — Request for Information Regarding Consumer-Facing Agentic AI](https://www.dfs.ny.gov/industry_guidance/industry_letters)，New York State Department of Financial Services，2026-12-03。
- [Visa Newsroom — Visa Intelligent Commerce / Agentic Ready](https://usa.visa.com/about-visa/newsroom/press-releases.html)，Visa，2026-11。
- [McKinsey's Global Banking Review 2026: richer than ever and more threatened than ever](https://thefinanser.com/2026/06/mckinseys-global-banking-review-2026-richer-than-ever-and-more-threatened-than-ever)，Chris Skinner（*The Finanser*），2026-06-05。
- [McKinsey & Co - Global Banking Annual Review Nov 2026 - AI Disruption Dividend](https://connect.cfauk.org/discussion/mckinsey-co-global-banking-annual-review-nov-2026-ai-disruption-dividend)，CFA Society UK Technology and Innovation Community，2026-11。
- [Why every banking transformation runs through the integration layer](https://www.sap.com/belgie/blogs/why-every-banking-transformation-runs-through-the-integration-layer)，SAP，2026-11-30。
- [What McKinsey's 2026 banking review says about growth, risk, and AI](https://simo-online.com/en/blog/future-of-banking-mckinsey)，SIMO GmbH，2026-12-06。
- [Banks enter a critical era of AI adoption](https://www.businesstimes.com.sg/wealth/wealth-investing/future-of-finance-2026/banks-enter-critical-era-ai-adoption)，*The Business Times*，2026-11-18。
- [Banks lose tech adjustment grace period as AI adoption surges](https://asianbankingandfinance.net/banking-technology/in-focus/banks-lose-tech-adjustment-grace-period-ai-adoption-surges)，*Asian Banking & Finance*，2026-11。
- [AI's rapid rise leaves banks with little time to protect deposits as customer behaviour shifts](https://www.fortuneindia.com/technology/ais-rapid-rise-leaves-banks-with-little-time-to-protect-deposits-as-customer-behaviour-shifts/174659)，*Fortune India*，2026-12-09。
- [麥肯錫《2026 全球銀行業年度報告》解析](https://techorange.com/2026/12/12/global-banking-annual-review/)，*TechOrange 科技報橘*，2026-12-12。
- [金融監督管理委員會全球資訊網（2026-10-13《金融業運用代理AI安全諮詢文件》）](https://www.fsc.gov.tw/ch/index.jsp)，中華民國金融監督管理委員會，2026-10-13。
