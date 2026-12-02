---
name: duplicate-charge-note
description: "Checks a duplicate-charge note against the two posted amounts. Use when asking a merchant to void a second swipe."
license: MIT
---

# Duplicate card charge

Both posted amounts are on the receipt or the statement.

This is for People charged twice on the same day. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Second swipe same day. First 28. Second 28. Date 2026-03-04.",
  "anchor": "second swipe",
  "fact": "same day",
  "draft": "A second swipe posted on the same day, 28 and 28, on 2026-03-04. Please void one."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
