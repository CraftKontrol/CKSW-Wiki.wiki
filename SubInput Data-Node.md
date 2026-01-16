# SubInput Data
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubInput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubInput-Data-Node)

Data input parameter for subgraph - receives values from SubGraph node caller.

The SubInput Data node acts as a named parameter receiver in subgraphs, capturing input data passed from the parent workflow's SubGraph node. When you call a subgraph with inputs={username: '@user', count: 5}, each SubInput Data node with matching names receives those values and makes them available as variables throughout the subgraph. This enables parameterized, reusable subgraphs that behave like functions with arguments.

**How it works:**
1. Parent workflow executes SubGraph node with inputs object
2. Subgraph loads and execution reaches SubInput Data nodes
3. Each SubInput Data node receives the value matching its 'name' parameter
4. Value is available as {variable_name} throughout the subgraph
5. Multiple SubInput Data nodes can receive different parameters
6. Missing inputs default to null or specified default value

**Parameters:**
- **name** (string): Parameter name - must match key in SubGraph inputs object
- **type** (dropdown): 'auto', 'string', 'number', 'boolean', 'object', 'array'
- **default_value** (any): Value to use if input is not provided (optional)
- **required** (boolean): Throw error if input is missing (default: false)

**Output variables:**
- **{value}**: The received input value (accessible via SubInput Data node name or output variable)

**When to use:**
- **Subgraph parameters:** Every input your subgraph needs from the parent workflow
- **Data passing:** Usernames, thresholds, configuration, context, any variable data
- **Flexibility:** Make subgraphs work with different data each time they're called
- **Type safety:** Validate input types with type parameter

**Common patterns:**

Basic parameter receiving:
```
# Parent workflow
SubGraph(
  subgraph_file='profile_check.json',
  inputs={
    username: '@johndoe',
    min_followers: 1000
  }
)

# profile_check.json subgraph
SubInput Execute →
SubInput Data(name='username', type='string', required=true) →
SubInput Data(name='min_followers', type='number', default_value=500) →

Open Profile(username={username}) →
Social Extract(data_fields=['followers']) →

Condition({followers} >= {min_followers}) →
  SubOutput Data(name='qualified', value=true)
→ Else →
  SubOutput Data(name='qualified', value=false)
→ End Condition →

SubOutput Execute
```

With defaults and validation:
```
SubInput Execute →
SubInput Data(
  name='engagement_mode',
  type='string',
  default_value='normal',
  required=false
) →
SubInput Data(
  name='target_count',
  type='number',
  default_value=10,
  required=false
) →

# Validate inputs
Condition({engagement_mode} NOT IN ['normal', 'aggressive', 'cautious']) →
  Log('Invalid engagement_mode - using default') →
  Context Set(variable_name='engagement_mode', value='normal')
→ End Condition →

Log('Running with mode={engagement_mode}, count={target_count}')
```

Complex object inputs:
```
# Parent passes complex config
SubGraph(
  subgraph_file='ai_analyzer.json',
  inputs={
    config: {
      model: 'mistral-large',
      max_tokens: 500,
      temperature: 0.7
    },
    content: 'Analyze this text...'
  }
)

# Subgraph receives object
SubInput Execute →
SubInput Data(name='config', type='object', required=true) →
SubInput Data(name='content', type='string', required=true) →

AI Analyze(
  prompt={content},
  model={config.model},
  max_tokens={config.max_tokens},
  temperature={config.temperature}
) →

SubOutput Data(name='analysis', value={ai_response}) →
SubOutput Execute
```

Array inputs:
```
# Parent passes list
SubGraph(
  subgraph_file='batch_processor.json',
  inputs={
    usernames: ['@user1', '@user2', '@user3'],
    action: 'like'
  }
)

# Subgraph processes array
SubInput Execute →
SubInput Data(name='usernames', type='array', required=true) →
SubInput Data(name='action', type='string', required=true) →

Loop(items={usernames}) →
  Open Profile(username={loop_item}) →
  
  Condition({action} == 'like') →
    Like
  → Else If({action} == 'follow') →
    Follow
  → End Condition →
  
  Wait(5-10s)
→ End Loop →

SubOutput Data(name='processed_count', value={usernames}.length) →
SubOutput Execute
```

Optional parameters:
```
SubInput Execute →
SubInput Data(name='username', required=true) →
SubInput Data(name='detailed_analysis', type='boolean', default_value=false) →

Open Profile(username={username}) →
Social Extract(data_fields=['followers', 'posts']) →

# Only do detailed analysis if requested
Condition({detailed_analysis} == true) →
  Loop(count=5) →
    Scroll Down →
    OCR(return_format='text_only') →
    AI Analyze(prompt='Analyze post content: {ocr_text}')
  → End Loop
→ End Condition →

SubOutput Execute
```

**Best practices:** Place SubInput Data nodes immediately after SubInput Execute, use descriptive parameter names (username not u, min_followers not mf), set type parameter for validation (prevents bugs), use required=true for mandatory parameters, provide sensible default_value for optional parameters, document expected input structure in comments, keep parameter count manageable (5-7 max - too many suggests subgraph is too complex), validate inputs early (check nulls, ranges, valid values), use consistent naming across subgraphs (username always username, not user/name/target), avoid passing entire complex objects when only specific fields are needed.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | String | `` | Parameter name |
| `default_value` | String | `` | Default if not provided |


## Input Ports

*No input ports*

## Output Ports

| Port | Type | Description |
|------|------|-------------|
| value | Data | Input parameter value |


## Usage Examples

### Example 1: Subgraph Parameter

Accept comment text as input.

**Workflow:**
```
SubInput Data(name='comment_text') → Text Input ← comment_text
```



Use for passing data into subgraph. Name must match SubGraph caller input.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
