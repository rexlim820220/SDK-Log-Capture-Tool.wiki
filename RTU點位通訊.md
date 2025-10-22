你已經非常接近成功了，和碩！根據你提供的欄位定義，問題可能出在 DataGridView 尚未正確加入這三個欄位，或是你使用了 `DataSource` 綁定導致 `Rows.Add()` 無效。以下是完整的檢查與修正步驟：

---

## ✅ Step 1：確認欄位已加入 `dataGrid_Water.Columns`

在 `Form1.Designer.cs` 或初始化區段中，請確認你有這段程式碼：

```csharp
this.dataGrid_Water.Columns.Add(this.dataGrid_Water_ISN);
this.dataGrid_Water.Columns.Add(this.dataGrid_Water_StartTime);
this.dataGrid_Water.Columns.Add(this.dataGrid_Water_EndTime);
```

並且每個欄位有設定 `Name` 屬性：

```csharp
this.dataGrid_Water_ISN.Name = "ISN";
this.dataGrid_Water_StartTime.Name = "StartTime";
this.dataGrid_Water_EndTime.Name = "EndTime";
```

---

## ✅ Step 2：確認未使用 `DataSource` 綁定

如果你有這段程式碼：

```csharp
dataGrid_Water.DataSource = someDataTable;
```

那麼你就不能用 `dataGrid_Water.Rows.Add(...)`，必須改用：

```csharp
someDataTable.Rows.Add(isn, startTime, endTime);
```

✅ 若你沒有使用 `DataSource`，則 `Rows.Add(...)` 是正確的方式。

---

## ✅ Step 3：正確新增一列資料

以下是你應該使用的程式碼：

```csharp
string isn = txt_loop1ISNWater.Text.Trim();
string startTime = loop1_STARTTime.Text.Trim();
string endTime = loop1_ENDTime.Text.Trim();

if (!string.IsNullOrEmpty(isn))
{
    dataGrid_Water.Rows.Add(isn, startTime, endTime);
}
```

> 注意：這個方法只適用於你手動建立欄位，且未使用 `DataSource` 綁定。

---

## 🧠 額外建議

- ✅ 若你希望欄位順序一致，可在 Designer 中設定 `HeaderText` 與 `DisplayIndex`
- ✅ 若你未來要支援匯出 CSV，可將 `DataGridView` 資料轉成 `DataTable` 再匯出
- ✅ 若你希望避免重複 ISN，可先檢查是否已存在於 `Rows`

---

## ✅ Git Commit 建議

```
fix: enable row insertion into dataGrid_Water with ISN, StartTime, EndTime values

- Verified column definitions and added them to dataGrid_Water
- Ensured no DataSource binding conflicts with Rows.Add()
- Appended new row on ATEQ status read using TextBox values
```

---

[SDK-Log-Capture-Tool.zip](https://github.com/user-attachments/files/23049183/SDK-Log-Capture-Tool.zip)

