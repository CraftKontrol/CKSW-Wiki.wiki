# Comment
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Node)

Opens the comment input field. Use with Text Input to write comment text.

The Comment node opens the comment composition interface for the current content. On TikTok, this slides up the comment sheet from the bottom. On Instagram, it activates the comment input field below the post. This node doesn't write text itself - it simply opens the interface where text can be entered. You must follow it with Text Input and Post Comment nodes to complete the full commenting workflow.

**How it works:**
1. Loads 'comment_button' learned element (typically comment icon)
2. Finds and taps the comment button
3. Comment sheet or input field opens (platform-specific UI)
4. Waits for interface to fully appear (animation completion)
5. Returns success status
6. Execution continues with comment field now active and ready for text input

**When to use:**
- First step in any commenting workflow
- Before Text Input node (which requires active input field)
- Part of AI-powered automated commenting systems
- Manual comment preparation in guided workflows
- Testing comment interface accessibility

**Complete commenting sequence:**
```
Comment → Wait(0.5s) → Text Input('Your comment text here') → 
Wait(0.5s) → Post Comment(close_after=true) → Wait(1s)
```

**Why separate nodes:** CKSW uses modular node design for flexibility. Separating Comment (open field), Text Input (enter text), and Post Comment (submit) allows: reusing Text Input in other contexts (forms, search bars), clear visual workflow representation, granular error handling between phases, precise timing control at each step, optional verification between stages.

**Rate limiting - MOST CRITICAL:** Comments face the strictest rate limits of all social actions because comment spam is highly visible and disruptive. TikTok: approximately 10 comments per hour, 50 comments per day maximum. Instagram: similar limits with burst detection. Exceeding comment limits results in immediate temporary action blocks and high risk of shadowban where your comments become completely invisible to other users (you see them, nobody else does).

**Best practices:** Always follow with Text Input and Post Comment nodes in sequence, add Wait(0.5s) between each step for UI transitions, verify comment field actually opened successfully, handle cases where comment button is not found (some content disables comments), use AI Comment for natural, diverse comment generation, never use repetitive comment templates (instant spam detection), respect rate limits religiously (comments are most scrutinized).

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after comment field opens |


## Usage Examples

### Example 1: AI Comment Workflow

Generate and post AI comment.

**Workflow:**
```
Screenshot → AI Analyze → AI Comment → Comment → Text Input → Post Comment
```



Opens comment sheet/dialog. Pair with Text Input and Post Comment.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
