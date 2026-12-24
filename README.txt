自然科小浮板 Science Float V1.1
===============================

先解壓縮，請勿在 ZIP 預覽器裡直接執行。
本機先用 Chrome 或 Edge 開啟 index.html 測試基本書寫、教學入口與浮動視窗。
教學入口會在新分頁開啟。注意保留原本的小浮板分頁。

GitHub Pages 部署
1. 新增獨立的 Repository，例如 science-float。
2. 將 index.html 和 classroom-cast.html 上傳到同一層目錄（專案根目錄）。
3. 在 Settings > Pages 設定從 main 分支 /(root) 部署。
4. 部署後以 HTTPS 的專案網址開啟 index.html。
5. 大屏投放直接入口為該專案網址加上 classroom-cast.html。
   教師平板和教室大屏都應開啟同一個投放頁的 HTTPS 網址。
6. 設定「教學入口」中的電子書、身體密碼即時統計、顯微鏡猜猜樂等實際網址。
   教學網址儲存在各自瀏覽器；不同裝置不會自動同步。

關於大屏投放
本包保留使用者先前建立的 classroom-cast.html v0.1 原始版本，尚未實際完成跨裝置測試。
它使用 PeerJS Cloud 進行配對，透過 WebRTC 傳送畫面，使用 jsDelivr 載入 PeerJS。
建議先以不含學生個資、不含私密訊息的畫面測試。
請確認網路允許第三方連線、接收裝置支援 WebRTC，以及分享端真的提供螢幕分享功能。
若 iPad 的網頁瀏覽器不支援螢幕擷取，僅部署 HTTPS 也無法解決。
請勿將「待測試」當作已確認能運作；確認成功後，可在教學入口取消待測試標籤。
若投放失敗，原本 V1 已通過的浮板功能仍獨立使用。

致謝：陳耿睿（Ray Chen）老師的「數學小浮板」分享提供教學構想啟發。
本浮板為獨立撰寫，未使用原作者的程式碼或介面素材。
原分享：https://ckj1022-art.github.io/math-float/
