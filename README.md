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

## Limits｜使用前先看

1. **Community Q&A**: first 100 Taichung communities in 591's default order; 3 without the standard ten questions were left out. One city, one day.
   只有台中、只有一天，不能代表全台灣。
2. **Listing views and titles**: "sold" is marked by the person who posted the listing and is not checked one by one. Unsold listings are not in the sample, so this does not show what makes a home sell.
   「成交」由刊登者自行標示；樣本沒有未成交的物件，不能推論怎麼寫比較好賣。
3. **AI citations**: MaiHouses chose the prompts, and some were about our own services. Our own site was cited in 43 answers and is left out of the ranking. Do not read it as a platform ranking.
   題目由邁房子挑選，不能當成平台排名。

## Full write-ups｜完整文章

- [591 社區評價可信嗎？實測 100 個社區頁](https://maihouses.com/learn/591-community-page-resident-reviews-study) ([English](https://maihouses.com/learn/taiwan-apartment-community-reviews-english))
- [591 瀏覽人數多少算正常？](https://maihouses.com/learn/591-listing-views-how-many-is-normal)
- [591 標題要寫幾個字？](https://maihouses.com/learn/591-listing-title-length-examples)
- [ChatGPT 推薦房仲和找房網站時引用誰？](https://maihouses.com/learn/chatgpt-citation-study-taiwan-real-estate-2026)

## About MaiHouses｜關於邁房子

MaiHouses (邁房子) is a real estate community platform in Taiwan with property listings, community reviews from verified residents, and service records for real estate agents. Agents can register and list for free: [maihouses.com/agents](https://maihouses.com/agents).

邁房子是台灣的房地產社群平台，提供房源資訊、社區評價與房仲服務紀錄。房仲可以[免費註冊和刊登](https://maihouses.com/agents)。

Found a mistake? Please open an issue. 數字有誤，歡迎開 issue 告訴我們。
