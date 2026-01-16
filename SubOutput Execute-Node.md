# SubOutput Execute
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubOutput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubOutput-Execute-Node)

Exit point for execute flow in subgraph - returns control to SubGraph node caller.

The SubOutput Execute node marks the end of subgraph execution and returns flow control back to the parent workflow's SubGraph node. Every subgraph must have at least one SubOutput Execute node (multiple are allowed for different exit paths - success/error, early returns, conditional endpoints). When execution reaches SubOutput Execute, the subgraph terminates, all SubOutput Data values are sent back to the parent, and the main workflow continues from the SubGraph node.

**How it works:**
1. Subgraph execution flows through its logic nodes
2. Reaches SubOutput Execute node (end of a path)
3. Collects all SubOutput Data values from the current execution
4. Terminates subgraph execution
5. Returns control to parent workflow's SubGraph node
6. Parent workflow continues with returned data

**Parameters:**
None - this is a flow control termination node

**Output variables:**
None - terminates subgraph flow and returns to parent

**When to use:**
- **Always:** Every subgraph must have at least one SubOutput Execute
- **Flow termination:** End point for successful subgraph completion
- **Multiple exits:** Place at end of each conditional path for different outcomes
- **Early returns:** Exit subgraph early on error or validation failure

**Common patterns:**

Basic subgraph ending:
```
SubInput Execute →
[... subgraph logic ...]

SubOutput Data(name='result', value={calculated_value}) →
SubOutput Execute  # Return to parent
```

Multiple exit paths:
```
SubInput Execute →
SubInput Data(name='username') →

Open Profile(username={username}) →
Social Extract(data_fields=['followers']) →

Condition({followers} > 10000) →
  SubOutput Data(name='tier', value='high') →
  SubOutput Execute  # Exit path 1
→ Else If({followers} > 1000) →
  SubOutput Data(name='tier', value='medium') →
  SubOutput Execute  # Exit path 2
→ Else →
  SubOutput Data(name='tier', value='low') →
  SubOutput Execute  # Exit path 3
→ End Condition
```

Early return on error:
```
SubInput Execute →
SubInput Data(name='target', required=true) →

# Validate input
Condition({target} == null) →
  Log('ERROR: Missing target parameter') →
  SubOutput Data(name='error', value='Invalid input') →
  SubOutput Data(name='success', value=false) →
  SubOutput Execute  # Early exit
→ End Condition →

# Normal flow continues only if validation passed
Open Profile(username={target}) →
[... rest of logic ...]

SubOutput Data(name='success', value=true) →
SubOutput Execute  # Normal exit
```

Success and error paths:
```
SubInput Execute →
SubInput Data(name='risky_action') →

# Try operation
Condition({risky_action} == 'safe') →
  Like + Follow →
  SubOutput Data(name='status', value='success') →
  SubOutput Data(name='message', value='Action completed') →
  SubOutput Execute  # Success exit
→ Else →
  Log('⚠️ Risky action detected - aborting') →
  SubOutput Data(name='status', value='error') →
  SubOutput Data(name='message', value='Action blocked') →
  SubOutput Execute  # Error exit
→ End Condition
```

With cleanup:
```
SubInput Execute →
[... subgraph logic ...]

# Cleanup before exit
Context Set(variable_name='subgraph_end_time', value=NOW()) →
Log('Subgraph completed') →

SubOutput Data(name='result', value={final_value}) →
SubOutput Data(name='execution_time', value={subgraph_end_time} - {subgraph_start_time}) →
SubOutput Execute
```

Loop with conditional exit:
```
SubInput Execute →
SubInput Data(name='max_attempts') →

Loop(count={max_attempts}) →
  # Try to find target
  Page Detect →
  
  Condition({page_type} == 'target_page') →
    SubOutput Data(name='found', value=true) →
    SubOutput Data(name='attempts', value={loop_index}) →
    SubOutput Execute  # Early exit on success
  → End Condition →
  
  Swipe Up
→ End Loop →

# Only reaches here if loop completes without finding
SubOutput Data(name='found', value=false) →
SubOutput Data(name='attempts', value={max_attempts}) →
SubOutput Execute
```

**Best practices:** Always place at least one SubOutput Execute at the end of subgraph paths, use multiple SubOutput Execute nodes for different exit conditions (success/error paths), place SubOutput Data nodes immediately before SubOutput Execute, ensure ALL execution paths eventually reach a SubOutput Execute (no dead ends), use early returns for validation failures or error conditions, log before SubOutput Execute for debugging, think of SubOutput Execute as 'return' statement in traditional functions, never leave execution paths hanging without SubOutput Execute, combine with SubOutput Data to pass results back to parent, use consistent exit patterns across subgraphs for maintainability.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `label` | String | `Execute Out` | Output label |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

*No output ports*

## Usage Examples

### Example 1: Subgraph End

Complete subgraph and return.

**Workflow:**
```
[subgraph actions] → SubOutput Execute
```



Every subgraph must have at least one SubOutput Execute node.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
