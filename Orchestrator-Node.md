# Orchestrator
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [Orchestrator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Orchestrator-Node)

Manages complex multi-workflow coordination and scheduling.

The Orchestrator node acts as a high-level controller for sophisticated automation systems that require coordination between multiple workflows, scheduling based on time and conditions, priority management, and resource allocation. While most users work with individual workflows, the Orchestrator enables enterprise-level automation architectures where multiple workflows run simultaneously, share resources, respect global rate limits, and respond to changing conditions.

**How it works:**
1. Maintains registry of available workflows and their states
2. Monitors system resources (API quotas, rate limits, device state)
3. Schedules workflow execution based on rules, priorities, and timing
4. Coordinates shared resources across workflows (accounts, proxies, API keys)
5. Manages execution queues and concurrency limits
6. Provides centralized logging and monitoring
7. Handles workflow failures and retry logic

**Parameters:**
- **operation** (dropdown): 'start_workflow', 'stop_workflow', 'schedule_workflow', 'check_status', 'set_priority', 'resource_allocation'
- **workflow_id** (string): Target workflow identifier
- **schedule** (string): Cron expression or time specification ('every 1h', '0 9 * * *', 'hourly', 'daily')
- **priority** (number 1-10): Execution priority (10=highest, 1=lowest)
- **conditions** (array): Conditions that must be met for execution
- **resource_group** (string): Resource pool to use (accounts, proxies, API keys)
- **max_concurrent** (number): Maximum simultaneous executions

**When to use:**
- Running multiple automation workflows simultaneously
- Scheduling workflows at optimal times
- Managing multiple social media accounts
- Coordinating cross-platform campaigns
- Resource sharing and rate limit pooling
- Priority-based workflow execution
- Complex automation systems with dependencies

**Multi-workflow system architecture:**
```
Orchestrator Master Workflow:
  Start → 
  
  # Morning engagement workflow (9 AM - 12 PM)
  Orchestrator(
    operation='schedule_workflow',
    workflow_id='morning_engagement',
    schedule='0 9-11 * * *',
    priority=8,
    conditions=['account_not_blocked', 'api_quota_available']
  ) →
  
  # Afternoon content discovery (1 PM - 5 PM)
  Orchestrator(
    operation='schedule_workflow',
    workflow_id='content_discovery',
    schedule='0 13-16 * * *',
    priority=6
  ) →
  
  # Evening viral tracking (8 PM - 11 PM)
  Orchestrator(
    operation='schedule_workflow',
    workflow_id='viral_tracking',
    schedule='0 20-22 * * *',
    priority=9
  ) →
  
  # Analytics and reporting (midnight)
  Orchestrator(
    operation='schedule_workflow',
    workflow_id='daily_analytics',
    schedule='0 0 * * *',
    priority=10
  )
```

**Multi-account coordination:**
```
Context Set(variable_name='accounts', value=['account1', 'account2', 'account3']) →

[Loop through accounts] →
  Orchestrator(
    operation='start_workflow',
    workflow_id='engagement_workflow',
    resource_group={account_id},
    priority=5,
    conditions=[
      '{account_id}_rate_limit_ok',
      '{account_id}_not_blocked'
    ]
  ) →
  
  # Stagger starts to avoid suspicion
  Wait({random_30_to_60_seconds})
→ End Loop →

# Monitor all running workflows
Loop(continuous) →
  Wait(300) → # Check every 5 minutes
  
  Orchestrator(
    operation='check_status',
    workflow_id='all'
  ) →
  
  Log('Active workflows: {active_count}') →
  Log('Completed: {completed_count}') →
  Log('Failed: {failed_count}')
→ Loop End
```

**Resource allocation system:**
```
# Initialize resource pools
Context Set(
  variable_name='api_resources',
  value={
    mistral_quota: 1000,
    mistral_used: 0,
    ocr_quota: 500,
    ocr_used: 0
  }
) →

# High-priority workflow gets resources first
Orchestrator(
  operation='resource_allocation',
  workflow_id='priority_campaign',
  priority=10,
  resource_group='api_resources',
  conditions=['mistral_quota >= 200', 'ocr_quota >= 100']
) →

# Lower priority workflows share remaining resources
Orchestrator(
  operation='resource_allocation',
  workflow_id='background_research',
  priority=3,
  resource_group='api_resources'
)
```

**Conditional workflow execution:**
```
# Load global system state
History Load(time_range='last_24_hours', aggregate=true) →
Context Get(variable_names=['account_health_score']) →

Orchestrator(
  operation='start_workflow',
  workflow_id='aggressive_engagement',
  priority=7,
  conditions=[
    'account_health_score >= 0.8',
    'total_count < 500',  # Daily action limit
    'success_rate > 0.9',  # Good success rate
    'hour >= 9 AND hour <= 21'  # Daytime only
  ]
) →

Condition({workflow_started}==true) → 
  Log('Aggressive engagement started')
→ Else → 
  Log('Conditions not met - running conservative workflow instead') →
  Orchestrator(
    operation='start_workflow',
    workflow_id='conservative_engagement',
    priority=5
  )
→ End Condition
```

**Priority-based queue management:**
```
# Queue multiple workflows with different priorities
Orchestrator(operation='schedule_workflow', workflow_id='viral_content_capture', priority=10) →
Orchestrator(operation='schedule_workflow', workflow_id='competitor_analysis', priority=7) →
Orchestrator(operation='schedule_workflow', workflow_id='hashtag_research', priority=5) →
Orchestrator(operation='schedule_workflow', workflow_id='content_backup', priority=3) →

# Orchestrator executes in priority order, respecting resource constraints
# viral_content_capture runs first (priority 10)
# competitor_analysis runs second (priority 7)
# etc.
```

**Campaign coordination:**
```
# Product launch campaign spanning multiple platforms
Orchestrator Master Campaign:
  
  # Phase 1: Pre-launch buzz (1 week before)
  Orchestrator(
    operation='schedule_workflow',
    workflow_id='tiktok_teaser_engagement',
    schedule='-7 days',
    priority=9
  ) →
  Orchestrator(
    operation='schedule_workflow',
    workflow_id='instagram_influencer_reach',
    schedule='-7 days',
    priority=9
  ) →
  
  # Phase 2: Launch day (all platforms, max priority)
  Orchestrator(
    operation='schedule_workflow',
    workflow_id='launch_day_megablast',
    schedule='launch_date 9:00',
    priority=10,
    max_concurrent=5
  ) →
  
  # Phase 3: Post-launch follow-up (next 3 days)
  Orchestrator(
    operation='schedule_workflow',
    workflow_id='engagement_momentum',
    schedule='launch_date+1 to launch_date+3',
    priority=8
  )
```

**Failure handling and retry logic:**
```
Loop(3) → # Up to 3 retry attempts
  Orchestrator(
    operation='start_workflow',
    workflow_id='critical_data_collection',
    priority=10
  ) →
  
  Wait(60) → # Wait for completion
  
  Orchestrator(operation='check_status', workflow_id='critical_data_collection') →
  
  Condition({status}=='completed') → 
    Log('Workflow completed successfully') →
    Break
  → Else If({status}=='failed') → 
    Log('Workflow failed - attempt {loop_index}/3') →
    Condition(loop_index < 3) → 
      Wait(300) → # Wait 5 minutes before retry
      Continue
    → Else → 
      Log('All retry attempts failed - alerting admin') →
      [Send alert notification]
    → End Condition
  → End Condition
→ Loop End
```

**Global rate limit enforcement across workflows:**
```
# Master rate limit tracker
Context Set(
  variable_name='global_limits',
  value={
    total_likes_limit: 500,
    total_follows_limit: 200,
    total_comments_limit: 50
  },
  persist=true
) →

# Before starting any workflow
History Load(time_range='last_24_hours', aggregate=true) →
Context Get(variable_names=['global_limits']) →

Condition(
  like_count < global_limits.total_likes_limit AND
  follow_count < global_limits.total_follows_limit AND
  comment_count < global_limits.total_comments_limit
) → 
  Orchestrator(operation='start_workflow', workflow_id={workflow_id}) →
  Log('Workflow started within global limits')
→ Else → 
  Log('Global daily limits reached - no new workflows') →
  [Schedule for tomorrow]
→ End Condition
```

**Best practices:** Use for systems with 3+ coordinated workflows, implement priority systems for resource contention, use scheduling for optimal timing (when audience is active), enforce global rate limits across all workflows, implement failure retry logic with exponential backoff, stagger multi-account workflow starts (appears more human), monitor workflow health with regular status checks, log all orchestration decisions for audit trail, use conditions to prevent execution in bad states, coordinate API usage to stay within quotas, separate concerns (discovery vs engagement vs analytics workflows), use resource groups for account/proxy management.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `strategy` | Dropdown | `balanced` | Engagement strategy |
| `max_actions` | Integer | `3` | Max actions per content |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| category | Data | Content category |
| quality | Data | Content quality |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after orchestration |
| action_plan | Data | Ordered list of actions to perform |


## Usage Examples

### Example 1: Smart Engagement

Orchestrator decides multi-action strategy.

**Workflow:**
```
AI Analyze → Orchestrator(strategy='balanced') → [execute action plan]
```



## Strategies

- **passive**: View only, rare engagement
- **balanced**: Mix of likes and occasional comments
- **active**: Frequent engagement, comments, follows
- **aggressive**: Maximum engagement

See: [Advanced Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
