---
name: replace-lib
description: Analyzes code and recommends replacing frameworks or libraries with better alternatives, native platform APIs, or simpler custom implementations.
---

Analyze the following code with regard to the frameworks and libraries used.

Evaluate each library/framework based on these criteria:

1. **Scope of Use** - Are only a few functions of the library being used?
   If so: Could these be implemented natively (vanilla code) instead of pulling in the entire dependency?

2. **Platform/Runtime as an Alternative** - Have the library's features since been incorporated into the standard library of the platform, runtime, or language? (e.g. Web APIs, BCL in .NET, stdlib in Python, etc.)
   If so: Consider switching to the native implementation directly.

3. **Fit for the Project** - Does the framework truly fit the use case, or does it require excessive glue code / workarounds to get it working?

4. **Modern Alternatives** - Are there better, more up-to-date alternatives (more secure, better performance, actively maintained, smaller bundle size)?

For each library/framework provide:
- Current library -> Recommendation (Native Platform API / Alternative Library / Custom Implementation / Keep)
- Reasoning
- Migration effort: low / medium / high

Code:
$ARGUMENTS
"@ | Out-File -Encoding utf8 .claude/skills/replace-lib/SKILL.md

@"
---
name: do-replace
description: Performs a single library or framework replacement in the provided code, including explanation and caveats.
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
"@ | Out-File -Encoding utf8 .claude/skills/do-replace/SKILL.md

@"
# claude-skills

A collection of portable Claude skills for code analysis and refactoring.

## Skills

### /replace-lib
Analyzes your code and recommends replacing frameworks or libraries with native platform APIs, modern alternatives, or simple custom implementations.

### /do-replace
Performs a single targeted library/framework replacement with migrated code, explanation, and caveats.

## Installation

Copy the .claude folder to your home directory:

`ash
cp -r .claude ~/
`

Skills will then be available as /replace-lib and /do-replace in Claude Code, Claude.ai, and Claude Desktop.
