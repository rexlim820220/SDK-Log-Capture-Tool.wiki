續上面的問題，在重構BU18Screw專案時，我一旦搬遷了ScrewForm.cs到UI/內，就會遇到以下問題:
- 'ScrewForm' 已包含 'screwMachine' 的定義
- 'ScrewForm' 已定義了一個具有相同參數類型且名為 'ScrewForm' 的成員
...
以下是我目前的專案架構(不含SharedLibraries)
```
\BU18Screw.sln
\BU18SCREW
│  App.config
│  BU18Screw.csproj
│  OpenTK.dll.config
│  packages.config
│  Program.cs
│  ScrewInfoCarlo.cs
│  ScrewMachine.cs
│
├─AutoProcess
├─bin
│  ├─Debug
│  └─Release
├─Components
├─CoreLogic
│  │  ScrewForm_AI5.cs
│  │  ScrewMachine.cs
│  │
│  ├─AutoProcess
│  │      ChkAssemConnStateMachine.cs
│  │      ChkAssemHndshkStateMachine.cs
│  │      ScrewActionStatus.cs
│  │      ScrewInfo.cs
│  │      ScrewPosCalStateMachine.cs
│  │      ScrewResult.cs
│  │      ScrewResultStateMachine.cs
│  │      ScrewSignalStateMachine.cs
│  │      ScrewStateMachine.cs
│  │      ThreadCommunicationVar.cs
│  │
│  ├─Components
│  │      MachineComponent.cs
│  │      MachineConfig.cs
│  │      MtdXmlParser.cs
│  │      Reader.cs
│  │      Rs232Extension.cs
│  │      WebServiceFunc.cs
│  │
│  └─MessageBox
│          MtdMessageBox.cs
│
├─MessageBox
├─obj
│  └─Debug
│      │  .NETFramework,Version=v4.7.2.AssemblyAttributes.cs
│      │  BU18Screw.AlignManagerUserControl.resources
│      │  BU18Screw.CalibHelperUI.resources
│      │  BU18Screw.csproj.AssemblyReference.cache
│      │  BU18Screw.csproj.CoreCompileInputs.cache
│      │  BU18Screw.csproj.FileListAbsolute.txt
│      │  BU18Screw.csproj.GenerateResource.cache
│      │  BU18Screw.exe.config
│      │  BU18Screw.FormRs232Setting.resources
│      │  BU18Screw.FormSelectProductType.resources
│      │  BU18Screw.Properties.Resources.resources
│      │  BU18Screw.ScrewControllerWithScottPlot.resources
│      │  BU18Screw.ScrewForm.resources
│      │  BU18Screw.UI.ImgProcUserInterface.ExptimeUserControl.resources
│      │  BU18Screw.UI.ImgProcUserInterface.ImgprocManagerUserControl.resources
│      │  BU18Screw.UI.ImgProcUserInterface.ImgprocUserControl.resources
│      │  BU18Screw.UI.ImgProcUserInterface.LightIntensityUserControl.resources
│      │  DesignTimeResolveAssemblyReferences.cache
│      │  DesignTimeResolveAssemblyReferencesInput.cache
│      │
│      └─TempPE
├─packages
│  ├─HarfBuzzSharp.NativeAssets.Linux.7.3.0.3
│  │  └─runtimes
│  │      └─linux-arm
│  │          └─native
│  │                  libHarfBuzzSharp.so
│  │
│  └─SkiaSharp.NativeAssets.Linux.NoDependencies.2.88.9
│      └─runtimes
│          └─linux-arm
│              └─native
│                      libSkiaSharp.so
│
├─Properties
│      AssemblyInfo.cs
│      Resources.Designer.cs
│      Resources.resx
│      Settings.Designer.cs
│      Settings.settings
│
├─Resources
│  └─Language
└─UI
    │  ScrewForm.cs
    │  ScrewForm.Designer.cs
    │  ScrewForm.resx
    │
    ├─AdditionalForm
    │      FormRs232Setting.cs
    │      FormRs232Setting.Designer.cs
    │      FormRs232Setting.resx
    │      FormSelectProductType.cs
    │      FormSelectProductType.Designer.cs
    │      FormSelectProductType.resx
    │
    ├─AdditionalUserControl
    │      Rs232SettingControl.resx
    │      ScrewControllerWithScottPlot.cs
    │      ScrewControllerWithScottPlot.Designer.cs
    │      ScrewControllerWithScottPlot.resx
    │
    ├─AdditionalUserInterface
    │  │  AlignUserControlManager.cs
    │  │
    │  ├─AlignManagerUserInterface
    │  │      AlignManager.cs
    │  │      AlignManagerUserControl.cs
    │  │      AlignManagerUserControl.Designer.cs
    │  │      AlignManagerUserControl.resx
    │  │      AlignUserControlManager.cs
    │  │
    │  └─ImgProcUserInterface
    │          ExptimeUserControl.cs
    │          ExptimeUserControl.Designer.cs
    │          ExptimeUserControl.resx
    │          ImgCaptureManager.cs
    │          ImgprocManagerUserControl.cs
    │          ImgprocManagerUserControl.Designer.cs
    │          ImgprocManagerUserControl.resx
    │          ImgprocUserControl.cs
    │          ImgprocUserControl.Designer.cs
    │          ImgprocUserControl.resx
    │          LightIntensityUserControl.cs
    │          LightIntensityUserControl.Designer.cs
    │          LightIntensityUserControl.resx
    │
    └─CaliHelper
            CalibHelperUI.cs
            CalibHelperUI.designer.cs
            CalibHelperUI.resx
            ConfigManager.cs
            DataProperty.cs
```
我放棄找出問題了；取而代之的是，我想要重頭開始一個新專案，慢慢地根據我們的需求，把程式碼加進去。
請你告訴我在MSVS下要如何從頭開始一個新的C#GUI主控台專案，然後加入SharedLibries和上面的架構，最後完成我們的終極目標。