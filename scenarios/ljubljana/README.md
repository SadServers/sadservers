# "Ljubljana": Broken Bash join

## Description

The nightly customer merge is wrong. <i>/home/admin/bin/merge-report.sh</i> joins CRM keys in <i>/home/admin/data/keys.txt</i> with warehouse rows in <i>/home/admin/data/details.txt</i> into <i>/home/admin/report.txt</i>.
<br><br>
After a run, <b>many keys are missing</b> from the report even though they exist in both inputs. Fix the merge so every key from <i>keys.txt</i> appears in <i>report.txt</i> with its matching detail fields from <i>details.txt</i>.
<br><br>
You can edit the script and re-run it, or produce a correct <i>report.txt</i> another way.

## Test

<i>/home/admin/report.txt</i> has one line per key in <i>keys.txt</i>, each joined with the correct fields from <i>details.txt</i> (order of lines does not matter).
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

fail() { echo -n "NO"; exit 0; }

KEYS=/home/admin/data/keys.txt
DETAILS=/home/admin/data/details.txt
REPORT=/home/admin/report.txt

[ -f "$KEYS" ] && [ -f "$DETAILS" ] && [ -f "$REPORT" ] || fail

T=$(mktemp -d) || fail
trap 'rm -rf "$T"' EXIT

awk '{sub(/\r$/,""); gsub(/^[ \t]+|[ \t]+$/,""); if($0!="") print $1}' "$KEYS" \
  | sort > "$T/want_keys" || fail
[ -s "$T/want_keys" ] || fail

awk '{sub(/\r$/,""); gsub(/^[ \t]+|[ \t]+$/,""); if($0!="") print}' "$REPORT" \
  > "$T/rep" || fail
[ -s "$T/rep" ] || fail

awk '{print $1}' "$T/rep" | sort > "$T/got_keys"
if ! cmp -s "$T/want_keys" "$T/got_keys"; then
  fail
fi

awk '{sub(/\r$/,""); if(NF>=1){k=$1; $1=""; sub(/^ /,""); print k "\t" $0}}' "$DETAILS" \
  | sort > "$T/det" || fail

while IFS= read -r line || [ -n "$line" ]; do
  [ -z "$line" ] && continue
  k=${line%% *}
  rest=${line#"$k"}
  rest=${rest# }
  want=$(awk -F'\t' -v k="$k" '$1==k {print $2; exit}' "$T/det")
  [ -n "$want" ] || fail
  [ "$rest" = "$want" ] || fail
done < "$T/rep"

echo -n "OK"
exit 0
```
