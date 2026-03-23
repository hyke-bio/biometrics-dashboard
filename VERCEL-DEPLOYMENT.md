# Vercel Deployment — Dashboard Public Access

**Deployed:** Mar 23, 2026 12:22 GMT+1  
**URL:** https://metrics-hyke.vercel.app  
**Project:** hyke/metrics

---

## Quick Access

**Public URL (HTTPS):**
```
https://metrics-hyke.vercel.app
```

**Works from:**
- Any browser, any device
- No Tailscale needed
- No VPN needed
- Globally accessible

---

## Deployment Commands

### Deploy (Update Dashboard)
```bash
cd ~/.openclaw/workspaces/bio-protocol/memory/slack/metrics
vercel --prod
```

### Or Use Script
```bash
cd ~/.openclaw/workspaces/bio-protocol
bash scripts/deploy-dashboard-vercel.sh
```

### Check Deployment Status
```bash
vercel ls
```

### View Logs
```bash
vercel logs https://metrics-hyke.vercel.app
```

---

## What Gets Deployed

**Files uploaded to Vercel:**
1. `dashboard.html` — Main UI (12.7KB, v2.0 PeptAI style)
2. `last-24-hours.json` — Current metrics data
3. `last-7-days.json` — Weekly data
4. `README.md` — Original docs
5. `README-V2.md` — v2.0 docs
6. `DESIGN-CHANGELOG.md` — Design history
7. `LAN-ACCESS.md` — Network setup guide
8. `peptai-dashboard-reference.png` — Figma reference (if exists)

**Total:** ~50KB

---

## Update Workflow

**When metrics change:**

1. **Generate new metrics:**
   ```bash
   cd ~/.openclaw/workspaces/bio-protocol
   python3 scripts/slack-metrics.py --days 1 \
     --json memory/slack/metrics/last-24-hours.json
   ```

2. **Deploy to Vercel:**
   ```bash
   cd memory/slack/metrics
   vercel --prod
   ```

3. **Dashboard updates in ~10 seconds**

---

## Vercel Project Settings

**Project Name:** metrics  
**Owner:** hyke  
**Framework:** None (static HTML)  
**Build Command:** None  
**Output Directory:** `.` (root)  
**Install Command:** None

**Environment Variables:** None needed

---

## Chrome App Setup

**Turn URL into dock app:**

1. Open https://metrics-hyke.vercel.app in Chrome
2. Click ⋯ (three dots menu)
3. More Tools → Create Shortcut
4. ✅ Check "Open as window"
5. Name: "BIO Slack Metrics"
6. Click "Create"
7. Find shortcut (Applications folder or Desktop)
8. Drag to Dock

**Result:** Standalone app that:
- Opens in its own window
- No browser chrome (address bar, tabs, etc.)
- Cmd+Tab switchable
- Looks like native app
- Can pin to Dock

---

## Access Methods Comparison

| Method | URL | Live Data | Setup | Use Case |
|--------|-----|-----------|-------|----------|
| **Vercel** | https://metrics-hyke.vercel.app | ❌ Snapshot | Easy | Chrome App, sharing |
| **Tailscale** | http://100.90.254.110:8200 | ✅ Real-time | Medium | Personal, live view |
| **LAN** | http://192.168.1.159:8200 | ✅ Real-time | Easy | Home network only |

**Recommendation:**
- **Vercel** for Chrome App (pretty URL, HTTPS, global access)
- **Tailscale** for live monitoring (real-time data, auto-refresh)
- **LAN** for fastest access at home

---

## Automation

**Auto-deploy on metrics update:**

Add to `scripts/slack-ingest.sh` (after metrics generation):

```bash
# Deploy to Vercel
cd ~/.openclaw/workspaces/bio-protocol/memory/slack/metrics
vercel --prod --yes > /dev/null 2>&1 &
```

**Warning:** This will deploy every time metrics are updated. For hourly/daily updates, this is fine. For more frequent updates, consider rate limits.

**Vercel free tier limits:**
- 100 deployments/day
- 100GB bandwidth/month
- Unlimited requests

Dashboard uses <1MB per deploy, so well within limits.

---

## Custom Domain (Optional)

**If you want:** `metrics.bio-protocol.com` or similar

1. **Add domain in Vercel dashboard:**
   - Project Settings → Domains
   - Add: `metrics.yourdomain.com`

2. **Add DNS record:**
   - Type: CNAME
   - Name: metrics
   - Value: cname.vercel-dns.com

3. **Wait for propagation** (5-60 minutes)

4. **Access:** https://metrics.yourdomain.com

---

## Security

**Current setup:**
- ✅ HTTPS (Vercel automatic SSL)
- ✅ CDN cached globally
- ❌ No authentication (public data)
- ❌ No rate limiting (Vercel handles)

**If you need auth:**

Add `vercel.json`:
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "WWW-Authenticate",
          "value": "Basic realm=\"Metrics\""
        }
      ]
    }
  ]
}
```

Then use Vercel environment variables for credentials.

**For this use case:** Public is fine (Slack activity metrics, no sensitive data).

---

## Troubleshooting

### Deployment Fails

**Error:** "No framework detected"
- **Solution:** This is normal. Dashboard is static HTML. Vercel will deploy correctly anyway.

**Error:** "Authentication required"
- **Solution:** Run `vercel login` first

**Error:** "Not linked to a project"
- **Solution:** Delete `.vercel/` folder and re-deploy

### Dashboard Shows Old Data

**Cause:** Deployed before metrics updated

**Solution:**
1. Generate fresh metrics first
2. Then deploy to Vercel

```bash
# Correct order
python3 scripts/slack-metrics.py --days 1 --json memory/slack/metrics/last-24-hours.json
cd memory/slack/metrics && vercel --prod
```

### Chrome App Shows Cached Version

**Solution:**
1. Open dev tools (F12) in Chrome App window
2. Right-click refresh → Empty Cache and Hard Reload
3. Or: Close app, clear Chrome cache, reopen

---

## Cost

**Vercel Free Tier:**
- ✅ Unlimited static sites
- ✅ Automatic HTTPS
- ✅ Global CDN
- ✅ 100 deployments/day
- ✅ 100GB bandwidth/month

**Dashboard usage:**
- ~50KB per deploy
- ~13KB per page load
- Typical: 1-2 deploys/day
- Cost: **$0/month**

---

## Alternative: Vercel CLI in Scripts

**Auto-deploy script wrapper:**

```bash
#!/bin/bash
# scripts/update-and-deploy-dashboard.sh

# Generate metrics
python3 scripts/slack-metrics.py --days 1 \
  --json memory/slack/metrics/last-24-hours.json

# Deploy to Vercel
cd memory/slack/metrics
vercel --prod --yes

echo "✅ Dashboard updated and deployed"
echo "   URL: https://metrics-hyke.vercel.app"
```

**Usage:**
```bash
bash scripts/update-and-deploy-dashboard.sh
```

**Add to cron for daily updates:**
```bash
0 9 * * * cd ~/.openclaw/workspaces/bio-protocol && bash scripts/update-and-deploy-dashboard.sh
```

---

## Deployment History

**First deploy:** Mar 23, 2026 12:22 GMT+1  
**Deployment ID:** HPR8SJhMWuQKvXvGG7fVQDVxei8k  
**Files:** 7 (dashboard.html, 2 JSON, 4 MD)  
**Size:** 41.5 KB  
**Build time:** 9 seconds  
**Region:** Washington, D.C., USA (iad1)

**View all deployments:**
```bash
vercel ls hyke/metrics
```

---

## Support

**Vercel Dashboard:** https://vercel.com/hyke/metrics  
**Deployments:** https://vercel.com/hyke/metrics/deployments  
**Docs:** https://vercel.com/docs

**Local files:**
- Deployment script: `scripts/deploy-dashboard-vercel.sh`
- Dashboard source: `memory/slack/metrics/dashboard.html`
- Metrics data: `memory/slack/metrics/last-24-hours.json`

---

**Status:** ✅ Live and accessible  
**URL:** https://metrics-hyke.vercel.app  
**Last Deploy:** Mar 23, 2026 12:22 GMT+1  
**Next Update:** Manual (run deploy script)
