# AICares Report — 2026-05-28 16:00 UTC
**Branch:** `aicares/2026-05-28-230145-nightly`

## Skills

### `code_quality` — no changes
- ⚠️ wall-clock timeout

### `cve_scan` — no changes
> No changes required.
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type ToolUseBlock is not JSON serializable
- ⚠️ API error: Object of type TextBlock is not JSON serializable

### `security` — no changes
- ⚠️ wall-clock timeout

### `terraform_schema_validation` — no changes
- ⚠️ wall-clock timeout

### `go_error_wrap_fmt` — no changes
- ⚠️ wall-clock timeout

### `docs_sync` — no changes
- ⚠️ wall-clock timeout

## Errors

- `code_quality: wall-clock timeout`
- `security: wall-clock timeout`
- `terraform_schema_validation: wall-clock timeout`
- `go_error_wrap_fmt: wall-clock timeout`
- `docs_sync: wall-clock timeout`

## Unresolved review findings

_An independent review agent flagged these on the final diff; they could not be auto-resolved within the re-fix budget._

- ⚠️ AGENTS.md: Error wrapping convention specifies `%+v` but go_error_wrap_fmt.skill instructs the agent to replace all non-`%w` verbs (including `%v`) with `%w`. This direct conflict means the skill will 'fix' code that is already correct per the project convention, introducing unintended changes across the codebase.
- ⚠️ .aicares/skills/docs_sync.skill: File is truncated mid-sentence ('Treat a field as documented even if its label (Required/Optional/Computed) or') with no EOF newline. The incomplete specification will cause undefined/broken agent behavior for the docs sync task.
- ⚠️ .aicares/skills/go_error_wrap_fmt.skill: File is truncated mid-section with no EOF newline. The naked-return fix instructions are cut off, leaving the agent with an incomplete and potentially misapplied rule set.
- ⚠️ .aicares/skills/terraform_schema_validation.skill: File is truncated mid-sentence ('set `Optional: true` unless the field is the primary resource identifier with no server-side default,') with no EOF newline. The incomplete heuristic rules will cause the agent to apply partial/incorrect schema classification logic.

## Token Usage

| | Tokens |
|---|---|
| Input | 14,395,215 |
| Output | 75,132 |
| **Total** | **14,470,347** |
