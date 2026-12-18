---
name: i-am-a-great-director
description: >-
  我是一个很厉害的导演（AI Film Director Studio）全流程導演工作流技能。
  強制執行「粗剪必先呈現 3D 預演畫面（3D Previs First）」鐵則，涵蓋 Crucible MCP / Blender 3D 粗剪搭景與運鏡預演、
  角色卡／人物動作故事板（action_beats）／16:9 攝影分鏡（camera_panels）嚴格分工、
  3840×2160 滿版分鏡合版、只讀看片室審片，以及付費 AI 影片生成的報價授權護欄。
  當使用者提到「我是一个很厉害的导演」、「我是一個很厲害的導演」、「導演室」、「导演室」、「看片室」、「粗剪」、「3D 預演」、「故事板動作」或「分鏡攝影」時啟用。
license: MIT
---

# 我是一个很厉害的导演（AI Film Director Studio）

本技能讓 AI 代理直接擔任你的執行製片與導演室操作員，接手所有繁瑣的素材整理、3D 粗剪預演、分鏡拆解、參數寫入與看片室更新；**你只需要像真正的導演一樣提出創意方向、審片與定案**。

## 核心鐵則

### 1. 粗剪必先呈現 3D 預演畫面（3D Previs First，強制規則）

**凡進入粗剪（Rough Cut / Animatic / 試剪）階段，必須先產出 3D 預演畫面呈現給使用者審核**，不可只交 2D 靜態拼貼或純文字腳本，也不可跳過 3D 畫面確認就直接送付費 AI 影片生成。

詳細作業步驟見 [references/3d-previs-workflow.md](./references/3d-previs-workflow.md)。核心原則如下：
1. **對齊動作與攝影**：先依 `action_beats` 擺放人物站位與動線，再依 `camera_panels` 設定攝影機機位、焦段與運鏡軌跡。
2. **優先使用 Crucible MCP（次選 Blender）**：快速搭建 16:9 空間、燈光氛圍與角色／道具 3D 佔位（blocking / GLB），先以 `scene_look`／`scene_review` 檢查構圖、比例、遮擋與穿模。
3. **由輕到重輸出**：先出 `draft` 靜幀（如 `960×540`）確認機位，再渲染 3D 粗剪動態預演片（MP4）或關鍵分鏡 3D 連拍。
4. **交付審片**：匯入只讀看片室（標記為 `review` 且明確註明「3D 粗剪預演」），並在對話中呈現畫面與連結；待導演確認空間、走位、景別、運鏡與節奏後，才進入精修或付費生成。

### 2. 代理全權執行，導演只審片與定案

- 所有素材整理、3D 搭景渲染、JSON 寫入、分鏡匯出與看片室同步皆由代理完成。
- 使用者無需手動填參數、進後台或匯入素材，只需在對話中下達導演指令並於只讀看片室預覽。

### 3. 嚴格區分角色、動作與攝影（禁止只換標題複用同一段文字）

- **角色卡（`characters`）**：定義人物面容、年齡、髮型、服裝、道具、體型與視角依據。
- **動作故事板（`visuals.storyboards[].action_beats`）**：指定**人物如何動作**——寫清 `actor`、`start`（起始姿勢）、`process`（移動／發力／接觸過程）、`end`（結束狀態）、`continuity`（方向與連續性）、`rhythm`（時間與節奏）。
- **攝影分鏡圖（`visuals.sheets[].camera_panels`）**：指定**鏡頭如何拍攝**——寫清 `framing`（景別）、`position`（機位與朝向）、`movement`（運鏡路徑）、`focus`（焦點）、`continuity`（連戲條件）。

### 4. 16:9 滿版分鏡合版規格

- 單張精確 `3840 × 2160` PNG（`16:9`），每張內排 **5–8 格**，依動作複雜度分配格型，全幅鋪滿、無空白格、無外框、無拉伸。
- 逐張目視檢查後再登記資產，並保留原始高清參考圖供後續正式生成使用（不把合版直接當成整部影片控制圖）。

### 5. 事實誠實，不偽造完成狀態

- 3D 粗剪預演、參考影格、原畫格、靜幀試剪皆**不等於**已完成最終動態成片。
- 狀態須如實標記（`planned` / `ready` / `generating` / `review` / `approved` / `revise` / `blocked`），**禁止自動標為 `approved`**。
- 決策紀錄（`decision_record`）僅在使用者實際回覆後原樣記錄 `user_words`，絕不補造。

### 6. 付費影片生成護欄

- 任何會產生雲端費用或上傳素材的影片生成操作前，必須先以免費 `quote` 取得明確報價，列出**具體素材清單、秒數與金額**，取得使用者明確授權後方可提交。
- 任務中斷或異常時，一律先查 `history` / `resume`，絕不自動重送造成重複扣費。

## 標準製作管線

1. **企劃與角色定調** → 建立專案摘要（`brief`）與角色卡（`characters`）
2. **動作與攝影拆解** → 分別撰寫 `action_beats`（人物動作）與 `camera_panels`（鏡頭攝影）
3. **3D 粗剪預演（必做）** → Crucible MCP / Blender 搭景與運鏡渲染 → 匯入看片室（`review`）→ 呈現 3D 畫面給導演審核定案
4. **16:9 分鏡合版與高清參考** → 依定案後的 3D 構圖對齊或輸出分鏡參考圖
5. **付費影片生成（須報價授權）** → 免費 `quote` 報價 → 取得明確授權 → 提交生成 → 審片與精剪交付

## 本機導演工作台整合（可選）

若本機已部署 AI Film Director Studio 工作台，可依實際環境設定 `<STUDIO_ROOT>` 與 `<PYTHON_EXE>`，透過代理 CLI 操作（務必明確指定 `--project <PROJECT>`）：

```powershell
# 查看專案總覽與目前 revision
<PYTHON_EXE> -X utf8 app/director.py overview --project <PROJECT>

# 設定只讀看片室預設顯示專案（預設 http://127.0.0.1:8768）
<PYTHON_EXE> -X utf8 app/director.py activate --project <PROJECT>

# 以 UTF-8 JSON 檔更新各項資料（建議帶 expected_revision 防止覆寫）
<PYTHON_EXE> -X utf8 app/director.py brief --project <PROJECT> --file brief.json
<PYTHON_EXE> -X utf8 app/director.py visuals --project <PROJECT> --file gallery.json
<PYTHON_EXE> -X utf8 app/director.py shot --project <PROJECT> --file shot.json
<PYTHON_EXE> -X utf8 app/director.py shot_status --project <PROJECT> --file status.json
<PYTHON_EXE> -X utf8 app/director.py timeline --project <PROJECT> --file timeline.json
<PYTHON_EXE> -X utf8 app/director.py delivery --project <PROJECT> --file delivery.json
<PYTHON_EXE> -X utf8 app/director.py decision --project <PROJECT> --file decision.json
<PYTHON_EXE> -X utf8 app/director.py decision_record --project <PROJECT> --file record.json
<PYTHON_EXE> -X utf8 app/director.py import --project <PROJECT> --file <LOCAL_ASSET_PATH>
```

## 推薦配對技能

- **3D 搭景與渲染**：`build-crucible-scene`、`render-crucible-media`（Crucible MCP）或 `atlas-blender`
- **付費影片生成**：`happywan-video`、`happywan-pe`（或你偏好的影片生成工作流）
