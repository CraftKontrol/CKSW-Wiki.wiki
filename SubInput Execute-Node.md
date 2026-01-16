# SubInput Execute
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubInput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubInput-Execute-Node)

Entry point for execute flow in subgraph - place at start of subgraph workflow.

The SubInput Execute node is the mandatory starting point for any subgraph workflow, equivalent to a 'Start' node but specifically for subgraphs. When a SubGraph node calls your subgraph file, execution begins at SubInput Execute and flows through your subgraph logic. This node doesn't have parameters or outputs - it simply marks where subgraph execution begins and ensures proper flow control handoff from the parent workflow to the subgraph.

**How it works:**
1. Parent workflow reaches a SubGraph node
2. Subgraph file is loaded into memory
3. SubInput Execute node activates, initiating subgraph flow
4. Execution proceeds to connected nodes (typically SubInput Data nodes, then logic)
5. Subgraph executes until reaching SubOutput Execute
6. Control returns to parent workflow's SubGraph node

**Parameters:**
None - this is a flow control marker node

**Output variables:**
None - triggers execution flow only

**When to use:**
- **Always:** Every subgraph file must start with SubInput Execute
- **Flow initiation:** First node in subgraph, before any SubInput Data nodes
- **Entry point:** Single entry point for subgraph (can't have multiple SubInput Execute nodes)

**Common patterns:**

Basic subgraph structure:
```
SubInput Execute →
SubInput Data(name='parameter1') →
SubInput Data(name='parameter2') →

[... subgraph logic ...]

SubOutput Data(name='result') →
SubOutput Execute
```

With immediate data inputs:
```
SubInput Execute →
SubInput Data(name='username') →
SubInput Data(name='action_type') →

# Use inputs immediately
Open Profile(username={username}) →
Condition({action_type} == 'like') →
  Like
→ Else If({action_type} == 'follow') →
  Follow
→ End Condition →

SubOutput Execute
```

Multiple execution paths:
```
SubInput Execute →
SubInput Data(name='mode') →

# Branch based on input
Condition({mode} == 'quick') →
  [... quick path logic ...] →
  SubOutput Execute
→ Else If({mode} == 'detailed') →
  [... detailed path logic ...] →
  SubOutput Execute
→ End Condition
```

With initialization:
```
SubInput Execute →

# Initialize subgraph state
Context Set(variable_name='subgraph_start_time', value=NOW()) →
Log('Subgraph started') →

SubInput Data(name='target') →
SubInput Data(name='config') →

[... subgraph logic ...]

SubOutput Execute
```

Error handling:
```
SubInput Execute →
SubInput Data(name='risky_parameter') →

# Validate inputs
Condition({risky_parameter} == null) →
  Log('ERROR: Missing required parameter') →
  SubOutput Data(name='error', value='Invalid input') →
  SubOutput Execute  # Early exit
→ End Condition →

[... normal subgraph logic ...]

SubOutput Execute
```

**Best practices:** Always place SubInput Execute as the absolute first node in subgraphs, connect directly to SubInput Data nodes (receive parameters first), only use one SubInput Execute per subgraph (single entry point), never delete SubInput Execute (subgraph won't be callable), don't put complex logic directly after SubInput Execute (data nodes come first), use for clean entry point (parent workflow → SubInput Execute → subgraph logic), think of it as 'main()' function in traditional programming, combine with SubOutput Execute to form complete subgraph flow boundary, document subgraph purpose in comment node near SubInput Execute.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `label` | String | `Execute In` | Input label |


## Input Ports

*No input ports*

## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Starts subgraph execution |


## Usage Examples

### Example 1: Subgraph Start

Begin subgraph workflow.

**Workflow:**
```
SubInput Execute → [subgraph actions] → SubOutput Execute
```



Every subgraph must have at least one SubInput Execute node.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
