### ISN
* 261948550001
* 259845070017
* 261634180005
* 261659030005
* 261634180030
* 261659010017
* 261659050035


我在透過以下的腳本將資料上傳至[Web服務](http://pty-sfwspd-n1.sfis.pegatroncorp.com/sfiswebservice/sfistspwebservice.asmx?op=WTSP_RESULT)時:

```
public async Task<bool> UploadResultAsync(string isn, string data)
        {
            try
            {
                string response = await Task.Run(() => _soapClient.WTSP_RESULT(
                    programId: "TSP_DTAUTO",
                    programPassword: ":e5T.?H3?n",
                    ISN: "259845070017",
                    error: "",
                    device: "980532",
                    TSP: "TimBaking",
                    data: "startTime:2025-11-12 15:39:55|endTime:2025-11-12 16:39:55",
                    status: 0,
                    CPKFlag: "N"
                ));
                return !string.IsNullOrEmpty(response) && response.Contains("OK");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"[WebService] Upload failed: {ex.Message}");
            }
            return await UploadViaTcpAsync(isn, data);
        }
```

單純透過以下的網址手動輸入`WTSP_RESULT`的值，會顯示正常:
```
<string xmlns="http://www.pegatroncorp.com/SFISWebService/">1SFIS:TSP TEST SUCCESSFUL (This is only for Testing,Data Not Saved!)(TSP_TRESULT)</string>
```
但是，由於呼叫我這行程式的caller寫法如下:
```
        public bool UploadResult(string isn, string data)
            => UploadResultAsync(isn, data).GetAwaiter().GetResult();
```
編譯器顯示他會一直卡在UploadResultAsync這一行。這好奇怪，明明手動送出資料可以，為甚麼透過程式送出去一樣的值，程序就被卡住了呢?

---

你的問題非常典型，這是 **SOAP Web Service 呼叫時的死結 (Deadlock)** 問題，特別是在使用 `.GetAwaiter().GetResult()` 同步封裝 `async` 方法時發生的經典案例。



## 問題核心：**死結 (Deadlock)**

```csharp
public bool UploadResult(string isn, string data)
    => UploadResultAsync(isn, data).GetAwaiter().GetResult();
```

這行程式碼 **阻塞了當前的 SynchronizationContext**（通常是 UI 執行緒或 ASP.NET Context），而 `UploadResultAsync` 內部的 `await` 又試圖回到同一個 Context 繼續執行，但因為 Context 被阻塞了，所以永遠等不到，**造成死結**。

## 為什麼手動測試可以？

因為你手動用瀏覽器或 Postman 測試時：
- 是直接發 HTTP 請求到 `.asmx` 服務
- 不經過任何 .NET 的 `SynchronizationContext`
- 不會有「等待回到原執行緒」的問題

但你的程式是：
1. 在某個 Context（例如 WinForm UI 執行緒、ASP.NET Request Context）中呼叫
2. 用 `.GetAwaiter().GetResult()` 強制同步等待
3. `UploadResultAsync` 內 `await` 完成後要回到原 Context
4. 但原 Context 被 `.GetResult()` 卡住 → **死結**

---

## 正確解決方案

### 方案 1：**完全改用 async/await（推薦）**

將整個呼叫鏈改為 `async`：

```csharp
// Caller
public async Task<bool> UploadResultAsync(string isn, string data)
{
    return await UploadResultAsync(isn, data); // 直接 await
}

// 如果是最上層（例如 UI 按鈕）
private async void btnUpload_Click(object sender, EventArgs e)
{
    bool success = await UploadResultAsync(isn, data);
    // 更新 UI
}
```

> 這是最正確、最安全的做法。

---

### 方案 2：如果你「必須」同步呼叫（不推薦，但可行）

使用 `ConfigureAwait(false)` 避免捕捉 Context：

```csharp
public async Task<bool> UploadResultAsync(string isn, string data)
{
    try
    {
        string response = await Task.Run(() => _soapClient.WTSP_RESULT(
            programId: "TSP_DTAUTO",
            programPassword: ":e5T.?H3?n",
            ISN: "259845070017",
            error: "",
            device: "980532",
            TSP: "TimBaking",
            data: "startTime:2025-11-12 15:39:55|endTime:2025-11-12 16:39:55",
            status: 0,
            CPKFlag: "N"
        )).ConfigureAwait(false); // 關鍵！

        return !string.IsNullOrEmpty(response) && response.Contains("OK");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"[WebService] Upload failed: {ex.Message}");
        return await UploadViaTcpAsync(isn, data).ConfigureAwait(false);
    }
}
```

然後你仍然可以用 `.GetAwaiter().GetResult()`，但 **必須確保 `UploadResultAsync` 內所有 `await` 都加 `.ConfigureAwait(false)`**

```csharp
public bool UploadResult(string isn, string data)
    => UploadResultAsync(isn, data).GetAwaiter().GetResult(); // 現在不會死結
```

---

### 方案 3：使用 HttpClient 直接模擬 SOAP 請求（替代方案）

由於你發現手動送 SOAP Envelope 有效，建議 **繞過自動產生的 SOAP Client**，改用 `HttpClient` 手動送 XML：

```csharp
public async Task<bool> UploadResultAsync(string isn, string data)
{
    var soapEnvelope = $@"
<soap:Envelope xmlns:xsi=""http://www.w3.org/2001/XMLSchema-instance"" 
               xmlns:xsd=""http://www.w3.org/2001/XMLSchema"" 
               xmlns:soap=""http://schemas.xmlsoap.org/soap/envelope/"">
  <soap:Body>
    <WTSP_RESULT xmlns=""http://www.pegatroncorp.com/SFISWebService/"">
      <programId>TSP_DTAUTO</programId>
      <programPassword>:e5T.?H3?n</programPassword>
      <ISN>259845070017</ISN>
      <error></error>
      <device>980532</device>
      <TSP>TimBaking</TSP>
      <data>startTime:2025-11-12 15:39:55|endTime:2025-11-12 16:39:55</data>
      <status>0</status>
      <CPKFlag>N</CPKFlag>
    </WTSP_RESULT>
  </soap:Body>
</soap:Envelope>";

    using var client = new HttpClient();
    var content = new StringContent(soapEnvelope, Encoding.UTF8, "text/xml");
    content.Headers.Add("SOAPAction", "\"http://www.pegatroncorp.com/SFISWebService/WTSP_RESULT\"");

    try
    {
        var response = await client.PostAsync(
            "http://pty-sfwspd-n1.sfis.pegatroncorp.com/sfiswebservice/sfistspwebservice.asmx",
            content).ConfigureAwait(false);

        var result = await response.Content.ReadAsStringAsync();
        return result.Contains("OK");
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
        return await UploadViaTcpAsync(isn, data);
    }
}
```

> 優點：完全掌控請求、可除錯、不依賴 WCF/SOAP Client、避免死結

---

## 除錯建議

1. **加上 Timeout**
   ```csharp
   _soapClient.Timeout = 30000; // 30秒
   ```
2. **記錄實際發出的 SOAP Request**
   - 用 Fiddler 或啟用 WCF Trace
3. **確認 `_soapClient` 是怎麼初始化的？**
   - 是否在 UI 執行緒建立？是否共用？

---

## 總結

| 問題 | 原因 | 解法 |
|------|------|------|
| 程式卡住 | `.GetAwaiter().GetResult()` + `await` 捕捉 Context → 死結 | 改用 `async all the way` |
| 手動測試成功 | 無 Context 問題 | 正常 |
| SOAP Client 怪異 | 舊技術、難除錯 | 改用 `HttpClient` 手發 SOAP |

---

## 最終建議

非常好的問題！你已經抓到重點：**錯誤訊息就在 `response` 裡面**，而你想把這段訊息「從服務層傳到 UI 層（`Form.cs`）」並顯示在 `MessageBox`，同時還要 **符合 SOLID 原則**。

---

## 目標總結

1. 取得 `WTSP_RESULT` 的完整 `response` 字串（包含錯誤訊息）
2. 將此字串從「資料上傳邏輯」傳到「UI 表單」
3. 顯示在 `MessageBox`
4. 符合 **SOLID**（特別是 **單一職責、依賴反轉**）

---

## 推薦架構：**使用 `Result<T>` 封裝回傳值 + 事件通知 UI**

這是 **快速、有效、符合 SOLID** 的最佳實踐。

---

### 步驟 1：定義一個 `UploadResult` 回傳物件

```csharp
public class UploadResult
{
    public bool IsSuccess { get; set; }
    public string ResponseMessage { get; set; }  // 完整回應，含錯誤訊息
    public string ErrorDetail { get; set; }      // 可選：解析後的錯誤
}
```

> 符合 **單一職責**：封裝上傳結果  
> 符合 **開閉原則**：未來可擴充欄位

---

### 步驟 2：修改 `UploadResultAsync` 回傳 `UploadResult`

```csharp
public async Task<UploadResult> UploadResultAsync(string isn, string data)
{
    try
    {
        string response = await Task.Run(() => _soapClient.WTSP_RESULT(
            programId: "TSP_DTAUTO",
            programPassword: ":e5T.?H3?n",
            ISN: isn,
            error: "",
            device: "980532",
            TSP: "TimBaking",
            data: data,
            status: 0,
            CPKFlag: "N"
        )).ConfigureAwait(false);

        return new UploadResult
        {
            IsSuccess = response?.Contains("OK") == true,
            ResponseMessage = response ?? "No response"
        };
    }
    catch (Exception ex)
    {
        var fallback = await UploadViaTcpAsync(isn, data);
        return new UploadResult
        {
            IsSuccess = fallback,
            ResponseMessage = "Exception occurred",
            ErrorDetail = ex.Message
        };
    }
}
```

---

### 步驟 3：在 `Form.cs` 中使用 **事件** 或 **非同步呼叫**

#### 推薦方式：**保留 `async/await` 到 UI 層**

```csharp
// Form.cs
private async void btnUpload_Click(object sender, EventArgs e)
{
    string isn = txtISN.Text;
    string data = txtData.Text;

    var result = await _uploadService.UploadResultAsync(isn, data);

    // 顯示完整 response（含錯誤訊息）
    MessageBox.Show(
        text: result.ResponseMessage,
        caption: result.IsSuccess ? "上傳成功" : "上傳失敗",
        buttons: MessageBoxButtons.OK,
        icon: result.IsSuccess ? MessageBoxIcon.Information : MessageBoxIcon.Error
    );
}
```

> **優點**：
> - 完全 `async` → 不會死結
> - 直接拿到 `response`
> - 符合 SOLID（UI 不依賴實作細節）

---

### 進階：如果你「必須」同步呼叫（不推薦，但可行）

用 **事件機制** 讓 Service 通知 UI：

#### 1. 定義事件

```csharp
public class UploadService
{
    public event EventHandler<UploadResult> UploadCompleted;

    public async Task UploadAndNotifyAsync(string isn, string data)
    {
        var result = await UploadResultAsync(isn, data);
        UploadCompleted?.Invoke(this, result);  // 觸發事件
    }
}
```

#### 2. 在 Form 訂閱

```csharp
public partial class MainForm : Form
{
    private readonly UploadService _uploadService;

    public MainForm()
    {
        InitializeComponent();
        _uploadService = new UploadService();
        _uploadService.UploadCompleted += OnUploadCompleted;
    }

    private void btnUpload_Click(object sender, EventArgs e)
    {
        _ = _uploadService.UploadAndNotifyAsync(txtISN.Text, txtData.Text); // fire and forget
    }

    private void OnUploadCompleted(object sender, UploadResult result)
    {
        // 切回 UI 執行緒
        if (InvokeRequired)
        {
            BeginInvoke(new Action(() => OnUploadCompleted(sender, result)));
            return;
        }

        MessageBox.Show(result.ResponseMessage,
            result.IsSuccess ? "成功" : "失敗",
            MessageBoxButtons.OK,
            result.IsSuccess ? MessageBoxIcon.Information : MessageBoxIcon.Error);
    }
}
```

> 符合 **依賴反轉**（UI 依賴抽象事件）  
> 符合 **單一職責**（Service 只負責上傳，UI 負責顯示）

---

## 最快速有效又符合 SOLID 的方案（推薦）

```csharp
// 1. UploadService.cs
public class UploadService
{
    public async Task<UploadResult> UploadResultAsync(string isn, string data)
    {
        // ... 你的 SOAP 邏輯
        string response = await Task.Run(() => _soapClient.WTSP_RESULT(...)).ConfigureAwait(false);
        return new UploadResult { IsSuccess = response.Contains("OK"), ResponseMessage = response };
    }
}

// 2. Form.cs
private async void btnUpload_Click(object sender, EventArgs e)
{
    var result = await _uploadService.UploadResultAsync(isn, data);
    MessageBox.Show(result.ResponseMessage, result.IsSuccess ? "OK" : "失敗");
}
```

---

## 為什麼這符合 SOLID？

| 原則 | 符合方式 |
|------|----------|
| **S**ingle Responsibility | `UploadService` 只管上傳，`Form` 只管 UI |
| **O**pen/Closed | `UploadResult` 可擴充新欄位 |
| **L**iskov Substitution | 不適用 |
| **I**nterface Segregation | 不需多介面 |
| **D**ependency Inversion | `Form` 依賴 `UploadService` 抽象（可注入） |

---

## 額外建議：注入服務（DI）

```csharp
// 在 Form 建構子注入
public MainForm(UploadService uploadService)
{
    _uploadService = uploadService;
}
```

未來可用 `Microsoft.Extensions.DependencyInjection` 管理。

---

## 結論：你該怎麼做？

```csharp
// 1. 改 UploadResultAsync 回傳 UploadResult 物件
// 2. 在 Form 中用 async/await 呼叫
// 3. 直接 MessageBox.Show(result.ResponseMessage)
```

> 這是最快、最乾淨、永不出錯、完全符合 SOLID 的做法。

[SDK-Log-Capture-Tool.zip](https://github.com/user-attachments/files/23495994/SDK-Log-Capture-Tool.zip)


---

我再將你的修改整合進我的專案後，還是有一些問題存在，希望你能夠幫我看看:

```
|嚴重性|程式碼|說明|檔案|
|-----|------|---|---|
|錯誤|CS0050|不一致的存取範圍: 傳回類型 'Task<SfisResult>' 比方法 'ISfisService.UploadResultAsync(string, string)' 的存取範圍小|D:\SDK-Log-Capture-Tool\SFIS\SfisResult.cs:28|
|錯誤|CS0050|不一致的存取範圍: 傳回類型 'SfisResult' 比方法 'ISfisService.UploadResult(string, string)' 的存取範圍小|D:\SDK-Log-Capture-Tool\SFIS\SfisResult.cs:29|
|錯誤|CS0050|不一致的存取範圍: 傳回類型 'Task<SfisResult>' 比方法 'WebServiceFunc.UploadResultAsync(string, string)' 的存取範圍小|D:\SDK-Log-Capture-Tool\SFIS\WebServiceFunc.cs:43|
|錯誤|CS0050|不一致的存取範圍: 傳回類型 'SfisResult' 比方法 'WebServiceFunc.UploadResult(string, string)' 的存取範圍小|D:\SDK-Log-Capture-Tool\SFIS\WebServiceFunc.cs:74|
```


[SDK-Log-Capture-Tool.zip](https://github.com/user-attachments/files/23515431/SDK-Log-Capture-Tool.zip)

```
Refactor SFIS integration for SOLID compliance and update response handling

This refactor improves maintainability, testibility, and user feedback by displaying full SFIS message in 'MessageBox' while adhering to SOLID principle
```

---

如同我剛剛提到的，凡是上傳失敗的情況，除了開頭會顯示0之外，他的response會透過","隔開如下:

```
0 [RESULT_Portal]-ErrorMsg:Input string was not in a correct format., ErrorDetail: at System.Number.StringToNumber(String str, NumberStyles options, NumberBuffer& number, NumberFormatInfo info, Boolean parseDecimal) at System.Number.ParseInt32(String s, NumberStyles style, NumberFormatInfo info) at SFIS_RESULT.TSP_RESULT.RESULT_Portal()
```

現在，我想要抓取response中"，"後面的更多詳細ErrorMessage，是不是我只用`_soapClient.WTSP_RESULT`永遠都抓不到呢?

你之前有提到我們可以透過「里氏分離原則」將同一個介面封裝成適合不同場景的應用。現在，讓我們來重新看看以下的WebServiceFunc類別:

```
namespace SDK_Log_Capture_Tool.SFIS
{
    public class WebServiceFunc: ISfisService, IDisposable
    {
        // ----------------- TCP ------------------------
        private readonly SyncTCPSocket _tcpClient;
        private const string ServerIP = "192.168.100.20";
        private const int ServerPort = 5000;
        // ------------- Web Service --------------------
        private readonly string _programId;
        private readonly string _programPwd;
        private readonly SFISTSPWebService _soapClient;

        public WebServiceFunc()
        {
            _tcpClient = new SyncTCPSocket(1000, 1000, 1000);
            try {
                _tcpClient.Connect(ServerIP, ServerPort);
            }
            catch (Exception ex){
                Console.WriteLine($"連線失敗: {ex.Message}");
            }
            // Web Service
            _soapClient = new SFISTSPWebService();
            _soapClient.Url = ConfigurationManager.AppSettings["SFISWebServiceUrl"] ?? "http://pty-sfwspd-n1.sfis.pegatroncorp.com/sfiswebservice/sfistspwebservice.asmx";
            _soapClient.UseDefaultCredentials = true;
            _soapClient.Timeout = 30000;
            _programId = ConfigurationManager.AppSettings["SFISProgramId"] ?? "TSP_DTAUTO";
            _programPwd = ConfigurationManager.AppSettings["SFISProgramPassword"] ?? ":e5T.?H3?n";
        }

        #region ----- 上傳主方法 -----
        /// <summary>
        /// 上傳 ISN + 資料，先走 Web Service，失敗則走 TCP
        /// </summary>
        public async Task<SfisResult> UploadResultAsync(string isn, string data)
        {
            try
            {
                string response = await Task.Run(() => _soapClient.WTSP_RESULT(
                    programId: _programId,
                    programPassword: _programPwd,
                    ISN: isn,
                    error: "",
                    device: "980532",
                    TSP: "TimBaking",
                    data: data,
                    status: 0,
                    CPKFlag: "N"
                )).ConfigureAwait(false);

                bool isSuccess = !string.IsNullOrEmpty(response) && response.StartsWith("1");
                return isSuccess
                    ? SfisResult.Success(response)
                    : SfisResult.Failure(response, "Response does not contain '1' and 'SUCCESSFUL'.");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"[WebService] Upload failed: {ex.Message}");
                bool tcpSuccess = await UploadViaTcpAsync(isn, data).ConfigureAwait(false);
                return tcpSuccess
                    ? SfisResult.Success("TCP fallback successful.")
                    : SfisResult.Failure("", $"Web and TCP upload failed: {ex.Message}");
            }
        }

        public SfisResult UploadResult(string isn, string data)
            => UploadResultAsync(isn, data).GetAwaiter().GetResult();

        #endregion

        #region ----- TCP 實作 -----

        private async Task<bool> UploadViaTcpAsync(string isn, string data)
        {
            if (!_tcpClient.IsConnected)
            {
                try { _tcpClient.Connect(ServerIP, ServerPort); }
                catch { return false; }
            }

            string payload = $"{isn}|{data}";
            byte[] bytes = Encoding.UTF8.GetBytes(payload);
            byte[] len = BitConverter.GetBytes((UInt32)bytes.Length);

            try
            {
                await _tcpClient.SendAsync(len, 0, 4);
                await _tcpClient.SendAsync(bytes, 0, bytes.Length);

                byte[] ack = new byte[1]; // 接收回應 (簡單只收一個 byte 代表 OK=1 / NG=0)
                int rc = await _tcpClient.ReceiveAsync(ack, 0, 1);
                return rc == 1 && ack[0] == 1;
            }
            catch
            {
                return false;
            }
        }
        #endregion

        public void Dispose()
        {
            _tcpClient?.Dispose();
        }
    }
}
```

由於我目前把呼叫_soapClient.WTSP_RESULT的方法連同其傳入的參數寫在UploadResultAsync內，但是，實務上我們有三種不同場景的應用，而這三種不同的應用雖然都會將資料上傳至SFIS，裡面攜帶的參數卻不盡相同。我希望在維持SFIS上傳業務邏輯的大方向上，用SOLID原則把裡面的參數裝起來。這樣，我們在Form.cs內呼叫不同場景的WebServiceFunc物件時，可以區分他是給A場景還是B場警。
具體來說，我有以下兩個廠景，各自宣告了對應的WebServiceFunc在Form.cs裡:
```
    public partial class SDK_Log_Capturer : Form
    {
        private AteqStatusMonitor _monitor;
        private readonly ISfisService _f620sfisService;
        private readonly ISfisService _watersfisService;
        public SDK_Log_Capturer(ISfisService sfisService = null)
        {
            InitializeComponent();
            _f620sfisService  = sfisService ?? new WebServiceFunc(); // 場景A
            _watersfisService = sfisService ?? new WebServiceFunc(); // 場景B
        }
     }

        private void F620_UploadSFIS_Click(object sender, EventArgs e) // 場景A用到的上船呼叫
        {
            try
            {
                string isn = txtISNATEQ.Text.Trim();
                string startTime = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss").Trim();
                string pressure = txtPressureATEQ.Text.Trim();
                string leak = txtLeakATEQ.Text.Trim();
                string status = txtStatusATEQ.Text.Trim();
                string ateqData = $"PRES:{pressure}|LEAK:{leak}|STAT:{status}";

                if (!string.IsNullOrEmpty(isn))
                {
                    dgvFIFOATEQ.Rows.Add(isn, startTime, pressure, leak, status);
                    txtISNATEQ.Clear();
                    txtPressureATEQ.Clear();
                    txtLeakATEQ.Clear();
                    txtStatusATEQ.Clear();
                    btn_upload_SFIS.Enabled = false;

                    SfisResult result = _f620sfisService.UploadResult(isn, ateqData);
                    MessageBox.Show(
                        result.IsSuccess
                            ? $"Upload Successful: {result.Response}"
                            : $"Upload Failed: {result.Response}\nError: {result.ErrorMessage}",
                        result.IsSuccess ? "Success" : "Error"
                    );
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Upexpected error: {ex.Message}", "Error");
            }
        }


        private void btn1UploadSFISWater_Click(object sender, EventArgs e) // 場景B用到的上船呼叫
        {
            try
            {
                string isn = txt_loop1ISNWater.Text.Trim();
                string startTime = loop1_STARTTime.Text.Trim();
                string endTime = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss").Trim();
                string tomData = $"startTime:{startTime}|endTime:{endTime}";

                if (!string.IsNullOrEmpty(isn))
                {
                    dataGrid_Water.Rows.Add(isn, "Loop 1", startTime, endTime);
                    txt_loop1ISNWater.Clear();
                    loop1_STARTTime.Clear();
                    btn_loop1UploadSFISWater.Enabled = false;

                    SfisResult result = _watersfisService.UploadResult(isn, tomData);
                    MessageBox.Show(
                        result.IsSuccess
                            ? $"Upload Successful: {result.Response}"
                            : $"Upload Failed: {result.Response}\nError: {result.ErrorMessage}",
                        result.IsSuccess? "Success": "Error"
                    );
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Upexpected error: {ex.Message}", "Error");
            }
        }
```
請根據我提出的需求進行程式碼重構。

[SDK-Log-Capture-Tool.zip](https://github.com/user-attachments/files/23538382/SDK-Log-Capture-Tool.zip)


