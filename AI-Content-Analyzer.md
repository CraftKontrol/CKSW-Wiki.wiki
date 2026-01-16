# AI Content Analyzer
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Content Analyzer](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Content-Analyzer)

Intelligent content classification and analysis system.

## Overview

The Content Analyzer uses **Mistral AI** to:
- Classify content into categories
- Assess content quality
- Detect sentiment and tone
- Identify themes and topics

## Analysis Pipeline

```
Screenshot → Image Caption → Extract Labels → Build Context → AI Analysis → Classification
```

## Content Categories

Default categories:

| Category | Description | Examples |
|----------|-------------|----------|
| `creative_art` | Artistic content | Drawings, paintings, digital art |
| `funny_comedy` | Humorous content | Jokes, memes, pranks |
| `educational` | Informative content | Tutorials, tips, facts |
| `dance_music` | Performance content | Dance videos, music covers |
| `daily_life` | Lifestyle content | Vlogs, routines, cooking |
| `promotional` | Marketing content | Ads, product reviews |
| `inspirational` | Motivational content | Quotes, success stories |
| `controversial` | Sensitive topics | Politics, debates |
| `other` | Uncategorized | Doesn't fit above |

## Analysis Process

### 1. Gather Context

**From Image Caption:**
```python
caption_result = image_captioner.caption(screenshot_path)
# Returns: "A person dancing in a colorful room"
labels = ["person", "dance", "indoor", "colorful"]
```

**From UI Elements:**
```python
# Extract visible text
description_text = ui_automator.get_text_from_element("description")
hashtags = extract_hashtags(description_text)
```

### 2. Build Analysis Prompt

**Prompt Template:**
```python
prompt = f"""
Analyze this social media content and classify it.

Visual Description: {caption}
Detected Labels: {', '.join(labels)}
Hashtags: {', '.join(hashtags)}
Text Content: {description_text}

Classify into ONE category:
{category_list}

Also assess:
- Quality: low/medium/high
- Sentiment: negative/neutral/positive
- Engagement potential: 1-10

Respond in JSON format:
{{
  "category": "category_name",
  "quality": "medium",
  "sentiment": "positive",
  "engagement_score": 8,
  "reasoning": "brief explanation"
}}
"""
```

### 3. Get AI Response

```python
response = mistral_client.analyze(prompt)
result = json.loads(response.text)
```

**Example Response:**
```json
{
  "category": "dance_music",
  "quality": "high",
  "sentiment": "positive",
  "engagement_score": 9,
  "reasoning": "High-quality dance performance with energetic music"
}
```

### 4. Store in Context

```python
context["content_category"] = result["category"]
context["content_quality"] = result["quality"]
context["content_sentiment"] = result["sentiment"]
```

## Configuration

**Location:** `ai/config/content_analyzer.json`

```json
{
  "categories": [
    "creative_art",
    "funny_comedy",
    "educational",
    "dance_music",
    "daily_life",
    "promotional",
    "inspirational",
    "controversial",
    "other"
  ],
  "quality_levels": ["low", "medium", "high"],
  "sentiment_levels": ["negative", "neutral", "positive"],
  "min_confidence": 0.6,
  "cache_duration_seconds": 3600
}
```

## Custom Categories

### Adding Categories

1. Open `ai/config/content_analyzer.json`
2. Add category to list:
```json
{
  "categories": [
    "creative_art",
    "funny_comedy",
    "gaming",  // ← New category
    "sports",  // ← New category
    "other"
  ]
}
```

3. Update system prompt:
```python
"Available categories:
" +
"- gaming: Video game content, gameplay, esports
" +
"- sports: Athletic activities, sports events
" +
"..."
```

4. Restart CKSW

### Category-Specific Rules

**Example: Skip controversial content**

```python
if content_category == "controversial":
    return ActionResult(success=False, message="Skipping controversial")
```

## Quality Assessment

### Criteria

**High Quality:**
- Clear visuals
- Good lighting
- Engaging content
- Professional editing

**Medium Quality:**
- Acceptable visuals
- Decent content
- Some editing

**Low Quality:**
- Poor visuals
- Blurry or dark
- Low effort
- Spam-like

### Using Quality Scores

**In Workflows:**
```python
# Condition node
if content_quality == "high":
    # Like and comment
else:
    # Just like
```

**In AI Decisions:**
```python
prompt = f"""
Content quality: {quality}

Should we engage?
- High quality: Like + Comment
- Medium: Like only
- Low: Skip
"""
```

## Sentiment Detection

### Sentiment Levels

**Positive:**
- Happy, uplifting content
- Celebrations, achievements
- Funny, entertaining

**Neutral:**
- Informational
- Educational
- Daily activities

**Negative:**
- Sad, depressing
- Complaints, rants
- Controversial

### Engagement Strategy

```python
if sentiment == "positive":
    comment_tone = "enthusiastic"
elif sentiment == "neutral":
    comment_tone = "friendly"
else:  # negative
    comment_tone = "supportive"
```

## Engagement Scoring

**Scale:** 1-10

**Factors:**
- Visual quality
- Content uniqueness
- Emotional appeal
- Trending potential

**Usage:**
```python
if engagement_score >= 8:
    # High priority: Like, Comment, Maybe Share
elif engagement_score >= 5:
    # Medium priority: Like, Maybe Comment
else:
    # Low priority: Skip or just Like
```

## Caching System

**Purpose:** Reduce API calls and costs

**How it Works:**
1. Screenshot taken
2. Generate image hash
3. Check cache for existing analysis
4. If found: Use cached result
5. If not: Call Mistral AI, cache result

**Cache Duration:** 1 hour (configurable)

**Clear Cache:**
- Settings → Mistral AI → Clear Cache
- Or: Delete `cache/content_analysis.db`

## Performance

**Typical Analysis Time:**
- Screenshot: 0.5s
- Image Caption: 2-3s
- AI Analysis: 1-2s
- **Total: 3.5-5.5s**

**Optimization:**
- Use cached captions
- Batch multiple analyses
- Use `mistral-small-latest` for speed

## Error Handling

### Missing Data

**If no caption available:**
```python
if not caption:
    # Fallback to labels only
    prompt = f"Classify based on labels: {labels}"
```

**If no labels:**
```python
if not labels:
    # Use generic analysis
    category = "other"
    quality = "unknown"
```

### API Failures

**Retry Logic:**
1. First attempt fails
2. Wait 2 seconds
3. Retry (max 3 times)
4. If all fail: Use fallback classification

**Fallback Classification:**
```python
# Rule-based fallback
if "dance" in labels or "music" in labels:
    category = "dance_music"
elif "food" in labels or "cooking" in labels:
    category = "daily_life"
else:
    category = "other"
```

## Monitoring

**Statistics Tab:**
- Total analyses performed
- Category distribution (pie chart)
- Quality breakdown
- Sentiment trends

**Logs Tab:**
- Filter by `content_analyzer` module
- See all analysis results
- Debug classification errors

## Best Practices

1. **Always caption first**
   - Use Image Caption node before AI Analyze
   - Better context = better classification

2. **Include text content**
   - Extract descriptions/hashtags
   - More data = more accurate

3. **Review classifications**
   - Check Logs tab regularly
   - Adjust categories if needed

4. **Use caching**
   - Saves API costs
   - Faster repeated analysis

5. **Handle "other" category**
   - Don't ignore it
   - May indicate need for new category

## Troubleshooting

### Inconsistent Classifications

**Problem:** Same content gets different categories

**Solution:**
- Lower temperature (0.2-0.4)
- Add more specific prompts
- Use caching

### Too Many "other" Categories

**Problem:** Most content classified as "other"

**Solution:**
- Add more specific categories
- Improve prompt descriptions
- Include more context

### Slow Analysis

**Problem:** Takes too long per content

**Solution:**
- Use `mistral-small-latest`
- Reduce max tokens
- Enable caching

## See Also

- [Mistral AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Mistral-AI-Integration)
- [AI Analyze Node](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Analyze-Node)
- [Image Caption Node](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Image-Caption-Node)
- [Content Classifier Node](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Content-Classifier-Node)
