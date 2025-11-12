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
