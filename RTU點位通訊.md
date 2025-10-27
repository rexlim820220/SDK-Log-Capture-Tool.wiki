你的專案目前有 AteqModbusReader 和 AteqStatusMonitor 兩個類別，它們的職責非常相似且重疊，都是用來透過 Modbus 與 ATEQ 裝置互動。
建議的作法是將兩者合併成一個更全面且功能集中的類別，例如 AteqDeviceManager 或 AteqModbusClient，並將資料解析的輔助方法統一管理。
為什麼選擇合併？
避免重複程式碼：AteqModbusReader 和 AteqStatusMonitor 都各自實作了 Modbus 通訊和資料解析的邏輯，例如 ConvertToFixedPoint 與 AteqModbusHelper 的功能重複。
單一職責原則：將所有與 ATEQ 裝置通訊的邏輯集中在一個類別中，這個類別就專注於管理 ATEQ 裝置的通訊。
更清晰的 API：外部調用者（例如 Form1.cs）只需要與一個類別互動，API 介面更簡單明瞭。

```
// AteqModbusReader.cs
using EasyModbus;

namespace SDK_Log_Capture_Tool.ATEQ
{
    public class AteqModbusReader : IAteqReader
    {
        private readonly ModbusClient _client;
        private const int RealTimeResultAddress = 48;
        private const int AddressLength = 4;
        private const int PressureAddressOffset = 0; // 從 RealTimeResultAddress 開始偏移 0
        private const int LeakAddressOffset = 2;     // 從 RealTimeResultAddress 開始偏移 2
        private const int StatusAddressOffset = 4;   // 從 RealTimeResultAddress 開始偏移 4 (假設)

        // 建構子：接收一個 ModbusClient 實例來初始化 _client 欄位。
        public AteqModbusReader(ModbusClient client)
        {
            _client = client ?? throw new ArgumentNullException(nameof(client));
        }

        public AteqData ReadData()
        {
            // 一次性讀取整個實時結果區塊以提高效率
            // 讀取從 0x0030 開始的 5 個暫存器 (2 for Pressure, 2 for Leak, 1 for Status)
            var resultArea = _client.ReadHoldingRegisters(RealTimeResultAddress, 5);

            // EasyModbus 讀取到的整數陣列需要轉換為位元組陣列
            // 處理Little-Endian字組順序: 低位字組在前，高位字組在後
            var pressureBytes = BitConverter.GetBytes(resultArea[PressureAddressOffset + 1]) // 高位字組
                                .Concat(BitConverter.GetBytes(resultArea[PressureAddressOffset])) // 低位字組
                                .ToArray();

            var leakBytes = BitConverter.GetBytes(resultArea[LeakAddressOffset + 1]) // 高位字組
                            .Concat(BitConverter.GetBytes(resultArea[LeakAddressOffset])) // 低位字組
                            .ToArray();

            // 測試結果狀態假設為單一暫存器
            var statusResult = resultArea[StatusAddressOffset];

            return new AteqData
            {
                Pressure = AteqModbusHelper.ParseFixedPoint(pressureBytes),
                Leak = AteqModbusHelper.ParseFixedPoint(leakBytes),
                IsPass = statusResult == 1 // 假設 1 為 Pass
            };
        }
    }
}

```

```
// AteqStatusMonitor.cs
namespace SDK_Log_Capture_Tool.ATEQ
{
    class AteqStatusMonitor
    {
        private readonly ModbusClient _client;

        public AteqStatusMonitor(string portName)
        {
            _client = new ModbusClient(portName);
            _client.Connect();
        }

        public bool TryGetResult(out AteqTestResult result)
        {
            result = null;

            // Step 1: 讀取 Cycle Status
            int[] status = _client.ReadHoldingRegisters(40001, 1);
            int cycleStatus = status[0];

            if (cycleStatus != 0) // 0 = Idle
                return false;

            // Step 2: 讀取 Result Code
            int[] resultCodeRaw = _client.ReadHoldingRegisters(40109, 1);
            int resultCode = resultCodeRaw[0];

            if (resultCode == 0 || resultCode == 1) // 尚未開始或測試中
                return false;

            // Step 3: 讀取 Result Area
            int[] resultArea = _client.ReadHoldingRegisters(40097, 16);

            var parameters = new Dictionary<string, double>
            {
                { "Pressure", ConvertToFixedPoint((ushort)resultArea[0], (ushort)resultArea[1]) },
                { "LeakRate", ConvertToFixedPoint((ushort)resultArea[2], (ushort)resultArea[3]) },
                { "TestTime", ConvertToFixedPoint((ushort)resultArea[4], (ushort)resultArea[5]) }
                // 可依據手冊擴充更多欄位
            };

            // Step 4: 讀取 Alarm Bitmask
            int[] alarmRaw = _client.ReadHoldingRegisters(40200, 1);
            bool hasAlarm = alarmRaw[0] != 0;

            // Step 5: 封裝結果
            result = new AteqTestResult
            {
                ResultCode = resultCode,
                Parameters = parameters,
                HasAlarm = hasAlarm,
                Status = GetStatusText(resultCode, hasAlarm)
            };
            return true;
        }

        private double ConvertToFixedPoint(ushort lowWord, ushort highWord)
        {
            byte[] bytes = new byte[4];
            bytes[0] = (byte)(lowWord & 0xFF);
            bytes[1] = (byte)(lowWord >> 8);
            bytes[2] = (byte)(highWord & 0xFF);
            bytes[3] = (byte)(highWord >> 8);
            int raw = BitConverter.ToInt32(bytes, 0);
            return raw / 1000.0;
        }

        private string GetStatusText(int code, bool alarm)
        {
            if (code == 2 && !alarm)
                return "PASS";
            if ((code == 2 || code == 3) && alarm)
                return "FAIL";
            if (code == 1)
                return "RUNNING";
            return "IDLE";
        }
    }
}
```

請你將 AteqModbusReader 和 AteqStatusMonitor 功能合併到一個新類別 AteqModbusClient 的範例。同時也將 AteqData 和 AteqTestResult 類別進行了簡化和合併，以避免不必要的複雜度。

```
    feat: Implement manual mode and dynamic button control for F620

    This commit introduces several features and improvements related to the F620 control:

    Add manual mode:
    Added event handlers for the is_manual and is_auto radio buttons to toggle between manual and automatic operation.
    Set is_auto as the default checked option upon startup.
    Enable dynamic button control:
    Added TextChanged event handlers for txtISNATEQ, txtPressureATEQ, txtLeakATEQ, and txtStatusATEQ.
    Implemented a CheckTextBoxes method to enable or disable the btn_upload_SFIS button based on whether all required text boxes have content.
    Adjust DataGridView column initialization:
    Moved the column definitions (ISN, Program, Column1, LeakRate, Status_Column) for dgvFIFOATEQ to a new position within the Designer.cs file.
    Add SFIS upload event:
    Linked the F620_UploadSFIS_Click method to the btn_upload_SFIS button's Click event.
    Clean up unused event handlers:
    Removed outdated and unused Click event handlers for various labels.
```

[SDK-Log-Capture-Tool.zip](https://github.com/user-attachments/files/23160137/SDK-Log-Capture-Tool.zip)



