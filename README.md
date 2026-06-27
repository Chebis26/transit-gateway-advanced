# AWS Transit Gateway — Advanced Patterns

[![AWS](https://img.shields.io/badge/AWS-Transit_Gateway-FF9900?logo=amazon-aws)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-1.7+-623CE4?logo=terraform)](https://www.terraform.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Advanced AWS Transit Gateway patterns: segmented routing with multiple route tables, inter-region peering, centralized inspection, Direct Connect integration, multicast, and full Terraform automation.

---

## Architecture Patterns

### Pattern 1 — Segmented Routing (Production / Dev / Shared)

```
┌──────────────────────────────────────────────────────────────────────┐
│                        TRANSIT GATEWAY                                │
│                                                                       │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │  PROD Route Table│  │  DEV Route Table  │  │ SHARED Route Tbl │   │
│  │                  │  │                  │  │                  │   │
│  │ → Shared SVC VPC │  │ → Shared SVC VPC │  │ → Prod VPC       │   │
│  │ → Inspection VPC │  │ → Dev VPCs only  │  │ → Dev VPCs       │   │
│  │ → DX/VPN         │  │ NO → Prod        │  │ → DX/VPN         │   │
│  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘   │
│           │                     │                      │              │
│  ┌────────▼──────────────────────▼──────────────────────▼──────────┐ │
│  │                    TGW Attachments                               │ │
│  │  Prod-VPC-A  Prod-VPC-B  Dev-VPC-A  Dev-VPC-B  Shared-SVC       │ │
│  │  Inspection  DX-GW       VPN        DX-GW                       │ │
│  └──────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘

Key: Prod VPCs CANNOT route to Dev VPCs (separate route tables)
     All Prod and Dev traffic MUST go through Shared SVC for DNS/LDAP
     Prod traffic to internet MUST traverse Inspection VPC (firewall)
```

### Pattern 2 — Inter-Region Peering

```
us-east-1                                    us-west-2
┌─────────────────────┐                   ┌─────────────────────┐
│   TGW (East)        │◄──TGW Peering────►│   TGW (West)        │
│   Prod VPCs         │   (encrypted,      │   Prod VPCs         │
│   Dev VPCs          │    AWS backbone)   │   Dev VPCs          │
│   DX connection     │                   │   DX connection      │
└─────────────────────┘                   └─────────────────────┘

Use cases:
  • Multi-region active-active applications
  • DR failover routing
  • Data residency: US data stays in US TGW segment
```

---

## Terraform Implementation

```hcl
# transit-gateway-advanced/terraform/main.tf
resource "aws_ec2_transit_gateway" "this" {
  description                     = "Enterprise TGW — segmented routing"
  amazon_side_asn                 = 64512
  auto_accept_shared_attachments  = "disable"
  default_route_table_association = "disable"
  default_route_table_propagation = "disable"
  dns_support                     = "enable"
  vpn_ecmp_support                = "enable"

  tags = { Name = "enterprise-tgw" }
}

# Three separate route tables for network segmentation
resource "aws_ec2_transit_gateway_route_table" "prod" {
  transit_gateway_id = aws_ec2_transit_gateway.this.id
  tags               = { Name = "tgw-rt-production" }
}

resource "aws_ec2_transit_gateway_route_table" "dev" {
  transit_gateway_id = aws_ec2_transit_gateway.this.id
  tags               = { Name = "tgw-rt-development" }
}

resource "aws_ec2_transit_gateway_route_table" "shared" {
  transit_gateway_id = aws_ec2_transit_gateway.this.id
  tags               = { Name = "tgw-rt-shared-services" }
}

resource "aws_ec2_transit_gateway_route_table" "inspection" {
  transit_gateway_id = aws_ec2_transit_gateway.this.id
  tags               = { Name = "tgw-rt-inspection" }
}

# Production VPC attachment
resource "aws_ec2_transit_gateway_vpc_attachment" "prod_a" {
  transit_gateway_id                              = aws_ec2_transit_gateway.this.id
  vpc_id                                          = var.prod_vpc_a_id
  subnet_ids                                      = var.prod_vpc_a_tgw_subnet_ids
  transit_gateway_default_route_table_association = false
  transit_gateway_default_route_table_propagation = false
  dns_support                                     = "enable"
  tags                                            = { Name = "tgw-attach-prod-vpc-a" }
}

# Associate prod VPC with prod route table
resource "aws_ec2_transit_gateway_route_table_association" "prod_a" {
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.prod_a.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.prod.id
}

# Static route: all prod traffic to inspection first
resource "aws_ec2_transit_gateway_route" "prod_default_to_inspection" {
  destination_cidr_block         = "0.0.0.0/0"
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.inspection.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.prod.id
}

# Prod VPC can reach shared services directly (no inspection needed)
resource "aws_ec2_transit_gateway_route" "prod_to_shared" {
  destination_cidr_block         = var.shared_services_cidr
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.shared.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.prod.id
}

# Propagate inspection VPC routes into prod route table
resource "aws_ec2_transit_gateway_route_table_propagation" "inspection_to_prod" {
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.inspection.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.prod.id
}
```

---

## TGW Route Table Design Reference

```
PROD Route Table:
  Static:    0.0.0.0/0 → Inspection VPC (force all through firewall)
  Static:    10.200.0.0/16 → Shared SVC VPC (DNS, tools)
  Propagated: via DX-GW (on-premises routes)
  Propagated: via Inspection VPC (return routes)

DEV Route Table:
  Static:    0.0.0.0/0 → Dev NAT VPC (cheaper, no firewall)
  Static:    10.200.0.0/16 → Shared SVC VPC
  Propagated: via Dev VPCs
  NOT propagated: Prod VPCs (isolation enforced)

SHARED Route Table:
  Propagated: Prod VPCs
  Propagated: Dev VPCs
  Propagated: DX-GW
  (Shared can reach everyone; everyone can reach shared)

INSPECTION Route Table:
  Propagated: All spoke VPCs (return routes work)
  Static:    0.0.0.0/0 → NAT Gateway (for internet egress)
```

---

## CLI Operations

```bash
# Show all TGW route tables
aws ec2 describe-transit-gateway-route-tables \
  --filters Name=transit-gateway-id,Values=$TGW_ID \
  --query 'TransitGatewayRouteTables[*].{ID:TransitGatewayRouteTableId,Name:Tags[?Key==`Name`].Value|[0]}' \
  --output table

# Show routes in a specific route table
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id $ROUTE_TABLE_ID \
  --filters Name=state,Values=active \
  --query 'Routes[*].{CIDR:DestinationCidrBlock,Type:Type,AttachmentId:TransitGatewayAttachments[0].TransitGatewayAttachmentId}' \
  --output table

# Show all attachments
aws ec2 describe-transit-gateway-attachments \
  --filters Name=transit-gateway-id,Values=$TGW_ID \
  --query 'TransitGatewayAttachments[*].{ID:TransitGatewayAttachmentId,Type:ResourceType,State:State}' \
  --output table

# Test reachability between VPCs via TGW
aws ec2 create-transit-gateway-route-table-announcement \
  --transit-gateway-attachment-id $ATTACHMENT_ID \
  --transit-gateway-route-table-id $ROUTE_TABLE_ID
```

## License

MIT License
