# "Helsinki": Fix the AWS VPC public subnet internet path

## Description

The AWS VPC <kbd>helsinki-app</kbd> has a public subnet and an internet gateway, but instances in that subnet still have no path to the Internet. The IGW was never <b>attached</b>, and the public route table has no <kbd>0.0.0.0/0</kbd> route.
<br><br>
Attach the existing internet gateway to the VPC and add a default route on route table <kbd>helsinki-public-rt</kbd> that targets that IGW. Do not recreate the VPC or subnet.
<br><br>
The AWS CLI is already configured against the local endpoint. Start with:
<br>
<kbd>aws ec2 describe-internet-gateways</kbd>
<br><br>
NOTE: this scenario uses Floci, a local AWS emulator; there are no real AWS resources.

## Test

IGW tagged for this scenario is attached to VPC <kbd>helsinki-app</kbd>, and route table <kbd>helsinki-public-rt</kbd> has <kbd>0.0.0.0/0</kbd> → that IGW.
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
IDS="/home/admin/agent/helsinki.ids"

if [[ ! -r "$IDS" ]]; then
  echo -n "NO"
  exit 0
fi

. "$IDS"

if [[ -z "${VPC:-}" || -z "${IGW:-}" || -z "${RTB:-}" ]]; then
  echo -n "NO"
  exit 0
fi

attached=$(aws ec2 --endpoint-url "$ENDPOINT" describe-internet-gateways \
  --internet-gateway-ids "$IGW" \
  --query 'InternetGateways[0].Attachments[0].VpcId' \
  --output text 2>/dev/null) || true

if [[ "$attached" != "$VPC" ]]; then
  echo -n "NO"
  exit 0
fi

gw=$(aws ec2 --endpoint-url "$ENDPOINT" describe-route-tables \
  --route-table-ids "$RTB" \
  --query "RouteTables[0].Routes[?DestinationCidrBlock=='0.0.0.0/0'].GatewayId | [0]" \
  --output text 2>/dev/null) || true

if [[ "$gw" == "$IGW" ]]; then
  echo -n "OK"
else
  echo -n "NO"
fi
exit 0
```
