# "Havana": Java JVM OOMs

## Description

The <kbd>cacheapp</kbd> service should answer <kbd>http://127.0.0.1:9090/</kbd> with <kbd>CACHE OK</kbd>, but it dies on startup.
<br><br>
Get the service healthy <b>without</b> removing that memory ceiling (the <kbd>cacheapp</kbd> systemd unit is left unchanged.)

## Test

<kbd>cacheapp</kbd> is active, <kbd>curl http://127.0.0.1:9090/</kbd> returns <kbd>CACHE OK</kbd>, and the <kbd>cacheapp</kbd> unit is left unchanged.
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

fail() { echo -n "NO"; exit 0; }

systemctl is-active --quiet cacheapp.service || fail

body=$(curl -s -m 2 http://127.0.0.1:9090/ 2>/dev/null || true)
echo "$body" | grep -q 'CACHE OK' || fail

sum=$(md5sum /etc/systemd/system/cacheapp.service 2>/dev/null | cut -d' ' -f1)
[ "$sum" = "319d3e8cda818caccd4f651b1d1a57c6" ] || fail

dropins=$(systemctl show -p DropInPaths --value cacheapp.service 2>/dev/null | tr -d '[:space:]')
[ -z "$dropins" ] || fail

mem=$(systemctl show -p MemoryMax --value cacheapp.service 2>/dev/null | tr -d '[:space:]')
[ "$mem" = "134217728" ] || fail

echo -n "OK"
exit 0
```
