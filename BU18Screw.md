以下是根據您的需求，詳細指導您在Microsoft Visual Studio（MSVS，我假設您使用Visual Studio 2022或更高版本）中從頭開始創建一個新的C# GUI專案（我解釋為Windows Forms應用程式，因為您的原專案涉及GUI元素如ScrewForm.cs和Designer.cs；如果您意指Console應用程式，請澄清）。這個新專案將聚焦於鎖附螺絲機器手臂的終極目標：透過`SharedLibraries`實現流程圖中的功能，包括載入設定檔、監控數位輸入訊號（如螺絲供料機、組裝機、電動起子）、吸嘴控制、螺絲位置計算、鎖付循環、錯誤處理（如真空壓力不足），並支援上傳SFIS（如果需要）。

**注意事項**：
- 假設您有`SharedLibraries`的DLL檔案（從原專案複製，如AdvMotProject.dll、MtdVisionAlignment.dll等）。如果沒有，請先從原專案的`SharedLibraries/bin/Debug`目錄複製它們。
- 專案將使用.NET Framework 4.7.2（與原專案匹配），以確保相容性。
- 終極目標實現將逐步添加核心邏輯，基於您之前的流程圖和IOTable.csv（僅保留必要DIO）。
- 如果您遇到錯誤，請檢查NuGet套件相依（如OpenTK、NLog等），並確保DLL引用正確。
- 整個過程預計1-2小時，視您的經驗而定。

### 步驟1: 創建新專案
1. 開啟Visual Studio。
2. 點擊**File > New > Project**（或從起始頁選擇Create a new project）。
3. 在搜尋框輸入"Windows Forms App (.NET Framework)"，選擇**Windows Forms App (.NET Framework)** 範本（C#）。
4. 設定專案：
   - **Project name**: BU18Screw_New（或您喜歡的名稱）。
   - **Location**: 選擇一個新目錄，如D:\NewProject\BU18Screw_New。
   - **Framework**: 選擇 .NET Framework 4.7.2（如果無，安裝它）。
5. 點擊**Create**。這會生成一個基本Windows Forms專案，包含Form1.cs、Program.cs等。

### 步驟2: 配置專案屬性與NuGet套件
1. 在Solution Explorer中，右鍵專案**BU18Screw_New** > **Properties**。
   - 在**Application**標籤，設定Output type為Windows Application（預設）。
   - 在**Build**標籤，確保Target framework為.NET Framework 4.7.2。
   - 在**Signing**標籤，如果需要，關閉強式名稱簽署（除非您的DLL需要）。
2. 安裝NuGet套件（從原專案的packages.config複製）：
   - 右鍵專案 > **Manage NuGet Packages**。
   - 搜尋並安裝以下（如果原專案有這些）：
     - NLog（用於記錄錯誤）。
     - Newtonsoft.Json（用於設定檔解析）。
     - MQTTnet（如果有通訊需求）。
     - ScottPlot（如果需要screwReader的圖表）。
     - HarfBuzzSharp.NativeAssets.Linux、SkiaSharp.NativeAssets.Linux.NoDependencies（如果原專案使用圖形渲染）。
     - 其他依賴如OpenTK（手動添加DLL，如果NuGet無）。
   - 如果有packages.config，從原專案複製到新專案根目錄，然後右鍵專案 > **Restore NuGet Packages**。

### 步驟3: 添加SharedLibraries
1. 在新專案根目錄創建**SharedLibraries**資料夾（手動在檔案總管中創建）。
2. 從原專案的`SharedLibraries/bin/Debug`複製所有DLL檔案（如AdvMotProject.dll、MtdVisionAlignment.dll等）到新專案的`SharedLibraries`資料夾。
3. 在Visual Studio的Solution Explorer中，右鍵專案 > **Add > Reference**。
   - 在**Browse**標籤，導航到`SharedLibraries`資料夾，選擇所有相關DLL（e.g., MtdComponent.dll、MtdLibrary.dll等）。
   - 點擊**Add** > **OK**。這會將DLL添加到References。
4. 如果DLL有.config檔案（如NLog.config），從原專案複製到新專案的bin/Debug資料夾（建置後會自動生成）。

### 步驟4: 設置專案架構
基於您提供的原架構，創建類似結構（忽略不必要的部分，如影像處理）。在Solution Explorer中：
1. 右鍵專案 > **Add > New Folder**，創建以下資料夾：
   - **CoreLogic**：用於狀態機和邏輯類。
   - **CoreLogic/AutoProcess**：用於螺絲狀態機。
   - **CoreLogic/Components**：用於組件類（如MachineComponent.cs）。
   - **CoreLogic/MessageBox**：用於錯誤訊息。
   - **UI**：用於GUI表單。
   - **UI/AdditionalForm**：額外表單。
   - **UI/AdditionalUserControl**：自訂控制項。
   - **UI/AdditionalUserInterface**：UI介面（如果需要簡化影像）。
   - **UI/CaliHelper**：校準工具（如果需要）。
   - **Properties**：預設存在。
   - **Resources**：預設存在。
   - **Resources/Language**：如果有本地化。

2. 添加必要檔案（從原專案複製或新建）：
   - 右鍵資料夾 > **Add > Existing Item**，從原專案選擇檔案並複製。
   - 例如：
     - Program.cs（預設）：這是入口點，修改為啟動主表單`ScrewForm`。
       ```csharp
       using System;
       using System.Windows.Forms;

       namespace BU18Screw_New
       {
           static class Program
           {
               [STAThread]
               static void Main()
               {
                   Application.EnableVisualStyles();
                   Application.SetCompatibleTextRenderingDefault(false);
                   Application.Run(new ScrewForm());  // 啟動主表單
               }
           }
       }
       ```
     - App.config、packages.config：從原專案複製。
     - IOTable.csv：複製到**BU18Screw_Para/Para**（新建資料夾），並使用之前修訂版本（僅必要DIO）。

### 步驟5: 添加並實現主GUI (ScrewForm.cs)
1. 刪除預設Form1.cs（右鍵 > Delete）。
2. 右鍵**UI** > **Add > New Item > Windows Form**，命名ScrewForm.cs。
3. 使用之前修訂的GUI布局（ScrewForm.Designer.cs），複製到新檔案中（手動編輯或從原專案貼上）。
   - 確保包含必要元件如`nozzleCTRL_ScrewNozzle_2In2Out_Nozzle`、`threadSRUI_Screw`等。
   - 在ScrewForm.cs中添加事件處理（如按鈕點擊啟動鎖付循環）。

### 步驟6: 實現核心邏輯（CoreLogic）
逐步添加類，從流程圖實現：
1. 在**CoreLogic/Components**添加MachineConfig.cs、MtdXmlParser.cs等（複製原檔案），用於載入設定檔（e.g., XML或CSV解析IOTable.csv）。
   - 示例：載入IOTable.csv
     ```csharp
     using System.IO;
     using System.Data;

     public class MachineConfig
     {
         public DataTable LoadIOTable(string path)
         {
             DataTable dt = new DataTable();
             using (var reader = new StreamReader(path))
             {
                 string[] headers = reader.ReadLine().Split(',');
                 foreach (string header in headers) dt.Columns.Add(header);
                 while (!reader.EndOfStream)
                 {
                     string[] rows = reader.ReadLine().Split(',');
                     DataRow dr = dt.NewRow();
                     for (int i = 0; i < headers.Length; i++) dr[i] = rows[i];
                     dt.Rows.Add(dr);
                 }
             }
             return dt;
         }
     }
     ```

2. 在**CoreLogic/AutoProcess**添加狀態機類（如ScrewStateMachine.cs），實現流程：
   - 監控輸入訊號（使用SharedLibraries的IoControl）。
   - 吸嘴控制（真空啟動/關閉）。
   - 螺絲鎖付循環（移動、鎖付、檢查結果）。
   - 錯誤處理（真空壓力不足，顯示訊息並操作員介入）。
   - 示例ScrewStateMachine.cs（簡化版）：
     ```csharp
     using MtdStateMachine;  // 從SharedLibraries

     public class ScrewStateMachine : MtdStateMachine
     {
         // 狀態定義：啟動、載入設定、監控訊號等
         public void Initialize()
         {
             // 載入IOTable.csv
             MachineConfig config = new MachineConfig();
             DataTable ioTable = config.LoadIOTable("IOTable.csv");

             // 監控訊號邏輯
             // e.g., if (inputLB_ScrewReady.Value) { StartSuction(); }
         }

         private void StartSuction()
         {
             // 使用NozzleControl啟動真空
             // 檢查壓力，若不足，錯誤處理
         }

         // 鎖付循環
         private void ScrewCycle(int screwCount)
         {
             for (int i = 0; i < screwCount; i++)
             {
                 // 移動手臂、鎖付、檢查結果
             }
         }

         // 錯誤處理
         private void HandleError(string errorCode)
         {
             // 顯示訊息，使用MtdMessageBox
             // 操作員選擇：重試/繼續/停止
         }
     }
     ```

3. 在ScrewForm.cs中整合：
   - 在Load事件中初始化狀態機。
   - 添加按鈕事件觸發循環。

### 步驟7: 建置、測試與完成目標
1. 建置專案（Build > Build Solution），修正錯誤（如缺少命名空間，使用using MtdComponent;等）。
2. 執行（Debug > Start Debugging），測試GUI。
3. 實現終極目標：
   - 載入設定檔：Form Load時呼叫。
   - 監控訊號：使用計時器輪詢輸入。
   - 鎖付循環：按鈕觸發，整合手臂控制（使用RobotUiControl）。
   - 錯誤處理：整合操作員介入UI。
   - 上傳SFIS：如果需要，在完成循環後呼叫WebServiceFunc.cs。
4. 測試：在模擬模式下運行，確認流程從A到V。
5. 如果需要校準，添加CaliHelper UI。

如果遇到特定錯誤，請提供截圖或錯誤訊息，我可進一步指導。完成後，您的專案將是精簡版，聚焦於鎖附螺絲需求！

---

以下是BU18的精簡版專案目錄，請一樣提供程式進入點與呼叫路徑的mermaid workflow:

```
D:.
│  .gitattributes
│  .gitignore
│  README.md
│
├─BU18Screw
│  │  BU18Screw.sln
│  │
│  ├─BU18Screw
│  │  │  App.config
│  │  │  BU18Screw.csproj
│  │  │  OpenTK.dll.config
│  │  │  packages.config
│  │  │  Program.cs
│  │  │  ScrewInfoCarlo.cs
│  │  ├─CoreLogic
│  │  │  │  ScrewForm_AI5.cs
│  │  │  │  ScrewMachine.cs
│  │  │  │
│  │  │  ├─AutoProcess
│  │  │  │      ChkAssemConnStateMachine.cs
│  │  │  │      ChkAssemHndshkStateMachine.cs
│  │  │  │      ScrewActionStatus.cs
│  │  │  │      ScrewInfo.cs
│  │  │  │      ScrewPosCalStateMachine.cs
│  │  │  │      ScrewResult.cs
│  │  │  │      ScrewResultStateMachine.cs
│  │  │  │      ScrewSignalStateMachine.cs
│  │  │  │      ScrewStateMachine.cs
│  │  │  │      ThreadCommunicationVar.cs
│  │  │  │
│  │  │  ├─Components
│  │  │  │      MachineComponent.cs
│  │  │  │      MachineConfig.cs
│  │  │  │      MtdXmlParser.cs
│  │  │  │      Reader.cs
│  │  │  │      Rs232Extension.cs
│  │  │  │      WebServiceFunc.cs
│  │  │  │
│  │  │  └─MessageBox
│  │  │          MtdMessageBox.cs
│  │  └─UI
│  │      │  ScrewForm.cs
│  │      │  ScrewForm.Designer.cs
│  │      │  ScrewForm.resx
│  │      │
│  │      ├─AdditionalForm
│  │      │      FormRs232Setting.cs
│  │      │      FormRs232Setting.Designer.cs
│  │      │      FormRs232Setting.resx
│  │      │      FormSelectProductType.cs
│  │      │      FormSelectProductType.Designer.cs
│  │      │      FormSelectProductType.resx
│  │      │
│  │      ├─AdditionalUserControl
│  │      │      Rs232SettingControl.resx
│  │      │      ScrewControllerWithScottPlot.cs
│  │      │      ScrewControllerWithScottPlot.Designer.cs
│  │      │      ScrewControllerWithScottPlot.resx
│  │      │
│  │      ├─AdditionalUserInterface
│  │      │  │  AlignUserControlManager.cs
│  │      │  │
│  │      │  ├─AlignManagerUserInterface
│  │      │  │      AlignManager.cs
│  │      │  │      AlignManagerUserControl.cs
│  │      │  │      AlignManagerUserControl.Designer.cs
│  │      │  │      AlignManagerUserControl.resx
│  │      │  │      AlignUserControlManager.cs
│  │      │  │
│  │      │  └─ImgProcUserInterface
│  │      │          ExptimeUserControl.cs
│  │      │          ExptimeUserControl.Designer.cs
│  │      │          ExptimeUserControl.resx
│  │      │          ImgCaptureManager.cs
│  │      │          ImgprocManagerUserControl.cs
│  │      │          ImgprocManagerUserControl.Designer.cs
│  │      │          ImgprocManagerUserControl.resx
│  │      │          ImgprocUserControl.cs
│  │      │          ImgprocUserControl.Designer.cs
│  │      │          ImgprocUserControl.resx
│  │      │          LightIntensityUserControl.cs
│  │      │          LightIntensityUserControl.Designer.cs
│  │      │          LightIntensityUserControl.resx
│  │      │
│  │      └─CaliHelper
│  │              CalibHelperUI.cs
│  │              CalibHelperUI.designer.cs
│  │              CalibHelperUI.resx
│  │              ConfigManager.cs
│  │              DataProperty.cs
│  │
│  └─SharedLibraries
│      │  MtdSharedLibraries.sln
│      │  MtdSharedLibraries.vssscc
└─BU18Screw_Para
    ├─AlignmentPara
    │  └─CameraInHand
    │          AlignmentFeatures_ScrewAlignment.csv
    │          HandEyeCalib_ScrewAlignment.ini
    │          ImgProcSessionBuilder.ini
    │          ImgProcSessionParameter.ini
    │          ScrewAlignment.ini
    │          ToolOffset_ScrewAlignment.csv
    │
    ├─CalibHelperPara
    │      CARLO-NEXT.xml
    │      CARLO.xml
    │      ELLINGTON-S.xml
    │      FRONTIER.xml
    │
    ├─CyberClone
    │      CARLO-NEXT_Config.xml
    │      CARLO_Config.xml
    │      CARLO_NEXT_Config.xml
    │      CyberClone.xml
    │      ELLINGTON-S_Config.xml
    │      FRONTIER_Config.xml
    │
    ├─ImgCaptureManager_CameraInHand
    │  │  CaptureImageSetting.ini
    │  │
    │  ├─CARLO
    │  │  ├─ColdPlate_Screw
    │  │  │  │  ImageProcessParaConfig.ini
    │  │  │  │  ImageProcessSessionConfig.ini
    │  │  │  │
    │  │  │  └─ImgTemplate
    │  │  │          CARLO_MultiPatternMatch_MultiMatch_Template.bmp
    │  │  │          FRONTIER_MultiPatternMatch_MultiMatch_Template.bmp
    │  │  │
    │  │  ├─MB_Screw
    │  │  │  │  ImageProcessParaConfig.ini
    │  │  │  │  ImageProcessSessionConfig.ini
    │  │  │  │
    │  │  │  └─ImgTemplate
    │  │  │          CARLO_MultiPatternMatch_MultiMatch_Template(1).bmp
    │  │  │          CARLO_MultiPatternMatch_MultiMatch_Template.bmp
    │  │  │
    │  │  ├─PowerBD_Screw_1_1
    │  │  │  │  ImageProcessParaConfig.ini
    │  │  │  │  ImageProcessSessionConfig.ini
    │  │  │  │
    │  │  │  └─ImgTemplate
    │  │  │          CARLO_MultiPatternMatch_MultiMatch_Template.bmp
    │  │  │
    │  │  ├─PowerBD_Screw_1_2
    │  │  │  │  ImageProcessParaConfig.ini
    │  │  │  │  ImageProcessSessionConfig.ini
    │  │  │  │
    │  │  │  └─Template
    │  │  │          CARLO_MultiPatternMatch_MultiMatch_Template.bmp
    │  │  │
    │  │  └─PowerBD_Screw_2_1
    │  │      │  ImageProcessParaConfig.ini
    │  │      │  ImageProcessSessionConfig.ini
    │  │      │
    │  │      └─ImgTemplate
    │  │              CARLO_MultiPatternMatch_MultiMatch_Template.bmp
    │  │
    │  ├─CARLO-NEXT
    │  │  └─MB_Screw
    │  │      │
    │  │      └─ImgTemplate
    │  │
    │  ├─ELLINGTON-S
    │  │  └─EllingMB
    │  │      │  ImageProcessParaConfig.ini
    │  │      │  ImageProcessSessionConfig.ini
    │  │      │
    │  │      └─ImgTemplate
    │  │
    │  └─FRONTIER
    │      ├─FeatureMark
    │      │      ImageProcessParaConfig.ini
    │      │      ImageProcessSessionConfig.ini
    │      │
    │      ├─MB
    │      │  │  ImageProcessParaConfig.ini
    │      │  │  ImageProcessSessionConfig.ini
    │      │  │
    │      │  └─ImgTemplate
    │      │
    │      └─PowerBD
    │          │  ImageProcessParaConfig.ini
    │          │  ImageProcessSessionConfig.ini
    │          │
    │          └─ImgTemplate
    │
    ├─Para
    │  │  AlignmentData.ini
    │  │  config.ini
    │  │  ErrorTable.csv
    │  │  IOTable.csv
    │  │  Number.log
    │  │  ScrewDriverSetting.ini
    │  │  ScrewInfo.xml
    │  │
    │  ├─Components
    │  │      Camera.ini
    │  │      CameraLightControlModule.ini
    │  │      LightControl.ini
    │  │      NIViewer.ini
    │  │      Robot.ini
    │  │
    │  └─EpsonRobot
    │      │  CARLO-NEXT.xml
    │      │  CARLO.xml
    │      │  ELLINGTON-S.xml
    │      │  FRONTIER.xml
    │      │
    │      ├─Backup
    │      │  ├─CARLO
    │      │  │
    │      │  ├─CARLO-NEXT
    │      │  │
    │      │  ├─ELLINGTON-S
    │      │  │
    │      │  └─FRONTIER
    │      │
    │      ├─CARLO
    │      │
    │      ├─CARLO-NEXT
    │      │
    │      ├─ELLINGTON-S
    │      │
    │      └─FRONTIER
    │
    └─RawData
        └─Log
                    
```