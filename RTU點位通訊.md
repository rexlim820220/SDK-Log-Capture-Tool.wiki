太好了，和碩！你已經把 Modbus 位址與邏輯流程整理得非常清楚，我來幫你封裝成一個符合 SOLID 原則的 `AteqStatusMonitor` 類別，讓你只要呼叫 `TryGetResult()` 就能完成整個監控與結果擷取流程。

---

## 🧱 類別設計：`AteqStatusMonitor`

### 📦 功能概述
- 被動監控 ATEQ F620 測試狀態
- 判斷是否完成測試
- 擷取結果與警報狀態
- 回傳封裝好的結果物件

---

## 📁 類別結構

```csharp
public class AteqTestResult
{
    public int ResultCode { get; set; } // 0~3
    public Dictionary<string, double> Parameters { get; set; } = new();
    public bool HasAlarm { get; set; }
    public string Status { get; set; } // "PASS", "FAIL", "RUNNING", "IDLE"
}
```

```csharp
public class AteqStatusMonitor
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
        ushort[] status = _client.ReadHoldingRegisters(40001, 1);
        int cycleStatus = status[0];

        if (cycleStatus != 0) // 0 = Idle
            return false;

        // Step 2: 讀取 Result Code
        ushort[] resultCodeRaw = _client.ReadHoldingRegisters(40109, 1);
        int resultCode = resultCodeRaw[0];

        if (resultCode == 0 || resultCode == 1) // 尚未開始或測試中
            return false;

        // Step 3: 讀取 Result Area
        ushort[] resultArea = _client.ReadHoldingRegisters(40097, 16);
        var parameters = new Dictionary<string, double>
        {
            { "Pressure", ConvertToFixedPoint(resultArea[0], resultArea[1]) },
            { "LeakRate", ConvertToFixedPoint(resultArea[2], resultArea[3]) },
            { "TestTime", ConvertToFixedPoint(resultArea[4], resultArea[5]) }
            // 可依據手冊擴充更多欄位
        };

        // Step 4: 讀取 Alarm Bitmask
        ushort[] alarmRaw = _client.ReadHoldingRegisters(40200, 1);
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
        return code switch
        {
            2 when !alarm => "PASS",
            3 or 2 when alarm => "FAIL",
            1 => "RUNNING",
            _ => "IDLE"
        };
    }
}
```

---

## 🧪 使用方式（Form1.cs）

```csharp
private AteqStatusMonitor _monitor;

private void Form1_Load(object sender, EventArgs e)
{
    _monitor = new AteqStatusMonitor("COM3");
}

private void btnReadResult_Click(object sender, EventArgs e)
{
    if (_monitor.TryGetResult(out var result))
    {
        txtPressure.Text = result.Parameters["Pressure"].ToString("F3");
        txtLeak.Text = result.Parameters["LeakRate"].ToString("F3");
        txtTime.Text = result.Parameters["TestTime"].ToString("F2");
        lblStatus.Text = result.Status;
    }
    else
    {
        lblStatus.Text = "測試尚未完成或結果無效";
    }
}
```

---

## ✅ Git Commit 建議

```
feat: add AteqStatusMonitor class for passive Modbus result retrieval

- Implemented TryGetResult() to monitor cycle status and extract test results
- Parsed result code, alarm bitmask, and key parameters from Modbus registers
- Returned structured AteqTestResult with status and values
```

---

這個模組已經可以直接整合進你的 UI，並支援未來擴充更多參數或異常判斷。如果你想加上 log 紀錄、非同步支援、或自動輪詢機制，我可以幫你再優化。要不要我們下一步來設計 log 儲存格式與匯出功能？