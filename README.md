# 雪風艦・裝備維護（離線版）

一支離線優先的裝備盤點 PWA：把車上、包包裡、倉庫裡的裝備照存放區建檔，
追蹤會過期的物資，沒訊號的地方也能盤點和找東西。

**檔案是正本，介面只是皮。** 資料是一份 JSON 檔，存在你自己的手機裡，
不經過任何伺服器、不用帳號、不用訂閱。程式碼公開，資料只存本機。

## 功能

- 存放區列表 → 逐區項目清單，整區盤點打勾（記錄盤點日期）
- 項目狀態：在位／暫移除／裝回
- 時效物資到期追蹤：已過期紅字、30 天內到期黃字、未填日期標「待鑑定」
- 狀態總覽：過期數、即將到期數、待補日期數、下個保養節點
- 全文搜尋：字串包含比對（不分大小寫，搜品名＋備註＋存放區，
  空格分開多關鍵字同時包含，完全相同＞開頭符合＞中間包含排序）
- 車輛回報：里程、胎壓檢查日期、電瓶補電日期
- JSON 匯入／匯出：匯入時驗證格式版本與筆數，不符跳警告，
  使用者確認後仍可強制匯入；只有檔案損壞到無法解析才擋下
- 深色介面、大按鈕，單手可操作；首次載入後全離線可用

## 使用方式

1. 用手機瀏覽器開啟本頁，加入主畫面（安裝為 PWA）
2. 按「匯入 JSON」選你的資料檔
3. 盤點、搜尋、填日期都在本機完成
4. 盤完按「匯出 JSON」，得到 `yukikaze_YYYY-MM-DD_HHmm.json`，
   交給線上版或其他工具匯入對帳

## 資料格式

```json
{
  "meta": {
    "format_version": 1,
    "exported_at": "2026-01-01T00:00:00.000Z",
    "exported_from": "pwa",
    "item_count": 2,
    "zone_count": 1
  },
  "zones": [
    { "id": 1, "name": "後備箱", "note": null, "lastCheckedDate": null }
  ],
  "items": [
    {
      "id": 1, "zoneId": 1, "name": "範例物資", "grade": "A",
      "quantity": "2個", "expiryDate": "2027-05-07",
      "note": null, "status": "active"
    }
  ],
  "nodes": [],
  "settings": {
    "mileage_km": "", "mileage_date": "",
    "tire_pressure_date": "", "battery_charge_date": ""
  },
  "history": []
}
```

- `grade`：`A` 時效物資（追到期日）／`B` 常備裝備／`C` 一般物資
- `status`：`active` 在位／`removed` 暫移除
- `nodes`：保養里程節點（`targetKm`、`status`、`note` 等），本 PWA 只顯示下一個

## 部署

純靜態檔案（`index.html`、`manifest.webmanifest`、`sw.js`、`icon.svg`），
放任何靜態主機即可，例如 GitHub Pages。無建置步驟、無相依套件。

## 隱私

不加密、不上傳、不追蹤。資料只存在你的裝置與你匯出的檔案裡，
請自行保管匯出檔。
