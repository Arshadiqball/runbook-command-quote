# runbook-command-quote

People copying a command from the runbook.

The command is a line copied from the runbook.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/runbook-command-quote
```

Manual:

```bash
cp -r skills/runbook-command-quote ~/.claude/skills/runbook-command-quote
```

## Command

```bash
python skills/runbook-command-quote/scripts/check.py check skills/runbook-command-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
