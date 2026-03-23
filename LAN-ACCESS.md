# LAN Access Setup — Dashboard Accessible on MAJU WiFi

**Problem:** Dashboard only accessible via localhost/Tailscale, not from laptop on same wifi.

**Solution:** Server now binds to `0.0.0.0` (all interfaces) instead of `127.0.0.1` (localhost only).

---

## Access Points

### From Laptop on MAJU WiFi
```
http://192.168.1.159:8200/dashboard.html
```

### From Tailscale (Global)
```
http://100.90.254.110:8200/dashboard.html
```

### From Mac Mini (Local)
```
http://localhost:8200/dashboard.html
```

---

## Mac Mini Network Info

**LAN IP:** 192.168.1.159 (on MAJU network)  
**Tailscale IP:** 100.90.254.110  
**Hostname:** HykeMac (or similar)

**Note:** LAN IP may change if router reassigns DHCP. To find current IP:

```bash
# Method 1: Python socket
python3 -c "import socket; s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); s.connect(('8.8.8.8', 80)); print(s.getsockname()[0])"

# Method 2: Check System Settings
# System Settings → Network → Wi-Fi → Details → TCP/IP → IPv4 Address
```

---

## Server Commands

### Start (LAN Accessible)
```bash
bash scripts/start-metrics-dashboard-lan.sh
```

This script:
- Kills existing server on port 8200
- Detects LAN IP automatically
- Binds to 0.0.0.0 (all interfaces)
- Shows all access URLs

### Start (Manual)
```bash
cd ~/.openclaw/workspaces/bio-protocol/memory/slack/metrics
python3 -m http.server 8200 --bind 0.0.0.0 &
```

### Stop
```bash
pkill -f "python3 -m http.server 8200"
```

### Check Status
```bash
# Check if server is running
ps aux | grep "http.server 8200"

# Check port binding
netstat -an | grep 8200
# OR
ss -tuln | grep 8200
```

---

## Firewall Setup (If Needed)

If laptop can't connect, Mac Mini firewall might be blocking:

1. Open System Settings → Network → Firewall
2. Click "Options"
3. Find "Python" or allow port 8200
4. OR temporarily disable firewall to test

---

## Router Configuration (Optional)

For permanent/easy access, assign static IP in router:

1. Log into router (usually http://192.168.1.1)
2. Find DHCP settings
3. Reserve IP for Mac Mini's MAC address
4. Set to: 192.168.1.159 (or any fixed address)

**Mac Mini MAC Address:**
```bash
# Find MAC address
ifconfig en0 | grep ether
# OR
networksetup -getmacaddress en0
```

---

## Multi-Device Testing

### From iPhone/iPad (MAJU WiFi)
```
http://192.168.1.159:8200/dashboard.html
```

### From MacBook (MAJU WiFi)
```bash
# Command line test
curl -I http://192.168.1.159:8200/dashboard.html

# Browser
open http://192.168.1.159:8200/dashboard.html
```

### From Other Devices
Any device connected to MAJU WiFi can access via LAN IP.

---

## Network Diagram

```
Internet
   ↓
Router (MAJU WiFi) 192.168.1.1
   ├── Mac Mini: 192.168.1.159 (dashboard server)
   ├── Laptop: 192.168.1.xxx (your Sonadin laptop)
   ├── iPhone: 192.168.1.xxx
   └── Other devices: 192.168.1.xxx

All devices on 192.168.1.x can access:
http://192.168.1.159:8200/dashboard.html
```

---

## Troubleshooting

### Can't Access from Laptop

1. **Check IP:**
   ```bash
   # On Mac Mini
   python3 -c "import socket; print(socket.gethostbyname(socket.gethostname()))"
   ```

2. **Ping Test:**
   ```bash
   # From laptop
   ping 192.168.1.159
   ```

3. **Curl Test:**
   ```bash
   # From laptop
   curl -I http://192.168.1.159:8200/dashboard.html
   ```

4. **Check Server:**
   ```bash
   # On Mac Mini
   ps aux | grep "http.server 8200"
   ```

5. **Check Firewall:**
   ```bash
   # On Mac Mini
   # System Settings → Network → Firewall → Options
   # Allow Python or port 8200
   ```

### "Connection Refused"

**Cause:** Server not running or not bound to 0.0.0.0

**Fix:**
```bash
# Stop old server
pkill -f "http.server 8200"

# Start with correct binding
cd ~/.openclaw/workspaces/bio-protocol/memory/slack/metrics
python3 -m http.server 8200 --bind 0.0.0.0 &
```

### "Connection Timeout"

**Cause:** Firewall blocking

**Fix:**
1. Temporarily disable Mac Mini firewall
2. Test again
3. If works, add firewall rule for Python/port 8200

### Wrong IP Address

**Cause:** Router reassigned DHCP

**Fix:**
```bash
# Find current IP
python3 -c "import socket; s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); s.connect(('8.8.8.8', 80)); print(s.getsockname()[0])"

# Use new IP
http://<NEW_IP>:8200/dashboard.html
```

---

## Security Notes

**Current Setup:**
- No authentication (anyone on MAJU WiFi can access)
- HTTP only (not HTTPS)
- Read-only data (dashboard.html + metrics JSON)

**If Security Needed:**
1. Add HTTP Basic Auth
2. Set up reverse proxy (nginx) with HTTPS
3. Use VPN/Tailscale only (disable LAN binding)
4. Implement token-based auth

**For Home Network:** Current setup is fine (trusted devices only).

---

## Performance

**Bandwidth Usage:**
- Initial load: ~15KB (HTML + CSS + JS)
- Auto-refresh: ~2KB every 30s (JSON only)
- No media files, no external resources

**Concurrent Users:**
- Python http.server handles ~10 concurrent connections
- Sufficient for home/team use
- For >20 users, use nginx or similar

---

## Future Improvements

### v2.1 Features
- [ ] QR code for easy mobile access
- [ ] Auto-detect IP changes
- [ ] Mobile-responsive layout
- [ ] Dark/light mode toggle
- [ ] Export metrics as CSV/PDF

### v3.0 Features
- [ ] WebSocket for live updates
- [ ] User authentication
- [ ] HTTPS support
- [ ] Multi-workspace views
- [ ] Notification alerts

---

**Status:** ✅ LAN accessible  
**Server:** http://192.168.1.159:8200  
**PID:** 28732 (check with `ps aux | grep 8200`)  
**Last Updated:** 2026-03-23 12:13 GMT+1
