# "Valletta": SSL Certs expiring within 30 days

## Description

Your TLS inventory lives in <i>/home/admin/certs/</i> (PEM files and a few non-cert decoys).
<br><br>
List every certificate that is <b>already expired</b> or will expire within the <b>next 30 days</b>. Write one name per line to <i>/home/admin/expiring.txt</i> (basenames or CNs).
<br><br>
A name may be the file basename (with or without <kbd>.pem</kbd>), or the certificate CN. Order does not matter; blank lines and extra spaces are fine.

## Test

<i>/home/admin/expiring.txt</i> names exactly the certs in <i>/home/admin/certs/</i> that fail a 30-day validity window (expired or expiring soon). Basename or CN accepted; order ignored.
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

fail() { echo -n "NO"; exit 0; }

CERTDIR=/home/admin/certs
OUT=/home/admin/expiring.txt
SECS=$((30 * 86400))

[ -d "$CERTDIR" ] || fail
[ -f "$OUT" ] || fail

T=$(mktemp -d) || fail
trap 'rm -rf "$T"' EXIT

: > "$T/exp_ids"
: > "$T/alias_map"

for f in "$CERTDIR"/*; do
  [ -f "$f" ] || continue
  openssl x509 -in "$f" -noout -checkend "$SECS" >/dev/null 2>&1
  rc=$?
  [ "$rc" -eq 0 ] && continue
  openssl x509 -in "$f" -noout -enddate >/dev/null 2>&1 || continue

  base=$(basename "$f")
  stem=${base%.*}
  id=$stem
  echo "$id" >> "$T/exp_ids"

  {
    echo "$base"
    echo "$stem"
    openssl x509 -in "$f" -noout -subject 2>/dev/null \
      | sed -n 's/.*CN *= *//p' | sed 's/^[*]//g'
    openssl x509 -in "$f" -noout -ext subjectAltName 2>/dev/null \
      | tr ',' '\n' | sed -n 's/.*DNS://p' | tr -d ' '
  } | awk -v id="$id" '
      {
        gsub(/\r/, "")
        gsub(/^[ \t]+|[ \t]+$/, "")
        if ($0 != "") print tolower($0) "\t" id
      }' >> "$T/alias_map"
done

sort -u "$T/exp_ids" > "$T/exp"
[ -s "$T/exp" ] || fail

awk '{
  gsub(/\r/, "")
  gsub(/^[ \t]+|[ \t]+$/, "")
  if ($0 == "") next
  print
}' "$OUT" > "$T/raw" || fail
[ -s "$T/raw" ] || fail

: > "$T/got_ids"
while IFS= read -r line || [ -n "$line" ]; do
  [ -z "$line" ] && continue
  key=$(printf '%s' "$line" | tr '[:upper:]' '[:lower:]')
  key=${key%.pem}
  key=${key%.crt}
  key=${key%.cer}
  id=$(awk -F'\t' -v k="$key" '$1 == k { print $2; exit }' "$T/alias_map")
  [ -n "$id" ] || fail
  echo "$id" >> "$T/got_ids"
done < "$T/raw"

sort -u "$T/got_ids" > "$T/got"

if cmp -s "$T/exp" "$T/got"; then
  echo -n "OK"
else
  echo -n "NO"
fi
exit 0
```
