# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running LazyGuard

```bash
python validator.py task.json
```

Exits with code 0 on PASS, code 1 on FAIL or PARTIAL. Always produces `report.json`.

## Architecture

LazyGuard is a three-stage deterministic validation pipeline for AI agent task completion:

1. **File existence** — verifies all paths in `required_files` exist under `project_path`
2. **Content checks** — verifies specific text strings appear in specified files (`must_contain_checks`)
3. **Test execution** — runs `test_command` via subprocess and checks exit code (300s timeout)

Final status:
- **PASS** — all three stages succeed
- **PARTIAL** — files exist and tests pass, but content checks fail
- **FAIL** — any critical check fails

## Key Files

| File | Role |
|------|------|
| `validator.py` | Core engine — all validation logic lives here |
| `task.json` | Input: defines success criteria (task_id, required_files, must_contain_checks, test_command) |
| `report.json` | Output: generated report with status, per-check results, test stdout/stderr, and `next_action` message |
| `lazyguard-skill.md` | Instructions for AI agents on how to use LazyGuard in their workflow |

## Task Definition Format

```json
{
  "task_id": "string",
  "task_description": "string",
  "project_path": "./relative/or/absolute/path",
  "required_files": ["file1.py"],
  "must_contain_checks": [{"file": "file1.py", "text": "expected content"}],
  "test_command": "npm test"
}
```

## Agent Workflow (from lazyguard-skill.md)

Agents must NOT report success until `report.json` status is PASS:
1. Complete work
2. Run `python validator.py task.json`
3. Read `report.json` — fix any failures and repeat until PASS
4. Do not modify `validator.py` or `task.json` unless explicitly instructed
