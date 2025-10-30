<html><head></head><body><p>當然可以，和碩！你目前的程式執行錯誤是因為 <code>COM3</code> 不存在於執行環境中，而 <code>ModbusTransport("COM3")</code> 在建構時就會嘗試連線，導致 <code>System.IO.IOException</code>。此外，你在 <code>SDK_Log_Capturer()</code> 建構子中建立了 <code>client</code> 卻沒有指定給 <code>_monitor</code> 欄位，導致後續 <code>CheckTextBoxes()</code> 呼叫 <code>_monitor.TryGetResult()</code> 時 <code>_monitor</code> 為 null。</p>
<hr>
<h2>✅ 修正方向總覽</h2>

問題 | 修正方式
-- | --
COM port 不存在 | 延遲連線，或在開發環境中使用 MockModbusTransport
_monitor 未初始化 | 將 AteqModbusClient 實例指定給 _monitor
測試環境需要模擬 | 支援切換真實與模擬通訊物件


<hr>
<h2>✅ 建議改法：Form.cs（完整修正）</h2>
<pre><code class="language-csharp">using SDK_Log_Capture_Tool.ATEQ;
using System;
using System.Windows.Forms;

namespace SDK_Log_Capture_Tool
{
    public partial class SDK_Log_Capturer : Form
    {
        private AteqModbusClient _monitor;

        public SDK_Log_Capturer()
        {
            InitializeComponent();

            try
            {
                // ✅ 建議：開發環境使用模擬通訊，正式環境使用 COM port
#if DEBUG
                IAteqModbusTransport transport = new MockModbusTransport();
#else
                IAteqModbusTransport transport = new ModbusTransport("COM3");
#endif
                _monitor = new AteqModbusClient(transport);
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Modbus 初始化失敗：{ex.Message}", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error);
                _monitor = null;
            }
        }

        private void F620_UploadSFIS_Click(object sender, EventArgs e)
        {
            try
            {
                string isn = txtISNATEQ.Text.Trim();
                string startTime = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss").Trim();
                string pressure = txtPressureATEQ.Text.Trim();
                string leak = txtLeakATEQ.Text.Trim();
                string status = txtStatusATEQ.Text.Trim();

                if (!string.IsNullOrEmpty(isn))
                {
                    dgvFIFOATEQ.Rows.Add(isn, startTime, pressure, leak, status);
                    txtISNATEQ.Clear();
                    txtPressureATEQ.Clear();
                    txtLeakATEQ.Clear();
                    txtStatusATEQ.Clear();
                    btn_upload_SFIS.Enabled = false;
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show($"上傳失敗：{ex.Message}", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void CheckTextBoxes(object sender, EventArgs e)
        {
            bool allFilled = !string.IsNullOrEmpty(txtISNATEQ.Text) &amp;&amp;
                             !string.IsNullOrEmpty(txtPressureATEQ.Text) &amp;&amp;
                             !string.IsNullOrEmpty(txtLeakATEQ.Text) &amp;&amp;
                             !string.IsNullOrEmpty(txtStatusATEQ.Text);
            btn_upload_SFIS.Enabled = allFilled;

            // ✅ 讀取 Modbus 區塊
            if (_monitor == null)
            {
                txtPressureATEQ.Text = "Modbus 未初始化";
                return;
            }

            try
            {
                if (_monitor.TryGetLatestResult(out var result))
                {
                    txtPressureATEQ.Text = result.Pressure.ToString("F3");
                    txtLeakATEQ.Text = result.LeakRate.ToString("F3");
                    txtStatusATEQ.Text = result.Status;
                }
            }
            catch (Exception ex)
            {
                txtPressureATEQ.Text = $"Read Failed: {ex.Message}";
            }
        }
    }
}
</code></pre>
<hr>
<h2>✅ 額外建議：環境切換方式</h2>
<p>你可以在 <code>Properties &gt; Build</code> 中設定 <code>DEBUG</code> 或 <code>RELEASE</code> 模式，讓程式自動切換使用 <code>MockModbusTransport</code> 或 <code>ModbusTransport("COM3")</code>，避免開發時誤觸硬體。</p>
<hr>
<h2>✅ Git Commit 建議</h2>
<pre><code>fix: initialize AteqModbusClient correctly and support mock transport in development mode

- Assigned AteqModbusClient to _monitor field
- Added conditional transport selection for DEBUG vs RELEASE
- Handled COM port initialization errors gracefully
</code></pre>
<hr>
<p>如果你希望我幫你補上 <code>MockModbusTransport</code> 的擴充邏輯（例如模擬不同結果代碼或警報），我可以幫你設計一個可參數化的模擬器。要不要我們下一步來做這個？</p>
</body></html>

你說得完全正確，和碩！在 .NET Windows Forms 中，確實可以使用 `MessageBox.Show()` 來彈出錯誤提示視窗。你想要的效果是：

1. 顯示一個錯誤對話框，內容為「Modbus 未初始化」
2. 清除 `txtISNATEQ.Text`

---

## ✅ 修改建議

請將原本的這段：

```csharp
if (_monitor == null)
{
    txtPressureATEQ.Text = "Modbus 未初始化";
    return;
}
```

改成這樣：

```csharp
if (_monitor == null)
{
    MessageBox.Show("Modbus 未初始化", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error);
    txtISNATEQ.Clear();
    return;
}
```

---

## 🧠 說明

- `MessageBox.Show(...)` 是標準的錯誤提示方式
- `"錯誤"` 是視窗標題
- `MessageBoxButtons.OK` 表示只有一個「確定」按鈕
- `MessageBoxIcon.Error` 會顯示紅色錯誤圖示
- `txtISNATEQ.Clear()` 是清除輸入欄位的簡潔寫法

---

## ✅ Git Commit 建議

```
enhancement: show error dialog when Modbus is not initialized and clear ISN input

- Replaced inline error message with MessageBox.Show
- Cleared txtISNATEQ.Text when Modbus is unavailable
```

---

你觀察得非常精準，和碩！這個「跳出兩次 MessageBox」的問題，通常是因為：

- `TextChanged` 事件在輸入每個字元時都會觸發一次
- 而你在 `CheckTextBoxes()` 中的錯誤條件（例如 `_monitor == null`）每次都成立
- 所以 `MessageBox.Show()` 被重複呼叫

---

## ✅ 解法：加入「防重複觸發」機制

你可以使用一個旗標（例如 `bool _hasShownModbusError`）來記錄是否已經顯示過錯誤視窗，避免重複彈出。

---

## 🧱 修改建議：Form.cs

### 🔹 Step 1：新增欄位

```csharp
private bool _hasShownModbusError = false;
```

### 🔹 Step 2：修改 `CheckTextBoxes()` 中的錯誤處理邏輯

```csharp
if (_monitor == null)
{
    if (!_hasShownModbusError)
    {
        MessageBox.Show("Modbus 未初始化", "錯誤", MessageBoxButtons.OK, MessageBoxIcon.Error);
        txtISNATEQ.Clear();
        _hasShownModbusError = true;
    }
    return;
}
```

---

## ✅ 額外建議：何時重置旗標？

如果你在某個時機點（例如重新初始化 Modbus）希望再次顯示錯誤提示，可以在那裡重設：

```csharp
_hasShownModbusError = false;
```

例如在 `Form_Load()` 或 `ReconnectModbus()` 中。

---

## ✅ Git Commit 建議

```
fix: prevent duplicate MessageBox popups on txtISNATEQ.TextChanged

- Added _hasShownModbusError flag to suppress repeated error dialogs
- Ensured MessageBox.Show only triggers once per session
```

---

當然有，和碩！在 C# 中，如果你有一個 `Dictionary<string, double>`，你可以使用 `foreach` 迴圈來逐一列印所有的鍵值對，不需要知道索引值。這是最簡潔且語意清楚的方式。

---

## ✅ 範例程式碼

```csharp
Dictionary<string, double> data = new Dictionary<string, double>
{
    { "Pressure", 1.234 },
    { "LeakRate", 0.056 },
    { "TestTime", 12.5 }
};

foreach (var kvp in data)
{
    Console.WriteLine($"{kvp.Key}: {kvp.Value}");
}
```

---

## 🧠 說明

- `kvp` 是 `KeyValuePair<string, double>` 的簡寫
- `kvp.Key` 是字典的鍵（例如 `"Pressure"`）
- `kvp.Value` 是對應的值（例如 `1.234`）
- `$"{...}"` 是字串插值語法，可讀性高且效能佳

---

## ✅ 額外技巧：格式化數值

如果你想讓數值顯示三位小數，可以這樣寫：

```csharp
Console.WriteLine($"{kvp.Key}: {kvp.Value:F3}");
```

---

## ✅ Git Commit 建議（如果你要加進專案）

```
feat: add dictionary dump utility using foreach loop

- Prints all key-value pairs from Dictionary<string, double>
- Supports formatted output with three decimal places
```

---

feat: simulate test data using random values in Dictionary<string, double>

- Replaced fixed values with randomized pressure, leak rate, and test time
- Added formatted output with three decimal places

[SDK-Log-Capture-Tool.zip](https://github.com/user-attachments/files/23182062/SDK-Log-Capture-Tool.zip)

<img width="841" height="364" alt="{A16FDEFF-DC1A-44C2-95DA-25BCB5A3D55F}" src="https://github.com/user-attachments/assets/d2e42e3d-4471-48ff-85cf-b205f8aa7cb0" />
