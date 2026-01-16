# Open Description
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Open Description](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Description-Node)

Expands the video/post description to read full caption and hashtags.

The Open Description node expands truncated captions and descriptions to reveal the complete text, including all hashtags, mentions, link URLs, and detailed content. Most social platforms show abbreviated captions by default with "...more" or "See more" links to save screen space. This node automatically detects and taps that expansion control to access the full text for OCR extraction, hashtag analysis, or content categorization.

**How it works:**
1. Detects current content description/caption area on screen
2. Searches for expansion triggers: "...more", "see more", "show more", or similar text
3. If found: Taps the expansion control
4. Caption fully expands to show complete text
5. Waits for text expansion animation (0.3-0.5s)
6. Returns success status with full description now visible

**When to use:**
- Extracting complete captions with all hashtags for analysis
- Reading full descriptions before making engagement decisions
- Finding specific keywords or topics in detailed text
- Hashtag research and trending topic tracking
- Content categorization based on full caption context
- Collecting complete text data for AI training or analysis
- Verifying content matches your target niche

**Why captions are truncated:**
Social platforms truncate long captions to: save screen space (most users scroll without reading), maintain clean visual presentation, improve scrolling performance, reduce initial data loading, encourage focusing on visual content over text.

**Common pattern - comprehensive hashtag extraction:**
```
Open Description → Wait(0.5s) → Screenshot → OCR → 
Text Extract(description={text}) → Tags Finder(tags={tags}) → 
Context Set(all_hashtags={tags}) → 
Log('Found hashtags: {all_hashtags}') → 
[navigate back or continue workflow]
```

**Advanced pattern - category-based engagement with full context:**
```
Open Description → Wait(0.5s) → Screenshot → OCR → 
Text Extract(full_caption={text}) → 
AI Analyze(category, quality, context={full_caption}) → 
Condition(category IN ['fitness', 'wellness', 'nutrition'] AND quality=='high') → 
Like + Comment + Follow
```

Using full caption provides much better context for AI analysis than just visual content.

**Platform specifics:**
- **TikTok**: Tap description text area at bottom of screen, expands upward
- **Instagram**: Tap "...more" link below caption, expands inline
- **YouTube**: Tap "Show more" below video title, expands description panel
- **Twitter/X**: Most tweets show full text, long threads may have "Show more"
- **Facebook**: Tap "See more" link, expands within post

**Hashtag extraction workflow:**
```
Loop(50) →
  Open Description → Wait(0.5s) → 
  Screenshot → OCR → Tags Finder → 
  Context Get(hashtag_frequency) → 
  [update hashtag frequency count] → 
  Context Set(hashtag_frequency={updated_counts}) → 
  Close Description (swipe up/back) → 
  Scroll Down
→ Loop End →
Log('Most common hashtags: {top_10_hashtags}')
```

Analyzes 50 posts to find trending hashtags in your niche.

**Best practices:** Check if expansion control exists first (not all captions are long enough to truncate), add Wait(0.5s) after expansion for animation completion, combine with OCR or Text Extract to capture full text, use Tags Finder node for automated hashtag extraction, return to collapsed/main view when done (platform-specific), handle cases where description is already fully visible (expansion unnecessary), store extracted text in Context for later analysis, use full captions with AI Analyze for better content understanding.

**Return to normal view:** Some platforms require manual return (back gesture, swipe up), others auto-collapse when scrolling. Test your specific platform behavior.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after description expands |


## Usage Examples

### Example 1: Extract Full Caption

Read complete description text.

**Workflow:**
```
Open Description → Wait(0.5s) → OCR → Tags Finder
```



Reveals truncated captions and all hashtags.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
