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

https://mermaid.live/view#pako:eNp1lG1P01AUx7_KyfUNxDnaPZZGTcZgMBhssi0arS-67sIWu3b2QZyEZBAfUFGJMhVNIMiDvjFGMYKo8bso7bZv4e0tD6vifbHsNv_f-Z-d_1mnkaQWMeLRhKxOSSVRMyDXLyhATuyKgPZ__GwuvWvV79gL9_d3H8JgPgn5qqyKRSBP2vMNAV2FM2fOQ9-0gC7iQhZrN8oSTpiK5Hd141g3ZSOm1xSpq6wrPiiKhtgtoBnXxP3UzcKkJlZLQIvAQRVo11-1Z58JyBU5p4-axUlnzaU3zaVVyKZjGRjH102sG6SXY2WcKvuJciiXy0Amnc1B6942ZBPJrF_UKzfPFrTz-fEUDyXDqPI9PWxvwM9GOD_LMP4w0-PoeuKqLGPJyGhq0ZSMpDKhUtRj1E-NBoiRg8Bh_1iDrmQy2w3240176YsHGaBIgiDW6k5rbQH-4wP286_2dsPDJig76LCvV6y57cMJ6FVV0TF0XRpNdXuAQQoMOWF-W28u3m2vrVjzm6236_bKYnNuD3RDKyuTHmSIIsljD0MzMfy6-xT2dx-Quz2_aD1YPUKwUhSUf4LMxTNgzS3bTz6fHONfWVsbH-3GCwFR6-ErLp9VpWvYIHuw3tx5BZ0JBRg-zDCMp-1hyo44y7H8vV2fhRAUagbWod3Ysfa24DTkcwkOqmLNWUwPOkLR1GGI1NsN0Y1vf3fLnZiHSlFqlFCt5QYZbWv7nv18mWit25-s9y892lGqHTueKUubg1h8BLrYc-kRb2pjVJ4mcrcBqnMS6EjkpACSlMsQzvmrttc-NDf2ftcXOnP7XX90RKZduXsZdlNxp-3J48LJ9VxNZ72DLTBqMvllMFGWZf5UKB5LhBkfSKqsavxUqWzgTlnmQMb1xYOh2H9lFw5kiVAoGIx4ZMiHJrVyEfHOUHyogrWK6FzRtFNAQEYJV8iwePK1KGrXnEWcIUxVVC6rauUQ01RzsoT4CVHWyc2skvcU7i-LZJ2PJWTQWIurpmIgPkwrIH4a3UR8kIn6OS7Isb1hjmGiHOtDNSJh_BEuGuoNBKNMhAmHojM-dItaMn7nOTmhSIRlo70BduYPT1P1LA