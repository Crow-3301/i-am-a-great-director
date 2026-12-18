# 我是一个很厉害的导演（AI Film Director Studio Skill）

一個專為 AI 影片製作、MV、漫畫動畫與短片打造的 Agent Skill，核心鐵則是：**粗剪必先呈現 3D 預演畫面（3D Previs First）**，讓 AI 代理全權處理 3D 搭景、運鏡預演、分鏡拆解與看片室同步，你只需要像真正的導演一樣審片與定案。

## 核心特色

- **🎬 粗剪先做 3D 預演（3D Previs First）**：進入粗剪／試剪階段前，優先透過 Crucible MCP（或 Blender）建立 16:9 3D 場景、角色走位與運鏡預演片，確認空間、景別與節奏後才進入精修或付費生成。
- **🎭 嚴格區分角色、動作與攝影**：清楚拆開角色卡（`characters`）、人物動作故事板（`action_beats`）與鏡頭攝影分鏡（`camera_panels`），拒絕複製貼上換標題。
- **🖼️ 16:9 滿版分鏡合版規格**：標準 `3840 × 2160` PNG、每張 5–8 格無邊框鋪滿。
- **🛡️ 事實誠實與付費報價護欄**：3D 預演與試剪絕不偽稱成片；任何雲端付費影片生成前必先免費報價（`quote`）並取得明確授權。
- **📺 代理全權執行，導演只審片**：自動更新只讀看片室與版本快照，保留原話決策紀錄。

## 安裝方式

### 方式一：使用 `npx skills`（推薦）

```bash
npx skills add Crow-3301/i-am-a-great-director
```

### 方式二：手動安裝到 Antigravity / Claude Code / Agent 目錄

將 `skills/i-am-a-great-director` 整個資料夾複製到你的技能目錄：

- **Antigravity 全域技能**：`~/.gemini/config/skills/i-am-a-great-director/`
- **專案層級技能**：`<your-project>/.agents/skills/i-am-a-great-director/`

## 目錄結構

```text
.
├── README.md
├── LICENSE
└── skills/
    └── i-am-a-great-director/
        ├── SKILL.md
        └── references/
            └── 3d-previs-workflow.md
```

## 觸發方式

安裝後，只要在對話中提到以下關鍵詞，AI 代理就會自動啟用此技能：

- 「我是一个很厉害的导演」／「我是一個很厲害的導演」
- 「導演室」／「看片室」
- 「粗剪」／「3D 預演」
- 「故事板動作」／「分鏡攝影」

## 授權條款

MIT License
