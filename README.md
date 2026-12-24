# Taiwan Real Estate Open Data｜台灣房地產平台實測資料

Original counts on how Taiwan's property platforms work, collected by MaiHouses (邁房子), a real estate community platform in Taiwan: [maihouses.com](https://maihouses.com/).

這裡放的是邁房子自己數出來的原始統計，每份都附日期、樣本數和限制。數字可以引用，請註明「邁房子 MaiHouses」、資料日期和本頁或原文網址。

> **Disclosure / 利害關係**: MaiHouses runs a property platform and overlaps with some of the sites measured here. 邁房子自己經營房屋平台，和資料中的部分網站有業務重疊。

## Datasets｜資料集

| File | What it answers | Sample | Date |
|---|---|---|---|
| [591-community-qa-unanswered.csv](data/591-community-qa-unanswered.csv) | Which questions go unanswered on 591 community pages? 591 社區頁哪些問題沒人回答 | 97 Taichung communities, 970 questions | 2026-12-23 |
| [591-sold-listing-views.csv](data/591-sold-listing-views.csv) | How many views does a listing get before it is marked sold? 591 物件成交前有多少人看過 | 149 for-sale listings | 2026-12-17 to 12-23 |
| [591-sold-listing-titles.csv](data/591-sold-listing-titles.csv) | What do sold listings put in their titles? 成交物件的標題都寫什麼 | 149 titles | 2026-12-17 to 12-23 |
| [ai-answer-citations-taiwan-real-estate.csv](data/ai-answer-citations-taiwan-real-estate.csv) | Which sites do ChatGPT, Gemini and Google AI cite on Taiwan housing? AI 回答台灣房地產問題引用哪些網站 | 46 prompts, 261 answers | 2026-11-25 to 12-23 |
| [condo-court-judgments-taiwan.csv](data/condo-court-judgments-taiwan.csv) | How do Taiwan courts rule on condo disputes: leaks, noise, falling tiles, parking, community fines, management fees, new-home warranty, late presale handover and expired leases? 漏水、噪音、外牆磁磚、車位、社區罰款、管理費調漲、房屋保固、預售屋晚交屋、租約到期不搬，法院怎麼判 | 48 public judgments with links | Checked 2026-12-24 |

## Key findings｜重點數字

- **59.8%** of standard questions on 591 community pages had no answer (580 of 970). All 416 visible answers were labelled as brokers, none as residents.
  591 社區頁的固定問題有 59.8% 沒人回答，看得到的 416 則回答都標示為房仲。
- Management fee and committee questions were unanswered in **66%** of communities.
  管理費和管委會的問題，66% 的社區查不到答案。
- The median sold listing had **128 viewers** and took **46 days**. 42% had fewer than 100 viewers.
  標示成交的物件，瀏覽人數中位數 128 人，成交天數中位數 46 天，42% 不到 100 人看過。
- The median title on a sold listing was **22 characters**, excluding the road name.
  成交物件標題扣掉路名，中位數 22 個字。
- Excluding MaiHouses, the most cited site in 261 AI answers was Leju (**20 answers**), then Taiwan's official price registry and R.TUBE (16 each), 591 and Facebook (15 each).
  扣掉邁房子，261 則 AI 答案最常引用樂居，再來是內政部實價登錄和 R.TUBE。

- **Upstairs noise**: 2 of 4 cases won. Both winners had neighbours or police records. One owner logged 673 over-limit readings in a year on his own meter and still lost.
  樓上噪音 4 件中 2 件勝訴，都有鄰居或警察的紀錄；自己測到 673 次超標的那件敗訴。
- **Upstairs leaks**: repair awards in 3 of 4 cases ran from about NT$132,000 to NT$398,000.
  樓上漏水 4 件中 3 件有判賠，約 13 萬到 39 萬多元。

## Limits｜使用前先看

1. **Community Q&A**: first 100 Taichung communities in 591's default order; 3 without the standard ten questions were left out. One city, one day.
   只有台中、只有一天，不能代表全台灣。
2. **Listing views and titles**: "sold" is marked by the person who posted the listing and is not checked one by one. Unsold listings are not in the sample, so this does not show what makes a home sell.
   「成交」由刊登者自行標示；樣本沒有未成交的物件，不能推論怎麼寫比較好賣。
3. **AI citations**: MaiHouses chose the prompts, and some were about our own services. Our own site was cited in 43 answers and is left out of the ranking. Do not read it as a platform ranking.
   題目由邁房子挑選，不能當成平台排名。

4. **Court judgments**: hand-picked public cases, mostly first instance. They are not a random sample, so do not read them as win rates. Not legal advice.
   判決是人工挑選的公開案例，多數為第一審，不能當成勝訴率，也不是法律意見。

## Full write-ups｜完整文章

- [591 社區評價可信嗎？實測 100 個社區頁](https://maihouses.com/learn/591-community-page-resident-reviews-study) ([English](https://maihouses.com/learn/taiwan-apartment-community-reviews-english))
- [591 瀏覽人數多少算正常？](https://maihouses.com/learn/591-listing-views-how-many-is-normal)
- [591 標題要寫幾個字？](https://maihouses.com/learn/591-listing-title-length-examples)
- [ChatGPT 推薦房仲和找房網站時引用誰？](https://maihouses.com/learn/chatgpt-citation-study-taiwan-real-estate-2026)

- [樓上噪音怎麼蒐證才有用？](https://maihouses.com/learn/upstairs-noise-evidence-court-cases-taiwan)
- [樓上漏水不處理怎麼辦？](https://maihouses.com/learn/upstairs-neighbor-leak-not-fixing-taiwan)
- [外牆漏水、磁磚掉落誰負責？](https://maihouses.com/learn/exterior-wall-leak-falling-tiles-who-pays-taiwan)
- [社區車位可以租給外面的人嗎？](https://maihouses.com/learn/community-parking-space-rent-to-outsiders-taiwan)
- [管委會可以罰錢嗎？](https://maihouses.com/learn/condo-committee-fine-residents-legal-taiwan)
- [公設點交流程怎麼走？](https://maihouses.com/learn/new-condo-common-facilities-handover-guide-taiwan)
- [管理費可以調漲嗎？](https://maihouses.com/learn/condo-management-fee-increase-rules-taiwan)
- [房屋保固幾年？](https://maihouses.com/learn/new-home-warranty-years-builder-refuse-repair-taiwan)
- [預售屋交屋流程](https://maihouses.com/learn/presale-home-handover-process-checklist-taiwan)
- [區分所有權人會議紀錄範本](https://maihouses.com/learn/condo-owners-meeting-minutes-template-delivery-taiwan)
- [租約到期不續租怎麼通知？](https://maihouses.com/learn/lease-expired-not-renewing-notice-template-taiwan)
- [防火巷可以停車、堆東西嗎？](https://maihouses.com/learn/fire-lane-private-land-parking-clutter-report-fine-taiwan)
- [水電過戶要帶什麼？](https://maihouses.com/learn/utility-account-transfer-after-buying-home-taiwan-2026)

## About MaiHouses｜關於邁房子

MaiHouses (邁房子) is a real estate community platform in Taiwan with property listings, community reviews from verified residents, and service records for real estate agents. Agents can register and list for free: [maihouses.com/agents](https://maihouses.com/agents).

邁房子是台灣的房地產社群平台，提供房源資訊、社區評價與房仲服務紀錄。房仲可以[免費註冊和刊登](https://maihouses.com/agents)。

Found a mistake? Please open an issue. 數字有誤，歡迎開 issue 告訴我們。
