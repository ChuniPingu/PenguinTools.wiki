# PinguTools User Guide  

## Recommendations  

- Use `.wav` format to minimize audio latency differences between the game and Margrete.  
- Chart are automatically loaded upon selection. Click the "Reload" button to update modified charts (note: edited attributes will be overwritten, which is why I recommend setting chart properties in Margrete first).  

## Features  

1. **Song ID Recognition**: Automatically reads numeric Song IDs.  
   ![Song ID Example](Assets/song-id.png)  

2. **Asset Updates**: Currently, using "Collect A000" in the "Misc" section updates the following records:
   - Stages
   - Genres
   - Notes Field Line Color
   - World's END Tag

## Batch Conversion

### Multi-Difficulty Merging Rules

![Main Difficulty Marker Example](Assets/meta-main.png)

- Charts with the same Song ID but different difficulties will be merged into a single song.
- **Main Difficulty Marker**: Add the `#meta main` directive in the chart properties' "Comment" field.
  - If unmarked, the highest difficulty chart's properties will be used by default.

> ⚠️ World's End charts must use unique Song IDs; otherwise, other difficulty charts will not display properly under normal categories.

## TIL Speed Change Conversion Notes

Supports conversion for SLP (speed change indicators) and SLA (speed change areas):

- SLP sets speed values for different speed change zones.
- SLA selects all objects within the designated area.

### Compatibility Notes

The current tool supports converting most TIL speed change cases, but note the following exceptions:

1. **Partial Overlap**:
   No issues - feel free to use it.
   ![Partial Overlap Example](Assets/til-not-overlap.png)

2. **Internal Overlap**:  
   When a Slide head (TIL=1) overlaps inside a Hold head (TIL=2) (as shown), since higher TIL values take priority, the SLA at Hold head will override the SLA at Slide head, causing the Slide head's speed to adopt the speed of Hold head's speed.
   ![Internal Overlap Example](Assets/til-partial-overlapped.png)
   > **Solution**: Set the TIL at Slide head value higher than the TIL at Hold head (e.g., TIL=3).

3. **Full Object Overlap**:
   When a Slide head (TIL=1) fully covers a Tap (TIL=2)
   ![Full Overlap Example](Assets/til-full-overlapped.png)
   > **Solution**: None.

## Property Directive Guide

The following directives can be written in the chart properties' "Comment" field to configure attributes during batch conversion.

### StringID Parameter Notes

- If only one parameter is provided, the tool will attempt to search for existing in-game IDs or names.
  - Example 1: `#meta stage 114514` → Searches for and uses the background with ID 114514.
  - Example 2: `#meta genre NonExistent` → If the genre isn't found, defaults to a fallback value (a warning will appear).

- If two parameters are provided, custom values will be used directly without searching.
  - Example: `#meta stage 114514 CustomBG` → Directly sets the background to "CustomBG".

### `#meta stage` – Set Background  

```
Syntax: #meta stage [StringID]
```  

### `#meta genre` – Set Genre

```
Syntax: #meta genre [StringID]
```  

- Example: `#meta genre 1` → Sets the genre ID to 1.

### `#meta normalize` – Audio Normalization Control

```
Syntax: #meta normalize [true/false]
```  

- When set to `true`, audio will undergo loudness and format normalization.
- Example: `#meta normalize false` → Disables normalization.

### `#meta main` – Main Difficulty

```
Syntax: #meta main [true/false]
```

- During batch conversion, marks which difficulty will be used to generate the `Music.xml` file.

### Usage Example  

![Property Directive Example](Assets/meta-command-zh.png)

> Note: Directives are case-insensitive, and parameters are separated by spaces.
