# Text Input
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Text Processing](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#8-text-processing-4-nodes) > [Text Input](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Input-Node)

Enters text into the currently active input field.

The Text Input node types text into whatever input field is currently active on screen - comment boxes, search bars, message fields, forms, or any text entry area. This is essential for automated commenting, searching, messaging, and form filling. The node simulates human typing with optional delays between characters for natural appearance and anti-bot detection evasion.

**How it works:**
1. Verifies an input field is currently active and focused
2. Receives text string to type (from variables, AI generation, or static text)
3. Simulates keyboard input character-by-character with optional delays
4. Supports special characters, emojis, newlines, and unicode
5. Optionally validates text was entered correctly
6. Returns success status

**Parameters:**
- **text** (string): Text to type (supports variables: {variable_name})
- **typing_speed** (dropdown): 'instant', 'fast' (50ms/char), 'normal' (100ms/char), 'slow' (200ms/char), 'human-like' (random 80-150ms/char)
- **press_enter** (boolean): Press Enter after typing (default: false)
- **clear_first** (boolean): Clear existing text before typing (default: false)
- **validate** (boolean): Verify text was entered correctly (default: false)

**Output variables:**
- **{input_success}**: Boolean - whether text input succeeded
- **{typed_length}**: Number of characters typed

**When to use:**
- Entering comment text (after Comment node opens field)
- Typing search queries
- Filling form fields
- Sending messages
- Entering profile information
- Any text entry automation
- After AI Comment generates text

**Basic commenting workflow:**
```
Comment → Wait(0.5s) → 
Text Input(
  text='Great content! Love this!',
  typing_speed='human-like'
) → 
Wait(0.5s) → 
Post Comment
```

**AI-generated commenting:**
```
Screenshot → AI Analyze → 
AI Comment(
  tone='friendly',
  diversity_score=0.8
) → 

Comment → Wait(0.5s) → 
Text Input(
  text={comment_text},
  typing_speed='human-like'
) → 
Wait(0.5s) → 
Post Comment(close_after=true)
```

**Using variables in text:**
```
Context Get(variable_names=['creator_username', 'content_category']) →

Text Input(
  text='Hey @{creator_username}! Love your {content_category} content! Keep it up! 🔥',
  typing_speed='normal'
)
```

**Search automation:**
```
# Tap search field to activate
Anchor Extract(element_name='search_field') →
Tap({anchor_position}) →
Wait(0.5s) →

Text Input(
  text='#dance #choreography',
  typing_speed='fast',
  press_enter=true
) →

Wait(2s) → # Wait for search results
[Process results]
```

**Form filling:**
```
# Fill profile bio
Anchor Extract(element_name='bio_field') →
Tap({anchor_position}) →
Wait(0.3s) →

Text Input(
  text='Content creator | Dancer | Based in NYC
Follow for daily inspiration! 🎨✨
📧 contact@example.com',
  typing_speed='fast',
  clear_first=true
)
```

**Multi-line text input:**
```
Text Input(
  text='First line of comment
Second line with emoji 😊
Third line with hashtag #amazing',
  typing_speed='normal'
)
```

**Emoji and special characters:**
```
Text Input(
  text='This is incredible! 🔥💯 
Love the energy! 🎉🎊
Can't stop watching! 😍❤️',
  typing_speed='human-like'
)
```

**Clearing and replacing text:**
```
# Replace existing text in field
Text Input(
  text='New comment text here',
  typing_speed='normal',
  clear_first=true
)
```

**Typing speed comparison:**

**instant:** No delay, all text appears immediately
- Use for: Backend operations, when speed critical
- Risk: May trigger bot detection

**fast (50ms/char):** Quick but still visible typing
- Use for: Search bars, internal forms
- Typing "Hello" takes: 250ms

**normal (100ms/char):** Moderate typing speed
- Use for: General commenting, most text entry
- Typing "Hello" takes: 500ms

**slow (200ms/char):** Deliberate typing pace
- Use for: When being extra cautious about detection
- Typing "Hello" takes: 1000ms (1 second)

**human-like (random 80-150ms/char):** Variable speed, most natural
- Use for: Public-facing comments, anti-detection priority
- Typing "Hello" takes: 450-750ms (varies)
- **RECOMMENDED for social media commenting**

**Validating text entry:**
```
Text Input(
  text='Important comment text',
  typing_speed='normal',
  validate=true
) →

Condition(input_success==true) → 
  Log('✅ Text entered successfully ({typed_length} characters)') →
  Post Comment
→ Else → 
  Log('❌ Text input failed - retrying') →
  Wait(1s) →
  Text Input(text='Important comment text', typing_speed='slow', validate=true)
→ End Condition
```

**Dynamic comment generation:**
```
Context Get(variable_names=['content_category']) →

Condition(content_category=='dance') → 
  Text Input(text='The choreography here is fire! 🔥💃', typing_speed='human-like')
→ Else If(content_category=='comedy') → 
  Text Input(text='This made my day! 😂😂😂', typing_speed='human-like')
→ Else If(content_category=='educational') → 
  Text Input(text='Thanks for sharing this knowledge! Very helpful 📚', typing_speed='human-like')
→ Else → 
  Text Input(text='Great content! 👍', typing_speed='human-like')
→ End Condition
```

**Handling special input fields:**
```
# Some fields require Enter to submit
Text Input(
  text='Search query',
  typing_speed='fast',
  press_enter=true
) →
# Enter key submits search

# Others need separate submit button
Text Input(
  text='Comment text',
  typing_speed='normal',
  press_enter=false
) →
Post Comment  # Separate node clicks submit button
```

**Error handling:**
```
Comment → Wait(0.5s) → 

Text Input(text={comment_text}, typing_speed='human-like') →

Condition(input_success==false) → 
  Log('❌ Text input failed - input field may not be active') →
  
  # Retry: re-open comment field
  Close Comments → Wait(0.5s) → 
  Comment → Wait(0.5s) → 
  Text Input(text={comment_text}, typing_speed='normal') →
  
  Condition(input_success==false) → 
    Log('❌ Still failed - skipping comment') →
    History Save(action_type='comment', success=false)
  → End Condition
→ End Condition
```

**Multiple input fields in sequence:**
```
# Filling multiple form fields
Anchor Extract(element_name='username_field') →
Tap({anchor_position}) →
Text Input(text='myusername', typing_speed='fast') →

Anchor Extract(element_name='bio_field') →
Tap({anchor_position}) →
Text Input(text='My bio text here', typing_speed='fast') →

Anchor Extract(element_name='website_field') →
Tap({anchor_position}) →
Text Input(text='https://example.com', typing_speed='fast')
```

**Character limit handling:**
```
# Ensure comment fits platform limits (TikTok: 150 chars, Instagram: 2200 chars)
AI Comment → 

Condition({comment_text}.length > 150) → 
  Log('⚠️ Comment too long - truncating') →
  Context Set(variable_name='truncated_comment', value={comment_text}.substring(0, 147) + '...') →
  Text Input(text={truncated_comment}, typing_speed='human-like')
→ Else → 
  Text Input(text={comment_text}, typing_speed='human-like')
→ End Condition
```

**Best practices:** Use human-like typing speed for public comments (anti-detection), add Wait(0.5s) before Text Input (ensure field is active), validate input_success for critical operations, use clear_first=true when field may have existing text, press_enter=true only when appropriate (search bars, some forms), don't press Enter for comments (use Post Comment node instead), keep comments under platform character limits, combine with AI Comment for natural text generation, escape special characters if needed, test typing speed on your target platform (some may detect very fast typing).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `text` | String | `` | Text to type |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| text | Data | Dynamic text to type |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after typing |


## Usage Examples

### Example 1: Post Comment

Type AI-generated comment.

**Workflow:**
```
AI Comment → Comment → Text Input → Post Comment
```



## Special Characters

Supports:
- Emoji: 🔥😂❤️
- Newlines: \

- Unicode: All UTF-8

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
