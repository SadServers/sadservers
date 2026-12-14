# "Bratislava": PostgreSQL won't accept connections

## Description

After last night's crash, PostgreSQL (systemd unit <kbd>bratislava-db</kbd>) should be serving database <kbd>bratislava</kbd> on localhost, but clients cannot connect.
<br><br>
When the database is healthy, this returns <kbd>ahoj</kbd>:
<br>
<kbd>sudo -u postgres psql -d bratislava -tAc "SELECT message FROM greeting"</kbd>
<br><br>
Make that work again.

## Test

<kbd>sudo -u postgres psql -d bratislava -tAc "SELECT message FROM greeting"</kbd> returns <kbd>ahoj</kbd>.
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

fail() { echo -n "NO"; exit 0; }

res=$(sudo -u postgres psql -d bratislava -tAc "SELECT message FROM greeting LIMIT 1" 2>/dev/null) || fail
res=$(printf '%s' "$res" | tr -d '\r' | sed 's/^[[:space:]]*//;s/[[:space:]]*$//')

if [ "$res" = "ahoj" ]; then
  echo -n "OK"
else
  echo -n "NO"
fi
exit 0
```
