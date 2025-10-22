<html><head></head><body><p>完美，和碩！你現在要在 <code>btnReadStatusATEQ_Click</code> 事件中，將三個 TextBox 的值新增一列到 <code>dataGrid_Water</code> 中，對應欄位為 ISN、StartTime、EndTime。以下是完整的實作方式：</p>
<hr>
<h2>✅ 程式碼補充：Form1.cs</h2>
<p>請確認你已在設計畫面中建立以下控制項並命名：</p>

控制項類型 | 名稱 | 說明
-- | -- | --
TextBox | txt_loop1ISNWater | 輸入 ISN
TextBox | loop1_STARTTime | 顯示開始時間
TextBox | loop1_ENDTime | 顯示結束時間
DataGridView | dataGrid_Water | 顯示記錄表格


<h3>🔧 btnReadStatusATEQ_Click 事件補充</h3>
<pre><code class="language-csharp">private void btnReadStatusATEQ_Click(object sender, EventArgs e)
{
    try
    {
        bool isRunning = _ateqReader.IsTestRunning();
        lblATEQStatus.Text = isRunning ? "測試中…" : "已完成";

        // 新增一列資料到 dataGrid_Water
        string isn = txt_loop1ISNWater.Text.Trim();
        string startTime = loop1_STARTTime.Text.Trim();
        string endTime = loop1_ENDTime.Text.Trim();

        if (!string.IsNullOrEmpty(isn))
        {
            dataGrid_Water.Rows.Add(isn, startTime, endTime);
        }
    }
    catch (Exception ex)
    {
        lblATEQStatus.Text = $"讀取狀態失敗: {ex.Message}";
    }
}
</code></pre>
<hr>
<h2>🧠 額外建議</h2>
<ul>
<li>✅ 確保 <code>dataGrid_Water</code> 的 <code>Columns</code> 已正確命名為 <code>ISN</code>, <code>StartTime</code>, <code>EndTime</code>，或使用 index 方式新增資料。</li>
<li>✅ 若你使用 <code>DataTable</code> 作為 <code>DataSource</code>，則需先將資料加入 <code>DataTable</code> 再更新 <code>DataGridView</code>。</li>
<li>✅ 可加入防呆機制：避免 ISN 為空、時間格式錯誤等。</li>
</ul>
<hr>
<h2>✅ Git Commit 建議</h2>
<pre><code>feat: append ISN, StartTime, EndTime to dataGrid_Water on ATEQ status read

- Updated btnReadStatusATEQ_Click to insert new row into dataGrid_Water
- Linked txt_loop1ISNWater, loop1_STARTTime, loop1_ENDTime to grid columns
- Ensured EOC status check and UI feedback remain intact
</code></pre>
<hr>
<p>如果你想讓這個 DataGridView 支援匯出 CSV、排序、或自動儲存，我也可以幫你加上。要不要我們下一步來設計 SFIS 上傳格式與資料驗證流程？</p>
</body></html>