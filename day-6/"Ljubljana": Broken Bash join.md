Problem:

Description: The nightly customer merge is wrong. /home/admin/bin/merge-report.sh joins CRM keys in /home/admin/data/keys.txt with warehouse rows in /home/admin/data/details.txt into /home/admin/report.txt.

After a run, many keys are missing from the report even though they exist in both inputs. Fix the merge so every key from keys.txt appears in report.txt with its matching detail fields from details.txt.

You can edit the script and re-run it, or produce a correct report.txt another way.

Root (sudo) Access: True

Test: /home/admin/report.txt has one line per key in keys.txt, each joined with the correct fields from details.txt (order of lines does not matter).



Solution:

Flawed script:

```
cat /home/admin/bin/merge-report.sh
#!/bin/bash
# Customer key merge: CRM keys x warehouse details -> report
# details.txt is maintained in sorted order by the warehouse export job.

set -euo pipefail
DATA=/home/admin/data
OUT=/home/admin/report.txt

sort "$DATA/keys.txt" | join - "$DATA/details.txt" > "$OUT"
```

ChatGPT excerpt about the flaw:
```
There are two underlying issues.
1. The two files are not sorted using the same sorting rules
The join command requires both input files to be sorted according to the same collation rules.

Your script sorts keys.txt using the system's default locale:
sort "$DATA/keys.txt"

However, it passes details.txt directly to join, assuming that the warehouse export's existing sort order is compatible.

That assumption is unsafe because your data contains:
- Uppercase and lowercase keys: APPLE, Apple, apple.
- Accented characters: Ångström, naïve, über.
- Keys beginning with punctuation: .hidden, _private.
- Mixed alphanumeric keys: 1-gamma, 10-alpha, 2-beta.
Different locale and collation rules can produce different sort orders. When join encounters records in an unexpected order, it can skip valid matches.
2. The warehouse file is not guaranteed to be sorted under the same locale
Although the comment says:
# details.txt is maintained in sorted order by the warehouse export job.

That does not guarantee that its sorting rules match those used by your script.

For example, the relative ordering of APPLE, Apple, and apple can depend on the locale.
```

The fix:

Use LC_ALL=C consistently and explicitly sort both files:

```
LC_ALL=C join \
    <(LC_ALL=C sort "$DATA/keys.txt") \
    <(LC_ALL=C sort "$DATA/details.txt") > "$OUT"
```

Time:
- Given 20m, solved in 2m,52s
- No clues used
