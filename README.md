# STAND 2F 工作入口

提供二樓現場使用的報工、SOP、扭力扳手 QC 與通知入口。本站使用純 HTML、CSS 與 JavaScript，無需安裝套件或執行建置。

網站首頁：[https://johnny6891.github.io/](https://johnny6891.github.io/)

## 頁面與功能

| 檔案 | 線上頁面 | 功能 |
| --- | --- | --- |
| `index.html` | [STAND 2F 首頁](https://johnny6891.github.io/) | 報工、SOP、QC 按鈕，以及目前頁面的 QR Code |
| `TorqueWrenchQC.html` | [扭力扳手 QC](https://johnny6891.github.io/TorqueWrenchQC.html) | 數位與機械式扭力扳手 QC 入口，提供中文、印尼文與英文標示 |
| `notify.html` | [通知入口](https://johnny6891.github.io/notify.html) | 品質異常與請購通知入口，每 60 秒向 Google Apps Script 取得通知時間 |

## 主要系統連結

- [二樓報工](https://workflow.j.standtools.com/reporting/2f)
- [數位扭力扳手 QC](https://torque-reporter.j.standtools.com/digital-qc/)
- [機械式扭力扳手 QC](https://torque-viewer.j.standtools.com/record)

SOP、品質異常與請購通知的 Google Apps Script 網址定義於對應 HTML。外部系統的登入及存取限制由各系統管理。

## 本機預覽

下載或複製此儲存庫後，可直接用瀏覽器開啟 HTML。若需透過 HTTP 預覽，可在儲存庫目錄執行：

```sh
python -m http.server 8000 --bind 127.0.0.1
```

開啟 [http://localhost:8000/](http://localhost:8000/)，按 `Ctrl+C` 停止伺服器。

QR Code 使用由 cdnjs 載入的 QRCode.js 1.0.0，需要網路連線。本機預覽首頁時，QR Code 會使用目前的本機網址；QC 頁面的 QR Code 則固定指向正式首頁。

首頁採用原生連結，在新分頁開啟報工、SOP 與 QC；停用 JavaScript 時仍可使用這三個入口。四張卡片由左至右呈扇形攤開，中央較高、兩側向外傾斜；重疊時由左至右依序在下方，報工位於最上層、QR Code 位於最下層。游標停留或鍵盤聚焦時卡片上提，仍維持原有疊放順序。螢幕寬度不足 720px 時可左右滑動查看全部入口，仍保留可閱讀的卡片尺寸。QR Code 視窗支援 Tab／Shift+Tab 焦點循環、Escape 與點擊背景關閉，關閉後焦點回到 QR Code 按鈕。套件載入或產生失敗時會顯示提示，仍可複製網址；無法自動複製時可手動複製已選取的網址。

## 維護方式

- 首頁連結的目的網址：修改 `index.html` 對應連結的 `href`。
- QC 系統的目的網址：修改 `TorqueWrenchQC.html` 對應連結的 `href`。
- 通知入口與時間來源：修改 `notify.html` 對應連結的 `href` 與 `updateTimestamps()` 中的 `fetch` 網址。
- 修改後檢查差異，確認僅變更預期內容；網址更新時也同步維護本文件。
- 發布後開啟正式頁面，確認按鈕的目的網址；若仍顯示舊內容，可重新整理並檢查 GitHub Pages 的發布狀態。

本站僅提供入口與通知時間顯示；報工與 QC 的資料處理由連結所指向的系統負責，相關後端程式不在此儲存庫內。
