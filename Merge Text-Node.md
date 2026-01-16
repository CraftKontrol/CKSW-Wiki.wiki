# Merge Text
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Text Processing](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#8-text-processing-4-nodes) > [Merge Text](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Merge-Text-Node)

Combines multiple text strings into one with optional separator.

The Merge Text node concatenates multiple text inputs (variables, static strings, AI-generated content) into a single unified string with customizable separators. This is essential for building complex messages, combining data from multiple sources, formatting output, creating multi-part content, and assembling text before passing to AI or Text Input nodes. It's the Swiss Army knife for text manipulation in workflows.

**How it works:**
1. Receives multiple text inputs from connected nodes or variables
2. Applies optional text transformation (trim whitespace, remove empty, lowercase, etc.)
3. Joins text segments using specified separator
4. Outputs combined string for use in downstream nodes
5. Supports unlimited inputs via dynamic input ports
6. Handles null/empty values gracefully

**Parameters:**
- **separator** (string): Text to place between merged segments (default: space ' ')
- **inputs** (array): Text values to merge (dynamic - add more inputs as needed)
- **remove_empty** (boolean): Skip null/empty string inputs (default: true)
- **trim_inputs** (boolean): Remove leading/trailing whitespace from each input (default: true)
- **prefix** (string): Text to add at the beginning (optional)
- **suffix** (string): Text to add at the end (optional)

**Output variables:**
- **{merged_text}**: Combined text string
- **{segment_count}**: Number of non-empty segments merged

**When to use:**
- **Building AI prompts:** Combine context + instructions + data into single prompt for AI Analyze/Comment/Decision
- **Creating complex comments:** Merge greeting + main message + hashtags + call-to-action
- **Formatting output:** Combine extracted data into readable strings for logging
- **Multi-source concatenation:** Gather text from OCR + captions + context variables
- **Template assembly:** Build formatted messages with dynamic parts

**Common patterns:**

Multi-part AI prompt:
```
Context Get(variable_name='username') →
Context Get(variable_name='post_topic') →
Merge Text(
  inputs=[
    'You are commenting as @{username}.',
    'Topic: {post_topic}',
    'Write a friendly, authentic comment.'
  ],
  separator='
'
) →
AI Comment(prompt={merged_text})
```

Comment with hashtags:
```
AI Comment(topic='fitness motivation') →
Tags Finder(hashtags=['#fitness', '#motivation', '#gains']) →
Merge Text(
  inputs=[{ai_comment}, {hashtags}],
  separator=' ',
  suffix='💪'
) →
Text Input(text={merged_text})
```

Formatted log entry:
```
Page Detect →
Social Extract(data_fields=['followers', 'username']) →
Merge Text(
  inputs=[
    'Profile Analysis:',
    'User: @{username}',
    'Followers: {followers}',
    'Page: {page_type}'
  ],
  separator='
  ',
  prefix='━━━
',
  suffix='
━━━'
) →
Log(message={merged_text})
```

Multi-line message:
```
# Build email-style message
Merge Text(
  inputs=[
    'Hi there!',
    'Thanks for the great content.',
    'Would love to collaborate.',
    'DM me if interested! 📩'
  ],
  separator='
',
  remove_empty=true
) →
Text Input(text={merged_text})
```

Data aggregation:
```
OCR(return_format='text_only') →
Image Caption(detail_level='brief') →
Context Get(variable_name='previous_analysis') →
Merge Text(
  inputs=[
    'Previous: {previous_analysis}',
    'Text: {ocr_text}',
    'Visual: {caption}'
  ],
  separator=' | ',
  trim_inputs=true
) →
AI Analyze(prompt={merged_text})
```

**Best practices:** Use newline (
) separator for multi-line output, enable remove_empty=true to skip null variables gracefully, trim_inputs=true prevents accidental double spaces, use prefix/suffix for consistent formatting (brackets, emojis, etc.), connect unlimited inputs via dynamic ports (click + to add more), keep segment order logical (greeting → content → hashtags → call-to-action), test merged output with Log node before sending to AI or Text Input, combine with Context Get to gather multiple stored values, use for template-based responses (fill in dynamic parts), escape special characters in static text when needed.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `separator` | String | ` ` | Text separator |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| text1 | Data | First text |
| text2 | Data | Second text |
| text3 | Data | Third text (optional) |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after merge |
| merged_text | Data | Combined text |


## Usage Examples

### Example 1: Build Custom Comment

Combine parts into comment.

**Workflow:**
```
AI Comment → Merge Text('{comment_text}', ' 🔥', separator='') → Text Input
```



Useful for adding emoji or custom text to AI comments.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
