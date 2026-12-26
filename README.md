# GCP to AWS HA VPN

This guide configures a dynamic, redundant IPsec VPN between Google Cloud
Platform (GCP) and Amazon Web Services (AWS). It uses GCP HA VPN and Cloud
Router with AWS customer gateways and VPN connections.

> [!IMPORTANT]
> Replace every placeholder and example resource identifier before running
> these commands. Use a strong, unique pre-shared key and store it in a secret
> manager or protected environment variable. Do not commit secrets or
> production resource IDs to source control.

## Architecture
<img width="1493" height="640" alt="build-ha-vpn-connections-google-cloud-aws" src="https://github.com/user-attachments/assets/e0bd4d10-73df-4c06-997e-6df73a5624ba" />

| Component | Example value |
|---|---|
| GCP project | Your GCP project ID |
| GCP network | `$GCP_NETWORK` (`gc-vpc`) |
| GCP subnet | `$GCP_SUBNET` (`subnet-east4`) |
| GCP region | `$GCP_REGION` (`us-east4`) |
| GCP Cloud Router ASN | `65534` |
| GCP HA VPN gateway | `$GCP_HA_VPN_GATEWAY` (`gcp-aws-ha-vpn-gateway`) |
| GCP Cloud Router | `$GCP_CLOUD_ROUTER` (`gcp-aws-cloud-router`) |
| AWS external VPN gateway | `$GCP_AWS_EXT_VPN_GATEWAY` (`aws-vpn-gw`) |
| AWS region | `us-east-1` |
| AWS VPC CIDR | `172.31.0.0/16` |
| AWS-side ASN | `65001` |

The GCP Cloud Router exchanges routes with AWS over BGP. Private routes are
propagated between both sides after the VPN tunnels become established.

## Prerequisites

- Google Cloud CLI (`gcloud`)
- AWS CLI (`aws`)
- An authenticated GCP account with VPC, VPN, Compute Engine, and Cloud Router
  permissions
- AWS credentials with customer gateway, VPN gateway, VPN connection, route
  table, security group, EC2, and EC2 Instance Connect permissions, including
  permission to authorize security-group ingress
- An existing AWS VPC and route table
- A VPN tunnel CIDR plan that does not overlap the GCP or AWS networks

Verify authentication:

```bash
gcloud auth login
gcloud config list

export GCP_REGION=us-east4
export GCP_NETWORK=gc-vpc
export GCP_SUBNET=subnet-east4
export GCP_HA_VPN_GATEWAY=gcp-aws-ha-vpn-gateway
export GCP_CLOUD_ROUTER=gcp-aws-cloud-router
export GCP_AWS_EXT_VPN_GATEWAY=aws-vpn-gw

aws sts get-caller-identity
export AWS_REGION=us-east-1
```

## 1. Configure GCP

Select the GCP project:

```bash
gcloud config set project YOUR_GCP_PROJECT_ID
export PROJECT_ID="$(gcloud config list --format='value(core.project)')"
```

Create the VPC and subnet:

```bash
gcloud compute networks create "$GCP_NETWORK" \
  --subnet-mode=custom \
  --bgp-routing-mode=global

gcloud compute networks subnets create "$GCP_SUBNET" \
  --network="$GCP_NETWORK" \
  --region="$GCP_REGION" \
  --range=10.1.1.0/24
```

Create the HA VPN gateway and Cloud Router:

```bash
gcloud compute vpn-gateways create "$GCP_HA_VPN_GATEWAY" \
  --network="$GCP_NETWORK" \
  --region="$GCP_REGION"

gcloud compute routers create "$GCP_CLOUD_ROUTER" \
  --region="$GCP_REGION" \
  --network="$GCP_NETWORK" \
  --asn=65534 \
  --advertisement-mode=custom \
  --set-advertisement-groups=all_subnets
```

Retrieve the public IP address for each GCP HA VPN interface:

```bash
gcloud compute vpn-gateways describe "$GCP_HA_VPN_GATEWAY" \
  --region="$GCP_REGION"
```

## 2. Configure AWS

Create a customer gateway for each GCP HA VPN interface:

```bash
export GCP_VPN_INTERFACE_0_IP="YOUR_GCP_INTERFACE_0_IP"
export GCP_VPN_INTERFACE_1_IP="YOUR_GCP_INTERFACE_1_IP"
export GCP_ASN=65534

aws ec2 create-customer-gateway \
  --region "$AWS_REGION" \
  --type ipsec.1 \
  --public-ip "$GCP_VPN_INTERFACE_0_IP" \
  --bgp-asn "$GCP_ASN"

aws ec2 create-customer-gateway \
  --region "$AWS_REGION" \
  --type ipsec.1 \
  --public-ip "$GCP_VPN_INTERFACE_1_IP" \
  --bgp-asn "$GCP_ASN"
```

Record both customer gateway IDs:

```bash
aws ec2 describe-customer-gateways \
  --region "$AWS_REGION" \
  --output table
```

Create and attach an AWS virtual private gateway:

```bash
aws ec2 create-vpn-gateway \
  --region "$AWS_REGION" \
  --type ipsec.1 \
  --amazon-side-asn 65001
```

Find the target VPC:

```bash
aws ec2 describe-vpcs \
  --region "$AWS_REGION" \
  --query 'Vpcs[*].[VpcId,CidrBlock,Tags[?Key==`Name`].Value|[0]]' \
  --output table
```

Attach the gateway:

```bash
aws ec2 attach-vpn-gateway \
  --region "$AWS_REGION" \
  --vpn-gateway-id YOUR_VGW_ID \
  --vpc-id YOUR_VPC_ID
```

Create the VPN connection:

```bash
export CUSTOMER_GATEWAY_ID="YOUR_CUSTOMER_GATEWAY_ID"
export VGW_ID="YOUR_VGW_ID"
export TUNNEL_1_SECRET="YOUR_STRONG_SECRET_1"
export TUNNEL_2_SECRET="YOUR_STRONG_SECRET_2"

aws ec2 create-vpn-connection \
  --region "$AWS_REGION" \
  --type ipsec.1 \
  --customer-gateway-id "$CUSTOMER_GATEWAY_ID" \
  --vpn-gateway-id "$VGW_ID" \
  --options "TunnelOptions=[{TunnelInsideCidr=169.254.21.0/30,PreSharedKey=$TUNNEL_1_SECRET},{TunnelInsideCidr=169.254.22.0/30,PreSharedKey=$TUNNEL_2_SECRET}]"
```

For each VPN connection(s), [download the configuration
file](https://docs.aws.amazon.com/vpn/latest/s2svpn/SetUpVPNConnections.html#vpn-download-config).
In the next steps, use values from the downloaded configuration files to create
and configure resources on the Google Cloud side.

### Recommended Selection in AWS "Download configuration" for GCP

- **Vendor:** `Generic`
- **Platform:** `Generic`
- **Software:** `Vendor Agnostic`
- **IKE version:** `ikev2` (preferred for GCP HA VPN and AWS's
  recommended/default security baseline; use `ikev1` only if an older or
  legacy peer explicitly requires it)
- **Include sample type:** Optional—leave unchecked for a standard reference
  file, or enable it only if you want AWS's stricter recommended-algorithms
  sample.

Inspect the generated VPN configuration:

```bash
aws ec2 describe-vpn-connections \
  --region "$AWS_REGION" \
  --output table
```

Record the AWS tunnel outside IP addresses and the tunnel inside CIDRs.
They must match the GCP tunnel and Cloud Router configuration exactly.

### Enable route propagation

Find the route table associated with the subnets that should reach GCP:

```bash
aws ec2 describe-route-tables \
  --region "$AWS_REGION" \
  --output table
```

Enable propagation:

```bash
aws ec2 enable-vgw-route-propagation \
  --region "$AWS_REGION" \
  --gateway-id "$VGW_ID" \
  --route-table-id YOUR_ROUTE_TABLE_ID
```

Verify route propagation:

```bash
aws ec2 describe-route-tables \
  --region "$AWS_REGION" \
  --route-table-ids YOUR_ROUTE_TABLE_ID \
  --output json
```

## 3. Create GCP tunnels

Retrieve the AWS tunnel outside IP addresses from the downloaded AWS
configuration file (under Virtual Private Gateway / Outside IP Addresses) and use them for the external VPN gateway interfaces below.
Replace `AWS_TUNNEL_1_OUTSIDE_IP` and `AWS_TUNNEL_2_OUTSIDE_IP` with those
values:

```bash
gcloud compute external-vpn-gateways create "$GCP_AWS_EXT_VPN_GATEWAY" \
  --interfaces 0=AWS_TUNNEL_1_OUTSIDE_IP,1=AWS_TUNNEL_2_OUTSIDE_IP
```

Create the first tunnel:

```bash
gcloud compute vpn-tunnels create tunnel-1 \
  --region="$GCP_REGION" \
  --vpn-gateway="$GCP_HA_VPN_GATEWAY" \
  --peer-external-gateway="$GCP_AWS_EXT_VPN_GATEWAY" \
  --peer-external-gateway-interface=0 \
  --interface=0 \
  --ike-version=2 \
  --shared-secret="$TUNNEL_1_SECRET" \
  --router="$GCP_CLOUD_ROUTER"
```

Create the second tunnel:

```bash
gcloud compute vpn-tunnels create tunnel-2 \
  --region="$GCP_REGION" \
  --vpn-gateway="$GCP_HA_VPN_GATEWAY" \
  --peer-external-gateway="$GCP_AWS_EXT_VPN_GATEWAY" \
  --peer-external-gateway-interface=1 \
  --interface=0 \
  --ike-version=2 \
  --shared-secret="$TUNNEL_2_SECRET" \
  --router="$GCP_CLOUD_ROUTER"
```

Add Cloud Router interfaces and BGP peers:

```bash
gcloud compute routers add-interface "$GCP_CLOUD_ROUTER" \
  --region="$GCP_REGION" \
  --interface-name=if-tunnel-1 \
  --vpn-tunnel=tunnel-1 \
  --ip-address=169.254.21.2 \
  --mask-length=30

gcloud compute routers add-bgp-peer "$GCP_CLOUD_ROUTER" \
  --region="$GCP_REGION" \
  --peer-name=aws-peer-1 \
  --interface=if-tunnel-1 \
  --peer-ip-address=169.254.21.1 \
  --peer-asn=65001

gcloud compute routers add-interface "$GCP_CLOUD_ROUTER" \
  --region="$GCP_REGION" \
  --interface-name=if-tunnel-2 \
  --vpn-tunnel=tunnel-2 \
  --ip-address=169.254.22.2 \
  --mask-length=30

gcloud compute routers add-bgp-peer "$GCP_CLOUD_ROUTER" \
  --region="$GCP_REGION" \
  --peer-name=aws-peer-2 \
  --interface=if-tunnel-2 \
  --peer-ip-address=169.254.22.1 \
  --peer-asn=65001
```

## 4. Verify the VPN

Check Cloud Router peer status:

```bash
gcloud compute routers get-status "$GCP_CLOUD_ROUTER" \
  --region="$GCP_REGION" \
  --format='flattened(result.bgpPeerStatus[].name,result.bgpPeerStatus[].ipAddress,result.bgpPeerStatus[].peerIpAddress)'
```

List and inspect the tunnels:

```bash
gcloud compute vpn-tunnels list

gcloud compute vpn-tunnels describe tunnel-1 \
  --region="$GCP_REGION" \
  --format='flattened(status,detailedStatus)'

gcloud compute vpn-tunnels describe tunnel-2 \
  --region="$GCP_REGION" \
  --format='flattened(status,detailedStatus)'
```

List routes learned by Cloud Router:

```bash
gcloud compute routers get-status "$GCP_CLOUD_ROUTER" \
  --region="$GCP_REGION" \
  --format='flattened(result.bestRoutes)'
```

For a successful setup, both GCP tunnels should be established and at least
one BGP session should be up on each side. Verify that AWS routes to the GCP
subnet and GCP routes to the AWS VPC CIDR have been learned.

## Optional connectivity test

Set the AWS VPC details and GCP zone/CIDR for this test. Replace the AWS
example CIDR if your VPC uses a different range:

```bash
export AWS_VPC_ID="YOUR_AWS_VPC_ID"
export AWS_VPC_CIDR=172.31.0.0/16
export GCP_SUBNET_CIDR=10.1.1.0/24
export GCP_ZONE=us-east4-a
```

Allow ICMP from the AWS VPC to GCP:

```bash
gcloud compute firewall-rules create allow-icmp-from-aws \
  --network="$GCP_NETWORK" \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=icmp \
  --source-ranges="$AWS_VPC_CIDR" \
  --description="Allow ICMP from AWS VPC for VPN testing"
```

Create a GCP test VM and retrieve its private IP:

```bash
gcloud compute instances create gcp-vpn-test-vm \
  --zone="$GCP_ZONE" \
  --network="$GCP_NETWORK" \
  --subnet="$GCP_SUBNET" \
  --machine-type=e2-micro \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --tags=vpn-test

export GCP_VM_IP="$(gcloud compute instances describe gcp-vpn-test-vm \
  --zone="$GCP_ZONE" \
  --format='get(networkInterfaces[0].networkIP)'
)"
echo "GCP_VM_IP=$GCP_VM_IP"
```

Choose a public subnet in the AWS VPC with a route to an internet gateway. The
lookup below selects the first matching subnet; replace `AWS_SUBNET_ID` with
the intended subnet ID if needed. Create a security group that allows ICMP
from the GCP subnet:

```bash
export AWS_SUBNET_ID="$(aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --filters "Name=vpc-id,Values=$AWS_VPC_ID" \
  --query 'Subnets[0].SubnetId' \
  --output text)"

export AWS_SG_ID="$(aws ec2 create-security-group \
  --region "$AWS_REGION" \
  --group-name gcp-vpn-icmp-test \
  --description "Allow ICMP from GCP subnet for VPN testing" \
  --vpc-id "$AWS_VPC_ID" \
  --query 'GroupId' \
  --output text)"

aws ec2 authorize-security-group-ingress \
  --region "$AWS_REGION" \
  --group-id "$AWS_SG_ID" \
  --protocol icmp \
  --port -1 \
  --cidr "$GCP_SUBNET_CIDR"
```

Launch a temporary EC2 test instance and get its private IP:

```bash
export AMI_ID="$(aws ec2 describe-images \
  --region "$AWS_REGION" \
  --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023.*-x86_64" "Name=state,Values=available" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
  --output text)"

export AWS_INSTANCE_ID="$(aws ec2 run-instances \
  --region "$AWS_REGION" \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --network-interfaces "DeviceIndex=0,SubnetId=$AWS_SUBNET_ID,Groups=$AWS_SG_ID,AssociatePublicIpAddress=true" \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=aws-vpn-test-ec2}]' \
  --query 'Instances[0].InstanceId' \
  --output text)"

aws ec2 wait instance-running \
  --region "$AWS_REGION" \
  --instance-ids "$AWS_INSTANCE_ID"

export AWS_EC2_IP="$(aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$AWS_INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PrivateIpAddress' \
  --output text)"
echo "AWS_EC2_IP=$AWS_EC2_IP"

export AWS_PUBLIC_IP="$(aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$AWS_INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text)"
echo "AWS_PUBLIC_IP=$AWS_PUBLIC_IP"
```

### Test ping in both directions

#### GCP → AWS

Allow IAP SSH access to the tagged GCP test VM, then ping the AWS private IP
from GCP:

```bash
gcloud compute firewall-rules create allow-ssh-from-iap \
  --network="$GCP_NETWORK" \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=35.235.240.0/20 \
  --target-tags=vpn-test \
  --description="Allow IAP TCP/22 for VPN connectivity testing"

gcloud compute ssh gcp-vpn-test-vm \
  --zone="$GCP_ZONE" \
  --tunnel-through-iap \
  --command="ping -c 4 $AWS_EC2_IP"
```
<img width="956" height="539" alt="GCP" src="https://github.com/user-attachments/assets/39974d02-3286-4f93-8ba3-9cd55172c5e1" />

#### AWS → GCP

For the reverse test, temporarily allow SSH from your current public IP, use
EC2 Instance Connect to install a temporary public key, and ping the GCP VM's
private IP from the EC2 instance. The selected AWS subnet must have a route to
an internet gateway, and the instance must have a public IP.

```bash
export MY_IP="$(curl -fsS https://checkip.amazonaws.com | tr -d '\n')"

export EIC_KEY_DIR="$(mktemp -d)"
export EIC_KEY="$EIC_KEY_DIR/eic_key"
ssh-keygen -t ed25519 -f "$EIC_KEY" -N ""

aws ec2 authorize-security-group-ingress \
  --region "$AWS_REGION" \
  --group-id "$AWS_SG_ID" \
  --protocol tcp \
  --port 22 \
  --cidr "${MY_IP}/32"

export AZ="$(aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$AWS_INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' \
  --output text)"

aws ec2-instance-connect send-ssh-public-key \
  --region "$AWS_REGION" \
  --instance-id "$AWS_INSTANCE_ID" \
  --availability-zone "$AZ" \
  --instance-os-user ec2-user \
  --ssh-public-key "file://$EIC_KEY.pub"

ssh -i "$EIC_KEY" \
  -o IdentitiesOnly=yes \
  -o StrictHostKeyChecking=accept-new \
  "ec2-user@$AWS_PUBLIC_IP" \
  "ping -c 4 $GCP_VM_IP"
```
<img width="963" height="617" alt="AWS" src="https://github.com/user-attachments/assets/734e6b39-5d92-4e78-af4d-0b81231a2f1f" />

Delete the temporary test resources after validation:

```bash
gcloud compute firewall-rules delete allow-ssh-from-iap allow-icmp-from-aws \
  --quiet
gcloud compute instances delete gcp-vpn-test-vm \
  --zone="$GCP_ZONE" \
  --quiet

aws ec2 terminate-instances \
  --region "$AWS_REGION" \
  --instance-ids "$AWS_INSTANCE_ID"
aws ec2 wait instance-terminated \
  --region "$AWS_REGION" \
  --instance-ids "$AWS_INSTANCE_ID"
aws ec2 delete-security-group \
  --region "$AWS_REGION" \
  --group-id "$AWS_SG_ID"

rm "$EIC_KEY" "$EIC_KEY.pub"
rmdir "$EIC_KEY_DIR"
```

## Troubleshooting

| Symptom | Check |
|---|---|
| Tunnel is down | Outside IP addresses, IKEv2 settings, and pre-shared keys |
| BGP peer is down | Inside CIDRs, interface IP addresses, peer ASN, and tunnel assignment |
| Routes are missing | Route propagation, Cloud Router advertisements, and AWS route tables |
| Ping fails | Firewall rules, AWS security groups, network ACLs, and route tables |

Verify that tunnel inside CIDRs are unique and do not overlap GCP or AWS
private network ranges. A tunnel with an overlapping CIDR is not a valid VPN
configuration.

## Cleanup

Delete GCP resources first, then AWS resources:

```bash
gcloud compute vpn-tunnels delete tunnel-1 tunnel-2 \
  --region="$GCP_REGION"

gcloud compute external-vpn-gateways delete "$GCP_AWS_EXT_VPN_GATEWAY"

gcloud compute routers delete "$GCP_CLOUD_ROUTER" \
  --region="$GCP_REGION"

gcloud compute vpn-gateways delete "$GCP_HA_VPN_GATEWAY" \
  --region="$GCP_REGION"

gcloud compute networks subnets delete "$GCP_SUBNET" \
  --region="$GCP_REGION"

gcloud compute networks delete "$GCP_NETWORK"
```

Remove the AWS VPN connection, virtual private gateway, customer gateways, and
test resources from the AWS console or with the AWS CLI before deleting their
associated VPC.

## Security

- Never commit pre-shared keys or credentials.
- Restrict IAM permissions to the resources and actions required by this setup.
- Rotate pre-shared keys periodically and update both VPN endpoints.
- Review firewall rules, security groups, route tables, and network ACLs before
  exposing the VPN to production workloads.

## Link to Medium article
https://medium.com/@khalid.mtwaly/building-a-highly-available-site-to-site-vpn-between-google-cloud-and-aws-using-ha-vpn-and-bgp-4fd35c16ca65
