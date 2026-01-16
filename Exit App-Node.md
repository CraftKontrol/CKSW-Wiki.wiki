# Exit App
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Exit App](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Exit-App-Node)

Force stops an application.

The Exit App node forcibly terminates an Android application, completely stopping all its processes and clearing it from memory. This is equivalent to using Android Settings → Apps → Force Stop. It's useful for cleanup at the end of workflows, resetting app state, clearing memory, or handling unresponsive apps.

**Key characteristics:**
- Complete process termination (not just background)
- Clears app from memory
- Stops all background services
- Resets app state to fresh launch
- Stronger than Home button (which just backgrounds app)

**How it works:**
1. Exit App node receives execution flow
2. Sends ADB force-stop command with package name
3. Android system kills all app processes
4. Clears app from recent apps list
5. Frees memory used by app
6. Returns success status
7. Execution continues

**Parameters:**
- **package**: Package name of app to stop (default: 'com.zhiliaoapp.musically')

**When to use:**
- End of automation workflows for cleanup
- Before relaunching app to reset state
- Clearing app errors or stuck states
- Freeing device memory
- Ensuring clean app state for next run
- After workflow errors or exceptions

**Exit App vs Home Button:**
- **Home button**: App still running in background, maintains state
- **Exit App**: Complete termination, fresh state on next launch
- Use Exit App for true cleanup
- Use Home if you want to preserve app state

**Best practices:**
- Place before End node in workflows
- Use after completing all app interactions
- Don't exit if you plan to return to app immediately
- Add to error handling paths
- Consider app restart time if exiting/reopening frequently

**Cleanup workflow pattern:**
```
[workflow actions] → 
Context Set(completed=true) →
History Save →
Exit App('com.zhiliaoapp.musically') → 
Wait(1s) →
End
```

**Error recovery pattern:**
```
[action that might fail] →
Condition(success==false) →
    TRUE: Exit App → Wait(2s) → Open App → [retry] →
    FALSE: [continue] →
```

Force quit and restart app to recover from errors.

**Common patterns:**
```
Start → Open App → [automation workflow] → 
Exit App → End
```

Simple workflow with clean entry and exit.

```
Loop(5) → [session] → Exit App → Wait(5s) → Open App → Wait(3s) → End
```

Multiple sessions with fresh app states between each.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `package` | String | `com.zhiliaoapp.musically` | App package name |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after app closes |


## Usage Examples

### Example 1: Clean Exit

Properly close app after workflow.

**Workflow:**
```
[actions] → Exit App → End
```



Force stops app (similar to Android Settings → Force Stop).

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
