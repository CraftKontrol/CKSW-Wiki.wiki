# Post Comment
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Post Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Post-Comment-Node)

Submits the comment after text has been entered.

The Post Comment node is the final step in the commenting workflow. After you've opened the comment field with the Comment node and entered text using the Text Input node, Post Comment locates and taps the submit/send/post button, publishing your comment to the platform. It optionally closes the comment interface after posting, returning you to the main content view.

**How it works:**
1. Waits for any pending text input operations to complete
2. Finds 'post_button' learned element (send/submit button)
3. Verifies text exists in comment field (non-empty validation)
4. Taps post/send/submit button
5. Comment submits to platform servers
6. Optionally closes comment sheet/interface (parameter controlled)
7. Records comment action to history database with timestamp
8. Returns success status (posted/failed)

**Parameters:**
- **close_after** (boolean, default: true) - Whether to automatically close the comment interface after posting. Set to false if you need to read responses or perform additional comment-related actions.

**When to use:**
- Final step after Comment + Text Input sequence
- Publishing AI-generated comments from AI Comment node
- Completing manual comment workflows
- Automated comment posting in engagement loops

**Complete AI commenting workflow with quality control:**
```
Screenshot → Image Caption(describe_scene=true) → 
AI Analyze(quality, category, sentiment) → 
Condition(quality=='high') → 
AI Comment(tone='friendly', context={caption}, diversity_score=0.8) → 
Comment → Wait(0.5s) → 
Text Input({comment_text}) → Wait(0.5s) → 
Post Comment(close_after=true) → Wait(2s)
```

**Rate limiting - MOST STRICT OF ALL ACTIONS:** Comments face the absolute strictest rate limits because comment spam is highly visible, disruptive to communities, and heavily monitored by platforms. TikTok: 10 comments per hour maximum, 50 comments per day absolute limit. Instagram: similar limits with aggressive burst detection. Even slight violations lead to immediate consequences: temporary action blocks (24-72 hours), account warnings, high risk of shadowban where your comments become invisible to everyone except you. Recovery from comment shadowban can take weeks or be permanent.

**Diversity requirements:** Platforms use AI to detect repetitive commenting patterns. Never post identical or similar comments repeatedly. The AI Comment node includes diversity_score parameter (0.0-1.0) to ensure comment variety. Aim for 0.7+ diversity to avoid detection. Platform algorithms compare: exact text matches, semantic similarity, phrase patterns, emoji usage, comment length distribution.

**Best practices:** Use AI Comment node for diverse, natural comment generation, always check diversity score before posting (should be >0.7), respect rate limits religiously (comments are most strictly monitored), add longer waits between comments (3-5 seconds minimum, randomized), verify comment posted successfully before continuing, monitor for shadowban signs (no replies, no likes on comments, decreasing engagement), close comment interface after posting (clean UI state), track total daily comments with History nodes, never use comment templates or repetitive phrases.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `close_after` | Boolean | `true` | Close comment sheet after posting |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after comment posted |
| success | Data | True if comment posted successfully |


## Usage Examples

### Example 1: Complete Comment Flow

Full commenting sequence.

**Workflow:**
```
Comment → Text Input('Great video!') → Post Comment → Wait(2s)
```



## Rate Limiting

- 10 comments/hour
- 50 comments/day

Strictly enforced. Violations may lead to shadowban.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
