# SubGraph
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubGraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubGraph-Node)

Calls a subgraph workflow as a reusable component, passing execute flow and data.

The SubGraph node enables modular, reusable workflow architecture by calling separate subgraph files as functions within your main workflow. Instead of copying-and-pasting complex node sequences repeatedly, you build them once as a subgraph, then call them multiple times with different parameters. SubGraphs receive data via SubInput Data nodes, execute their internal workflow, and return results through SubOutput Data nodes - creating clean, maintainable, DRY (Don't Repeat Yourself) workflows.

**How it works:**
1. Execution reaches SubGraph node in main workflow
2. Node loads specified subgraph file (.json workflow)
3. Passes input parameters to SubInput Data nodes inside subgraph
4. Executes subgraph starting from SubInput Execute node
5. Subgraph performs its operations (can be any complexity)
6. SubOutput Execute node returns control to main workflow
7. SubOutput Data nodes pass results back to SubGraph node
8. Main workflow continues with returned data

**Parameters:**
- **subgraph_file** (file): Path to subgraph .json file
- **inputs** (object): Data to pass to SubInput Data nodes {input_name: value}
- **wait_for_completion** (boolean): Block until subgraph finishes (default: true)
- **timeout** (number): Max execution time in seconds (default: 60)
- **on_error** (dropdown): 'stop', 'continue', 'retry'

**Output variables:**
- **{subgraph_outputs}**: Object containing all SubOutput Data values
- **{subgraph_success}**: Boolean - whether subgraph completed without errors
- **{execution_time}**: How long subgraph took to execute (seconds)

**When to use:**
- **Reusable logic:** AI analysis workflows used in multiple places
- **Complex operations:** Multi-step processes (login, content check, engagement) packaged as single nodes
- **Maintainability:** Update logic once in subgraph, applies everywhere it's called
- **Organization:** Break massive workflows into manageable, named components
- **Parameterization:** Same subgraph with different inputs (e.g., different AI prompts)

**Common patterns:**

Basic subgraph call:
```
# Main workflow
Start →
SubGraph(
  subgraph_file='workflows/engagement_check.json',
  inputs={
    username: '@johndoe',
    min_followers: 1000
  }
) →

Condition({subgraph_outputs.should_engage} == true) →
  Like + Follow
→ End Condition
```

Subgraph definition (engagement_check.json):
```
SubInput Execute →
SubInput Data(name='username') →
SubInput Data(name='min_followers') →

Open Profile(username={username}) →
Social Extract(data_fields=['followers', 'verified']) →

Condition({followers} >= {min_followers} AND {verified} == true) →
  SubOutput Data(name='should_engage', value=true) →
  SubOutput Data(name='reason', value='High quality account')
→ Else →
  SubOutput Data(name='should_engage', value=false) →
  SubOutput Data(name='reason', value='Below threshold')
→ End Condition →

SubOutput Execute
```

Nested subgraphs:
```
# Main workflow
Start →
Loop(count=50) →
  SubGraph(
    subgraph_file='workflows/content_analyzer.json',
    inputs={post_index: {loop_index}}
  ) →
  
  Condition({subgraph_outputs.content_score} > 7) →
    SubGraph(
      subgraph_file='workflows/deep_engagement.json',
      inputs={
        post_id: {subgraph_outputs.post_id},
        engagement_level: 'high'
      }
    )
  → Else →
    SubGraph(
      subgraph_file='workflows/quick_like.json',
      inputs={post_id: {subgraph_outputs.post_id}}
    )
  → End Condition
→ End Loop
```

Error handling:
```
SubGraph(
  subgraph_file='workflows/risky_operation.json',
  inputs={target: '@competitor'},
  timeout=30,
  on_error='continue'
) →

Condition({subgraph_success} == false) →
  Log('⚠️ Subgraph failed - using fallback logic') →
  PassThrough  # Continue main workflow
→ Else →
  Log('✓ Subgraph completed: {subgraph_outputs}')
→ End Condition
```

Parameterized AI analysis:
```
# Reusable AI content analysis subgraph

# Main workflow calls it multiple times:
SubGraph(
  subgraph_file='workflows/ai_analyze.json',
  inputs={
    content: {ocr_text},
    analysis_type: 'sentiment'
  }
) →
Log('Sentiment: {subgraph_outputs.result}')

SubGraph(
  subgraph_file='workflows/ai_analyze.json',
  inputs={
    content: {ocr_text},
    analysis_type: 'topic'
  }
) →
Log('Topic: {subgraph_outputs.result}')

# ai_analyze.json subgraph:
SubInput Execute →
SubInput Data(name='content') →
SubInput Data(name='analysis_type') →

AI Analyze(
  prompt='Analyze this as {analysis_type}: {content}',
  model='mistral-large'
) →
SubOutput Data(name='result', value={ai_response}) →
SubOutput Execute
```

Data aggregation:
```
# Collect data from multiple sources via subgraphs

SubGraph(
  subgraph_file='workflows/profile_scraper.json',
  inputs={username: '@user1'}
) →
Context Set(variable_name='profile1', value={subgraph_outputs}) →

SubGraph(
  subgraph_file='workflows/profile_scraper.json',
  inputs={username: '@user2'}
) →
Context Set(variable_name='profile2', value={subgraph_outputs}) →

# Compare data
Condition({profile1.followers} > {profile2.followers}) →
  Log('@user1 has more followers')
→ End Condition
```

**Best practices:** Keep subgraphs focused on single responsibilities (profile analysis, content posting, engagement check), use descriptive subgraph file names (ai_content_classifier.json), document SubInput/SubOutput parameters clearly, set appropriate timeouts (complex subgraphs may need longer), handle subgraph_success=false gracefully, avoid deeply nested subgraphs (3+ levels becomes hard to debug), pass only necessary data to subgraphs (minimize input parameters), use SubOutputs to return rich data (objects, arrays, not just booleans), version subgraphs if used across many workflows (breaking changes affect all callers), test subgraphs in isolation before integrating into main workflows.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `subgraph_name` | Dropdown | `` | Subgraph to call |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| Input 1 | Data | Dynamic based on subgraph inputs |
| Input 2 | Data | Dynamic based on subgraph inputs |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after subgraph completes |
| Output 1 | Data | Dynamic based on subgraph outputs |
| Output 2 | Data | Dynamic based on subgraph outputs |


## Usage Examples

### Example 1: Call LikeAndComment Subgraph

Reuse common action sequence.

**Workflow:**
```
Loop → SubGraph('LikeAndComment') → Scroll Down
```



## Creating Subgraphs

File → New Subgraph → Build workflow with SubInput/SubOutput nodes

See: [Advanced Systems - Subgraphs](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
