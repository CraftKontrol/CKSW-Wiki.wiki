# Mistral AI Integration
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [Mistral AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Mistral-AI-Integration)

Complete integration guide for Mistral AI service.

## Overview

CKSocialWorker uses **Mistral AI** for:
- Content analysis and classification
- Intelligent comment generation
- Decision-making based on content
- Context-aware responses

## API Setup

### 1. Get API Key

1. Visit [Mistral AI Console](https://console.mistral.ai/)
2. Create account or sign in
3. Navigate to **API Keys**
4. Click **Create New Key**
5. Copy the key (starts with `sk-...`)

### 2. Configure CKSW

**Settings → Mistral AI:**
- **API Key**: Paste your key
- **Model**: Choose model (see below)
- **Temperature**: 0.0-1.0 (creativity)
- **Max Tokens**: Response length limit

**Example Configuration:**
```json
{
  "mistral_api_key": "sk-xxxxxxxxxxxxx",
  "mistral_model": "mistral-medium-latest",
  "mistral_temperature": 0.7,
  "mistral_max_tokens": 150
}
```

### 3. Test Connection

1. Settings → Mistral AI → **Test Connection**
2. Should show: "✓ Connection successful"
3. If error: Check API key and internet connection

## Available Models

| Model | Speed | Quality | Cost | Use Case |
|-------|-------|---------|------|----------|
| `mistral-small-latest` | Fast | Good | Low | Simple classification |
| `mistral-medium-latest` | Medium | Better | Medium | Comment generation |
| `mistral-large-latest` | Slow | Best | High | Complex analysis |

**Recommendations:**
- **Content Analysis**: `mistral-small-latest` (fast, accurate)
- **Comment Generation**: `mistral-medium-latest` (creative, natural)
- **Decision Making**: `mistral-small-latest` (quick, reliable)

## Temperature Settings

Controls randomness/creativity:

- **0.0-0.3**: Deterministic, consistent
- **0.4-0.7**: Balanced creativity ✓ Recommended
- **0.8-1.0**: Very creative, unpredictable

**Examples:**
```python
# Consistent classification
temperature = 0.2

# Natural comments
temperature = 0.7

# Creative storytelling
temperature = 0.9
```

## Token Limits

Max tokens controls response length:

- **50 tokens**: ~1 sentence
- **150 tokens**: ~1-2 paragraphs ✓ Default
- **500 tokens**: ~1 page

**Cost Impact:**
- More tokens = higher API costs
- Set appropriate limits per use case

## Prompt Engineering

### Content Analysis Prompt

```python
prompt = f"""
Analyze this social media content:

Caption: {caption}
Labels: {labels}
Context: {context}

Classify into ONE category:
- creative_art
- funny_comedy
- educational
- dance_music
- daily_life
- promotional
- other

Respond with ONLY the category name.
"""
```

### Comment Generation Prompt

```python
prompt = f"""
Generate a {tone} comment for this content:

Type: {content_type}
Caption: {caption}
Language: {language}

Requirements:
- {length} words
- {emoji_count} emoji
- Engaging and natural
- Avoid spam patterns

Comment:
"""
```

### Decision Making Prompt

```python
prompt = f"""
Given this content analysis:

Category: {category}
Quality: {quality}
Sentiment: {sentiment}

Recent actions:
{recent_history}

Choose ONE action from: {options}

Consider:
- Diversity (avoid repeating actions)
- Content quality
- Platform guidelines

Respond with: action|reasoning
"""
```

## Error Handling

### Common Errors

**401 Unauthorized:**
- Invalid API key
- Check Settings → Mistral AI → API Key

**429 Rate Limit:**
- Too many requests
- Wait 60 seconds
- Reduce workflow speed

**500 Server Error:**
- Mistral AI service issue
- Retry after 5 minutes
- Check [Mistral Status](https://status.mistral.ai/)

**Timeout:**
- Slow response from API
- Increase timeout in settings
- Use smaller model

### Retry Logic

Built-in retry system:
1. First attempt fails
2. Wait 2 seconds
3. Retry (max 3 attempts)
4. Return error if all fail

## Rate Limiting

**Mistral AI Limits (per API key):**
- Free tier: 100 requests/minute
- Paid tier: Depends on plan

**CKSW Safeguards:**
- Automatic request spacing
- Queue system for bulk operations
- Cache common responses

## Cost Management

### Pricing (approximate)

| Model | Cost per 1M tokens |
|-------|-------------------|
| small-latest | $0.50 |
| medium-latest | $2.00 |
| large-latest | $8.00 |

### Optimization Tips

1. **Use appropriate models**
   - Don't use `large` for simple tasks

2. **Limit max tokens**
   - Set to minimum needed
   - Default 150 is often enough

3. **Cache responses**
   - CKSW automatically caches for 1 hour

4. **Batch operations**
   - Use Orchestrator for multiple decisions

## Privacy & Security

**Data Sent to Mistral:**
- Screenshot captions (if using Image Caption)
- Text content from OCR
- Context variables
- Prompts you configure

**NOT Sent:**
- Raw screenshots
- Personal device info
- Full UI hierarchies
- Database content

**Best Practices:**
- Don't include sensitive info in prompts
- Use generic descriptions
- Review prompts before sending

## Advanced Configuration

### Custom System Prompts

**Location:** `ai/prompts/system_prompts.json`

```json
{
  "content_analyzer": "You are an expert social media analyst...",
  "comment_generator": "You are a friendly social media user...",
  "decision_maker": "You are a strategic engagement advisor..."
}
```

### Response Parsing

CKSW automatically parses:
- JSON responses: `{"category": "funny", "confidence": 0.95}`
- Pipe-separated: `action|reasoning`
- Plain text: Direct classification

### Fallback System

If Mistral AI fails:
1. Try local rule-based classification
2. Use default actions
3. Log error for review

## Monitoring

**Settings → Mistral AI → Statistics:**
- Total requests made
- Success/error rates
- Average response time
- Token usage this month

**Logs Tab:**
- Filter by `mistral_ai` module
- See all API calls
- Debug failed requests

## Troubleshooting

### Slow Responses

**Solution:**
1. Use smaller model (`small-latest`)
2. Reduce max tokens
3. Check internet speed

### Poor Quality Outputs

**Solution:**
1. Improve prompt clarity
2. Add more context
3. Increase temperature slightly
4. Try larger model

### Repetitive Comments

**Solution:**
1. Increase temperature (0.7-0.9)
2. Add diversity prompts
3. Use Comment Selector node

## See Also

- [AI Content Analyzer](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Content-Analyzer)
- [AI Comment Generator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Generator)
- [AI Decision Maker](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Maker)
- [AI Prompts System](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Prompts-System)
