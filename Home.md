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

To incorporate the provided workflow for the N₂ filler (and similar workflows for the ATEQ F620 and water bath) into your Windows Forms C# GUI, including support for a barcode reader as a digital output (DO) and uploading to a Shop Floor Information System (SFIS), I’ll modify the previously described layout for each tab in the **TabControl**. The workflow involves scanning an ISN (Item Serial Number) via a barcode reader, validating it, initiating a test, retrieving and displaying results, and uploading data to SFIS. I’ll focus on updating the GUI layout using the MSVS Toolbox to reflect these requirements, ensuring it remains non-programmer-friendly. Each tab will have controls tailored to the workflow, including a barcode input field, validation feedback, test initiation buttons, result displays, and an SFIS upload button. I’ll also address RS-232 communication and barcode reader integration considerations.

### Updated GUI Layout Overview
Each tab (ATEQ F620, Water Bath, N₂ Filler) will follow the workflow:
1. **Barcode Input**: A text box for ISN input from a barcode reader (assumed to send data as keyboard input).
2. **Validation Feedback**: A label to show ISN validation status (Valid/Invalid).
3. **Test Controls**: Buttons to initiate tests and retrieve results.
4. **Result Display**: Text boxes or a DataGridView to show test results.
5. **SFIS Upload**: A button to upload ISN and results to SFIS, with success/failure feedback.
6. **Log Display**: A shared DataGridView (outside tabs) for logging all device data.

### Assumptions
- The barcode reader acts as a DO, emulating keyboard input (common for USB barcode scanners), so the GUI captures ISN in a text box.
- SFIS upload involves sending data to an external system (e.g., via API or database), but specific details aren’t provided, so I’ll include a generic upload button and status label.
- RS-232 communication for ATEQ F620 uses Modbus RTU (per previous context); water bath and N₂ filler protocols are unspecified but assumed to use RS-232 with similar command-response patterns.
- Each device’s workflow mirrors the N₂ filler’s flowchart, adjusted for device-specific parameters (e.g., ATEQ F620: pressure/leak rate; water bath: temperature; N₂ filler: pressure).

### Step-by-Step GUI Modifications Using the Toolbox

#### 1. **Open the Form Designer**
- In **Solution Explorer**, double-click `Form1.cs` to open the Form Designer.
- Ensure the **Toolbox** is visible (`View > Toolbox` or `Ctrl+Alt+X`).
- Assume the existing **TabControl** with three tabs (`ATEQ F620`, `Water Bath`, `N₂ Filler`) from the previous setup.

#### 2. **Modify the ATEQ F620 Tab**
This tab supports barcode scanning, test initiation, result retrieval, and SFIS upload.

- **Select the ATEQ F620 Tab**:
  - Click the `ATEQ F620` tab in the TabControl.
- **Add Barcode Input and Validation**:
  - Drag a **Label** (Toolbox > Common Controls) onto the tab.
    - Set **Text** to `ISN (Scan Barcode):`.
    - Set **Location** to `20, 20`.
  - Drag a **TextBox** next to the label.
    - Set **Name** to `txtISNATEQ`.
    - Set **Size** to `150, 20`, **Location** to `120, 20`.
    - Set **MaxLength** to match expected ISN length (e.g., `50`).
  - Drag another **Label** for validation feedback.
    - Set **Name** to `lblISNStatusATEQ`.
    - Set **Text** to `(Scan to validate)`.
    - Set **ForeColor** to `Blue` (for neutral status).
    - Set **Location** to `280, 20`.
- **Add Test Control Buttons**:
  - Drag a **Button** for initiating the test.
    - Set **Name** to `btnStartATEQ`.
    - Set **Text** to `Start Leak Test`.
    - Set **Location** to `20, 60`, **Size** to `120, 30`.
    - Set **Enabled** to `false` (enable after valid ISN).
  - Drag a **Button** for resetting.
    - Set **Name** to `btnResetATEQ`.
    - Set **Text** to `Reset`.
    - Set **Location** to `150, 60`.
  - Drag a **Button** for reading results.
    - Set **Name** to `btnReadLastATEQ`.
    - Set **Text** to `Read Last Result`.
    - Set **Location** to `280, 60`.
- **Add Result Display**:
  - Drag a **Label** and **TextBox** for key results.
    - Label: **Text** = `Pressure (Pa):`, **Location** = `20, 100`.
    - TextBox: **Name** = `txtPressureATEQ`, **ReadOnly** = `true`, **Location** = `120, 100`.
    - Label: **Text** = `Leak Rate (cm³/min):`, **Location** = `20, 140`.
    - TextBox: **Name** = `txtLeakRateATEQ`, **ReadOnly** = `true`, **Location** = `120, 140`.
    - Label: **Text** = `Test Status:`, **Location** = `20, 180`.
    - TextBox: **Name** = `txtStatusATEQ`, **ReadOnly** = `true`, **Location** = `120, 180`.
  - Drag a **DataGridView** for FIFO results (optional, if needed).
    - Set **Name** to `dgvFIFOATEQ`.
    - Set **Size** to `400, 150`, **Location** to `20, 220`.
    - Add columns: `Program`, `Pressure`, `Leak Rate`, `Status` (via **Columns** property).
- **Add SFIS Upload Controls**:
  - Drag a **Button** for uploading to SFIS.
    - Set **Name** to `btnUploadSFISATEQ`.
    - Set **Text** to `Upload to SFIS`.
    - Set **Location** to `20, 400`, **Size** to `120, 30`.
    - Set **Enabled** to `false` (enable after results retrieved).
  - Drag a **Label** for upload status.
    - Set **Name** to `lblSFISStatusATEQ`.
    - Set **Text** to `(Upload status)`.
    - Set **Location** to `150, 400`.
- **Group Controls**:
  - Drag a **GroupBox** (Toolbox > Containers).
    - Set **Text** to `ATEQ F620 Controls`.
    - Set **Size** to `450, 450`.
    - Move all controls into the GroupBox for organization.

#### 3. **Modify the Water Bath Tab**
This tab supports barcode input, temperature control, status reading, and SFIS upload.

- **Select the Water Bath Tab**:
  - Click the `Water Bath` tab.
- **Add Barcode Input and Validation**:
  - Label: **Text** = `ISN (Scan Barcode):`, **Location** = `20, 20`.
  - TextBox: **Name** = `txtISNWater`, **Size** = `150, 20`, **Location** = `120, 20`.
  - Label: **Name** = `lblISNStatusWater`, **Text** = `(Scan to validate)`, **ForeColor** = `Blue`, **Location** = `280, 20`.
- **Add Test Control Buttons**:
  - Button: **Name** = `btnSetTempWater`, **Text** = `Set Temperature`, **Location** = `20, 60`, **Enabled** = `false`.
  - Button: **Name** = `btnStartWater`, **Text** = `Start Heating`, **Location** = `150, 60`.
  - Button: **Name** = `btnReadStatusWater`, **Text** = `Read Status`, **Location** = `280, 60`.
- **Add Input and Result Display**:
  - Label: **Text** = `Temperature (°C):`, **Location** = `20, 100`.
  - NumericUpDown: **Name** = `nudTempWater`, **Minimum** = `0`, **Maximum** = `100`, **DecimalPlaces** = `1`, **Location** = `120, 100`.
  - Label: **Text** = `Status:`, **Location** = `20, 140`.
  - TextBox: **Name** = `txtStatusWater`, **ReadOnly** = `true`, **Location** = `120, 140`.
- **Add SFIS Upload Controls**:
  - Button: **Name** = `btnUploadSFISWater`, **Text** = `Upload to SFIS`, **Location** = `20, 200`, **Enabled** = `false`.
  - Label: **Name** = `lblSFISStatusWater`, **Text** = `(Upload status)`, **Location** = `150, 200`.
- **Group Controls**:
  - GroupBox: **Text** = `Water Bath Controls`, **Size** = `450, 250`, move all controls inside.

#### 4. **Modify the N₂ Filler Tab**
This tab follows the provided workflow exactly.

- **Select the N₂ Filler Tab**:
  - Click the `N₂ Filler` tab.
- **Add Barcode Input and Validation**:
  - Label: **Text** = `ISN (Scan Barcode):`, **Location** = `20, 20`.
  - TextBox: **Name** = `txtISNN2`, **Size** = `150, 20`, **Location** = `120, 20`.
  - Label: **Name** = `lblISNStatusN2`, **Text** = `(Scan to validate)`, **ForeColor** = `Blue`, **Location** = `280, 20`.
- **Add Test Control Buttons**:
  - Button: **Name** = `btnStartN2`, **Text** = `Start Fill`, **Location** = `20, 60`, **Enabled** = `false`.
  - Button: **Name** = `btnStopN2`, **Text** = `Stop Fill`, **Location** = `150, 60`.
  - Button: **Name** = `btnReadPressureN2`, **Text** = `Read Pressure`, **Location** = `280, 60`.
- **Add Result Display**:
  - Label: **Text** = `Pressure (Pa):`, **Location** = `20, 100`.
  - TextBox: **Name** = `txtPressureN2`, **ReadOnly** = `true`, **Location** = `120, 100`.
  - Label: **Text** = `Status:`, **Location** = `20, 140`.
  - TextBox: **Name** = `txtStatusN2`, **ReadOnly** = `true`, **Location** = `120, 140`.
- **Add SFIS Upload Controls**:
  - Button: **Name** = `btnUploadSFISN2`, **Text** = `Upload to SFIS`, **Location** = `20, 200`, **Enabled** = `false`.
  - Label: **Name** = `lblSFISStatusN2`, **Text** = `(Upload status)`, **Location** = `150, 200`.
- **Group Controls**:
  - GroupBox: **Text** = `N₂ Filler Controls`, **Size** = `450, 250`, move all controls inside.

#### 5. **Update the Common Logging Area**
- Keep the **DataGridView** outside the TabControl for shared logging.
  - Set **Name** = `dgvLog`, **Size** = `600, 200`, **Location** below TabControl (e.g., `20, 500`).
  - Add columns: `Timestamp`, `Device`, `ISN`, `Parameter`, `Value`, `Status`.
- Add a **Button** for saving the log:
  - **Name** = `btnSaveLog`, **Text** = `Save Log`, **Location** = `20, 720`.
- Add a **Label** for general status (e.g., communication errors):
  - **Name** = `lblGeneralStatus`, **Text** = `(Status)`, **Location** = `150, 720`.

#### 6. **Enhance Usability for Non-Programmers**
- **Form Properties**:
  - Set **Text** = `Multi-Device Data Logger`.
  - Set **FormBorderStyle** = `FixedSingle`, **MaximizeBox** = `false`.
- **ToolTips**:
  - Drag a **ToolTip** component (Toolbox > Common Controls) onto the form.
  - Set ToolTip text for key controls, e.g.:
    - `txtISNATEQ`: `Scan barcode to enter ISN`.
    - `btnStartATEQ`: `Click to start leak test after valid ISN`.
    - `btnUploadSFISATEQ`: `Upload test results to SFIS`.
- **Dynamic Feedback**:
  - Set validation labels (`lblISNStatus*`) to change colors: `Green` for valid, `Red` for invalid.
  - Set SFIS status labels to `Green` for success, `Red` for failure.
- **Align Controls**:
  - Use **Format > Align** and **Format > Spacing** to ensure consistent layout across tabs.

#### 7. **Barcode Reader Integration**
- **Assumption**: The barcode reader sends ISN as keyboard input to the focused text box (`txtISN*`).
- In the code-behind, handle the `TextChanged` or `KeyDown` event of each ISN text box to validate input (e.g., check format/length).
- Example (to be added in `Form1.cs`):
  ```csharp
  private void txtISNATEQ_TextChanged(object sender, EventArgs e)
  {
      string isn = txtISNATEQ.Text;
      if (ValidateISN(isn)) // Implement validation logic
      {
          lblISNStatusATEQ.Text = "Valid ISN";
          lblISNStatusATEQ.ForeColor = Color.Green;
          btnStartATEQ.Enabled = true;
      }
      else
      {
          lblISNStatusATEQ.Text = "Invalid ISN";
          lblISNStatusATEQ.ForeColor = Color.Red;
          btnStartATEQ.Enabled = false;
      }
  }
  private bool ValidateISN(string isn)
  {
      // Example: Check if ISN is non-empty and matches expected format
      return !string.IsNullOrEmpty(isn) && isn.Length >= 5; // Adjust per your ISN format
  }
  ```
- Repeat for `txtISNWater` and `txtISNN2`.

#### 8. **RS-232 Communication Setup**
- Add three **SerialPort** components (Toolbox > Components):
  - Names: `serialPortATEQ`, `serialPortWater`, `serialPortN2`.
  - Configure in code (e.g., in `Form1_Load`):
    ```csharp
    private void Form1_Load(object sender, EventArgs e)
    {
        serialPortATEQ.PortName = "COM1"; // Adjust per device
        serialPortATEQ.BaudRate = 19200; // ATEQ F620 default
        serialPortATEQ.Parity = Parity.None;
        serialPortATEQ.DataBits = 8;
        serialPortATEQ.StopBits = StopBits.One;
        // Configure serialPortWater, serialPortN2 similarly
    }
    ```
- For ATEQ F620, use **NModbus** (install via NuGet: `Install-Package NModbus`) for Modbus RTU commands (e.g., write 0x0001 to start cycle).
- For water bath and N₂ filler, implement device-specific protocols (check manuals for command formats).

#### 9. **SFIS Upload Placeholder**
- Add click event handlers for `btnUploadSFIS*` buttons.
- Example for N₂ filler:
  ```csharp
  private void btnUploadSFISN2_Click(object sender, EventArgs e)
  {
      try
      {
          // Placeholder: Implement SFIS upload (e.g., HTTP POST or database insert)
          string isn = txtISNN2.Text;
          string pressure = txtPressureN2.Text;
          string status = txtStatusN2.Text;
          // Upload logic here
          lblSFISStatusN2.Text = "Upload Successful";
          lblSFISStatusN2.ForeColor = Color.Green;
          // Log to DataGridView
          dgvLog.Rows.Add(DateTime.Now, "N2 Filler", isn, "Pressure", pressure, status);
      }
      catch (Exception ex)
      {
          lblSFISStatusN2.Text = $"Upload Failed: {ex.Message}";
          lblSFISStatusN2.ForeColor = Color.Red;
      }
  }
  ```
- Implement actual SFIS upload based on your system’s API/database requirements.

#### 10. **Updated Form Layout (Textual Representation)**
```
Form: Multi-Device Data Logger
--------------------------------
| [TabControl]                 |
| [ATEQ F620 | Water Bath | N₂ Filler] |
|                              |
| [ATEQ F620 Tab]              |
| GroupBox: ATEQ F620 Controls |
|   ISN: [TextBox] [Status Label] |
|   [Start Leak Test Button] [Reset Button] [Read Last Result Button] |
|   Pressure: [TextBox]        |
|   Leak Rate: [TextBox]       |
|   Status: [TextBox]          |
|   [Upload to SFIS Button] [SFIS Status Label] |
|   [DataGridView: FIFO Results] |
|                              |
| [Water Bath Tab]             |
| GroupBox: Water Bath Controls|
|   ISN: [TextBox] [Status Label] |
|   [Set Temperature Button] [Start Heating Button] [Read Status Button] |
|   Temperature: [NumericUpDown] |
|   Status: [TextBox]          |
|   [Upload to SFIS Button] [SFIS Status Label] |
|                              |
| [N₂ Filler Tab]              |
| GroupBox: N₂ Filler Controls |
|   ISN: [TextBox] [Status Label] |
|   [Start Fill Button] [Stop Fill Button] [Read Pressure Button] |
|   Pressure: [TextBox]        |
|   Status: [TextBox]          |
|   [Upload to SFIS Button] [SFIS Status Label] |
|                              |
| [DataGridView: Log]          |
| [Save Log Button] [General Status Label] |
--------------------------------
```

|嚴重性|程式碼|說明|專案|檔案|行|隱藏項目狀態|
|-----|------|----|----|---|---|---------|
|錯誤|CS0246|找不到類型或命名空間名稱 'ModbusClient' (是否遺漏了 using 指示詞或組件參考?)|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\ATEQ\AteqModbusReader.cs|11|作用中|
|錯誤|CS0246|找不到類型或命名空間名稱 'ModbusClient' (是否遺漏了 using 指示詞或組件參考?)|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\ATEQ\AteqModbusReader.cs|18|作用中|
|錯誤|CS0246|找不到類型或命名空間名稱 'IAteqReader' (是否遺漏了 using 指示詞或組件參考?)|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|8|作用中|
|錯誤|CS0246|找不到類型或命名空間名稱 'AteqModbusReader' (是否遺漏了 using 指示詞或組件參考?)|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|19|作用中|
|錯誤|CS0103|名稱 'lblATEQStatus' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|20|作用中|
|錯誤|CS0103|名稱 'lblATEQStatus' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|24|作用中|
|錯誤|CS0103|名稱 'txtLeakATEQ' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs	89|作用中|
|錯誤|CS0103|名稱 'lblResultATEQ' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|90|作用中|
|錯誤|CS0103|名稱 'lblATEQStatus' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|91|作用中|
|錯誤|CS0103|名稱 'lblATEQStatus' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|95|作用中|


