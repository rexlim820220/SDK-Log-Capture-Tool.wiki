```
using System;
using System.Net.Sockets;
using System.Text;
using System.Threading.Tasks;
using System.Configuration;
using System.ServiceModel;                     // 必要 (WCF)
using BorlandSampleService;                    // 上面產生的命名空間

namespace BU18Screw.CoreLogic.Components
{
    /// <summary>
    /// 同時支援 ASMX Web Service 與 TCP Socket 的上傳工具
    /// </summary>
    public class WebServiceFunc : IDisposable
    {
        // ---------- TCP ----------
        private readonly SyncTCPSocket _tcpClient;
        private const string ServerIP   = "192.168.100.20";
        private const int    ServerPort = 5000;

        // ---------- Web Service ----------
        private readonly BorlandSampleServiceSoapClient _soapClient;

        public WebServiceFunc()
        {
            // TCP (timeout 單位：毫秒)
            _tcpClient = new SyncTCPSocket(1000, 1000, 1000);
            try { _tcpClient.Connect(ServerIP, ServerPort); }
            catch { /* 連接失敗沒關係，之後會在 UploadResult 裡再試 */ }

            // Web Service (WCF 客戶端)
            _soapClient = new BorlandSampleServiceSoapClient();
        }

        #region ----- 上傳主方法 -----

        /// <summary>
        /// 上傳 ISN + 資料，先走 Web Service，失敗則走 TCP
        /// </summary>
        public async Task<bool> UploadResultAsync(string isn, string data)
        {
            // 1. 先嘗試 Web Service
            try
            {
                // Borland 範例只有一個方法：EchoString
                // 這裡示範把 isn + data 拼成一個字串送出
                string payload = $"{isn}|{data}";
                string response = await _soapClient.EchoStringAsync(payload);
                // 只要有回傳就視為成功
                return !string.IsNullOrEmpty(response);
            }
            catch (Exception ex)
            {
                // 記錄失敗 (可自行換成 NLog)
                Console.WriteLine($"[WebService] Upload failed: {ex.Message}");
            }

            // 2. Web Service 失敗 → 改走 TCP
            return await UploadViaTcpAsync(isn, data);
        }

        // 同步版（如果 Form 裡不想用 async/await）
        public bool UploadResult(string isn, string data)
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

            // 協議自訂：先傳 4 位元長度，再傳資料 (UTF8)
            string payload = $"{isn}|{data}";
            byte[] bytes = Encoding.UTF8.GetBytes(payload);
            byte[] len   = BitConverter.GetBytes((UInt32)bytes.Length);

            try
            {
                await _tcpClient.SendAsync(len, 0, 4);
                await _tcpClient.SendAsync(bytes, 0, bytes.Length);

                // 接收回應 (簡單只收一個 byte 代表 OK=1 / NG=0)
                byte[] ack = new byte[1];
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
            _soapClient?.CloseAsync().ConfigureAwait(false);
        }
    }

    #region ----- 簡易 SyncTCPSocket (您原本的設計) -----

    /// <summary>
    /// 封裝 System.Net.Sockets.TcpClient，提供 timeout 的同步/非同步 API
    /// </summary>
    public class SyncTCPSocket : IDisposable
    {
        private TcpClient _client;
        private NetworkStream _stream;
        private readonly int _connectTimeoutMs;
        private readonly int _sendTimeoutMs;
        private readonly int _receiveTimeoutMs;

        public bool IsConnected => _client?.Connected ?? false;

        public SyncTCPSocket(int connectTimeoutMs, int sendTimeoutMs, int receiveTimeoutMs)
        {
            _connectTimeoutMs = connectTimeoutMs;
            _sendTimeoutMs    = sendTimeoutMs;
            _receiveTimeoutMs = receiveTimeoutMs;
        }

        public void Connect(string ip, int port)
        {
            _client = new TcpClient();
            var connectTask = _client.ConnectAsync(ip, port);
            if (!connectTask.Wait(_connectTimeoutMs))
                throw new TimeoutException("TCP Connect timeout");
            _stream = _client.GetStream();
            _stream.ReadTimeout  = _receiveTimeoutMs;
            _stream.WriteTimeout = _sendTimeoutMs;
        }

        public async Task SendAsync(byte[] buffer, int offset, int count)
        {
            if (_stream == null) throw new InvalidOperationException("Not connected");
            await _stream.WriteAsync(buffer, offset, count);
        }

        public async Task<int> ReceiveAsync(byte[] buffer, int offset, int count)
        {
            if (_stream == null) throw new InvalidOperationException("Not connected");
            return await _stream.ReadAsync(buffer, offset, count);
        }

        public void Dispose()
        {
            _stream?.Close();
            _client?.Close();
        }
    }

    #endregion
}
```

```
flowchart TD
    A["使用者按下 GUI Upload 按鈕"] --> B{"WebServiceFunc.UploadResultAsync(isn, data)"}
    
    subgraph "Web Service 通道"
        B --> C["產生 SOAP Request"]
        C --> D["HTTP POST 至 SFIS.asmx<br>URL: http://192.168.100.50/SFIS/CollectProductInfo.asmx"]
        D --> E["SFIS Web Server (IIS) 接收"]
        E --> F["執行 CollectProductInfo.asmx 方法"]
        F --> G["回傳 SOAP Response (XML)"]
        G --> H["代理類別解析為 string"]
        H --> I["回傳 true → 上傳成功"]
    end

    subgraph "TCP 備援通道"
        B -- "Web Service 失敗" --> J["TCP Socket 連線 192.168.100.20:5000"]
        J --> K["發送 4 bytes 長度 + UTF8 payload"]
        K --> L["SFIS TCP Server 接收並解析"]
        L --> M["處理資料並儲存"]
        M --> N["回傳 1 byte ACK (1=OK)"]
        N --> O["接收 ACK → 回傳 true"]
    end

    I --> P["GUI 顯示「上傳成功」"]
    O --> P
    J -- "連線失敗" --> Q["GUI 顯示「上傳失敗」"]
    
    style A fill:#4CAF50, color:white
    style P fill:#8BC34A, color:white
    style Q fill:#F44336, color:white
```

---

這樣說好了，我透過Visual Studio 根據原服務的 WSDL 自動生成以下的Web Reference的代理類別 (proxy class):
```
// 
// 原始程式碼已由 Microsoft.VSDesigner 自動產生，版本 4.0.30319.42000。
// 

namespace SDK_Log_Capture_Tool.pty.sfis.n1 {
    using System;
    using System.Web.Services;
    using System.Diagnostics;
    using System.Web.Services.Protocols;
    using System.Xml.Serialization;
    using System.ComponentModel;
    
    
    /// <remarks/>
    [System.CodeDom.Compiler.GeneratedCodeAttribute("System.Web.Services", "4.8.9032.0")]
    [System.Diagnostics.DebuggerStepThroughAttribute()]
    [System.ComponentModel.DesignerCategoryAttribute("code")]
    [System.Web.Services.WebServiceBindingAttribute(Name="SFISTSPWebServiceSoap", Namespace="http://www.pegatroncorp.com/SFISWebService/")]
    public partial class SFISTSPWebService : System.Web.Services.Protocols.SoapHttpClientProtocol {
        
        private System.Threading.SendOrPostCallback GetDatabaseInformationOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_LOGINOUTOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_LOGINOUT_PROGIDOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_CHKROUTEOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_CHKROUTE_AOILOCOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_GETVERSIONOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_RESULTOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_RESULT_MASSDATAOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_GETIMACOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_GETIMAC_TOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_REPAIROperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_REPAIR_LOCOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_DEVIF_MOOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_GETI1394OperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_GETLABELOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_LOADKEYOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_SSD_INPUTDATAOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_INPUTGSDATAOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_ONLINE_REWORK_NOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_SEND_MAILOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_ASSIGN_DEVICEOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_LOADINFOOperationCompleted;
        
        private System.Threading.SendOrPostCallback WTSP_TSP_GET_INPUTDATAOperationCompleted;
        
        private bool useDefaultCredentialsSetExplicitly;
        
        /// <remarks/>
        public SFISTSPWebService() {
            this.Url = global::SDK_Log_Capture_Tool.Properties.Settings.Default.SDK_Log_Capture_Tool_pty_sfis_n1_SFISTSPWebService;
            if ((this.IsLocalFileSystemWebService(this.Url) == true)) {
                this.UseDefaultCredentials = true;
                this.useDefaultCredentialsSetExplicitly = false;
            }
            else {
                this.useDefaultCredentialsSetExplicitly = true;
            }
        }
        
        public new string Url {
            get {
                return base.Url;
            }
            set {
                if ((((this.IsLocalFileSystemWebService(base.Url) == true) 
                            && (this.useDefaultCredentialsSetExplicitly == false)) 
                            && (this.IsLocalFileSystemWebService(value) == false))) {
                    base.UseDefaultCredentials = false;
                }
                base.Url = value;
            }
        }
        
        public new bool UseDefaultCredentials {
            get {
                return base.UseDefaultCredentials;
            }
            set {
                base.UseDefaultCredentials = value;
                this.useDefaultCredentialsSetExplicitly = true;
            }
        }
        
        /// <remarks/>
        public event GetDatabaseInformationCompletedEventHandler GetDatabaseInformationCompleted;
        
        /// <remarks/>
        public event WTSP_LOGINOUTCompletedEventHandler WTSP_LOGINOUTCompleted;
        
        /// <remarks/>
        public event WTSP_LOGINOUT_PROGIDCompletedEventHandler WTSP_LOGINOUT_PROGIDCompleted;
        
        /// <remarks/>
        public event WTSP_CHKROUTECompletedEventHandler WTSP_CHKROUTECompleted;
        
        /// <remarks/>
        public event WTSP_CHKROUTE_AOILOCCompletedEventHandler WTSP_CHKROUTE_AOILOCCompleted;
        
        /// <remarks/>
        public event WTSP_GETVERSIONCompletedEventHandler WTSP_GETVERSIONCompleted;
        
        /// <remarks/>
        public event WTSP_RESULTCompletedEventHandler WTSP_RESULTCompleted;
        
        /// <remarks/>
        public event WTSP_RESULT_MASSDATACompletedEventHandler WTSP_RESULT_MASSDATACompleted;
        
        /// <remarks/>
        public event WTSP_GETIMACCompletedEventHandler WTSP_GETIMACCompleted;
        
        /// <remarks/>
        public event WTSP_GETIMAC_TCompletedEventHandler WTSP_GETIMAC_TCompleted;
        
        /// <remarks/>
        public event WTSP_REPAIRCompletedEventHandler WTSP_REPAIRCompleted;
        
        /// <remarks/>
        public event WTSP_REPAIR_LOCCompletedEventHandler WTSP_REPAIR_LOCCompleted;
        
        /// <remarks/>
        public event WTSP_DEVIF_MOCompletedEventHandler WTSP_DEVIF_MOCompleted;
        
        /// <remarks/>
        public event WTSP_GETI1394CompletedEventHandler WTSP_GETI1394Completed;
        
        /// <remarks/>
        public event WTSP_GETLABELCompletedEventHandler WTSP_GETLABELCompleted;
        
        /// <remarks/>
        public event WTSP_LOADKEYCompletedEventHandler WTSP_LOADKEYCompleted;
        
        /// <remarks/>
        public event WTSP_SSD_INPUTDATACompletedEventHandler WTSP_SSD_INPUTDATACompleted;
        
        /// <remarks/>
        public event WTSP_INPUTGSDATACompletedEventHandler WTSP_INPUTGSDATACompleted;
        
        /// <remarks/>
        public event WTSP_ONLINE_REWORK_NCompletedEventHandler WTSP_ONLINE_REWORK_NCompleted;
        
        /// <remarks/>
        public event WTSP_SEND_MAILCompletedEventHandler WTSP_SEND_MAILCompleted;
        
        /// <remarks/>
        public event WTSP_ASSIGN_DEVICECompletedEventHandler WTSP_ASSIGN_DEVICECompleted;
        
        /// <remarks/>
        public event WTSP_LOADINFOCompletedEventHandler WTSP_LOADINFOCompleted;
        
        /// <remarks/>
        public event WTSP_TSP_GET_INPUTDATACompletedEventHandler WTSP_TSP_GET_INPUTDATACompleted;
        
    ...
#pragma warning restore 1591
```
我要如何將其整合進我原先的`SFIS/WebServiceFunc.cs`內容哩，因為儘管目前後者引用了`SDK_Log_Capture_Tool.pty.sfis.n1`還是毫無作為?