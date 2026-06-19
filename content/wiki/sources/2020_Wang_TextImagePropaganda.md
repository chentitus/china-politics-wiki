---
type: source
source_type: article
title: "Influencing overseas Chinese by tweets: text-images as the key tactic of Chinese propaganda"
author: Austin Horng-En Wang; Mei-chun Lee; Min-Hsuan Wu; Puma Shen
year: 2020
publisher: Journal of Computational Social Science
source_file: "Chinese social media and foreign policy/s42001-020-00091-8.pdf"
pages_read: full
status: complete
tags: [disinformation, propaganda, china, twitter, covid-19, usavirus, overseas-chinese, sharp-power, cognitive-warfare]
date_ingested: 2026-06-18
---
# Influencing overseas Chinese by tweets（Wang, Lee, Wu & Shen 2020）

## 一句話定位 / One-line positioning
透過追蹤 #USAVirus 推特行動，本文論證「簡體中文 text-image（圖文）」才是中國 COVID-19 對外宣傳的核心戰術，且其真正受眾是**海外華人與翻牆者**，而非美國公眾——對外造謠實為對內控制的延伸（pp. 469, 483–484）。
This article tracks the #USAVirus Twitter operation and argues that the *simplified-Chinese text-image* is the key tactic of China's COVID-19 foreign propaganda, whose real target is **overseas Chinese and Great-Firewall climbers**, not the US public—disinformation abroad as an instrument of domestic control (pp. 469, 483–484).

## 核心論點 / Core argument
- **H1**：#USAVirus 宣傳鎖定海外華人與翻牆者，而非美國公民；證據為簡體中文 text-image 的高度普遍（p. 472, 476–477）。
- **H2**：text-image 是中國協同操作的新興宣傳戰術，且是 Twitter 判定停權的關鍵特徵（p. 473, 481–483）。
- text-image 規避 Twitter 的自動內容審核（圖中文字、扭曲變形、疊加圖片），易再製、難機器辨識（pp. 471–472, 482, 484）。
- 三種模型（決策樹、隨機森林、logit）一致顯示：是否附 text-image 是預測停權的**最重要變數**，其重要性超越粉絲數、互動量與推文文字本身（pp. 481–483）。

## 重要數據與證據 / Key data & evidence
- 樣本：1256 個帳號、3567 則 #USAVirus 推文（2020-04-29 至 05-07 以 TAGS 爬取）；其中 475 個（37.8%）於 6/12 大規模停權後被停權（pp. 469, 476）。
- 73.7%（2629 則）含簡體中文 text-image；67.7%（2414 則）含中文 hashtag；僅 16.9%（605 則）完全無中文字（p. 477）。
- 94.8%（3383 則）含文字以外內容（圖、影片、外連）(p. 474)。
- 發文時間：含中文 text-image 者 86% 發於美東 23:00–04:00（＝中國時間 11:00–16:00 工作時段，含午休），不符一般微博使用者作息（pp. 478–479，引 Mao et al. 700M 微博貼文; King et al. 五毛黨）。
- 中位粉絲數僅 21；帳號間幾乎無互動（僅 52 次互轉），多轉發 @realDonaldTrump、@CNN、@VOAChinese 等（pp. 479–480）。
- Twitter 6/12 共停權 23,750 核心帳號 + 150,000 放大帳號（pp. 470–471）。
- 決策樹：無 text-image 者僅 5% 被停權；有 text-image 且 friend<66 者 78% 被停權；模型正確率 84.7%（p. 482）。隨機森林正確率 85%（p. 482）。Logit：text-image 係數 3.00***，使停權機率由 8% 升至 65%（Table 2, p. 483）。

## 重要引文（verbatim + 頁）/ Key quotations
- "the goal of #USAVirus tweets was primarily to influence overseas Chinese and the circumventors of the Chinese Great Firewall instead of US public opinion." (p. 472)
- "Disinformation operations in a foreign land can be a means of internal control. In other words, not all attacks serve as an attack." (p. 484, 改述自原文)
- "China's foreign propaganda (daweixuan) tend to focus on creating 'polyphonic Twitter content' that projects the 'Chinese dream' [13] to the world as well as to its diaspora." (p. 485)
- "All these reasons made text-images a perfect medium for spreading disinformation and propaganda." (p. 485)

## 與其他來源的關係 / Relations
- 屬 [[disinformation]] 與 network propaganda 文獻（Benkler et al. 2018）；明確對比俄羅斯（製造分裂）與中國（投射「中國夢」、polyphonic content）的操作差異（p. 485）。
- 與 [[sharp-power]] 相關：威權國家利用開放平台操弄輿論；本文獨特之處在於指出鋒面其實朝向**自身僑民**而非目標國公眾。
- 與 [[cognitive-warfare]] 相關：以圖文敘事塑造「中國勝、美國敗」的認知框架，強化海外華人民族主義以鞏固政權（pp. 484–485）。
- 方法上呼應 King, Pan & Roberts (2017) 五毛黨研究與 Hobbs & Roberts (2018) 翻牆行為研究。

## 待釐清 / Open questions
- text-image 內文未經系統性文本分析（作者坦言抽取困難，p. 485）；主題歸納僅人工觀察（p. 477 五大主題）。
- 樣本僅 7 天爬取窗口（TAGS 限制），外部效度依賴與 Twitter archive 的時間/互動模式比對。
- 帳號歸因：1256 帳號中僅 37.8% 確證為國家連結，其餘（如古巴用戶）混雜，真實協同規模未定。
