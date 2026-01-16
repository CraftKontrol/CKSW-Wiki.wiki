# Node Editor
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)

Visual workflow creation system for building automation sequences using drag-and-drop nodes.

The Node Editor is the heart of CraftKontrol SocialWorker, allowing you to:
- **Build workflows visually** with drag-and-drop nodes
- **Connect nodes** with wires to define execution flow
- **Execute workflows** with real-time progress tracking
- **Save and load** workflow templates
- **Debug workflows** with execution dialog feedback
- **Create subgraphs** for reusable components
- **Organize complex logic** with tabs and nested graphs

## Features

- **56 Node Types** across 9 categories
- **Visual Connections** with execution and data flow
- **Multiple Tabs** for organizing complex workflows
- **Real-Time Execution** with progress tracking
- **Template Library** with pre-built workflows
- **Subgraph Support** for modular design
- **Context Variables** for data sharing between nodes
- **Fork/Join Parallelism** for concurrent execution
- **Undo/Redo** for workflow editing
- **Copy/Paste** nodes between tabs
- **Search and Filter** to find nodes quickly

## Interface Overview

### Main Components

**Toolbar** (Top)
- Add Node button (opens node palette)
- Execute button (runs workflow)
- Stop button (emergency stop)
- Load/Save buttons (templates)
- Clear button (remove all nodes)
- Zoom controls

**Node Palette** (Left)
- Searchable node list
- Organized by category
- Color-coded by function
- Drag to canvas to add

**Canvas** (Center)
- Infinite scrollable workspace
- Pan with middle mouse / space+drag
- Zoom with mouse wheel
- Grid snapping (optional)

**Properties Panel** (Right)
- Selected node parameters
- Input fields for configuration
- Help text for each parameter

**Status Bar** (Bottom)
- Execution status
- Node count
- Zoom level
- Device connection status

## Node Categories

### Flow Control (Green)
Control workflow execution order:
- **Start** - Entry point
- **End** - Termination
- **Loop** - Repeat actions
- **Condition** - Branch based on criteria
- **Fork** - Parallel execution
- **Join** - Synchronize branches
- **Wait** - Delay execution
- **Pass Through** - Organization placeholder

### Phone Actions (Blue)
Device interaction nodes:
- **Tap** - Touch screen at coordinates
- **Swipe** - Gesture in direction
- **Scroll Up/Down** - Navigate content
- **Screenshot** - Capture screen
- **UI Dump** - Export UI hierarchy
- **Open/Exit App** - Launch/close applications
- **Unlock Phone** - Wake and unlock device
- **Anchor Tap** - Tap UI element by ID
- **OCR Tap** - Tap text found by OCR

### Social Actions (Purple)
Platform-specific interactions:
- **Like** - Like post/video
- **Follow** - Follow user
- **Comment** - Open comment input
- **Post Comment** - Submit comment text
- **Share** - Share content
- **Pause Video** - Pause/play video
- **Open/Close Comments** - Comments section
- **Open Profile** - View user profile

### AI Nodes (Orange)
Mistral AI integration:
- **AI Analyze** - Content analysis
- **AI Comment** - Generate comments
- **AI Decision** - Make decisions
- **Content Classifier** - Classify content

### Data Nodes (Yellow)
Variable and data management:
- **Context Set** - Store variable
- **Context Get** - Retrieve variable
- **History Load** - Load action history
- **History Save** - Save to database
- **Orchestrator** - Advanced coordinator
- **Log** - Console logging

### UI Detection (Cyan)
Screen and element detection:
- **Page Detect** - Identify current page
- **UI Search** - Find UI elements
- **Anchor Extract** - Extract text from anchors
- **Text Search** - Search text in UI dump

### OCR & Vision (Magenta)
Optical character recognition:
- **OCR** - Extract text from image
- **Image Caption** - Generate image description
- **Text Extract** - Pattern extraction

### Text Processing (Teal)
Text manipulation nodes:
- **Text Input** - Type text
- **Merge Text** - Concatenate strings
- **Tags Finder** - Extract hashtags
- **Comment Selector** - Pick from list

### SubGraphs (Gray)
Modular workflow components:
- **SubGraph** - Execute external workflow
- **SubInput Execute/Data** - Subgraph inputs
- **SubOutput Execute/Data** - Subgraph outputs

## Creating Your First Workflow

### Example: Simple Like & Scroll

1. **Add Start Node**
   - Click "Add Node" button
   - Search for "Start"
   - Click to add to canvas

2. **Add Loop Node**
   - Add "Loop" node
   - Set iterations to 10
   - Connect Start → Loop

3. **Add Scroll Down**
   - Add "Scroll Down" node inside loop
   - Connect Loop → Scroll Down

4. **Add Wait Node**
   - Add "Wait" node
   - Set to 2 seconds
   - Connect Scroll Down → Wait

5. **Add Like Node**
   - Add "Like" node
   - Connect Wait → Like

6. **Add End Node**
   - Add "End" node
   - Connect Like → Loop (loop back)
   - Connect Loop "Done" → End

7. **Execute**
   - Click Execute button
   - Watch execution dialog for progress

## Node Connections

### Port Types

**Execute Ports** (Triangle)
- Control flow execution order
- Only one output can execute at a time
- Follow left-to-right, top-to-bottom

**Data Ports** (Circle)
- Pass data between nodes
- Multiple connections allowed
- Data flows when node executes

### Connection Rules

- **Execute Out** → **Execute In**: Flow control
- **Data Out** → **Data In**: Data transfer
- Cannot connect Execute to Data (or vice versa)
- Cannot create circular dependencies (detection built-in)
- Multiple data outputs can connect to one input

### Wire Colors

- **White**: Execute connections
- **Yellow**: Data connections
- **Red**: Error/invalid connection

## Node Parameters

Each node type has configurable parameters shown in the Properties Panel when selected.

### Common Parameters

- **Title**: Display name (editable)
- **Enabled**: Skip node if disabled
- **Break on Error**: Stop workflow on failure
- **Log Output**: Write to console

### Parameter Types

- **String**: Text input
- **Integer**: Whole numbers
- **Float**: Decimal numbers
- **Boolean**: Checkbox (true/false)
- **Enum**: Dropdown selection
- **File Path**: Browse for file
- **Color**: Color picker

## Context Variables

Variables shared across the entire workflow execution.

### Setting Variables

Use **Context Set** node:
```
key: post_url
value: https://tiktok.com/@user/video/123
```

### Getting Variables

Use **Context Get** node or reference in other nodes:
```
{post_url}  # References stored variable
```

### Built-in Variables

- `page_type` - Current detected page
- `page_confidence` - Page detection confidence
- `last_screenshot` - Most recent screenshot path
- `iteration_count` - Current loop iteration
- `execution_start_time` - Workflow start timestamp

## Execution

### Running Workflows

1. Click **Execute** button
2. **Execution Dialog** opens showing progress
3. Watch nodes turn green (success) or red (error)
4. View real-time log output
5. Click **Stop** to halt execution

### Execution Dialog

Shows:
- Current node being executed
- Node execution history
- Output messages
- Variable values
- Error details
- Execution time

### Emergency Stop

- Click **Stop** button in dialog
- Press **Ctrl+Shift+Esc** (global hotkey)
- Both immediately halt workflow

## Templates

### Loading Templates

1. Click **Load** button
2. Browse to `templates/` folder
3. Select `.json` file
4. Click **Open**

### Saving Templates

1. Click **Save** button
2. Choose location and filename
3. Click **Save**

### Pre-built Templates

**basic_like_scroll.json**
- Simple engagement workflow
- Scrolls and likes posts
- Good for beginners

**smart_ai_engagement.json**
- AI-powered selective engagement
- Analyzes content before acting
- Makes intelligent decisions

**follower_growth.json**
- Strategic follower growth
- AI-driven follow decisions
- Balances engagement types

**screenshot_gallery.json**
- Quality content collection
- Takes screenshots of interesting posts
- Organizes by category

**research_mode.json**
- Observation workflow
- Collects data without engaging
- Analytics focus

## Advanced Features

### Subgraphs

Create reusable workflow components:

1. Create main workflow
2. Create subgraph file with SubInput/SubOutput nodes
3. Add SubGraph node to main workflow
4. Configure subgraph file path
5. Connect to SubGraph ports

**Benefits:**
- Reusable logic
- Cleaner main workflow
- Easier maintenance
- Team collaboration

### Fork/Join Parallelism

Execute multiple branches simultaneously:

1. Add **Fork** node after start
2. Create multiple branches
3. Add **Join** node at end
4. Connect all branches to Join

**Use Cases:**
- Parallel data gathering
- Concurrent API calls
- Multi-step preparation

### Orchestrator Node

Advanced multi-action coordinator for complex sequences:

- Execute multiple social actions in one node
- Built-in decision logic
- History-aware choices
- Balancing strategies

## Tips & Best Practices

### Organization

- **Use descriptive node titles** for clarity
- **Group related nodes** visually
- **Add comments** using Pass Through nodes
- **Use tabs** for different workflows
- **Color-code connections** mentally

### Performance

- **Minimize screenshot nodes** (slow operation)
- **Use wait nodes** to pace execution
- **Batch similar actions** in loops
- **Cache UI dumps** when possible

### Debugging

- **Enable logging** on key nodes
- **Use Pass Through nodes** as breakpoints
- **Check execution dialog** for errors
- **Test small sections** before full workflow
- **Use Context Get** nodes to inspect variables

### Safety

- **Set reasonable loop limits** (max 100)
- **Add wait times** between actions
- **Use rate limiting** in settings
- **Test with short runs** first
- **Monitor execution** don't run unattended

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+N | Add node |
| Ctrl+S | Save workflow |
| Ctrl+O | Load workflow |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Ctrl+C | Copy selected nodes |
| Ctrl+V | Paste nodes |
| Del | Delete selected |
| Ctrl+A | Select all |
| Ctrl+F | Search nodes |
| Space+Drag | Pan canvas |
| Mouse Wheel | Zoom |
| Ctrl+0 | Reset zoom |
| F5 | Execute workflow |
| Esc | Stop execution |

## Troubleshooting

### Node Won't Execute

- Check all required inputs are connected
- Verify learned elements exist (for social actions)
- Ensure device is connected
- Check logs for error messages

### Connection Won't Create

- Verify port types match (Execute→Execute, Data→Data)
- Check for circular dependencies
- Ensure source and target are different nodes

### Workflow Execution Fails

- Check device connection
- Verify app is open on device
- Run Learn Mode to update element positions
- Check rate limits in settings
- Review execution dialog errors

### Performance Issues

- Reduce screenshot frequency
- Increase wait times
- Close other applications
- Check device battery/performance
- Simplify complex workflows

### Data Not Passing Between Nodes

- Verify data port connections
- Check Context Set/Get key names match
- Ensure source node executed successfully
- Use Log nodes to inspect data flow

## Node Editor Settings

Configure in **Settings Tab → UI → Node Editor**:

| Setting | Description | Default |
|---------|-------------|---------|
| Grid Size | Snap-to-grid spacing | 20 |
| Auto Save | Save on execute | true |
| Show Grid | Display grid lines | true |
| Animate Connections | Flowing connection animation | true |
| Execution Speed | Node execution delay (ms) | 100 |
| Max Undo Levels | Undo history depth | 50 |

## Next Steps

- Explore [Node Categories](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview) for detailed node documentation
- Review [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode) to configure platform elements
- Check [Advanced Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems) for subgraphs and orchestrator
- Read individual node pages for parameter details
