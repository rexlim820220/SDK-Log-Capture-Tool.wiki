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

```
using System;
using System.Net.Sockets;
using System.Threading.Tasks;

public class SyncTCPSocket : IDisposable
{
    private TcpClient _client;
    private NetworkStream _stream;

    // 省略建構子、Connect、IsConnected、Dispose …（保持不變）

    #region ==== 1. 您原本的 API（byte[]）====

    /// <summary>
    /// 您原本的寫法：byte[] + offset + count
    /// </summary>
    public async Task SendAsync(byte[] buffer, int offset, int count)
    {
        if (_stream == null) throw new InvalidOperationException("Not connected");
        await _stream.WriteAsync(buffer, offset, count).ConfigureAwait(false);
    }

    #endregion

    #region ==== 2. 支援 Socket.SendAsync 的多載（ArraySegment）====

    /// <summary>
    /// 直接呼叫底層 Socket.SendAsync（支援 SocketFlags）
    /// </summary>
    public Task<int> SendAsync(ArraySegment<byte> buffer, SocketFlags socketFlags)
    {
        if (_client?.Client == null) throw new InvalidOperationException("Not connected");

        // Socket.SendAsync 會回傳實際送出的位元組數
        var tcs = new TaskCompletionSource<int>();
        var args = new SocketAsyncEventArgs
        {
            SocketFlags = socketFlags
        };
        args.SetBuffer(buffer.Array, buffer.Offset, buffer.Count);
        args.Completed += (s, e) =>
        {
            if (e.SocketError == SocketError.Success)
                tcs.SetResult(e.BytesTransferred);
            else
                tcs.SetException(new SocketException((int)e.SocketError));
        };

        bool willRaise = _client.Client.SendAsync(args);
        if (!willRaise)   // 同步完成
        {
            if (args.SocketError == SocketError.Success)
                tcs.SetResult(args.BytesTransferred);
            else
                tcs.SetException(new SocketException((int)args.SocketError));
        }

        return tcs.Task;
    }

    #endregion
}
```