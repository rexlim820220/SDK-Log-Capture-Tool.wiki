目前在編譯建置時沒有遇到問題，但一旦程式執行起來，在AteqModbusClient內的建構子內的`_client.Connect()`觸發了以下的錯誤:

```
System.IO.IOException: '通訊埠 'COM3' 不存在。'
```

事實上，我們在單元測試時，也需要考慮沒有接上Modbus的情況。這個封裝介面如果透過Python撰寫，可以用Pytest進行非常好的介面封裝，但我們現在是用C#在撰寫，請你告訴我在SOLID程式風格的架構下，我可以怎麼支援這個模擬的功能?
