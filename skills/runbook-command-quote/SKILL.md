---
name: runbook-command-quote
description: "Checks that a command is a line from the runbook. Use when writing a deploy step or an ops note."
license: MIT
---

# Runbook command

The command is a line copied from the runbook.

This is for People copying a command from the runbook. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "Run python -m unittest. Then check the exit code.",
  "line": "python -m unittest",
  "anchor": "unittest",
  "draft": "Run python -m unittest before the exit check."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
