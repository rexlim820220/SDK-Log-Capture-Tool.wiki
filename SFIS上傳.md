目前，WebServiceFunc的實作已經告一段落，並且進入了測試的階段。但當我試圖將資料上拋給SFIS，就會觸發以下的錯誤:

```
System.Web.Services.Protocols.SoapException: 'Server was unable to process request. ---> Object reference not set to an instance of an object.'
```

其詳細的error log為:

```
System.Web.Services.Protocols.SoapException
  HResult=0x80131501
  Message=Server was unable to process request. ---> Object reference not set to an instance of an object.
  Source=System.Web.Services
  StackTrace: 
   於 System.Web.Services.Protocols.SoapHttpClientProtocol.ReadResponse(SoapClientMessage message, WebResponse response, Stream responseStream, Boolean asyncCall)
   於 System.Web.Services.Protocols.SoapHttpClientProtocol.Invoke(String methodName, Object[] parameters)
   於 SDK_Log_Capture_Tool.pty.sfis.n1.SFISTSPWebService.WTSP_RESULT(String programId, String programPassword, String ISN, String error, String device, String TSP, String data, Int32 status, String CPKFlag) 在 D:\SDK-Log-Capture-Tool\Web References\pty.sfis.n1\Reference.cs:行 428 中
   於 SDK_Log_Capture_Tool.SFIS.WebServiceFunc.<>c__DisplayClass7_0.<UploadResultAsync>b__0() 在 D:\SDK-Log-Capture-Tool\SFIS\WebServiceFunc.cs:行 45 中
   於 System.Threading.Tasks.Task`1.InnerInvoke()
   於 System.Threading.Tasks.Task.Execute()
```

我要如何修正該error?

[SDK-Log-Capture-Tool.zip](https://github.com/user-attachments/files/23493741/SDK-Log-Capture-Tool.zip)

