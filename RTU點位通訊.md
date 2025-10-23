|嚴重性|程式碼|說明|專案|檔案|行|隱藏項目狀態|
|-----|------|----|----|---|---|---------|
|錯誤|CS8370|在 GetStatusText 中無法使用 '遞迴模式' 功能。請使用語言版本 8.0 或更高的版本。|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\ATEQ\AteqStatusMonitor.cs|73|作用中|
|錯誤|CS8370|在 GetStatusText 中無法使用 'or 樣式' 功能。請使用語言版本 9.0 或更高的版本。|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\ATEQ\AteqStatusMonitor.cs|76|作用中|
|錯誤|CS0246|找不到類型或命名空間名稱 'ModbusClient' (是否遺漏了 using 指示詞或組件參考?)|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\ATEQ\AteqStatusMonitor.cs	8|作用中
|錯誤|CS0246|找不到類型或命名空間名稱 'ModbusClient' (是否遺漏了 using 指示詞或組件參考?)|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\ATEQ\AteqStatusMonitor.cs	12|作用中
|錯誤|CS0103|名稱 'txtPressure' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|198|作用中
|錯誤|CS0103|名稱 'txtLeak' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|199|作用中
|錯誤|CS0103|名稱 'txtTime' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|200|作用中
|錯誤|CS0103|名稱 'lblStatus' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|201|作用中
|錯誤|CS0103|名稱 'lblStatus' 不存在於目前的內容中|SDK-Log-Capture-Tool|D:\SDK-Log-Capture-Tool\Form1.cs|205|作用中

```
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
```