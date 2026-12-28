# mama-stocker

## 中文

mama-stocker 是一個 LINE bot：把股票名稱或代號傳給它，它回股價、配息方式與預估年利率、下次配息會領多少、五年走勢圖。股票資料來自證交所、櫃買中心與公開資訊觀測站的公開資料，不需要金鑰。只有開通過的 LINE 帳號能用。

這個 repo 本身沒有程式、也不部署，只用 submodule 掛著 router-backend。mama-stocker 的程式在 router-backend 的 `apps/mama_stocker/`，跟其他專案的後端一起跑在同一個服務裡，網址掛在 `/mama-stocker` 底下。程式的結構、本機啟動與測試，請看 router-backend 的 README。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| `router-backend/` | [beethoreven/router-backend](https://github.com/beethoreven/router-backend) | 部署在 Render 的共用後端；mama-stocker 是其中的 `apps/mama_stocker/`，掛在 `/mama-stocker` |
| `mama-stocker-playwright/` | [beethoreven/mama-stocker-playwright](https://github.com/beethoreven/mama-stocker-playwright) | 不部署；從 LINE 的角度測整條路的端對端測試，只在本機執行。規格在 [`spec/SPEC.md`](spec/SPEC.md) |

### 使用方式

**第一次拿到全部程式碼：**
```bash
git clone --recurse-submodules https://github.com/beethoreven/mama-stocker.git
```

**已經 clone 過，只是要把子模組抓齊：**
```bash
git submodule update --init --recursive
```

**更新子模組到它自己 repo 的最新版本：**
```bash
cd router-backend
git pull origin main
cd ..
git add router-backend
git commit -m "Update router-backend submodule pointer"
```

最後的 `git add` 與 `git commit` 不能省略。這個 repo 記的是「router-backend 停在哪一個 commit」，沒有 commit 這個指標的話，別人 clone 下來抓到的還是舊版本。

### 上線 SOP

這個 bot 要 LINE 與 router-backend 兩邊互相填對方的資料才會動：LINE 的兩個憑證要填進 router-backend 的環境變數，router-backend 的網址要填回 LINE 的 Webhook URL。所以步驟寫在這裡，不拆到兩邊。

LINE 後台的選項位置常常改版，對不上時以畫面為準。

#### 1. 準備資料庫

準備一個 PostgreSQL 資料庫（例如 [Neon](https://neon.tech/) 的免費方案），記下它的連線字串。資料表會在服務第一次連線時自動建立，不用手動建。

這個資料庫只能給 mama-stocker 用，不能跟 router-backend 裡的其他專案共用同一個。

#### 2. 建立 LINE 官方帳號並啟用 Messaging API

1. 到 [LINE Official Account Manager](https://manager.line.biz/)，用 LINE Business ID 登入，建立一個官方帳號。
2. 進這個帳號的「設定」→「Messaging API」→ 啟用。過程中要選一個 Provider，沒有就新建一個。
3. 用同一個帳號登入 [LINE Developers Console](https://developers.line.biz/console/)，剛才的 Provider 底下會出現這個 channel。

#### 3. 取得 LINE 的兩個憑證

在 LINE Developers Console 進入這個 channel：

1. **Basic settings** 分頁 → 複製 **Channel secret**。
2. **Messaging API** 分頁最下面 → **Channel access token (long-lived)** 按 **Issue**，複製產生的 token。

#### 4. 在 router-backend 設定環境變數並部署

部署 router-backend 的做法見它的 README。mama-stocker 需要的環境變數如下，在 Render 的服務頁面 →「Environment」裡新增。值不要加引號。

| 變數 | 必填 | 說明 |
|---|---|---|
| `MAMA_STOCKER__LINE_CHANNEL_SECRET` | 是 | 步驟 3 的 Channel secret，用來驗證收到的訊息真的來自 LINE |
| `MAMA_STOCKER__LINE_CHANNEL_ACCESS_TOKEN` | 是 | 步驟 3 的 Channel access token，用來回覆訊息 |
| `MAMA_STOCKER__DATABASE_URL` | 是 | 步驟 1 的連線字串。沒設的話查不到使用者名單，所有人都會被當成沒有權限 |
| `MAMA_STOCKER__DRY_RUN_KEY` | 否 | 試跑工具專用的鑰匙：至少 32 個字，不能跟 Channel secret 相同。沒設就不能試跑，不影響 bot |
| `MAMA_STOCKER__LINE_TIMEOUT_SECONDS` | 否 | 呼叫 LINE 的逾時秒數，預設 5 |
| `MAMA_STOCKER__DB_TIMEOUT_SECONDS` | 否 | 每一句 SQL 的逾時秒數，預設 4 |
| `MAMA_STOCKER__AUTH_CACHE_TTL_SECONDS` | 否 | 使用者名單的快取秒數，預設 60 |

前兩個憑證缺任何一個，bot 會整個停用，Webhook 回 503。

存檔後 Render 會重新部署。部署完成後記下服務的網址，下一步要用。

#### 5. 把 Webhook URL 填回 LINE

在 LINE Developers Console 的 **Messaging API** 分頁：

1. **Webhook URL** 按 **Edit**，填 `https://<router-backend 的網址>/mama-stocker/line/webhook`，按 **Update**。
2. 按 **Verify**，要顯示 **Success**。顯示失敗時，先確認步驟 4 已經部署完成、兩個憑證都填對。
3. 打開 **Use webhook**。

#### 6. 關掉 LINE 的自動回應

在 LINE Official Account Manager 的「回應設定」裡，把「自動回應訊息」關掉。不關的話，每一則訊息除了 bot 的回覆，還會多一句罐頭訊息。

「加入好友的歡迎訊息」可以留著。要用的話，內容建議跟 bot 的格式說明一致（`router-backend/apps/mama_stocker/line_utils/commands.py` 的 `USAGE`）。

#### 7.（選用）讓 bot 可以加入群組

只打算私訊使用的話，跳過這一步。

要在群組裡用：LINE Developers Console → **Messaging API** 分頁 → 打開 **Allow bot to join group chats**（預設是關的）。在群組裡要先 @bot，它才會回。

#### 8. 開通第一個使用者

誰能用記在資料庫的 `users` 表，沒有管理介面，用 SQL 管。

1. 用 **Messaging API** 分頁的 QR code 加 bot 好友。
2. 私訊 bot 傳 `我的ID`，它會回你的 userId（`U` 開頭的一串）。這一步任何人都能做。
3. 在資料庫執行（用資料庫服務提供的 SQL 編輯器即可）：

   ```sql
   INSERT INTO users (name, line_user_id) VALUES ('<名字>', '<步驟 2 拿到的 userId>');
   ```

4. 最慢一分鐘後生效。

這個 userId 不是自己設定、給人加好友用的那個 LINE ID；而且每個 Provider 各有一套，同一個人在別的官方帳號底下是另一串，不能從別的專案抄過來。

#### 9. 確認

私訊 bot 傳 `台積電`，應該回股價；再傳 `台積電 走勢`，應該回一張走勢圖。

沒有回應時，照這個順序查：

| 現象 | 原因 |
|---|---|
| 回「這個帳號沒有使用權限。」 | 還沒做步驟 8，或 userId 填錯。都沒錯的話，是當天重讀名單的次數用完了：不在名單上的人一天合計只會讓 bot 重讀 20 次。請一個已開通的人傳句話給 bot，或等到隔天 |
| 完全沒回，Webhook 的 Verify 也失敗 | Webhook URL 填錯，或 Channel secret 填錯 |
| Verify 成功但訊息沒回 | **Use webhook** 沒開，或 Channel access token 填錯 |
| 群組裡沒回 | 沒有 @bot；電腦版 LINE 的 @ 選單不列官方帳號，電腦上請用私訊 |

---

## English

mama-stocker is a LINE bot: send it a stock name or code and it replies with the price, the dividend schedule and estimated annual yield, how much the next dividend will pay, or a five-year price chart. The stock data comes from public data published by the Taiwan Stock Exchange, the Taipei Exchange and the Market Observation Post System, so no API key is needed. Only LINE accounts that have been enabled can use it.

This repo holds no code and is not deployed; it only carries router-backend as a submodule. The mama-stocker code lives in `apps/mama_stocker/` inside router-backend, runs in the same service as the backends of other projects, and is mounted under `/mama-stocker`. For the code layout, running it locally and the tests, see the router-backend README.

### Subsystems

| Subsystem | Repo | Deployment / output |
|---|---|---|
| `router-backend/` | [beethoreven/router-backend](https://github.com/beethoreven/router-backend) | Shared backend deployed on Render; mama-stocker is its `apps/mama_stocker/`, mounted at `/mama-stocker` |
| `mama-stocker-playwright/` | [beethoreven/mama-stocker-playwright](https://github.com/beethoreven/mama-stocker-playwright) | Not deployed; end-to-end tests from the LINE side, run locally only. The spec is in [`spec/SPEC.md`](spec/SPEC.md) |

### Usage

**Getting all the code for the first time:**
```bash
git clone --recurse-submodules https://github.com/beethoreven/mama-stocker.git
```

**Already cloned, and only need to fetch the submodule:**
```bash
git submodule update --init --recursive
```

**Updating the submodule to the latest version of its own repo:**
```bash
cd router-backend
git pull origin main
cd ..
git add router-backend
git commit -m "Update router-backend submodule pointer"
```

The final `git add` and `git commit` cannot be skipped. This repo records which commit router-backend is pinned to; without committing that pointer, anyone who clones still gets the old version.

### Setup Guide

The bot only works once LINE and router-backend each hold the other's details: LINE's two credentials go into router-backend's environment variables, and router-backend's URL goes back into LINE's Webhook URL. That is why the steps are written here instead of being split between the two.

The LINE consoles change their layout often; when a location doesn't match, trust the screen.

#### 1. Prepare the database

Prepare a PostgreSQL database (for example the free plan of [Neon](https://neon.tech/)) and note its connection string. The tables are created automatically the first time the service connects; nothing has to be created by hand.

This database must be used by mama-stocker only. It cannot be shared with the other projects in router-backend.

#### 2. Create a LINE Official Account and enable the Messaging API

1. Go to [LINE Official Account Manager](https://manager.line.biz/), sign in with a LINE Business ID, and create an official account.
2. Open the account's Settings → Messaging API → enable it. You will be asked to choose a Provider; create one if you have none.
3. Sign in to the [LINE Developers Console](https://developers.line.biz/console/) with the same account. The channel appears under that Provider.

#### 3. Get the two LINE credentials

Open the channel in the LINE Developers Console:

1. **Basic settings** tab → copy the **Channel secret**.
2. Bottom of the **Messaging API** tab → press **Issue** under **Channel access token (long-lived)** and copy the token.

#### 4. Set the environment variables in router-backend and deploy

How to deploy router-backend is covered in its README. mama-stocker needs the environment variables below; add them on the Render service page under "Environment". Do not wrap the values in quotes.

| Variable | Required | Description |
|---|---|---|
| `MAMA_STOCKER__LINE_CHANNEL_SECRET` | Yes | The Channel secret from step 3; verifies that incoming messages really come from LINE |
| `MAMA_STOCKER__LINE_CHANNEL_ACCESS_TOKEN` | Yes | The Channel access token from step 3; used to reply to messages |
| `MAMA_STOCKER__DATABASE_URL` | Yes | The connection string from step 1. Without it the user list cannot be read and everyone is treated as not permitted |
| `MAMA_STOCKER__DRY_RUN_KEY` | No | A key used only by the dry-run tool: at least 32 characters, and different from the Channel secret. Without it dry runs are off; the bot is unaffected |
| `MAMA_STOCKER__LINE_TIMEOUT_SECONDS` | No | Timeout in seconds for calls to LINE; default 5 |
| `MAMA_STOCKER__DB_TIMEOUT_SECONDS` | No | Timeout in seconds for each SQL statement; default 4 |
| `MAMA_STOCKER__AUTH_CACHE_TTL_SECONDS` | No | How many seconds the user list is cached; default 60 |

If either of the first two credentials is missing, the whole bot is disabled and the webhook returns 503.

Render redeploys after you save. Once the deployment finishes, note the service URL; the next step needs it.

#### 5. Put the Webhook URL back into LINE

On the **Messaging API** tab of the LINE Developers Console:

1. Press **Edit** next to **Webhook URL**, enter `https://<router-backend URL>/mama-stocker/line/webhook`, and press **Update**.
2. Press **Verify**; it must show **Success**. If it fails, first check that step 4 has finished deploying and that both credentials are correct.
3. Turn on **Use webhook**.

#### 6. Turn off LINE's auto-reply

In LINE Official Account Manager, under "Response settings", turn off "Auto-reply messages". If it stays on, every message gets a canned reply in addition to the bot's own.

The "Greeting message" for new friends can stay. If you use it, keep its text consistent with the bot's usage text (`USAGE` in `router-backend/apps/mama_stocker/line_utils/commands.py`).

#### 7. (Optional) Let the bot join group chats

Skip this step if the bot will only be used in one-on-one chats.

To use it in a group: LINE Developers Console → **Messaging API** tab → turn on **Allow bot to join group chats** (off by default). In a group the bot only replies when it is @mentioned.

#### 8. Enable the first user

Who may use the bot is recorded in the `users` table. There is no admin interface; it is managed with SQL.

1. Add the bot as a friend with the QR code on the **Messaging API** tab.
2. Send the bot `我的ID` in a one-on-one chat. It replies with your userId (a string starting with `U`). Anyone can do this step.
3. Run this in the database (the SQL editor offered by the database service is enough):

   ```sql
   INSERT INTO users (name, line_user_id) VALUES ('<name>', '<userId from step 2>');
   ```

4. It takes effect within one minute.

This userId is not the LINE ID a person sets for others to add them as a friend. It is also different for every Provider: the same person has another userId under a different official account, so it cannot be copied from another project.

#### 9. Check

Send the bot `台積電` in a one-on-one chat; it should reply with the price. Then send `台積電 走勢`; it should reply with a price chart.

If there is no reply, check in this order:

| Symptom | Cause |
|---|---|
| It replies "這個帳號沒有使用權限。" | Step 8 hasn't been done, or the userId is wrong. If both are right, the day's re-reads of the user list are used up: people who aren't on it can make the bot re-read it only 20 times a day in total. Have someone who is already enabled message the bot, or wait until the next day |
| No reply at all, and the webhook's Verify also fails | The Webhook URL is wrong, or the Channel secret is wrong |
| Verify succeeds but messages get no reply | **Use webhook** is off, or the Channel access token is wrong |
| No reply in a group | The bot wasn't @mentioned; the desktop LINE @ menu doesn't list official accounts, so use a one-on-one chat on a computer |
