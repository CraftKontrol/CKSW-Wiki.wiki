# AI Comment
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Node)

Generates natural, contextual comments using Mistral AI based on content analysis.

The AI Comment node uses Mistral AI to generate authentic, diverse, contextual comments tailored to the specific content you're viewing. Instead of using repetitive comment templates that platforms instantly detect as spam, AI Comment analyzes the visual content, captions, categories, and sentiment to create unique, relevant responses that sound genuinely human. This is essential for avoiding comment shadowbans while maintaining meaningful engagement.

**How it works:**
1. Receives content context: screenshot, caption, image description, AI analysis results
2. Applies configured comment tone and style from AI Prompts System
3. Constructs generation prompt with content context and tone parameters
4. Sends request to Mistral AI text generation API
5. AI generates contextually appropriate comment (10-50 words typical)
6. Applies diversity checking against recent comment history
7. Returns generated comment text as {comment_text} variable
8. Ready to use with Comment → Text Input → Post Comment sequence

**Parameters:**
- **tone** (dropdown): 'friendly', 'enthusiastic', 'supportive', 'humorous', 'professional', 'casual', 'questioning'
- **length** (dropdown): 'short' (5-15 words), 'medium' (15-30 words), 'long' (30-50 words)
- **include_emoji** (boolean): Add relevant emojis (platform appropriate)
- **diversity_score** (number 0-1): Minimum uniqueness vs recent comments (0.7+ recommended)
- **context_source** (dropdown): 'screenshot', 'caption', 'analysis', 'all'
- **custom_instruction** (text): Additional generation guidance

**Tone examples:**
- **friendly**: "This is so inspiring! Love the energy you bring 😊"
- **enthusiastic**: "WOW! This is absolutely incredible!! 🔥🔥"
- **supportive**: "You're doing amazing work. Keep it up! 💪"
- **humorous**: "Not me watching this 10 times already 😂"
- **professional**: "Excellent execution. The technique here is impressive."
- **casual**: "ngl this hits different 👌"
- **questioning**: "This is fascinating! Where did you learn this?"

**Diversity score explained:**
Platforms use AI to detect repetitive commenting patterns. If you post similar comments repeatedly, you get shadowbanned (comments visible only to you). Diversity score (0-1) measures how different a new comment is from your recent comment history:
- **0.9+**: Completely unique (different words, structure, sentiment)
- **0.7-0.9**: Recommended range (similar themes but varied expression)
- **0.5-0.7**: Some repetition (acceptable occasionally)
- **Below 0.5**: High repetition risk (DANGER - spam detection likely)

AI Comment automatically rejects low diversity and regenerates until meeting threshold.

**Complete AI commenting workflow:**
```
Screenshot → Image Caption(describe_scene=true) → 
AI Analyze(quality, category, sentiment) → 
Condition(quality=='high' AND sentiment=='positive') → 
  AI Comment(
    tone='friendly',
    length='medium',
    include_emoji=true,
    diversity_score=0.75,
    context_source='all'
  ) → 
  Comment → Wait(0.5s) → 
  Text Input({comment_text}) → Wait(0.5s) → 
  Post Comment(close_after=true) → 
  Wait(3s)
```

**Niche-specific commenting with custom instructions:**

*Fitness niche:*
```
AI Comment(
  tone='supportive',
  custom_instruction='Focus on form, technique, and motivation. Mention specific exercises shown.'
)
```
Result: "Your squat form is excellent! That depth is impressive. This is motivating me to hit the gym today 💪"

*Educational content:*
```
AI Comment(
  tone='questioning',
  custom_instruction='Ask thoughtful questions about the topic. Show genuine curiosity.'
)
```
Result: "This explanation makes so much sense! Have you considered covering [related topic] next? Would love to learn more 📚"

*Creative/Art niche:*
```
AI Comment(
  tone='enthusiastic',
  custom_instruction='Compliment specific artistic elements like color, composition, technique.'
)
```
Result: "The color palette here is stunning! The way you blended those tones is chef's kiss 🎨✨"

**Category-based tone selection:**
```
AI Analyze(category={category}) → 
Condition(category=='comedy') → 
  AI Comment(tone='humorous', include_emoji=true)
→ Else If(category=='education') → 
  AI Comment(tone='questioning', length='long')
→ Else If(category=='fitness') → 
  AI Comment(tone='supportive', custom_instruction='Motivational')
→ Else → 
  AI Comment(tone='friendly', length='medium')
→ End Condition
```

Different content types get contextually appropriate comment styles.

**Diversity monitoring workflow:**
```
Loop(20) →
  [content discovery and analysis] →
  Condition(should_comment==true) →
    AI Comment(diversity_score=0.8) → 
    Condition({diversity_actual} >= 0.8) → 
      [post comment]
    → Else → 
      Log('Low diversity - skipped commenting') → 
      Context Set(diversity_failures={failures+1})
    → End Condition
  → End Condition →
  Wait(5s)
→ Loop End
```

Tracks diversity failures to adjust tone/instruction parameters.

**Best practices:** ALWAYS set diversity_score to 0.7 or higher (prevents shadowban), use context_source='all' for richest comment generation, vary tone based on content category and sentiment, include_emoji for platforms where emojis are common (TikTok, Instagram), avoid emoji on professional platforms (LinkedIn), use custom_instruction for niche-specific commenting expertise, monitor actual diversity scores (track if they meet threshold), regenerate if diversity too low (don't force posting similar comments), respect comment rate limits even with AI (10/hour maximum on TikTok), longer comments can be more unique (length='medium' or 'long'), review generated comments periodically (ensure quality and appropriateness).

**API considerations:** AI Comment uses Mistral AI API with costs per generation (~$0.001-0.003 per comment), has rate limits (typically 60/minute), requires internet connection, latency ~1-2 seconds per generation. Configure budget limits in Settings → AI Integration.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `tone` | Dropdown | `friendly` | Comment tone |
| `length` | Dropdown | `medium` | Comment length (short/medium/long) |
| `emoji_count` | Integer | `2` | Number of emoji to include |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| caption | Data | Content description |
| category | Data | Content category |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after generation |
| comment_text | Data | Generated comment |
| diversity_score | Data | Diversity vs recent comments (0-1) |


## Usage Examples

### Example 1: AI-Powered Commenting

Generate diverse, natural comments.

**Workflow:**
```
AI Analyze → AI Comment(tone='friendly', length='medium') → Comment → Text Input → Post Comment
```



## Diversity System

Automatically checks last 20 comments to ensure variety. Regenerates if diversity score < 0.7.

See: [AI Comment Generator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Generator)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
