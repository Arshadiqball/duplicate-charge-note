# duplicate-charge-note

People charged twice on the same day.

Both posted amounts are on the receipt or the statement.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/duplicate-charge-note
```

Manual:

```bash
cp -r skills/duplicate-charge-note ~/.claude/skills/duplicate-charge-note
```

## Command

```bash
python skills/duplicate-charge-note/scripts/check.py check skills/duplicate-charge-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
