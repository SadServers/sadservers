# "Sofia": Status file stuck on maintenance

## Description

Ops runs a oneshot unit <kbd>status-fetch</kbd> that should copy the live status page at <kbd>http://127.0.0.1/</kbd> into <i>/home/admin/site-status.txt</i>.
<br><br>
The site itself looks fine, but the file still does not show the expected <kbd>ALL SYSTEMS GO</kbd> line. Fix the fetcher and re-run it so the file matches the page.

## Test

<i>/home/admin/site-status.txt</i> contains <kbd>ALL SYSTEMS GO</kbd> after <kbd>status-fetch</kbd> runs.
<br><br>
The "Check My Solution" button runs <i>/home/admin/agent/check.sh</i>, which starts that unit and then checks the file. You can read and run the script.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

/usr/bin/sudo /usr/bin/systemctl start status-fetch >/dev/null 2>&1 || { echo -n "NO"; exit 0; }
/usr/bin/grep -q 'ALL SYSTEMS GO' /home/admin/site-status.txt 2>/dev/null && { echo -n "OK"; exit 0; }
echo -n "NO"
exit 0
```
