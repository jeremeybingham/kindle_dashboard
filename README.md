# Kindle Dashboard with Bun

A modern Kindle dashboard system built with Bun, featuring alternating views between weather/info dashboard and calendar display. Optimized for jailbroken Kindles with KUAL installed.

## 🎯 Project Overview

This project transforms your jailbroken Kindle into an always-on e-ink display that cycles between:
- **Dashboard View**: Weather, time, custom info widgets
- **Calendar View**: Upcoming events and schedule

### Key Features

- ⚡ Built with Bun for blazing-fast performance
- 🔄 Automatic screen rotation between dashboard and calendar
- 🎨 E-ink optimized image rendering (8-bit grayscale)
- 🔋 Battery level monitoring and display
- 📱 Multiple Kindle model support
- 🐳 Docker containerization for easy deployment
- 🔧 Configurable refresh intervals and display modes
- 🌐 RESTful API for Kindle client interaction

## 📋 Prerequisites

### Server Requirements
- [Bun](https://bun.sh) v1.0 or higher
- Docker & Docker Compose (optional, for containerized deployment)
- Network access to your Kindle

### Kindle Requirements
- **Jailbroken Kindle** (any model - touch, paperwhite, etc.)
- **KUAL** (Kindle Unified Application Launcher) installed
- **USBNetwork** installed for SSH access
- SSH access configured with `ssh-rsa` key format

## 🚀 Quick Start

### 1. Clone and Setup

```bash
git clone <your-repo-url> kindle-dashboard-bun
cd kindle-dashboard-bun

# Install dependencies
bun install

# Copy environment template
cp .env.example .env
```

### 2. Configure Your Setup

Edit `.env` file with your settings:

```bash
# Server Configuration
PORT=8080
HOST=0.0.0.0

# Kindle Configuration
KINDLE_WIDTH=1072
KINDLE_HEIGHT=1448
KINDLE_ROTATION=90  # Degrees: 0, 90, 180, 270

# Display Settings
SCREEN_ROTATION_ENABLED=true
DASHBOARD_DURATION=2  # How many refresh cycles to show dashboard
CALENDAR_DURATION=1   # How many refresh cycles to show calendar

# Weather API (choose your provider)
WEATHER_API_KEY=your_api_key_here
WEATHER_LOCATION=40.7128,-74.0060  # Latitude,Longitude

# Calendar Integration (optional)
GOOGLE_CALENDAR_ENABLED=false
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_secret
```

### 3. Configure Your Kindle Model

Edit `config/kindle-models.json` to match your Kindle:

```json
{
  "kindle_touch": {
    "width": 600,
    "height": 800,
    "dpi": 167,
    "rotation": 0
  },
  "kindle_paperwhite_7": {
    "width": 1072,
    "height": 1448,
    "dpi": 300,
    "rotation": 90
  }
}
```

### 4. Run the Server

#### Development Mode
```bash
bun run dev
```

#### Production Mode
```bash
bun run start
```

#### Docker Deployment
```bash
docker-compose up -d
```

## 📱 Kindle Client Setup

### 1. Install Client Scripts

```bash
# SSH into your Kindle
ssh root@192.168.15.244  # Your Kindle's IP

# Create dashboard directory
mkdir -p /mnt/us/dashboard

# Exit SSH
exit

# Copy client files to Kindle
scp -r kindle-client/* root@192.168.15.244:/mnt/us/dashboard/
```

### 2. Configure Kindle Client

Edit `/mnt/us/dashboard/config.sh` on your Kindle:

```bash
# Server Configuration
SERVER_URL="http://192.168.1.100:8080"  # Your server IP

# Update Schedule (cron format)
REFRESH_SCHEDULE="0 */3 * * *"  # Every 3 hours

# Timezone
TIMEZONE="America/New_York"

# Display Settings
FULL_REFRESH_RATE=4  # Full screen refresh every N updates
```

### 3. Enable Dashboard in KUAL

1. Open KUAL on your Kindle
2. You should see "Dashboard" in the menu
3. Select "Start Dashboard" to begin

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Bun Server                       │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │   Weather   │  │   Calendar   │  │   Image   │ │
│  │   Service   │  │   Service    │  │ Generator │ │
│  └─────────────┘  └──────────────┘  └───────────┘ │
│         │                 │                │        │
│         └─────────────────┴────────────────┘        │
│                        │                            │
│              ┌─────────▼─────────┐                  │
│              │   Express API     │                  │
│              └─────────┬─────────┘                  │
└────────────────────────┼──────────────────────────┬─┘
                         │                          │
                    HTTP Request              Battery Update
                         │                          │
                    ┌────▼──────────────────────────▼───┐
                    │         Kindle Device              │
                    │  ┌──────────────────────────────┐  │
                    │  │     Client Script            │  │
                    │  │  - Fetches images            │  │
                    │  │  - Reports battery           │  │
                    │  │  - Controls display          │  │
                    │  │  - Manages power             │  │
                    │  └──────────────────────────────┘  │
                    └────────────────────────────────────┘
```

## 🎨 Screen Modes

### Dashboard View

Displays:
- Current weather and forecast
- Time and date
- Battery level
- Custom widgets (configurable)

### Calendar View

Displays:
- Today's events
- Upcoming events (next 7 days)
- Event times and locations
- All-day events banner

### Rotation Logic

```
Dashboard (2 cycles) → Calendar (1 cycle) → Dashboard (2 cycles) → ...
```

Configurable via `DASHBOARD_DURATION` and `CALENDAR_DURATION`.

## 🔌 API Endpoints

### GET /dashboard.png
Returns the current dashboard image.

**Response**: PNG image (8-bit grayscale)

### GET /calendar.png
Returns the calendar view image.

**Response**: PNG image (8-bit grayscale)

### GET /current.png
Returns the current active screen (alternates based on rotation).

**Response**: PNG image (8-bit grayscale)

### POST /battery/:percentage
Updates the battery level and regenerates images.

**Parameters**:
- `percentage` (path): Battery percentage (0-100)

**Response**: 
```json
{
  "status": "updated",
  "battery": 85,
  "timestamp": "2024-02-08T12:34:56Z"
}
```

### GET /status
Returns server and display status.

**Response**:
```json
{
  "server": "running",
  "current_screen": "dashboard",
  "battery": 85,
  "last_update": "2024-02-08T12:34:56Z",
  "next_rotation": "2024-02-08T15:34:56Z"
}
```

## 🔧 Configuration Files

### config/weather.json
Configure weather data sources and display options.

### config/calendar.json
Configure calendar integrations and event filtering.

### config/widgets.json
Configure custom dashboard widgets and layout.

### config/kindle-models.json
Define specifications for different Kindle models.

## 📝 Kindle Client Scripts

### dash.sh
Main dashboard script that:
- Initializes Kindle display
- Stops default framework
- Sets power management
- Fetches and displays images
- Handles screen rotation
- Manages WiFi connectivity

### config.sh
Configuration file for dashboard settings.

### next-wakeup
Calculates next wake-up time based on cron schedule.

### kindle-dashboard.json
KUAL menu integration file.

## 🎯 Kindle Models Tested

| Model | Resolution | DPI | Status |
|-------|-----------|-----|--------|
| Kindle Touch | 600x800 | 167 | ✅ Tested |
| Kindle Paperwhite 7 | 1072x1448 | 300 | ✅ Tested |
| Kindle Paperwhite 10 | 1072x1448 | 300 | 🔄 Should work |
| Kindle Oasis | 1264x1680 | 300 | 🔄 Should work |

*Note: Adjust `KINDLE_WIDTH`, `KINDLE_HEIGHT`, and `KINDLE_ROTATION` in `.env` for your model.*

## 🛠️ Development

### Project Structure

```
kindle-dashboard-bun/
├── src/
│   ├── server.ts              # Main Express server
│   ├── services/
│   │   ├── weather.ts         # Weather data service
│   │   ├── calendar.ts        # Calendar integration
│   │   ├── image-generator.ts # Image rendering
│   │   └── screen-manager.ts  # Screen rotation logic
│   ├── renderers/
│   │   ├── dashboard.tsx      # Dashboard view renderer
│   │   └── calendar.tsx       # Calendar view renderer
│   └── utils/
│       ├── kindle.ts          # Kindle-specific utilities
│       └── battery.ts         # Battery management
├── kindle-client/
│   ├── dash.sh               # Main Kindle script
│   ├── config.sh             # Configuration
│   ├── next-wakeup           # Wake scheduler
│   └── kindle-dashboard.json # KUAL integration
├── config/
│   ├── weather.json
│   ├── calendar.json
│   ├── widgets.json
│   └── kindle-models.json
├── public/                   # Generated images
├── templates/               # HTML templates
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── package.json
└── README.md
```

### Adding Custom Widgets

Create a new widget in `src/widgets/`:

```typescript
// src/widgets/custom-widget.ts
export interface CustomWidgetData {
  // Your data structure
}

export async function fetchCustomData(): Promise<CustomWidgetData> {
  // Fetch your data
}

export function renderCustomWidget(data: CustomWidgetData): string {
  // Return HTML for your widget
}
```

Register in `src/services/image-generator.ts`.

### Testing

```bash
# Run tests
bun test

# Test image generation
bun run generate:test

# Test Kindle client locally
./kindle-client/dash.sh --test
```

## 🐛 Troubleshooting

### Kindle Won't Display Image

1. Check image dimensions match your Kindle model
2. Verify image is 8-bit grayscale PNG
3. Check Kindle logs: `cat /mnt/us/dashboard/dashboard.log`
4. Test SSH connection: `ssh root@<kindle-ip>`

### E-ink Ghosting

Increase `FULL_REFRESH_RATE` in `kindle-client/config.sh`.

### WiFi Issues

The client script includes auto-recovery. Check:
```bash
cat /mnt/us/dashboard/dashboard.log | grep -i wifi
```

### Battery Not Updating

Ensure server URL is correct in `kindle-client/config.sh` and firewall allows connection.

### Screen Not Rotating

Verify `SCREEN_ROTATION_ENABLED=true` in `.env` and check server logs:
```bash
docker-compose logs -f | grep rotation
```

## 📚 Resources

### Original Inspiration
- [terminalbytes/kindle-dashboard](https://github.com/terminalbytes/kindle-dashboard) - Original Kindle PW7 project
- [Blog Post](https://terminalbytes.com/reviving-kindle-paperwhite-7th-gen/) - Detailed guide

### Kindle Hacking
- [Kindle Modding](https://kindlemodding.org/) - Jailbreaking guides
- [MobileRead Forums](https://www.mobileread.com/forums/) - Community support
- [USBNetwork Wiki](https://wiki.mobileread.com/wiki/USBNetwork) - SSH setup

### APIs & Services
- [Open-Meteo](https://open-meteo.com/) - Free weather API
- [OpenWeatherMap](https://openweathermap.org/) - Weather data
- [Google Calendar API](https://developers.google.com/calendar) - Calendar integration

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **terminalbytes** for the original Kindle PW7 project and blog post
- **Pascal Widdershoven** for [kindle-dash](https://github.com/pascalw/kindle-dash) inspiration
- The **MobileRead community** for Kindle hacking tools and support
- **Bun team** for the amazing JavaScript runtime

## ⚠️ Disclaimer

This project requires jailbreaking your Kindle, which:
- Voids your warranty
- Could potentially brick your device
- Modifies system software

**Proceed at your own risk.** Always backup your Kindle before starting.

---

**Questions?** Open an issue or check the [troubleshooting guide](#-troubleshooting).

**Made with ❤️ and e-ink**
