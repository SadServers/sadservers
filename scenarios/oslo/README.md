# "Oslo": Attach the missing EBS volume

## Description

The <kbd>web</kbd> EC2 instance is up, but its data volume never got attached. Find the EBS volume tagged <kbd>Role=app-data</kbd> (it is <kbd>available</kbd>) and <b>attach</b> it to the <kbd>web</kbd> instance as <kbd>/dev/sdf</kbd>.
<br><br>
Leave the volume tagged <kbd>Role=scratch</kbd> alone. Do not stop or terminate instances.
<br><br>
The AWS CLI is already configured against the local endpoint. Start with:
<br>
<kbd>aws ec2 describe-volumes</kbd>
<br><br>
NOTE: this scenario uses Floci, a local AWS emulator; there are no real AWS resources.

## Test

Volume tagged <kbd>Role=app-data</kbd> is attached to instance <kbd>Name=web</kbd> as <kbd>/dev/sdf</kbd>. Volume tagged <kbd>Role=scratch</kbd> stays <kbd>available</kbd>.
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

if ! aws_ec2 describe-volumes >/dev/null 2>&1; then
  echo -n "NO"
  exit 0
fi

web_id=$(aws_ec2 describe-instances \
  --filters Name=tag:Name,Values=web Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[0].Instances[0].InstanceId' --output text 2>/dev/null)

if [[ -z "$web_id" || "$web_id" == "None" ]]; then
  echo -n "NO"
  exit 0
fi

app_vol=$(aws_ec2 describe-volumes \
  --filters Name=tag:Role,Values=app-data \
  --query 'Volumes[0].VolumeId' --output text 2>/dev/null)

if [[ -z "$app_vol" || "$app_vol" == "None" ]]; then
  echo -n "NO"
  exit 0
fi

attached_to=$(aws_ec2 describe-volumes --volume-ids "$app_vol" \
  --query 'Volumes[0].Attachments[0].InstanceId' --output text 2>/dev/null)
device=$(aws_ec2 describe-volumes --volume-ids "$app_vol" \
  --query 'Volumes[0].Attachments[0].Device' --output text 2>/dev/null)
state=$(aws_ec2 describe-volumes --volume-ids "$app_vol" \
  --query 'Volumes[0].State' --output text 2>/dev/null)

if [[ "$state" != "in-use" || "$attached_to" != "$web_id" ]]; then
  echo -n "NO"
  exit 0
fi

# Accept common device names Floci/AWS may normalize
case "$device" in
  /dev/sdf|/dev/xvdf|/dev/nvme1n1) ;;
  *)
    echo -n "NO"
    exit 0
    ;;
esac

scratch_state=$(aws_ec2 describe-volumes \
  --filters Name=tag:Role,Values=scratch \
  --query 'Volumes[0].State' --output text 2>/dev/null)

if [[ "$scratch_state" != "available" ]]; then
  echo -n "NO"
  exit 0
fi

echo -n "OK"
exit 0
```
