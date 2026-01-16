# PassThrough
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Flow Control](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#1-flow-control-8-nodes) > [PassThrough](https://github.com/CraftKontrol/CKSW-Wiki/wiki/PassThrough-Node)

Passes execution through without any action. Used for visual workflow organization and documentation.

The PassThrough node is a utility node that does nothing functionally - it simply passes execution from input to output immediately. Its purpose is entirely organizational: it helps you structure and document complex workflows by acting as visual markers, section dividers, or labeled waypoints. This makes workflows easier to read, understand, and maintain.

**Key characteristics:**
- Zero functional impact (pure pass-through)
- Optional label parameter for documentation
- Instantaneous execution (no delay)
- Useful for visual workflow organization
- Helps with debugging by marking execution points

**How it works:**
1. PassThrough node receives execution flow
2. Immediately activates output port (no processing)
3. Optional label displays on canvas for documentation
4. Execution continues without any side effects

**Parameters:**
- **label**: Documentation text displayed on node (default: empty)

**When to use:**
- Marking workflow phases (SETUP, MAIN LOOP, CLEANUP)
- Adding comments/notes to complex workflows
- Creating visual separation between sections
- Documenting decision points or important junctions
- Debugging execution flow (add logs to passthrough to track progress)
- Organizing large workflows for readability

**Best practices:**
- Use descriptive labels (e.g., "START FEED BROWSING", "ERROR HANDLING SECTION")
- Place at section boundaries for clear visual organization
- Use consistent naming conventions across workflows
- Can be connected to Log nodes for execution tracking
- Don't overuse - too many can clutter the canvas

**Common patterns:**
```
Start → PassThrough('=== INITIALIZATION ===') → Unlock Phone → Open App → 
PassThrough('=== MAIN LOOP ===') → Loop(10) → [actions] → 
PassThrough('=== CLEANUP ===') → Exit App → End
```

This creates clear visual sections in a complex workflow.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `label` | String | `` | Documentation text |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Passes execution through |


## Usage Examples

### Example 1: Section Marker

Label workflow sections for clarity.

**Workflow:**
```
Start → PassThrough('SETUP PHASE') → [setup] → PassThrough('MAIN LOOP') → Loop
```



Purely for documentation, has no runtime effect.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
