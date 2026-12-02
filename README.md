# pg-vacuum-scale-lock

People copying a vacuum scale factor from the table note.

The scale factor is the number in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-vacuum-scale-lock
```

Manual:

```bash
cp -r skills/pg-vacuum-scale-lock ~/.claude/skills/pg-vacuum-scale-lock
```

## Command

```bash
python skills/pg-vacuum-scale-lock/scripts/check.py check skills/pg-vacuum-scale-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
