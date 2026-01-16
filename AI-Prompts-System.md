# AI Prompts System
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Prompts System](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Prompts-System)

Complete guide to customizing and managing AI prompts.

## Overview

CKSW uses three types of AI prompts:
- **System Prompts**: Define AI personality/role
- **Task Prompts**: Specific instructions per task
- **Context Prompts**: Dynamic runtime context

## Prompt Structure

### Complete Prompt Format

```python
full_prompt = f"""
{system_prompt}

{task_prompt}

{context_data}

{output_format}
"""
```

**Example:**
```python
"""
You are a friendly social media engagement assistant.

Analyze this content and classify it into a category.

Content Description: A person dancing in a colorful room
Labels: person, dance, indoor, colorful
Hashtags: #dance #viral

Respond with ONE category name only.
Categories: creative_art, funny_comedy, educational, dance_music, daily_life, other
"""
```

## System Prompts

Define AI personality and role.

**Location:** `ai/prompts/system_prompts.json`

```json
{
  "content_analyzer": "You are an expert social media content analyst. Your job is to accurately classify and assess content quality. Be objective and consistent.",
  
  "comment_generator": "You are a friendly, engaging social media user. You write natural, human-like comments that are positive and supportive. Avoid spam and promotional language.",
  
  "decision_maker": "You are a strategic social media engagement advisor. You make balanced decisions considering content quality, platform guidelines, and action diversity. Prioritize authentic engagement."
}
```

### Customizing System Prompts

**Example: More Casual Tone**
```json
{
  "comment_generator": "You're a chill social media user who loves discovering cool content. Write super casual, friendly comments like you're texting a friend. Keep it real and fun."
}
```

**Example: Professional Tone**
```json
{
  "comment_generator": "You are a professional content creator providing constructive feedback. Write polite, thoughtful comments that add value to discussions."
}
```

## Task Prompts

Specific instructions for each AI operation.

**Location:** `ai/prompts/task_prompts.json`

```json
{
  "analyze_content": """
Analyze this social media content:

Caption: {caption}
Labels: {labels}
Hashtags: {hashtags}

Classify into ONE category:
{categories}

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
""",

  "generate_comment": """
Generate a {tone} comment for this content:

Content: {caption}
Category: {category}
Sentiment: {sentiment}

Requirements:
- Language: {language}
- Length: {word_count} words
- Emoji: {emoji_count}
- Be natural and genuine

Comment:
""",

  "make_decision": """
Given this content analysis:

Category: {category}
Quality: {quality}
Sentiment: {sentiment}

Recent actions:
{history}

Choose ONE action from: {options}

Consider:
1. Content quality
2. Action diversity
3. Rate limits

Respond format: action|reasoning
"""
}
```

### Adding Custom Tasks

**Example: Add Hashtag Generator**

1. Edit `task_prompts.json`:
```json
{
  "generate_hashtags": """
Generate relevant hashtags for this content:

Description: {caption}
Category: {category}
Platform: {platform}

Requirements:
- 3-5 hashtags
- Mix popular and niche
- Platform-appropriate
- No spam tags

Hashtags:
"""
}
```

2. Use in code:
```python
prompt = prompt_manager.get_task_prompt(
    "generate_hashtags",
    caption=caption,
    category=category,
    platform="tiktok"
)
```

## Context Templates

Dynamic runtime data injection.

### Variable Placeholders

**Supported Formats:**
- `{variable}`: Simple replacement
- `{variable|default}`: With fallback
- `{variable:format}`: With formatting

**Examples:**
```python
# Simple
"Content: {caption}"
→ "Content: Person dancing"

# With default
"Text: {text|No text available}"
→ "Text: No text available"  (if text is None)

# With formatting
"Confidence: {confidence:.2f}"
→ "Confidence: 0.85"
```

### Common Context Variables

**Content Analysis:**
```python
{
    "caption": "Description of content",
    "labels": ["label1", "label2"],
    "hashtags": ["#tag1", "#tag2"],
    "category": "dance_music",
    "quality": "high",
    "sentiment": "positive"
}
```

**Comment Generation:**
```python
{
    "tone": "friendly",
    "language": "english",
    "word_count": 8,
    "emoji_count": 2,
    "engagement": "medium"
}
```

**Decision Making:**
```python
{
    "options": ["like", "comment", "skip"],
    "history": "Last 10 actions: like, like, comment, skip, like...",
    "rate_limits": "Likes: 25/30, Comments: 5/10"
}
```

## Prompt Templates

Reusable prompt patterns.

**Location:** `ai/prompts/templates/`

### Content Classification Template

**File:** `classify_content.txt`
```
Analyze and classify this {platform} content:

Visual Description: {caption}
Detected Elements: {labels}
Text Content: {text_content}

Classification Categories:
{category_list}

Assessment Criteria:
- Relevance to categories
- Content quality indicators
- Engagement potential
- Sentiment tone

Output Format:
category|quality|sentiment|score|reasoning
```

### Comment Template

**File:** `generate_comment.txt`
```
Generate a {tone}, {engagement} comment for:

Content Type: {category}
Description: {caption}
Mood: {sentiment}

Style Guidelines:
- Language: {language}
- Word count: {word_count}
- Emoji count: {emoji_count}
- Tone: {tone}

Avoid:
- Spam phrases
- Promotional content
- Generic reactions

Comment:
```

### Using Templates

```python
template = prompt_manager.load_template("classify_content.txt")
prompt = template.format(
    platform="tiktok",
    caption=caption,
    labels=", ".join(labels),
    text_content=text,
    category_list="
".join(f"- {cat}" for cat in categories)
)
```

## Prompt Variables

### Built-in Variables

Available in all prompts:

| Variable | Description | Example |
|----------|-------------|---------|
| `{timestamp}` | Current time | "2025-01-20 14:30:00" |
| `{platform}` | Active platform | "tiktok" |
| `{language}` | User language | "english" |
| `{user_tone}` | Settings tone | "friendly" |
| `{engagement_level}` | Settings engagement | "medium" |

### Custom Variables

Add via Context Set node:

```python
# In workflow
Context Set(
    key="custom_instruction",
    value="Focus on dance moves"
)

# In prompt
"Additional context: {custom_instruction}"
```

## Prompt Engineering Tips

### 1. Be Specific

**Bad:**
```
"Analyze this content."
```

**Good:**
```
"Analyze this TikTok video caption and classify it into ONE of these categories: dance, comedy, educational. Consider visual elements and hashtags."
```

### 2. Use Examples

**Add example outputs:**
```
Examples:
- "Person dancing to music" → dance_music
- "Funny cat video" → funny_comedy
- "Cooking tutorial" → educational

Now classify: {caption}
```

### 3. Constrain Output

**Specify format:**
```
Respond with ONLY the category name. No explanation.
Valid responses: dance_music, funny_comedy, educational, other

Your response:
```

### 4. Add Context

**Include relevant info:**
```
Content: {caption}
Platform: {platform}
Previous actions: {history}
Available quota: {rate_limits}

Decision:
```

### 5. Use Step-by-Step

**Break down complex tasks:**
```
Step 1: Identify content type from labels: {labels}
Step 2: Assess quality from visual description: {caption}
Step 3: Determine engagement potential
Step 4: Classify into category

Final category:
```

## Testing Prompts

### Manual Testing

**Via Node Editor:**
1. Create test workflow
2. Add AI Analyze/Comment/Decision node
3. Set test parameters
4. Run and check output
5. Review Logs tab for full prompt sent

### Batch Testing

**Python script:**
```python
test_cases = [
    {"caption": "Person dancing", "expected": "dance_music"},
    {"caption": "Funny dog", "expected": "funny_comedy"},
    {"caption": "How to code", "expected": "educational"}
]

for test in test_cases:
    result = ai_analyze(test["caption"])
    assert result == test["expected"]
```

### A/B Testing

**Compare prompt variations:**
```python
prompt_v1 = "Classify: {caption}"
prompt_v2 = "Analyze and classify this content: {caption}. Categories: ..."

# Test both
results_v1 = test_prompt(prompt_v1, test_data)
results_v2 = test_prompt(prompt_v2, test_data)

# Compare accuracy
print(f"V1 accuracy: {accuracy(results_v1)}")
print(f"V2 accuracy: {accuracy(results_v2)}")
```

## Versioning Prompts

**Keep track of changes:**

```json
{
  "version": "1.2.0",
  "last_updated": "2025-01-20",
  "prompts": {
    "analyze_content_v1": "Original prompt...",
    "analyze_content_v2": "Improved prompt...",
    "analyze_content": "Current active prompt..."
  },
  "changelog": [
    "v1.2.0: Added quality assessment",
    "v1.1.0: Improved category descriptions",
    "v1.0.0: Initial version"
  ]
}
```

## Best Practices

1. **Keep System Prompts Concise**
   - 1-2 sentences max
   - Define role/personality only

2. **Make Task Prompts Specific**
   - Clear instructions
   - Explicit output format
   - Include examples

3. **Use Context Wisely**
   - Only include relevant data
   - Format data clearly
   - Avoid information overload

4. **Test Thoroughly**
   - Test with varied inputs
   - Check edge cases
   - Validate output format

5. **Version Control**
   - Track prompt changes
   - Keep old versions
   - Document improvements

6. **Monitor Performance**
   - Track success rates
   - Review failure cases
   - Iterate on prompts

## Troubleshooting

### AI Not Following Instructions

**Problem:** Output doesn't match requested format

**Solutions:**
1. Be more explicit in prompt
2. Add output format examples
3. Use constraining language ("ONLY", "MUST")
4. Lower temperature (0.2-0.4)

### Inconsistent Classifications

**Problem:** Same input gives different outputs

**Solutions:**
1. Lower temperature
2. Add more specific criteria
3. Use examples in prompt
4. Include step-by-step reasoning

### Too Verbose Responses

**Problem:** AI writes too much

**Solutions:**
1. Add length constraints
2. Specify word/sentence count
3. Use "brief", "concise" in prompt
4. Set max_tokens lower

### Generic Outputs

**Problem:** Responses are too generic

**Solutions:**
1. Add more context
2. Request specific details
3. Increase temperature (0.7-0.9)
4. Use creative language in prompt

## See Also

- [Mistral AI Integration](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Mistral-AI-Integration)
- [AI Content Analyzer](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Content-Analyzer)
- [AI Comment Generator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Generator)
- [AI Decision Maker](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Maker)
