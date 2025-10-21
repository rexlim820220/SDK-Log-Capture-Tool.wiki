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

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/ba8f5d0f-293b-4867-99cc-d1939161411a" />
