### 這個專案的潛在問題分析

從提供的目錄結構來看，這是一個相當複雜的 C# .NET 專案（基於 Windows Forms），專注於機器手臂螺絲鎖附系統，涉及圖像處理（OpenCV）、MQTT 通訊、RS232 串口、機器人控制、狀態機、XML 設定等。專案使用了許多第三方庫（如 OpenCvSharp、MQTTnet、NLog、ScottPlot 等），並支援多語言（英文和繁體中文）。整體結構顯示這是工業自動化應用，但存在一些常見的問題，可能影響維護性、可移植性和效能。以下是我的觀察（基於結構分析，不是實際運行程式碼）：

1. **結構過於龐大且混亂**：
   - 目錄層級深（如 packages 內嵌多層 NuGet 套件，bin/obj 內有大量編譯輸出），檔案重複（如多個產品類型的 XML 設定檔，如 CARLO.xml、FRONTIER.xml）。這可能導致難以導航和維護，尤其在團隊開發時。
   - 有些目錄似乎是遺留或備份（如 backUp、.vs、TempPE），未清理，可能造成版本控制問題（雖然有 .gitignore，但仍包含許多二進位檔）。

2. **依賴套件版本較舊或潛在相容性問題**：
   - 使用舊版 NuGet 套件，如 Newtonsoft.Json 13.0.3（最新是 13.x 但有更新）、OpenCvSharp4 4.5.3（最新是 4.8.x）、MQTTnet 4.3.7（最新是 4.x 但有 bug 修復）。這些可能有安全漏洞或與 .NET 最新版本不相容。
   - 多個平台支援（如 net461、netstandard2.0），但未統一，可能在跨平台或升級 .NET 時出問題。
   - 外部 DLL 多（如 AdvMotAPI.dll、Automation.BDaq.dll），未說明來源，可能導致依賴缺失或授權問題。

3. **文件和註解不足**：
   - 雖然有 README.md 和一些 log 檔（如 Strcture.log），但缺乏全面文件（如 API 文檔、架構圖）。程式碼檔如 ScrewForm.cs、ScrewMachine.cs 可能有註解，但從結構看，許多 UI 檔（.Designer.cs、.resx）是自動生成，核心邏輯分散在 AutoProcess、Components 等目錄。
   - 多語言支援（en-US/zh-TW），但如果 resx 檔不一致，可能導致 UI 翻譯錯誤。

4. **潛在效能和安全性問題**：
   - 使用狀態機（AutoProcess 內的多個 StateMachine.cs），適合自動化，但如果未優化，可能在多執行緒時有 race condition。
   - RS232 和 MQTT 通訊暴露在程式碼中，如果未處理錯誤，可能有通訊失敗或安全風險（如未加密 MQTT）。
   - bin/Debug 內有 log 和 XML 檔（如 test.xml），可能包含敏感資料，未加密。
   - 圖像處理部分依賴 OpenCV 和 ScottPlot，可能在高負載時耗資源。

5. **維護性和可擴展性問題**：
   - 專案似乎支援多產品類型（CARLO、ELLINGTON-S 等），但設定檔分散在 BU18Screw_Para/Para/EpsonRobot 內，修改時易出錯。
   - 有虛擬模式（如 VirtualIOCard.cs、VirtualLightController.cs），但未統一，可能測試時混亂。
   - sln 檔（BU18Screw.sln）是入口，但有子專案（如 SharedLibraries 內的多個 csproj），可能需要 Visual Studio 特定版本編譯。

6. **其他小問題**：
   - 日期設定為 2025 年 10 月 17 日，可能有時間相關邏輯。
   - 缺少單元測試目錄，依賴手動測試。
   - Git 相關檔（如 .gitattributes）存在，但專案可能未完全版本控制（包含 bin/obj）。

總體來說，專案功能完整，但過度膨脹，適合短期運行而非長期維護。如果不優化，可能在升級或擴展時花費大量時間。

### 修改專案以符合功能需求的步驟建議

假設你還不打算優化（例如重構結構或更新套件），而是直接修改以匹配你的功能需求（如調整螺絲鎖附邏輯、改變機器手臂路徑、修改圖像處理參數等），我建議從**理解整體架構**開始，逐步深入核心檔案。專案入口是 BU18Screw/BU18Screw.sln，使用 Visual Studio 開啟。以下是逐步指南，重點在最小改動下達成目標：

1. **建置和運行專案，確認基礎運行**：
   - 開啟 sln 檔，建置（Build）整個方案。檢查是否有編譯錯誤（可能缺少 DLL，如 AdvMotAPI.dll；如果有，從 lib 或 dll 目錄複製）。
   - 運行 Program.cs（主程式入口），觀察主 UI（ScrewForm.cs）。記錄當前行為（如螺絲鎖附流程、圖像捕捉）。
   - 如果有錯誤，檢查 config.ini 或 App.config 中的設定（如 RS232 連接埠、MQTT 伺服器）。
   - **為何從這裡開始？** 確保專案可運行，否則修改無意義。這步花費 10-30 分鐘。

2. **了解專案結構和主要模組**：
   - 閱讀根目錄的 README.md 和 Strcture.log（結構日誌），了解整體流程。
   - 瀏覽 BU18Screw_Para 目錄：這是參數設定入口，包含產品特定 XML/INI（如 CARLO.xml）。你的需求如果涉及特定產品，從這裡調整（如修改螺絲位置在 EpsonRobot/CARLO/01_Home.ini）。
   - 識別核心類別：
     - **主 UI 和邏輯**：ScrewForm.cs / ScrewForm_AI5.cs（主表單，處理螺絲鎖附 UI）。
     - **自動流程**：AutoProcess 目錄（如 ScrewStateMachine.cs、ScrewPosCalStateMachine.cs），這是狀態機核心，控制機器手臂動作。
     - **圖像處理**：AdditionalUserInterface/ImgProcUserInterface（如 ImgprocManagerUserControl.cs），整合 OpenCV。
     - **機器人控制**：Components/MachineComponent.cs 或 SharedLibraries/mtd-share-lib-robotuilibrary（如 EpsonRobot.cs）。
     - **設定檔**：Para/Components（如 Camera.ini、Robot.ini），用於硬體參數。
   - **進入點建議**：從 ScrewMachine.cs 開始，這似乎是螺絲機器核心類別，連接狀態機和硬體。

3. **識別並修改與需求相關的特定部分**：
   - **如果需求涉及螺絲位置或路徑**：修改 BU18Screw_Para/Para/EpsonRobot 內的 INI 檔（如 01_Home.ini），調整座標。然後在 ScrewInfoCarlo.cs 或 ScrewPosCalStateMachine.cs 中更新計算邏輯。
   - **如果需求涉及圖像處理**：去 AdditionalUserInterface/ImgProcUserInterface，修改 ImgprocUserControl.cs（圖像捕捉/處理）。測試時使用 CalibHelperPara 內的 XML（如 CARLO.xml）調整校準。
   - **如果需求涉及通訊（如 RS232/MQTT）**：查看 AdditionalForm/FormRs232Setting.cs 或 Components/Rs232Extension.cs。調整設定後，在 ScrewSignalStateMachine.cs 中測試訊號狀態。
   - **如果需求涉及自動狀態**：修改 AutoProcess/ScrewStateMachine.cs，添加/移除狀態步驟。使用 ThreadCommunicationVar.cs 處理執行緒變數。
   - **步驟**：選擇一個小變動（如改變一個螺絲位置），修改後建置並運行測試。使用 debugger 追蹤 ScrewForm.cs 的初始化。

4. **測試和迭代**：
   - 運行後，使用 bin/Debug 內的 log 檔（如 Number.log）檢查錯誤。
   - 如果有 UI 變動，更新 resx 檔確保多語言一致。
   - 逐步擴大修改：先改設定檔（INI/XML），再改核心邏輯（cs 檔），避免一次性大改。
   - 如果需求複雜，創建分支（用 Git）測試。

5. **潛在陷阱與提示**：
   - 確保修改後檢查相依性（如更新 Robot.ini 後，重載 ScrewMachine.cs）。
   - 如果專案崩潰，從 ErrorTable.csv 查找錯誤碼。
   - 時間估計：理解結構 1-2 小時，單一修改 30 分鐘-1 小時，視需求而定。
   - 如果需求不明確，先列出具體變更（如「改變螺絲數量」），再對應檔案。

---

### 調整專案結構的說明

在不更動 `SharedLibraries` 內容的前提下，我針對主程式架構（例如 `ScrewForm.cs`、`ScrewMachine.cs` 等核心邏輯和 UI 檔案）和參數檔/設定檔（例如 `Para/Components` 內的 INI/XML 檔）進行調整。調整原則如下：
- **模組化分離**：將 UI 相關檔案（如表單和設計器）集中到一個新目錄 `UI`，邏輯檔案（如狀態機和機器控制）集中到 `CoreLogic`，以提高可讀性和維護性。
- **設定檔統一**：將 `Para/Components` 內的分散設定檔重組到一個新目錄 `Configs`，並按類型分組（如硬體設定、產品特定設定），避免原始結構的散亂。
- **其他變動**：保留原始的 `AutoProcess`、`AdditionalForm` 等子目錄，但整合到新結構中；`bin`、`obj`、`packages` 等編譯輸出保持不變，以確保建置相容。
- **不影響 SharedLibraries**：所有變動僅限於 `BU18Screw` 內的檔案移動和目錄重命名，不觸及共享庫的 csproj 或程式碼。
- **可行性確認**：
  - **技術可行**：這只是目錄重組和檔案移動，使用 Visual Studio 的 Refactor 工具或手動調整 csproj 檔即可實現。原始程式碼的命名空間（如 `BU18Screw`）可保持不變，或微調為 `BU18Screw.UI` 等，但不影響運行（只需更新引用）。
  - **相容性**：設定檔路徑可在 `ScrewMachine.cs` 或 `Program.cs` 中透過相對路徑調整（如從 `Para/Components/Camera.ini` 改為 `Configs/Hardware/Camera.ini`），無需重寫邏輯。狀態機（如 `ScrewStateMachine.cs`）依賴的變數可透過全域配置載入新路徑。
  - **優點**：改善結構清晰度，易於擴展（如新增產品設定時只需在 `Configs/Products` 增檔），不引入新依賴或 bug。
  - **潛在風險與緩解**：如果有硬編碼路徑，需全局搜尋替換；測試時先建置並運行原始功能，確認無誤後發布。

以下是用 Markdown 繪製的新專案結構圖（基於原始樹狀，僅顯示調整部分；未列出未變動的子目錄如 `packages` 的細節，以簡化）：

```
D:.
│  .gitattributes
│  .gitignore
│  README.md
│  Strcture.log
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
│  │  │  ScrewInfoCarlo.cs  // 保留核心螺絲資訊類別
│  │  │  
│  │  ├─CoreLogic  // 新目錄：集中邏輯和狀態機
│  │  │  │  ScrewForm_AI5.cs
│  │  │  │  ScrewMachine.cs  // 主機器控制邏輯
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
│  │  │          
│  │  ├─UI  // 新目錄：集中 UI 和使用者控制
│  │  │  │  ScrewForm.cs
│  │  │  │  ScrewForm.Designer.cs
│  │  │  │  ScrewForm.resx
│  │  │  │  
│  │  │  ├─AdditionalForm
│  │  │  │      FormRs232Setting.cs
│  │  │  │      FormRs232Setting.Designer.cs
│  │  │  │      FormRs232Setting.resx
│  │  │  │      FormSelectProductType.cs
│  │  │  │      FormSelectProductType.Designer.cs
│  │  │  │      FormSelectProductType.resx
│  │  │  │      
│  │  │  ├─AdditionalUserControl
│  │  │  │      Rs232SettingControl.resx
│  │  │  │      ScrewControllerWithScottPlot.cs
│  │  │  │      ScrewControllerWithScottPlot.Designer.cs
│  │  │  │      ScrewControllerWithScottPlot.resx
│  │  │  │      
│  │  │  ├─AdditionalUserInterface
│  │  │  │  │  AlignUserControlManager.cs
│  │  │  │  │  
│  │  │  │  ├─AlignManagerUserInterface
│  │  │  │  │      AlignManager.cs
│  │  │  │  │      AlignManagerUserControl.cs
│  │  │  │  │      AlignManagerUserControl.Designer.cs
│  │  │  │  │      AlignManagerUserControl.resx
│  │  │  │  │      AlignUserControlManager.cs
│  │  │  │  │      
│  │  │  │  └─ImgProcUserInterface
│  │  │  │          ExptimeUserControl.cs
│  │  │  │          ExptimeUserControl.Designer.cs
│  │  │  │          ExptimeUserControl.resx
│  │  │  │          ImgCaptureManager.cs
│  │  │  │          ImgprocManagerUserControl.cs
│  │  │  │          ImgprocManagerUserControl.Designer.cs
│  │  │  │          ImgprocManagerUserControl.resx
│  │  │  │          ImgprocUserControl.cs
│  │  │  │          ImgprocUserControl.Designer.cs
│  │  │  │          ImgprocUserControl.resx
│  │  │  │          LightIntensityUserControl.cs
│  │  │  │          LightIntensityUserControl.Designer.cs
│  │  │  │          LightIntensityUserControl.resx
│  │  │  │          
│  │  │  └─CaliHelper
│  │  │          CalibHelperUI.cs
│  │  │          CalibHelperUI.designer.cs
│  │  │          CalibHelperUI.resx
│  │  │          ConfigManager.cs
│  │  │          DataProperty.cs
│  │  │          
│  │  ├─bin  // 保留編譯輸出
│  │  │  ├─Debug
│  │  │  │  │  BU18Screw.vshost.exe
│  │  │  │  │  BU18Screw.vshost.exe.config
│  │  │  │  │  BU18Screw.vshost.exe.manifest
│  │  │  │  │  CyberCloneSetting.xml
│  │  │  │  │  Number.log
│  │  │  │  │  test.xml
│  │  │  │  │  test2.xml
│  │  │  │  │  
│  │  │  │  ├─arm
│  │  │  │  ├─arm64
│  │  │  │  ├─dll
│  │  │  │  │  ├─x64
│  │  │  │  │  └─x86
│  │  │  │  ├─en-US
│  │  │  │  ├─musl-x64
│  │  │  │  ├─RawData
│  │  │  │  │  └─TestResult
│  │  │  │  ├─x64
│  │  │  │  ├─x86
│  │  │  │  └─zh-TW
│  │  │  └─Release
│  │  ├─obj  // 保留物件輸出
│  │  │  ├─Debug
│  │  │  │  │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │  │  │  BU18Screw.csproj.FileListAbsolute.txt
│  │  │  │  │  DesignTimeResolveAssemblyReferences.cache
│  │  │  │  │  DesignTimeResolveAssemblyReferencesInput.cache
│  │  │  │  │  
│  │  │  │  └─TempPE
│  │  │  └─Release
│  │  │      │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│  │  │      │  BU18Screw.csproj.AssemblyReference.cache
│  │  │      │  build.force
│  │  │      │  
│  │  │      └─TempPE
│  │  ├─Properties
│  │  │      AssemblyInfo.cs
│  │  │      Resources.Designer.cs
│  │  │      Resources.resx
│  │  │      Settings.Designer.cs
│  │  │      Settings.settings
│  │  │      
│  │  └─Resources
│  │      └─Language
│  ├─Configs  // 新目錄：統一參數和設定檔
│  │  │  AlignmentData.ini
│  │  │  config.ini
│  │  │  ErrorTable.csv
│  │  │  IOTable.csv
│  │  │  Number.log
│  │  │  ScrewDriverSetting.ini
│  │  │  ScrewInfo.xml
│  │  │  
│  │  ├─Hardware  // 子組：硬體相關設定
│  │  │      Camera.ini
│  │  │      CameraLightControlModule.ini
│  │  │      LightControl.ini
│  │  │      NIViewer.ini
│  │  │      Robot.ini
│  │  │      
│  │  ├─Products  // 子組：產品特定設定
│  │  │  │  CARLO-NEXT.xml
│  │  │  │  CARLO.xml
│  │  │  │  ELLINGTON-S.xml
│  │  │  │  FRONTIER.xml
│  │  │  │  
│  │  │  └─EpsonRobot  // 機器人特定子目錄
│  │  │      └─[產品子目錄如 CARLO, CARLO-NEXT 等，內含 INI 檔]
│  │  │              // 示例：CARLO/01_Home.ini 等
│  │  │              
│  │  └─CyberClone  // 子組：MQTT/CyberClone 相關
│  │          CARLO-NEXT_Config.xml
│  │          CARLO_Config.xml
│  │          CARLO_NEXT_Config.xml
│  │          CyberClone.xml
│  │          ELLINGTON-S_Config.xml
│  │          FRONTIER_Config.xml
│  │          
│  ├─packages  // 保留 NuGet 套件
│  │  [原始 NuGet 子目錄未變]
│  │  
│  └─SharedLibraries  // 未更動
    [原始 SharedLibraries 結構未變]
```

|嚴重性|程式碼|說明|專案|檔案|行|隱藏項目狀態|
|------|------|----|----|----|--|------------|
|錯誤|CS0102|類型 'ScrewForm' 已包含 'screwMachine' 的定義|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|19|作用中|
|錯誤|CS0102|類型 'ScrewForm' 已包含 'screwResult' 的定義|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|20|作用中|
|錯誤|CS0102|類型 'ScrewForm' 已包含 'screwResultColumns' 的定義|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|21|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'ScrewForm' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|22|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'ScrewForm_Load' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|58|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'AddAllTabs' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|79|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'UpdateMessage' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|89|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'UpdateScrewResultRow' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|109|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'UpdateScrewResult' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|137|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'ClearScrewResult' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|164|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'cmbVisionReceipe_SelectedIndexChanged' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|185|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'btnInitial_Click' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|199|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'btnEnableRead_Click' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|211|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'btnGetData_Click' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|224|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'mtdViewButton1_Click' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|240|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'btnReloadScrewInfo_Click' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|265|作用中|
|錯誤|CS0111|類型 'ScrewForm' 已定義了一個具有相同參數類型且名為 'button1_Click' 的成員|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|293|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|25|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|26|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|28|作用中|
|錯誤|CS0229|'ScrewForm.screwResultColumns' 與 'ScrewForm.screwResultColumns' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|30|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|35|作用中|
|錯誤|CS0229|'ScrewForm.screwResultColumns' 與 'ScrewForm.screwResultColumns' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|38|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|40|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|41|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|45|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|50|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|64|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|65|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|66|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|67|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|68|作用中|
|錯誤|CS0229|'ScrewForm.screwResultColumns' 與 'ScrewForm.screwResultColumns' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|69|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|70|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|113|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|114|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|118|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|121|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|126|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|128|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|141|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|142|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|146|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|146|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|146|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|151|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|154|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|170|作用中|
|錯誤|CS0229|'ScrewForm.screwResult' 與 'ScrewForm.screwResult' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|175|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|191|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|203|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|203|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|215|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|216|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|228|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|231|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|242|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|243|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|247|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|249|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|260|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|274|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|283|作用中|
|錯誤|CS0229|'ScrewForm.screwMachine' 與 'ScrewForm.screwMachine' 之間模稜兩可|BU18Screw|D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.cs|295|作用中|
|錯誤|CS0121|以下方法或屬性之間的呼叫模稜兩可: 'ScrewForm.button1_Click(object, EventArgs)' 和 'ScrewForm.button1_Click(object, EventArgs)'|BU18Screw	D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.Designer.cs	217|作用中|
|錯誤|CS0121|以下方法或屬性之間的呼叫模稜兩可: 'ScrewForm.mtdViewButton1_Click(object, EventArgs)' 和 'ScrewForm.mtdViewButton1_Click(object, EventArgs)'|BU18Screw	D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.Designer.cs	262|作用中|
|錯誤|CS0121|以下方法或屬性之間的呼叫模稜兩可: 'ScrewForm.cmbVisionReceipe_SelectedIndexChanged(object, EventArgs)' 和 'ScrewForm.cmbVisionReceipe_SelectedIndexChanged(object, EventArgs)'|BU18Screw	D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.Designer.cs	283|作用中|
|錯誤|CS0121|以下方法或屬性之間的呼叫模稜兩可: 'ScrewForm.btnReloadScrewInfo_Click(object, EventArgs)' 和 'ScrewForm.btnReloadScrewInfo_Click(object, EventArgs)'|BU18Screw	D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.Designer.cs	1397|作用中|
|錯誤|CS0121|以下方法或屬性之間的呼叫模稜兩可: 'ScrewForm.ScrewForm_Load(object, EventArgs)' 和 'ScrewForm.ScrewForm_Load(object, EventArgs)'|BU18Screw	D:\Source_code\BU18Screw\BU18Screw\UI\ScrewForm.Designer.cs	1406|作用中|

