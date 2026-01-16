# Node Categories Overview
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)

Quick reference for all 56 node types organized by category.

## Category Colors

Each category uses a distinct color for visual identification:

| Category | Color | Hex Code | Purpose |
|----------|-------|----------|---------|
| **Flow Control** | Orange | `#FF6600` | Workflow structure |
| **Phone Actions** | Blue | `#0066FF` | Basic device actions |
| **Social Actions** | Purple | `#9966FF` | Social media interactions |
| **AI Nodes** | Pink | `#FF66CC` | AI-powered operations |
| **Data Nodes** | Green | `#66CC66` | Data management |
| **UI Detection** | Cyan | `#66CCFF` | UI element finding |
| **OCR/Vision** | Yellow | `#FFCC00` | Image and text recognition |
| **Text Processing** | Lime | `#CCFF66` | Text manipulation |
| **Subgraph** | Gray | `#999999` | Modular workflows |

## Port Types

**Execute Ports** (Triangle icon):
- Control flow between nodes
- Determines execution order
- Orange connection lines

**Data Ports** (Circle icon):
- Pass data between nodes
- Variables and values
- Blue connection lines

## 1. Flow Control (8 nodes)

Controls workflow execution order.

- **[Start](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Start-Node)**: Entry point
- **[End](https://github.com/CraftKontrol/CKSW-Wiki/wiki/End-Node)**: Exit point
- **[Loop](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Loop-Node)**: Repeat actions
- **[Condition](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Condition-Node)**: If/else logic
- **[Fork](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Fork-Node)**: Split to parallel paths
- **[Join](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Join-Node)**: Merge paths
- **[Wait](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Wait-Node)**: Delay execution
- **[PassThrough](https://github.com/CraftKontrol/CKSW-Wiki/wiki/PassThrough-Node)**: Documentation spacer

**Common Use:** Start → Loop(10) → [actions] → Wait(2s) → End

## 2. Phone Actions (12 nodes)

Basic Android device control.

- **[Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Tap-Node)**: Click coordinates
- **[Swipe](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Swipe-Node)**: Gesture
- **[Scroll Up](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Scroll-Up-Node)**: Scroll upward
- **[Scroll Down](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Scroll-Down-Node)**: Scroll downward
- **[Screenshot](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Screenshot-Node)**: Capture screen
- **[UI Dump](https://github.com/CraftKontrol/CKSW-Wiki/wiki/UI-Dump-Node)**: Export hierarchy
- **[Open App](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-App-Node)**: Launch app
- **[Exit App](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Exit-App-Node)**: Close app
- **[Unlock Phone](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Unlock-Phone-Node)**: Wake and unlock
- **[Anchor Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Anchor-Tap-Node)**: Tap learned element
- **[OCR Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/OCR-Tap-Node)**: Tap text via OCR
- **[Open Profile](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Profile-Node)**: Open user profile

**Common Use:** Open App(TikTok) → Wait(3s) → Scroll Down → Anchor Tap(like_icon)

## 3. Social Actions (9 nodes)

Platform-specific social interactions.

- **[Like](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Like-Node)**: Like content
- **[Follow](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Follow-Node)**: Follow user
- **[Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Node)**: Write comment
- **[Post Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Post-Comment-Node)**: Submit comment
- **[Share](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Share-Node)**: Share content
- **[Pause Video](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Pause-Video-Node)**: Pause playback
- **[Open Comments](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Comments-Node)**: Open comments section
- **[Close Comments](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Close-Comments-Node)**: Close comments
- **[Open Description](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Description-Node)**: View full description

**Common Use:** Loop → Pause Video → AI Analyze → AI Decision → [Like or Comment]

## 4. AI Nodes (4 nodes)

Intelligent content processing.

- **[AI Analyze](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Analyze-Node)**: Classify content
- **[AI Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Node)**: Generate comment
- **[AI Decision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Node)**: Choose action
- **[Content Classifier](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Content-Classifier-Node)**: Categorize content

**Common Use:** Screenshot → Image Caption → AI Analyze → AI Decision(like/skip/comment)

## 5. Data Nodes (6 nodes)

Variable and context management.

- **[Context Set](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Context-Set-Node)**: Store variable
- **[Context Get](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Context-Get-Node)**: Retrieve variable
- **[History Load](https://github.com/CraftKontrol/CKSW-Wiki/wiki/History-Load-Node)**: Load past actions
- **[History Save](https://github.com/CraftKontrol/CKSW-Wiki/wiki/History-Save-Node)**: Save action
- **[Orchestrator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Orchestrator-Node)**: Multi-action coordinator
- **[Log](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Log-Node)**: Print to console

**Common Use:** Context Set(counter=0) → Loop → Context Get(counter) → [actions]

## 6. UI Detection (5 nodes)

Find and analyze UI elements.

- **[Page Detect](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Page-Detect-Node)**: Identify current page
- **[UI Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/UI-Search-Node)**: Find element by properties
- **[Anchor Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Anchor-Extract-Node)**: Get learned element coords
- **[Text Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Search-Node)**: Find text in UI
- **[Social Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Social-Extract-Node)**: Extract social metrics

**Common Use:** Page Detect → Condition(if for_you_feed) → [continue workflow]

## 7. OCR/Vision (3 nodes)

Image and text recognition.

- **[OCR](https://github.com/CraftKontrol/CKSW-Wiki/wiki/OCR-Node)**: Extract text from image
- **[Image Caption](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Image-Caption-Node)**: Describe image content
- **[Text Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Extract-Node)**: Pull text from region

**Common Use:** Screenshot → Image Caption → AI Analyze → AI Decision

## 8. Text Processing (4 nodes)

Manipulate text data.

- **[Text Input](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Input-Node)**: Type text
- **[Merge Text](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Merge-Text-Node)**: Combine strings
- **[Tags Finder](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Tags-Finder-Node)**: Extract hashtags
- **[Comment Selector](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Selector-Node)**: Pick best comment

**Common Use:** AI Comment → Comment Selector → Text Input → Post Comment

## 9. Subgraph (5 nodes)

Modular workflow components.

- **[SubGraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubGraph-Node)**: Call subgraph
- **[SubInput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubInput-Execute-Node)**: Entry point (flow)
- **[SubInput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubInput-Data-Node)**: Input parameter
- **[SubOutput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubOutput-Execute-Node)**: Exit point (flow)
- **[SubOutput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubOutput-Data-Node)**: Return value

**Common Use:** SubInput → [reusable logic] → SubOutput

## Quick Reference Table

| Task | Recommended Nodes |
|------|-------------------|
| Simple like workflow | Start → Open App → Scroll Down → Like → End |
| AI-powered commenting | Screenshot → Image Caption → AI Analyze → AI Comment → Text Input → Post Comment |
| Conditional liking | Page Detect → Condition → Fork → [like path] / [skip path] → Join |
| Loop with counter | Context Set(i=0) → Loop → Context Get(i) → [actions] → Context Set(i++) |
| Content analysis | Screenshot → Image Caption → AI Analyze → Context Set(category) |
| Profile engagement | Open Profile → UI Search(follow_btn) → Anchor Tap → Wait(1s) |

## Best Practices

**Workflow Structure:**
- Always start with Start node
- Always end with End node
- Use Wait nodes between actions (min 0.5s)
- Check rate limits with Log nodes

**Error Handling:**
- Use Condition nodes for validation
- Fork/Join for fallback paths
- Page Detect before platform-specific actions

**Performance:**
- Limit Loop iterations (max 50)
- Use Context variables instead of repeated nodes
- Reuse subgraphs for common patterns

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) - Creating workflows
- [Advanced Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems) - Subgraphs
- [Core Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Core-Systems) - Backend details
