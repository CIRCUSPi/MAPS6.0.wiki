## WiFi 設定方式
1. 按住MASP6 AP Mode按鈕持續20秒。
2. 使用行動裝置或筆電連接 WiFi MPAS6_V7.0.0 1.2。
3. 開啟瀏覽器輸入IP: 10.0.0.1。
4. 選擇目標WiFi並輸入密碼。
5. 按下確認鍵後等待MAPS6重新啟動即可連接目標WiFi。

## WiFi & NB-IoT 模式
網路使用優先權 WiFi > NB-IoT

- ID：裝置ID
- Date：UTC時間
- Temp：溫度
- RH：濕度
- PM2.5：細懸浮微粒
- TVOC：揮發性有機物
- CO2：二氧化碳
- csq：NBIoT與基地台連接訊號（0~31，建議最低16，推薦20以上）
- Vx.x.x：版本
- 右下角：通訊方式（N：NBIoT, W：WiFi, -：無任何網路連接）
![NBIOT icon](./images/nb.jpg)
![NBIOT icon](./images/wifi.jpg)

## 雲端資料
- 進入以下網址查看雲端資料（\<device_id\>替換為機器裝置ID）
- 資料上傳頻率：五分鐘一次

https://pm25.lass-net.org/grafana/d/airbox_dashboard2/airdata-coandvoc?orgId=2&var-device_id=<device_id>


![NBIOT icon](./images/lass_1.png)

## 本地資料
- 資料存放在SD卡內。
- 資料儲存頻率：每分鐘一筆

## GPS
- GPS訊號需要再室外或窗邊才可順利收到

## 其他說明資料
- [MAPSV6-使用完全手冊(中英文)](https://maps6-user-guide.gitbook.io/mapsv6-manual-book-zh/)
- [感測器資料格式](https://maps6-user-guide.gitbook.io/mapsv6-manual-book-zh/zi-liao-ge-shi)
- [PM25 Open Data API](https://app.swaggerhub.com/apis-docs/I2875/PM25_Open_Data/1.0.0)
- [MAPS6_NTU_Special/book](https://github.com/SCWhite/MAPS6_NTU_Special/tree/master/book)


## Lass Server MQTT Protocol Config
- MQTT Broker: 35.162.236.171
- Port : 8883
- MQTT ID: Device ID(MAC)
- Username: maps
- Password: iisnrl
- Topic: MAPS/MAPS6/<Device ID(MAC)>
