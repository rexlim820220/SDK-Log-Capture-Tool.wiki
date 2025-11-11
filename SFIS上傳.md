我在前人的MSVS專案底下看到了一個Web Reference的服務參考，裡面有一個app.config的xml檔。其中，他已經先行透過「加入服務參考」引用了以下的設定: 
``` <value>http://localhost/ProjectService/CollectProductInfo.asmx</value> ``` 但是，我沒有辦法加入這個服務，因為該服務不存在於我的localhost。 我想要先加一個存在的服務來修改我的程式:
```
http://demo.borland.com/BorlandSampleService/BorlandSampleService.asmx
```
現在，我想要撰寫一個名為WebServiceFunc的類別來為我生成的客戶端代理類別實例化一個TCP socket對asmx伺服器做上傳和SendCommand的動作，你可以告訴我該怎麼做嗎? 首先，我想到的第一步是，這個WebServiceFunc的建構子應該會有如下型式:
``` 
private WebServiceFunc() {  Client = new SyncTCPSocket(1000, 1000, 1000); 
Client.Connect(ConnectionIP); } 
``` 
但下一步我就不知道該做什麼了。
然後，我最終希望可以將這個WebServiceFunc整合進我的Form.cs內，所以可能要麻煩你也實作一個public bool UploadResult(string isn, string data)為這資料的上傳。
(假設Server的IP為192.168.100.20，port為5000)