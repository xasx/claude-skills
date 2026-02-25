---
name: replace-lib
description: Use when reviewing code dependencies and wanting to identify libraries or frameworks that should be replaced with native APIs, modern alternatives, or simpler custom implementations.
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
