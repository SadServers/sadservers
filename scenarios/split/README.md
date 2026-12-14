# "Split": SQLite locked under concurrent writes

## Description

A small Go ledger service stores rows in SQLite at <i>/opt/ledger/ledger.db</i>. Concurrent goroutine writers often fail with database lock errors.
<br><br>
Probe: <kbd>curl -s http://127.0.0.1:5001/stress?n=30</kbd>
<br>
You want <kbd>fail=0</kbd> (all inserts succeed). Source is <i>/opt/ledger/main.go</i>; after editing, run <i>/opt/ledger/rebuild.sh</i> (or <kbd>go build</kbd> + <kbd>systemctl restart ledger</kbd>).
<br><br>
NOTE: the SQLite driver for Go used in the ledger code is <a href="https://pkg.go.dev/modernc.org/sqlite#hdr-Connecting_to_a_database">modernc.org/sqlite></a> . To connect to a database, the code is <kbd>db, err := sql.Open("sqlite", dsnURI)</kbd>, where The dsnURI is a plain file name or a "file:" URI, either optionally followed by '?' and query parameters. This is used in line 23 of <i>/opt/ledger/main.go</i> .

## Test

<kbd>GET http://127.0.0.1:5001/stress?n=30</kbd> returns <kbd>fail=0</kbd> and <kbd>ok</kbd> ≥ 25.
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

fail() { echo -n "NO"; exit 0; }

# One HTTP call; server runs the goroutine storm. Keep this under ~2s.
out=$(curl -sS --max-time 2 "http://127.0.0.1:5001/stress?n=30" 2>/dev/null) || fail
[ -n "$out" ] || fail

ok=$(printf '%s' "$out" | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d.get("ok",-1))' 2>/dev/null) || fail
fl=$(printf '%s' "$out" | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d.get("fail",-1))' 2>/dev/null) || fail

[[ "$ok" =~ ^[0-9]+$ && "$fl" =~ ^[0-9]+$ ]] || fail

# Generous: all writes succeed (broken typically fails most).
if [ "$fl" -eq 0 ] && [ "$ok" -ge 25 ]; then
  echo -n "OK"
else
  echo -n "NO"
fi
exit 0
```
