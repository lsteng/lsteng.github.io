# lsteng.github.io

ResonTeng 的個人作品集入口網站與 Google AdMob 根網域驗證倉庫。

- **入口首頁**：https://lsteng.github.io/
- **app-ads.txt**：https://lsteng.github.io/app-ads.txt
- **Google Play 開發者主頁**：https://play.google.com/store/apps/dev?id=5212763306198112376
- **YouTube 頻道**：https://www.youtube.com/@resonteng

## 收錄 Android Apps

| App | Package / Application ID | Google Play | 原始碼 |
| --- | --- | --- | --- |
| ResonTeng 聽書 | `com.aistudio.resonteng.kxmzqr` | [商店頁](https://play.google.com/store/apps/details?id=com.aistudio.resonteng.kxmzqr) | [resonteng-app](https://github.com/lsteng/resonteng-app) |
| 賣場優惠情報 | `com.aistudio.dealscout.kvrpmw` | [商店頁](https://play.google.com/store/apps/details?id=com.aistudio.dealscout.kvrpmw) | [deal-scout-app](https://github.com/lsteng/deal-scout-app) |
| 機車!紅單 | `com.minwt.reson.ticket` | [商店頁](https://play.google.com/store/apps/details?id=com.minwt.reson.ticket) | [ticket-app](https://github.com/lsteng/ticket-app) |
| R.T.投資追蹤 | `com.aistudio.resonteng.kmvxqp` | [商店頁](https://play.google.com/store/apps/details?id=com.aistudio.resonteng.kmvxqp) | [investment-tracker-app](https://github.com/lsteng/investment-tracker-app) |
| 鮮奶週報 | `com.milkweekly.app` | [商店頁](https://play.google.com/store/apps/details?id=com.milkweekly.app) | [milk-weekly-app](https://github.com/lsteng/milk-weekly-app) |

## 檔案說明

- `index.html`：純靜態入口頁（單一檔案、零相依，含 Google Play、GitHub、YouTube 導流與各 App 商店主題圖／截圖）。
- `assets/`：App icon、商店主題圖、手機截圖、YouTube 橫幅與頭像、favicon、OG 分享圖。icon 一律以各 App repo 的 mipmap 為準，避免用到改名前舊版。
- `app-ads.txt`：Google AdMob 發布商驗證檔案（`pub-5353921907963752`），凡 Play 商店網站指向 `lsteng.github.io` 網域之 App 皆可共用。
- `robots.txt`：允許全部爬取，並指向 sitemap。
- `sitemap.xml`：入口頁 sitemap，供搜尋引擎收錄。

## 經驗紀錄（2026-12-22）

### 為什麼做這個入口頁

- AdMob 的 app-ads.txt 必須放在 Play 商店網站的**根網域**才會被驗證；放在專案路徑（例如 `lsteng.github.io/ticket-app/app-ads.txt`）不算根網域。開 user-site repo `lsteng.github.io` 後，根目錄 app-ads.txt 一份，所有 App 共用，未來加廣告不用再逐一處理。
- 順便把 Play 商店、GitHub、YouTube 三方連結統一指向這個入口頁，訪客一頁看完所有作品。

### Play 商店網站改指入口頁

- 商店設定「網站」欄位改為 `https://lsteng.github.io/` 是**立即發布、不用送審**的變更。
- 但審查中的 App 先不要動，避免重啟審查；等審查通過再改。實作時分兩批：已上架的賣場優惠情報、R.T.投資追蹤、鮮奶週報先改，審查中的 ResonTeng 聽書、機車!紅單等通過後再改。
- 隱私權政策連結維持各 App repo 的 PRIVACY.md，不跟著改。

### 主題圖版式

- 商店主題圖統一版式：App icon 在左方、粗黑體標題在右方、副標一句、少數膠囊標籤，簡潔清楚，不要塞手機畫面與多行說明。
- 機車!紅單商店主題圖先刻意保留 2012 舊圖代表承接，手機截圖已是新圖；入口頁卡片改用新版式主題圖（淺粉底、紅印章 icon），原圖備份在 `assets/ticket-feature-1024x500.png`，等審查通過再決定是否換商店圖。

### Google 搜尋收錄

- 沒有 robots meta、沒有 robots.txt 時，Googlebot 預設允許爬取；robots.txt 回 404 不會擋收錄，但補上 Allow 全部＋sitemap 更明確。
- 加速收錄：Google Search Console 新增「網址前置字元」資源 `https://lsteng.github.io/`，用 HTML 標籤驗證（`<meta name="google-site-verification">` 放在 index.html 的 `<head>`，驗證後不可移除），再提交 sitemap.xml 並用網址檢查「要求建立索引」。
- 2026-12-22 已完成驗證、sitemap 提交與索引要求；收錄需要幾天，之後可用 `site:lsteng.github.io` 確認。
- [Search Console 網址檢查紀錄](https://search.google.com/search-console/inspect?resource_id=https%3A%2F%2Flsteng.github.io%2F&id=MHs-ZsUezQ-ld8jqI4-E4g&alt_id=DVyOiJCI5QhHC60fpHpQgg)

### 其他

- 靜態頁不用 AI Studio（那是產 Android App 的），單一 index.html 純靜態最適合 GitHub Pages。
- GitHub 個人檔案 pinned 放 5 個 App 加上本入口頁 repo，訪客第一眼就是完整作品集。
