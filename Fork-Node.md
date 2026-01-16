# Fork
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Flow Control](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#1-flow-control-8-nodes) > [Fork](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Fork-Node)

Splits execution into multiple parallel paths.

The Fork node divides a single execution flow into 2-3 parallel paths that execute simultaneously. This is useful when you need to perform multiple independent actions at the same time, like liking a post while also following the creator, or capturing a screenshot while extracting UI data. Fork enables concurrent operations without waiting for each action to complete sequentially.

**Key characteristics:**
- Creates 2-3 parallel execution paths
- All paths execute simultaneously (non-blocking)
- Typically used with Join node to merge paths back together
- No configurable parameters
- Useful for time optimization and parallel processing

**How it works:**
1. Fork node receives execution flow
2. Immediately activates all output ports simultaneously
3. Connected nodes on each path execute in parallel
4. Each path progresses independently
5. If followed by Join node, execution waits for all paths to complete

**When to use:**
- Performing multiple independent actions simultaneously
- Optimizing workflow execution time
- Parallel data collection (screenshot + UI dump)
- Multi-action engagement (like + follow)
- Gathering data from multiple sources concurrently

**Important notes:**
- Paths should be independent (no shared resources)
- Race conditions possible if paths modify same data
- Use Join node to synchronize paths before continuing
- Not all actions benefit from parallelization (sequential actions still need proper ordering)

**Common patterns:**
```
Fork → Path1: Like
     → Path2: Follow
     → Path3: Screenshot → Join → Continue workflow
```

This executes like, follow, and screenshot simultaneously, then continues once all complete.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Path 1 | Execute | First parallel path |
| Path 2 | Execute | Second parallel path |
| Path 3 | Execute | Third parallel path (optional) |


## Usage Examples

### Example 1: Parallel Actions

Execute like and follow simultaneously.

**Workflow:**
```
Fork → Path1: Like
      → Path2: Follow → Join
```



Use Join node to merge paths back together.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
