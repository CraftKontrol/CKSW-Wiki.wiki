# Pause Video
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Pause Video](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Pause-Video-Node)

Pauses video playback. Essential for TikTok before UI dumps or OCR.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after pause |


## Usage Examples

### Example 1: Pause for Analysis

Pause before taking screenshot.

**Workflow:**
```
Pause Video → Wait(0.5s) → Screenshot → Image Caption → AI Analyze
```



## TikTok Requirement

**Always pause before**:
- UI Dump (avoids empty dumps)
- OCR operations
- Screenshot analysis

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
