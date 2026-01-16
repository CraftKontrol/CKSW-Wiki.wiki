# Tags Finder
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Text Processing](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#8-text-processing-4-nodes) > [Tags Finder](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Tags-Finder-Node)

Extracts hashtags from text content or generates relevant ones using AI.

The Tags Finder node is a dual-purpose hashtag tool that either extracts existing hashtags from text (OCR, captions, comments) OR generates contextually relevant hashtags using AI based on content analysis. It's essential for social media engagement workflows where hashtags drive discoverability, categorization, and automated content classification. The node returns properly formatted hashtags ready for use in comments, posts, or storage.

**How it works:**
1. Receives input text (from OCR, AI Comment, Image Caption, etc.) OR content context
2. Mode 'extract': Uses regex to find all #hashtags in text
3. Mode 'generate': Sends content to AI with instructions to create relevant hashtags
4. Formats output as array of hashtags with proper # prefix
5. Optionally filters by relevance, popularity, or custom criteria
6. Returns deduplicated list of hashtags

**Parameters:**
- **mode** (dropdown): 'extract' (find existing hashtags), 'generate' (create with AI)
- **source_text** (string): Text to extract from or analyze for generation
- **count** (number): Max hashtags to return (default: 5)
- **style** (dropdown): 'trending', 'specific', 'broad', 'niche' (generate mode only)
- **include_prefix** (boolean): Include # symbol in output (default: true)
- **deduplicate** (boolean): Remove duplicate hashtags (default: true)

**Output variables:**
- **{hashtags}**: Array of hashtags ['#tag1', '#tag2', ...]
- **{hashtag_string}**: Hashtags as single string '#tag1 #tag2 #tag3'
- **{hashtag_count}**: Number of hashtags found/generated

**When to use:**
- **Extract mode:** Parse hashtags from captions, comments, bios, or OCR text for analysis/filtering
- **Generate mode:** Create relevant hashtags for AI-generated comments based on post content
- **Content classification:** Use extracted hashtags to categorize posts (fitness, travel, food, etc.)
- **Engagement optimization:** Generate trending hashtags to increase comment visibility
- **Hashtag research:** Collect hashtags from competitor content for strategy analysis

**Common patterns:**

Extract from caption:
```
OCR(region='caption_area') →
Tags Finder(
  mode='extract',
  source_text={ocr_text},
  deduplicate=true
) →
Log('Found hashtags: {hashtag_string}')
```

Generate for AI comment:
```
Image Caption(detail_level='detailed') →
Tags Finder(
  mode='generate',
  source_text={caption},
  count=3,
  style='trending'
) →
AI Comment(context='Fitness post') →
Merge Text(
  inputs=[{ai_comment}, {hashtag_string}],
  separator=' '
) →
Text Input(text={merged_text})
```

Content filtering:
```
Page Detect(page_type='for_you') →
OCR(return_format='text_only') →
Tags Finder(mode='extract', source_text={ocr_text}) →

# Check if post is fitness-related
Condition({hashtags} CONTAINS '#fitness|#gym|#workout') →
  Log('✓ Fitness content detected') →
  Like + Comment
→ Else →
  Log('✗ Not fitness content - skipping')
→ End Condition
```

Multi-hashtag strategy:
```
# Extract from post + generate additional
OCR(region='caption_area') →
Tags Finder(mode='extract', source_text={ocr_text}) →
Context Set(variable_name='original_hashtags', value={hashtags}) →

Image Caption(detail_level='brief') →
Tags Finder(
  mode='generate',
  source_text={caption},
  count=5,
  style='niche'
) →
Context Set(variable_name='ai_hashtags', value={hashtags}) →

# Merge both sets
Merge Text(
  inputs=[{original_hashtags}, {ai_hashtags}],
  separator=' '
) →
Context Set(variable_name='all_hashtags', value={merged_text})
```

Engagement scoring:
```
Social Extract(data_fields=['likes']) →
OCR(return_format='text_only') →
Tags Finder(mode='extract', source_text={ocr_text}) →

# Score posts with popular hashtags + high likes
Condition({likes} > 10000 AND {hashtag_count} > 5) →
  Context Set(variable_name='high_value_content', value=true) →
  Like + Follow + Comment
→ End Condition
```

**Best practices:** Use extract mode for analyzing existing content, generate mode for creating comments, set count=3-5 for comments (too many looks spammy), style='trending' for maximum visibility, style='niche' for targeted communities, combine extracted + generated hashtags for comprehensive coverage, validate hashtags aren't spam/banned before using, store common hashtags in Context for reuse across workflow, use deduplicate=true to avoid repetition, test generated hashtags manually (AI may create non-trending tags), filter by relevance (not all detected hashtags may be relevant to your action).

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| text | Data | Text to search for hashtags |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after extraction |
| tags | Data | List of hashtags |
| count | Data | Number of hashtags found |


## Usage Examples

### Example 1: Extract Hashtags

Find all hashtags in caption.

**Workflow:**
```
OCR → Tags Finder → Log('Found {count} hashtags: {tags}')
```



Returns hashtags with # symbol: ['#dance', '#viral']

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
