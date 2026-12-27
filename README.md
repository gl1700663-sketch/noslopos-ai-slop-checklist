# A small English copy check you can run before publishing

This README gives you a local Python check for three types of claim that deserve evidence. It prints line numbers and matching words. You can run it on a made-up example before you point it at a real draft.

**Disclosure.** I maintain NoSlopOS. This free checklist and example were prepared with AI assistance. The short script is a separate teaching example. It implements three prompts for a human editor and does not reproduce the site's full rule set.

## Run the example

Save the following as `check_copy.py`. Use Python 3.9 or later. Running `python check_copy.py` uses the two sample lines. No package installation, account or network request is needed.

```python
import re
import sys
from pathlib import Path

sample = "Every report loads instantly.\nOpen the CSV and check row 2."
rules = [
    ("coverage", r"\b(?:all|every|always|never)\b"),
    ("timing", r"\b(?:instant|instantly|seconds?)\b"),
    ("percentage", r"(?<!\w)\d+(?:\.\d+)?\s*%"),
]
if len(sys.argv) > 2:
    raise SystemExit("Usage: python check_copy.py [draft.txt]")
text = Path(sys.argv[1]).read_text(encoding="utf-8-sig") if len(sys.argv) == 2 else sample
if not text.strip():
    raise SystemExit("No text to inspect")
hits = 0
for number, line in enumerate(text.splitlines(), 1):
    for label, pattern in rules:
        for match in re.finditer(pattern, line, re.I):
            print(number, label, match.group())
            hits += 1
print("Review prompts:", hits)
```

The sample prints three lines.

```text
1 coverage Every
1 timing instantly
Review prompts: 2
```

To inspect a file, save a plain UTF-8 copy and run `python check_copy.py draft.txt`. The script reads the file without modifying it. It echoes matched fragments, so keep your terminal output private when working on confidential drafts.

## Review each match

| Prompt | Question for the editor | Useful evidence |
|---|---|---|
| Coverage | Which input fails? | A list of supported files and one rejected file |
| Timing | Where does the timer start and stop? | Device, connection, file size and elapsed time |
| Percentage | What are the numerator and denominator? | Raw counts and the measurement period |

Try a third line, “Save 20% on annual plans.” The script should flag the percentage. Whether the saving is correct depends on the actual prices and billing period.

## Limits

“Select all rows” triggers a coverage prompt even though it is a control label. Keep it if it matches the interface. A claim like “Exports a perfect report” slips through completely. Add an input and inspect the exported report by hand.

For a wider vocabulary review, compare the same paragraph with the [NoSlopOS English audit](https://noslopos.com/). Keep the two results separate. A list of words to inspect cannot determine who wrote a draft or whether its promises are true.
