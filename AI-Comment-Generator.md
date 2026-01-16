# AI Comment Generator
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Comment Generator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Generator)

Generate natural, diverse, human-like comments using AI.

## Overview

The Comment Generator creates comments that:
- Match content context
- Sound natural and human
- Avoid spam detection
- Maintain diversity
- Follow platform guidelines

## Generation Pipeline

```
Content Analysis → Load History → Build Prompt → Mistral AI → Diversity Check → Comment
```

## Comment Styles

### Tone Settings

**Location:** Settings → AI Personality → Tone

| Tone | Style | Example |
|------|-------|---------|
| `friendly` | Warm, casual | "This is so cool! 😊" |
| `enthusiastic` | Excited, energetic | "OMG THIS IS AMAZING!! 🔥🔥🔥" |
| `casual` | Laid-back, chill | "nice one" |
| `professional` | Formal, polite | "Excellent work on this." |
| `supportive` | Encouraging | "You're doing great! Keep it up! 💪" |
| `humorous` | Funny, playful | "lol this made my day 😂" |

### Engagement Levels

**Location:** Settings → AI Personality → Engagement

| Level | Length | Emoji | Style |
|-------|--------|-------|-------|
| `low` | 1-3 words | 0-1 | "nice", "cool" |
| `medium` | 4-10 words | 1-2 | "This is really good!" |
| `high` | 11-20 words | 2-4 | "I absolutely love this! The creativity here is amazing! 🔥✨" |

### Emoji Usage

**Location:** Settings → AI Personality → Emoji Mode

- `none`: No emoji
- `occasional`: 1 emoji per comment
- `moderate`: 1-2 emoji ✓ Default
- `heavy`: 2-4 emoji

**Common Emoji:**
- 🔥 Fire (hype, cool)
- 😂 Laughing (funny)
- 💯 100 (perfect, agree)
- ❤️ Heart (love, like)
- 👏 Clap (applause)
- ✨ Sparkles (beautiful)

## Prompt Engineering

### Basic Prompt Template

```python
prompt = f"""
Generate a {tone} social media comment for this content:

Content Type: {category}
Description: {caption}
Sentiment: {sentiment}

Requirements:
- Language: {language}
- Length: {word_count} words
- Emoji: {emoji_count}
- Tone: {tone}

Guidelines:
- Be natural and human-like
- Match the content's vibe
- Avoid spam phrases
- No promotional content
- Keep it genuine

Comment:
"""
```

### Advanced Prompt with Diversity

```python
prompt = f"""
Generate a unique {tone} comment for this content:

Content: {caption}
Category: {category}

Recent comments you've made:
{recent_comments}

NEW COMMENT REQUIREMENTS:
- Different words/phrases than recent comments
- Fresh perspective or reaction
- {language} language
- {word_count} words
- {emoji_count} emoji

Avoid repeating:
- Same sentence structures
- Common phrases from history
- Generic reactions

Comment:
"""
```

### Context-Aware Prompts

**For Dance Videos:**
```python
"Generate an enthusiastic comment about this dance performance. 
Mention the moves, energy, or style. Use fire emoji."
```

**For Art:**
```python
"Generate an appreciative comment about this artwork.
Mention colors, creativity, or technique. Use sparkles emoji."
```

**For Comedy:**
```python
"Generate a fun, lighthearted comment about this funny content.
Show you found it amusing. Use laughing emoji."
```

## Diversity System

### Why Diversity Matters

**Problems without diversity:**
- Platform spam detection
- Looks robotic
- Boring for followers
- Account flagging risk

**Benefits of diversity:**
- Natural appearance
- Avoids bans
- Engaging variety
- Human-like behavior

### Diversity Score Calculation

```python
def calculate_diversity(new_comment, recent_comments):
    # Word overlap
    word_similarity = jaccard_similarity(new_words, history_words)
    
    # Phrase overlap
    phrase_similarity = common_phrases_ratio(new, recent)
    
    # Structure similarity
    structure_sim = length_and_pattern_match(new, recent)
    
    # Combined score (0.0 - 1.0)
    diversity = 1.0 - ((word_sim + phrase_sim + structure_sim) / 3)
    
    return diversity
```

**Score Interpretation:**
- `0.9-1.0`: Highly diverse ✓ Excellent
- `0.7-0.9`: Good diversity ✓ Good
- `0.5-0.7`: Some repetition ⚠️ Acceptable
- `0.0-0.5`: Too similar ❌ Reject

### Diversity Checking

**Automatic Checking:**
1. Generate comment
2. Calculate diversity score
3. If score < 0.7: Regenerate
4. Max 3 regeneration attempts
5. If all fail: Use best attempt

**Manual Checking:**
- Use Comment Selector node
- Generates 3-5 options
- Shows diversity scores
- Pick best one

## Configuration

**Location:** `ai/config/comment_generator.json`

```json
{
  "language": "english",
  "default_tone": "friendly",
  "default_engagement": "medium",
  "emoji_mode": "moderate",
  "word_count": {
    "low": [1, 3],
    "medium": [4, 10],
    "high": [11, 20]
  },
  "emoji_count": {
    "none": 0,
    "occasional": 1,
    "moderate": 2,
    "heavy": 4
  },
  "diversity_threshold": 0.7,
  "max_regeneration_attempts": 3,
  "banned_phrases": [
    "check out my profile",
    "follow me",
    "visit my page",
    "dm for collab"
  ]
}
```

## Language Support

### Supported Languages

- English (default)
- Spanish
- French
- German
- Italian
- Portuguese
- Japanese (limited)

### Setting Language

**Global:**
- Settings → AI Personality → Language

**Per Comment:**
```python
# In AI Comment node properties
language = "spanish"
```

**Example Outputs:**
```python
# English
"This is awesome! 🔥"

# Spanish
"¡Esto es increíble! 🔥"

# French
"C'est génial ! 🔥"
```

## Banned Phrases

### Spam Prevention

**Auto-filtered phrases:**
- "Follow me"
- "Check out my profile"
- "DM for collab"
- "Link in bio"
- Excessive hashtags
- Promotional content

**Custom Bans:**

Add to `banned_phrases` in config:
```json
{
  "banned_phrases": [
    "check out my",
    "visit my page",
    "follow back",
    "f4f",
    "l4l"
  ]
}
```

### Content Filtering

**CKSW automatically rejects comments with:**
- URLs or links
- Spam keywords
- Excessive caps
- Repeated characters (e.g., "cooooool")
- Suspicious patterns

## History Integration

### Loading Recent Comments

```python
recent = database.get_recent_comments(
    platform="tiktok",
    limit=20,
    days=7
)
```

**Used for:**
- Diversity checking
- Pattern detection
- Avoiding repetition

### Comment Storage

**Automatic Storage:**
- Every posted comment saved
- Includes:
  - Text content
  - Timestamp
  - Platform
  - Diversity score
  - Tone/engagement used

**Database Table:**
```sql
CREATE TABLE comments (
    id INTEGER PRIMARY KEY,
    text_content TEXT,
    diversity_score REAL,
    language TEXT,
    tone TEXT,
    emoji_count INTEGER,
    timestamp DATETIME
);
```

## Quality Control

### Post-Generation Checks

1. **Length Check**
   - Within word count range
   - Not too short/long

2. **Emoji Check**
   - Correct emoji count
   - Appropriate emoji for context

3. **Tone Check**
   - Matches requested tone
   - Not too formal/casual

4. **Spam Check**
   - No banned phrases
   - No promotional content

5. **Diversity Check**
   - Score above threshold
   - Not too similar to recent

### Rejection Reasons

**Common Rejections:**
- "Too similar to recent comments"
- "Contains banned phrase: ..."
- "Length outside acceptable range"
- "Inappropriate emoji for tone"

**Handling Rejections:**
1. Log rejection reason
2. Regenerate with adjusted prompt
3. Max 3 attempts
4. If all fail: Skip commenting

## Performance

**Typical Generation Time:**
- Prompt building: 0.1s
- History loading: 0.2s
- Mistral AI call: 1-2s
- Diversity check: 0.1s
- **Total: 1.4-2.4s**

**Optimization:**
- Cache recent comments
- Use `mistral-medium-latest`
- Limit history to 20 comments
- Batch multiple generations

## Monitoring

### Statistics

**Statistics Tab → Comments:**
- Total comments generated
- Average diversity score
- Most used tones
- Language distribution
- Emoji usage patterns

### Comment Analysis

**action_analyser CLI:**
```bash
python action_analyser.py analyze --comments

Output:
- Comment similarity scores
- Repeated phrases detection
- Tone distribution
- Diversity trends
```

## Best Practices

1. **Vary Tone Regularly**
   - Don't always use same tone
   - Match content sentiment

2. **Use Comment Selector**
   - Generate multiple options
   - Pick most diverse

3. **Review History**
   - Check recent comments weekly
   - Look for repetition patterns

4. **Adjust Prompts**
   - Refine based on output quality
   - Add content-specific details

5. **Monitor Diversity**
   - Keep scores above 0.7
   - Regenerate if too similar

6. **Platform-Specific Styles**
   - TikTok: Casual, emoji-heavy
   - Instagram: Slightly more polished
   - LinkedIn: Professional tone

## Troubleshooting

### Repetitive Comments

**Problem:** Comments sound too similar

**Solutions:**
1. Increase diversity threshold (0.8)
2. Load more history (30 comments)
3. Increase temperature (0.8-0.9)
4. Use Comment Selector

### Generic Comments

**Problem:** Comments are too generic ("nice", "cool")

**Solutions:**
1. Increase engagement level (high)
2. Add more context to prompt
3. Specify content-specific requirements

### Wrong Language

**Problem:** Comments in wrong language

**Solutions:**
1. Check Settings → AI Personality → Language
2. Specify language in AI Comment node
3. Add "Respond in {language}" to prompt

### Too Formal/Informal

**Problem:** Tone doesn't match platform

**Solutions:**
1. Adjust tone setting
2. Use platform-specific profiles
3. Review generated examples

## See Also

- [Mistral AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Mistral-AI-Integration)
- [AI Comment Node](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Node)
- [Comment Selector Node](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Selector-Node)
- [AI Prompts System](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Prompts-System)
