# "Lima": Deduplicate identical files

## Description

Under <i>/home/admin/data</i> there are many byte-identical files left over from messy exports and archives (same content, different paths and names). They currently each have their own inode and waste space.
<br><br>
Deduplicate the tree so identical files share storage via <b>hard links</b>, while keeping every existing path and its contents. Unique files must stay as they are.
<br><br>
<kbd>jdupes</kbd> and <kbd>fdupes</kbd> are installed.

## Test

Every file under <i>/home/admin/data</i> is unchanged in path and content, and identical contents share a single inode (hard-linked).
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

fail() { echo -n "NO"; exit 0; }

ROOT=/home/admin/data
MANIFEST=/home/admin/agent/lima.manifest

[ -d "$ROOT" ] && [ -f "$MANIFEST" ] || fail

T=$(mktemp -d) || fail
trap 'rm -rf "$T"' EXIT

while read -r sum rel || [ -n "${sum:-}" ]; do
  [ -z "${sum:-}" ] && continue
  f="$ROOT/$rel"
  [ -f "$f" ] || fail
  got=$(sha256sum "$f" | awk '{print $1}')
  [ "$got" = "$sum" ] || fail
  ino=$(stat -c '%i' "$f")
  printf '%s %s\n' "$sum" "$ino" >> "$T/pairs"
done < "$MANIFEST"

[ -s "$T/pairs" ] || fail

cut -d' ' -f1 "$T/pairs" | sort -u > "$T/hashes"
nh=$(wc -l < "$T/hashes")
ni=$(cut -d' ' -f2 "$T/pairs" | sort -u | wc -l)

# Hardlink dedup: one inode per distinct content (all paths still present).
[ "$ni" -eq "$nh" ] || fail

while read -r h; do
  n=$(awk -v h="$h" '$1 == h { print $2 }' "$T/pairs" | sort -u | wc -l)
  [ "$n" -eq 1 ] || fail
done < "$T/hashes"

echo -n "OK"
exit 0
```
