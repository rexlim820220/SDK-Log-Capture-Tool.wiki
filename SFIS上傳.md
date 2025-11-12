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

**立即改用 `HttpClient` 手發 SOAP**，並 **全程使用 `async/await`**：

```csharp
public async Task<bool> UploadResultAsync(string isn, string data)
{
    // 用 HttpClient 發 SOAP
}
```

這樣：
- 不會死結
- 可完全控制請求
- 容易除錯
- 未來維護性高

[GitHub.txt](https://github.com/user-attachments/files/23494666/GitHub.txt)
