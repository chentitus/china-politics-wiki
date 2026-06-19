# Log — 時間軸 / Timeline

> Append-only。每筆以 `## [YYYY-MM-DD] <op> | <摘要>` 開頭。
> 查最近：`grep "^## \[" wiki/log.md | tail -5`

## [2026-06-17] setup | 由範本建立「中國政治與外交政策」LLM Wiki
- 以 `_LLM-Wiki-Template/` 非破壞性鋪設:加入 `CLAUDE.md`(已填 §0、標明來源就地為 raw 層)、`README.md`、`啟動Prompt.md`、`.gitignore`、`wiki/` 骨架。**未搬動任何既有來源**。
- 既有語料 **169 篇**(155 根目錄 ＋ 14 在 4 主題子夾:Brian Fong EUP 2024 book、Chinese revisionism and regional implications、Critique of Chinese revisionism thesis、US China policy)就地當唯讀 raw 層。
- 產生全量來源清單 [[_inventory]](168 筆,皆 ⬜ 待 ingest)。
- 寫入 [[index]]、[[overview]]、[[synthesis]]。
- **下一步:確認 ingest 節奏(全量分批 / 主題優先 / 先試讀數篇),再開始建立來源頁與概念網絡。**

## [2026-06-17] ingest | 批 1（8 篇）：修正主義 vs 現狀之辯
平行子代理各讀一篇、自寫 sources/ 摘要頁(中英對照、附頁碼)。已建:[[2003_Johnston_IsChinaStatusQuoPower]]、[[2007_Taylor_ChinaStatusQuoOrRevisionist]]、[[2012_Kastner_IsChinaStatusQuoOrRevisionist]]、[[2016_Aziz_IsChinaRevisionistPower]]、[[2019_Chan_DiscerningRevisionistOrientations]]、[[2021_Natalizia_ModesOfChinasRevisionism]]、[[2019_BreuerJohnston_MemesNarrativesSecurityDilemma]]、[[2014_Jerden_AssertiveChinaNarrativeWhyWrong]]。
- ⚠️ 查證更正:原檔 `Johnston_..._2013.pdf` 實為 **Breuer & Johnston 2019**(非 Johnston 2013);頁面已更名並更正 frontmatter。真正的 Johnston 2013 仍待補。
- 概念暫存於 .cache/cfp_concept_ledger.md;核心軸浮現:status-quo-vs-revisionist。
- 進度 8/168。

## [2026-06-17] ingest | 批 2（10 篇）：美中競爭／大國競爭
平行子代理各讀一篇自寫頁。已建:[[2014_LiffIkenberry_USChinaSecurityDilemma]]、[[2015_Glaser_USChinaGrandBargain]]、[[2020_Goldstein_ChinaGrandStrategyXi]]、[[2016_BrooksWohlforth_RiseAndFallOfGreatPowers]]、[[2023_Medeiros_ColdRivals]](book)、[[2018_Heath_AvoidingUSChinaCompetitionFutile]]、[[2025_Hiim_USChinaStabilityInstabilityParadox]]、[[2025_Cho_IdeologicalSecurityDilemma]]、[[2025_McDonagh_USChinaCompetitionWorldOrder]]、[[2025_Anderson_AccessDeniedSinoAmericanContest]]。
- 浮現張力:競爭是「結構必然」(Heath、McDonagh 文化現實主義、Brooks&Wohlforth 之 1+1+X)vs「偶然可控」(Liff&Ikenberry、Medeiros、Glaser)。Goldstein:習＝改良非修正(呼應批1現狀傾向)。
- 進度 18/168。

## [2026-06-17] schema | 擴大範圍:wiki 根上移至母資料夾
- 將 `wiki/`、`CLAUDE.md` 等上移至 `Academic research notes and docs `;raw 層改為其下 **13 個主題子夾**(排除 `Paper ideas and notes/` 個人筆記)。
- 全域來源 **314 篇**;已 ingest 18(批1+2,屬 `Chinese politics and foreign policy/`),剩 296。
- 已 ingest 18 頁的 `source_file` 改寫為「Chinese politics and foreign policy/檔名」;重建全域 [[_inventory]] 與佇列。
- ⚠ 規模 >100,日後導航宜加本地搜尋(qmd);概念網絡仍待階段二集中建。

## [2026-06-17] ingest | 批 3（10 篇）：中國與國際秩序／世界觀
已建:[[2015_Zhao_RethinkingChineseWorldOrder]]、[[2018_Zhao_RevisionistStakeholderWorldOrder]]、[[2010_Buzan_ChinaInternationalSocietyPeacefulRise]]、[[2022_Kim_ChinaContestationLiberalOrder]]、[[2020_Jones_ContestingWithinOrder]]、[[2022_Ho_RiseOfChinaPoliticalWorldview]](book)、[[2023_Xue_ChinaGreatPowerFaceCulture]]、[[2023_Tsang_PoliticalThoughtOfXiJinping]](book)、[[2011_Chen_TaoGuangYangHuiDebate]]、[[2019_Johnson_ChineseNuclearWarFighting]]。
- ⚠ 查證:原 `Johnston_...Compliance...2019a.pdf` 實為 James S. Johnson 2019(核戰爭化),已更名為 [[2019_Johnson_ChineseNuclearWarFighting]];真正 Johnston compliance 待查(2019b)。Ho 其餘章 PDF 屬同書,不另立頁。
- 浮現:多數作者主張中國係「秩序內抗爭／改良型修正／修正主義利害關係人」,非顛覆者(Zhao 2018、Buzan、Kim、Jones);Tsang:習圖使秩序中國中心化但非取代美霸。
- 進度 28/314。

## [2026-06-17] ingest | 批 4（10 篇）：中國外交行為（強勢/強制/民族主義）
已建 10 頁（含 Johnston 2013 本尊、Chubb 南海、Ketian Zhang 脅迫書 Ch.5、民族主義一組）。
- ⚠ 查證:Zuo 檔實為「The Trump Effect」(Washington Quarterly 2021)→ 頁更名 [[2021_Zuo_TrumpEffect]];Johnston 2013 首跑 API 中斷、二跑成功。
- 浮現:強勢「階變」說再被削弱(Johnston 2013;Chubb:轉折在 2007、非領導人驅動);民族主義未升且受國家操控(Johnston 2017、Quek、Wong、Liu);脅迫為成本權衡(K. Zhang)。
- 進度 38/314。

## [2026-06-17] ingest | 批 5（10 篇）：海洋／南海／台灣
已建 10 頁。⚠ 查證:Rolf 檔實為 Zhou Fangyin(Int'l Affairs 2016)→更名;Zuo「海事辯論」檔實為 Zuo Xiying 不對稱嚇阻(Pacific Review 2019,台海)→更名(與批4 Zuo 檔名互換);Zhao venue 實=Asian Survey;Holmes 實題「灰色地帶嚇阻」。
- 浮現:南海＝兩套秩序對撞與「法律戰/灰色地帶」;對「強勢」仍分兩派(Zhou:防禦/自制 vs Zhao:清晰強勢);台灣議題聚焦「事實獨立」與美中平行感知。
- 進度 48/314。

## [2026-06-17] consolidation | 階段二:建立概念/實體/比較網絡(就 48 篇)
- 新建 **27 概念頁**(status-quo-vs-revisionist 為脊椎…＋ ideological-security-dilemma)、**12 實體頁**(Johnston、Zhao、Chubb、Goldstein×2、Glaser、Medeiros、Buzan、Tsang、K. Zhang、Ho、2016 南海仲裁)、**5 比較頁**(is-china-revisionist-or-status-quo、structural-vs-contingent-rivalry、china-and-international-order、the-china-assertiveness-debate、china-maritime-strategy-scs)。
- index 三區(概念/實體/比較)已填;Obsidian 的 Concepts/Entities 不再是空的。
- 殘留零星未解鏈(多為來源頁內的同義詞,如 revisionism→status-quo-vs-revisionist、cost-balancing-theory→cost-balancing-coercion),留待 lint 收斂。

## [2026-06-17] comparison | 新增 6 個比較頁(文獻對話):us-decline-vs-primacy、taiwan-flashpoint、nationalism-driver-or-instrument、chinas-grand-strategy-continuity-vs-change、ideology-vs-material-drivers、military-balance-debate;更新 index.md。語料偏倚標註:衰落側(Beckley/Ross/Allison 未攝入)與民族主義驅動側(Weiss/Shirk 未攝入)偏薄。

## [2026-06-17] ingest | 批 6（10 篇）：權力軌跡／極性／權力轉移
已建 10 頁(Beckley 見頂論×2、Allison 修昔底德、Tunsjø/Lind 兩極、Schweller 後單極、閻學通、Ross 衰落、Jie 權力轉移辯論、Larson 地位)。直接補強 [[us-decline-vs-primacy]] 薄弱側。
- 浮現新軸:**見頂(peak China) vs 兩極(bipolarity) vs 相對衰落**;戰爭風險窗口(danger zone)之辯。
- ⚠ 提醒:批 6 已入 sources/,但**尚未整合進 concepts/comparisons**(需再跑階段二把 peaking-powers、bipolarity 等織入,並更新 us-decline-vs-primacy)。
- 進度 58/314。

## [2026-06-17] ingest | 批 7（10 篇）：安全困境／嚇阻／核穩定
已建 10 頁(Jervis 1978、Glaser 1992/1997 理論經典 ＋ Christensen、Hiim entangled、Talmadge、Cunningham、吳日強、Logan、Pearson 黨國資本主義)。3 個重複檔(Jervis/Glaser/Hiim 各另一份)已並入、不另立頁。
- 浮現:核穩定之辯——中國核擴張是「確保報復升級」(Hiim)還是邁向「優勢/戰爭化」(Talmadge);非蓄意升級風險高(Cunningham/Talmadge)vs 近乎零(吳日強)。安全困境理論層(Jervis/Glaser)為全庫提供理論骨幹。
- ⚠ 批 6、7 尚未整合進 concepts/comparisons(需再跑階段二:加 security-dilemma 理論頁、核穩定/peaking/bipolarity 概念,並更新 military-balance-debate、us-decline-vs-primacy)。
- 進度:來源頁 68;檔案處理 71/314,剩 243。

## [2026-06-17] comparison | 新增 2 比較頁:us-china-nuclear-stability(穩定派 Wu/Hiim vs 不穩定派 Cunningham/Talmadge/Logan)、war-risk-thucydides-vs-peaking(長期結構 Allison vs 近期峰值 Brands&Beckley vs 長和平 Tunsjø/Ross)。enrich 3 頁:us-decline-vs-primacy(加兩極派 Tunsjø/Lind/Yan、見頂派 Beckley/Brands&Beckley、相對衰落 Ross/Schweller;語料偏倚改註「薄弱側已大幅補強」)、military-balance-debate(核層次補 Wu/Hiim/Cunningham/Talmadge/Logan、連結 us-china-nuclear-stability)、structural-vs-contingent-rivalry(結構側加 Tunsjø/Allison/Beckley)。更新 index.md(比較 11→13)。

## [2026-06-17] consolidation | 階段二 round 2:批 6–7 入網
- 新建 **10 概念**(peaking-powers、bipolarity、power-transition-theory、spiral-vs-deterrence-models、offense-defense-balance、nuclear-strategic-stability、inadvertent-escalation、economic-security-dilemma、status-and-identity、defensive-vs-offensive-realism)。
- 新建 **17 實體**(Beckley、Brands、Allison、Tunsjø、Lind、Schweller、閻學通、Ross、Larson、Jervis、Christensen、Fravel、Cunningham、Talmadge、吳日強、Logan、Pearson)。
- 新建 **2 比較**([[us-china-nuclear-stability]]、[[war-risk-thucydides-vs-peaking]]);**充實** 3 概念(security-dilemma/thucydides-trap/unipolarity)＋ 3 比較(us-decline-vs-primacy 薄弱側已補強、military-balance-debate 加核層次、structural-vs-contingent-rivalry)。
- 規模:37 概念·29 實體·13 比較。殘留同義鏈(revisionism、deterrence、core-interest…)＋ 1996_Christensen 等未建頁,留待 lint。

## [2026-06-17] ingest | 批 8（8 篇文章 ✅；2 本書重跑中）：美中政策之辯／戰略競爭／新冷戰
已建 8 頁(Campbell&Doshi、Etzioni、Easley、Walt、Scobell、Winkler、Schindler、趙明昊)。Campbell&Doshi 檔名更正為 2025_UnderestimatingChina(原誤標 2021/ShoringUpAsianOrder)。
- ⚠ 背景(async)子代理遭沙箱擋讀/寫:Friedberg(寫被擋)、Economy(讀被擋)兩本書未寫成→改前景重跑(讀現成 .cache/*.txt)。
- 浮現:交往失敗論(Friedberg/Economy)vs 調適(Etzioni)vs 離岸制衡(Walt);「競爭/冷戰」框架本身被質疑為建構(Scobell)、概念含混(Winkler)、或地緣經濟新型態(Schindler);陸方(趙明昊)較不悲觀。Easley↔Glaser 大交易辯論成形。
- 進度:來源頁 76;檔案 79/314,剩 235(待 Friedberg、Economy)。

## [2026-06-17] ingest | 批 8 補完:Friedberg、Economy 兩本書 ✅（前景重跑成功）
背景代理被沙箱擋，改前景代理讀現成 .cache/*.txt 寫成。Friedberg〈Getting China Wrong〉(交往失敗論、Document 9 七個不講, pp.74–76)、Economy〈The World According to China〉(重塑秩序、BRI/數位絲路、united-front)。批 8 全 10 篇完成。進度:來源頁 78;檔案 81/314,剩 233。

## [2026-06-17] ingest | 批 9（10 篇）：楔子戰略／聯盟離間與綁定（子夾 Wedge strategy）
首次跨出主夾。理論:Crawford(選擇性安撫、防敵對聯盟、逆基辛格)、Izumikawa(獎賞vs脅迫楔子、綁定戰略、輻軸體系);中國案例:Ross(菲)、Vu(越:對外脅迫+對內安撫)、Yin(朝:綁定)。全前景代理、皆成功。
- 浮現:離間成功的關鍵=「制衡反噬」風險高低與「獎賞力」;中國對周邊用「楔子(對手聯盟)」與「綁定(自身盟友)」兩套鏡像邏輯。可與既有 [[chinese-coercion]]、[[alliance-politics]] 串接。
- ⚠ 批 8、9 尚未整合進概念網(待階段二 round 3:建 wedge-strategy/selective-accommodation/binding-strategy 等概念頁、Crawford/Izumikawa 實體頁、wedge-vs-binding 等比較頁)。
- 進度:來源頁 88;檔案 91/314,剩 223。

## [2026-06-17] consolidation | 階段二 round 3:批 8–9 入網
- 新建 **14 概念**(wedge-strategy、selective-accommodation、balancing-blowback、reward-vs-coercive-wedging、binding-strategy、reverse-kissinger、hub-and-spokes、engagement-and-its-failure、partial-disengagement、offshore-balancing、strategic-competition、second-cold-war、weaponized-interdependence、capacity-centric-statecraft)。
- 新建 **14 實體**(Friedberg、Economy、Campbell、Doshi、Etzioni、Easley、Walt、Scobell、Winkler、趙明昊、Crawford、泉川泰博、Vu、Yin)。
- 新建 **4 比較**(engagement-vs-competition-vs-accommodation、is-it-a-new-cold-war、wedge-vs-binding、china-wedge-strategies-compared);充實 defensive-vs-offensive-realism、robert-ross、taiwan-flashpoint(大交易交鋒)、is-china-revisionist-or-status-quo(強修正主義側)。
- 規模:51 概念·43 實體·17 比較。殘留待 lint:buck-passing(被引未建)、同義鏈。

## [2026-06-17] lint | 收斂斷鏈、補通用概念頁
- 33 條斷鏈→處理:**(A)** 9 個正規頁加 Obsidian `aliases`(revisionism→status-quo-vs-revisionist、defensive/offensive-realism→defensive-vs-offensive-realism、coercive/reward-wedging+reward-power→reward-vs-coercive-wedging、core-interest→core-interest-taiwan、cross-strait/us-arms-sales/1995-96-crisis→taiwan-flashpoint、strategic-weight等5個Crawford術語→wedge-strategy、alliance-spiral→binding-strategy、nato-enlargement+expectations-halo→reverse-kissinger、cost-balancing-theory→cost-balancing-coercion)。
- **(B)** 新建 6 個真概念頁:deterrence(含 aliases:deterrence-of-china/issue-importance/reputation-for-resolve)、balance-of-power、buck-passing、regional-hegemony、alliance-politics、chinese-coercion。
- **(C)** 修拼錯鏈:2018_Izumikawa 內 [[2011_Crawford]]→PreventingEnemyCoalitions、[[2013_Izumikawa]]→ToCoerceOrReward;2021_Zuo 內誤連資料夾名 [[Deterrence literature]]→[[deterrence]]。
- 孤兒頁:0。殘留斷鏈僅未 ingest 的來源互引(1996_Christensen_ChineseRealpolitik、2009_Nexon)——待其 ingest 自動解析。
- 規模:57 概念·43 實體·17 比較。

## [2026-06-17] ingest | 批 10（10 篇）：楔子收尾（6）＋嚇阻理論起手（4）
楔子完結:Snyder 1997《Alliance Politics》(聯盟安全困境=楔子底座)、Crawford 2012(雙向楔子)、Greenhill&Krause 2018《Coercion》、Goddard&Nexon 2016、何凱 2012(負向制衡)、Nexon 2009。嚇阻起手:Snyder 1961《Deterrence and Defense》(奠基)＋1989《World Politics》理性嚇阻之辯(Achen-Snidal 辯護 / Jervis / Lebow-Stein 批判)。
- 全前景代理、皆成功。⚠ 更正:Nexon_2009.pdf 實為書評論文〈The Balance of Power in the Balance〉(World Politics 61:2),非《Struggle for Power》一書→已修 frontmatter;此頁建立順手解掉殘留斷鏈 [[2009_Nexon]]。
- 浮現:嚇阻 vs 防禦、拒止 vs 懲罰、理性嚇阻論之辯(可否證性/選擇偏誤/心理限制)入庫,直接餵養 [[deterrence]] 樞紐。Wedge 文獻全數完成(子夾 Wedge strategy 收官)。
- ⚠ 批 10 尚未整合進概念網(待階段二 round 4)。
- 進度:來源頁 98;檔案 101/314,剩 213。

## [2026-06-18] consolidation | 階段二 round 4:批 10 入網
- 新建 **9 概念**(rational-deterrence-theory、deterrence-vs-defense、denial-vs-punishment、compellence、coercive-diplomacy、alliance-security-dilemma、negative-balancing、balance-of-threat、collective-mobilization)。
- 新建 **10 實體**(Glenn Snyder、Nexon、Goddard、何凱、Achen、Snidal、Lebow、Stein、Greenhill、Krause);充實 robert-jervis(加 1989 理性嚇阻)。
- 新建 **3 比較**(rational-deterrence-debate、deterrence-vs-compellence、positive-vs-negative-balancing);充實 deterrence(5來源)、balance-of-power(Nexon)、wedge-strategy(Crawford2012/Nexon/He/Goddard-Nexon)、wedge-vs-binding。
- 規模:66 概念·53 實體·20 比較。待 ingest 回填:George 強制外交原著、Walt《Origins of Alliances》(balance-of-threat 頁碼)。

## [2026-06-18] ingest | 批 11（10 篇）：嚇阻實證／強制外交／可信度（Deterrence literature）
延伸嚇阻實證(Huth&Russett 1984/1993、Huth 1988、Danilovic 2001)＋強制外交(George《Forceful Persuasion》、Levy 2008)＋強制實證(Sechser「歌利亞的詛咒」)＋形式理論(Zagare&Kilgour「完美嚇阻」)＋可信度機制(Tomz 觀眾成本)＋RDT 政策批判(George&Smoke)。全前景、皆成功。
- ⚠ 更正:Huth_2013.pdf 實為 Huth 1988 APSR〈Extended Deterrence and the Outbreak of War〉(非 2013 review)→key 用 1988;Danilovic_2001.pdf 實為〈Conceptual and Selection Bias Issues in Deterrence〉(非 Threat Credibility)→頁已改名 2001_Danilovic_SelectionBiasDeterrence。兩篇掃描檔經 OCR。
- 浮現:嚇阻從「理性論之辯」延伸到「實證程序(Huth-Russett 連結/地方平衡 vs 選擇偏誤)」「強制外交成功條件」「強國強制反更難(Goliath's curse)」「形式完美嚇阻」「觀眾成本可信度」。George《Forceful Persuasion》補回 coercive-diplomacy 待 ingest 缺口。
- ⚠ 批 11 尚未整合(待階段二 round 5)。
- 進度:來源頁 108;檔案 111/314,剩 203。

## [2026-06-18] ingest | 批 12（10 篇）：可信度／聲譽／觀眾成本之辯（Deterrence literature）
觀眾成本之辯:Snyder-Borghard(批)、Trachtenberg(史學質疑)、Weeks(威權也能,China 相關)、Slantchev(辯護);1990 方法論交鋒補齊(Huth-Russett 反駁 ⇄ Lebow-Stein);挑釁與決心(Dafoe 實驗、Cho-Haynes-Yoder 形式模型);Quackenbush 綜述(古典 vs 完美嚇阻);George《Limits of Coercive Diplomacy》(寮/古巴/越南 8 條件)。全前景、皆成功。
- ⚠ Jack Snyder(觀眾成本)≠ Glenn Snyder(嚇阻/聯盟)——階段二建實體頁須分開。
- 浮現:可信度從何而來?觀眾成本(Tomz/Weeks/Slantchev) vs 懷疑(Snyder-Borghard/Trachtenberg);聲譽/挑釁/榮譽機制;古典 vs 完美嚇阻之辯成形。George 兩本(1971/1991)使強制外交成功條件完整。
- ⚠ 批 11、12 尚未整合(待階段二 round 5,屆時建 audience-costs-debate、classical-vs-perfect-deterrence、coercive-diplomacy-success-conditions、extended-deterrence-empirics 等比較頁)。
- 進度:來源頁 118;檔案 121/314,剩 193。

## [2026-06-18] consolidation | 階段二 round 5:批 11–12 入網
- 新建 **8 概念**(extended-deterrence、immediate-vs-general-deterrence、provocation、reputation-for-resolve〔由 deterrence 別名升格〕、perfect-deterrence-theory、classical-deterrence-theory、costly-signaling、crisis-bargaining);audience-costs 已存在→改為充實。
- 新建 **15 實體**(Huth、Russett、Danilovic、A.George、Levy、Sechser、Zagare、Kilgour、Tomz、**Jack Snyder≠Glenn**、Trachtenberg、Weeks、Slantchev、Dafoe、Quackenbush)。
- 新建 **4 比較**(audience-costs-debate、classical-vs-perfect-deterrence、coercive-diplomacy-success-conditions、extended-deterrence-empirics);充實 deterrence/coercive-diplomacy/rational-deterrence-theory/compellence 概念 ＋ rational-deterrence-debate(加 1990 交鋒)/deterrence-vs-compellence 比較。
- 移除 deterrence 的 reputation-for-resolve 別名(已升格獨立頁)。規模:74 概念·68 實體·24 比較。

## [2026-06-18] ingest | 批 13（11 篇）：嚇阻收尾——Deterrence literature 子夾✅完成（35/35）
延伸嚇阻同盟(Johnson-Leeds-Wu、Quackenbush 三方賽局、Do Young Lee 四階梯、Narang-Mehta 核傘道德風險)＋Snyder 1960(拒止/懲罰起源)＋形式預防戰爭(Schram「騷擾」、Smith 俄烏、Idrisoglu-Spaniel 資訊問題)＋聲譽/轉移(Haynes、Yoder-Haynes)＋Levy 綜述。全前景、皆成功。
- ⚠ 更正:Narang_Mehta=**Neil** Narang(非 Vipin);Levy_2009 原文為 1988 BJPS;「Strategies of Extended Deterrence」實為 Do Young Lee 2021 Security Studies **期刊論文**(非書)。
- 浮現:預防性戰爭/承諾問題(Schram/Smith/Idrisoglu，皆以俄烏為例)成新叢集;核傘道德風險、三方延伸嚇阻、轉移衝突入庫。
- ⚠ 批 13 尚未整合(待階段二 round 6:enrich extended-deterrence-empirics、新建 preventive-war-and-commitment-problems 比較頁)。
- 進度:來源頁 129;檔案 132/314,剩 182。Deterrence literature 全數完成。

## [2026-06-18] ingest | 批 14（10 篇）：灰色地帶／既成事實／混合戰（新子夾 Gray zone operations 10/16）
理論框架(Mazarr 奠基、RAND Morris 反制清單)＋既成事實理論(Altman 實證 112:13、Tarar 形式邏輯)＋中國海上應用(CSIS Green 9 案、Holmes-Yoshihara 六原則、RAND Harold 美日、張廖年仲對台戰略模糊、Chang-Yang 武器化互賴/5M)＋混合戰(Mumford 模糊性本質)。全前景、皆成功。
- 浮現:灰色地帶=漸進/模糊/避紅線地瓦解嚇阻;既成事實(奪地而非脅迫)規避嚇阻;反制需「拒止＋成本施加＋常規軍力平衡為後盾」。直接接 [[chinese-coercion]]、[[compellence]]、[[china-maritime-strategy-scs]]、[[2008_Weeks_AutocraticAudienceCosts]]。
- ⚠ 批 13、14 待整合(階段二 round 6:建 gray-zone/fait-accompli/hybrid-warfare/salami-slicing 概念、how-to-deter-gray-zone 等比較頁、preventive-war 叢集)。
- 進度:來源頁 139;檔案 142/314,剩 172。Gray zone 子夾尚餘 6 篇。

## [2026-06-18] consolidation | 階段二 round 6:概念頁——新建 11 頁（gray-zone-conflict, fait-accompli, salami-slicing, hybrid-warfare, maritime-militia, strategic-ambiguity, preventive-war, commitment-problem, nuclear-umbrella, moral-hazard, diversionary-war）；充實 5 頁（chinese-coercion 重度+8 來源、deterrence、weaponized-interdependence、crisis-bargaining、extended-deterrence）；index 概念區加兩列
## [2026-06-18] consolidation | 階段二 round 6:比較頁——新建 3 頁（how-to-deter-gray-zone、fait-accompli-vs-coercion、preventive-war-and-commitment-problems）；充實 3 頁（extended-deterrence-empirics +Johnson-Leeds-Wu/Quackenbush/Lee/Narang-Mehta；taiwan-flashpoint +Chang-Liao/Altman/Holmes-Yoshihara；china-maritime-strategy-scs +Green/Harold/Mazarr/Chang-Yang）；index Comparisons 區加 3 列、延伸嚇阻列更新

## [2026-06-18] consolidation | 階段二 round 6 收尾（主代理）
修計數行(實體85/概念88/比較27);補 index 實體清單(批13–14 共16人)+sharp-power/united-front/bradley-smith。lint:新增 sharp-power、united-front 概念頁與 bradley-smith 實體;加 aliases(ambiguity-hybrid-warfare→hybrid-warfare、gray-zone→gray-zone-conflict、great-power-competition→strategic-competition)。殘留斷鏈僅 1996_Christensen(未ingest)。

## [2026-06-18] ingest | 批 15（6 篇）：灰色地帶收尾——Gray zone operations 子夾✅完成（16/16）
Freier(SSI 5 原型)、Gannon 等(灰區=嚇阻成功)、Hughes(民主國家也用、破威權優越論)、Matisek(灰色嚇阻)、Ong(三戰/海上民兵/亞太混合)、武居智久(美日法律門檻落差)。全前景、皆成功。
- 浮現:灰區可視為「嚇阻成功的低強度外溢」(Gannon)而非單純嚇阻失靈;「三戰」(心理/輿論/法律)入庫——接續 Cognitive warfare 夾的橋樑。
- ⚠ 批 15 待整合(round 7:three-warfares、gray-deterrence 概念;enrich how-to-deter-gray-zone、chinese-coercion)。
- 進度:來源頁 145;檔案 148/314,剩 166。Wedge strategy、Deterrence literature、Gray zone operations 三夾全數完成。

## [2026-06-18] consolidation | 階段二 round 7:批 15 入網
- 新建 3 概念(three-warfares 三戰、gray-deterrence 灰色嚇阻、lawfare 法律戰);8 實體(Freier、Gannon、Gartzke、Lindsay、Matisek、Ong、武居智久、Hughes);1 比較(gray-zone-effectiveness-debate)。
- 充實 chinese-coercion/gray-zone-conflict/hybrid-warfare/maritime-militia 概念 + how-to-deter-gray-zone 比較。
- 注:既有 lawfare-three-warfares.md(SCS/Guilfoyle)保留、與新 lawfare/three-warfares 交叉連結(未合併)。three-warfares 為通往 Cognitive warfare 夾的橋樑。
- 規模:91 概念·93 實體·28 比較。

## [2026-06-18] ingest | 批 16（10 篇）：認知戰／銳實力／對台假訊息（新子夾 Cognitive warfare 10/25）
銳實力經典(NED 2017)＋資訊戰/認知戰框架(Whyte 書、NATO/ENSC「第六域」)＋中國對台認知作戰(沈伯洋四模式、Hung 預測編碼/反噬、高佩珊制腦權、王韻混合影響、王泰俐假訊息、Manantan 網路脅迫)。全前景、皆成功。
- ⚠ Berthet_2021 經查主題為**個體認知偏誤**(心理學)、非認知戰——已標記、宜移 Public opinion psychology IR 夾。修正 Gao 頁誤連 [[沈伯洋_2021]]→[[2021_Shen_CognitiveDomainWarfareModel]]。
- 浮現:cognitive-warfare 將成大樞紐,接通 three-warfares/sharp-power/united-front/chinese-coercion;一個關鍵發現——軍事恫嚇與負面宣傳對台**可能反噬**(Hung)。
- ⚠ 批 16 待整合(round 8)。進度:來源頁 155;檔案 158/314,剩 156。Cognitive warfare 尚餘 15 篇。

## [2026-06-18] ingest | 批 17（5 篇）：認知戰/網路戰/銳實力——Cognitive warfare 英文材料補完
Backes-Swab(認知戰 vs 波海選舉)、Whyte-Mazanec《Understanding Cyber-Warfare》(書,Exploit/Attack/Shape、網路嚇阻)、EU EEAS FIMI 報告(ABCDE/DISARM、俄88中17)、Kertzer-Tingley(IR 政治心理學超越典範)、Dobson-Masoud-Walker《Defending Democracy》(epub,銳實力反制)。全前景成功;epub 以 unzip+spine 抽取。
- ⚠ 本夾另 10 篇經使用者指示**刻意不收**:Princeton 行為心理組(Tetlock/Shiller/Akerlof 共5本)＋中文文獻5篇(余元傑×2、古明君、陳津萍、黃鴻澤)。故本夾「完成」定義為 15/25(其餘為 out-of-scope,inventory 仍標 ⬜ 但非待辦)。
- ⚠ 批 16、17 待整合(round 8:cognitive-warfare 大樞紐+cyber-warfare/FIMI/political-psychology-IR)。
- 進度:來源頁 160;檔案 163/314,剩 151。

## [2026-06-18] consolidation | 階段二 round 8:批 16–17 入網
- 新建 11 概念(cognitive-warfare〔大樞紐〕、information-warfare、disinformation、cyber-warfare、FIMI、control-of-the-brain、discourse-power、political-psychology-IR、cyber-deterrence、elite-capture、transnational-repression)。
- 新建 14 實體(Walker、Whyte、Mazanec、沈伯洋、Hung、王泰俐、高佩珊、王韻、Manantan、Kertzer、Tingley、Dobson、Backes、Berthet);王泰俐≠王韻、Berthet 標註非認知戰。
- 新建 2 比較(cognitive-warfare-effectiveness、countering-influence-operations);充實 sharp-power(由樁變樞紐)、three-warfares、united-front、hybrid-warfare、taiwan-flashpoint(對台認知戰維度)。
- 規模:102 概念·107 實體·30 比較。關鍵發現:對台強硬恫嚇恐反噬(Hung)→與 assertiveness/nationalism 線索呼應。

## [2026-06-18] ingest | 批 18（China US rivalry 夾 10 檔）：軍力平衡/南海/台灣/大交易
新增 6 頁:Glaser 2015(美中大交易提案,補上前向引用)、Beckley 2017(東亞軍力平衡/主動拒止)、Fravel & Glaser 2022(南海風險/部分收縮)、Green & Talmadge 2022(控台改變菲海軍力平衡)、Cho & Chao 2024(FONOPs 模糊信號)、Heritage & Lee 2019(南海=兩種秩序之爭)。
- ⚠ 4 檔為**既有來源重複**(主夾已有副本):Goldstein 2017(Lyle,naval balance)、Guilfoyle 2019(lawfare SCS)早已 ingest;Etzioni 2013、Easley-Kim-Glaser 2016 與既有 [[2013_Etzioni_AccommodatingChina]]、[[2016_Easley_GrandBargainBadIdea]] 重複——皆標記 done、未另立頁;Goldstein/Guilfoyle 頁僅更新 source_file 與連結。
- index 計數改以 sources/ 實際檔數為準(校正先前累加值)。
- ⚠ 批 18 待整合(round 9:軍力平衡細節、FONOPs/signaling、order-contestation 織入 military-balance-debate、china-maritime-strategy-scs、grand-bargain 等)。

## [2026-06-18] ingest | 批 19（Alliance politics 夾,9 新頁）：聯盟政治
Snyder 1984(聯盟安全困境原典)、Beckley(牽連迷思)、Cha(強權棋局/雙邊控盟)、Henry(可靠非忠誠)、Morrow(非對稱聯盟)、Yarhi-Milo(保護者困境:軍售vs結盟)、Benson&Smith(聯盟承諾問題)、Bak(鄰近×延伸嚇阻)、Sorokin(聯盟形成賽局)。全前景成功;Sorokin/部分為掃描檔經 OCR。
- 佇列 11 條:9 新頁 + snyder1984.pdf(與 Snyder_1984.pdf 重複,標done未另立) + 「Alliance related literature.docx」(筆記、非來源,標done略過)。
- ⚠ 另有 3 本重要書為 **.crdownload 未完成下載**、無法讀(不在佇列):Benson《Constructing International Security》2012、Christensen《Worse Than a Monolith》、Cha《Powerplay》專書——使用者若要收需重新下載完整檔。
- ⚠ 批 19 待整合(round 9:聯盟「牽連 vs 克制」之辯、powerplay vs 非預期輻軸、軍售vs結盟)。
- 進度:來源頁 174;檔案 184/314,剩 130。

## [2026-06-18] consolidation | 階段二 round 9:批 18–19 入網
- 新建 7 概念(powerplay、asymmetric-alliances、alliance-reliability、alliance-restraint、patrons-dilemma、anti-access-area-denial、freedom-of-navigation-operations);grand-bargain 已存在→充實。
- 新建 12 實體(Cha、Henry、Morrow、Yarhi-Milo、Lanoszka、Cooper、Benson、Bak、Sorokin、Green、Heritage、Lee)。
- 新建 3 比較(alliances-entrap-or-restrain、powerplay-vs-unintended-hubspokes、grand-bargain-over-taiwan);充實 alliance-security-dilemma(加 Snyder 1984 原典)、extended-deterrence、hub-and-spokes、commitment-problem 概念 + military-balance-debate(A2/AD)、taiwan-flashpoint、china-maritime-strategy-scs 比較。
- 規模見計數行。整合追平至批 19。

## [2026-06-18] ingest | 李冠成、游清鑫 2023〈為台灣而戰？列項實驗的探索〉
- 新建來源頁 [[2023_Li_FightForTaiwanListExperiment]]（問題與研究中文版 62(4):105–134；非重複，wiki 內無 I&S/政治學報77 版本）。
- 核心：list experiment 估真實願戰 64.6%（國防院民調 ~73% 高估）；社會期許偏誤 7.1% 隱藏「不願戰」。迴歸：台灣人認同(−6.37***)、大學以上(−2.17**)、偏統(+2.78*)；國軍信心/美國承諾顯著。
- 連結 [[taiwan-flashpoint]]、[[reputation-for-resolve]]、[[chinese-coercion]];更新 index。未建新概念/實體頁（依指示）。
## [2026-06-18] ingest | 李冠成 2023 (Issues & Studies)：台灣戰略選擇民意「首選+次選」新測量；U 形避險分布；對美承諾>PLA 犯台可能性。1 新 source 頁。

## [2026-06-18] ingest | 批 20（Taiwan defense and survey 夾,12 篇）：台海防衛＋抗中意志民調
政策/嚇阻:Hickey(以小搏大)、Kastner(議價模型)、石原忠浩(美台關係)、Hass(大戰略四支柱)、Mastro&Yoder(雙重嚇阻走鋼索)。民意survey實驗:Wang(烏戰後黨派極化)、Wang(雙重清晰)、Chong(脅迫反提升抵抗)、Tse-min Fu(傷亡身分>數量)、李冠成×3(戰略選擇/戰鬥意志/列項實驗真實意願64.6%)。全前景成功;中英混合,中文以中文為主+英摘。
- 略過:NPR 評論(非學術)、JIPA VOL 8(整本期刊、非單一來源)——標記處理、未立頁。Wang_Wu_Chen_Yeh 與 Wang_Wu_Yeh_Chen 經查為**不同論文**;三篇李冠成亦各自獨立。
- ★關鍵發現:PRC 對台脅迫/恫嚇**多半反噬**(提升抵抗/綠營意志);與 [[cognitive-warfare-effectiveness]](Hung)、assertiveness-backfires 形成跨主題大論點。
- ⚠ 批 20 待整合(round 10)。進度:來源頁 186;檔案 198/314,剩 116。

## [2026-06-18] consolidation | 階段二 round 10:批 20 入網
- 新建 4 概念(willingness-to-fight、dual-deterrence、asymmetric-defense、whole-of-society-resilience);8 實體(Hickey、Kastner、石原忠浩、Hass、Mastro、李冠成、傅澤民、Chong);2 比較(does-coercion-raise-or-lower-resistance ★跨主題、strategic-ambiguity-vs-clarity)。
- 充實 reputation-for-resolve/cognitive-warfare/strategic-ambiguity/chinese-coercion 概念 + taiwan-flashpoint(抗中意志/雙重嚇阻/不對稱防衛)/cognitive-warfare-effectiveness 比較。
- ★大發現定錨:對台脅迫/恫嚇多半反噬→[[does-coercion-raise-or-lower-resistance]] 串起台海民調×認知戰×挑釁。整合追平至批 20。

## [2026-06-18] ingest | 批 21+22（One China 6 + Chinese social media 8 = 14 篇,全自動）
一中:Brown(EU)、Liff(日本方式/框架50年迷思×2)、Lin(承諾問題)、Chen(1992共識虛構)、Kastner(中國槓桿有限)。外宣:Mattingly(中國模式說服有效,績效驅動)、Repnikova(軟實力共存)、RAND(社媒假訊息/台灣試驗場)、Alpermann(新疆YouTube)、Lehman(線上反西方,上下並行)、Liang(BRI on FB)、Zhang(外宣非同質)、Wang(文字圖宣傳)。全前景成功;無重複。
- 兩夾清空。Scott Kastner 跨兩夾(批20 FlashPoint + 批22 OneChina COVID)→實體頁待補第二筆。
- ⚠ 批21+22 待整合(round 11)。進度:來源頁 200;檔案 212/314,剩 102。

## [2026-06-18] consolidation | 階段二 round 11:批 21–22 入網（含一次 API 過載重跑）
- 新建 6 概念(public-diplomacy、soft-power、china-model、foreign-propaganda、1992-consensus、bottom-up-nationalism);10 實體(Scott Brown、Liff、Dalton Lin、Yu-Jie Chen、Mattingly、Repnikova、Alpermann、Lehman-Ludwig、Fan Liang、Maggie Zhang〔≠ketian-zhang〕);2 比較(sharp-power-vs-soft-power、china-propaganda-effectiveness)。
- 充實 sharp-power/discourse-power/one-china-principle-vs-policy/cognitive-warfare/chinese-coercion 概念 + china-and-international-order/nationalism-driver-or-instrument 比較;scott-kastner 實體補第二筆。
- 概念代理首次因 API Overloaded 中途死亡(無留存)→乾淨重跑成功。
- ★發現:中國外宣有效性**因受眾而異**(全球南方有效/靠績效 vs 對台反噬)。整合追平至批 22。規模見計數行。

## [2026-06-19] ingest | Johnson 2019《Chinese Evolving Approaches to Nuclear 'War-Fighting'》(Asian Security 15:3) — 由 `Chinese Deterrence Literature /Johnson_2019.pdf` 全文覆核。確認與既有頁 [[2019_Johnson_ChineseNuclearWarFighting]] 同一文（先前自誤標的 Johnston compliance PDF 攝入）；不另建頁，改更新 frontmatter（source_file 改指正確檔、移除 content-mismatch 標籤）、加「相關概念」段（[[deterrence]]、[[nuclear-strategic-stability]]、[[inadvertent-escalation]]）、改寫待釐清、index 去除 ⚠ 標。作者＝James Samuel Johnson(Leicester)，非 A.I. Johnston。

## [2026-06-19] ingest | 批 23（11 新頁）：中國意圖/修正主義/信號/嚇阻（主夾起手 + Chinese Deterrence）
主夾「中國意圖」叢集 10 篇:Kang(強現狀論)、Ketian Zhang(成本平衡/謹慎霸凌)、Kim×2、Quek×2(降階/四信號)、Weiss-Dafoe(威權觀眾成本)、Womack(status ad quem)、Panda(印度視角)、趙穗生(新型大國關係);＋Chinese Deterrence 夾 Dean Cheng(威懾)。Johnson_2019 為既有頁副本(更新非新增)。
- 主夾 8 個確認副本已標 done(Beckley2017/Chang-Liao/Cho/Fravel/Gannon/Green/Mumford/Johnston2013b)、不另立頁;Johnston2019b 為不同論文待收;NLP-AI(2)+Public opinion(1) 經使用者指示排除(標⛔)。
- ⚠ 批 23 待整合(round 12)。進度:來源頁見計數;主夾尚餘約 68(扣副本/book-sets 後實際更少)。

## [2026-06-19] ingest | Ikenberry/Parmar/Stokes 2018《Ordering the world? Liberal internationalism in theory and practice》(International Affairs 94:1，導論 pp.1–5) — 由 `Chinese politics and foreign policy/Ikenberry_Ordering_World_Liberal_Internationalism_International_Affairs_2018.pdf` 全文攝入。建頁 [[2018_Ikenberry_OrderingTheWorld]]；核心：LIO 屬「權威危機而非邏輯危機」，中國等非西方國家求 voice/authority 而非另立新秩序，批判易、替代菜單稀薄。連結 [[china-and-international-order]]、[[liberal-international-order]]、[[us-decline-vs-primacy]]；明寫 Layne/Parmar 對 Ikenberry 構成反方。index 已更新。

## [2026-06-19] ingest | 批 24（10 篇,主夾）：IR 理論/大戰略/是否走向戰爭
3 書(Mearsheimer《Tragedy》〔PDF 實為2001初版〕、Colby《拒止戰略》、Coker《不可能的戰爭》)＋Mearsheimer 2025、Ikenberry 2018(導論)、Biddle(A2/AD物理上限)、Choi(長週期/權力轉移)、Jalil(防禦現實主義)、賀凱&馮惠雲 2025(三範式)、Natalizia(謹慎修正主義三型)。全前景成功。
- ★叢集把「是否走向戰爭」「攻勢vs防禦現實主義」之辯補得很完整(悲觀↔樂觀↔物理限制↔對症策略)。
- ⚠ 批 23+24 待整合(round 12)。進度:來源頁見計數;主夾持續推進。

## [2026-06-19] ingest | 批 25（10 篇,主夾）：中國外交行為/世界觀/核心利益
閻學通×2(奮發有為/道德現實主義、足球非拳擊)、Tsang(黨國現實主義)、Feng&He(陸學者多偏良性)、Zhou(核心利益=一黨統治之鑰)、Zhu&Lu(強且好)、Whiting 2001(武力使用經典/引而不發)、Hu&Meng(台海狗搖尾、戰爭源於國內政治)、Zhai(陸民意對美矛盾)、Johnston(世界八種秩序、二分失效)。全前景成功;Zhou_2019b 內部副本標done。
- ★三大框架(Johnston 多重秩序 / Tsang 黨國現實主義 / 閻學通 奮發有為)強力重塑修正主義與大戰略之辯。
- ⚠ 批 23+24+25 共 31 篇待 round 12 整合。進度:來源頁見計數;主夾續推進。

## [2026-06-19] entities | Phase-2 round 12 (build 14)：新建 13 個學者實體頁（entity_type: person）— john-mearsheimer、elbridge-colby、christopher-coker、john-ikenberry、stephen-biddle、dean-cheng、david-kang、kai-quek、jessica-chen-weiss、brantly-womack、jagannath-panda、allen-whiting、huiyun-feng（均含雙語 frontmatter、簡述、著作・觀點 [[source-key]] bullets、相關概念）。registry 列 suisheng-zhao 為「create」但頁已存在 → 改為 enrich（不重複造頁，§6）。enrich 既有實體：allan-dafoe(+WeissDafoe2019)、yan-xuetong(+Yan2014、Yan2012)、steve-tsang(+Tsang2020 黨國現實主義)、kai-he(+He2025)、ketian-zhang(+Zhang2019 謹慎霸凌)、suisheng-zhao(+Zhao2015 新型大國關係)。alastair-iain-johnston 的 [[2019_Johnston_ChinaWorldOrders]] bullet 先前批 25 已加入 → 不重複。index.md 已加批23–25學者列。

## [2026-06-19] consolidation | 階段二 round 12:批 23–25（31 篇）入網
- 新建 11 概念(cautious-bully、status-ad-quem、new-model-major-power-relations、weishe、strategy-of-denial、careful-revisionism、party-state-realism、moral-realism、keeping-low-profile-to-striving、world-of-orders、core-interests)。
- 新建 13 實體(Mearsheimer、Colby、Coker、Ikenberry、Biddle、Cheng、Kang、Quek、Weiss、Womack、Panda、Whiting、Feng);充實 Dafoe/閻學通/Tsang/Johnston/賀凱/Ketian Zhang/Suisheng Zhao。
- 新建 2 比較(offensive-vs-defensive-realism-on-china、what-drives-chinese-foreign-policy);**重度充實** is-china-revisionist-or-status-quo、war-risk-thucydides-vs-peaking、the-china-assertiveness-debate、chinas-grand-strategy-continuity-vs-change ＋ 10 概念(realism/power-transition/A2AD/costly-signaling/audience-costs/coercion/status-quo/deterrence…)。
- 整合追平至批 25。規模見計數行。

## [2026-06-19] ingest | 拆章書併頁：Fong(EUP 2024,7章)＋ Ho(AUP 2022,8章)
各 14/15 章節 PDF 併成單一書頁。Fong《US-China Rivalry: Great Power Competition in the Indo-Pacific》四未來框架;Ho《Chinese 例外論/政治世界觀》及星/印尼/越南觀感。14 章節檔標 done。
- 輕量整合:建 chinese-exceptionalism 概念 + brian-fong/benjamin-ho 實體 + enrich china-and-international-order/world-of-orders。

## [2026-06-19] ingest | Fong Routledge 手冊 + 2 篇 Asian Perspective
2025_Fong_RoutledgeHandbookGreatPowerCompetition(Fong & Ja Ian Chong 編;行為者×機制×領域框架;Parts I 理論/II 領土域/III 非領土域)、2024_Fong_GreatPowerCompetitionIntroduction(準國家、193→281)、2024_Fong_USChinaRelationsInRetrospect(系統層定方向/單元層定步調)。兩期刊文實為 Asian Perspective 2025(已標 待釐清)。手冊與 [[ja-ian-chong]] 合編。

## [2026-06-19] ingest | Ross epub + 2 Jervis 經典
2021_Ross_USChinaForeignRelations(Ross/Tunsjø/王棟 編,Power Transition,epub 按章引)、1976_Jervis_PerceptionAndMisperception(經典書:心理環境/誤知)、1976_Jervis_DeterrenceAndSpiralModels(第3章:嚇阻vs螺旋,確認為完整章 pp.58–113)。Jervis 兩頁交叉連結;章頁餵養 spiral-vs-deterrence-models/security-dilemma。

## [2026-06-19] consolidation | round 13(輕量):後 round-12 來源回連入網
雙向充實:Jervis 1976(P&M 書 + 第3章)補入 spiral-vs-deterrence-models(原典)/security-dilemma/cognitive-bias/political-psychology-IR/rational-deterrence-debate;Ross 2021 補入 bipolarity/power-transition-theory/structural-vs-contingent-rivalry/us-decline-vs-primacy;Fong 手冊+2期刊文補入 strategic-competition。實體充實 robert-jervis/robert-ross/Tunsjø/Fong/Chong + 新建 wang-dong(王棟)。整合追平至最新。

## [2026-06-19] ingest | 批 26（10 篇,主夾）：美中物質競爭——軍力平衡/核/地緣經濟
Burdette(太空依賴×韌性)、Fravel(PLA戰備/整肅,FA)、Berge&Hiim(軟殺反太空)、Desch(權力平衡而非首要)、Ferguson(競爭是現實)、Weitz(修正主義核擴張)、Cha(集體韌性/經濟Article5)、Malkin&He(晶片域外結構性權力)、Rolf&Schindler(國家平台資本主義)、Nicolas(低調競逐經濟秩序)。全前景成功。
- 註:Rolf 實為 Rolf & Schindler、刊 EPA(非 NPE);"Is China Ready"=Fravel(FA);Ferguson 在 US China policy 子夾、Weitz 在 Chinese revisionism 子夾。
- ⚠ 批 26 待整合(round 14)。進度:來源頁見計數;主夾剩約 28。

## [2026-06-19] consolidation | round 14:批 26 入網
新建 4 概念(collective-resilience、state-platform-capitalism、structural-power、space-deterrence);7 實體(Burdette、Desch、Malkin、Rolf、Schindler〔同第二次冷戰作者〕、Weitz、Nicolas);1 比較(us-grand-strategy-primacy-vs-restraint:首要vs克制);充實 weaponized-interdependence/nuclear-strategic-stability/economic-security-dilemma/A2AD/offshore-balancing + military-balance-debate/us-decline-vs-primacy/is-china-revisionist/china-and-international-order;補 victor-cha/m-taylor-fravel。整合追平至批 26。

## [2026-06-19] ingest | 批 27（17 篇,主夾收尾——主夾✅清空）：論述/感知/敘事 + 秩序/中階強權/大戰略
論述派:Ooi(他者化)、Kuang(美媒轉負)、Yang(菁英非單純共識)、Muller(GPC元敘事)、Turner(修正/現狀是西方敘事)、Landwehr(AI敘事/地位)、Frances Yaping Wang(吠叫宣傳)。秩序/中階:Chan&Lee(秩序競逐,書)、Grano&Huang(避險區,書)、Heiduk(在地能動性,書)、Regilme×2(空間想像/重構難題)、Jing Sun(藍色超強)、Trachtenberg(戳破規則秩序)、張保輝×2(極性/三管回應)、Yong Deng(地位政治,原檔誤標Goldstein)。全前景成功。
- 檔名更正:Goldstein_Taiwan=Yong Deng《China's Struggle for Status》Ch.8;Chan=Lai-Ha Chan&Pak Lee;Unknown=Jing Sun。.docx(Book Review)標⛔略過。
- ⚠ 批 27 待整合(round 15)。**主夾全數完成;in-scope 語料 ingest 收官**(僅餘認知戰夾 10 篇 out-of-scope)。

## [2026-06-19] consolidation | 階段二 round 15(FINAL):批 27 入網——in-scope 整合全部完成
新建 5 概念(othering、gpc-as-narrative、order-contestation、hedging、polarity);14 實體(Chan、Grano、Heiduk、Regilme、Jing Sun、F.Y.Wang、張保輝、Turner、Yong Deng、Kuang、Müller、Landwehr-Matlé、Yang、Su-Mei Ooi);2 比較(★is-the-china-threat-constructed、how-middle-powers-respond);充實 discourse-power/foreign-propaganda/status-quo-vs-revisionist/strategic-competition/bipolarity/liberal-international-order/status-and-identity ＋ 4 比較頁(is-china-revisionist、china-and-international-order、assertiveness、primacy-vs-restraint)。
★加入「建構派 vs 物質派」這條總綱辯論。整合追平至批 27。in-scope 語料(266 篇)全數 ingest＋整合完成。

## [2026-06-20] MERGE | 併入 Chinese politics studies wiki(國內政治)
複製 6 書(黃亞生×3、Minxin Pei×2、Chenggang Xu)→ 新 raw 子夾「Chinese politics studies (raw)/」;併入 6 sources / 96 concepts / 72 entities / 5 comparisons(china-model 合併、未覆蓋;source_file 路徑改指新子夾)。政治 wiki 原資料夾維持不動當備份。
- ★跨域串接:建橋頁 [[domestic-sources-of-chinese-foreign-policy]];雙向充實 party-state-realism/core-interests/nationalism-driver-or-instrument/chinas-grand-strategy ↔ performance-legitimacy/stability-maintenance/neo-totalitarianism。
- CLAUDE.md §0 DOMAIN 擴為「中國政治與外交」。未覆蓋本 wiki 的 index/log/overview/synthesis/dashboard。
- 規模:272 來源頁·239 概念·246 實體·48 比較。

## [2026-06-20] lint + 導覽 | 全庫總校 + overview/synthesis 重寫
- source_file 總校:修 3 子夾錯置(Turner/Fong-Intro/Weitz);其餘誤報為診斷字串切分問題,實際全部解析正常(0 真錯;2 多檔書 glob 為刻意)。
- 1996_Christensen 查無檔可收(對未持有著作之前向引用)→去連結化為純文字 → 斷鏈歸零。
- 政治域 index 分區已建(97 概念/72 實體/5 比較/6 書)。OCR/頁碼待核清單見 .cache/lint_ocr_punchlist.txt(各頁已自帶「待釐清」,需回 PDF 核實,非自動可修)。
- overview.md(17 群辯論地圖)＋ synthesis.md(跨域綜論:5 大命題＋開放問題)全面重寫。

## [2026-06-19] 概念升格 | 52 個別名→正式子概念頁
- 起因:Obsidian Graph 出現無內容的淡節點(如 allied-strategic-consensus)——實為「只靠 alias 解析、無同名頁」的近義詞/子術語(全庫 52 個)。
- 處置(使用者選 C:全列為 concepts):為 52 個詞各建正式雙語子概念頁(定義/各來源立場附頁碼/上連母概念),並從各 host 頁的 aliases 移除這 52 個別名(避免重複解析)。
- 概念 239→291;斷鏈 0、孤兒 0。清單見 .cache/alias_promote_worklist.json。
