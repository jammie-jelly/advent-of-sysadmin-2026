Problem:

Description: The AWS VPC helsinki-app has a public subnet and an internet gateway, but instances in that subnet still have no path to the Internet. The IGW was never attached, and the public route table has no 0.0.0.0/0 route.

Attach the existing internet gateway to the VPC and add a default route on route table helsinki-public-rt that targets that IGW. Do not recreate the VPC or subnet.

The AWS CLI is already configured against the local endpoint. Start with:
aws ec2 describe-internet-gateways

NOTE: this scenario uses Floci, a local AWS emulator; there are no real AWS resources.

Root (sudo) Access: True

Test: IGW tagged for this scenario is attached to VPC helsinki-app, and route table helsinki-public-rt has 0.0.0.0/0 → that IGW.


Solution:

2 step:
- Attach `helsinki-app` VPC to the `helsinki-igw` IGW.
```
First, get the VPC ID:
aws ec2 describe-vpcs \
  --filters "Name=tag:Name,Values=helsinki-app" \
  --query "Vpcs[0].VpcId" \
  --output text

Then attach the Internet Gateway:
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-8587ae75 \
  --vpc-id <VPC_ID>

Verify the attachment:
aws ec2 describe-internet-gateways \
  --internet-gateway-ids igw-8587ae75
```

- Create default route in the public routing table `helsinki-public-rt`
```
1. Get the route table ID:
aws ec2 describe-route-tables \
  --filters "Name=tag:Name,Values=helsinki-public-rt" \
  --query "RouteTables[0].RouteTableId" \
  --output text

2. Add the default route:

Assuming the command returns rtb-xxxxxxxx:
aws ec2 create-route \
  --route-table-id rtb-xxxxxxxx \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-8587ae75

3. Verify the route:
aws ec2 describe-route-tables \
  --filters "Name=tag:Name,Values=helsinki-public-rt" \
  --query "RouteTables[*].{RouteTable:RouteTableId,Routes:Routes}"
```

Time:
- Given 20m, solved in 5m30s.
- Clues not used.
