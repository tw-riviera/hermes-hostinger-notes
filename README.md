# Hermes + Hostinger 一鍵部署：避坑指南

> 由一個捱咗七個鐘嘅先行者寫俾下一個「唔識但唔放棄」嘅你。

---

## 一句講曬

**Hostinger 俾你 HTTP 連結，但 Hermes 預設鎖死 HTTP。**

登入後彈返出嚟？改一個字：`COOKIE_SECURE: '1'` → `'0'`

---

## 快速解法（三步）

```bash
# 1. 入 VPS
cd /docker/hermes-workspace-ip6f/

# 2. 改一個字
sed -i "s/COOKIE_SECURE: '1'/COOKIE_SECURE: '0'/" docker-compose.yml

# 3. 重啟
docker compose up -d hermes-workspace
```

清 browser cookies，再登入。**搞掂。**

---

## 固定 Port（防止 URL 又變）

```yaml
# docker-compose.yml
ports:
  - "32775:3000"    # 左邊固定，右邊唔好碰
```

---

## 完整內容

| 文件 | 用途 |
|------|------|
| [one-pager-for-newbies.md](one-pager-for-newbies.md) | 完全冇概念都睇得明 |
| [github-issue-draft.md](github-issue-draft.md) | 想回報官方，直接貼 |
| [blog-one-click-trap.md](blog-one-click-trap.md) | 深度故事，想知點解搞七個鐘 |
| [hermes-workspace-lesson.html](hermes-workspace-lesson.html) | 互動教材 |
| [letter-to-partner.html](letter-to-partner.html) | 寫俾堅持緊嘅你 |

---

## 點用呢個 Repo

### 方法 1：跟指南做
開 [one-pager-for-newbies.md](one-pager-for-newbies.md)，三步搞掂。

### 方法 2：回報官方
開 [github-issue-draft.md](github-issue-draft.md)，貼去 https://github.com/NousResearch/hermes-agent/issues/new

### 方法 3：分享俾朋友
Share 個 repo link，話佢知：「登入彈返出嚟？唔係你錯，係產品錯。」

---

## 核心訊息

> 識嘅人 10 分鐘搞掂，唔識嘅人 2 粒鐘放棄咗。
> 
> 呢個就叫 Knowledge Gap。
> 
> 我捱咗七個鐘，係為咗你唔使再捱。

---

*Created with ❤️ by a beginner who didn't give up.*
