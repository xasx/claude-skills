# claude-skills

A collection of portable Claude skills for code analysis and refactoring.

## Skills

### /replace-lib
Analyzes your code and recommends replacing frameworks or libraries with:
- Native platform/runtime APIs (e.g. `fetch` instead of `axios`, BCL in .NET)
- Better modern alternatives
- Simple custom implementations (when only a few functions are used)
- A more fitting framework (when glue code is excessive)

### /do-replace
Performs a single targeted library/framework replacement, including:
- Fully migrated code
- Explanation of what changed
- Explicit warnings about caveats and edge cases

## Installation

Copy the skill folders to your Claude skills directory:

```bash
# macOS / Linux
cp -r replace-lib do-replace ~/.claude/skills/

# Windows
xcopy /E /I replace-lib %USERPROFILE%\.claude\skills\replace-lib
xcopy /E /I do-replace %USERPROFILE%\.claude\skills\do-replace
```

Skills will then be available as `/replace-lib` and `/do-replace` in Claude Code, Claude.ai, and Claude Desktop.
