# Installation & Setup
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Installation & Setup](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Installation-Setup)

Complete guide to installing and configuring CraftKontrol SocialWorker on your system.

This guide covers:
- System requirements and prerequisites
- Python and dependency installation
- ADB (Android Debug Bridge) setup
- Device configuration for USB debugging
- scrcpy installation for live phone preview
- Mistral AI API key configuration
- First run and initial setup
- Quick start workflow

## System Requirements

### Hardware
- **CPU**: Modern multi-core processor (Intel i5 / AMD Ryzen 5 or better)
- **RAM**: 4GB minimum, 8GB recommended
- **Disk Space**: 500MB for application + additional space for:
  - Screenshots and captures (variable)
  - Log files (grows over time)
  - Database (grows with history)
- **USB Port**: For Android device connection

### Software
- **Operating System**:
  - Windows 10/11 (64-bit)
  - Linux (Ubuntu 20.04+ or equivalent)
  - macOS 11+ (Big Sur or later)
- **Python**: 3.10, 3.11, or 3.12 (3.10+ required)
- **Android Device**: Android 7.0 (Nougat) or higher
- **Internet Connection**: For Mistral AI API and updates

### Android Device Requirements
- Android 7.0+ with Developer Options enabled
- USB debugging enabled
- Screen resolution: 720p minimum, 1080p recommended
- Adequate battery level (50%+) or connected to power
- Device must support ADB protocol

## Step 1: Install Python

### Windows
1. Download Python 3.10+ from [python.org](https://www.python.org/downloads/)
2. Run installer
3. **Important**: Check "Add Python to PATH"
4. Choose "Install Now"
5. Verify installation:
   ```powershell
   python --version
   # Should show: Python 3.10.x or higher
   ```

### Linux
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3.10 python3.10-venv python3-pip

# Fedora
sudo dnf install python3.10 python3-pip

# Verify
python3 --version
```

### macOS
```bash
# Using Homebrew
brew install python@3.10

# Verify
python3 --version
```

## Step 2: Download CraftKontrol SocialWorker

### From GitHub
```bash
git clone https://github.com/CraftKontrol/CKSocialWorker.git
cd CKSocialWorker
```

### Or Download ZIP
1. Download the latest release
2. Extract to your preferred location
3. Open terminal/command prompt in that folder

## Step 3: Install Python Dependencies

### Create Virtual Environment (Recommended)
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# Linux/macOS
python3 -m venv .venv
source .venv/bin/activate
```

### Install Requirements
```bash
pip install -r requirements.txt
```

### Key Dependencies Installed
- **PyQt6**: User interface framework
- **mistralai**: Mistral AI client library
- **loguru**: Advanced logging
- **keyboard**: Global hotkey support
- **Pillow**: Image processing
- **aiohttp**: Async HTTP client
- **requests**: HTTP library for API calls
- **pure-python-adb**: ADB protocol implementation

## Step 4: Install ADB (Android Debug Bridge)

ADB is required for device communication.

### Windows
**Option 1: Download Platform Tools**
1. Go to [Android Platform Tools](https://developer.android.com/studio/releases/platform-tools)
2. Download "SDK Platform-Tools for Windows"
3. Extract to `C:\platform-tools` or preferred location
4. Add to system PATH:
   - Right-click "This PC" → Properties → Advanced system settings
   - Environment Variables → System Variables → Path → Edit
   - Add: `C:\platform-tools`
5. Verify:
   ```powershell
   adb version
   ```

**Option 2: Chocolatey Package Manager**
```powershell
choco install adb
```

### Linux
```bash
# Ubuntu/Debian
sudo apt install android-tools-adb android-tools-fastboot

# Fedora
sudo dnf install android-tools

# Arch
sudo pacman -S android-tools

# Verify
adb version
```

### macOS
```bash
# Using Homebrew
brew install android-platform-tools

# Verify
adb version
```

## Step 5: Configure Android Device

### Enable Developer Options
1. Open **Settings** on your Android device
2. Go to **About Phone**
3. Tap **Build Number** 7 times rapidly
4. You'll see "You are now a developer!"

### Enable USB Debugging
1. Go to **Settings** → **System** → **Developer Options**
2. Enable **USB Debugging**
3. (Optional) Enable **Stay Awake** (keeps screen on while charging)

### Connect Device
1. Connect device to computer via USB cable
2. On device, tap **Allow** when prompted for USB debugging
3. Check "Always allow from this computer"
4. Verify connection:
   ```bash
   adb devices
   # Should show: <device_id>  device
   ```

### Troubleshooting Device Connection
- **Device not listed**: Try different USB cable/port
- **Unauthorized**: Revoke USB debugging permissions and reconnect
- **Offline**: Reboot device and reconnect
- **No permissions** (Linux): Add udev rules for your device

## Step 6: Install scrcpy

scrcpy provides live phone preview in a desktop window.

### Windows
1. Download from [scrcpy releases](https://github.com/Genymobile/scrcpy/releases)
2. Extract `scrcpy-win64-vX.X.zip` to `C:\scrcpy` or preferred location
3. Note the path to `scrcpy.exe`

### Linux
```bash
# Ubuntu/Debian
sudo apt install scrcpy

# Fedora
sudo dnf install scrcpy

# Arch
sudo pacman -S scrcpy
```

### macOS
```bash
brew install scrcpy
```

### Verify scrcpy
```bash
scrcpy --version
```

## Step 7: Configure Mistral AI

### Get API Key
1. Go to [Mistral AI Console](https://console.mistral.ai/)
2. Create account or sign in
3. Navigate to **API Keys**
4. Click **Create new key**
5. Copy your API key (starts with `sk-...`)
6. Store securely - you'll need it for configuration

### Choose Model
CraftKontrol SocialWorker works with:
- `mistral-small-latest` (recommended for most use)
- `mistral-medium-latest` (higher quality, more expensive)
- `mistral-large-latest` (best quality, most expensive)

## Step 8: Initial Configuration

### Create config.json
On first run, CraftKontrol SocialWorker creates a default `config.json`. You can edit it manually or use the Settings tab.

### Key Configuration Sections

#### Mistral AI
```json
{
  "mistral": {
    "api_key": "YOUR_API_KEY_HERE",
    "model": "mistral-small-latest",
    "timeout": 30
  }
}
```

#### ADB Paths
```json
{
  "adb": {
    "adb_path": "adb",
    "timeout": 10
  }
}
```

#### scrcpy Configuration
```json
{
  "scrcpy": {
    "scrcpy_path": "C:\\scrcpy\\scrcpy.exe",
    "window_width": 400,
    "window_height": 866,
    "always_on_top": false,
    "no_control": false
  }
}
```

#### Rate Limiting (Important!)
```json
{
  "tiktok": {
    "likes": {
      "per_hour": 30,
      "per_day": 200
    },
    "follows": {
      "per_hour": 20,
      "per_day": 100
    },
    "comments": {
      "per_hour": 10,
      "per_day": 50
    }
  }
}
```

## Step 9: First Run

### Launch Application
```bash
# With virtual environment activated
python main.py

# Or on Windows:
.venv\Scripts\python.exe main.py
```

### Initial Setup Checklist
1. ✅ Device appears in status bar (green indicator)
2. ✅ scrcpy window opens showing phone screen
3. ✅ Settings tab shows your configuration
4. ✅ No errors in Logs tab

### If scrcpy doesn't start
- Go to Settings → scrcpy section
- Click "Browse" and select `scrcpy.exe`
- Save and restart application

## Step 10: Learn Mode Setup

Before creating workflows, teach the system where buttons are located.

### TikTok Learn Mode Example
1. Open TikTok app on your device
2. Navigate to a video in For You feed
3. In CKSW, go to **TikTok** tab
4. Click **Learn Mode**
5. For each action (Like, Follow, Comment, etc.):
   - Click "Capture Element"
   - Tap the button on your phone
   - Verify correct element is highlighted
   - Click "Save Mapping"
6. Test learned elements using "Test" buttons

See [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode) for detailed instructions.

## Step 11: Create Your First Workflow

### Simple Like & Scroll Workflow
1. Open [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) tab
2. Add nodes:
   - **Start Node** (Entry point)
   - **Loop Node** (Set to 10 iterations)
   - **Scroll Down Node** (Inside loop)
   - **Wait Node** (2 seconds, inside loop)
   - **Like Node** (Inside loop)
   - **End Node** (After loop)
3. Connect nodes with wires
4. Click **Execute** to run

### Load Template
Alternatively, load a pre-built template:
1. Click **Load** button
2. Navigate to `templates/` folder
3. Choose `basic_like_scroll.json`
4. Click **Execute**

## Configuration Files

### config.json
Main application configuration. Edit via Settings tab or text editor.

### platforms/tiktok/tiktok_elements.json
Learned UI elements for TikTok. Managed via Learn Mode.

### platforms/tiktok/tiktok_config.json
Platform-specific configuration.

### data/page_signatures.json
Page detection signatures. Managed via Page Learn dialog.

### database/socialworker.db
SQLite database storing action history.

## Troubleshooting

### Python Not Found
- Verify Python is in system PATH
- Try `python3` instead of `python` (Linux/macOS)
- Reinstall Python with "Add to PATH" checked

### Dependencies Won't Install
- Upgrade pip: `python -m pip install --upgrade pip`
- Use pip3 on Linux/macOS: `pip3 install -r requirements.txt`
- Check Python version: must be 3.10+

### ADB Device Not Found
- Check USB cable (try another one)
- Enable USB debugging on device
- Revoke USB debugging permissions and re-allow
- Restart ADB server: `adb kill-server && adb start-server`
- Check device driver (Windows)

### scrcpy Won't Start
- Verify scrcpy.exe path in Settings
- Test scrcpy manually: `scrcpy.exe` in terminal
- Ensure device is connected and authorized
- Check firewall/antivirus blocking scrcpy

### Mistral API Errors
- Verify API key is correct (no extra spaces)
- Check internet connection
- Verify Mistral account has credits
- Try different model (mistral-small-latest)

### Permission Denied (Linux)
- Add user to plugdev group: `sudo usermod -aG plugdev $USER`
- Create udev rules for Android devices
- Reboot after group changes

### Application Won't Start
- Check logs in `logs/app.log`
- Verify all dependencies installed
- Try deleting `.venv` and reinstalling
- Check Python version compatibility

## Next Steps

Once installation is complete:

1. **Read the [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) guide** to understand workflow creation
2. **Complete [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode) for your platform** to teach UI elements
3. **Explore workflow templates** in the `templates/` folder
4. **Configure rate limiting** in Settings to match your comfort level
5. **Review [Safety & Best Practices](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Home#safety--best-practices)**

## Support

For additional help:
- Check [Troubleshooting](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Troubleshooting) page
- Review GitHub Issues
- Join the community discussions

## System Architecture

CraftKontrol SocialWorker consists of:
- **Frontend**: PyQt6 user interface
- **Backend**: Python automation engine
- **Database**: SQLite for history
- **AI**: Mistral API for analysis
- **Device Communication**: ADB protocol
- **Screen Mirroring**: scrcpy process
- **Image Processing**: PIL, Google Vision API
- **OCR**: Tesseract, OCR.Space, Google Vision
