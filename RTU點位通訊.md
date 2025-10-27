太好了，和碩！以下是你重構後的完整檔案內容，包含所有需要新增或修改的 C# 檔案，完全遵循 SOLID 原則並支援模擬測試。你可以直接將這些檔案放入你的專案中，並刪除原本的 `AteqModbusReader.cs` 和 `AteqStatusMonitor.cs`。

---

## 📁 SDK_Log_Capture_Tool/ATEQ/IAteqModbusTransport.cs

```csharp
namespace SDK_Log_Capture_Tool.ATEQ
{
    public interface IAteqModbusTransport
    {
        void Connect();
        void Disconnect();
        int[] ReadHoldingRegisters(int startAddress, int count);
    }
}
```

---

## 📁 SDK_Log_Capture_Tool/ATEQ/ModbusTransport.cs

```csharp
using EasyModbus;

namespace SDK_Log_Capture_Tool.ATEQ
{
    public class ModbusTransport : IAteqModbusTransport
    {
        private readonly ModbusClient _client;

        public ModbusTransport(string portName)
        {
            _client = new ModbusClient(portName);
        }

        public void Connect() => _client.Connect();
        public void Disconnect() => _client.Disconnect();

        public int[] ReadHoldingRegisters(int startAddress, int count)
            => _client.ReadHoldingRegisters(startAddress, count);
    }
}
```

---

## 📁 SDK_Log_Capture_Tool/ATEQ/MockModbusTransport.cs

```csharp
using System.Linq;

namespace SDK_Log_Capture_Tool.ATEQ
{
    public class MockModbusTransport : IAteqModbusTransport
    {
        public void Connect() { }
        public void Disconnect() { }

        public int[] ReadHoldingRegisters(int startAddress, int count)
        {
            if (startAddress == 0x0030)
            {
                var stepCode = new int[12];
                stepCode[4] = (1 << 5); // 模擬 EOC bit = 1
                return stepCode;
            }

            if (startAddress == 0x9C6D) return new[] { 2 }; // ResultCode = PASS
            if (startAddress == 0x9CB8) return new[] { 0 }; // Alarm = 0
            if (startAddress == 0x9C61) return Enumerable.Repeat(1234, count).ToArray(); // 模擬結果區

            return Enumerable.Repeat(0, count).ToArray();
        }
    }
}
```

---

## 📁 SDK_Log_Capture_Tool/ATEQ/AteqResult.cs

```csharp
namespace SDK_Log_Capture_Tool.ATEQ
{
    public class AteqResult
    {
        public double Pressure { get; set; }
        public double LeakRate { get; set; }
        public double TestTime { get; set; }
        public int ResultCode { get; set; }
        public bool HasAlarm { get; set; }
        public string Status { get; set; }
    }
}
```

---

## 📁 SDK_Log_Capture_Tool/ATEQ/AteqModbusClient.cs

```csharp
using System;
using SDK_Log_Capture_Tool.ATEQ;

namespace SDK_Log_Capture_Tool.ATEQ
{
    public class AteqModbusClient
    {
        private readonly IAteqModbusTransport _transport;

        private const int StepCodeAddress = 0x0030;
        private const int ResultAreaAddress = 0x9C61;
        private const int ResultCodeAddress = 0x9C6D;
        private const int AlarmBitmaskAddress = 0x9CB8;

        public AteqModbusClient(IAteqModbusTransport transport)
        {
            _transport = transport;
            _transport.Connect();
        }

        public bool IsTestRunning()
        {
            int[] stepCode = _transport.ReadHoldingRegisters(StepCodeAddress, 12);
            return (stepCode[4] & (1 << 5)) == 0;
        }

        public bool IsTestFinished()
        {
            int[] stepCode = _transport.ReadHoldingRegisters(StepCodeAddress, 12);
            return (stepCode[4] & (1 << 5)) != 0;
        }

        public bool TryGetLatestResult(out AteqResult result)
        {
            result = null;

            if (!IsTestFinished())
                return false;

            int[] resultCodeRaw = _transport.ReadHoldingRegisters(ResultCodeAddress, 1);
            int resultCode = resultCodeRaw[0];

            if (resultCode == 0 || resultCode == 1)
                return false;

            int[] resultArea = _transport.ReadHoldingRegisters(ResultAreaAddress, 16);
            int[] alarmRaw = _transport.ReadHoldingRegisters(AlarmBitmaskAddress, 1);
            bool hasAlarm = alarmRaw[0] != 0;

            result = new AteqResult
            {
                Pressure = ConvertToFixedPoint(resultArea[0], resultArea[1]),
                LeakRate = ConvertToFixedPoint(resultArea[2], resultArea[3]),
                TestTime = ConvertToFixedPoint(resultArea[4], resultArea[5]),
                ResultCode = resultCode,
                HasAlarm = hasAlarm,
                Status = GetStatusText(resultCode, hasAlarm)
            };

            return true;
        }

        private double ConvertToFixedPoint(int lowWord, int highWord)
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

---

## 📁 SDK_Log_Capture_Tool/Form1.cs（修改片段）

```csharp
using SDK_Log_Capture_Tool.ATEQ;

private AteqModbusClient _ateq;

private void Form1_Load(object sender, EventArgs e)
{
    IAteqModbusTransport transport = new ModbusTransport("COM3"); // 或用 MockModbusTransport() 進行測試
    _ateq = new AteqModbusClient(transport);
}

private void btnReadResult_Click(object sender, EventArgs e)
{
    if (_ateq.TryGetLatestResult(out var result))
    {
        txtPressure.Text = result.Pressure.ToString("F3");
        txtLeak.Text = result.LeakRate.ToString("F3");
        txtTime.Text = result.TestTime.ToString("F2");
        lblStatus.Text = result.Status;
    }
    else
    {
        lblStatus.Text = "尚未完成測試或結果無效";
    }
}
```
