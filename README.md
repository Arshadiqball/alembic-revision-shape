# alembic-revision-shape

People naming an Alembic revision id.

The revision is 12 lowercase hex characters.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/alembic-revision-shape
```

Manual:

```bash
cp -r skills/alembic-revision-shape ~/.claude/skills/alembic-revision-shape
```

## Command

```bash
python skills/alembic-revision-shape/scripts/check.py check skills/alembic-revision-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
