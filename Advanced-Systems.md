# Advanced Systems
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Advanced Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems)

Advanced features including subgraphs, orchestrator, action history analytics, and the action_analyser CLI tool.

## Subgraph System

Create reusable workflow components that can be called from multiple workflows.

### What Are Subgraphs?

Subgraphs are separate workflow files that can be executed as a single node in your main workflow. They allow you to:
- **Reuse common logic** across multiple workflows
- **Organize complex workflows** into manageable pieces
- **Maintain cleaner main workflows** with modular components
- **Share workflow components** with your team
- **Update logic once** and affect all workflows using it

### Creating a Subgraph

1. **Create New Workflow**
   - Start with SubInput Execute node (entry point)
   - Add SubInput Data nodes for parameters
   - Build your workflow logic
   - End with SubOutput Execute node (exit point)
   - Add SubOutput Data nodes for return values

2. **Save as Template**
   - Save to `templates/subgraphs/` folder
   - Use descriptive name: `validate_content.json`

3. **Example Subgraph Structure**
   ```
   SubInput Execute → SubInput Data (content_url)
     ↓
   AI Analyze (analyze content)
     ↓
   Condition (check quality score)
     ↓ (true)            ↓ (false)
   SubOutput Data    SubOutput Data
   (approved=true)   (approved=false)
     ↓                   ↓
   SubOutput Execute → SubOutput Execute
   ```

### Using Subgraphs

1. **Add SubGraph Node** to main workflow
2. **Configure File Path**: Point to subgraph .json file
3. **Connect Input Ports**: Pass data to subgraph
4. **Connect Output Ports**: Receive results from subgraph
5. **Execute**: Subgraph runs as part of main flow

### Subgraph Best Practices

- **Single responsibility**: Each subgraph should do one thing well
- **Clear naming**: Descriptive node titles and file names
- **Document parameters**: Note what inputs are expected
- **Error handling**: Include proper error paths
- **Test independently**: Run subgraph standalone first

## Orchestrator Node

Advanced multi-action coordinator for complex engagement sequences.

### What Is the Orchestrator?

The Orchestrator node combines multiple social actions with intelligent decision-making:
- Analyzes content using AI
- Makes engagement decisions
- Executes multiple actions in sequence
- Tracks history for balance
- Handles errors gracefully

### Orchestrator Features

**Integrated Actions:**
- Like, Follow, Comment in one node
- Page detection before acting
- Content analysis with Mistral AI
- History-aware decisions
- Automatic balancing

**Decision Logic:**
- AI-powered content scoring
- Configurable thresholds
- Multiple decision strategies
- Fallback options

**History Integration:**
- Loads recent action history
- Prevents duplicate interactions
- Balances action types
- Diversity scoring

### Orchestrator Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| platform | Target platform (tiktok, etc.) | tiktok |
| enable_ai | Use AI for decisions | true |
| ai_threshold | Min AI score to engage | 0.6 |
| actions | Comma-separated actions | like,follow,comment |
| max_history | History entries to load | 100 |
| balance_mode | Balancing strategy | proportional |

### Orchestrator Workflow

1. **Page Detection**: Identify current screen
2. **Content Analysis**: AI analyzes visible content
3. **History Check**: Load recent actions
4. **Decision Making**: Apply configured strategy
5. **Action Execution**: Perform chosen action(s)
6. **History Save**: Record action to database

### When to Use Orchestrator

**Use Orchestrator when:**
- You want all-in-one engagement
- Complex decision logic needed
- History-aware behavior important
- Prefer single-node simplicity

**Use Individual Nodes when:**
- Need fine-grained control
- Building custom decision logic
- Debugging specific actions
- Learning the system

## Action History & Analytics

Track all automated actions with comprehensive analytics.

### History System

Every action can be recorded to the SQLite database with:
- **Timestamp**: When action occurred
- **Platform**: Which platform (TikTok, Instagram)
- **Action Type**: like, follow, comment, ai_decision
- **Result**: Success or failure
- **Content**: Post URL, comment text, analysis
- **Metadata**: Device info, app version, context

### Automatic History Capture

Some nodes automatically save to history:
- **AI Decision**: Saves decision and reasoning
- **Orchestrator**: Saves all performed actions
- **History Save**: Explicit save with auto-capture context

### Manual History Save

Use **History Save** node after actions:
```
Like Node
  ↓
History Save Node (action_type: like, platform: tiktok)
  ↓
Next Node
```

### History Load Node

Load past actions into workflow context:
- **Filter by type**: actions, ai_decisions
- **Filter by platform**: tiktok, instagram
- **Limit results**: Last N entries
- **Time range**: Last X days

**Use cases:**
- Feed to AI Decision for balancing
- Check for duplicate interactions
- Analytics and reporting
- Workflow conditional logic

### Analytics Engine

The Analytics Engine calculates:

**Diversity Score** (0-1)
- Measures comment variety
- Compares to recent history
- Word overlap analysis
- Phrase similarity detection
- Structural comparison

**Pattern Detection**
- Repeated phrases
- Common templates
- Language patterns
- Emoji usage

**Balancing Statistics**
- Action type distribution
- Success vs failure rates
- Temporal patterns
- Platform comparison

## action_analyser CLI Tool

Comprehensive command-line tool for analyzing action history.

### Installation

Already included with CKSW, run from project root:
```bash
python action_analyser.py --help
```

### Commands

#### List History

```bash
# List recent actions
python action_analyser.py list --type action --limit 20

# List AI decisions from last 7 days
python action_analyser.py list --type ai_decision --days 7

# List comments for TikTok with details
python action_analyser.py list --type comment --platform tiktok --verbose
```

#### Analyze Comments

```bash
# Comment similarity analysis
python action_analyser.py analyze_comment --similarity --platform tiktok

# Comment length distribution
python action_analyser.py analyze_comment --length --days 7

# Detect comment patterns
python action_analyser.py analyze_comment --patterns --verbose
```

#### Analyze AI Decisions

```bash
# Decision balance check
python action_analyser.py analyze_ai_decision --balance --days 7

# Decision distribution by platform
python action_analyser.py analyze_ai_decision --distribution --platform tiktok
```

#### Statistics

```bash
# Overall statistics
python action_analyser.py stats

# Statistics for specific platform
python action_analyser.py stats --platform tiktok

# Statistics for date range
python action_analyser.py stats --days 30
```

### Output Formats

**Table Format** (default)
```
╔════════════╦═══════════╦════════╦═════════╗
║ Timestamp  ║ Platform  ║ Action ║ Result  ║
╠════════════╬═══════════╬════════╬═════════╣
║ 2025-01-15 ║ tiktok    ║ like   ║ success ║
║ 2025-01-15 ║ tiktok    ║ follow ║ success ║
╚════════════╩═══════════╩════════╩═════════╝
```

**JSON Format** (`--json`)
```json
[
  {
    "timestamp": "2025-01-15 10:30:00",
    "platform": "tiktok",
    "action_type": "like",
    "result": "success"
  }
]
```

**CSV Export** (`--csv output.csv`)
```csv
timestamp,platform,action_type,result,content
2025-01-15 10:30:00,tiktok,like,success,""
```

### Common Analysis Tasks

**Find Repeated Comments**
```bash
python action_analyser.py analyze_comment --patterns --min-occurrences 3
```

**Check Decision Balance**
```bash
python action_analyser.py analyze_ai_decision --balance --days 7
# Target: 50% like / 25% follow / 25% comment
```

**Export for External Analysis**
```bash
python action_analyser.py list --type action --days 30 --json > export.json
```

**Comment Diversity Report**
```bash
python action_analyser.py analyze_comment --similarity --verbose
# Shows average diversity score across recent comments
```

## Database Management

### Database Location

`database/socialworker.db` (SQLite)

### Tables

**actions**
- id, timestamp, platform, action_type
- result, content_url, metadata

**ai_decisions**
- id, timestamp, platform, decision
- options, reasoning, confidence, context

**comments**
- id, action_id, text_content
- diversity_score, language, tone, emoji_count

**history** (legacy/unified view)
- Combined view of actions and decisions

### Database Tools

**Compact Database** (Settings → Database)
- Removes deleted records
- Rebuilds indexes
- Reduces file size

**Backup Database**
```bash
copy database\socialworker.db database\backup_YYYYMMDD.db
```

**Reset Database**
- Delete socialworker.db
- Restart CKSW
- Fresh database created

**Query Database Manually**
```bash
# Windows
sqlite3 database\socialworker.db

# Linux/Mac
sqlite3 database/socialworker.db
```

```sql
-- Recent actions
SELECT * FROM actions ORDER BY timestamp DESC LIMIT 10;

-- Action counts by type
SELECT action_type, COUNT(*) as count 
FROM actions 
GROUP BY action_type;

-- AI decision distribution
SELECT decision, COUNT(*) as count
FROM ai_decisions
WHERE timestamp > datetime('now', '-7 days')
GROUP BY decision;
```

## Advanced Workflow Patterns

### Pattern 1: Intelligent Engagement Loop

```
Start
  ↓
Loop (iterations: 20)
  ↓
Scroll Down
  ↓
Wait (2s)
  ↓
Screenshot
  ↓
AI Analyze (content)
  ↓
AI Decision (with history)
  ↓ (like)      ↓ (follow)    ↓ (comment)    ↓ (skip)
Like Node    Follow Node    Comment Flow    (continue)
  ↓              ↓              ↓
History Save  History Save  History Save
  ↓              ↓              ↓
(loop back) ← ← ← ← ← ← ← ← ← ←
  ↓
End
```

### Pattern 2: Quality Content Collection

```
Start
  ↓
Loop (50)
  ↓
Scroll Down
  ↓
AI Analyze
  ↓
Condition (score > 0.8)
  ↓ (true)
Screenshot (high quality)
  ↓
Context Set (save_path)
  ↓
History Save (category: quality)
  ↓
(loop back)
  ↓
End
```

### Pattern 3: Subgraph-Based Modular Design

```
Start
  ↓
SubGraph (validate_session)
  ↓
Loop (10)
  ↓
SubGraph (analyze_content)
  ↓
Condition (should_engage)
  ↓ (true)
SubGraph (perform_engagement)
  ↓
(loop back)
  ↓
SubGraph (cleanup_session)
  ↓
End
```

### Pattern 4: Fork/Join Parallel Data Gathering

```
Start
  ↓
Fork
  ↓ ↓ ↓
  │ │ └→ UI Dump (page structure)
  │ └→ Screenshot (visual content)
  └→ Anchor Extract (text data)
     ↓ ↓ ↓
     Join
       ↓
Merge Text (combine all data)
  ↓
AI Analyze (comprehensive)
  ↓
AI Decision
  ↓
End
```

## Performance Optimization

### Caching Strategies

**Cache UI Dumps**
- Store dump in context variable
- Reuse for multiple searches
- Avoid redundant dumps

**Cache Screenshots**
- Take once, analyze multiple ways
- Store path in context
- Clean up after workflow

**Cache Page Detection**
- Detect once per navigation
- Store result in context
- Reuse for decisions

### Batch Operations

**Batch Similar Actions**
```
Loop 10x:
  Collect 10 posts data (UI dumps only)
End Loop

Process collected data:
  AI analyze batch (single API call)
  Make batch decisions
  Execute batch actions
```

### Resource Management

- **Close unused contexts**: Clear large variables
- **Limit loop iterations**: Max 100 per loop
- **Add wait times**: Pace execution
- **Monitor memory**: Check Task Manager
- **Restart periodically**: Long-running workflows

## Security & Privacy

### API Key Management

- Store API keys in environment variables
- Never commit config.json with keys
- Use separate keys for dev/prod
- Rotate keys regularly

### Data Privacy

- History contains potentially sensitive data
- Backup database securely
- Don't share database files
- Review history before sharing logs

### Rate Limit Compliance

- Always respect platform limits
- Use conservative defaults
- Monitor ban indicators
- Implement exponential backoff

## Next Steps

- Explore [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) for workflow creation
- Review [Core Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Core-Systems) for technical details
- Check [User Interface](https://github.com/CraftKontrol/CKSW-Wiki/wiki/User-Interface) for Statistics tab features
- Study workflow templates in `templates/` folder
