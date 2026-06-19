---
type: source
source_type: article
title: "Strategic Framing Matters But Varies: A Structural Topic Modeling Approach to Analyzing China's Foreign Propaganda About the 2019 Hong Kong Protests on Twitter"
author: "Maggie Mengqing Zhang; Xiao Wang; Yang Hu"
year: 2021
publisher: "Social Science Computer Review, 2023, 41(1): 265–285（online 2021）"
source_file: "Chinese social media and foreign policy/zhang-et-al-2021-strategic-framing-matters-but-varies-a-structural-topic-modeling-approach-to-analyzing-china-s-foreign.pdf"
pages_read: full
status: complete
tags: [foreign-propaganda, state-media, strategic-framing, hong-kong-protests, structural-topic-modeling, twitter, discourse-power, sharp-power, disinformation]
date_ingested: 2026-06-18
---
# 戰略框架很重要、但因人因平台而異（Zhang, Wang & Hu 2021）

## 一句話定位 / In One Sentence
用結構主題模型（STM）分析 13 個中國官媒 Twitter 帳號在 2019 香港反修例抗議期間的 14,412 則英文推文，發現官媒對外宣傳的「戰略框架」並非鐵板一塊——其框架選擇隨**官媒科層級別**與**推文互動率（engagement）**而系統性變化（pp. 265–266, 281）。
A structural-topic-modeling study of 14,412 English tweets from 13 Chinese state-media accounts on the 2019 HK protests, showing that state-media strategic framing is heterogeneous and varies systematically by bureaucratic rank and by tweet engagement.

## 核心論點 / Thesis
- 官媒的對外宣傳沿用「抗議典範（protest paradigm）」（Chan & Lee 1984）：以衝突為主、負面語調，目的在化解動盪、維護現狀（p. 278）。
- 兩大總體傳播策略：**(1) 內外有別（insider–outsider）**——把港府、親北京人士、愛國市民列為「內」，把激進示威者、泛民政客、支持抗議的西方政客列為「外」；**(2) 因果與後果的解釋服務於國家**——強調抗議的負面後果並把責任歸於西方（pp. 267–268, 278）。
- **關鍵發現「Strategic framing matters but varies」**：對外宣傳機器**非同質（not homogenous）**。高科層官媒（CGTN、新華、人民日報、央視、中國國際廣播、光明日報）顯著更常用「衝突與暴力」「批評西方為幫兇」（內外有別策略）；低科層官媒（中國日報、環球時報、China.org.cn、中新社、北京周報、Sixth Tone、財新）則顯著更常用「社會與經濟破壞」框架（強調後果）（pp. 279–280, Figure 2, all p < .01）。
- **接收端同樣異質**：情緒/煽動性內容（暴力衝突、愛國情緒、批評西方干涉）出現在高互動推文；訴諸穩定秩序、社經損失的內容則多在低互動推文（pp. 280–281）。官媒越來越看重線上互動指標，可能反過來形塑其框架選擇與守門角色弱化（p. 281）。
- 相關理論支架：networked authoritarianism（MacKinnon 2011）、「論述權威的科層（a hierarchy in discursive authority）」（Zhao 2008, p. 260）、政治對齊（Sparks 2010）、Entman (1993) 四要素框架包。低科層官媒因商業化與尋找「niche」而獲較大論述空間，可略偏離官方話語（pp. 268–269, 280）。

## 重要數據與證據（STM 方法）/ Key Data & Evidence
- **語料**：13 個經查證的官媒組織帳號；2019/6/1–2019/11/30；含 "Hong Kong"/"HK" 關鍵詞、排除非英文後共 **14,412 則推文**（pp. 270–272, Table 1）。高科層帳號發 5,346 則、低科層發 9,066 則（p. 272）。
- **方法**：Structural Topic Modeling（Roberts et al. 2014），相對 LDA 的優勢是可納入文件層級 metadata（covariates）影響**主題流行度（topical prevalence）**與**主題內容**（pp. 272–273）。兩個 covariate：`BureaucraticRank`（次部級以上=1）、`Engagement`（互動率 > 中位數 0.15‰ =1）（p. 273）。
- **互動率定義**：(轉推+評論+讚)÷追蹤者數（以追蹤者數代理 impressions，因 API 不提供 impressions）；mean = 0.34‰，median = 0.15‰（p. 272）。
- **選 K**：以語意連貫性與排他性初篩，重詮釋力而非擬合優度；測 K = 25–50，選 **30 個主題**模型（p. 273）。
- **六大戰略框架（占比）/ Six strategic frames**：① 衝突與暴力 Conflicts and violence（6 主題, 26.05%）；② 呼籲穩定與秩序 Calling for stability and order（6, 19.61%）；③ 邊緣化抗議 Marginalizing protests（5, 15.28%）；④ 批評西方為幫兇 Criticizing the West as accomplices（4, 14.15%）；⑤ 去正當化抗議 Delegitimizing protests（5, 13.84%）；⑥ 社會與經濟破壞 Social and economic disruption（4, 11.06%）（pp. 274–278, Table 2）。
- **Entman 四要素分布**：問題界定（衝突/邊緣化/去正當化）與處方建議（呼籲穩定）較突出；因果歸因（批評西方）與道德評價（社經破壞）相對被淡化（pp. 278–279）。

## 重要引文（verbatim + 頁）/ Key Quotations
- "six strategic frames were identified as conflicts and violence, calling for stability and order, marginalizing protests, criticizing the West as accomplices, delegitimizing protests, and social and economic disruption." (Abstract, p. 265)
- "topics subsumed under conflicts and violence and criticizing the West as accomplices were discussed significantly more frequently by high-ranking media accounts (p < .01), while topics depicting social and economic disruption were discussed significantly more frequently in low-ranking media accounts (p < .01)." (p. 278)
- "The foreign propaganda machine is not homogenous because state media positioned at different positions of power hierarchy may adopt different framing strategies." (p. 280)
- "since the key target audience of state media's foreign propaganda are English-speaking users on Twitter, minimizing causal interpretations and moral evaluations is likely to further decontextualize those unfamiliar with the protests, thus enhancing the alleged 'Tacitus Trap'…" (pp. 279–280)
- "Caixin Global and Sixth Tone, seeing their apolitical nature and business/cultural focus, can be viewed as the state's attempt to influence foreign propaganda operations in a comparatively softer and less intrusive way." (p. 280)

## 與其他來源的關係 / Relations to Other Sources
- 直接服務於 [[discourse-power]] 與 [[sharp-power]] 議題：示範中國「對外講好故事」的話語投射如何在西方平台運作，並揭示其論述權威的科層分工。
- 與 [[disinformation]] 相關但有界限：作者引 Bolsover & Howard (2019) 指**未發現運算宣傳/機器人**的確證（p. 266），且研究僅分析官媒「公開、可查證」帳號的文字內容，非協同造假網絡——可作為「官方對外框架」與「隱蔽造假」之區辨案例。
- 延伸 protest paradigm（Chan & Lee 1984）至社群媒體脈絡；呼應 Veneti et al. (2016) 對《中國日報》報導 2014 雨傘運動的五框架（pp. 267–268）。

## 待釐清 / 存疑 / Open Questions
- 互動率以「追蹤者數」代理 impressions，且高互動可能源自圖片/影片等多媒體而非文字框架本身——文字框架 vs 視覺元素的歸因未解（pp. 280–281）。
- 資料於抗議後 2 個月（2020/2）抓取，無法納入已被刪除/封鎖的推文；亦未排除機器人/協同網絡對互動指標的污染（pp. 281–282）。
- 僅限大陸官媒、僅英文、僅 Twitter；Telegram/WhatsApp 等私密平台與非英文框架未涵蓋（pp. 281–282）。
- 「低科層官媒享更大論述空間」是否為真正自主，抑或仍屬中央「飽和式（saturation）」分工策略的一環，作者兩說並陳（p. 280）。
