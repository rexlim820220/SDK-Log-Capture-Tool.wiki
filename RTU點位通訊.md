根據你的專案架構和需求，將Modbus RTU通訊相關的程式碼抽離到`/ATEQ`目錄下是一個明智的做法，特別是因為你的專案已經在`/ATEQ`中組織了與ATEQ F620相關的邏輯（例如`AteqData.cs`、`AteqModbusHelper.cs`、`AteqModbusReader.cs`和`IAteqReader.cs`）。這種模組化的方式可以提高程式碼的可維護性、可測試性和可重用性，並與現有結構保持一致。以下我會分析為什麼這是好的選擇、具體的修改步驟，以及提供程式碼片段和Git提交訊息。

### 1. **為什麼將Modbus RTU抽離到/ATEQ是明智的？**
   - **模組化與職責分離**：
     - 你的專案已經將ATEQ相關的邏輯集中在`/ATEQ`目錄，這表明你希望將與ATEQ F620設備的交互封裝在一個模組中。將Modbus RTU通訊邏輯也放入這個目錄，可以讓所有與ATEQ通訊相關的程式碼集中管理，避免分散在專案其他部分（如`Program.cs`或`Form1.cs`）。
     - 目前的`AteqModbusHelper.cs`和`AteqModbusReader.cs`似乎已經承擔了部分Modbus相關功能，抽離可以統一這些實現，減少重複程式碼。

   - **適應現有依賴**：
     - 你的專案使用了`EasyModbus.dll`（見`/bin/Debug`和`/packages`），這是一個成熟的Modbus庫，支援RTU協議。將Modbus RTU邏輯抽離到`/ATEQ`可以更好地封裝對`EasyModbus`的調用，並與你的`IAteqReader`介面整合，形成一個清晰的API。

   - **可擴展性**：
     - 如果未來需要支援其他ATEQ設備或不同協議（如Modbus TCP），`/ATEQ`目錄可以作為設備通訊的統一入口，方便擴展。例如，你可以新增`AteqModbusTcpHelper.cs`或`AteqOtherProtocol.cs`。

   - **測試與維護**：
     - 將通訊邏輯集中在`/ATEQ`，可以更容易撰寫單元測試（例如模擬Modbus回應）。這也方便日後維護，因為修改ATEQ通訊邏輯時只需要關注這個目錄。

   - **與SharedLibraries的整合潛力**：
     - 之前分析的`SharedLibraries`提供了Modbus RTU的實現（`MtdModBus`、`AbsElecCylinderModbus`等），雖然它是為電動缸設計，但其通用邏輯（如串口管理、CRC計算）可以參考並改進你現有的`AteqModbusHelper.cs`或`AteqModbusReader.cs`。將這些邏輯放在`/ATEQ`可以讓你專注於ATEQ特定的寄存器映射和命令。

   - **風險與注意事項**：
     - 如果你的專案未來需要支援非ATEQ的Modbus設備（例如其他RTU設備），將所有Modbus邏輯放在`/ATEQ`可能顯得過於特定化。這種情況下，可以考慮在專案根目錄新增一個`/Modbus`目錄作為通用的Modbus層，然後讓`/ATEQ`引用它。但目前看來，ATEQ F620是主要焦點，放在`/ATEQ`更直接。
     - 確保`EasyModbus`的版本與ATEQ F620的Modbus RTU協議相容（例如，確認是否支援ATEQ的特定功能碼）。

### 2. **具體修改步驟**
以下是將Modbus RTU通訊邏輯抽離到`/ATEQ`的建議步驟，並整合`SharedLibraries`的設計理念（如抽象化、錯誤處理）到你的專案中：

#### 步驟 1：重構現有AteqModbusHelper.cs
- **目標**：將`AteqModbusHelper.cs`改進為一個封裝Modbus RTU通訊的核心類，負責串口初始化、讀寫寄存器、錯誤處理等。
- **借鑒SharedLibraries**：
  - 使用`AbsElecCylinderModbus`的抽象設計，定義一個`IAteqModbus`介面。
  - 參考`MtdModBus`的串口管理和CRC計算，確保`EasyModbus`的實現穩健。
  - 加入類似`VirtualModbus`的模擬模式，方便離線測試。

#### 步驟 2：定義ATEQ專屬的命令和寄存器映射
- **目標**：在`/ATEQ`新增一個檔案（例如`AteqCommands.cs`）來定義ATEQ F620的Modbus寄存器地址和命令。
- **借鑒SharedLibraries**：
  - 參考`ElecCylinderFuncType`和`FuncMappingData`，為ATEQ定義類似的枚舉和映射結構。

#### 步驟 3：更新AteqModbusReader.cs與IAteqReader.cs
- **目標**：讓`AteqModbusReader.cs`實現`IAteqReader`介面，並依賴`AteqModbusHelper`執行底層通訊。
- **借鑒SharedLibraries**：
  - 使用`HwReturnData<T>`的統一回傳結構來標準化錯誤處理。
  - 類似`ElecCylinderController`，讓`AteqModbusReader`作為高層控制器，調用底層的`AteqModbusHelper`。

#### 步驟 4：新增模擬模式
- **目標**：在`/ATEQ`新增`AteqVirtualModbus.cs`，模擬ATEQ的Modbus回應。
- **借鑒SharedLibraries**：
  - 直接參考`VirtualModbus.cs`，模擬ATEQ的寄存器讀寫行為。

#### 步驟 5：整合到Form1.cs
- **目標**：更新UI層（`Form1.cs`）以使用新的`/ATEQ`模組。
- **借鑒SharedLibraries**：
  - 參考`FormSetting.Designer.cs`的UI設計，確保Modbus ID等配置可以在UI中設定。

### 3. **程式碼片段（Snippets）**
以下是具體的程式碼範例，假設你需要實現ATEQ F620的"啟動測試"、"讀取洩漏值"和"清除錯誤"等功能，並基於`EasyModbus`實現。

#### 檔案 1：`/ATEQ/IAteqModbus.cs`
```csharp
namespace SDK_Log_Capture_Tool.ATEQ
{
    public interface IAteqModbus : IDisposable
    {
        HwReturnData<ModbusRtuReturnData> StartTest(ushort id);
        HwReturnData<ModbusRtuReturnData> ReadLeakRate(ushort id);
        HwReturnData<ModbusRtuReturnData> ClearError(ushort id);
        void UpdatePortName(string portName);
    }

    public class HwReturnData<T>
    {
        public bool Success { get; set; }
        public string ErrorMessage { get; set; }
        public T ReturnData { get; set; }
    }

    public class ModbusRtuReturnData
    {
        public byte SendFunctionCode { get; set; }
        public ushort SendCrc { get; set; }
        public ushort[] ResponseData { get; set; }
    }
}
```
**說明**：定義ATEQ的Modbus介面，包含基本操作。`HwReturnData<T>`和`ModbusRtuReturnData`借鑒`SharedLibraries`的結構，確保統一的回傳格式。

#### 檔案 2：`/ATEQ/AteqCommands.cs`
```csharp
namespace SDK_Log_Capture_Tool.ATEQ
{
    public enum AteqCommandType
    {
        StartTest,
        ReadLeakRate,
        ClearError
    }

    public class AteqCommandMapping
    {
        public static readonly Dictionary<AteqCommandType, FuncMappingData> CommandMap = new Dictionary<AteqCommandType, FuncMappingData>
        {
            { AteqCommandType.StartTest, new FuncMappingData { Address = 0x0001, ReadWrite = 0x06 } }, // 假設0x0001為啟動測試寄存器
            { AteqCommandType.ReadLeakRate, new FuncMappingData { Address = 0x0002, ReadWrite = 0x03 } }, // 假設0x0002為洩漏值
            { AteqCommandType.ClearError, new FuncMappingData { Address = 0x0003, ReadWrite = 0x06 } }  // 假設0x0003為清除錯誤
        };
    }

    public class FuncMappingData
    {
        public ushort Address { get; set; }
        public byte ReadWrite { get; set; } // 0x03=Read, 0x06=WriteSingle, 0x10=WriteMultiple
    }
}
```
**說明**：定義ATEQ的命令和寄存器映射，參考`SharedLibraries`的`FuncMappingData`。實際地址需參考ATEQ F620手冊。

#### 檔案 3：`/ATEQ/AteqModbusHelper.cs`
```csharp
using EasyModbus;
using System;

namespace SDK_Log_Capture_Tool.ATEQ
{
    public class AteqModbusHelper : IAteqModbus
    {
        private readonly ModbusClient modbus;
        private readonly SerialPortSetting portSetting;

        public AteqModbusHelper(SerialPortSetting setting)
        {
            portSetting = setting;
            modbus = new ModbusClient(setting.PortName)
            {
                Baudrate = setting.BaudRate,
                Parity = setting.PortParity,
                StopBits = setting.PortStopBits,
                ConnectionTimeout = setting.ReadTimeout
            };
            modbus.Connect();
        }

        public HwReturnData<ModbusRtuReturnData> StartTest(ushort id)
        {
            var result = new HwReturnData<ModbusRtuReturnData>();
            try
            {
                var mapping = AteqCommandMapping.CommandMap[AteqCommandType.StartTest];
                modbus.WriteSingleRegister(id, mapping.Address, 1); // 假設寫入1啟動測試
                result.Success = true;
                result.ReturnData = new ModbusRtuReturnData { SendFunctionCode = mapping.ReadWrite };
            }
            catch (Exception ex)
            {
                result.Success = false;
                result.ErrorMessage = $"StartTest failed: {ex.Message}";
            }
            return result;
        }

        public HwReturnData<ModbusRtuReturnData> ReadLeakRate(ushort id)
        {
            var result = new HwReturnData<ModbusRtuReturnData>();
            try
            {
                var mapping = AteqCommandMapping.CommandMap[AteqCommandType.ReadLeakRate];
                var data = modbus.ReadHoldingRegisters(id, mapping.Address, 1);
                result.Success = true;
                result.ReturnData = new ModbusRtuReturnData { SendFunctionCode = mapping.ReadWrite, ResponseData = data };
            }
            catch (Exception ex)
            {
                result.Success = false;
                result.ErrorMessage = $"ReadLeakRate failed: {ex.Message}";
            }
            return result;
        }

        public HwReturnData<ModbusRtuReturnData> ClearError(ushort id)
        {
            var result = new HwReturnData<ModbusRtuReturnData>();
            try
            {
                var mapping = AteqCommandMapping.CommandMap[AteqCommandType.ClearError];
                modbus.WriteSingleRegister(id, mapping.Address, 0); // 假設寫入0清除錯誤
                result.Success = true;
                result.ReturnData = new ModbusRtuReturnData { SendFunctionCode = mapping.ReadWrite };
            }
            catch (Exception ex)
            {
                result.Success = false;
                result.ErrorMessage = $"ClearError failed: {ex.Message}";
            }
            return result;
        }

        public void UpdatePortName(string portName)
        {
            if (modbus.Connected) modbus.Disconnect();
            modbus.SerialPort = portName;
            modbus.Connect();
        }

        public void Dispose()
        {
            modbus?.Disconnect();
        }
    }

    public class SerialPortSetting
    {
        public string PortName { get; set; }
        public int BaudRate { get; set; }
        public System.IO.Ports.Parity PortParity { get; set; }
        public System.IO.Ports.StopBits PortStopBits { get; set; }
        public int ReadTimeout { get; set; }
    }
}
```
**說明**：改進`AteqModbusHelper.cs`以使用`EasyModbus`，並實現`IAteqModbus`介面。包含基本的ATEQ命令，並借鑒`SharedLibraries`的錯誤處理和回傳結構。

#### 檔案 4：`/ATEQ/AteqVirtualModbus.cs`
```csharp
namespace SDK_Log_Capture_Tool.ATEQ
{
    public class AteqVirtualModbus : IAteqModbus
    {
        public HwReturnData<ModbusRtuReturnData> StartTest(ushort id)
        {
            return new HwReturnData<ModbusRtuReturnData> { Success = true, ReturnData = new ModbusRtuReturnData { SendFunctionCode = 0x06 } };
        }

        public HwReturnData<ModbusRtuReturnData> ReadLeakRate(ushort id)
        {
            return new HwReturnData<ModbusRtuReturnData>
            {
                Success = true,
                ReturnData = new ModbusRtuReturnData { SendFunctionCode = 0x03, ResponseData = new ushort[] { 123 } } // 模擬洩漏值
            };
        }

        public HwReturnData<ModbusRtuReturnData> ClearError(ushort id)
        {
            return new HwReturnData<ModbusRtuReturnData> { Success = true, ReturnData = new ModbusRtuReturnData { SendFunctionCode = 0x06 } };
        }

        public void UpdatePortName(string portName) { /* 虛擬模式無需實現 */ }

        public void Dispose() { /* 虛擬模式無需清理 */ }
    }
}
```
**說明**：模擬ATEQ的Modbus行為，參考`SharedLibraries`的`VirtualModbus.cs`，用於離線測試。

#### 檔案 5：`/ATEQ/AteqModbusReader.cs`
```csharp
namespace SDK_Log_Capture_Tool.ATEQ
{
    public class AteqModbusReader : IAteqReader
    {
        private readonly IAteqModbus modbus;
        private readonly AteqData data;

        public AteqModbusReader(AteqData data, IAteqModbus modbus)
        {
            this.data = data;
            this.modbus = modbus;
        }

        public HwReturnData<ModbusRtuReturnData> StartTest()
        {
            return modbus.StartTest(data.Id);
        }

        public HwReturnData<ModbusRtuReturnData> ReadLeakRate()
        {
            return modbus.ReadLeakRate(data.Id);
        }

        public HwReturnData<ModbusRtuReturnData> ClearError()
        {
            return modbus.ClearError(data.Id);
        }

        public void UpdatePortName(string portName)
        {
            modbus.UpdatePortName(portName);
        }

        public void Dispose()
        {
            modbus?.Dispose();
        }
    }
}
```
**說明**：更新`AteqModbusReader.cs`，作為高層控制器，依賴`IAteqModbus`，類似`SharedLibraries`的`ElecCylinderController`。

#### 檔案 6：更新`Form1.cs`
```csharp
using SDK_Log_Capture_Tool.ATEQ;
using System;
using System.Windows.Forms;

namespace SDK_Log_Capture_Tool
{
    public partial class Form1 : Form
    {
        private readonly IAteqReader ateqReader;

        public Form1()
        {
            InitializeComponent();
            var setting = new SerialPortSetting
            {
                PortName = "COM1", // 從配置檔或UI讀取
                BaudRate = 9600,
                PortParity = System.IO.Ports.Parity.None,
                PortStopBits = System.IO.Ports.StopBits.One,
                ReadTimeout = 1000
            };
            var modbus = new AteqModbusHelper(setting); // 或使用AteqVirtualModbus進行測試
            ateqReader = new AteqModbusReader(new AteqData { Id = 1 }, modbus);
        }

        private void btnStartTest_Click(object sender, EventArgs e)
        {
            var result = ateqReader.StartTest();
            MessageBox.Show(result.Success ? "Test started" : $"Error: {result.ErrorMessage}");
        }

        private void btnReadLeakRate_Click(object sender, EventArgs e)
        {
            var result = ateqReader.ReadLeakRate();
            if (result.Success)
                MessageBox.Show($"Leak Rate: {result.ReturnData.ResponseData[0]}");
            else
                MessageBox.Show($"Error: {result.ErrorMessage}");
        }
    }
}
```
**說明**：在UI層使用`AteqModbusReader`，並綁定到按鈕事件。實際的串口參數應從`App.config`或UI輸入。

### 4. **Git提交訊息**
```plaintext
commit: Refactor Modbus RTU communication into /ATEQ directory

- Moved Modbus RTU logic to /ATEQ for better modularity and maintainability.
- Added IAteqModbus interface to define ATEQ-specific Modbus operations.
- Created AteqCommands.cs for ATEQ F620 register mappings.
- Refactored AteqModbusHelper.cs to use EasyModbus for RTU communication.
- Added AteqVirtualModbus.cs for offline testing, inspired by SharedLibraries' VirtualModbus.
- Updated AteqModbusReader.cs to integrate with IAteqModbus.
- Integrated with Form1.cs for UI interaction.
- Adopted error handling and return data structure from SharedLibraries (HwReturnData<T>).
```

### 5. **注意事項**
- **ATEQ手冊**：上述程式碼中的寄存器地址（0x0001、0x0002等）和功能碼（0x06、0x03）是假設值，需參考ATEQ F620的Modbus手冊進行調整。
- **EasyModbus限制**：確認`EasyModbus`的版本是否支援ATEQ的所有功能碼（例如，某些設備可能需要0x10多寄存器寫入）。如有問題，可考慮切換到NModbus或其他庫。
- **配置管理**：目前串口參數硬編碼在`Form1.cs`，建議從`App.config`或UI動態讀取，參考`SharedLibraries`的`Ini config`。
- **測試**：使用`AteqVirtualModbus`進行單元測試，模擬ATEQ的回應數據。實際連接到ATEQ F620時，記得檢查通訊穩定性（例如逾時、CRC錯誤）。

### 6. **結論**
將Modbus RTU邏輯抽離到`/ATEQ`是一個明智的決定，因為它符合你現有的模組化結構，且能借鑒`SharedLibraries`的設計優勢（如抽象化、虛擬模式）。上述程式碼提供了完整的實現框架，你可以根據ATEQ手冊進一步調整寄存器和命令。如果有更多細節（例如ATEQ的具體Modbus映射或專案的其他限制），我可以幫你進一步優化程式碼。