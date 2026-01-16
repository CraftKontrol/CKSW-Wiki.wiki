# CraftKontrol SocialWorker Wiki
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

Welcome to the CraftKontrol SocialWorker documentation. This is a powerful automation system for social media platforms using visual node-based workflows, AI-powered decision making, and intelligent content analysis.

CraftKontrol SocialWorker enables you to create sophisticated automation workflows for platforms like TikTok, Instagram, and Bluesky. Using a visual node editor, you can build complex behaviors that include:
- **AI-powered content analysis** using Mistral AI
- **Intelligent engagement** with likes, follows, and personalized comments
- **Smart detection** of pages, UI elements, and content
- **Human-like behavior** with randomness and rate limiting
- **OCR and image recognition** for advanced interactions
- **Complete history tracking** with analytics and diversity scoring

## Core Features

- **Visual Node Editor** - Build workflows with drag-and-drop nodes
- **Learn Mode** - Teach the system where buttons are on your device
- **AI Integration** - Mistral AI for content analysis and decision making
- **Page Detection** - Automatically detect which screen you're on
- **Rate Limiting** - Built-in safety to avoid platform bans
- **Human-Like Behavior** - Randomized timings and tap positions
- **History & Analytics** - Track all actions with diversity scoring
- **Live Phone Preview** - See your device screen via scrcpy
- **Subgraph System** - Create reusable workflow components
- **Multi-Platform** - Plugin architecture for TikTok, Instagram, Bluesky

## Main Modules

- [**Installation & Setup**](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Installation-Setup) - Get started with CraftKontrol SocialWorker
- [**Node Editor**](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) - Visual workflow creation and execution
- [**Learn Mode**](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode) - Teach UI elements and page detection
- [**Advanced Systems**](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems) - Subgraphs, orchestrator, history analytics
- [**User Interface**](https://github.com/CraftKontrol/CKSW-Wiki/wiki/User-Interface) - Main window, statistics, logs, settings
- [**Core Systems**](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Core-Systems) - ADB, rate limiting, randomness, database
- [**AI Integration**](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Mistral-AI-Integration) - Mistral AI for intelligent automation
- [**Node Categories**](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview) - Overview of all node types

## Getting Started

### 1. Installation
Follow the [Installation & Setup](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Installation-Setup) guide to:
- Install Python 3.10+ and dependencies
- Set up ADB (Android Debug Bridge)
- Configure your device for USB debugging
- Install scrcpy for live phone preview
- Configure Mistral AI API key

### 2. First Connection
Connect your Android device via USB and enable USB debugging. The application will automatically detect your device through ADB.

### 3. Learn Mode
Use [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode) to teach the system where buttons are:
- Like button
- Follow button
- Comment button
- Share button
- Profile button
- Other platform-specific elements

### 4. Create Your First Workflow
Open the [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) and:
1. Add a **Start** node
2. Add a **Scroll Down** node
3. Add a **Like** node
4. Add an **End** node
5. Connect them with wires
6. Click **Execute** to run

### 5. Templates
Load pre-built workflow templates from the `templates/` folder:
- `basic_like_scroll.json` - Simple like and scroll workflow
- `smart_ai_engagement.json` - AI-powered selective engagement
- `follower_growth.json` - AI-driven follower growth
- `screenshot_gallery.json` - Quality content collection
- `research_mode.json` - Observation and analysis

## Node Categories

### Flow Control
[Start](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Start), [End](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-End), [Loop](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Loop), [Condition](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Condition), [Fork](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Fork), [Join](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Join), [Wait](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Wait), [Pass Through](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-PassThrough)

### Phone Actions
[Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Tap), [Swipe](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Swipe), [Scroll Up/Down](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Scroll-Down), [Screenshot](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Screenshot), [UI Dump](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-UI-Dump), [Open/Exit App](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Open-App), [Unlock Phone](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Unlock-Phone), [Anchor Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Anchor-Tap), [OCR Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-OCR-Tap)

### Social Actions
[Like](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Like), [Follow](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Follow), [Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Comment), [Post Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Post-Comment), [Share](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Share), [Pause Video](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Pause-Video), [Open/Close Comments](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Open-Comments)

### AI Nodes
[AI Analyze](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-AI-Analyze), [AI Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-AI-Comment), [AI Decision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-AI-Decision), [Content Classifier](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Content-Classifier)

### Data Nodes
[Context Set/Get](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Context-Set), [History Load/Save](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-History-Load), [Orchestrator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Orchestrator), [Log](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Log)

### UI Detection
[Page Detect](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Page-Detect), [UI Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-UI-Search), [Anchor Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Anchor-Extract), [Text Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Text-Search)

### OCR & Vision
[OCR](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-OCR), [Image Caption](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Image-Caption), [Text Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Text-Extract)

### Text Processing
[Text Input](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Text-Input), [Merge Text](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Merge-Text), [Tags Finder](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Tags-Finder), [Comment Selector](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Comment-Selector)

### SubGraphs
[SubGraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-SubGraph), [SubInput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-SubInput-Execute), [SubInput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-SubInput-Data), [SubOutput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-SubOutput-Execute), [SubOutput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-SubOutput-Data)

## Safety & Best Practices

### Rate Limiting
CraftKontrol SocialWorker includes built-in rate limiting to prevent platform bans:
- Configurable hourly and daily action limits
- Per-action cooldowns
- Global action spacing
- Platform-specific limit profiles

### Human-Like Behavior
The Randomness Engine ensures your automation looks natural:
- Random tap position offsets (±10px)
- Variable wait times with Gaussian distribution
- Scroll position variation
- Action probability randomization

### Emergency Stop
Press **Ctrl+Shift+Esc** at any time to immediately stop workflow execution.

## Troubleshooting

Common issues and solutions:

- **Device not detected**: Enable USB debugging in Developer Options
- **scrcpy won't start**: Check that scrcpy.exe path is correct in settings
- **Actions fail**: Run Learn Mode to update element positions
- **AI errors**: Verify Mistral API key in settings
- **Rate limit errors**: Adjust limits in Settings → Rate Limiting

For more help, see [Troubleshooting](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Troubleshooting).

## System Requirements

- **OS**: Windows 10/11, Linux, macOS
- **Python**: 3.10 or higher
- **Android Device**: Android 7.0+ with USB debugging enabled
- **RAM**: 4GB minimum, 8GB recommended
- **Disk**: 500MB for application + space for screenshots/logs

## Credits

**CraftKontrol SocialWorker**  
Version 1.000  
© 2025 Arnaud Cassone / Artcraft Visuals  
Licensed under MIT License

**Technologies:**
- PyQt6 - User interface
- Mistral AI - Content analysis and decision making
- ADB (Android Debug Bridge) - Device communication
- scrcpy - Phone screen mirroring
- Google Vision API - Image captioning and OCR
- Tesseract OCR - Text recognition
- SQLite - Database storage
