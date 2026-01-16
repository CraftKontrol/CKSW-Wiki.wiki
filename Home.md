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
[Start](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Start-Node), [End](https://github.com/CraftKontrol/CKSW-Wiki/wiki/End-Node), [Loop](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Loop-Node), [Condition](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Condition-Node), [Fork](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Fork-Node), [Join](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Join-Node), [Wait](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Wait-Node), [Pass Through](https://github.com/CraftKontrol/CKSW-Wiki/wiki/PassThrough-Node)

### Phone Actions
[Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Tap-Node), [Swipe](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Swipe-Node), [Scroll Up/Down](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Scroll-Down-Node), [Screenshot](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Screenshot-Node), [UI Dump](https://github.com/CraftKontrol/CKSW-Wiki/wiki/UI-Dump-Node), [Open/Exit App](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-App-Node), [Unlock Phone](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Unlock-Phone-Node), [Anchor Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Anchor-Tap-Node), [OCR Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/OCR-Tap-Node)

### Social Actions
[Like](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Like-Node), [Follow](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Follow-Node), [Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Node), [Post Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Post-Comment-Node), [Share](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Share-Node), [Pause Video](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Pause-Video-Node), [Open/Close Comments](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Comments-Node)

### AI Nodes
[AI Analyze](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Analyze-Node), [AI Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Node), [AI Decision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Node), [Content Classifier](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Content-Classifier-Node)

### Data Nodes
[Context Set/Get](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Context-Set-Node), [History Load/Save](https://github.com/CraftKontrol/CKSW-Wiki/wiki/History-Load-Node), [Orchestrator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Orchestrator-Node), [Log](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Log-Node)

### UI Detection
[Page Detect](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Page-Detect-Node), [UI Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/UI-Search-Node), [Anchor Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Anchor-Extract-Node), [Text Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Search-Node)

### OCR & Vision
[OCR](https://github.com/CraftKontrol/CKSW-Wiki/wiki/OCR-Node), [Image Caption](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Image-Caption-Node), [Text Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Extract-Node)

### Text Processing
[Text Input](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Input-Node), [Merge Text](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Merge-Text-Node), [Tags Finder](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Tags-Finder-Node), [Comment Selector](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Selector-Node)

### SubGraphs
[SubGraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubGraph-Node), [SubInput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubInput-Execute-Node), [SubInput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubInput-Data-Node), [SubOutput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubOutput-Execute-Node), [SubOutput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubOutput-Data-Node)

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
