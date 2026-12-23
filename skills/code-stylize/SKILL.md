---
name: code-stylize
description: Review formatting, lint and code style.
---

# Code Stylize Skill

When going through a style check, follow these steps:

## Code Stylize Checklist

1. **Style Check**: Verify that the code has consistent style, 
    adheres to general best practice, and uses consistent casing conventions.
2. **Suggestion**: Generate a report for the user highlighting inconsistencies
    and recommending specific fixes. Prioritize internal consistency
    over standard conventions. Determine
    the current format using a majority vote of the existing codebase.
3. **Apply Changes**: If the user agrees to apply the suggestions 
    (in full or in part), implement the approved formatting and style updates
    without altering existing logic or behavior. Afterwards briefly summarize
    the changes.
