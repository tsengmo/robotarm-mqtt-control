# 機械手臂點動控制

ESP32 機械手臂點動控制（WiFi + MQTT，broker.emqx.io），連續旋轉版 MG996R × 6，按住轉動、放開停止。
MQTT 主題：`shutech/robotarm-jog/<DEVICE_ID>`；放開、斷網或切換 App 都會停止，MQTT 斷線時立即停止全部動作。
接線、校正與指令格式見 `robotarm_jog/robotarm_jog.ino` 檔頭註解。

> 注意：本 repo 目前只有 ESP32 韌體，未包含網頁控制介面；需另行以 MQTT 用戶端對 `BASE/cmd` 發送點動指令（格式見檔頭註解），或自行補上控制頁。

Wi-Fi 名稱與密碼已改為 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` 預留位置，燒錄前請自行填入；`DEVICE_ID` 也請改成獨一無二的名稱（公用 broker）。

## 需要的函式庫

- PubSubClient
- ESP32Servo
- WiFi 為 ESP32 Arduino Core 內建

## 使用方式

1. 先安裝上列函式庫，再用 Arduino IDE 開啟 `robotarm_jog/robotarm_jog.ino`。
2. 開發板選 ESP32 Dev Module，選對 COM 埠後上傳燒錄。
3. 燒錄前先把程式中的 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` 改成自己的網路資訊（請勿把真實帳密提交到公開 repo）。
4. 馬達由外部 5~6V 電源供電（≥5A）並與 ESP32 共地，禁止由 ESP32 供電；開啟序列埠監控視窗確認連線狀態。
