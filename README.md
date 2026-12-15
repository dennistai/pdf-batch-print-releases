# PrintBatch — PDF 批次列印工具

一次列印或合併多個 PDF（出貨單、訂單等）的 Windows 桌面程式。

## 下載

👉 **[前往下載最新版本](https://github.com/dennistai/pdf-batch-print-releases/releases/latest)**

在下載頁的 **Assets** 區塊點選 `PrintBatch_<版本>_x64-setup.exe` 下載。

## 功能

- 拖放或選取多個 PDF，依清單順序**逐檔直接列印**，或**合併後列印**
- **合併輸出 PDF**：依指定順序（拖拉、檔名、日期排序）合併成一個檔案
- 可隨時**停止列印**（一併取消 Windows 列印佇列中本程式的工作），並從未完成的檔案**繼續列印**
- 以顏色顯示每個檔案的列印狀態與目前正在列印的檔案，並有列印紀錄
- 偵測印表機缺紙、卡紙、離線時自動暫停
- 點兩下或按右鍵「PDF 閱讀器」，以預設 PDF 程式預覽檔案
- 不需要安裝 Adobe Reader 也能列印

## 安裝

1. 執行下載的 `PrintBatch_<版本>_x64-setup.exe`。
2. 若出現「**Windows 已保護您的電腦**」（SmartScreen）：按「**其他資訊**」→「**仍要執行**」。
   安裝檔目前沒有數位簽章，因此會出現此提示。
3. 依畫面完成安裝。不需要系統管理員權限；完成頁可勾選建立桌面捷徑。

### 系統需求

- Windows 10 / 11（64 位元）
- 若電腦沒有 Microsoft WebView2，安裝程式會自動安裝（需連網）

### 確認檔案完整性（選用）

每個版本的說明中列有安裝檔的 SHA-256。可在 PowerShell 執行以下指令比對：

```powershell
Get-FileHash .\PrintBatch_0.1.0_x64-setup.exe -Algorithm SHA256
```

## 解除安裝

「設定」→「應用程式」→ 找到 **PrintBatch** → 解除安裝。桌面與開始功能表捷徑會一併移除。

---

作者：Dennis
