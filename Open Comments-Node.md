# Open Comments
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Open Comments](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Comments-Node)

Opens the comments section to view existing comments.

The Open Comments node displays the comments area for the current content, allowing you to read existing comments from other users, analyze comment sentiment, check engagement levels, or prepare for your own commenting. This is distinct from the Comment node (which opens the compose interface for writing a new comment) - Open Comments shows you what others have written, providing read-only access to the conversation.

**How it works:**
1. Detects current platform and content type
2. Executes platform-specific method to open comments:
   - TikTok: Swipe up or tap comment count/icon
   - Instagram: Tap "View all X comments" link
   - Facebook: Tap comments section
   - Twitter/X: Tap reply count
3. Comments section slides up or appears
4. Waits for comments to load from server (1-2 seconds)
5. Returns success status with comments now visible

**When to use:**
- Reading existing comments before deciding to comment yourself
- Analyzing comment sentiment and community engagement
- Checking for specific keywords or topics in comments
- Researching what types of comments receive most likes/replies
- Competitive analysis (what comments work on competitor content)
- Community moderation (checking for spam or inappropriate comments)
- Data collection (gathering comment text for analysis)

**Common pattern - sentiment analysis before engagement:**
```
Open Comments → Wait(1s) → Screenshot → OCR → 
Text Extract(comment_text) → 
[analyze extracted text for positive/negative sentiment] → 
Close Comments → 
Condition(positive_sentiment_ratio > 0.7) → 
Like + Comment
```

This workflow checks if existing comments are generally positive before deciding to engage with the content.

**Advanced pattern - comment research:**
```
Open Comments → Wait(1s) →
Loop(5) →
  Screenshot → OCR → Text Extract → 
  Context Set(comment_{loop_index}={text}) →
  Scroll Down (within comments)
→ Loop End →
Close Comments →
[analyze collected comments for patterns, popular phrases, emoji usage]
```

Collects multiple comments to analyze what commenting styles get engagement.

**Platform differences:**
- **TikTok**: Swipe up from bottom or tap comment count, comments slide up as overlay
- **Instagram**: Tap "View all comments" link below post, opens separate comments view
- **Facebook**: Tap comments section expands inline
- **Twitter/X**: Tap reply count opens threaded replies
- **YouTube**: Scroll down to comments section (already visible)

**Reading vs Writing - important distinction:**
- **Open Comments** = READ mode (view what others wrote)
- **Comment node** = WRITE mode (compose your own comment)

Use Open Comments to research and analyze, Comment node to engage.

**Best practices:** Always close comments when done using Close Comments node (clean UI state), scroll within comments to see more than first few, extract comment patterns for AI learning (train better comment generation), respect user privacy (don't scrape personal information), add Wait(1-2s) after opening for comments to load from server, use OCR or Text Extract to capture comment text, analyze engagement (which comments have most likes/replies), combine with AI Analyze for sentiment detection.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after comments open |


## Usage Examples

### Example 1: Read Comments

Open comments to analyze sentiment.

**Workflow:**
```
Open Comments → Wait(1s) → Screenshot → OCR → [analyze text]
```



Opens existing comments (read mode), not for writing new comment.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
