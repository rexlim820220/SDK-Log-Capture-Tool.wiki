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

我們之前提過，接下來的重點會放在透過Modbus RTU和ATEQ F620溝通。在檢視了別人寫好的`\SharedLibraries0924\SharedLibraries`後，我透過關鍵字找到以下程式片段:

```
MtdElectricCylinder\Controller\ElecCylinderController.cs:37:        private readonly IElecCylinderModbus modBus;
MtdElectricCylinder\Controller\ElecCylinderController.cs:46:        internal ElecCylinderController(ElecCylinderData data, IElecCylinderModbus mtdModeBus, Ini config)
MtdElectricCylinder\Controller\ElecCylinderController.cs:52:            modBus = mtdModeBus;
MtdElectricCylinder\Controller\ElecCylinderController.cs:238:            HwReturnData<ModbusRtuReturnData> data = Servo(isOn);
MtdElectricCylinder\Controller\ElecCylinderController.cs:247:            HwReturnData<Dictionary<string, ModbusRtuReturnData>> data = Initial();
MtdElectricCylinder\Controller\ElecCylinderController.cs:256:            HwReturnData<Dictionary<string, ModbusRtuReturnData>> data = MovePosition(positionMM, motionType, setting); //, motionPosType
MtdElectricCylinder\Controller\ElecCylinderController.cs:265:            HwReturnData<ModbusRtuReturnData> data = ClearError();
MtdElectricCylinder\Controller\ElecCylinderController.cs:283:                        modBus.UpdatePortName(portName);
MtdElectricCylinder\Controller\ElecCylinderController.cs:396:        public HwReturnData<ModbusRtuReturnData> Servo(bool isOn)
MtdElectricCylinder\Controller\ElecCylinderController.cs:398:            HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>();
MtdElectricCylinder\Controller\ElecCylinderController.cs:403:                result = modBus.Servo(ElecCylinderData.Id, isOn);
MtdElectricCylinder\Controller\ElecCylinderController.cs:430:                HwReturnData<ModbusRtuReturnData> exceptionData = SetExceptionLog(Categories.ELEC_CYLINDER, ex);
MtdElectricCylinder\Controller\ElecCylinderController.cs:443:        public HwReturnData<Dictionary<string, ModbusRtuReturnData>> Initial()
MtdElectricCylinder\Controller\ElecCylinderController.cs:445:            HwReturnData<Dictionary<string, ModbusRtuReturnData>> result = new HwReturnData<Dictionary<string, ModbusRtuReturnData>>();
MtdElectricCylinder\Controller\ElecCylinderController.cs:450:                result = modBus.Initial(ElecCylinderData.Id);
MtdElectricCylinder\Controller\ElecCylinderController.cs:480:                HwReturnData<ModbusRtuReturnData> exceptionData = SetExceptionLog(Categories.ELEC_CYLINDER, ex);
MtdElectricCylinder\Controller\ElecCylinderController.cs:494:        public HwReturnData<Dictionary<string, ModbusRtuReturnData>> MovePoint(string pointName, ElecCylinderMotionType motionType, ElecCylinderSetting setting = null)
MtdElectricCylinder\Controller\ElecCylinderController.cs:496:            HwReturnData<Dictionary<string, ModbusRtuReturnData>> result = new HwReturnData<Dictionary<string, ModbusRtuReturnData>>();
MtdElectricCylinder\Controller\ElecCylinderController.cs:505:                HwReturnData<ModbusRtuReturnData> exceptionData = SetExceptionLog(Categories.ELEC_CYLINDER, ex);
MtdElectricCylinder\Controller\ElecCylinderController.cs:523:        public HwReturnData<Dictionary<string, ModbusRtuReturnData>> MovePosition(decimal positionMM, ElecCylinderMotionType motionType, ElecCylinderSetting setting = null) //, ElecCylinderMotionPosType motionPosType = ElecCylinderMotionPosType.Absoulate
MtdElectricCylinder\Controller\ElecCylinderController.cs:525:            HwReturnData<Dictionary<string, ModbusRtuReturnData>> result = new HwReturnData<Dictionary<string, ModbusRtuReturnData>>();
MtdElectricCylinder\Controller\ElecCylinderController.cs:560:                result = modBus.MovePosition(ElecCylinderData.Id, settingValue, ctlValue);
MtdElectricCylinder\Controller\ElecCylinderController.cs:615:                HwReturnData<ModbusRtuReturnData> exceptionData = SetExceptionLog(Categories.ELEC_CYLINDER, ex);
MtdElectricCylinder\Controller\ElecCylinderController.cs:629:        public HwReturnData<ModbusRtuReturnData> ClearError()
MtdElectricCylinder\Controller\ElecCylinderController.cs:631:            HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>();
MtdElectricCylinder\Controller\ElecCylinderController.cs:636:                result = modBus.ClearError(ElecCylinderData.Id);
MtdElectricCylinder\Controller\ElecCylinderController.cs:671:                HwReturnData<ModbusRtuReturnData> exceptionData = SetExceptionLog(Categories.ELEC_CYLINDER, ex);
MtdElectricCylinder\Controller\ElecCylinderController.cs:694:        private HwReturnData<ModbusRtuReturnData> SetExceptionLog<T>(Categories category, T ex, [CallerMemberName] string memberName = "") where T : Exception
MtdElectricCylinder\Controller\ElecCylinderController.cs:698:            return new HwReturnData<ModbusRtuReturnData>()
MtdElectricCylinder\Controller\ElecCylinderController.cs:713:                    modBus.ReadResponseRegister((byte)ElecCylinderData.Id);
MtdElectricCylinder\Controller\ElecCylinderController.cs:714:                    Dictionary<ElecCylinderResponseType, bool> data = modBus.GetResponseStatus((byte)ElecCylinderData.Id);
MtdElectricCylinder\Controller\ElecCylinderController.cs:719:                    errorCode = modBus.GetErrorCode(ElecCylinderData.Id);
MtdElectricCylinder\Controller\ElecCylinderController.cs:720:                    currentPos  = modBus.GetCurrentPosition(ElecCylinderData.Id);
MtdElectricCylinder\Controller\ElecCylinderController.cs:741:            if (modBus != null) modBus.Dispose();
MtdElectricCylinder\ElecCylinderFactory.cs:91:                        #region Create Modbus
MtdElectricCylinder\ElecCylinderFactory.cs:94:                        AbsElecCylinderModbus modbus = CreateModbus(portSetting);
MtdElectricCylinder\ElecCylinderFactory.cs:95:                        if (modbus == null) throw new Exception("Create modbus fail!" + Environment.NewLine + "Please check " + dataConfig.IniFilePath + " and " + serialPortSettingConfig.IniFilePath);
MtdElectricCylinder\ElecCylinderFactory.cs:96:                        #endregion Create Modbus
MtdElectricCylinder\ElecCylinderFactory.cs:99:                        modbus.SetId(data.Id);
MtdElectricCylinder\ElecCylinderFactory.cs:102:                        ElecCylinderController controller = new ElecCylinderController(data, modbus, dataConfig);
MtdElectricCylinder\ElecCylinderFactory.cs:233:        private AbsElecCylinderModbus CreateModbus(SerialPortSetting portSetting)
MtdElectricCylinder\ElecCylinderFactory.cs:235:            AbsElecCylinderModbus result = null;
MtdElectricCylinder\ElecCylinderFactory.cs:236:            IEnumerable<KeyValuePair<string, AbsElecCylinderModbus>> enumModbus = ElecCylinderModbusPool.GetInstance().ModbusPool
MtdElectricCylinder\ElecCylinderFactory.cs:238:            if (enumModbus.Count().Equals(1)) result = enumModbus.First().Value;
MtdElectricCylinder\ElecCylinderFactory.cs:239:            else if (enumModbus.Count().Equals(0))
MtdElectricCylinder\ElecCylinderFactory.cs:244:                        result = new ElecCylinderModbus(portSetting);
MtdElectricCylinder\ElecCylinderFactory.cs:247:                        result = new VirtualModbus(portSetting);
MtdElectricCylinder\ElecCylinderFactory.cs:250:                ElecCylinderModbusPool.GetInstance().ModbusPool.TryAdd(portSetting.PortName, result);
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:14:    internal class ElecCylinderModbusPool:IDisposable
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:16:        private static ElecCylinderModbusPool instance;
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:17:        public static ElecCylinderModbusPool GetInstance()
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:19:            if (instance == null) instance = new ElecCylinderModbusPool();
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:23:        private ConcurrentDictionary<string, AbsElecCylinderModbus> modbusPool;
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:24:        public ConcurrentDictionary<string, AbsElecCylinderModbus> ModbusPool { get { return modbusPool; } }
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:25:        private ElecCylinderModbusPool() { modbusPool = new ConcurrentDictionary<string, AbsElecCylinderModbus>(); }
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:28:            if (modbusPool.Count > 0)
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:30:                ConcurrentDictionary<string, AbsElecCylinderModbus> newPool = new ConcurrentDictionary<string, AbsElecCylinderModbus>();
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:31:                Interlocked.Exchange(ref modbusPool, newPool);
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:36:            if (modbusPool != null)
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:38:                if (modbusPool.Count > 0) modbusPool.Clear();
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:39:                modbusPool = null;
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:55:    internal abstract class AbsElecCylinderModbus : IElecCylinderModbus, IDisposable
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:64:        public AbsElecCylinderModbus(SerialPortSetting setting)
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:113:        protected abstract HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderSettingType settingType, ushort value, bool isWrite, [CallerMemberName] string memberName = "");
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:114:        protected abstract HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderFuncType funcType, ushort value, [CallerMemberName] string memberName = "");
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:115:        protected abstract HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderFuncType funcType, List<ushort> value, [CallerMemberName] string memberName = "");
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:119:        public abstract HwReturnData<ModbusRtuReturnData> Servo(ushort id, bool isServoOn);
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:120:        public abstract HwReturnData<Dictionary<string, ModbusRtuReturnData>> Initial(ushort id);
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:121:        public abstract HwReturnData<Dictionary<string, ModbusRtuReturnData>> MovePosition(ushort id, Dictionary<ElecCylinderSettingType, ushort> settingValue, Dictionary<ElecCylinderCtlType, bool> ctlValue);
MtdElectricCylinder\Modbus\AbsCylinderModbus.cs:122:        public abstract HwReturnData<ModbusRtuReturnData> ClearError(ushort id);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:13:    internal class ElecCylinderModbus : AbsElecCylinderModbus
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:17:        private MtdModBus modbus;
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:18:        public ElecCylinderModbus(SerialPortSetting setting): base(setting)
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:20:            CreateModBus(false);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:23:        private void CreateModBus(bool throwEx)
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:27:                modbus = new MtdModBus(portSetting.PortName, portSetting.BaudRate, portSetting.DataBits, portSetting.PortParity, portSetting.PortStopBits, portSetting.ReadTimeout);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:48:                { ElecCylinderFuncType.Servo, new FuncMappingData(){ Address =  0x1605, ReadWrite = MtdModBus.WRITE} },
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:49:                { ElecCylinderFuncType.Initial, new FuncMappingData() { Address = 0x1605, ReadWrite = MtdModBus.WRITE} },
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:50:                { ElecCylinderFuncType.Motion, new FuncMappingData(){ Address = 0x1600, ReadWrite = MtdModBus.MULTIPLE_WRITE } },
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:51:                { ElecCylinderFuncType.ClearError, new FuncMappingData() { Address = 0x1605, ReadWrite = MtdModBus.WRITE } },
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:52:                { ElecCylinderFuncType.CurrPosition, new FuncMappingData() { Address = 0x160c, ReadWrite = MtdModBus.READ } },
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:53:                { ElecCylinderFuncType.ReadError, new FuncMappingData() { Address = 0x160f, ReadWrite = MtdModBus.READ } },
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:54:                { ElecCylinderFuncType.StatusResponse, new FuncMappingData() { Address = 0x1611, ReadWrite = MtdModBus.READ } }
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:85:        protected override HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderSettingType settingType, ushort value, bool isWrite, [CallerMemberName] string memberName = "")
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:88:            HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:93:            result.ReturnData.SendFunctionCode = isWrite ? MtdModBus.WRITE : MtdModBus.READ;
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:95:            result.ReturnData.SendCrc = MtdModBus.CalculateCRC(id, isWrite ? MtdModBus.WRITE : MtdModBus.READ, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:100:        protected override HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderFuncType funcType, ushort value, [CallerMemberName] string memberName = "")
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:103:            HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:110:            result.ReturnData.SendCrc = MtdModBus.CalculateCRC(id, data.ReadWrite, data.Address, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:115:        protected override HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderFuncType funcType, List<ushort> value, [CallerMemberName] string memberName = "")
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:118:            HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:125:            result.ReturnData.SendCrc = MtdModBus.CalculateCRC(id, data.ReadWrite, data.Address, (ushort)value.Count, (byte)(value.Count * sizeof(ushort)), value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:131:        public override HwReturnData<ModbusRtuReturnData> Servo(ushort id, bool isServoOn)
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:135:                HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>();
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:144:        public override HwReturnData<Dictionary<string, ModbusRtuReturnData>> Initial(ushort id)
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:148:                HwReturnData<Dictionary<string, ModbusRtuReturnData>> result = new HwReturnData<Dictionary<string, ModbusRtuReturnData>>();
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:150:                HwReturnData<ModbusRtuReturnData> clearActionResult = ClearAction(id);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:153:                HwReturnData<ModbusRtuReturnData> initialResult = new HwReturnData<ModbusRtuReturnData>();
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:173:        public override HwReturnData<Dictionary<string, ModbusRtuReturnData>> MovePosition(ushort id, Dictionary<ElecCylinderSettingType, ushort> settingValue, Dictionary<ElecCylinderCtlType, bool> ctlValue)
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:177:                HwReturnData<Dictionary<string, ModbusRtuReturnData>> result = new HwReturnData<Dictionary<string, ModbusRtuReturnData>>();
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:179:                HwReturnData<ModbusRtuReturnData> clearActionResult = ClearAction(id);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:181:                HwReturnData<ModbusRtuReturnData> motionResult = new HwReturnData<ModbusRtuReturnData>();
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:200:        public override HwReturnData<ModbusRtuReturnData> ClearError(ushort id)
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:204:                HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>();
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:219:                ushort[] response = modbus.ReadHoldingRegisters((byte)id, registerAddr, 1);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:230:                ushort[] response = modbus.ReadHoldingRegisters((byte)id, registerAddr, 1);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:241:                ushort[] data = modbus.ReadHoldingRegisters(slaveAddr, registerAddr, 1);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:261:                CreateModBus(true);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:267:            if (modbus != null) modbus.Dispose();
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:271:        private HwReturnData<ModbusRtuReturnData> ClearAction(ushort id)
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:279:                HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>();
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:291:        //    return modbus.ReadHoldingRegisters(slaveAddr, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:296:        //    return modbus.ReadHoldingRegistersAsync(slaveAddr, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:302:        //    byte[] response = modbus.WriteSingleRegister(slaveAddr, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:310:        //    return modbus.WriteSingleRegisterAsync(slaveAddr, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:316:        //    return modbus.ReadHoldingRegisters(slaveAddr, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:321:        //    return modbus.ReadHoldingRegistersAsync(slaveAddr, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:326:        //    byte[] response = modbus.WriteSingleRegister(slaveAddr, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:334:        //    return modbus.WriteSingleRegisterAsync(slaveAddr, registerAddr, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:357:            byte[] response = modbus.WriteMultipleRegisters(slaveAddr, registerAddr, registerCount, totalBytes, value);
MtdElectricCylinder\Modbus\ElecCylinderModbus.cs:366:            byte[] respose = modbus.WriteSingleRegister(slaveAddr, registerAddr, ctlUShort);
MtdElectricCylinder\Modbus\IElecCylinderModbus.cs:12:    internal interface IElecCylinderModbus
MtdElectricCylinder\Modbus\IElecCylinderModbus.cs:17:        HwReturnData<ModbusRtuReturnData> Servo(ushort id, bool isServoOn);
MtdElectricCylinder\Modbus\IElecCylinderModbus.cs:18:        HwReturnData<Dictionary<string, ModbusRtuReturnData>> Initial(ushort id);
MtdElectricCylinder\Modbus\IElecCylinderModbus.cs:19:        HwReturnData<Dictionary<string, ModbusRtuReturnData>> MovePosition(ushort id, Dictionary<ElecCylinderSettingType, ushort> settingValue, Dictionary<ElecCylinderCtlType, bool> ctlValue);
MtdElectricCylinder\Modbus\IElecCylinderModbus.cs:20:        HwReturnData<ModbusRtuReturnData> ClearError(ushort id);
MtdElectricCylinder\Modbus\VirtualModbus.cs:14:    internal class VirtualModbus : AbsElecCylinderModbus
MtdElectricCylinder\Modbus\VirtualModbus.cs:18:        public VirtualModbus(SerialPortSetting setting) : base(setting)
MtdElectricCylinder\Modbus\VirtualModbus.cs:31:        public override HwReturnData<ModbusRtuReturnData> ClearError(ushort id)
MtdElectricCylinder\Modbus\VirtualModbus.cs:33:            HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>() { Success = true };
MtdElectricCylinder\Modbus\VirtualModbus.cs:60:        public override HwReturnData<Dictionary<string, ModbusRtuReturnData>> Initial(ushort id)
MtdElectricCylinder\Modbus\VirtualModbus.cs:62:            HwReturnData<Dictionary<string, ModbusRtuReturnData>> result = new HwReturnData<Dictionary<string, ModbusRtuReturnData>>() { Success = true };
MtdElectricCylinder\Modbus\VirtualModbus.cs:71:        public override HwReturnData<Dictionary<string, ModbusRtuReturnData>> MovePosition(ushort id, Dictionary<ElecCylinderSettingType, ushort> settingValue, Dictionary<ElecCylinderCtlType, bool> ctlValue)
MtdElectricCylinder\Modbus\VirtualModbus.cs:73:            HwReturnData<Dictionary<string, ModbusRtuReturnData>> result = new HwReturnData<Dictionary<string, ModbusRtuReturnData>>();
MtdElectricCylinder\Modbus\VirtualModbus.cs:114:        public override HwReturnData<ModbusRtuReturnData> Servo(ushort id, bool isServoOn)
MtdElectricCylinder\Modbus\VirtualModbus.cs:116:            HwReturnData<ModbusRtuReturnData> result = new HwReturnData<ModbusRtuReturnData>() { Success = true };
MtdElectricCylinder\Modbus\VirtualModbus.cs:148:                { ElecCylinderFuncType.Servo, new FuncMappingData(){ Address =  0x1605, ReadWrite = MtdModBus.WRITE} },
MtdElectricCylinder\Modbus\VirtualModbus.cs:149:                { ElecCylinderFuncType.Initial, new FuncMappingData() { Address = 0x1605, ReadWrite = MtdModBus.WRITE} },
MtdElectricCylinder\Modbus\VirtualModbus.cs:150:                { ElecCylinderFuncType.Motion, new FuncMappingData(){ Address = 0x1605, ReadWrite = MtdModBus.MULTIPLE_WRITE } },
MtdElectricCylinder\Modbus\VirtualModbus.cs:151:                { ElecCylinderFuncType.ClearError, new FuncMappingData() { Address = 0x1605, ReadWrite = MtdModBus.WRITE } },
MtdElectricCylinder\Modbus\VirtualModbus.cs:152:                { ElecCylinderFuncType.CurrPosition, new FuncMappingData() { Address = 0x160c, ReadWrite = MtdModBus.READ } },
MtdElectricCylinder\Modbus\VirtualModbus.cs:153:                { ElecCylinderFuncType.ReadError, new FuncMappingData() { Address = 0x160f, ReadWrite = MtdModBus.READ } },
MtdElectricCylinder\Modbus\VirtualModbus.cs:154:                { ElecCylinderFuncType.StatusResponse, new FuncMappingData() { Address = 0x1611, ReadWrite = MtdModBus.READ } }
MtdElectricCylinder\Modbus\VirtualModbus.cs:159:        protected override HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderSettingType settingType, ushort value, bool isWrite, [CallerMemberName] string memberName = "")
MtdElectricCylinder\Modbus\VirtualModbus.cs:164:        protected override HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderFuncType funcType, ushort value, [CallerMemberName] string memberName = "")
MtdElectricCylinder\Modbus\VirtualModbus.cs:169:        protected override HwReturnData<ModbusRtuReturnData> ParseResultData(ushort id, ushort[] response, ElecCylinderFuncType funcType, List<ushort> value, [CallerMemberName] string memberName = "")
MtdElectricCylinder\MtdElectricCylinder.csproj:54:    <Compile Include="Modbus\AbsCylinderModbus.cs" />
MtdElectricCylinder\MtdElectricCylinder.csproj:55:    <Compile Include="Modbus\ElecCylinderModbus.cs" />
MtdElectricCylinder\MtdElectricCylinder.csproj:56:    <Compile Include="Modbus\IElecCylinderModbus.cs" />
MtdElectricCylinder\MtdElectricCylinder.csproj:57:    <Compile Include="Modbus\VirtualModbus.cs" />
MtdElectricCylinder\UserInterface\FormSetting.Designer.cs:50:            this.lblModbusId = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
MtdElectricCylinder\UserInterface\FormSetting.Designer.cs:266:            this.panelTop.Controls.Add(this.lblModbusId);
MtdElectricCylinder\UserInterface\FormSetting.Designer.cs:277:            // lblModbusId
MtdElectricCylinder\UserInterface\FormSetting.Designer.cs:279:            this.lblModbusId.Font = new System.Drawing.Font("敺株?甇??擃?, 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
```

隨然囿於架構，沒辦法直接將該SharedLibraries拿來用，但根據你的觀察，他有值得整合進我們目前專案的潛力嗎?