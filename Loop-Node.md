# Loop
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Flow Control](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#1-flow-control-8-nodes) > [Loop](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Loop-Node)

Repeats a sequence of actions a specified number of times.

The Loop node creates an iteration structure that executes a series of connected actions multiple times. This is essential for automating repetitive tasks like scrolling through a social media feed, liking multiple posts, or processing a batch of items. The loop maintains an internal counter and provides iteration information to nodes within the loop body.

**Key characteristics:**
- Configurable iteration count (how many times to repeat)
- Optional delay between iterations for rate limiting
- Two output ports: Loop Body (for repeated actions) and Execute Out (continues after loop completes)
- Automatically provides `{loop_index}` context variable (0-based counting)
- Can be nested within other loops for complex patterns

**How it works:**
1. Loop node receives execution flow
2. Internal counter initialized to 0
3. Loop Body output executes connected actions
4. Actions complete and return to loop
5. Counter increments, delay applied if configured
6. Steps 3-5 repeat until counter reaches iteration limit
7. Execute Out port activates, continuing workflow after loop

**Parameters:**
- **iterations**: Number of times to repeat (default: 10, recommended max: 50)
- **delay_between_loops**: Wait time between iterations in seconds (default: 0.5s, recommended: 0.5-2.0s)

**When to use:**
- Browsing through social media feeds (scroll, analyze, engage, repeat)
- Processing multiple items from a list
- Retrying failed actions with timeout
- Batch operations on content
- Testing workflows with repeated execution

**Best practices:**
- Keep iterations reasonable (max 50) to avoid timeouts
- Always add delays between iterations (minimum 0.5s)
- Monitor rate limits inside loops
- Use Context variables to track progress
- Consider using Condition nodes inside loops to break early on errors

**Common patterns:**
```
Loop(10) → Scroll Down → Wait(1s) → Screenshot → AI Analyze → Condition(quality=='high') → Like
```

This pattern scrolls through 10 videos, analyzes each, and likes high-quality content.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `iterations` | Integer | `10` | Number of times to repeat |
| `delay_between_loops` | Float | `0.5` | Wait time between iterations (seconds) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Loop Body | Execute | Executes for each iteration |
| Execute Out | Execute | Continues after all loops complete |


## Usage Examples

### Example 1: Like 10 Videos

Loop through 10 videos, liking each.

**Workflow:**
```
Start → Loop(10) → Scroll Down → Wait(1s) → Like → End Loop → End
```

### Example 2: Loop with Counter

Track current iteration with context variable.

**Workflow:**
```
Context Set(counter=0) → Loop(10) → Context Get(counter) → Log(Iteration {counter}) → Context Set(counter++) → End
```



## Loop Control

**Iteration Variable:**
- Automatically available as `{loop_index}` (0-based)
- Access via Context Get node

**Breaking Loops:**
- Use Condition node with End to exit early
- Example: `if error_count > 3: → End`

**Best Practices:**
- Keep iterations reasonable (max 50)
- Add delays between iterations
- Monitor rate limits inside loops

## Common Patterns

**Loop with Condition:**
```
Loop(20) → Page Detect → IF success: [actions]
                      → ELSE: End
```

**Nested Loops:**
```
Loop(5) → [outer actions] → Loop(3) → [inner actions] → End Inner → End Outer
```


## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
