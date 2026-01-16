# Text Extract
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [OCR/Vision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#7-ocrvision-3-nodes) > [Text Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Extract-Node)

Extracts and parses specific text patterns and fields from OCR or text sources.

The Text Extract node takes raw text input (from OCR, captions, or other sources) and intelligently extracts specific information using pattern matching, regex, field definitions, and parsing rules. While OCR reads all text and Text Search finds specific strings, Text Extract is designed for structured data extraction - pulling out usernames, numbers, dates, hashtags, URLs, email addresses, and custom-defined fields from unstructured text.

**How it works:**
1. Receives raw text input from previous nodes (OCR, Social Extract, etc.)
2. Applies extraction patterns based on field type
3. Uses regex patterns, delimiters, and parsing rules
4. Extracts matching data into structured variables
5. Optionally validates extracted data format
6. Returns extracted fields as named variables

**Parameters:**
- **source_text** (string): Raw text to extract from (typically {ocr_text} or {caption})
- **extract_fields** (array): Fields to extract - 'usernames', 'hashtags', 'mentions', 'urls', 'emails', 'numbers', 'dates', 'custom'
- **custom_patterns** (object): Custom regex patterns for extraction {field_name: pattern}
- **validate** (boolean): Validate extracted data format (default: true)
- **return_first** (boolean): Return only first match vs all matches (default: false for hashtags/mentions, true for single fields)

**Output variables:**
- **{usernames}**: Array of @username mentions
- **{hashtags}**: Array of #hashtag tags
- **{urls}**: Array of URLs found
- **{emails}**: Array of email addresses
- **{numbers}**: Array of numeric values
- **{dates}**: Array of date strings
- **{custom_field}**: Extracted custom field data
- **{extract_count}**: Number of extractions per field

**When to use:**
- Extracting hashtags from captions
- Finding mentioned usernames
- Parsing follower/like counts from text
- Extracting URLs from bios
- Finding contact information
- Parsing dates and times
- Custom field extraction (phone numbers, product codes, etc.)
- Cleaning and structuring OCR output

**Hashtag extraction:**
```
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['hashtags']
) →

Log('Found hashtags: {hashtags}') →
Log('Hashtag count: {extract_count}') →

Context Set(variable_name='content_hashtags', value={hashtags}) →

# Check for target hashtags
Condition('#dance' IN hashtags OR '#choreography' IN hashtags) → 
  Log('✅ Content matches target hashtags') →
  Like
→ End Condition
```

**Username and mention extraction:**
```
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['mentions', 'usernames']
) →

Log('Mentioned users: {mentions}') →

# Track collaboration mentions
Condition({mentions}.length > 1) → 
  Log('Collaboration detected - {mentions}.length creators mentioned') →
  Context Set(variable_name='collaboration', value=true)
→ End Condition
```

**URL extraction from bio:**
```
Open Profile → Wait(2s) → 
OCR(region='bio_area', return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['urls', 'emails']
) →

Condition({urls}.length > 0) → 
  Log('Creator has link: {urls[0]}') →
  Context Set(variable_name='creator_website', value={urls[0]})
→ End Condition →

Condition({emails}.length > 0) → 
  Log('Business contact available: {emails[0]}') →
  Context Set(variable_name='business_contact', value=true)
→ End Condition
```

**Number extraction and parsing:**
```
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['numbers']
) →

Log('Extracted numbers: {numbers}') →

# Identify follower count (usually largest number on profile)
[Sort numbers by value, descending] →
Context Set(variable_name='likely_follower_count', value={numbers[0]}) →
Log('Probable follower count: {likely_follower_count}')
```

**Custom pattern extraction:**
```
# Extract phone numbers
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['custom'],
  custom_patterns={
    phone_number: '\+?[0-9]{1,3}[-.\ ]?(\([0-9]{3}\)|[0-9]{3})[-.\ ]?[0-9]{3}[-.\ ]?[0-9]{4}'
  }
) →

Condition({phone_number} != null) → 
  Log('Phone number found: {phone_number}') →
  Context Set(variable_name='has_contact_info', value=true)
→ End Condition
```

**Date extraction:**
```
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['dates']
) →

Log('Found dates: {dates}') →

# Parse dates for post timing analysis
[Convert date strings to timestamps] →
Context Set(variable_name='post_dates', value={parsed_dates}, operation='append')
```

**Multiple field extraction:**
```
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['hashtags', 'mentions', 'urls', 'numbers']
) →

Log('Extraction Results:
  Hashtags ({hashtags}.length): {hashtags}
  Mentions ({mentions}.length): {mentions}
  URLs ({urls}.length): {urls}
  Numbers ({numbers}.length): {numbers}')
```

**Caption analysis with extraction:**
```
Open Description → Wait(0.5s) → 
OCR(return_format='text_only') →

Text Extract(
  source_text={ocr_text},
  extract_fields=['hashtags', 'mentions']
) →

# Analyze hashtag strategy
Context Set(variable_name='hashtag_count', value={hashtags}.length) →

Condition(hashtag_count >= 10) → 
  Log('Heavy hashtag user - {hashtag_count} tags') →
  Context Set(variable_name='hashtag_strategy', value='aggressive')
→ Else If(hashtag_count >= 5) → 
  Context Set(variable_name='hashtag_strategy', value='moderate')
→ Else → 
  Context Set(variable_name='hashtag_strategy', value='minimal')
→ End Condition
```

**Email and contact extraction:**
```
# Extract business contact info
OCR(region='bio_area', return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['emails', 'urls', 'custom'],
  custom_patterns={
    instagram_handle: '@[a-zA-Z0-9._]+',
    business_inquiry: 'business|inquiries|contact|collabs?|partnerships?'
  }
) →

Context Set(
  variable_name='business_profile',
  value={
    emails: {emails},
    links: {urls},
    handles: {instagram_handle},
    open_to_business: {business_inquiry != null}
  }
) →

Condition({emails}.length > 0 OR {business_inquiry} != null) → 
  Log('✅ Business-oriented profile detected')
→ End Condition
```

**Cleaning and validating extracted data:**
```
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['hashtags'],
  validate=true
) →

# Remove duplicates
[Deduplicate hashtags array] →
Context Set(variable_name='unique_hashtags', value={deduped_hashtags}) →

# Remove invalid hashtags (too short, special characters)
[Filter hashtags: length >= 3, alphanumeric only] →
Context Set(variable_name='valid_hashtags', value={filtered_hashtags}) →

Log('Original: {hashtags}.length, Unique: {unique_hashtags}.length, Valid: {valid_hashtags}.length')
```

**Product code extraction (e-commerce):**
```
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['custom'],
  custom_patterns={
    sku: '[A-Z]{2,4}-[0-9]{4,6}',  # Matches SKU-1234
    price: '\$[0-9]+(\.[0-9]{2})?',  # Matches $19.99
    discount: '[0-9]{1,2}%\ *off'   # Matches 20% off
  }
) →

Log('Product Info:
  SKU: {sku}
  Price: {price}
  Discount: {discount}')
```

**Hashtag frequency tracking:**
```
Context Set(variable_name='hashtag_frequency', value={}) →

Loop(50) →
  OCR(return_format='text_only') →
  Text Extract(source_text={ocr_text}, extract_fields=['hashtags']) →
  
  [Loop through hashtags] →
    Context Get(variable_names=['hashtag_frequency']) →
    Context Set(
      variable_name='hashtag_frequency.{hashtag}',
      value=1,
      operation='increment'
    )
  → End Loop →
  
  Scroll Down
→ Loop End →

Context Get(variable_names=['hashtag_frequency']) →
[Sort by frequency, descending] →
Log('Top 10 hashtags: {top_10}')
```

**Multi-language extraction:**
```
# Extract hashtags from multilingual content
OCR(language='auto', return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['hashtags', 'mentions']
) →

# Hashtags work universally across languages
Log('Hashtags (any language): {hashtags}') →

# Mentions are username-based (language independent)
Log('Mentions: {mentions}')
```

**Validation and error handling:**
```
OCR(return_format='text_only') →
Text Extract(
  source_text={ocr_text},
  extract_fields=['urls', 'emails'],
  validate=true
) →

# Check if extraction succeeded
Condition({urls}.length == 0 AND {emails}.length == 0) → 
  Log('⚠️ No contact info extracted') →
  Context Set(variable_name='has_contact', value=false)
→ Else → 
  Log('✅ Contact info found') →
  Context Set(variable_name='has_contact', value=true)
→ End Condition
```

**Best practices:** Always pass source_text from OCR or other text sources, use appropriate extract_fields for your needs, validate=true for data quality, combine multiple field types in single extraction (faster), use custom_patterns for specialized extraction, clean and deduplicate results, handle empty results gracefully, use return_first=true for single-value fields, combine with Context nodes to build collections, regex patterns are case-sensitive by default (adjust as needed).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `region` | String | `full` | Screen region (full/top/bottom/center) |
| `provider` | Dropdown | `tesseract` | OCR provider |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| x1 | Data | Region top-left X |
| y1 | Data | Region top-left Y |
| x2 | Data | Region bottom-right X |
| y2 | Data | Region bottom-right Y |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after extraction |
| text | Data | Extracted text from region |


## Usage Examples

### Example 1: Extract Description Only

OCR bottom third of screen.

**Workflow:**
```
Screenshot → Text Extract(region='bottom') → Log('Description: {text}')
```



Faster than full-screen OCR when you know text location.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
