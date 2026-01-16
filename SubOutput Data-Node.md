# SubOutput Data
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubOutput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubOutput-Data-Node)

Data output from subgraph - returns values to SubGraph node caller.

The SubOutput Data node sends data back from a subgraph to the parent workflow's SubGraph node. When a subgraph completes and reaches SubOutput Execute, all SubOutput Data values are collected and returned as the {subgraph_outputs} object in the parent workflow. This enables subgraphs to return results (calculations, extracted data, status booleans, error messages) making subgraphs behave like functions with return values. Multiple SubOutput Data nodes can return different named values simultaneously.

**How it works:**
1. Subgraph executes and computes values
2. SubOutput Data nodes store values with names
3. Execution reaches SubOutput Execute (terminates subgraph)
4. All SubOutput Data values are collected into object {name: value}
5. Object is returned to parent workflow as {subgraph_outputs}
6. Parent accesses values via {subgraph_outputs.name}

**Parameters:**
- **name** (string): Output parameter name (key in returned object)
- **value** (any): Data to return (can be string, number, boolean, object, array)
- **type** (dropdown): 'auto', 'string', 'number', 'boolean', 'object', 'array'

**Output variables:**
None directly - value is returned to parent via {subgraph_outputs.name}

**When to use:**
- **Return results:** Send computed values back to parent workflow
- **Status reporting:** Return success/failure booleans, error messages
- **Data extraction:** Pass extracted data (followers, usernames, etc.) to parent
- **Multiple outputs:** Return several related values (result + confidence + metadata)

**Common patterns:**

Basic return value:
```
# Subgraph
SubInput Execute →
SubInput Data(name='username') →

Open Profile(username={username}) →
Social Extract(data_fields=['followers']) →

SubOutput Data(name='follower_count', value={followers}) →
SubOutput Execute

# Parent workflow
SubGraph(
  subgraph_file='get_followers.json',
  inputs={username: '@user'}
) →
Log('User has {subgraph_outputs.follower_count} followers')
```

Multiple return values:
```
# Subgraph
SubInput Execute →
SubInput Data(name='username') →

Open Profile(username={username}) →
Social Extract(data_fields=['followers', 'following', 'verified']) →

SubOutput Data(name='followers', value={followers}) →
SubOutput Data(name='following', value={following}) →
SubOutput Data(name='verified', value={verified}) →
SubOutput Data(name='engagement_ratio', value={followers} / {following}) →
SubOutput Execute

# Parent workflow
SubGraph(subgraph_file='profile_stats.json', inputs={username: '@user'}) →
Log('Stats:
  Followers: {subgraph_outputs.followers}
  Following: {subgraph_outputs.following}
  Verified: {subgraph_outputs.verified}
  Ratio: {subgraph_outputs.engagement_ratio}')
```

Boolean decision output:
```
# Subgraph
SubInput Execute →
SubInput Data(name='username') →
SubInput Data(name='min_followers') →

Open Profile(username={username}) →
Social Extract(data_fields=['followers', 'verified']) →

Condition({followers} >= {min_followers} AND {verified} == true) →
  SubOutput Data(name='should_engage', value=true) →
  SubOutput Data(name='reason', value='Qualified account')
→ Else →
  SubOutput Data(name='should_engage', value=false) →
  SubOutput Data(name='reason', value='Below threshold or not verified')
→ End Condition →

SubOutput Execute

# Parent workflow
SubGraph(subgraph_file='qualify.json', inputs={username: '@user', min_followers: 5000}) →

Condition({subgraph_outputs.should_engage} == true) →
  Log('✓ Engaging - {subgraph_outputs.reason}') →
  Like + Follow
→ Else →
  Log('✗ Skipping - {subgraph_outputs.reason}')
→ End Condition
```

Error handling:
```
# Subgraph
SubInput Execute →
SubInput Data(name='risky_parameter') →

Condition({risky_parameter} == null) →
  SubOutput Data(name='success', value=false) →
  SubOutput Data(name='error', value='Missing required parameter') →
  SubOutput Execute  # Early exit with error
→ End Condition →

[... normal logic ...]

SubOutput Data(name='success', value=true) →
SubOutput Data(name='result', value={computed_value}) →
SubOutput Execute

# Parent workflow
SubGraph(subgraph_file='operation.json', inputs={risky_parameter: null}) →

Condition({subgraph_outputs.success} == false) →
  Log('ERROR: {subgraph_outputs.error}') →
  PassThrough  # Handle error
→ Else →
  Log('Result: {subgraph_outputs.result}')
→ End Condition
```

Complex object return:
```
# Subgraph returns rich data structure
SubInput Execute →
SubInput Data(name='username') →

Open Profile(username={username}) →
Social Extract(data_fields=['followers', 'posts', 'verified']) →
OCR(return_format='text_only') →

SubOutput Data(
  name='profile_data',
  value={
    username: {username},
    stats: {
      followers: {followers},
      posts: {posts},
      verified: {verified}
    },
    bio_text: {ocr_text},
    analyzed_at: NOW()
  },
  type='object'
) →
SubOutput Execute

# Parent workflow
SubGraph(subgraph_file='profile_scraper.json', inputs={username: '@user'}) →
Context Set(variable_name='profile', value={subgraph_outputs.profile_data}) →
Log('Scraped profile: {profile.username} with {profile.stats.followers} followers')
```

Array return:
```
# Subgraph collects multiple items
SubInput Execute →
SubInput Data(name='count') →

Context Set(variable_name='collected_usernames', value=[]) →

Loop(count={count}) →
  Swipe Up →
  OCR(return_format='text_only') →
  Text Extract(extract_fields=['usernames'], source_text={ocr_text}) →
  Context Set(variable_name='collected_usernames', value=APPEND({collected_usernames}, {usernames}))
→ End Loop →

SubOutput Data(name='usernames', value={collected_usernames}, type='array') →
SubOutput Data(name='total_found', value={collected_usernames}.length) →
SubOutput Execute

# Parent workflow
SubGraph(subgraph_file='collect_users.json', inputs={count: 10}) →
Log('Found {subgraph_outputs.total_found} users: {subgraph_outputs.usernames}')
```

**Best practices:** Use descriptive output names (follower_count not fc, should_engage not se), return success=true/false + error/result for operations that can fail, specify type parameter for complex objects/arrays, place SubOutput Data nodes immediately before SubOutput Execute, return multiple related values together (not just single value), document expected output structure in comments, avoid returning huge objects (only necessary data), use consistent naming across subgraphs, return metadata when useful (execution_time, confidence_score, item_count), combine with Context nodes in parent to store outputs for later use.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | String | `` | Output name |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| value | Data | Value to return |


## Output Ports

*No output ports*

## Usage Examples

### Example 1: Return Result

Return success status from subgraph.

**Workflow:**
```
[subgraph actions] → SubOutput Data(name='success') ← success_value
```



Use for returning data from subgraph. Name must match SubGraph caller output.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
