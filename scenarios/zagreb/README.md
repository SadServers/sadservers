# "Zagreb": Shop API hammers the database

## Description

The shop API at <kbd>http://127.0.0.1:5000/api/orders</kbd> returns every order with its line items, but each request hammers the database with far too many SQL queries (see the <kbd>X-Query-Count</kbd> response header).
<br><br>
Ops wants the <b>same JSON</b> result with <b>at most 5</b> SQL statements per request. The app lives in <i>/opt/shop</i> (systemd unit <kbd>shop</kbd>). Fix it and restart the service if needed.

## Test

<kbd>GET /api/orders</kbd> returns all 40 orders with their 3 items each, and <kbd>X-Query-Count</kbd> is ≤ 5.
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

fail() { echo -n "NO"; exit 0; }

URL=http://127.0.0.1:5000/api/orders
MAX_Q=5

hdr=$(mktemp) || fail
body=$(mktemp) || fail
trap 'rm -f "$hdr" "$body"' EXIT

curl -sS -D "$hdr" -o "$body" --max-time 2 "$URL" >/dev/null 2>&1 || fail
[ -s "$body" ] || fail

count=$(awk 'BEGIN{c=""} tolower($1)=="x-query-count:"{c=$2} END{print c}' "$hdr" | tr -d '\r')
if [ -z "$count" ] && [ -f /opt/shop/last_query_count ]; then
  count=$(tr -d '[:space:]' </opt/shop/last_query_count)
fi
[[ "$count" =~ ^[0-9]+$ ]] || fail
[ "$count" -le "$MAX_Q" ] || fail

python3 - "$body" <<'PY' || fail
import json, sys
path = sys.argv[1]
data = json.load(open(path))
orders = data.get("orders")
if not isinstance(orders, list) or len(orders) != 40:
    sys.exit(1)
for i, o in enumerate(orders, 1):
    if o.get("id") != i:
        sys.exit(1)
    if o.get("customer") != f"customer-{i:02d}":
        sys.exit(1)
    items = o.get("items")
    if not isinstance(items, list) or len(items) != 3:
        sys.exit(1)
    for j, it in enumerate(items, 1):
        if it.get("sku") != f"SKU-{i:02d}-{j}" or it.get("qty") != j:
            sys.exit(1)
sys.exit(0)
PY

echo -n "OK"
exit 0
```
