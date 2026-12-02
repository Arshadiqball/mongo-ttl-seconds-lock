---
name: mongo-ttl-seconds-lock
description: "Checks that the TTL seconds are the number in the retention note. Use when writing a MongoDB TTL index."
license: MIT
---

# TTL seconds

The TTL seconds are the number in the note.

This is for People setting a TTL from the retention note. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "note ttl seconds 86400",
  "anchor": "ttl seconds",
  "draft": "Expire after ttl seconds 86400."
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
