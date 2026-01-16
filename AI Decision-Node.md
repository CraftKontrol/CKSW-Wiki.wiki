# AI Decision
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Decision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Node)

Uses AI to make complex multi-factor decisions in workflows.

The AI Decision node leverages Mistral AI's reasoning capabilities to make sophisticated decisions based on multiple inputs, context, and custom criteria that would be extremely complex to express with traditional Condition nodes. Instead of manually defining every possible decision rule with nested conditions, you describe what you want in natural language and let the AI evaluate whether to proceed based on holistic analysis of all available information.

**How it works:**
1. Receives decision criteria (natural language description)
2. Collects all relevant context: screenshots, analysis results, extracted data, variables
3. Constructs decision prompt with criteria and context
4. Sends to Mistral AI with reasoning request
5. AI evaluates all factors holistically and returns boolean decision (true/false)
6. Includes reasoning explanation (why decision was made)
7. Execution splits based on result: true output or false output

**Parameters:**
- **decision_criteria** (text): Natural language description of when to return true
- **context_variables** (array): Which Context variables to include in decision
- **confidence_threshold** (number 0-1): Minimum AI confidence required (default: 0.7)
- **explain** (boolean): Include reasoning in output (useful for debugging)
- **timeout** (number): Maximum seconds for AI response (default: 8)

**When to use:**
- Decisions involving many interconnected factors
- Subjective assessments ("is this authentic?", "would my audience like this?")
- Complex business logic too intricate for Condition nodes
- Natural language rules easier than boolean expressions
- Adaptive decisions that learn from context
- Nuanced evaluations requiring reasoning

**Example scenarios:**

**Scenario 1: Sophisticated follow decision**
```
Screenshot → AI Analyze → Open Profile → Social Extract('followers', 'posts_count', 'bio') → 
AI Decision(
  decision_criteria='Follow if: creator is authentic (not bot/spam), 
                     has 5k-500k followers (not too small, not too big),
                     posts regularly (10+ posts), 
                     content quality is consistently high (based on screenshot analysis),
                     bio indicates they are a real person in our niche,
                     engagement ratio seems natural (not inflated)',
  context_variables=['quality', 'category', 'followers', 'posts_count', 'bio', 'engagement_score']
) → 
  TRUE: Follow + Like + Comment
  FALSE: Skip
```

Traditional Condition nodes would require 10+ nested conditions. AI Decision evaluates holistically.

**Scenario 2: Comment appropriateness decision**
```
Open Comments → Screenshot → OCR → Text Extract → 
AI Decision(
  decision_criteria='Only comment if: existing comments are positive and constructive,
                     no controversial topics in comments,
                     creator seems responsive to comments,
                     conversation quality is high,
                     our comment would add value (not generic spam)',
  context_variables=['existing_comments', 'sentiment', 'category']
) →
  TRUE: AI Comment → [post comment]
  FALSE: Like only (skip commenting)
```

**Scenario 3: Content authenticity verification**
```
Screenshot → Image Caption → AI Analyze → 
AI Decision(
  decision_criteria='Engage only if content appears: genuinely original (not stolen/reposted),
                     authentic (not staged or fake),
                     creator put real effort into it,
                     aligns with community values,
                     not clickbait or misleading',
  confidence_threshold=0.8
) →
  TRUE: Full engagement (like, comment, follow, share)
  FALSE: Skip entirely
```

**Scenario 4: Adaptive engagement timing**
```
Context Get(recent_engagement_stats, time_of_day, content_saturation) → 
AI Decision(
  decision_criteria='Should I engage now based on: my recent engagement stats (am I close to rate limits?),
                     current time of day (is my audience active now?),
                     content saturation (have I engaged with similar content recently?),
                     platform activity levels (high competition for attention?)',
  context_variables=['recent_engagement_stats', 'time_of_day', 'content_saturation', 'hour_engagement_count', 'day_engagement_count']
) →
  TRUE: Proceed with engagement
  FALSE: Wait(300) and try next content
```

**Scenario 5: Multi-platform strategy decision**
```
AI Analyze → Social Extract → Context Get(strategy_goals) → 
AI Decision(
  decision_criteria='Based on my growth strategy ({strategy_goals}),
                     should I engage with this content?
                     Consider: content quality, creator size, niche relevance,
                     potential ROI (will they engage back?),
                     strategic value (networking opportunity?)',
  context_variables=['strategy_goals', 'quality', 'category', 'followers', 'engagement_score']
) →
  TRUE: Strategic engagement
  FALSE: Pass (not aligned with strategy)
```

**Advantages over Condition nodes:**
- **Simplicity**: One natural language description vs dozens of boolean conditions
- **Holistic**: Evaluates multiple factors in context, not just isolated rules
- **Flexible**: Easy to adjust criteria without rebuilding complex logic
- **Adaptive**: Can incorporate subtle patterns humans describe but struggle to code
- **Explainable**: AI provides reasoning for decisions (debugging and refinement)

**Decision criteria best practices:**
- Be specific about what constitutes "true" (when to proceed)
- List all important factors to consider
- Include edge cases and exclusions
- Specify acceptable ranges for numeric values
- Mention red flags that should result in "false"
- Use examples if helpful ("like videos similar to X but not Y")

**Context integration:**
```
[Collect multiple data points] →
Context Set(all_data={compiled_information}) → 
AI Decision(
  decision_criteria='Your complex decision rules',
  context_variables=['all_data']
) →
[Execution splits based on decision]
```

**Performance notes:**
- **Latency**: ~2-4 seconds per decision (AI processing time)
- **Cost**: Mistral AI API costs apply (~$0.002-0.005 per decision)
- **Accuracy**: Confidence threshold filters low-certainty decisions
- **Deterministic**: Same inputs usually produce same outputs (slight variation possible)

**Best practices:** Use for genuinely complex decisions (don't overuse for simple AND/OR logic), provide clear, specific decision criteria, include all relevant context variables, set appropriate confidence_threshold (0.7-0.8 standard, 0.9+ for critical decisions), enable explain during development (understand AI reasoning), cache decisions when possible (don't re-evaluate identical situations), monitor decision accuracy over time (refine criteria if needed), fall back to traditional Condition nodes for simple boolean logic, combine with History tracking to learn optimal criteria.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `options` | List | `like,comment,skip` | Available actions |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| category | Data | Content category |
| quality | Data | Content quality |
| sentiment | Data | Content sentiment |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after decision |
| decision | Data | Chosen action |
| reasoning | Data | Decision reasoning |


## Usage Examples

### Example 1: Smart Engagement

Let AI decide like/comment/skip.

**Workflow:**
```
AI Analyze → AI Decision(options=['like','comment','skip']) → Condition(decision=='like'): Like
```



## Decision Factors

1. Content quality & sentiment
2. Recent action diversity
3. Platform rate limits
4. Category preferences

See: [AI Decision Maker](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Maker)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
