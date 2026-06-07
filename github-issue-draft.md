## [Bug/UX] Hostinger one-click deploy: COOKIE_SECURE=1 breaks HTTP login with silent failure

### Environment
- **Deploy method**: Hostinger VPS one-click Docker deploy
- **Hermes version**: latest (as of 2026-06-06)
- **Access URL**: `http://IP:random_port/chat/new` (HTTP, not HTTPS)
- **Browser**: Chrome, Firefox, Safari (all affected)

### Expected Behavior
After one-click deployment, user should be able to log in to Workspace UI using the provided URL.

### Actual Behavior
1. Workspace UI loads successfully
2. User enters correct password
3. Loading spinner appears
4. **User is silently redirected back to login screen**
5. No error message, no warning, no console error
6. Loop repeats indefinitely

### Root Cause Analysis

The workspace container defaults to:
```yaml
COOKIE_SECURE: '1'
```

However, Hostinger provides an **HTTP** URL (`http://...`), not HTTPS.

Browser behavior when receiving `Secure` cookie over HTTP:
```
Server: Set-Cookie: claude-auth=xxx; Secure; HttpOnly; SameSite=Strict
Browser: "Secure flag set, but this is HTTP → silently discard cookie"
```

Result: Login succeeds → cookie discarded → redirect → no cookie → treated as logged out → back to login.

**This is not a bug in code — it's a deployment configuration mismatch that creates a silent failure.**

### Reproduction Steps
1. Use Hostinger one-click deploy
2. Open provided HTTP URL
3. Enter password
4. Observe infinite login loop

### Workaround (for users)

```bash
# On Hostinger VPS host
cd /docker/hermes-workspace-ip6f/
sed -i "s/COOKIE_SECURE: '1'/COOKIE_SECURE: '0'/" docker-compose.yml
docker compose up -d hermes-workspace
# Clear browser cookies and retry
```

Also recommend fixing random port assignment:
```yaml
ports:
  - "32775:3000"  # fixed host port
```

### Suggested Fix (for maintainers)

**Option A: Auto-detect HTTP on startup**
```javascript
if (process.env.COOKIE_SECURE === '1' && !isHTTPS()) {
  console.warn('[workspace] HTTP detected but COOKIE_SECURE=1. Login will fail. Setting COOKIE_SECURE=0.');
  process.env.COOKIE_SECURE = '0';
}
```

**Option B: Add error message on login failure**
When cookie cannot be set due to Secure/HTTP mismatch, return:
```json
{"error": "Secure cookie rejected. If using HTTP, set COOKIE_SECURE=0"}
```

**Option C: Change default in docker-compose**
For Hostinger template, default to `COOKIE_SECURE: '0'` with comment explaining when to enable.

### Impact Assessment

| User type | Experience |
|-----------|-----------|
| Expert with Docker | 10 min fix, won't report |
| Beginner without LLM | 2 hours then gives up |
| Beginner with LLM | 7 hours to root cause |

**Silent failures are the worst UX.** This likely affects many Hostinger users who never report it.

### Additional Context

- The `server-entry.js` actually contains a warning comment about this, but it's buried in logs and not actionable
- Hostinger panel shows port 32775 but Docker assigns random port on restart, causing additional confusion
- No documentation mentions this in Hostinger deploy guide

### Attachments

- [Skill: hostinger-hermes-deploy] — troubleshooting guide created from this experience
- [Blog post] — detailed write-up for community

---

**Labels suggested**: `bug`, `area/auth`, `deployment`, `ux`, `good first issue`
