# Page Detect
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [Page Detect](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Page-Detect-Node)

Detects the current page/screen type by analyzing UI hierarchy against learned page signatures.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `platform` | Dropdown | `tiktok` | Platform to detect |
| `confidence_threshold` | Float | `0.5` | Minimum confidence (0-1) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after detection |
| page_type | Data | Detected page (e.g., for_you_feed, profile_page) |
| confidence | Data | Detection confidence (0-1) |


## Usage Examples

### Example 1: Conditional Actions by Page

Different actions for different pages.

**Workflow:**
```
Page Detect → Condition(page_type=='for_you_feed'): [feed actions]
                                              ELSE: [other actions]
```



## Learn Page Signatures

Use Learn Mode → Learn Page to teach system about different page types.

See: [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
