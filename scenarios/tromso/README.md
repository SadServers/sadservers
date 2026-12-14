# "Tromso": The pipeline keeps dying

## Description

Your CI job on this host is <kbd>/home/admin/pipeline/run-pipeline</kbd>. It should print <kbd>pipeline completed</kbd> and leave <i>/home/admin/pipeline/out/DONE</i>. Instead it is terminated before it finishes.
<br><br>
Something on the box is sending it a fatal signal. There are many maintenance helpers and watchdogs running; most of them look guilty. Find the real culprit, stop it permanently (survive reboot), and make the pipeline succeed.
<br><br>
NOTE: Do not replace or patch <i>run-pipeline</i> itself — the checker verifies its checksum.
<br><br>
You can run more than one shell session at the same time by clicking again the "Open the Server Terminal in a New Window" button.

## Test

<kbd>/home/admin/pipeline/run-pipeline</kbd> prints <kbd>pipeline completed</kbd> and creates <i>/home/admin/pipeline/out/DONE</i>. The binary checksum is unchanged. The fix still works after reboot.
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

PIPELINE="/home/admin/pipeline/run-pipeline"
EXPECTED_MD5="__PIPELINE_MD5__"
DONE="/home/admin/pipeline/out/DONE"

got=$(md5sum "$PIPELINE" 2>/dev/null | awk '{print $1}')
if [ -z "$got" ] || [ "$got" != "$EXPECTED_MD5" ]; then
  echo -n "NO"
  exit 0
fi

rm -f "$DONE"
exec 2>/dev/null
timeout 1.8 "$PIPELINE" >/dev/null || true

if [ -f "$DONE" ]; then
  echo -n "OK"
else
  echo -n "NO"
fi
exit 0
```
