# Content Classifier
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [Content Classifier](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Content-Classifier-Node)

Categorizes content into predefined classes using AI vision analysis.

The Content Classifier node specializes in categorizing visual content into specific, predefined categories from your classification system. Unlike AI Analyze which provides general category strings, Content Classifier uses a trained classification approach with your custom category list, ensuring consistent, standardized categorization. This is essential for workflows that route different content types to different engagement strategies or for building organized content collections.

**How it works:**
1. Receives screenshot or image description as input
2. Loads configured category list from Settings → Classification
3. Constructs classification prompt with available categories
4. Sends to Mistral AI vision model with classification task
5. AI analyzes content and matches to closest category
6. Returns category name and confidence score
7. Optionally returns secondary categories (multi-label classification)

**Parameters:**
- **categories** (array): List of possible categories (loaded from settings or custom)
- **allow_multiple** (boolean): Enable multi-label classification (content fits multiple categories)
- **confidence_threshold** (number 0-1): Minimum confidence to return category (default: 0.6)
- **fallback_category** (string): Return this if confidence below threshold (default: 'uncategorized')
- **use_caption** (boolean): Include caption text in classification
- **max_categories** (number): Maximum categories to return if allow_multiple=true

**Output variables:**
- **{category}**: Primary category name
- **{confidence}**: Confidence score (0-1)
- **{categories}**: Array of all matching categories (if allow_multiple=true)
- **{scores}**: Array of confidence scores for each category

**When to use:**
- Routing content to category-specific workflows
- Building organized content collections
- Filtering content by precise categories
- Training data collection (labeled datasets)
- Category-based engagement strategies
- Content type tracking and analytics

**Example category configurations:**

**Social media content types:**
```
categories = [
  'dance', 'comedy', 'lip_sync', 'transition', 'duet',
  'educational', 'tutorial', 'review', 'vlog', 'pov',
  'challenge', 'trend', 'original_sound', 'cooking', 'fitness',
  'beauty', 'fashion', 'travel', 'pets', 'gaming'
]
```

**E-commerce product categories:**
```
categories = [
  'electronics', 'clothing', 'home_decor', 'kitchen',
  'toys', 'sports', 'books', 'automotive', 'jewelry',
  'health', 'beauty', 'outdoor', 'office', 'pet_supplies'
]
```

**Content quality tiers:**
```
categories = [
  'premium_quality', 'high_quality', 'standard_quality',
  'low_effort', 'spam', 'advertisement', 'repost'
]
```

**Category-based routing workflow:**
```
Screenshot → Image Caption → 
Content Classifier(
  categories=['dance', 'comedy', 'educational', 'fitness', 'cooking', 'other'],
  confidence_threshold=0.7
) → 

Condition(category=='dance') → 
  [Dance-specific engagement strategy: Like + Follow]
→ Else If(category=='educational') → 
  [Educational strategy: Comment + Share]
→ Else If(category=='comedy') → 
  [Comedy strategy: Like + enthusiastic comment]
→ Else If(category=='fitness') → 
  [Fitness strategy: Supportive comment + Follow]
→ Else → 
  [Generic strategy or skip]
→ End Condition
```

**Multi-label classification for complex content:**
```
Screenshot → 
Content Classifier(
  categories=['fitness', 'motivation', 'tutorial', 'transformation', 'workout'],
  allow_multiple=true,
  max_categories=3
) → 
Context Set(content_tags={categories}) → 
Log('Content tagged as: {categories}')

# Result example: categories = ['fitness', 'tutorial', 'workout']
# This content fits multiple categories simultaneously
```

**Building category distribution analytics:**
```
Context Set(category_counts={}) → 
Loop(100) →
  Scroll Down → Screenshot → 
  Content Classifier(categories={your_categories}) → 
  Context Get(category_counts) → 
  [Increment count for detected category] → 
  Context Set(category_counts={updated_counts})
→ Loop End → 
Log('Category distribution: {category_counts}')

# Results: {'dance': 23, 'comedy': 15, 'educational': 8, ...}
```

**Confidence-based decision making:**
```
Content Classifier(confidence_threshold=0.8) → 
Condition(confidence >= 0.9) → 
  Log('High confidence: {category}') → 
  [Proceed with category-specific action]
→ Else If(confidence >= 0.7) → 
  Log('Medium confidence: {category}') → 
  [Cautious engagement]
→ Else → 
  Log('Low confidence - classified as: {fallback_category}') → 
  [Skip or manual review]
→ End Condition
```

**Combining with AI Analyze for enhanced decisions:**
```
Screenshot → 
Parallel:
  Path 1: Content Classifier → {category}
  Path 2: AI Analyze → {quality}, {engagement_score}
→ Join → 
Condition(category IN ['fitness', 'wellness'] AND quality=='high' AND engagement_score >= 8) → 
  Full engagement
```

**Training data collection workflow:**
```
Loop(1000) →
  Screenshot → 
  Content Classifier(
    categories={training_categories},
    allow_multiple=false,
    confidence_threshold=0.8
  ) → 
  Condition(confidence >= 0.8) → 
    Share(target='copy_link') → 
    Context Set(url={clipboard}) → 
    Log('{category},{confidence},{url}') → 
    [Save to CSV: category, confidence, url]
  → End Condition → 
  Scroll Down
→ Loop End

# Creates labeled dataset: dance,0.92,https://...
```

**Best practices:** Define clear, mutually exclusive categories when possible (reduces classification ambiguity), use allow_multiple=true only when content genuinely fits multiple categories, set confidence_threshold appropriately (0.7-0.8 for general use, 0.9+ for critical routing), provide fallback_category for edge cases, include caption text for better accuracy (use_caption=true), test category list with sample content first, monitor confidence scores to evaluate category definitions, refine categories if many fall below threshold, combine with AI Analyze for comprehensive content understanding, use category results for analytics and strategy optimization.

**Category refinement:** If classification confidence is consistently low, your categories may be: too similar (merge overlapping categories), too broad (split into subcategories), poorly defined (add example descriptions), missing common content types (expand category list).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `use_labels` | Boolean | `true` | Classify based on image labels |
| `use_text` | Boolean | `true` | Classify based on text content |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| labels | Data | Image labels |
| text | Data | Text content |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after classification |
| category | Data | Classified category |


## Usage Examples

### Example 1: Quick Classification

Fast rule-based categorization.

**Workflow:**
```
Image Caption → Content Classifier → Log(Category: {category})
```



## Rules

- dance/music labels → dance_music
- food/cooking labels → daily_life
- #funny/#comedy → funny_comedy
- Default → other

Faster than AI but less accurate.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
