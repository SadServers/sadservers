# "Riga": Open HTTP on the web security group

## Description

The web tier security group <kbd>web-sg</kbd> only allows SSH (<kbd>tcp/22</kbd>). HTTP clients cannot reach the service. Add an inbound rule that allows <kbd>tcp/80</kbd> from <kbd>0.0.0.0/0</kbd>.
<br><br>
Do not remove the existing SSH rule. Leave <kbd>db-sg</kbd> unchanged.
<br><br>
The AWS CLI is already configured against the local endpoint. Start with:
<br>
<kbd>aws ec2 describe-security-groups</kbd>
<br><br>
NOTE: this scenario uses Floci, a local AWS emulator; there are no real AWS resources.

## Test

Security group <kbd>Name=web-sg</kbd> has inbound <kbd>tcp/80</kbd> (or all traffic) from <kbd>0.0.0.0/0</kbd>.
<br><br>
The "Check My Solution" button runs the script <i>/home/admin/agent/check.sh</i>, which you can see and execute.


**check.sh**

```bash
#!/bin/bash
# DO NOT MODIFY THIS FILE ("Check My Solution" will fail)

export AWS_ACCESS_KEY_ID="${AWS_ACCESS_KEY_ID:-test}"
export AWS_SECRET_ACCESS_KEY="${AWS_SECRET_ACCESS_KEY:-test}"
export AWS_DEFAULT_REGION="${AWS_DEFAULT_REGION:-us-east-1}"
export AWS_EC2_METADATA_DISABLED=true
ENDPOINT="${AWS_ENDPOINT_URL:-http://127.0.0.1:4566}"

aws_ec2() {
  aws ec2 --endpoint-url "$ENDPOINT" "$@"
}

if ! aws_ec2 describe-security-groups >/dev/null 2>&1; then
  echo -n "NO"
  exit 0
fi

sg_json=$(aws_ec2 describe-security-groups \
  --filters Name=tag:Name,Values=web-sg Name=tag:Scenario,Values=riga \
  --output json 2>/dev/null) || true

if [[ -z "$sg_json" ]]; then
  echo -n "NO"
  exit 0
fi

ok=$(echo "$sg_json" | jq -r '
  .SecurityGroups[0].IpPermissions // []
  | map(select(
      ((.IpProtocol == "-1") or
       (.IpProtocol == "tcp" and (.FromPort // 0) <= 80 and (.ToPort // 0) >= 80))
      and any(.IpRanges[]?; .CidrIp == "0.0.0.0/0")
    ))
  | length
')

if [[ "$ok" =~ ^[1-9] ]]; then
  echo -n "OK"
else
  echo -n "NO"
fi
exit 0
```
