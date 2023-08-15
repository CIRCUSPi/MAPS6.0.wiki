## WiFi 設定方式
1. 按住 MASP6 AP Mode 按鈕持續約20秒（直到 OLED 時間停止）。
   
   ![MAPS_AP_Button](https://github.com/CIRCUSPi/MAPS6.0/assets/48882022/85b46bdb-3729-4263-bc7d-bc5f63a77318)
2. 使用行動裝置或筆電連接 WiFi，名稱："MPAS6_V7.0.0 1.2"。
   
   ![圖片](https://github.com/CIRCUSPi/MAPS6.0/assets/48882022/fabbba9f-7a17-43fc-b4c0-bb8e6ae85feb)
3. 開啟瀏覽器在網址列輸入IP: 10.0.0.1，選擇目標 WiFi 並輸入密碼，按下確認鍵後等待 MAPS6 重新啟動。

   ![圖片](https://github.com/CIRCUSPi/MAPS6.0/assets/48882022/79f99a7b-c3b3-4542-9794-3f2962fe01d8)
4. 檢查 MAPS OLED 右下角是否標示 "W" 字樣，表示 WiFi 已連線（若同時有使用 NBIOT 則會以 NBIOT 優先，NBIOT 標示 "N" 字樣）。

   ![圖片](https://github.com/CIRCUSPi/MAPS6.0/assets/48882022/83f71b68-b052-48ac-92be-8c8ed2f4b987)

## OLED 標示說明

標示項目 | 說明 | 單位 | 備註
-- | -- | -- | --
ID | 裝置 ID | - |  
Date | 時間 | UTC |  
Temp | 溫度 | °C |  
RH | 濕度 | % |  
PM2.5 | 細懸浮微粒 | µg/m³ |  
TVOC | 揮發性有機物 | ppb |  
CO2 | 二氧化碳 | ppm | 無選配顯示 -1
csq | NBIoT 訊號強度 | Index | 範圍 0~31<br>建議最低 16<br>推薦 20以上
Vx.x.x | 版本 | - |  
右下角 | 通訊方式<br>N：NBIoT<br>W：WiFi<br>  - ：無任何網路連接 | - |  

## 雲端 Dashboard
- 進入以下網址查看雲端資料（\<device_id\>替換為機器裝置 ID）
- 資料上傳頻率：五分鐘一次

https://pm25.lass-net.org/grafana/d/airbox_dashboard2/airdata-coandvoc?orgId=2&var-device_id=<device_id>

![Dashboard](https://github.com/CIRCUSPi/MAPS6.0/blob/master/images/lass_1.png)

## 本地 Log 資料
- 資料以 CSV 格式存放在SD卡內。
- 資料儲存頻率：每分鐘一筆。
![圖片](https://github.com/CIRCUSPi/MAPS6.0/assets/48882022/06109e66-e6ec-4e50-bab9-59fb5b3b4bcb)

Log 項目 | 說明
-- | --
Device ID | 裝置 ID
Date | 日期
Time | 時間
Temperature | 溫度
Humidity | 濕度
PM2.5_AE | PM2.5
PM1.0_AE | PM1
PM10.0_AE | PM10
Illuminance | 照度
CO2 | 二氧化碳
TVOC | 揮發性有機物
longitude | GPS 經度
latitude | GPS 緯度
