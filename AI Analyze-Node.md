# AI Analyze
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Analyze](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Analyze-Node)

Analyzes content using Mistral AI vision and returns structured analysis results.

The AI Analyze node is CKSW's most powerful content understanding tool. It sends screenshots, extracted text, captions, and other context to Mistral AI's vision model, which analyzes the content and returns structured data including quality assessment, content category, engagement prediction, sentiment analysis, topic detection, and custom analysis fields. This enables sophisticated decision-making in automation workflows, allowing you to selectively engage with high-quality, relevant content instead of indiscriminately interacting with everything.

**How it works:**
1. Receives input data: screenshot, caption text, OCR text, image description
2. Constructs analysis prompt from AI Prompts System configuration
3. Sends data to Mistral AI vision API (pixtral-large-latest model)
4. AI analyzes visual content, text, and context holistically
5. Returns structured JSON response with analysis fields
6. Parses results into usable variables for Condition nodes
7. Optionally stores results in Context for later use

**Standard output fields:**
- **quality** (string): 'high', 'medium', 'low' - Overall content quality assessment
- **category** (string): Content classification (e.g., 'dance', 'comedy', 'education', 'fitness')
- **engagement_score** (number 1-10): Predicted engagement potential
- **sentiment** (string): 'positive', 'neutral', 'negative', 'mixed'
- **topics** (array): Key topics and themes detected
- **has_text** (boolean): Whether significant text overlay exists
- **is_advertisement** (boolean): Commercial/promotional content detection
- **is_original** (boolean): Original vs reposted/stolen content detection
- **virality_potential** (number 1-10): Likelihood of going viral
- **audience_match** (number 0-1): How well content matches your target audience

**Parameters:**
- **analysis_type** (dropdown): 'full' (all fields), 'quality_only', 'category_only', 'custom'
- **custom_prompt** (text): Additional analysis instructions for AI
- **include_context** (boolean): Include previous context from Context nodes
- **save_to_context** (boolean): Store results in Context variables
- **timeout** (number): Maximum seconds to wait for AI response (default: 10)

**When to use:**
- Selective engagement (only interact with high-quality content)
- Niche targeting (find content in your specific category)
- Quality filtering (avoid low-effort or spam content)
- Sentiment-based decisions (engage with positive communities)
- Advertisement avoidance (skip promotional content)
- Original content support (prefer creators over reposters)
- Virality prediction (engage early with potential viral content)

**Selective engagement pattern - quality and niche filtering:**
```
Screenshot → Image Caption(describe_scene=true) → 
AI Analyze(
  analysis_type='full',
  custom_prompt='Focus on dance styles and music genres'
) → 
Condition(
  quality=='high' AND 
  category IN ['dance', 'choreography'] AND 
  engagement_score >= 8 AND
  is_advertisement==false AND
  sentiment=='positive'
) → 
  Like + Comment + Follow
```

**Advanced pattern - virality detection and early engagement:**
```
Loop(100) →
  Screenshot → Image Caption → AI Analyze → 
  Condition(
    virality_potential >= 9 AND 
    quality=='high' AND
    engagement_score >= 8
  ) → 
    Open Profile → Social Extract('followers') →
    Condition(followers < 100000) → 
      [Engage before content goes viral - early adopter strategy]
      Like + Follow + Comment + Share(target='copy_link') → 
      Context Set(viral_content_url={clipboard})
  → End Condition →
  Scroll Down
→ Loop End
```

This identifies potential viral content from smaller creators and engages early for maximum visibility benefit.

**Custom analysis examples:**

*Fashion niche:*
```
AI Analyze(custom_prompt='Identify clothing brands, fashion styles, color palettes, and seasonal trends. Rate outfit coordination 1-10.')
```

*Educational content:*
```
AI Analyze(custom_prompt='Determine educational value, topic complexity, explanation clarity, and target audience level (beginner/intermediate/advanced).')
```

*Fitness niche:*
```
AI Analyze(custom_prompt='Identify exercise types, form quality, difficulty level, equipment needed, and target muscle groups.')
```

**Context integration for multi-content analysis:**
```
Screenshot → Image Caption → 
Context Get(previous_categories) → 
AI Analyze(
  include_context=true,
  custom_prompt='Compare this content to previous {previous_categories}. Is it different enough? Rate diversity 0-1.',
  save_to_context=true
) → 
Context Set(previous_categories={previous_categories},{category}) → 
Condition(diversity_score > 0.6) → Like
```

Ensures you engage with diverse content, not repetitive posts.

**Performance considerations:**
- **API latency**: ~2-3 seconds per analysis (network dependent)
- **Cost**: Mistral AI usage incurs API costs (configure budget limits in Settings)
- **Rate limits**: API has rate limits (adjust workflow timing accordingly)
- **Quality**: Larger screenshots provide better analysis (ensure good resolution)

**Best practices:** Always use with Screenshot or Image Caption for best results, combine multiple analysis factors in Condition nodes (quality AND category AND engagement), use custom_prompt for niche-specific requirements, store results in Context for tracking trends across content, set reasonable engagement_score thresholds (7+ for selective, 5+ for moderate, all for broad), avoid analyzing every single post (expensive and slow - use strategic sampling), cache results when possible (don't re-analyze same content), monitor API costs and set budget alerts, use quality filtering to avoid wasting API calls on low-quality content you won't engage with anyway.

**Error handling:** If AI API fails (timeout, rate limit, network error), the node returns default values (quality='medium', engagement_score=5) and continues. Check success status if critical to workflow.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `categories` | List | `auto` | Available categories for classification |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| caption | Data | Content description |
| labels | Data | Image labels (from Image Caption) |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after analysis |
| category | Data | Classified category |
| quality | Data | Quality rating (low/medium/high) |
| sentiment | Data | Sentiment (negative/neutral/positive) |
| engagement_score | Data | Engagement potential (1-10) |


## Usage Examples

### Example 1: Complete Analysis Pipeline

Capture, caption, and analyze.

**Workflow:**
```
Screenshot → Image Caption → AI Analyze → Log(Category: {category}, Quality: {quality})
```



## Configuration

Settings → Mistral AI:
- API Key required
- Model: mistral-small-latest (recommended)
- Temperature: 0.2 (consistent classification)

See: [AI Content Analyzer](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Content-Analyzer)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
