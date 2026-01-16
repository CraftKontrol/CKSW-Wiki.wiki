# AI Decision Maker
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Decision Maker](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Maker)

Intelligent decision-making system for choosing actions based on content analysis.

## Overview

The Decision Maker uses AI to:
- Choose optimal actions based on content
- Balance action diversity
- Consider platform rate limits
- Avoid repetitive patterns
- Adapt to content quality

## Decision Pipeline

```
Content Analysis → Load History → Available Actions → AI Decision → Validate Limits → Action
```

## Decision Types

### 1. Binary Decisions

Simple yes/no choices:

**Examples:**
- "Should I like this content?" → yes/no
- "Is this worth commenting?" → yes/no
- "Should I follow this user?" → yes/no

**Prompt:**
```python
"""
Content: {caption}
Category: {category}
Quality: {quality}

Should I LIKE this content?
Respond: yes or no
Reasoning: brief explanation
"""
```

### 2. Multi-Option Decisions

Choose from multiple actions:

**Examples:**
- "like, comment, or skip?"
- "follow, like, or just view?"
- "comment_positive, comment_funny, or skip?"

**Prompt:**
```python
"""
Content Analysis:
- Category: {category}
- Quality: {quality}
- Sentiment: {sentiment}

Recent actions:
{action_history}

Choose ONE action:
- like: Just like the content
- comment: Like + write comment
- follow: Like + follow user
- skip: Move to next content

Consider:
1. Content quality
2. Action diversity (avoid repeating same action)
3. Platform guidelines

Respond format:
action|reasoning
"""
```

### 3. Conditional Decisions

Based on complex conditions:

**Example Workflow:**
```
Page Detect → IF for_you_feed:
    AI Decision(like/comment/skip)
  ELSE IF profile_page:
    AI Decision(follow/skip)
  ELSE:
    skip
```

## Decision Logic

### Factors Considered

**Content Quality:**
- High quality → More likely to engage
- Medium quality → Selective engagement
- Low quality → Usually skip

**Action History:**
- Recent likes: 10 in last hour → Less likely to like
- Recent comments: 5 in last hour → Less likely to comment
- Recent follows: 3 in last hour → Less likely to follow

**Platform Rate Limits:**
- Approaching hourly limit → More conservative
- Plenty of quota → More willing to engage

**Content Category:**
- Preferred categories → More engagement
- Neutral categories → Selective
- Disliked categories → Skip

### Diversity Balancing

**Problem:** Repeating same action gets flagged as spam

**Solution:**
```python
# Calculate action distribution
recent_actions = get_recent_actions(limit=50)
like_ratio = likes / total
comment_ratio = comments / total
skip_ratio = skips / total

# Prefer under-represented actions
if like_ratio > 0.7:  # Too many likes
    boost_comment_probability()
    boost_skip_probability()
```

**AI Prompt Addition:**
```python
"""
Recent action distribution:
- Likes: 70% (too high, prefer other actions)
- Comments: 20%
- Skips: 10% (too low, consider skipping more)

Balance your decision to avoid patterns.
"""
```

## Configuration

**Location:** `ai/config/decision_maker.json`

```json
{
  "decision_strategies": {
    "quality_based": {
      "high_quality": ["like", "comment", "follow"],
      "medium_quality": ["like", "skip"],
      "low_quality": ["skip"]
    },
    "diversity_targets": {
      "like": 0.5,
      "comment": 0.2,
      "follow": 0.1,
      "skip": 0.2
    }
  },
  "constraints": {
    "respect_rate_limits": true,
    "min_diversity_score": 0.6,
    "max_consecutive_same_action": 3
  },
  "fallback_rules": {
    "on_api_error": "skip",
    "on_rate_limit_exceeded": "skip",
    "on_low_confidence": "skip"
  }
}
```

## Response Formats

### Simple Format

```
action
```
Example: `like`

### With Reasoning

```
action|reasoning
```
Example: `comment|High quality dance video, worth engaging with`

### JSON Format (advanced)

```json
{
  "action": "comment",
  "confidence": 0.85,
  "reasoning": "Creative content deserves comment",
  "alternative": "like"
}
```

## History Integration

### Loading Action History

```python
history = database.get_recent_actions(
    platform="tiktok",
    limit=50,
    hours=24
)

action_counts = {
    "like": count_actions(history, "like"),
    "comment": count_actions(history, "comment"),
    "follow": count_actions(history, "follow"),
    "skip": count_actions(history, "skip")
}
```

### Decision History

Track all AI decisions:

```sql
CREATE TABLE ai_decisions (
    id INTEGER PRIMARY KEY,
    timestamp DATETIME,
    platform TEXT,
    decision TEXT,
    options TEXT,  -- JSON array
    reasoning TEXT,
    confidence REAL,
    content_category TEXT,
    content_quality TEXT
);
```

**Usage:**
```python
database.insert_decision(
    platform="tiktok",
    decision="comment",
    options=["like", "comment", "skip"],
    reasoning="High quality art",
    confidence=0.85,
    context={"category": "creative_art", "quality": "high"}
)
```

## Validation & Constraints

### Rate Limit Checking

Before executing decision:

```python
def validate_decision(decision, platform):
    if decision == "like":
        can_like, reason = rate_limiter.can_perform("like")
        if not can_like:
            return "skip", reason
    
    if decision == "comment":
        can_comment, reason = rate_limiter.can_perform("comment")
        if not can_comment:
            return "like", "Downgraded to like"
    
    return decision, "OK"
```

### Consecutive Action Limits

**Prevent spam patterns:**

```python
recent_5 = get_last_n_actions(5)

# If last 5 actions were all "like"
if all(a == "like" for a in recent_5):
    # Force different action
    decision = "skip" if random() < 0.5 else "comment"
```

### Content Filters

**Automatic skips:**

```python
# Skip controversial content
if category == "controversial":
    return "skip", "Avoiding controversial"

# Skip low quality
if quality == "low":
    return "skip", "Low quality content"

# Skip if no caption available
if not caption:
    return "skip", "Insufficient context"
```

## Confidence Scores

### How Confidence Works

**High Confidence (0.8-1.0):**
- Clear indicators
- Strong content quality
- Obvious best choice

**Medium Confidence (0.5-0.8):**
- Mixed signals
- Acceptable content
- Multiple valid options

**Low Confidence (0.0-0.5):**
- Unclear context
- Poor content info
- Ambiguous situation

### Using Confidence

```python
if confidence < 0.5:
    # Low confidence → Conservative choice
    decision = "skip"
elif confidence < 0.8:
    # Medium confidence → Simple action
    decision = "like"
else:
    # High confidence → Full engagement
    decision = "comment"
```

## Orchestrator Integration

The **Orchestrator node** uses Decision Maker for coordinated multi-action strategies:

```python
# Orchestrator calls Decision Maker
decision_result = ai_decision_maker.decide(
    options=["watch_only", "like_video", "like_and_comment", "full_engagement"],
    context=content_analysis
)

# Execute corresponding action sequence
if decision == "full_engagement":
    sequence = [pause_video, analyze, comment, like, follow]
elif decision == "like_and_comment":
    sequence = [pause_video, analyze, comment, like]
# ...
```

## Monitoring

### Decision Statistics

**Statistics Tab → AI Decisions:**
- Decision distribution (pie chart)
- Confidence trends
- Success rates per decision
- Category-specific decisions

### Decision Analysis

**action_analyser CLI:**
```bash
python action_analyser.py decisions --days 7

Output:
- Most common decisions
- Decision accuracy
- Diversity scores
- Confidence distribution
```

## Best Practices

1. **Provide Rich Context**
   - Include content analysis
   - Add platform info
   - Show action history

2. **Balance Diversity**
   - Load 30-50 recent actions
   - Calculate distribution
   - Prefer under-represented actions

3. **Respect Rate Limits**
   - Always validate decision
   - Have fallback options
   - Don't force actions

4. **Use Confidence Scores**
   - Skip on low confidence
   - Be conservative when unsure

5. **Review Decisions**
   - Check decision logs
   - Look for patterns
   - Adjust prompts

6. **Test Decision Logic**
   - Run test workflows
   - Verify diverse outcomes
   - Check spam detection

## Troubleshooting

### Always Choosing Same Action

**Problem:** AI always picks "like"

**Solutions:**
1. Explicitly request diversity in prompt
2. Show action distribution
3. Increase temperature (0.7-0.9)
4. Use Orchestrator with balance checking

### Ignoring Content Quality

**Problem:** Engaging with low quality content

**Solutions:**
1. Emphasize quality in prompt
2. Add quality-based rules
3. Set quality thresholds
4. Use content filters

### Poor Decision Reasoning

**Problem:** Reasoning doesn't make sense

**Solutions:**
1. Simplify decision options
2. Provide clearer context
3. Use structured output format
4. Review prompt clarity

### Exceeding Rate Limits

**Problem:** Decisions don't respect limits

**Solutions:**
1. Always call rate_limiter.can_perform()
2. Add validation step
3. Show remaining quota in prompt
4. Use conservative fallback

## See Also

- [Mistral AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Mistral-AI-Integration)
- [AI Decision Node](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Node)
- [Orchestrator Node](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Orchestrator-Node)
- [Advanced Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems)
