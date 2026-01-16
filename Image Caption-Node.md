# Image Caption
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [OCR/Vision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#7-ocrvision-3-nodes) > [Image Caption](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Image-Caption-Node)

Generates natural language descriptions of visual content using AI vision.

The Image Caption node uses AI vision models (Mistral Pixtral) to analyze screenshots and generate detailed, natural language descriptions of what's visible on screen - people, actions, objects, scenes, settings, emotions, and visual elements. This provides rich context for AI analysis, content classification, and decision-making that goes beyond text alone, enabling truly intelligent visual understanding in workflows.

**How it works:**
1. Captures screenshot of current screen (or uses provided image)
2. Sends image to Mistral AI vision model (pixtral-large-latest)
3. AI analyzes visual content comprehensively
4. Generates natural language description with specified detail level
5. Returns caption as text string
6. Optionally includes specific analysis aspects (people, actions, setting, mood, etc.)

**Parameters:**
- **detail_level** (dropdown): 'brief' (1 sentence), 'standard' (2-3 sentences), 'detailed' (full paragraph)
- **focus** (dropdown): 'general', 'people', 'actions', 'objects', 'setting', 'mood', 'text_overlay', 'all'
- **include_colors** (boolean): Mention dominant colors (default: false)
- **include_text** (boolean): Describe visible text/graphics (default: true)
- **style** (dropdown): 'descriptive', 'analytical', 'creative', 'technical'

**Output variables:**
- **{caption}**: Generated image description text
- **{caption_confidence}**: AI confidence in description accuracy (0-1)
- **{visual_elements}**: Array of detected key elements (if focus='all')

**When to use:**
- Providing visual context to AI Analyze node
- Content classification without text
- Quality assessment of visual presentation
- Describing image-heavy content
- Understanding video thumbnails
- Accessibility (describing visual content textually)
- Training data creation
- Visual content research

**Basic image captioning:**
```
Screenshot → 
Image Caption(
  detail_level='standard',
  focus='general'
) →

Log('Image description: {caption}') →
Context Set(variable_name='visual_description', value={caption})
```

**Comprehensive content analysis:**
```
Screenshot → 
Image Caption(
  detail_level='detailed',
  focus='all',
  include_colors=true,
  include_text=true,
  style='analytical'
) →

Log('Detailed analysis: {caption}') →

# Send visual description to AI Analyze for decision making
AI Analyze(
  context={visual_description: {caption}},
  custom_prompt='Rate content quality and engagement potential based on visual description'
) →

Condition(quality=='high' AND engagement_score >= 8) → 
  Like + Follow
→ End Condition
```

**Focus-specific captioning:**

**People focus:**
```
Image Caption(
  detail_level='detailed',
  focus='people'
) →
# Output: "A young woman with long dark hair wearing a casual white t-shirt, smiling at the camera with an enthusiastic expression. She appears to be in her twenties and is gesturing animatedly with her hands."
```

**Actions focus:**
```
Image Caption(
  detail_level='standard',
  focus='actions'
) →
# Output: "Person performing a contemporary dance move, executing a spin with arms extended upward, mid-movement with dynamic energy."
```

**Setting focus:**
```
Image Caption(
  detail_level='brief',
  focus='setting'
) →
# Output: "Modern urban coffee shop interior with exposed brick walls and pendant lighting."
```

**Mood focus:**
```
Image Caption(
  detail_level='standard',
  focus='mood'
) →
# Output: "Energetic and uplifting atmosphere with bright, warm lighting creating a positive, motivational vibe. The overall tone is enthusiastic and encouraging."
```

**Visual content classification:**
```
Screenshot → 
Image Caption(
  detail_level='standard',
  focus='general'
) →

# Use caption for classification
Condition({caption} CONTAINS 'dance|choreography|dancing') → 
  Context Set(variable_name='category', value='dance')
→ Else If({caption} CONTAINS 'cooking|food|recipe|kitchen') → 
  Context Set(variable_name='category', value='cooking')
→ Else If({caption} CONTAINS 'workout|fitness|exercise|gym') → 
  Context Set(variable_name='category', value='fitness')
→ Else → 
  Context Set(variable_name='category', value='other')
→ End Condition →

Log('Visual category: {category}')
```

**Quality assessment from visuals:**
```
Screenshot → 
Image Caption(
  detail_level='detailed',
  include_colors=true,
  style='analytical'
) →

# Check for quality indicators in caption
Context Set(variable_name='quality_factors', value=0) →

Condition({caption} CONTAINS 'well-lit|bright|clear|high quality|professional') → 
  Context Set(variable_name='quality_factors', value={quality_factors + 2})
→ End Condition →

Condition({caption} CONTAINS 'vibrant colors|colorful|vivid') → 
  Context Set(variable_name='quality_factors', value={quality_factors + 1})
→ End Condition →

Condition({caption} CONTAINS 'composed|framed|aesthetic|visually appealing') → 
  Context Set(variable_name='quality_factors', value={quality_factors + 2})
→ End Condition →

Condition({caption} CONTAINS 'blurry|dark|poor lighting|grainy|low quality') → 
  Context Set(variable_name='quality_factors', value={quality_factors - 2})
→ End Condition →

Log('Visual quality score: {quality_factors}') →

Condition(quality_factors >= 3) → 
  Log('✅ High visual quality')
→ Else → 
  Log('⚠️ Low visual quality - skipping')
→ End Condition
```

**Combining caption with text for complete context:**
```
Screenshot → 

Parallel:
  Path 1: Image Caption(detail_level='detailed') → {caption}
  Path 2: OCR(return_format='text_only') → {ocr_text}
→ Join →

Context Set(
  variable_name='complete_context',
  value={
    visual: {caption},
    text: {ocr_text}
  }
) →

AI Analyze(
  context={complete_context},
  custom_prompt='Analyze content using both visual description and text content'
)
```

**Content type detection:**
```
Image Caption(
  detail_level='standard',
  focus='all'
) →

# Detect content type from visual cues
Condition({caption} CONTAINS 'text overlay|caption|words|message') → 
  Context Set(variable_name='has_text_overlay', value=true)
→ End Condition →

Condition({caption} CONTAINS 'person|people|human|face') → 
  Context Set(variable_name='has_people', value=true)
→ End Condition →

Condition({caption} CONTAINS 'product|item|object') → 
  Context Set(variable_name='has_product', value=true)
→ End Condition →

Log('Content elements: Text={has_text_overlay}, People={has_people}, Product={has_product}')
```

**Thumbnail analysis before clicking:**
```
# Analyze video thumbnail to decide if worth watching
Screenshot → 
Image Caption(
  detail_level='brief',
  focus='general'
) →

AI Decision(
  decision_criteria='Does this thumbnail suggest interesting, high-quality content worth engaging with? Consider visual appeal, subject matter, and production quality.',
  context_variables=['caption']
) →

Condition({decision_result}==true) → 
  Log('Thumbnail looks promising - proceeding') →
  [Engagement workflow]
→ Else → 
  Log('Thumbnail not compelling - skipping') →
  Scroll Down
→ End Condition
```

**Batch content description:**
```
Context Set(variable_name='content_descriptions', value=[]) →

Loop(20) →
  Screenshot → 
  Image Caption(detail_level='brief') →
  Share(target='copy_link') →
  
  Context Set(
    variable_name='content_descriptions',
    value={
      url: {clipboard},
      description: {caption}
    },
    operation='append'
  ) →
  
  Scroll Down
→ Loop End →

Log('Collected descriptions for 20 content items') →
[Export to CSV or analyze patterns]
```

**Style variations:**

**Descriptive style:**
```
Image Caption(style='descriptive')
# "A scenic beach sunset with orange and pink clouds reflecting on calm water. Palm trees silhouetted on the left, sandy shore in the foreground."
```

**Analytical style:**
```
Image Caption(style='analytical')
# "Composition uses rule of thirds with horizon line at lower third. Color palette dominated by warm tones (orange, pink, gold). High dynamic range between dark foreground and bright sky creates depth."
```

**Creative style:**
```
Image Caption(style='creative')
# "Nature's canvas painted in fiery hues as day surrenders to night. Tropical sentinels stand witness while waves whisper secrets to the shore."
```

**Technical style:**
```
Image Caption(style='technical')
# "Outdoor landscape shot, golden hour lighting conditions. Wide angle composition approximately 16mm equivalent. Exposure favors highlights, shadow detail preserved. Color temperature approximately 3500K."
```

**Emotion and engagement detection:**
```
Image Caption(
  detail_level='detailed',
  focus='mood'
) →

# Detect emotional content
Condition({caption} CONTAINS 'happy|joy|excited|smiling|energetic|positive') → 
  Context Set(variable_name='emotion', value='positive')
→ Else If({caption} CONTAINS 'sad|crying|upset|somber|melancholic') → 
  Context Set(variable_name='emotion', value='negative')
→ Else → 
  Context Set(variable_name='emotion', value='neutral')
→ End Condition →

Log('Detected emotion: {emotion}') →

# Engage with positive, uplifting content
Condition(emotion=='positive') → 
  Like + Comment
→ End Condition
```

**Best practices:** Use with Screenshot node (fresh capture recommended), combine with OCR for complete context (visuals + text), set appropriate detail_level (brief for quick decisions, detailed for AI analysis), use focus parameter to emphasize important aspects, include_text=true when text overlays matter, send captions to AI Analyze for sophisticated decisions, cache captions with Context nodes for repeated use, use style='analytical' for quality assessment, combine multiple focus passes for comprehensive analysis, validate caption quality (very short captions may indicate failed analysis).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `detail_level` | Dropdown | `short` | Caption detail (short/medium/detailed) |
| `max_labels` | Integer | `5` | Max labels to return |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| image_path | Data | Path to image |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after captioning |
| caption | Data | Generated caption |
| labels | Data | List of detected labels |


## Usage Examples

### Example 1: Caption for AI Analysis

Describe screenshot for AI.

**Workflow:**
```
Screenshot → Image Caption → AI Analyze → AI Decision
```



## Google Vision Setup

Settings → Caption → Google Vision API Key

Get key: [Google Cloud Console](https://console.cloud.google.com/)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
