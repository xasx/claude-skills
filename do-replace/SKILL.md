---
name: do-replace
description: Use when replacing a specific library or framework in existing code and wanting migrated code with an explanation of changes and potential caveats.
---

Replace the usage of [LIBRARY/FRAMEWORK] with [REPLACEMENT] in the following code.

Output:
1. **Migrated Code** - The fully updated code using the replacement.

2. **What Changed** - A concise explanation of what was replaced and how the new implementation differs from the old one.

3. **Caveats & Edge Cases** - Explicitly call out anything that could go wrong or behave differently after the migration, such as:
   - Subtle API differences
   - Missing features in the replacement
   - Browser/runtime compatibility concerns
   - Behavioral differences (e.g. error handling, return types, async behavior)
   - Any manual follow-up steps required

$ARGUMENTS
