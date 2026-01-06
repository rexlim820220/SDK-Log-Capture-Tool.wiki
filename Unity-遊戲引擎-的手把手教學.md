這裡提供使用 Unity 遊戲引擎 的手把手教學，這是目前使用 C# 進行遊戲開發最主流且高效的方式。Visual Studio 與 Unity 深度整合，是編寫 C# 腳本的最佳工具。

## 第一階段：安裝與設定環境

1. 安裝 Visual Studio

前往 Visual Studio 官方網站，下載並安裝 [Visual Studio Community](https://visualstudio.microsoft.com/zh-hant/vs/community/)版本 (個人開發者免費)。
執行安裝程式 (Visual Studio Installer)。
在工作負載選擇介面，勾選**「使用 Unity 進行遊戲開發」** (Game development with Unity)。
確保右側的「安裝詳細資料」中同時勾選了 Visual Studio 各項核心元件。
點擊「安裝」。 

2. 安裝 Unity Hub 和 Unity 編輯器

前往 Unity 官方網站，下載並安裝 [Unity Hub](https://unity.com/cn/download)。
打開 Unity Hub。您可能需要註冊一個免費的 Unity 帳號並登入。
在 Unity Hub 中，前往「Installs」（安裝）標籤。
點擊「Add」（新增），選擇一個最新的長期支援 (LTS) 版本（例如 2022.3 LTS），然後點擊「Next」（下一步）。
在模組選擇介面，請務必確保勾選了您的 Visual Studio 版本對應的工具（例如 "Microsoft Visual Studio Enterprise 2022" 或 "Community 2022"）。這樣可以確保兩者正確連接。
點擊「Install」（安裝）。

3. 設定 Unity 偏好設定

在 Unity Hub 中完成安裝後，開啟 Unity。
在 Unity 編輯器中，前往選單列：Edit -> Preferences (偏好設定)。
在 Preferences 視窗中，選擇 External Tools (外部工具)。
在 External Script Editor (外部腳本編輯器) 下拉選單中，選擇您剛剛安裝的 Visual Studio 版本。這確保了您在 Unity 中雙擊腳本時，會自動在 Visual Studio 中開啟。
第二階段：建立一個簡單的遊戲專案
我們將建立一個簡單的 2D 物件移動專案。

4. 建立新的 Unity 專案

在 Unity Hub 中，點擊右上角的「New Project」（建立新專案）。
選擇一個範本，例如「2D (Core)」。
在右側輸入專案名稱（例如 "MyFirstCsharpGame"）和儲存位置。
點擊「Create Project」（建立專案）。Unity 編輯器將會開啟。

5. 在 Unity 中建立遊戲物件
在 Unity 編輯器介面左側的「Hierarchy」(階層) 視窗中，右鍵點擊，選擇 2D Object -> Sprites -> Square (正方形)。
將新建立的物件命名為 "Player"。
在右側的「Inspector」(檢視器) 視窗中，點擊 Add Component (新增元件)，搜尋並選擇 Rigidbody 2D。這將讓物件受物理影響（重力、碰撞）。
再次點擊 Add Component，搜尋並選擇 Box Collider 2D。這將為物件添加碰撞器。

6. 建立 C# 腳本
在 Unity 編輯器介面下方的「Project」(專案) 視窗中，右鍵點擊 Assets 資料夾，選擇 Create -> C# Script (C#腳本)。
將腳本命名為 PlayerMovement。注意： 確保名稱與類名一致，且不要有空格。
將這個 PlayerMovement 腳本拖曳到「Hierarchy」視窗中的 "Player" 物件上，或者拖曳到「Inspector」視窗中「Player」元件列表的空白處。 

7. 在 Visual Studio 中編寫 C# 程式碼
雙擊「Project」視窗中的 PlayerMovement 腳本。這將自動開啟 Visual Studio。
在 Visual Studio 中，您會看到預設的程式碼結構。
將以下程式碼貼入 PlayerMovement 腳本中，取代原有的內容：

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float speed = 5f; // 設定一個公開變數來控制速度

    // Start 在遊戲開始時呼叫一次
    void Start()
    {
        Debug.Log("遊戲開始！");
    }

    // Update 每幀呼叫一次
    void Update()
    {
        // 取得水平和垂直方向的輸入
        float horizontalInput = Input.GetAxis("Horizontal");
        float verticalInput = Input.GetAxis("Vertical");

        // 計算移動方向向量
        Vector3 movement = new Vector3(horizontalInput, verticalInput, 0f);

        // 將移動應用於物件的位置
        transform.position += movement * speed * Time.deltaTime;
    }
}
```

在 Visual Studio 中，按下 Ctrl + S 儲存檔案。

8. 運行遊戲並測試
切換回 Unity 編輯器。Unity 會自動偵測到腳本的更改並重新編譯。
點擊 Unity 編輯器上方中間的「Play」(播放) 按鈕 (一個小三角形)。
使用鍵盤上的 WASD 鍵或方向鍵，您應該可以看到正方形物件在場景中移動了。
您可以隨時在「Inspector」視窗中更改 Speed 的值（當遊戲正在運行時也可以調整，但更改不會被保存），觀察速度的變化。

<img width="1920" height="2880" alt="image" src="https://github.com/user-attachments/assets/24790dd8-0bcf-4fa7-b00e-bab4f114be86" />



[2025-video-google-chrome-2026-01-06-15-19-09_Z1ABApUm.zip](https://github.com/user-attachments/files/24450729/2025-video-google-chrome-2026-01-06-15-19-09_Z1ABApUm.zip)

