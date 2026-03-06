# SOP：Mac mini（16GB）以 OpenClaw + Ollama 建置 `chat.chihhan.org` 多對話 Web UI（Cloudflare Workers + Tunnel）

> 版本基準：OpenClaw `2026.2.24`，cloudflared `2026.2.0`，macOS（Apple Silicon），模型 `ollama/qwen3:8b`  
> 目標：`chat.chihhan.org`（前端）→ `api.chihhan.org`（API）→ Mac mini（Node）→ OpenClaw/Ollama  
> 特性：**多對話（每個對話一個 agent/workspace）**、CORS 完整、cloudflared + Node + caffeinate **常駐**。

---

## 0. 架構與關鍵決策

### 0.1 架構
- 前端：Cloudflare **Workers + Static Assets**  
  - 網域：`https://chat.chihhan.org`
- 後端：Cloudflare **Tunnel** → Mac mini `localhost:3000`
  - 網域：`https://api.chihhan.org`
- 推理：Mac mini **OpenClaw 透過 Ollama**（例：`qwen3:8b`）

### 0.2 關鍵決策與踩坑結論
- **避免 `api.chat.chihhan.org`**：兩層子網域曾遇到「not covered by certificate / no peer certificate」。  
  ✅ 最終採用一層子網域 `api.chihhan.org`（Universal SSL 覆蓋 `*.chihhan.org`）。
- 多對話採 **每個對話一個 `agentId`**（`openclaw agents add` 建隔離 workspace），不依賴 gateway RPC 的 session 方法（你版本 gateway call 不暴露 sessions_send）。
- `openclaw agents add` **預設互動式**，在 Node（launchd）環境會失敗。  
  ✅ 使用 `--non-interactive --workspace ... --model ... --json`。
- LaunchAgent 環境 PATH 不完整會造成：
  - `spawn openclaw ENOENT`
  - `env: node: No such file or directory`（openclaw shebang 依賴 `/usr/bin/env node`）  
  ✅ 透過 `execFile` 補齊 `PATH` + `HOME` + `OPENCLAW_STATE_DIR` 解決。
- 瀏覽器 `Failed to fetch` 常見原因：
  - CORS preflight 未處理：需 `cors` + `app.options(/.*/, cors())`
  - 前端 API 網域寫錯：曾發生 `api.api.chihhan.org`。
- Mac mini 睡眠會中斷 tunnel：  
  ✅ 用 `caffeinate` LaunchAgent（建議 `-imsu`）防 idle sleep。

---

## 1. Cloudflare：前端 `chat.chihhan.org`（Workers Static Assets）

### 1.1 建立 Worker + 綁定 Route
Cloudflare Dashboard → Workers & Pages → Create application → Worker  
建立例如：`chat-ui`（`chat-ui.<account>.workers.dev`）

綁定 Route：
- `chat.chihhan.org/*` → 指向 `chat-ui` Worker

### 1.2 wrangler 專案（Static Assets）
```bash
npm i -g wrangler
wrangler login

mkdir -p ~/cf-chat-ui/public ~/cf-chat-ui/src
cd ~/cf-chat-ui
```

`wrangler.toml`
```toml
name = "chat-ui"
main = "src/worker.js"
compatibility_date = "2026-03-01"

[assets]
directory = "./public"
```

`src/worker.js`
```js
export default {
  async fetch(request, env, ctx) {
    return env.ASSETS.fetch(request);
  }
};
```

部署：
```bash
wrangler deploy
```

---

## 2. Cloudflare：後端 `api.chihhan.org`（Tunnel → localhost:3000）

### 2.1 在 Zero Trust 新版 UI 加 Published application route
Zero Trust → Networks → Connectors → 選 tunnel（`macmini-chat-api`）  
Published application routes → Add route：

- Hostname：`api.chihhan.org`
- Type：HTTP
- URL：`http://localhost:3000`
- Path：`*`

### 2.2 DNS 檢查（必須是橘雲）
Cloudflare DNS Records 需存在：
- `api` → CNAME → `*.cfargotunnel.com` 且 **Proxied（橘雲）**

### 2.3 TLS 驗證（可選但推薦）
```bash
openssl s_client -connect api.chihhan.org:443 -servername api.chihhan.org < /dev/null | head -n 40
```

---

## 3. Mac mini：Node API（Express）+ OpenClaw（多對話）

### 3.1 建立 Node 專案
```bash
mkdir -p ~/macmini-chat-api
cd ~/macmini-chat-api
npm init -y
npm i express cors

node -e "const fs=require('fs'); const p=require('./package.json'); p.type='module'; fs.writeFileSync('package.json', JSON.stringify(p,null,2));"
```

### 3.2 OpenClaw 多對話策略：每個對話一個 agent
列出 agent：
```bash
openclaw agents list
```

手動測試新增 agent：
```bash
openclaw agents add web-demo
openclaw agent --agent web-demo --message "DEMO_OK" --json
```

---

## 4. Node API 參考實作（多對話 + CORS + launchd 環境修正）

> 檔案：`~/macmini-chat-api/server.js`  
> 功能：
> - `POST /v1/conversations`：建立新對話 → 回 `agentId`
> - `POST /v1/chat`：帶 `{agentId,message}` → 回 `reply`
> - `GET /health`：健康檢查
> - 完整 CORS（含 preflight）

```js
import express from "express";
import cors from "cors";
import { execFile } from "node:child_process";
import crypto from "node:crypto";

const app = express();

const corsOptions = {
  origin: ["https://chat.chihhan.org", "https://chat-ui.drchchang.workers.dev"],
  methods: ["GET", "POST", "OPTIONS"],
  allowedHeaders: ["Content-Type"],
  maxAge: 86400,
};

app.use(cors(corsOptions));
app.options(/.*/, cors(corsOptions));
app.use(express.json({ limit: "1mb" }));

app.get("/health", (req, res) => res.json({ ok: true }));

const OPENCLAW_BIN = "/opt/homebrew/bin/openclaw";

// launchd 下需補齊：PATH + HOME + OPENCLAW_STATE_DIR
const FIXED_ENV = {
  ...process.env,
  PATH: [
    "/opt/homebrew/bin",
    "/opt/homebrew/opt/node@22/bin",
    "/usr/local/bin",
    "/usr/bin",
    "/bin",
  ].join(":"),
  HOME: "/Users/chihhan",
  OPENCLAW_STATE_DIR: "/Users/chihhan/.openclaw",
};

function runOpenClaw(args, timeoutMs = 600000) {
  return new Promise((resolve, reject) => {
    execFile(
      OPENCLAW_BIN,
      args,
      { timeout: timeoutMs, env: FIXED_ENV },
      (err, stdout, stderr) => {
        const out = (stdout || "").toString();
        const errOut = (stderr || "").toString();
        if (err) {
          const detail = [
            `exitCode=${err.code ?? "?"}`,
            `signal=${err.signal ?? "?"}`,
            `cmd=${OPENCLAW_BIN} ${args.join(" ")}`,
            out.trim() ? `--- stdout ---\n${out.trim()}` : "",
            errOut.trim() ? `--- stderr ---\n${errOut.trim()}` : "",
            err.message ? `--- err.message ---\n${err.message}` : "",
          ].filter(Boolean).join("\n");
          return reject(new Error(detail.slice(0, 4000)));
        }
        resolve(out);
      }
    );
  });
}

function cleanText(s) {
  const lines = (s || "").split(/\r?\n/);
  const filtered = lines.filter((ln) => {
    const t = ln.trim();
    if (!t) return false;
    if (t.startsWith("🦞 OpenClaw")) return false;
    if (["│", "◇", "◆", "┌", "└", "├", "┬", "┴"].some(ch => t.startsWith(ch))) return false;
    if (t.includes("Usage: openclaw")) return false;
    return true;
  });
  return filtered.join("\n").trim();
}

app.post("/v1/conversations", async (req, res) => {
  const id = crypto.randomUUID().slice(0, 8);
  const agentId = `web-${id}`;
  const workspace = `/Users/chihhan/.openclaw/workspace-${agentId}`;

  try {
    const out = await runOpenClaw(
      ["agents", "add", "--non-interactive", "--workspace", workspace, "--model", "ollama/qwen3:8b", "--json", agentId],
      60000
    );
    res.type("application/json").send(out);
  } catch (e) {
    res.status(500).json({ error: "agents add failed", details: String(e.message || e) });
  }
});

app.post("/v1/chat", async (req, res) => {
  const message = (req.body?.message ?? "").toString().trim();
  const agentId = (req.body?.agentId ?? "").toString().trim();
  if (!agentId) return res.status(400).json({ error: "agentId is required" });
  if (!message) return res.status(400).json({ error: "message is required" });

  try {
    const out = await runOpenClaw(["agent", "--agent", agentId, "--message", message], 600000);
    const reply = cleanText(out);
    res.json({ agentId, reply: reply || out.trim() });
  } catch (e) {
    res.status(500).json({ error: "openclaw failed", details: String(e.message || e), agentId });
  }
});

app.listen(3000, "127.0.0.1", () => {
  console.log("API listening on http://127.0.0.1:3000");
});
```

---

## 5. CORS 驗證（必須成功）
```bash
curl -i -X OPTIONS https://api.chihhan.org/v1/chat   -H "Origin: https://chat.chihhan.org"   -H "Access-Control-Request-Method: POST"   -H "Access-Control-Request-Headers: content-type" | head -n 40
```

---

## 6. 常駐化（LaunchAgents）

### 6.1 cloudflared 常駐
驗證：
```bash
launchctl list | grep cloudflared
ps aux | grep cloudflared | grep -v grep
curl -sk https://api.chihhan.org/health
```

### 6.2 Node 常駐
驗證：
```bash
launchctl list | grep macmini-chat-api.node
lsof -nP -iTCP:3000 -sTCP:LISTEN
```

---

## 7. 防休眠（caffeinate -imsu）
驗證：
```bash
pmset -g assertions | grep -i caffeinate
```

---

## 8. 前端多對話注意事項
- API 必須是 **`https://api.chihhan.org`**（避免 `api.api...`）
- `POST /v1/conversations` 建立新對話
- `POST /v1/chat` 送 `{agentId,message}`

---

## 9. 驗收
- `https://chat.chihhan.org`：可新建/切換多對話並回覆
- `curl -sk https://api.chihhan.org/health` → `{"ok":true}`
- `curl -s -X POST https://api.chihhan.org/v1/conversations` → 回 agent JSON
- `curl -s https://api.chihhan.org/v1/chat ...` → 回 reply

---

最後更新：2026-03-06 07:21:49
