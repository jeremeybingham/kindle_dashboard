# Kindle Dashboard Setup Guide

Complete step-by-step guide to setting up your Kindle dashboard with alternating screens.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Server Setup](#server-setup)
3. [Kindle Jailbreak](#kindle-jailbreak)
4. [Kindle Client Installation](#kindle-client-installation)
5. [Testing](#testing)
6. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Hardware

- [ ] Jailbroken Kindle device
- [ ] Computer for server (Raspberry Pi, NAS, or cloud server)
- [ ] USB cable for Kindle
- [ ] WiFi network (Kindle and server must be on same network or server publicly accessible)

### Software

**For Server:**
- [ ] Bun v1.0+ OR Node.js v18+
- [ ] Docker & Docker Compose (optional, recommended)
- [ ] Git

**For Kindle:**
- [ ] Jailbreak installed
- [ ] KUAL (Kindle Unified Application Launcher)
- [ ] USBNetwork package
- [ ] SSH access configured

### Accounts (Optional)

- [ ] Weather API key (if using OpenWeatherMap or WeatherAPI)
- [ ] Google Calendar API credentials (if using Google Calendar)

---

## Server Setup

### Option 1: Docker (Recommended)

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url> kindle-dashboard
   cd kindle-dashboard
   ```

2. **Configure environment:**
   ```bash
   cp .env.example .env
   nano .env
   ```

3. **Edit critical settings in `.env`:**
   ```bash
   # Your Kindle's resolution (check your model in README)
   KINDLE_WIDTH=1072
   KINDLE_HEIGHT=1448
   KINDLE_ROTATION=90

   # Weather location
   WEATHER_LATITUDE=40.7128
   WEATHER_LONGITUDE=-74.0060

   # Or use OpenWeatherMap
   WEATHER_PROVIDER=openweathermap
   OPENWEATHER_API_KEY=your_key_here
   OPENWEATHER_CITY=New York
   ```

4. **Build and start:**
   ```bash
   docker-compose up -d
   ```

5. **Check logs:**
   ```bash
   docker-compose logs -f
   ```

6. **Verify it's working:**
   ```bash
   curl http://localhost:8080/status
   ```

### Option 2: Native Installation

1. **Clone and install:**
   ```bash
   git clone <your-repo-url> kindle-dashboard
   cd kindle-dashboard
   
   # Install Bun if not already installed
   curl -fsSL https://bun.sh/install | bash
   
   # Install dependencies
   bun install
   
   # Install Playwright browsers
   bunx playwright install chromium
   ```

2. **Configure `.env`** (same as Docker option)

3. **Start server:**
   ```bash
   bun run dev  # Development
   # OR
   bun run start  # Production
   ```

4. **Test the server:**
   ```bash
   # Check status
   curl http://localhost:8080/status
   
   # Manually generate images
   curl -X POST http://localhost:8080/battery/100
   
   # View generated image
   open public/dashboard.png  # macOS
   xdg-open public/dashboard.png  # Linux
   ```

---

## Kindle Jailbreak

> ⚠️ **Warning**: Jailbreaking voids your warranty and could brick your device. Proceed carefully!

### Find Your Kindle Model

1. Go to **Settings → Device Info**
2. Note your **Serial Number** and **Firmware Version**

### Jailbreak Resources

- **Main Guide**: [kindlemodding.org/jailbreaking](https://kindlemodding.org/jailbreaking/)
- **MobileRead Forums**: [Kindle Hacking Thread](https://www.mobileread.com/forums/)
- **Model-Specific Guides**: Search for your specific Kindle model and firmware

### General Jailbreak Steps

1. **Download jailbreak files** for your model/firmware
2. **Copy to Kindle root** (not in documents folder)
3. **Go to Settings → Menu → Update Your Kindle**
4. **Install hotfix** (to persist through updates)
5. **Install developer certificates**

### Install KUAL

1. **Download KUAL**: `KUAL-KDK-2.0.azw2`
2. **Copy to** `/documents/` folder
3. **Safely eject and reboot Kindle**
4. **KUAL should appear** in your library as a book

### Install USBNetwork

1. **Download**: [USBNetwork package](https://www.mobileread.com/forums/showthread.php?t=225030)
2. **Extract and copy** `Update_usbnet_*.bin` to Kindle root
3. **Install**: Settings → Update Your Kindle
4. **Enable via KUAL**: Open KUAL → Toggle USBNetwork

### Configure SSH Access

1. **Generate SSH key** on your computer:
   ```bash
   # IMPORTANT: Must be ssh-rsa format for Kindle
   ssh-keygen -t rsa -b 4096 -f ~/.ssh/kindle_rsa
   ```

2. **Enable USBNetwork** via KUAL

3. **Mount Kindle via USB** (while USBNetwork is ON, it won't mount as storage normally)
   
   On Linux:
   ```bash
   # Configure USB network interface
   sudo ifconfig usb0 192.168.15.201
   ```

4. **Copy your public key** to Kindle:
   ```bash
   # Mount Kindle or copy via file manager
   cat ~/.ssh/kindle_rsa.pub > /path/to/kindle/usbnet/etc/authorized_keys
   ```

5. **Test SSH**:
   ```bash
   ssh root@192.168.15.244
   ```

---

## Kindle Client Installation

### 1. Find Your Kindle's IP Address

**Via USBNetwork:**
```bash
# Should be: 192.168.15.244 (default)
ssh root@192.168.15.244
```

**Via WiFi:**
```bash
# On Kindle, open KUAL → USBNetwork → Check IP
# Or search your router's connected devices
```

### 2. Update Server URL in Config

Edit `kindle-client/config.sh`:
```bash
# Change to your server's IP
SERVER_URL="http://192.168.1.100:8080"

# If server is on same machine as SSH
SERVER_URL="http://192.168.15.201:8080"
```

### 3. Copy Client Files to Kindle

```bash
# From your computer, in project root
cd kindle-dashboard

# Copy dashboard to Kindle
scp -r kindle-client/* root@192.168.15.244:/mnt/us/extensions/dashboard/

# Make scripts executable
ssh root@192.168.15.244 'chmod +x /mnt/us/extensions/dashboard/*.sh'
ssh root@192.168.15.244 'chmod +x /mnt/us/extensions/dashboard/menu/*.sh'
```

### 4. Configure Dashboard Settings

SSH into Kindle and edit config:
```bash
ssh root@192.168.15.244
cd /mnt/us/extensions/dashboard
vi config.sh
```

Key settings to check:
```bash
SERVER_URL="http://YOUR_SERVER_IP:8080"
REFRESH_SCHEDULE="0 */3 * * *"  # Every 3 hours
TIMEZONE="America/New_York"
FULL_REFRESH_RATE=4
```

### 5. Install KUAL Menu

```bash
# Copy menu config
scp kindle-client/kindle-dashboard.json \
    root@192.168.15.244:/mnt/us/extensions/dashboard/

# The menu should appear in KUAL after reboot
```

---

## Testing

### Test 1: Server Connection

From Kindle:
```bash
ssh root@192.168.15.244

# Test server connectivity
wget -O /tmp/test.png http://YOUR_SERVER_IP:8080/dashboard.png

# Check if image downloaded
ls -lh /tmp/test.png
```

### Test 2: Battery Reporting

```bash
# Update battery and regenerate images
curl -X POST http://YOUR_SERVER_IP:8080/battery/85

# Check if images updated
ls -lh public/dashboard.png public/calendar.png
```

### Test 3: Manual Dashboard Run

SSH into Kindle:
```bash
cd /mnt/us/extensions/dashboard
./dash.sh
```

Watch the logs:
```bash
tail -f /mnt/us/extensions/dashboard/dashboard.log
```

### Test 4: Display Test

```bash
# Display test image on Kindle
eips -g /mnt/us/extensions/dashboard/dash.png
```

### Test 5: Full Cycle Test

1. Open KUAL on Kindle
2. Select "Dashboard" → "Start Dashboard"
3. Watch the screen refresh
4. Check logs via KUAL → "View Logs"
5. Stop via KUAL → "Stop Dashboard"

---

## Troubleshooting

### Server Issues

**Problem**: Server won't start
```bash
# Check logs
docker-compose logs
# OR
tail -f logs/server.log

# Common issues:
# - Port 8080 already in use
# - Missing environment variables
# - Playwright not installed
```

**Problem**: Images not generating
```bash
# Check Playwright
bunx playwright install chromium

# Test image generation
curl -X POST http://localhost:8080/refresh

# Check output directory
ls -lh public/
```

### Kindle Connection Issues

**Problem**: Can't SSH into Kindle
```bash
# Check USBNetwork is enabled via KUAL
# Verify IP: should be 192.168.15.244 for USB
# Try: ssh -i ~/.ssh/kindle_rsa root@192.168.15.244
```

**Problem**: Kindle can't reach server
```bash
# From Kindle:
ping YOUR_SERVER_IP

# Check firewall on server
sudo ufw allow 8080  # Linux
# OR configure your firewall to allow port 8080
```

### Display Issues

**Problem**: E-ink ghosting
```bash
# Increase full refresh rate
# Edit config.sh:
FULL_REFRESH_RATE=3  # Lower number = more frequent full refreshes
```

**Problem**: Image appears rotated wrong
```bash
# Adjust rotation in server .env:
KINDLE_ROTATION=0    # Try 0, 90, 180, 270
```

**Problem**: Image too large/small
```bash
# Check your Kindle model dimensions
# Update .env:
KINDLE_WIDTH=1072
KINDLE_HEIGHT=1448
```

### Battery Issues

**Problem**: Battery not updating
```bash
# Check Kindle can reach server
wget -O /dev/null http://YOUR_SERVER_IP:8080/battery/50

# Check server logs for battery updates
docker-compose logs | grep -i battery
```

### Screen Rotation Issues

**Problem**: Screens not alternating
```bash
# Check server config (.env):
SCREEN_ROTATION_ENABLED=true
DASHBOARD_DURATION=2
CALENDAR_DURATION=1

# Check current rotation status:
curl http://YOUR_SERVER_IP:8080/rotation/config
```

### Common Kindle Errors

**"eips: command not found"**
- You're not on the Kindle or framework is running
- Stop framework first in dash.sh

**"lipc-set-prop: command not found"**
- System utilities not found - check your jailbreak

**"Failed to download dashboard"**
- Check SERVER_URL in config.sh
- Verify server is running: `curl YOUR_SERVER_IP:8080/status`
- Check WiFi is enabled on Kindle

**WiFi keeps disconnecting**
```bash
# Enable auto-reconnect in config.sh:
WIFI_AUTO_RECONNECT=true
WIFI_RETRY_THRESHOLD=3
```

---

## Advanced Configuration

### Weather Configuration

#### Using Open-Meteo (Free, no API key)
```bash
WEATHER_PROVIDER=openmeteo
WEATHER_LATITUDE=40.7128
WEATHER_LONGITUDE=-74.0060
```

#### Using OpenWeatherMap
```bash
WEATHER_PROVIDER=openweathermap
OPENWEATHER_API_KEY=your_key
OPENWEATHER_CITY=New York
OPENWEATHER_UNITS=metric
```

### Calendar Configuration

#### Google Calendar
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create project and enable Calendar API
3. Create OAuth2 credentials
4. Download credentials JSON
5. Update `.env`:
   ```bash
   CALENDAR_ENABLED=true
   GOOGLE_CALENDAR_ENABLED=true
   GOOGLE_CLIENT_ID=your_id
   GOOGLE_CLIENT_SECRET=your_secret
   ```

### Custom Update Schedule

Edit `kindle-client/config.sh`:
```bash
# Cron format: minute hour day month dayofweek

# Every 3 hours
REFRESH_SCHEDULE="0 */3 * * *"

# Every 2 hours between 6 AM and 10 PM
REFRESH_SCHEDULE="0 6-22/2 * * *"

# Every 30 minutes
REFRESH_SCHEDULE="*/30 * * * *"

# Specific times: 8 AM, 12 PM, 6 PM
REFRESH_SCHEDULE="0 8,12,18 * * *"
```

---

## Maintenance

### Update Dashboard

```bash
# On server
cd kindle-dashboard
git pull
docker-compose down
docker-compose up -d --build

# Or without Docker
bun install
bun run start
```

### Update Kindle Client

```bash
# Copy updated files
scp -r kindle-client/* root@192.168.15.244:/mnt/us/extensions/dashboard/
```

### View Logs

**Server:**
```bash
docker-compose logs -f
# OR
tail -f logs/server.log
```

**Kindle:**
```bash
ssh root@192.168.15.244
tail -f /mnt/us/extensions/dashboard/dashboard.log
```

### Backup Configuration

```bash
# Server
cp .env .env.backup

# Kindle
ssh root@192.168.15.244
cp /mnt/us/extensions/dashboard/config.sh ~/config.sh.backup
```

---

## Getting Help

- **GitHub Issues**: Report bugs and request features
- **MobileRead Forums**: Kindle hacking community
- **Server Logs**: Check `docker-compose logs` for errors
- **Kindle Logs**: Check `/mnt/us/extensions/dashboard/dashboard.log`

---

## Next Steps

- [ ] Customize dashboard layout (edit `src/services/image-generator.ts`)
- [ ] Add custom widgets (see README.md)
- [ ] Set up calendar integration
- [ ] Configure multiple weather locations
- [ ] Add news or stock tickers
- [ ] Create custom themes

Happy dashboarding! 📱✨
