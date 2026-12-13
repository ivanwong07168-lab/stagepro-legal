# 典禮台 StagePro — 公開法律及支援頁

這個 repository 只存放 App Store 所需的公開網頁，不包含 App 源碼、金鑰、客戶資料或任何活動資料。

- 首頁：https://ivanwong07168-lab.github.io/stagepro-legal/
- 私隱政策：https://ivanwong07168-lab.github.io/stagepro-legal/privacy.html
- 支援中心：https://ivanwong07168-lab.github.io/stagepro-legal/support.html
- 使用條款：https://ivanwong07168-lab.github.io/stagepro-legal/terms.html

這些網址可直接填入 App Store Connect 的「私隱政策網址」及「支援網址」。如使用自己的域名，請把相同檔案上載到 HTTPS 目錄，並保持檔名不變。

## 首次啟用

到 **Settings → Pages → Build and deployment → Source** 選擇 **GitHub Actions**，然後在 **Actions → Deploy legal pages → Run workflow** 執行一次。之後每次推送都會自動更新。
