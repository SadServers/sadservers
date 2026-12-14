# "Los Algodones": App container cannot reach Redis

## Description
Two Docker containers are running: a small web app (<i>app</i>) on port <kbd>:80</kbd> and a Redis cache (<i>redis</i>). The app is supposed to use Redis, but the page shows it cannot connect.<br><br>
<kbd>curl -s http://127.0.0.1/</kbd> returns:<br>
<code>Error: cannot connect to Redis</code><br><br>
Redis itself is running. The app configures its Redis connection with the <i>REDIS_HOST</i> environment variable (see <i>/home/admin/algodones</i>).

## Test
<kbd>curl -s http://127.0.0.1/</kbd> returns <kbd>OK</kbd>. From inside the <i>app</i> container, Redis is reachable by the hostname <i>redis</i>.<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

out=$(sudo docker exec app python -c 'import redis; print("PONG" if redis.Redis(host="redis", socket_connect_timeout=1).ping() else "FAIL")' 2>/dev/null | tr -d '\r\n')
if [[ "$out" == "PONG" ]]; then
  echo -n "OK"
else
  echo -n "NO"
fi
exit 0
```
