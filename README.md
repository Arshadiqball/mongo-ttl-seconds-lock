# mongo-ttl-seconds-lock

People setting a TTL from the retention note.

The TTL seconds are the number in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mongo-ttl-seconds-lock
```

Manual:

```bash
cp -r skills/mongo-ttl-seconds-lock ~/.claude/skills/mongo-ttl-seconds-lock
```

## Command

```bash
python skills/mongo-ttl-seconds-lock/scripts/check.py check skills/mongo-ttl-seconds-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
