<html><head></head><body><p>非常清楚，和碩！你遇到的錯誤分為三大類，我來逐一幫你修正並說明原因：</p>
<hr>
<h2>✅ 一、語言版本錯誤（CS8370）</h2>
<h3>錯誤原因：</h3>
<p>你使用了 C# 9.0 的語法（例如 <code>switch</code> 表達式中的 <code>when</code> 與 <code>or</code> 模式），但你的專案可能設定為 C# 7.3 或更低版本。</p>
<h3>解法 1：升級語言版本（推薦）</h3>
<p>在 <code>.csproj</code> 檔案中加入：</p>
<pre><code class="language-xml">&lt;PropertyGroup&gt;
  &lt;LangVersion&gt;9.0&lt;/LangVersion&gt;
&lt;/PropertyGroup&gt;
</code></pre>
<p>這樣你就可以使用 <code>switch</code> 表達式與模式匹配。</p>
<h3>解法 2：改寫為 C# 7.3 相容語法（立即可用）</h3>
<pre><code class="language-csharp">private string GetStatusText(int code, bool alarm)
{
    if (code == 2 &amp;&amp; !alarm)
        return "PASS";
    if ((code == 2 || code == 3) &amp;&amp; alarm)
        return "FAIL";
    if (code == 1)
        return "RUNNING";
    return "IDLE";
}
</code></pre>
<hr>
<h2>✅ 二、ModbusClient 未找到（CS0246）</h2>
<h3>錯誤原因：</h3>
<p>你尚未安裝 Modbus 套件，或未引用命名空間。</p>
<h3>解法：</h3>
<ol>
<li>安裝 EasyModbusTCP.NET 套件：</li>
</ol>
<pre><code class="language-powershell">Install-Package EasyModbusTCP.NET
</code></pre>
<ol start="2">
<li>在 <code>AteqStatusMonitor.cs</code> 開頭加入：</li>
</ol>
<pre><code class="language-csharp">using EasyModbus;
</code></pre>
<hr>
<h2>✅ 三、UI 控制項不存在（CS0103）</h2>
<h3>錯誤原因：</h3>
<p>你在 <code>Form1.cs</code> 使用了 <code>txtPressure</code>, <code>txtLeak</code>, <code>txtTime</code>, <code>lblStatus</code> 等控制項，但這些尚未在設計畫面中建立。</p>
<h3>解法：</h3>
<p>請在 Visual Studio 的設計工具中，於對應的 TabPage 加入以下控制項並命名：</p>

控制項類型 | 名稱 | 建議用途
-- | -- | --
TextBox | txtPressure | 顯示壓力值
TextBox | txtLeak | 顯示洩漏率
TextBox | txtTime | 顯示測試時間
Label | lblStatus | 顯示 PASS/FAIL 狀態


<blockquote>
<p>若你不想在 UI 中顯示這些欄位，也可以先註解掉相關程式碼。</p>
</blockquote>
<hr>
<h2>✅ Git Commit 建議</h2>
<pre><code>fix: resolve C# version compatibility and missing UI/control references

- Rewrote GetStatusText to support C# 7.3 syntax
- Installed EasyModbusTCP.NET and added using directive
- Created missing UI controls: txtPressure, txtLeak, txtTime, lblStatus
</code></pre>
<hr>
<p>如果你想讓這些 UI 控制項自動綁定到 DataGridView 或匯出成 log，我可以幫你設計一個 <code>ResultLogger</code> 類別來管理資料儲存與格式化。要不要我們下一步來處理這個？</p>
</body></html>