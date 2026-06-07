# Hermes + Hostinger 一鍵部署：一個字搞掂七小時

> 如果你用 Hostinger 一鍵部署 Hermes，開到網頁但登入後又彈返出嚟，呢篇係寫俾你嘅。

---

## 一句講曬

**產品俾你 HTTP 連結，但預設鎖死 HTTP。**

改一個字：`COOKIE_SECURE: '1'` → `'0'`

---

## 發生咩事？（自動售賣機比喻）

你買咗部「一鍵出貨」自動售賣機。

- 部機著咗 ✅
- 個幕有字 ✅
- 你投幣 ✅
- 部機收咗錢 ✅
- **但貨唔出 ❌**

你檢查電線、檢查後門、檢查入面條帶，搞咗七個鐘。

最後發現：原來部機有張貼紙寫住「只限 VIP 通道取貨」，但你行緊普通通道。

部機冇出聲、冇亮燈、冇寫「請行 VIP 通道」。

**就係咁簡單。就係咁荒謬。**

---

## 點解要搞七個鐘？

| 如果你識 | 如果你唔識 |
|---------|-----------|
| 10 分鐘改個字 | 由 0 學 Docker、Container、Cookie、Proxy |
| 知道搵邊個 config | 喺幾千行設定裡面抽絲剝繭 |
| 見過 Secure Cookie 陷阱 | 以為自己密碼錯 / 網站壞 / 自己蠢 |

**呢個就叫 Knowledge Gap。**

識嘅人唔會出聲，因為 10 分鐘搞掂。
唔識嘅人唔會出聲，因為兩粒鐘就放棄咗。

中間嘅人——好似我——就捱咗七個鐘。

---

## 解法（三步）

### Step 1：入 VPS Terminal

登入你部 Hostinger VPS，開 terminal。

### Step 2：改一個字

```bash
cd /docker/hermes-workspace-ip6f/
sed -i "s/COOKIE_SECURE: '1'/COOKIE_SECURE: '0'/" docker-compose.yml
```

### Step 3：重啟

```bash
docker compose up -d hermes-workspace
```

然後清 browser cookies，再登入。

**搞掂。**

---

## 固定 Port（防止再變）

如果你發現個 URL 成日變（例如 32775 → 32776），改埋呢度：

```yaml
# docker-compose.yml
ports:
  - "32775:3000"    # 左邊固定，右邊唔好碰
```

---

## 我幫你慳咗咩？

如果你跟到呢篇，你慳咗：
- ❌ 學 Docker（唔使）
- ❌ 學 Container 網絡（唔使）
- ❌ 學 Cookie Secure Flag（唔使）
- ❌ 抽絲剝繭搵 bug（唔使）

**直接改字，飲杯茶，搞掂。**

---

## 如果仲有問題？

- 開 browser → F12 → Console → 影張相
- 或者搵個識 Docker 嘅朋友，俾佢睇呢篇

---

> 寫俾下一個「唔識但唔放棄」嘅人。
> 
> 由一個捱咗七個鐘嘅先行者。
