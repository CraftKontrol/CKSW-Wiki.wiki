# Condition
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Flow Control](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#1-flow-control-8-nodes) > [Condition](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Condition-Node)

Evaluates a condition and executes different paths based on the result.

The Condition node implements branching logic in your workflows. It compares two values using a specified operator and directs execution flow down one of two paths: TRUE if the condition is met, FALSE if it isn't. This enables intelligent decision-making, allowing workflows to adapt based on runtime data like content quality, rate limit status, or user preferences.

**Key characteristics:**
- Compares two values using configurable operators
- Two output paths: TRUE and FALSE
- Supports multiple data types (string, number, boolean)
- Can use static values or dynamic data from other nodes
- Essential for creating adaptive, intelligent workflows

**How it works:**
1. Condition node receives execution flow
2. Retrieves value_a and value_b (from parameters or data inputs)
3. Applies the specified comparison operator
4. If condition evaluates to true: activates TRUE output port
5. If condition evaluates to false: activates FALSE output port
6. Execution continues down the selected path only

**Parameters:**
- **condition**: The condition expression to evaluate
- **operator**: Comparison operator (==, !=, >, <, >=, <=, contains)

**Supported operators:**
- `==` (equals): Exact match for strings or numbers
- `!=` (not equals): Values are different
- `>` (greater than): Numeric comparison
- `<` (less than): Numeric comparison
- `>=` (greater or equal): Numeric comparison
- `<=` (less or equal): Numeric comparison
- `contains`: String contains substring (case-insensitive)

**When to use:**
- Quality-based engagement decisions (only like high-quality content)
- Rate limit checking (verify quota before actions)
- Content category filtering (skip promotional content)
- Error handling (retry on failure, skip on success)
- A/B testing different strategies
- Dynamic workflow routing based on analysis results

**Data types supported:**
- **Strings**: `{category} == 'dance_music'`
- **Numbers**: `{engagement_score} >= 8`
- **Booleans**: `{is_following} == true`

**Best practices:**
- Always handle both TRUE and FALSE paths
- Use Join node to merge paths if workflow continues
- Connect both paths to End if terminating
- Use specific comparisons rather than generic true/false checks
- Combine with Context Get for dynamic runtime values

**Common patterns:**
```
AI Analyze → Condition(quality == 'high') → TRUE: Comment + Like
                                          → FALSE: Like only → Join → End
```

This pattern provides different engagement levels based on content quality.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `condition` | String | `` | Condition expression to evaluate |
| `operator` | Dropdown | `==` | Comparison operator (==, !=, >, <, >=, <=, contains) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| value_a | Data | First value to compare |
| value_b | Data | Second value to compare |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| TRUE | Execute | Executes if condition is true |
| FALSE | Execute | Executes if condition is false |


## Usage Examples

### Example 1: Quality-Based Decision

Check content quality and decide action.

**Workflow:**
```
AI Analyze → Condition(quality == 'high') → TRUE: Comment
                                                   → FALSE: Like Only
```

### Example 2: Rate Limit Check

Verify action quota before proceeding.

**Workflow:**
```
Context Get(likes_today) → Condition(likes_today < 200) → TRUE: Like → Context Set(likes_today++)
                                                           → FALSE: Skip
```



## Supported Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `==` | Equal to | `category == 'dance'` |
| `!=` | Not equal to | `quality != 'low'` |
| `>` | Greater than | `score > 8` |
| `<` | Less than | `count < 10` |
| `>=` | Greater or equal | `confidence >= 0.7` |
| `<=` | Less or equal | `errors <= 3` |
| `contains` | String contains | `caption contains 'funny'` |

## Variable Types

**String Comparison:**
```
{category} == 'dance_music'
```

**Numeric Comparison:**
```
{engagement_score} >= 8
```

**Boolean:**
```
{is_following} == true
```

## Best Practices

- Always handle both TRUE and FALSE paths
- Use specific comparisons (avoid generic true/false)
- Combine with Context Get for dynamic values
- Join paths after condition if continuing workflow


## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
