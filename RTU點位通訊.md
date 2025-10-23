但是，在`public bool TryGetResult(out AteqTestResult result)`的以下程式碼:

```
        {
            result = null;

            // Step 1: 讀取 Cycle Status
            ushort[] status = _client.ReadHoldingRegisters(40001, 1);
            int cycleStatus = status[0];

            if (cycleStatus != 0) // 0 = Idle
                return false;
```
觸發了以下的錯誤啊:

```
無法將類型 'int[]' 隱含轉換成 'ushort[]'
```