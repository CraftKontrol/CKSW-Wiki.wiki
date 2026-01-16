# Comment Selector
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Text Processing](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#8-text-processing-4-nodes) > [Comment Selector](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Selector-Node)

Generates multiple comment options with AI and lets you select the most diverse one.

The Comment Selector node is an advanced AI-powered comment generation system that creates multiple comment variations simultaneously, then intelligently selects the best one based on diversity criteria. Instead of using a single AI Comment that might be repetitive, Comment Selector generates 3-10 options, analyzes them for uniqueness, tone variety, and style differences, and picks the most distinct comment to avoid pattern detection and maintain authentic, varied engagement.

**How it works:**
1. Receives content context (caption, image, topic, etc.)
2. Generates N comment variations using AI with different seeds/styles
3. Analyzes each comment for tone, length, emoji use, question patterns, etc.
4. Calculates diversity score comparing each comment to previously used comments (stored in history)
5. Selects the comment with highest diversity score
6. Optionally stores selection in history to avoid future repetition
7. Returns selected comment for use in Text Input or Post Comment

**Parameters:**
- **context** (string): Content description or topic for comment generation
- **comment_count** (number): How many variations to generate (default: 5, range: 3-10)
- **diversity_mode** (dropdown): 'tone' (vary emotional tone), 'length' (vary word count), 'structure' (vary question/statement/emoji patterns), 'all' (comprehensive)
- **history_size** (number): How many previous comments to compare against (default: 20)
- **min_diversity_score** (number 0-1): Reject comments below this uniqueness threshold (default: 0.6)
- **style_preferences** (array): Preferred styles to include ['casual', 'enthusiastic', 'questioning', 'supportive', 'humorous']

**Output variables:**
- **{selected_comment}**: Chosen comment with highest diversity
- **{diversity_score}**: Uniqueness score of selected comment (0-1)
- **{generated_options}**: Array of all generated comments (for debugging)
- **{rejection_count}**: How many comments were below min_diversity_score

**When to use:**
- **Anti-detection:** Avoid repetitive comment patterns that flag bot behavior
- **Authentic engagement:** Maintain varied, human-like commenting style
- **Long-running workflows:** Loops that comment on 100+ posts need diversity
- **Quality assurance:** Generate multiple options to ensure at least one meets standards
- **A/B testing:** Compare different comment approaches by seeing all generated options

**Common patterns:**

Basic diverse commenting:
```
Image Caption(detail_level='brief') →
Comment Selector(
  context={caption},
  comment_count=5,
  diversity_mode='all',
  min_diversity_score=0.7
) →

Condition({diversity_score} >= 0.7) →
  Text Input(text={selected_comment}) →
  Post Comment
→ Else →
  Log('⚠️ Low diversity - skipping comment')
→ End Condition
```

Style-varied engagement:
```
Page Detect(page_type='profile') →
Social Extract(data_fields=['followers', 'username']) →

Comment Selector(
  context='Commenting on @{username} profile (followers: {followers})',
  comment_count=7,
  diversity_mode='tone',
  style_preferences=['casual', 'enthusiastic', 'supportive'],
  history_size=50
) →

Log('Selected (diversity: {diversity_score}): {selected_comment}') →
Text Input(text={selected_comment})
```

Loop with history tracking:
```
Start →
Loop(count=100, delay=30s) →

  Swipe Up + Wait(2s) →
  Image Caption(detail_level='standard') →
  
  Comment Selector(
    context={caption},
    comment_count=5,
    diversity_mode='all',
    min_diversity_score=0.65
  ) →
  
  # Only comment if diverse enough
  Condition({diversity_score} >= 0.65) →
    Text Input(text={selected_comment}) →
    Post Comment →
    Log('✓ Posted: {selected_comment}')
  → Else →
    Log('✗ Skipped - not diverse enough ({diversity_score})')
  → End Condition →
  
  Wait(10-15s)
→ End Loop
```

Multi-criteria selection:
```
# Generate comments, then manually check before posting
OCR(return_format='text_only') →
Tags Finder(mode='extract', source_text={ocr_text}) →

Comment Selector(
  context='Post about {hashtags[0]}',
  comment_count=10,
  diversity_mode='all',
  min_diversity_score=0.8
) →

# Log all options for review
Log('Generated options:
' + {generated_options}.join('
')) →
Log('Selected best: {selected_comment} (score: {diversity_score})') →

# Use selected or fallback to simple AI
Condition({diversity_score} >= 0.8) →
  Text Input(text={selected_comment})
→ Else →
  AI Comment(context='Generic positive comment') →
  Text Input(text={ai_comment})
→ End Condition
```

Quality gate:
```
# Reject if all generated comments are too similar
Comment Selector(
  context='Motivational fitness post',
  comment_count=8,
  diversity_mode='all',
  min_diversity_score=0.75
) →

Condition({rejection_count} > 6) →
  Log('⚠️ AI generated low diversity - aborting') →
  PassThrough  # Skip commenting
→ Else →
  Text Input(text={selected_comment}) →
  Post Comment
→ End Condition
```

**Best practices:** Use comment_count=5-7 (balance between quality and speed), set min_diversity_score=0.65+ for noticeable variation, enable history_size=20-50 to compare against recent comments, use diversity_mode='all' for comprehensive checking, monitor rejection_count (high values mean AI is repetitive - adjust prompt or context), combine with Context storage to track comment history across workflow runs, test generated_options manually to verify quality, use style_preferences to guide AI toward desired tones, avoid commenting if diversity_score is too low (better to skip than post repetitive content), reset history periodically in long-running bots (fresh comment pool).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `options_count` | Integer | `3` | Number of comments to generate |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| caption | Data | Content description |
| category | Data | Content category |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after selection |
| selected_comment | Data | Best comment (highest diversity) |
| all_options | Data | All generated comments |


## Usage Examples

### Example 1: Pick Best Comment

Generate 3 options, pick most unique.

**Workflow:**
```
AI Analyze → Comment Selector(options_count=3) → Text Input → Post Comment
```



Automatically selects comment with highest diversity score. Better than single AI Comment for avoiding repetition.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
