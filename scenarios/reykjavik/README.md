# "Reykjavik": Degraded software RAID

## Description

Warehouse app data lives on a Linux software RAID volume mounted at <i>/srv/reykjavik</i> (see <i>/srv/reykjavik/warehouse.dat</i>). Overnight monitoring fired a disk-failure alert: a RAID member failed and redundancy for that volume is no longer OK. The systemd health gate <kbd>reykjavik-raid-health.service</kbd> is unhappy for the same reason.<br><br>
Restore full RAID redundancy for the warehouse volume. Keep the existing <i>warehouse.dat</i> intact.

## Test

<kbd>/srv/reykjavik</kbd> is mounted from a healthy <b>RAID1</b> array with <b>two working members</b> and no failed devices, and <kbd>cat /srv/reykjavik/warehouse.dat</kbd> prints <kbd>reykjavik-warehouse-ok</kbd>.<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can read and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

if ! findmnt -n /srv/reykjavik >/dev/null 2>&1; then
  echo -n "NO"
  exit 0
fi

src=$(findmnt -n -o SOURCE /srv/reykjavik 2>/dev/null)
case "$src" in
  /dev/md*|/dev/md/*) ;;
  *)
    echo -n "NO"
    exit 0
    ;;
esac

mddev=$src
if [[ -L "$src" ]]; then
  mddev=$(readlink -f "$src")
fi

detail=$(sudo mdadm --detail "$mddev" 2>/dev/null) || {
  echo -n "NO"
  exit 0
}

echo "$detail" | grep -qiE 'Raid Level[[:space:]]*:[[:space:]]*raid1' || {
  echo -n "NO"
  exit 0
}

raid_devs=$(echo "$detail" | awk -F: '/Raid Devices/ {gsub(/ /,"",$2); print $2; exit}')
working=$(echo "$detail" | awk -F: '/Working Devices/ {gsub(/ /,"",$2); print $2; exit}')
failed=$(echo "$detail" | awk -F: '/Failed Devices/ {gsub(/ /,"",$2); print $2; exit}')

if [[ -z "$raid_devs" || -z "$working" || -z "$failed" ]]; then
  echo -n "NO"
  exit 0
fi

if [[ "$raid_devs" -lt 2 || "$working" -lt 2 || "$failed" -ne 0 ]]; then
  echo -n "NO"
  exit 0
fi

if ! grep -qx 'reykjavik-warehouse-ok' /srv/reykjavik/warehouse.dat 2>/dev/null; then
  echo -n "NO"
  exit 0
fi

echo -n "OK"
exit 0
```
