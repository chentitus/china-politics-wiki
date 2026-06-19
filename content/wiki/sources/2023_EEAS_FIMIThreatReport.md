---
type: source
source_type: report
title: "1st EEAS Report on Foreign Information Manipulation and Interference Threats: Towards a framework for networked defence"
author: European External Action Service (EEAS) StratCom — Strategic Communications, Task Forces and Information Analysis (STRAT.2) Data Team
year: 2023
publisher: European External Action Service (EEAS)
source_file: "Cognitive warfare cyber research/EU_EEAS-DataTeam-ThreatReport-2023..pdf"
pages_read: "full"
status: complete
tags: [FIMI, disinformation, cognitive-warfare, sharp-power, EU, Russia, China, DISARM, STIX, ABCDE, kill-chain, influence-operations]
date_ingested: 2026-06-18
---
# 1st EEAS Report on FIMI Threats（EEAS StratCom 2023）

## 一句話定位 / In One Sentence
歐盟對外行動署（EEAS）首份「外國資訊操弄與干預（FIMI）威脅報告」——一份方法論導向的 pilot，以行為為核心、把網路安全的「擊殺鏈／kill chain」邏輯移植到資訊作戰，並對 2022 年 10–12 月間 100 起 FIMI 事件做標準化分析，提出 ABCDE + DISARM + STIX 三件式分析框架以促成「網路化防禦」。
The EU's first FIMI Threat Report: a behaviour-centred, methodology-first pilot that imports the cybersecurity "kill chain" into the information domain, codes 100 FIMI incidents (Oct–Dec 2022), and proposes a three-part analytic stack (ABCDE framework + DISARM TTP taxonomy + STIX data format) for "networked defence."

## 核心論點 / Core Arguments
1. **以行為而非內容定義威脅 / Behaviour, not falsity, defines the threat**（p.25, 5, 4）：FIMI 是「外國行為者以蓄意、協調方式對資訊環境進行的操弄」，**不要求內容可被證實為假**——故較 [[disinformation]] 同時更窄（限外國行為者）又更廣（不限虛假內容）。判準是「欺騙性／操弄性行為」。
2. **擊殺鏈視角擴充對策工具箱 / Kill-chain expands the countermeasures toolbox**（p.25–26）：把攻擊拆成 planning→preparing→executing→assessing 四階段；在任一步阻斷即可「kill」整次行動，使對策不再僅限事後 debunking。
3. **網路化防禦需要共同語言＋共同資料格式 / Networked defence needs shared taxonomy + data format**（p.27–31）：採用 Pamment 的 ABCDE 框架、DISARM 的 TTP 分類法、STIX 2.1 資料格式，回應 2022《戰略指南針》對 FIMI Data Space 的呼籲。

## 章節結構 / Structure
- Glossary / Executive Summary（p.4–5）
- 1 Introduction（p.7–8）— 社群最佳實務；範圍限俄、中且為公開可歸因之 FIMI
- 2 Focus on Key FIMI Actors（p.9–10）— 俄、中行為者概述
- 3 Pilot Analysis（p.11–24）— 100 起事件：(Threat) Actors / Behaviour (TTPs) / Content / Degree / Effect
- 4 Behaviour-Centred Problem Definition（p.25–26）— FIMI 定義、Kill Chain、分析 vs. 干擾性回應
- 5 Analytical Framework（p.27–31）— Analysis Cycle、DISARM、STIX
- Conclusion / Recommendations / References（p.32–34）

## 重要數據與證據 / Key Data & Evidence
- **樣本 / Sample**：100 起 FIMI 事件，2022/10/1–12/5；共 993 個 observables（平均每事件約 10 個，最高 51 個）（p.11）。
- **行為者 / Actors**：俄羅斯生態系涉入 88 起，中國官方管道 17 起；中俄**聯合操作 5 起**（多為反西方拼貼圖／漫畫，由中國外交與官媒先發、俄方再複用甚至譯成俄文）（p.5, 11）。
- **管道 / Channels**：616 個數位管道參與；其中 245（約 40%）可歸因——俄 207、中 38；非歸因 371（60%）。網路圖逾 600 節點、逾 5700 連結；85% 著色節點為俄（紅）、15% 為中（藍）（p.20–21；Table 1）。
- **推定目標 5D / Presumed objectives**：俄 42% distract、35% distort；中 56% distract、僅 18% distort（p.5, 12）。
- **TTPs**：308 次出現、72 種獨特技術；67% 屬 preparation、20% execution、13% planning。最常用：圖像／影片內容製作、以正式外交管道發布、跨平台轉貼放大（p.13–15）。
- **語言 / Languages**：30 種語言（含 16 種歐盟官方語）。俄方 44% 俄語、29% 英語；**中方 71% 英語、僅 3% 中文**——顯示中國對象為全球受眾而非海外華語人口（p.22；Table 2）。
- **目標實體 / Targets**：77 個獨特實體被鎖定 185 次；烏克蘭 33 次、歐盟 15 次、HR/VP 與美國各 11 次、烏軍 10 次（p.23）。
- **冒充 / Impersonation**：6 起（皆涉烏戰），仿冒 Charlie Hebdo、Titanic、El Jueves 等歐洲諷刺雜誌封面，及 Al Jazeera、Euronews 影片；含 AI 生成配音偽冒「歐洲安全與防務學院」影片（p.16）。
- **對策 / Course of Action**：80% 事件未觸發任何回應；28 項對策中 50% 為「駁斥聲明（Statement of Refutal）」，debunking 僅 3 起（p.24；Table 3）。

## 重要引文（verbatim + 頁）/ Key Quotations
- 「Foreign Information Manipulation and Interference (FIMI) describes a mostly non-illegal pattern of behaviour that threatens or has the potential to negatively impact values, procedures, and political processes. Such activity is manipulative in character, conducted in an intentional and coordinated manner... by state or non-state actors, including their proxies inside and outside of their own territory.」（p.25, Glossary p.4）
- 「The deciding factor for whether something can be considered FIMI is not false or misleading content, but deceptive or manipulative behaviour.」（p.25）
- 「China is a multifaceted FIMI actor with an arsenal that is diverse and includes various tactics. Its activities range from benign – public diplomacy – to clearly illegitimate – intimidation and harassment of critical voices...」（p.10）
- 「There is no longer any distance between the Kremlin's diplomatic and FIMI arms.」（p.9）
- 「We need to work with democratic partners around the world to fight information manipulation by authoritarian regimes more actively.」— Josep Borrell, HR/VP（p.5）

## 與其他來源的關係 / Relations to Other Sources
- 提供 EU 官方的 **[[disinformation]]** vs. misinformation vs. FIMI 三分法，可作本庫 [[disinformation]] 概念頁的權威定義錨點。
- FIMI 的「行為核心＋擊殺鏈」與 [[cognitive-warfare]] 研究互補：本報告把焦點從「敘事內容」移到「攻擊行為流程」，是認知作戰可操作化的一種路徑。
- 對中國「外交管道＋官媒＋付費網紅＋境外審查＋恫嚇異見」的雙重性（既宣傳自我、又壓制競爭聲音）描述，連結 [[sharp-power]] 的銳實力論述（壓制／滲透而非吸引）。
- 中俄資訊生態系「趨同（convergence）」——中方先發、俄方放大（如美國在烏生物實驗室陰謀論）——為威權協作研究提供經驗證據（p.10–11）。

## 待釐清 / Open Questions
- 樣本僅 100 起、66 天，作者自陳**不可外推為一般趨勢**（Disclaimer, p.5）；中國事件僅 17 起，統計推論力有限。
- 「歸因」依賴開源與第三方判定，方法細節（如 state-linked 之機密來源）未公開，外部不可複核。
- 報告聚焦 analysis 而非 response；對策有效性、規範正當性（如挑戰網路匿名是否合比例）僅點到（p.26）。
- 中方 71% 英語、距離「海外華語審查」描述之張力如何調和，值得後續驗證。
