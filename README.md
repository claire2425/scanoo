<p align="center"><img src="docs/icon.png" width="88" alt=""></p>

<h1 align="center">Scanoo</h1>

<p align="center">
裝在手機上的文件掃描器，加上一個私人的 PDF 收納空間「掃描屋」。<br>
檔案、密碼、文字辨識都在你的裝置上完成：不用註冊帳號，也不會上傳到任何伺服器。
</p>

<p align="center"><b>開發中，預計不久後上架</b></p>

<p align="center">現在就能試用：<b><a href="https://app.scanoo.workers.dev">app.scanoo.workers.dev</a></b><br>
不用註冊，打開就能掃描。可以加入手機主畫面，沒有網路也能用。</p>

<div align="center" markdown="1">

**中文** · [English](README.en.md)

</div>

<table align="center">
<tr>
<td align="center"><img src="docs/screenshots/library.png" width="190" alt="掃描屋首頁"><br><sub>掃描屋：自動分類、即將到期</sub></td>
<td align="center"><img src="docs/screenshots/crop.png" width="190" alt="自動找紙張四角"><br><sub>掃描：自動找紙張四角</sub></td>
<td align="center"><img src="docs/screenshots/share.png" width="190" alt="分享時遮蔽個資"><br><sub>分享：自動遮蔽個資</sub></td>
<td align="center"><img src="docs/screenshots/tools.png" width="190" alt="PDF 工具"><br><sub>17 種 PDF 工具，不上傳</sub></td>
</tr>
</table>

## 特色

一般掃描 App 會做的事它都做：自動裁切、連續掃描、色調、輸出 PDF。另外還有幾件市面上少見的功能：

| 功能 | 說明 |
|---|---|
| **有密碼的 PDF 只輸入一次** | 銀行對帳單、保單這類有密碼的檔案，匯入時輸入一次密碼就會被記住，之後打開、搜尋都不用再輸入。 |
| **分享出去自動沒有密碼** | 分享時移除密碼，對方打開不用輸入，文字、連結都還在；你庫裡的原檔保持加密。 |
| **分享前遮蔽個資** | 自動找出身分證字號、手機、Email、地址、帳號、卡號、生日，勾選後塗黑。被遮住的文字是真的被移除，不是蓋一塊黑色而已。 |
| **撫平皺褶（不用 AI）** | 泡水、揉皺的紙：去掉摺痕陰影和水漬，把彎掉的文字行拉直，照片保持原樣。 |
| **17 種 PDF 工具都在手機上完成** | 合併、分割、簽名、頁碼、浮水印、加密、修復、可搜尋 PDF 等，類似 iLovePDF，但檔案不離開手機。 |
| **不上傳、畫質不變的壓縮** | 「無損」模式壓完的每一頁和原檔逐像素相同。要寄信或上傳、有大小限制時，可以選「小檔案」，掃描檔和照片能再壓小很多；壓不小時也會告訴你是照片還是字型佔空間。 |
| **抓出繳費期限、到期日** | 從內容找出「繳費截止」「保險到期」等日期（看得懂民國年），列在「即將到期」，可一鍵加入手機行事曆。 |
| **記住紙本放在哪裡** | 每份文件可以記「書房第二格抽屜」，之後搜尋得到。 |
| **新舊版本比對** | 同一份文件的兩個版本（例如今年和明年的租約）會自動配對，逐句列出改了哪裡。 |
| **全部離線、資料只在你的手機** | 沒有網路也能掃描、搜尋、分享（文字辨識、壓縮等功能第一次使用時，要連網下載需要的元件）。可以開啟「密碼鎖」，所有文件用你的密碼加密保存。 |

## 掃描

<table>
<tr>
<td align="center"><img src="docs/screenshots/crop.png" width="200" alt="拖曳四角微調"><br><sub>自動偵測四角，可拖曳微調</sub></td>
<td align="center"><img src="docs/screenshots/edit.png" width="200" alt="去陰影後"><br><sub>「去陰影」後的結果</sub></td>
<td align="center"><img src="docs/screenshots/tone.png" width="200" alt="色調選擇"><br><sub>8 種色調、亮度、對比</sub></td>
</tr>
</table>

- **自動裁切**：找出紙張四角並校正透視（拍歪也能拉正）；手指壓到紙邊也不會裁歪；一張照片裡有好幾張收據時，會各存成一頁
- **即時相機連拍**：畫面穩定、清楚、而且換了新的一頁才自動拍，連續掃多頁不會重複
- **拍完立即檢查品質**：模糊、太暗、反光、手指入鏡、紙張被切到，會提醒重拍
- **色調**：原色、自動增強、去陰影、灰階、黑白、暖色、冷色、懷舊；可調亮度與對比。「自動增強」保留彩色紙張原本的顏色，「黑白」連明體的細橫線也清楚
- **去陰影**：手和手機的影子、一邊亮一邊暗都能去掉；細小的字、細襯線也維持清楚的黑色，照片和紅色印章保持原本的顏色
- **擦除彩色筆跡**：去掉藍筆、紅筆、螢光筆的痕跡，保留黑色印刷字、鉛筆字和螢光筆底下的字
- **逐頁編輯**：重拍、裁切、旋轉、調整順序、刪除；可用筆、螢光筆、文字標註
- **輸出**：PDF（原始比例、A4、Letter）或 JPG
- **逐項實測**：9 種常見文件（收據、筆記本、彩色表單、螢光筆、中文書頁等）× 8 種色調都逐項驗證過，螢光筆畫過的字也能文字辨識

### 撫平皺褶

<table>
<tr>
<td align="center"><img src="docs/screenshots/flat-before.png" width="300" alt="撫平前"><br><sub>撫平前：摺痕、水漬、文字行彎曲</sub></td>
<td align="center"><img src="docs/screenshots/flat-after.png" width="300" alt="撫平後"><br><sub>撫平後（App 實際輸出）</sub></td>
</tr>
</table>

不需要 AI、不需要網路。在合成的「泡水、揉皺」測試頁上，文字辨識正確率從 82.4% 提高到 99.5%（含照片的頁面 83.1% → 98.4%，照片本身幾乎不變）；原本就平整的頁面不會被改動。

## 掃描屋

<table>
<tr>
<td align="center"><img src="docs/screenshots/library.png" width="200" alt="掃描屋"><br><sub>自動分類、即將到期</sub></td>
<td align="center"><img src="docs/screenshots/detail.png" width="200" alt="文件詳細頁"><br><sub>有密碼的檔案直接打開</sub></td>
<td align="center"><img src="docs/screenshots/library-dark.png" width="200" alt="深色模式"><br><sub>跟著手機自動切換深色</sub></td>
</tr>
</table>

- **自動分類**：帳單收據、銀行理財、稅務、保險、醫療健康、合約法律、學業工作、旅遊票券；可自訂類別，也可以自己建資料夾
- **全文搜尋**：忘了檔名也沒關係，打文件裡的任何字就找得到（掃描檔會在手機上自動辨識繁體中文與英文）。結果會標出在第幾頁、前後寫了什麼，點一下直接打開到那一頁。可以一次打好幾個詞，金額有沒有千分位逗號都找得到（打 1234 也會找到 1,234）
- **即將到期**：抓出繳費期限、到期日，可加入行事曆提醒
- **擋下重複檔案**：同一份檔案再匯入一次會提醒你
- **同名文件先問你**：檔名一樣、內容不同時，可選兩份都保留、用新的取代舊的（類別、備註和自己加的提醒都保留），或不要存入
- **問掃描屋**：用一句話找文件與段落，例如「租約押金多少」，會列出出處與頁碼

## 閱讀與標記

<table>
<tr>
<td align="center"><img src="docs/screenshots/reader.png" width="200" alt="閱讀器"><br><sub>重點、手寫、註記直接留在頁面上</sub></td>
<td align="center"><img src="docs/screenshots/marks.png" width="200" alt="我的標記"><br><sub>所有標記列在一起，一點就跳過去</sub></td>
</tr>
</table>

- **像一般 PDF 閱讀器一樣打開**：一頁頁往下看，兩指或點兩下放大；點頁碼輸入第幾頁就跳過去
- **頁面排列隨你選**：上下捲動、左右捲動，或一次看一整頁、左右滑動翻頁；選好會記住
- **書籤、畫重點、手寫、註記**：手指劃過文字就畫上重點，也能用筆、螢光筆寫字，或在頁面上貼一張註記
- **之後找得到**：畫了重點的文字和註記搜尋得到，「我的標記」一點就跳到那一頁
- **整理頁面時標記跟著走**：用「整理頁面」刪頁、調順序或旋轉後，重點、手寫和註記會跟著原本那一頁移動
- **分享時可以一起帶上**：重點、手寫和註記會畫在分享出去的頁面上

## 分享

<table>
<tr>
<td align="center"><img src="docs/screenshots/share.png" width="200" alt="勾選要遮蔽的個資"><br><sub>勾選要遮蔽的項目</sub></td>
<td align="center"><img src="docs/screenshots/redact.png" width="200" alt="檢視遮蔽範圍"><br><sub>在頁面上確認、手動加框</sub></td>
</tr>
</table>

- **移除密碼**：對方打開不用輸入密碼，文字可以選取、連結都保留
- **遮蔽個資**：可逐項勾選，也能在頁面上拖曳加框；被遮的文字真的被移除，無法用複製或搜尋還原
- **同時壓縮**：分享前順便壓縮，檔案更小、內容不變

## PDF 工具

<table>
<tr>
<td align="center"><img src="docs/screenshots/tools.png" width="220" alt="PDF 工具"><br><sub>17 種工具</sub></td>
<td align="center"><img src="docs/screenshots/sign.png" width="220" alt="簽名與加註"><br><sub>簽名、日期直接放在頁面上</sub></td>
<td align="center"><img src="docs/screenshots/compress.png" width="220" alt="壓縮 PDF"><br><sub>壓縮：1.5 MB → 139 KB</sub></td>
</tr>
</table>

| 類別 | 工具 |
|---|---|
| 整理 | 合併、分割、整理頁面、旋轉 |
| 加上內容 | 簽名與加註、頁碼、浮水印、裁切頁面 |
| 密碼與修復 | 加上密碼（AES-256）、移除密碼、壓縮、修復 PDF |
| 轉換 | 可搜尋 PDF（文字辨識）、擷取文字、PDF 轉圖片、圖片轉 PDF、圖片壓縮、轉檔 |

- 全部在手機上執行，檔案不會上傳
- 頁碼、浮水印、簽名只疊在原頁上，原本的文字仍然可以選取、搜尋
- 每個結果在交給你之前都會先檢查，有問題就停止，原檔不會被改動

## 中文、英文介面

跟著手機的語言自動切換，也可以在「設定」自己選。英文版也看得懂美國的帳單日期和個資格式。

## 你的資料與隱私

- 文件只存在你的裝置上，我們沒有伺服器，看不到你的任何檔案
- 不需要帳號，沒有廣告，沒有追蹤
- 只有你自己分享、匯出，或在「設定」填入自己的 Anthropic 金鑰並使用選用的「用 Claude 整理答案」時，資料才會離開手機
- 詳見[隱私權政策](privacy.md)

## 限制

- 「撫平皺褶」只修正文字行上下的彎曲；立體摺角、破洞、被水暈開的字無法還原
- 文字辨識在手機上執行，手寫字、很小或模糊的字可能辨識不準
- 自動分類與日期擷取依規則判斷，不保證百分之百正確，可隨時手動修改
- 「簽名與加註」是看得到的簽名圖，不是有憑證的數位簽章
- 不提供 PDF 轉 Word／PowerPoint／Excel、PDF/A 與翻譯

---

© 2026 claire2425。保留所有權利。這個頁面只提供產品說明，不包含程式碼；未經許可，請勿重製或散布本頁的文字與圖片。
