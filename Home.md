以下是一份「可直接照做」的 **Lubuntu 上安裝 OpenClaw**、**Cloudflare 設定 bot.chihhan.org 對外連到 OpenClaw UI**、以及 **LINE Bot 串接 OpenClaw** 的完整 Markdown 操作手冊（含指令、檔案範例、驗證方式、常見錯誤排除）。

> 假設：
> - 你的 Lubuntu 主機可對外上網
> - 你有 Cloudflare 管理 `chihhan.org`
> - 你要讓外部使用者用 `https://bot.chihhan.org` 看到 OpenClaw UI
> - LINE Bot 以 Webhook -> OpenClaw Gateway（或你的 webhook server）轉發訊息到 OpenClaw

---

# 0. 系統前置與版本建議

## 0.1 更新系統
```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install curl wget git unzip jq ca-certificates gnupg lsb-release
```

## 0.2 建議：固定時區（若需要）
```bash
sudo timedatectl set-timezone Asia/Taipei
timedatectl
```
## 0.3 Lubuntu 啟用 SSH 遠端連線（OpenSSH Server）設定步驟

### 0.3.1. 安裝 OpenSSH Server

在 Lubuntu 本機開終端機（Terminal）執行：

```bash
sudo apt update
sudo apt install -y openssh-server
```

---

### 0.3.2. 啟動 SSH 服務並設為開機自動啟動

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
```

狀態應看到 `active (running)`。

---

### 0.3.3. 確認 Lubuntu 的 IP 位址（遠端要連的那個）

#### 0.3.3.1 查 IPv4（最常用）
```bash
ip a
```

找到你正在使用的網卡（常見：  
- Wi‑Fi：`wlp...`  
- 有線：`enp...`）  
其下的 `inet x.x.x.x/..` 這個 **IPv4** 就是你要連的 IP。

也可用簡短指令：
```bash
hostname -I
```

> 注意：  
> - `127.0.0.1`（lo）只能本機用，外部連不到。  
> - `virbr0` 這類通常是虛擬化網段，多半不是你要從另一台電腦連的介面。

---

### 0.3.4. 確認 SSH 有在對外監聽 22 Port

```bash
sudo ss -lntp | grep ':22'
```

你希望看到類似：
- `0.0.0.0:22`（代表所有 IPv4 介面都可連）
- 或 `:::22`（代表 IPv6 也可連）

若只看到 `127.0.0.1:22`，代表 sshd 只綁在本機，外部永遠連不到（請見第 7 節）。

---

### 0.3.5. 防火牆（UFW）放行 SSH（若有啟用）

檢查 UFW 狀態：

```bash
sudo ufw status verbose
```

若顯示 `Status: active`，放行 22/tcp：

```bash
sudo ufw allow 22/tcp
sudo ufw reload
```

---

### 0.3.6. 從另一台電腦連線

#### 0.3.6.1 Linux/macOS
```bash
ssh <username>@<Lubuntu_IP>
```

#### 0.3.6.2 Windows（PowerShell）
```powershell
ssh <username>@<Lubuntu_IP>
```

第一次連線會問是否信任主機指紋，輸入 `yes` 後再輸入該使用者的密碼。

---

### 0.3.7. 常見問題排除（超高頻）

#### 0.3.7.1 `Connection timed out`
代表「封包到不了 22 port」：  
常見原因：不同網段/VLAN、Wi‑Fi AP Isolation（用戶端隔離/訪客網）、路由或防火牆阻擋。

**快速檢查：在另一台電腦**
```bash
ping -c 4 <Lubuntu_IP>
nc -vz <Lubuntu_IP> 22
```

- 若 `ping` 也不通：多半是網路層問題（AP isolation、訪客網、不同 VLAN、IP 已變）
- 若 `ping` 通但 `nc` 不通：多半是防火牆或 sshd 未對外監聽

---

#### 0.3.7.2 sshd 只綁在 127.0.0.1（外部連不到）
檢查設定：

```bash
sudo grep -nE '^(ListenAddress|Port)' /etc/ssh/sshd_config
```

若看到 `ListenAddress 127.0.0.1`，請將該行註解掉（前面加 `#`）或改成 `0.0.0.0`，再重啟：

```bash
sudo systemctl restart ssh
```

---

### 0.3.8. （建議）改用金鑰登入並停用密碼登入（更安全）

#### 0.3.8.1 在「遠端那台」產生金鑰（若還沒有）
```bash
ssh-keygen -t ed25519
```

#### 0.3.8.2 把公鑰放到 Lubuntu
```bash
ssh-copy-id <username>@<Lubuntu_IP>
```

#### 0.3.8.3 測試可用金鑰登入後，再停用密碼登入
編輯：

```bash
sudo nano /etc/ssh/sshd_config
```

設定/確認：

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

套用：

```bash
sudo systemctl restart ssh
```

> 警告：請先確認金鑰登入成功，再關閉密碼登入，避免把自己鎖住。

---

### 0.3.9. （可選）外網連回家裡/公司（不建議直接裸開）
若要從外網連線，通常需要：  
- 路由器 Port Forwarding（外部 port → Lubuntu 22）  
- DDNS（若外網 IP 會變）  
- 建議改用 VPN（如 Tailscale/WireGuard）或至少只允許金鑰登入並改 port

---

### 0.3.10. 快速總結（你一定會用到的 3 行）

```bash
sudo apt update && sudo apt install -y openssh-server
sudo systemctl enable --now ssh
hostname -I
```

---

# 1. Lubuntu 安裝 Node.js（建議 LTS）與 OpenClaw

> OpenClaw 常見是 Node 生態。最穩定做法是用 NodeSource 安裝 Node LTS，避免 apt 內建版本過舊。

## 1.1 安裝 Node.js LTS（NodeSource）
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt -y install nodejs
node -v
npm -v
```

## 1.2 建立 npm global 安裝路徑（避免 sudo npm）
```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'

# 加入 PATH
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

which npm
npm prefix -g
```

## 1.3 安裝 OpenClaw
```bash
# Install OpenClaw
npm i -g openclaw

# Meet your lobster
openclaw onboard
```

---

# 2. OpenClaw 基本目錄與設定檔

OpenClaw 典型會用：
- 設定：`~/.openclaw/openclaw.json`（JSON5 容易因逗號/引號出錯，務必小心）
- Workspace：`~/.openclaw/workspace`（或你自訂）

## 2.1 建立目錄
```bash
mkdir -p ~/.openclaw
mkdir -p ~/.openclaw/workspace
```

## 2.2 建立設定檔（範例：多 profile）
> **重點**：JSON5 格式允許註解，但仍很容易因為少逗號、雙引號、或不合法字元而爆掉。  
> 建議每次改完用 `jq` 驗證（若是純 JSON），或至少先用 `openclaw` 啟動測。

範例（請依你實際 API 供應商調整）：

`~/.openclaw/openclaw.json`
```json5
{
  // OpenClaw profiles
  "list": [
    {
      "id": "main",
      "name": "main",
      "workspace": "/home/<YOUR_USER>/.openclaw/workspace",
      "agentDir": "/home/<YOUR_USER>/.openclaw/agents/main/agent",
      "model": "google/gemini-2.5-flash"
    }
  ],

  // UI / Server
  "server": {
    "host": "127.0.0.1",
    "port": 3180
  },

  // CORS / Origins：務必加上你的外部 domain
  "ui": {
    "allowedOrigins": [
      "http://localhost:3180",
      "http://127.0.0.1:3180",
      "https://bot.chihhan.org"
    ]
  }
}
```

把 `<YOUR_USER>` 改成你的 Linux 使用者名稱，例如 `chihhan`。

---

# 3. 啟動 OpenClaw（先用前台確認可跑）

> 先以前台跑，確認 UI 能打開、設定檔可讀、模型 API Key 正常，再做 systemd 常駐。

## 3.1 前台啟動（示例）
```bash
openclaw start --profile main
```

若 OpenClaw 有不同的啟動指令（不同版本可能是 `openclaw ui` / `openclaw server`），請以 `openclaw --help` 為準：
```bash
openclaw --help
```

## 3.2 本機驗證
```bash
curl -I http://127.0.0.1:3180
```

若回應 200/302/HTML 皆表示服務有起來。

---

# 4. 建立 systemd 服務（OpenClaw 常駐、自動重啟）

## 4.1 建立 service 檔
建立：
```bash
sudo nano /etc/systemd/system/openclaw.service
```

貼上（記得改 `<YOUR_USER>`）：
```ini
[Unit]
Description=OpenClaw Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<YOUR_USER>
Environment=PATH=/home/<YOUR_USER>/.npm-global/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
WorkingDirectory=/home/<YOUR_USER>
ExecStart=/home/<YOUR_USER>/.npm-global/bin/openclaw start --profile main
Restart=always
RestartSec=3

# 若你有用到大量檔案/連線，可視需求調整
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

## 4.2 啟用與啟動
```bash
sudo systemctl daemon-reload
sudo systemctl enable openclaw
sudo systemctl restart openclaw
sudo systemctl status openclaw --no-pager -l
```

## 4.3 看 log
```bash
journalctl -u openclaw -f
```

---

# 5. Cloudflare：讓 bot.chihhan.org 對外連到 OpenClaw UI（cloudflared Tunnel）

> 這是最推薦的方式：**不開防火牆入站 port**，由 cloudflared 主動連出去建立 tunnel，外部走 `https://bot.chihhan.org`。

## 5.1 安裝 cloudflared
```bash
# 官方 apt repo（常用做法）
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloudflare-main.gpg
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflared.list

sudo apt update
sudo apt -y install cloudflared
cloudflared --version
```

## 5.2 登入 Cloudflare（授權）
```bash
cloudflared tunnel login
```
它會跳出網址，照指示用瀏覽器登入 Cloudflare 並授權。

## 5.3 建立 Tunnel
```bash
cloudflared tunnel create openclaw-ui
```

會產生一個 Tunnel UUID，並在 `~/.cloudflared/` 建立憑證檔（通常是 `<UUID>.json`）。

## 5.4 建立 Cloudflared 設定檔（Ingress）
建立：
```bash
sudo nano /etc/cloudflared/config.yml
```

內容範例（**把 UUID 與路徑改成你實際檔名**）：
```yaml
tunnel: <TUNNEL-UUID>
credentials-file: /home/<YOUR_USER>/.cloudflared/<TUNNEL-UUID>.json

ingress:
  - hostname: bot.chihhan.org
    service: http://127.0.0.1:3180
  - service: http_status:404
```

> 注意：credentials-file 路徑一定要對；常見錯是用錯使用者 home 或 UUID 不一致。

## 5.5 Cloudflare DNS 綁定（CNAME 到 tunnel）
執行：
```bash
cloudflared tunnel route dns openclaw-ui bot.chihhan.org
```

這會在 Cloudflare DNS 建立對應的記錄（通常是 CNAME 指向 `<UUID>.cfargotunnel.com`）。

## 5.6 把 cloudflared 做成 systemd 服務
```bash
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl restart cloudflared
sudo systemctl status cloudflared --no-pager -l
```

看 log：
```bash
journalctl -u cloudflared -f
```

## 5.7 對外驗證
```bash
curl -I https://bot.chihhan.org
```

如果你看到 200/302，或 HTML content type，表示 UI 已可對外。

---

# 6. OpenClaw UI 的「外部 Domain 正常運作」關鍵檢查點

## 6.1 CORS / Allowed Origins
若你透過瀏覽器開 `https://bot.chihhan.org`，但 API 呼叫被擋，通常是 CORS。

做法：
- 在 `~/.openclaw/openclaw.json` 加入：
  - `https://bot.chihhan.org`
- 重啟服務：
```bash
sudo systemctl restart openclaw
journalctl -u openclaw -n 200 --no-pager
```

## 6.2 Cloudflare Access / Zero Trust（可選）
若你不希望任何人都能打開 UI，可用 Cloudflare Zero Trust / Access 設定身份驗證。
（此為選配，不影響基本串接流程）

---

# 7. LINE Bot 串接 OpenClaw（Webhook → OpenClaw）

這裡給你一個**最穩**的架構：

- 使用者在 LINE 講話
- LINE 平台打你的 Webhook（建議也是走 Cloudflare Tunnel 的 HTTPS）
- Webhook server：
  1) 立刻 `replyMessage("收到，處理中…")`
  2) 後台呼叫 OpenClaw API 取得最終答案
  3) 用 `pushMessage` 把最終答案推回去

---

## 7.1 LINE 官方後台設定（Messaging API）

到 LINE Developers 建立 Provider 與 Channel（Messaging API），取得：
- **Channel secret**
- **Channel access token（long-lived）**

### 必做設定
在 Messaging API 設定頁：
- Webhook：**Enabled**
- Webhook URL：填入你的 webhook HTTPS，例如：  
  `https://line.chihhan.org/line/webhook`
- Auto-reply messages：Disabled（避免 LINE 自動回覆干擾）
- Greeting messages：可關閉或自訂

---

## 7.2 建立 LINE Webhook Server（Node.js 範例）

### 7.2.1 安裝依賴
```bash
mkdir -p ~/line-openclaw-bridge
cd ~/line-openclaw-bridge
npm init -y
npm i express @line/bot-sdk axios
```

### 7.2.2 建立 `index.js`
```js
const express = require("express");
const axios = require("axios");
const line = require("@line/bot-sdk");

const app = express();
app.use(express.json());

const config = {
  channelAccessToken: process.env.LINE_CHANNEL_ACCESS_TOKEN,
  channelSecret: process.env.LINE_CHANNEL_SECRET,
};
const client = new line.Client(config);

// 你 OpenClaw 的內網位置（同機通常 127.0.0.1）
const OPENCLAW_API_BASE = process.env.OPENCLAW_API_BASE || "http://127.0.0.1:3180";

app.post("/line/webhook", line.middleware(config), async (req, res) => {
  res.status(200).end(); // 先回 200，避免 LINE timeout

  for (const event of req.body.events) {
    if (event.type !== "message") continue;
    if (event.message.type !== "text") continue;

    const userText = event.message.text;
    const replyToken = event.replyToken;
    const userId = event.source.userId;

    // 1) 先 reply "收到，處理中…"
    try {
      await client.replyMessage(replyToken, { type: "text", text: "收到，處理中…" });
    } catch (e) {
      console.error("replyMessage failed:", e?.response?.data || e.message);
    }

    // 2) 呼叫 OpenClaw 取得最終答案（請把 /api/chat 改成你實際 OpenClaw API）
    let finalAnswer = "";
    try {
      const r = await axios.post(`${OPENCLAW_API_BASE}/api/chat`, {
        profile: "main",
        userId,
        message: userText,
      }, { timeout: 120000 });

      finalAnswer = r.data?.answer || r.data?.text || JSON.stringify(r.data);
    } catch (e) {
      console.error("OpenClaw request failed:", e?.response?.data || e.message);
      finalAnswer = "抱歉，我這邊呼叫 AI 服務時發生錯誤（可能是額度/金鑰/模型端錯誤）。";
    }

    // 3) push 最終答案
    try {
      await client.pushMessage(userId, { type: "text", text: finalAnswer });
    } catch (e) {
      console.error("pushMessage failed:", e?.response?.data || e.message);
    }
  }
});

app.get("/health", (req, res) => res.status(200).send("OK"));

const port = process.env.PORT || 8080;
app.listen(port, () => console.log(`LINE bridge listening on ${port}`));
```

> **重要**：`OPENCLAW_API_BASE` 與 `/api/chat` 端點請依你實際 OpenClaw 提供的 API 修正。

---

## 7.3 以 systemd 常駐 LINE bridge

### 7.3.1 建立 service
```bash
sudo nano /etc/systemd/system/line-openclaw-bridge.service
```

貼上（改 `<YOUR_USER>` 與 token/secret）：
```ini
[Unit]
Description=LINE OpenClaw Bridge
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<YOUR_USER>
WorkingDirectory=/home/<YOUR_USER>/line-openclaw-bridge
Environment=PORT=8080
Environment=OPENCLAW_API_BASE=http://127.0.0.1:3180
Environment=LINE_CHANNEL_ACCESS_TOKEN=YOUR_LINE_CHANNEL_ACCESS_TOKEN
Environment=LINE_CHANNEL_SECRET=YOUR_LINE_CHANNEL_SECRET
ExecStart=/usr/bin/node /home/<YOUR_USER>/line-openclaw-bridge/index.js
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

啟動：
```bash
sudo systemctl daemon-reload
sudo systemctl enable line-openclaw-bridge
sudo systemctl restart line-openclaw-bridge
sudo systemctl status line-openclaw-bridge --no-pager -l
journalctl -u line-openclaw-bridge -f
```

---

# 8. Cloudflare：替 LINE Webhook 開一個對外網域（建議獨立 hostname）

建議你用：
- UI：`bot.chihhan.org` → OpenClaw UI
- Webhook：`line.chihhan.org` → LINE bridge（`http://127.0.0.1:8080`）

## 8.1 在同一個 tunnel 增加 ingress
編輯：
```bash
sudo nano /etc/cloudflared/config.yml
```

改成：
```yaml
tunnel: <TUNNEL-UUID>
credentials-file: /home/<YOUR_USER>/.cloudflared/<TUNNEL-UUID>.json

ingress:
  - hostname: bot.chihhan.org
    service: http://127.0.0.1:3180

  - hostname: line.chihhan.org
    service: http://127.0.0.1:8080

  - service: http_status:404
```

套用：
```bash
sudo systemctl restart cloudflared
journalctl -u cloudflared -n 200 --no-pager
```

建立 DNS：
```bash
cloudflared tunnel route dns openclaw-ui line.chihhan.org
```

驗證：
```bash
curl -I https://line.chihhan.org/health
```

然後 LINE Developers 後台把 Webhook URL 設為：
- `https://line.chihhan.org/line/webhook`

---

# 9. 整體驗證清單（照順序排錯最快）

## 9.1 OpenClaw 本機
```bash
curl -I http://127.0.0.1:3180
sudo systemctl status openclaw --no-pager -l
journalctl -u openclaw -n 200 --no-pager
```

## 9.2 Cloudflared
```bash
sudo systemctl status cloudflared --no-pager -l
journalctl -u cloudflared -n 200 --no-pager
curl -I https://bot.chihhan.org
```

## 9.3 LINE bridge 本機
```bash
curl -I http://127.0.0.1:8080/health
sudo systemctl status line-openclaw-bridge --no-pager -l
journalctl -u line-openclaw-bridge -n 200 --no-pager
```

## 9.4 LINE Webhook 外部
```bash
curl -I https://line.chihhan.org/health
```

到 LINE Developers 後台：
- Webhook Enabled = On
- Verify webhook = 成功

---

# 10. 常見錯誤與快速修法

## 10.1 `Failed to read config ... JSON5 invalid character`
- 90% 是 openclaw.json 某一行：
  - 少逗號
  - 多了不該有的引號
  - key/value 沒用雙引號（JSON5 有時可，但你那版 parser 可能很嚴格）
- 修法：回到最後一次成功版本，逐段加回去測。

## 10.2 `401 Unauthorized`
常見原因：
- 你打到 OpenClaw Gateway/UI 的 endpoint 需要 token/header
- 或 Cloudflare Access / Zero Trust 擋住
- 或你測的 URL/path 不對（打到另一個 express）

修法：
- 先用 `curl -I http://127.0.0.1:3180` 確認內網 OK
- 再測 `curl -I https://bot.chihhan.org`
- 查 `cloudflared` log 看 ingress 是不是導到正確 service

## 10.3 LINE 回 `billing error` 但 UI 又有答案
典型情境：
- OpenClaw 內部其實成功呼叫了模型（UI 有記錄）
- 但你的 LINE bridge 在回覆時：
  - pushMessage/replyMessage 失敗（token/secret 錯、或你拿錯 userId）
  - 或你把錯誤訊息包成「billing error」回給 LINE

修法：
- 直接看 `journalctl -u line-openclaw-bridge -f`
- 把 OpenClaw API 回傳內容與 LINE API 回傳錯誤印出來（範例已做）

---

# 11. 一鍵重啟

```bash
sudo systemctl restart openclaw
sudo systemctl restart line-openclaw-bridge
sudo systemctl restart cloudflared

sudo systemctl status openclaw --no-pager -l
sudo systemctl status line-openclaw-bridge --no-pager -l
sudo systemctl status cloudflared --no-pager -l
```
