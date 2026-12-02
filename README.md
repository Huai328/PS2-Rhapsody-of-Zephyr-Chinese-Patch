# PS2-Rhapsody-of-Zephyr-Chinese-Patch
# PS2《西風狂詩曲》（西風の狂詩曲）繁體中文／簡體中文 雙語完全漢化補丁 v1.0 FINAL

經典戰棋 RPG《創世紀戰外傳：西風狂詩曲》（*The War of Genesis Side Story I: Rhapsody of Zephyr*）PlayStation 2 日版完全中文化補丁，提供**臺灣正體中文（TW）**與**簡體中文（CN）**雙版本差異補丁（`.xdelta`）。

---

## ✨ 漢化亮點與工程特色

* **全文本高品質重譯（告別生硬翻譯腔）**
  * 完整重譯 **10,147 句**主線與支線劇情對白、**300 欄**角色名牌與頭銜、**456 筆**系統訊息，以及 **466 筆（722 欄）**武器、防具、消耗品、魔法與必殺技名稱及說明。
  * 專有名詞保留老玩家熟悉的經典譯名（如西拉諾・伯恩斯坦、西風獵鷹、安塔利亞、梅迪奇、路易、波爾斯、克勞澤等），對白則直接依據日文原意與角色性格重新潤飾，徹底擺脫早期 PC 版(松崗)的韓式生硬翻譯腔。
* **高解析 16×20 抗鋸齒雙語字庫**
  * 重建內嵌於主執行檔的 16×20（16 階灰階）字庫，支援平滑半透明陰影混色，並針對中文閱讀習慣重新設計置中標點與相接刪節號。
* **UI 美術貼圖與開頭序幕全面中文化**
  * 完整重繪超過 **137 張**遊戲內 UI 美術貼圖，涵蓋開頭捲動序幕、狀態畫面角色大名牌、能力屬性欄位、戰鬥指令與近戰圓環、系統設定選單、存檔「是／否」按鈕以及武器道具收集率圖鑑。
  * 標題畫面特別設計古典金屬漸層署名（`kaqhahk`），完美融入原作視覺風格。
* **原盤級無損磁區重建**
  * 嚴格保持光碟磁區結構（LBA）與總容量不變，BGM 與過場動畫 100% 正常運作，完美支援 PCSX2 模擬器與 PS2 實機（OPL / 硬碟 / 光碟）。

---

## 🔐 檔案校驗資訊（SHA-1）

套用補丁前，請先確認您的日版原版光碟映像檔（ISO）符合以下雜湊校驗值：

| 檔案類型 | 檔案名稱 | 精確大小 | SHA-1 雜湊校驗值 |
| :--- | :--- | :--- | :--- |
| **日版原版 ISO** | `SLPS-25324 (v1.02)` | `2,457,632,768 B` | `39C295004D37EA0BCA09993BE29CE87955DB8F06` |
| **繁體中文補丁** | `RoZ_TW_v1.0_FINAL.xdelta` | `6,992,174 B` | `053DE206AAEAA6B2E42F1B945068C6E6B8FB8713` |
| **繁體中文成品** | `RoZ_TW_v1.0_FINAL.iso` | `2,457,632,768 B` | `D3A609C105CB04554528BEDF6363E105F6B73B62` |
| **簡體中文補丁** | `RoZ_CN_v1.0_FINAL.xdelta` | `6,981,285 B` | `D3F5D5FE4466E504E2E8523BD405C84862CF8E3` |
| **簡體中文成品** | `RoZ_CN_v1.0_FINAL.iso` | `2,457,632,768 B` | `EF7B93523B5B01AD3DCF8FD4409ABAD7D0233058` |

---

## 🛠️ 補丁套用教學

1. 下載免費開源工具 **Delta Patcher** 或 **xdeltaUI**。
2. 開啟工具後：
   * **Original file（原始檔案）**：選取您的日版《西風狂詩曲》原版 `.iso` 檔案。
   * **XDelta patch（補丁檔案）**：依需求選取 `RoZ_TW_v1.0_FINAL.xdelta`（繁體版）或 `RoZ_CN_v1.0_FINAL.xdelta`（簡體版）。
3. 點擊 **Apply patch（套用補丁）**，等待數秒完成後即可載入遊玩。

---

## ⚠️ 遊玩與操作注意事項

* **請務必從「New Game（新遊戲）」開始遊玩**：PS2 記憶卡存檔會直接記錄舊版日文隊伍成員名稱，從新遊戲開局即可獲得 100% 完整中文體驗。
* **裝備與飾品穿戴方式（新手提醒）**：進入人物 `Status` 面板選擇「裝備」後，需先在右側 `LIST` 按 **`○` 鍵**選取武器或防具，接著**將游標移至左側的 `EQUIP` 欄位（`WEAPON` / `BULLET` / `OPTION`）並按 `□` 鍵（正方形）**才可完成穿戴，單按 `○` 鍵無法直接裝備。
* 開頭動畫中向大仲馬《基度山恩仇錄》致敬的英文哥德體字卡（*Alexandre Dumas "Monte Christo"*）刻意保留原版藝術字體不作更動。

##  遊玩內容截圖

<img width="824" height="618" alt="Rhapsody of Zephyr, The  First Limited Edition _SLPS-25324_20261202222551" src="https://github.com/user-attachments/assets/9b647bab-f964-40a4-8daf-44d1137cf36a" />
<img width="824" height="618" alt="Rhapsody of Zephyr, The  First Limited Edition _SLPS-25324_20261202222603" src="https://github.com/user-attachments/assets/5e5e9757-9b57-431b-9173-4555653739bb" />
<img width="824" height="618" alt="Rhapsody of Zephyr, The  First Limited Edition _SLPS-25324_20261202222824" src="https://github.com/user-attachments/assets/76629078-1587-4bc8-be30-088bad1effe7" />
<img width="824" height="618" alt="Rhapsody of Zephyr, The  First Limited Edition _SLPS-25324_20261202222801" src="https://github.com/user-attachments/assets/86f6081e-a8ad-4b98-bdf4-94e796088257" />
<img width="824" height="618" alt="Rhapsody of Zephyr, The  First Limited Edition _SLPS-25324_20261202222749" src="https://github.com/user-attachments/assets/f2d45c1f-bfb5-49b1-a3cb-7450e6a40445" />
<img width="824" height="618" alt="Rhapsody of Zephyr, The  First Limited Edition _SLPS-25324_20261202222720" src="https://github.com/user-attachments/assets/78f41e2c-1262-41ff-a613-68e260f1b828" />
<img width="824" height="618" alt="Rhapsody of Zephyr, The  First Limited Edition _SLPS-25324_20261202222643" src="https://github.com/user-attachments/assets/af7ed4b1-2381-4948-ba81-fcc2f8ab97bc" />


---

## 📜 製作與聲明

* **中文化製作／統籌**：`kaqhahk`
* **原作開發／發行**：Softmax / Marvelous Interactive Inc.
* **免責聲明**：本專案僅發布差異補丁檔（`.xdelta`），不包含任何遊戲本體資料，僅供懷舊交流與技術研究使用。
