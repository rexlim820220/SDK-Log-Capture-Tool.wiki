非常清楚，和碩！你現在要加入三個功能：UI時間記錄、SFIS上傳時間戳記，以及透過 Modbus RTU 判斷 ATEQ F620 是否正在運作（EOC bit）。我會依照 SOLID 原則持續優化你的架構，並提供具體程式碼與 Git commit。

---

## ✅ 功能 1：ISN 輸入時記錄 STARTTime

### 🔧 Form1.cs
```csharp
private void txtISNWATER_TextChanged(object sender, EventArgs e)
{
    if (!string.IsNullOrWhiteSpace(txtISNWATER.Text))
    {
        STARTTime.Text = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss");
    }
}
```

> 請確認 `STARTTime` 是一個 `TextBox` 控制項，並已在 Designer 中命名。

---

## ✅ 功能 2：按下上傳按鈕時記錄 ENDTime

### 🔧 Form1.cs
```csharp
private void btnUploadSFISWater_Click(object sender, EventArgs e)
{
    ENDTime.Text = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss");

    // 這裡可以加入 SFIS 上傳邏輯
}
```

> 同樣請確認 `ENDTime` 是一個 `TextBox` 控制項。

---

## ✅ 功能 3：判斷 ATEQ 是否正在運作（EOC bit）

### 📦 AteqModbusReader.cs：新增方法
```csharp
public bool IsTestRunning()
{
    const int statusAddress = 0x0030; // 30h
    ushort[] words = _client.ReadInputRegisters(statusAddress, 13); // 讀取13個word

    ushort word4 = words[4]; // 第五個word（index從0開始）
    bool eocBit = (word4 & (1 << 5)) == 0; // bit 5 = 0 表示測試完成

    return !eocBit; // 若 bit5 ≠ 0，表示測試尚未完成
}
```

### 🔧 Form1.cs：使用判斷邏輯
```csharp
private void btnReadStatusATEQ_Click(object sender, EventArgs e)
{
    try
    {
        bool isRunning = _ateqReader.IsTestRunning();
        lblATEQStatus.Text = isRunning ? "測試中…" : "已完成";
    }
    catch (Exception ex)
    {
        lblATEQStatus.Text = $"讀取狀態失敗: {ex.Message}";
    }
}
```

> 請在 UI 中新增 `btnReadStatusATEQ` 按鈕與 `lblATEQStatus` Label。

---

## 🧠 額外建議

- ✅ 將 `STARTTime` 與 `ENDTime` 記錄進 log 或上傳至 SFIS
- ✅ 將 `IsTestRunning()` 包裝成 `Task<bool>` 以支援非同步
- ✅ 若你使用 `EasyModbus`，請確認 `ReadInputRegisters` 的地址與長度正確（word = 2 bytes）

---

## ✅ Git Commit 建議

```
feat: add timestamp tracking and ATEQ EOC status detection

- Record STARTTime when ISN is entered
- Record ENDTime when SFIS upload button is clicked
- Implement IsTestRunning() to check EOC bit via Modbus RTU
- Update UI to reflect ATEQ test status
```
