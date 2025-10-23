設備商相關使用手冊

* [ATEQ_F620簡易手冊](https://github.com/user-attachments/files/22941875/ATEQ_F620.pdf)
  * [All_Fct_FS6th_Uk1.08.pdf](https://github.com/user-attachments/files/22994624/All_Fct_FS6th_Uk1.08.pdf)
  * [FG_F6_MODBUS_EN_01_200617.pdf](https://github.com/user-attachments/files/23012009/FG_F6_MODBUS_EN_01_200617.pdf)
* [鐵木真科技-恒溫水槽風冷](https://github.com/user-attachments/files/22941841/-._250208.pdf)
* [氮氣填充機使用手冊](https://github.com/user-attachments/files/22941878/Vacuum.Nitrogen.Charging.System_Cooler.Master_User.Manual_v1.00.1.pdf)

<img width="1387" height="563" alt="image" src="https://github.com/user-attachments/assets/6fb9549a-a8a0-41e5-ba0b-c75c62cebf3f" />

1. 請解釋為什麼這三種檢測儀器都需要用到刷槍(Bar-code scanner)?
2. 以ATEQ_F620為例，我看他的使用說明手冊內非常複雜，光是leak test本身就有分成三種: Test with reference、Test without reference和Test with central zero；更不用說除了leak test以外，還有分成 blockage test、operator test 、Burst test 、volume test  和 Desensitized test。
3. 恆溫水槽只提到要用Fuji人機V9系列監視與控制(但不適合長時間，因會有斷線的風險)，沒看到可以透過RS-232控制的相關說明。
4. 氮氣填充機的使用手冊也沒有詳細說到透過RS-232控制，只提到以下control logic:

<img width="576" height="304" alt="{C1524B6A-A301-4302-8201-D2FB84AAA5B3}" src="https://github.com/user-attachments/assets/f280f64a-59a5-42dd-ba04-481ac63fc6d1" />

<img width="573" height="304" alt="{F2AE75D9-D010-4096-A6CC-58A8E503B57B}" src="https://github.com/user-attachments/assets/a967163e-316f-4ee5-ac8c-115739242fd0" />



```mermaid
flowchart TD
    Start[Start UI Application] --> InputISN[User Scans/Inputs ISN via Barcode Gun]
    InputISN --> ValidateISN{Validate ISN?}
    ValidateISN -->|Invalid| ErrorMsg[Display Error Message]
    ErrorMsg --> InputISN
    ValidateISN -->|Valid| InitTest[Initiate ATEQ F620 Test via Button]
    InitTest --> CommSetup[Establish Communication: RS232 or Modbus RTU]
    CommSetup --> SendCommand[Send Test Command to ATEQ F620]
    SendCommand --> RunTest[Execute Leak Test on Device]
    RunTest --> RetrieveData[Retrieve Log Data and Results via Communication]
    RetrieveData -->|Data Retrieved| DisplayResults[Display Test Results in UI]
    RetrieveData -->|Error| ErrorRetrieval[Handle Retrieval Error]
    ErrorRetrieval --> InputISN
    DisplayResults --> UploadButton[User Clicks Upload to SFIS Button]
    UploadButton --> UploadData[Upload ISN, Log Values, and Results to SFIS]
    UploadData -->|Success| SuccessMsg[Display Upload Success]
    UploadData -->|Failure| FailureMsg[Display Upload Failure]
    FailureMsg --> UploadButton
    SuccessMsg --> End[End Process]
```

ISN 條碼：代表工件的唯一識別碼，通常由作業員以條碼槍刷入。

ATEQ F620 通訊：你可以選擇 RS232 或 Modbus RTU，建議封裝通訊模組以便日後切換。

測試結果解析：F620 回傳的 log 通常包含壓力值、洩漏率、測試狀態（PASS/FAIL），需解析並顯示。

SFIS 上傳：建議使用 REST API 或 FTP 等方式與 SFIS 系統對接，並記錄上傳狀態。

---

<h3 data-start="265" data-end="275">一、背景說明</h3>
<p data-start="276" data-end="371">ATEQ F620 是一台 <strong data-start="290" data-end="315">氣密與洩漏測試儀（Leak Tester）</strong>，可透過 <strong data-start="320" data-end="339">Modbus RTU 通訊協定</strong> 讓外部系統讀取其狀態、測試結果與警報訊息。<br data-start="361" data-end="364">
用途包含：</p>
<ul data-start="372" data-end="503">
<li data-start="372" data-end="405">
<p data-start="374" data-end="405">檢查設備是否正在運行或閒置（Idle / Running）</p>
</li>
<li data-start="406" data-end="425">
<p data-start="408" data-end="425">確認是否人工啟動並完成測試循環</p>
</li>
<li data-start="426" data-end="453">
<p data-start="428" data-end="453">取得最近一次測試結果（Pass / Fail）</p>
</li>
<li data-start="454" data-end="472">
<p data-start="456" data-end="472">監控異常與警報（Alarm）</p>
</li>
<li data-start="473" data-end="503">
<p data-start="475" data-end="503">匯出 log 或整合至 MES / SCADA 系統</p>
</li>
</ul>
<hr data-start="505" data-end="508">
<h3 data-start="510" data-end="531">二、Modbus RTU 通訊要點</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

項目 | 說明
-- | --
協定類型 | Modbus RTU (RS-485 通訊)
通訊模式 | Master-Slave；ATEQ 為 Slave
資料長度 | 每個寄存器（Register）16-bit
主要功能碼 (Function Codes) | 03：讀取保持寄存器（Read Holding Registers）04：讀取輸入寄存器（Read Input Registers）06：寫入單一寄存器（Write Single Register）10：寫入多重寄存器（Write Multiple Registers）
寄存器位址表示方式 | 文件中以 16 進位 表示（例如 0x0000）。傳輸時仍依 Modbus 標準處理。



</div></div>

<html><head></head><body>
功能 | 寄存器範圍 (16進位地址) | 用途說明 | 來源頁碼
-- | -- | -- | --
Cycle Status | 0x0000 | 顯示當前測試循環狀態（Idle / Running / Test Ended 等）。可監控是否被人工啟動。 | 📄 p.19
Result Area | 0x0060 – 0x006F | 儲存最近一次測試的數值與結果，例如壓力、洩漏率、測試時間等。 | 📄 p.24
Result Code | 0x006D | 測試結果代碼（0=未開始, 1=進行中, 2=PASS, 3=FAIL）。 | 📄 p.24
Alarm Table | 0x00C8 – 0x00DB | 顯示當前警報與異常狀態。以 bitmask 顯示警報是否啟動。 | 📄 p.30–31

</body></html>

四、監控與紀錄的邏輯流程

定期讀取 Cycle Status (0x0000)

若值為「Running」→ 測試正在進行。

若變為「Idle」→ 測試可能結束。

檢查 Result Code (0x006D)

2 表示 PASS

3 表示 FAIL

其他值為未完成或異常。

讀取 Result Area (0x0060–0x006F)

包含測試壓力、洩漏率、測試時間等資料，用於記錄 log。

讀取 Alarm Table (0x00C8–0x00DB)

若 bitmask 中有啟動位元，表示有異常或警報。

依照監控邏輯撈取結果並記錄於系統日誌或資料庫。

五、Address Mapping 的應用彈性

若僅針對 F620 並監控主要狀態與結果，可直接以寄存器地址呼叫，不需建立額外的 mapping table。

若後續系統需支援多型號（如 F28、F28+），建議建立 address mapping table，以維護跨設備兼容性。

若單機應用，可使用獨立函式方式映射，如 get_status()、get_result()、get_alarm() 等，保持結構清晰。

六、後續工作建議

確認設備實際通訊參數（Slave ID、Baud rate、Parity）。

實測寄存器回應值，確定文件位址與實機一致。

設計週期性輪詢邏輯，確保不干擾人工操作。

校對 Alarm bitmask 對應意義，以正確標示 log 中異常原因。

建立最小監控模板（建議每秒讀取：0x0000、0x006D、0x00C8）。