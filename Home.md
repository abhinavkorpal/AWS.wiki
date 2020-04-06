To check the subnet settings for your VPC, run:
```sh
$ aws ec2 describe-subnets --filters "Name=vpc-id,Values=<VPC-ID>" | grep 'MapPublicIpOnLaunch\|SubnetId\|VpcId\|State'
```
