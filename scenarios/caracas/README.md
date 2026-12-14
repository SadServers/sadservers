# "Caracas": The warehouse volume went missing

## Description

After last night's reboot the warehouse app data under <i>/srv/appdata</i> looks empty — inventory files that should be there are gone from the directory listing. Ops moved that tree onto a dedicated disk some time ago; the root filesystem itself still looks fine.
<br><br>
Bring the application data back so it is readable again at <i>/srv/appdata</i>. The fix must still work after a reboot (you do not need to reboot to prove it).

## Test

<i>/srv/appdata</i> is mounted from the data volume (not just an empty directory on root), and <i>/srv/appdata/inventory/stock.dat</i> contains the line <kbd>caracas-stock-ok</kbd>.
<br><br>
Confirm with <kbd>mount</kbd> or <kbd>findmnt /srv/appdata</kbd>.
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

fail() { echo -n "NO"; exit 0; }

MP=/srv/appdata
MARKER="$MP/inventory/stock.dat"
EXPECTED="caracas-stock-ok"

findmnt -n "$MP" >/dev/null 2>&1 || fail

src=$(findmnt -n -o SOURCE "$MP" 2>/dev/null | head -n1)
[ -n "$src" ] || fail

root_src=$(findmnt -n -o SOURCE / 2>/dev/null | head -n1)
[ "$src" != "$root_src" ] || fail

case "$src" in
  /dev/*) ;;
  *) fail ;;
esac

grep -qx "$EXPECTED" "$MARKER" 2>/dev/null || fail

real_src=$(readlink -f "$src")

fstab_ok=0
while read -r spec mnt _rest || [ -n "${spec:-}" ]; do
  case "$spec" in
    ''|\#*) continue ;;
  esac
  [ "${mnt%/}" = "$MP" ] || continue

  spec=${spec//\"/}
  case "$spec" in
    UUID=*) path="/dev/disk/by-uuid/${spec#UUID=}" ;;
    LABEL=*) path="/dev/disk/by-label/${spec#LABEL=}" ;;
    PARTUUID=*) path="/dev/disk/by-partuuid/${spec#PARTUUID=}" ;;
    PARTLABEL=*) path="/dev/disk/by-partlabel/${spec#PARTLABEL=}" ;;
    *) path="$spec" ;;
  esac

  if [ -e "$path" ] && [ "$(readlink -f "$path")" = "$real_src" ]; then
    fstab_ok=1
    break
  fi
done < /etc/fstab

[ "$fstab_ok" -eq 1 ] || fail

echo -n "OK"
exit 0
```
