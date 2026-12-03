# step-limit

People capping how many tool steps an agent may take.

The step cap is an integer from 1 to 32.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/step-limit
```

Manual:

```bash
cp -r skills/step-limit ~/.claude/skills/step-limit
```

## Command

```bash
python skills/step-limit/scripts/check.py check skills/step-limit/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
