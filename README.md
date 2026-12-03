# frame-check

People setting whether a page may be framed.

The policy is DENY or SAMEORIGIN.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/frame-check
```

Manual:

```bash
cp -r skills/frame-check ~/.claude/skills/frame-check
```

## Command

```bash
python skills/frame-check/scripts/check.py check skills/frame-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
