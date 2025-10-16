以下是我根據你提供的建議，暫時修改的專案。你可以看到有一些unstaged commit。請你幫我生成對應的comment:

```
PS D:\Source_code> git status
On branch DEV
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   BU18Screw/BU18Screw/ScrewForm.Designer.cs
        modified:   BU18Screw/BU18Screw/ScrewForm.cs
        modified:   BU18Screw/SharedLibraries/AdvMotProject/bin/Debug/AdvMotProject.dll
        modified:   BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdVisionAlignment.dll
        modified:   BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MtdLibrary.Data.dll
        modified:   BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MtdLibrary.DisplayControl.Base.dll
        modified:   BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MtdLibrary.MqttComm.dll
        modified:   BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/MtdLibrary.Tool.dll
        modified:   BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdMotorControl.dll
        modified:   BU18Screw/SharedLibraries/RobotMath/bin/Debug/RobotMath.dll
        modified:   BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdComponent.dll
        modified:   BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdCV.dll
        modified:   BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdFramework.dll
        modified:   BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.dll
        modified:   BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdStateMachine.dll
        modified:   BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/RobotUiLibrary.dll
        modified:   BU18Screw_Para/Para/IOTable.csv
```
順帶一提，我的.gitignore似乎沒有寫好，所以以下的修改會被加進去:
```
        BU18Screw/BU18Screw/bin/
        BU18Screw/BU18Screw/obj/
        BU18Screw/SharedLibraries/AdvMotProject/obj/
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MathNet.Numerics.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdCV.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdFramework.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/MtdVisionAlignment.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/OpenCvSharp.xml
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/bin/Debug/RobotMath.dll.config
        BU18Screw/SharedLibraries/MtdEditor.Library.VisionAlignment/obj/
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdLibrary.Data/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdLibrary.Data/obj/
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdLibrary.DisplayControl.Base/obj/
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdLibrary.MqttComm/obj/
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Configuration.Abstractions.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Configuration.Binder.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Configuration.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.DependencyInjection.Abstractions.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Logging.Abstractions.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Logging.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Options.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Microsoft.Extensions.Primitives.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NLog.Extensions.Logging.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NLog.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/NModbus4.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/System.Buffers.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/System.Memory.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/System.Numerics.Vectors.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/bin/Debug/System.Runtime.CompilerServices.Unsafe.xml
        BU18Screw/SharedLibraries/MtdLibrary.Tool/obj/
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/MtdMotorControl/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/MtdMotorControl/obj/
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MathNet.Numerics.xml
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/RobotMath/bin/Debug/RobotMath.dll.config
        BU18Screw/SharedLibraries/RobotMath/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/bin/VirtualIO/
        BU18Screw/SharedLibraries/mtd-share-lib-iocontrol/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcomponent/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MathNet.Numerics.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdCV.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdFramework.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/OpenCvSharp.Extensions.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/bin/Debug/OpenCvSharp.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdcv/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdFramework.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdframework/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdlibrary/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/IoControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdComponent.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdFramework.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdMotorControl.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/MtdStateMachine.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-mtdstatemachine/obj/
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MQTTnet.Extensions.ManagedClient.xml
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MQTTnet.xml
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MathNet.Numerics.xml
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.Data.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.DisplayControl.Base.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.MqttComm.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.Tool.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/MtdLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/NLog.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/Newtonsoft.Json.xml
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/RobotMath.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/bin/Debug/RobotUiLibrary.dll.config
        BU18Screw/SharedLibraries/mtd-share-lib-robotuilibrary/RobotUiLibrary/RobotUiLibrary/obj/
```
請你亦幫我修改我的.gitignore來忽略這些檔案，目前.gitignore的內容是:
```
# Visual Studio files
*.suo
*.user
*.vspscc
*.userosscache
*.sln.docstates
*.csproj.DotSettings
*.vs/

# Build output directories
*/bin/
*/obj/

# NuGet packages
packages/

# Temporary files
*.cache
*.log
*.tmp
*.bak
*.swp

# Dependency directories (if not managed by NuGet)
mtd-share-lib-*/bin/
mtd-share-lib-*/obj/

# Specific project directories with temporary or generated data
BU18Screw_Para/*.bmp
BU18Screw_Para/RawData/Log/*
BU18Screw_Para/CyberClone/*.log
BU18Screw_Para/CyberClone/*.tmp
BU18Screw_Para/*.Backup.xml

# Compiled binaries and DLLs
*.exe
*.dll
*.pdb
*.mdb

# Visual Studio Code and other IDEs
.vscode/
.idea/
*.code-workspace

# OS-specific files
Thumbs.db
.DS_Store

# Backup files
*~
*.backup

# Keep essential configuration files
!BU18Screw_Para/Para/config.ini
!BU18Screw_Para/AlignmentPara/
!BU18Screw_Para/CalibHelperPara/
!BU18Screw_Para/ImgCaptureManager_CameraInHand/

# Keep source code, scripts, and documentation
!*.cs
!*.csproj
!*.sln
!*.txt
!*.ini
!*.xml
!*.json
```