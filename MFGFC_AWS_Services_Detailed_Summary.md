# MFGFC AWS Services - Detailed Summary

**Client:** MFGFC  
**Date:** 2026-03-24  
**Version:** 1.0  
**Document Type:** AWS Service Architecture & Implementation Guide

---

## Table of Contents

1. [AWS VPC (Virtual Private Cloud)](#aws-vpc)
2. [EC2 - Bastion Host](#ec2-bastion-host)
3. [Application Load Balancer (ALB)](#alb)
4. [Odoo ERP](#odoo-erp)
5. [ECS - Container Services](#ecs)
6. [RDS - PostgreSQL Database](#rds-postgresql)
7. [RDS - Read Replica](#rds-read-replica)
8. [S3 - Storage](#s3)
9. [AWS Secrets Manager](#secrets-manager)
10. [AWS Cognito](#cognito)
11. [MetaBase Analytics](#metabase)
12. [AWS Bedrock](#bedrock)
13. [Supporting Services](#supporting-services)

---

## AWS VPC (Virtual Private Cloud)

### Overview
AWS VPC is a logically isolated network environment in AWS where all MFGFC infrastructure is deployed. It provides complete control over network configuration, including IP address range, subnets, route tables, and security.

### Architecture in MFGFC

```
VPC CIDR: 10.0.0.0/16 (example)
├── Public Subnet (10.0.1.0/24)
│   ├── Bastion Host (EC2)
│   └── ALB (Application Load Balancer)
└── Private Subnet (10.0.2.0/24)
    ├── Odoo ERP
    ├── ECS Cluster (CX, ApplyOn, Insight)
    ├── RDS PostgreSQL (Primary)
    ├── RDS Read Replica
    ├── MetaBase
    └── Internal Services
```

### Key Features

| Feature | Purpose | Configuration |
|---------|---------|---------------|
| **Network Isolation** | Separate MFGFC from other workloads | Dedicated VPC |
| **Subnetting** | Logical segmentation | Public (DMZ) + Private (Secure) |
| **Route Tables** | Control traffic flow | Different routes for public/private |
| **Internet Gateway** | External internet access | Attached to public subnet only |
| **NAT Gateway** | Outbound internet for private resources | In public subnet for HA |
| **Security Groups** | Stateful firewall rules | Configured per service |
| **Network ACLs** | Stateless firewall rules | Optional, additional layer |

### Security Configuration

**Public Subnet:**
- Route: 0.0.0.0/0 → Internet Gateway
- Security Group: Allow HTTPS (443) + SSH (22 - admin only)
- Components: Bastion Host, ALB

**Private Subnet:**
- Route: 0.0.0.0/0 → NAT Gateway
- Security Group: Allow only internal traffic
- Components: Odoo, ECS, RDS, MetaBase, Bedrock

### Benefits for MFGFC

✅ **Network Security**: Complete isolation from internet except through ALB  
✅ **Scalability**: Easy to add new subnets/AZs  
✅ **Control**: Full control over traffic flow  
✅ **Compliance**: Meets network security requirements (PCI-DSS, HIPAA)  
✅ **Cost Optimization**: NAT Gateway vs Instance, use private RDS endpoints  

### Costs & Considerations

- **VPC**: Free
- **NAT Gateway**: ~$32/month (per AZ)
- **Data Transfer**: $0.02/GB out, $0.01/GB inter-AZ
- **Recommendation**: Multi-AZ setup for HA (~$64/month for NAT)

---

## EC2 - Bastion Host

### Overview
An EC2 instance acting as a "jump server" or "bastion host" - the single entry point for administrators to access private resources (RDS, internal servers) via SSH.

### Purpose in MFGFC

- **Secure Access Gateway**: Only way admins can SSH into private resources
- **Centralized Logging**: All SSH activity logged to CloudWatch
- **IP Whitelisting**: Only authorized admin IPs can connect
- **Reduced Attack Surface**: No direct internet access to critical services

### Instance Configuration

| Aspect | Specification | Reason |
|--------|---------------|--------|
| **Instance Type** | t3.micro or t3.small | Lightweight, low-cost, sufficient for jump server |
| **OS** | Amazon Linux 2 or Ubuntu 20.04 LTS | Minimal, security patches available |
| **Root Volume** | 20-30 GB, gp3 encrypted | Sufficient for logs, encrypted |
| **Network** | Public subnet, Elastic IP | Static IP for admin access |
| **Security Group** | SSH (22) from admin IPs only | Whitelist specific IP ranges |
| **IAM Role** | Minimal permissions | Can access Systems Manager, CloudWatch |

### Security Best Practices

**SSH Configuration:**
- SSH key-pair only (no password auth)
- Disable root login
- Change default SSH port to non-standard (optional)
- Fail2ban for brute force protection

**Access Control:**
```
Allowed IPs (examples):
- 203.0.113.50/32     # Alice's office
- 203.0.113.60/32     # Bob's office
- 203.0.113.70/32     # VPN gateway
Denied: 0.0.0.0/0 (default)
```

**Monitoring:**
- CloudWatch agent logs all SSH connections
- Failed login attempts trigger alerts
- Session Manager (AWS Systems Manager) for better audit trails
- Alternative: Use EC2 Instance Connect (browser-based SSH)

### Cost Analysis

| Item | Cost | Notes |
|------|------|-------|
| t3.micro | ~$4/month | 1 year reserved, on-demand higher |
| t3.small | ~$10/month | If higher traffic expected |
| Data transfer out | ~$2-5/month | Minimal for jump host |
| EBS storage | ~$1/month | 20 GB gp3 |
| **Total/month** | **~$5-15** | Very cost-effective |

### Recommendation for MFGFC

✅ **Deploy in public subnet** of VPC  
✅ **Use AWS Systems Manager Session Manager** instead of SSH (better audit trail)  
✅ **Enable CloudWatch agent** for comprehensive logging  
✅ **Restrict to specific IPs** via security group  
✅ **Implement auto-patching** via Systems Manager  
✅ **Optional: Implement multi-factor authentication** (MFA) at OS level  

---

## Application Load Balancer (ALB)

### Overview
AWS ALB is a Layer 7 (Application) load balancer that distributes incoming user traffic across multiple backend targets (Odoo instances, containers) based on hostname, path, or other rules.

### Role in MFGFC Architecture

```
Internet Users
    ↓
   ALB (Public Subnet)
    ├─ HTTPS (443) listener
    ├─ Health checks
    └─ Routes traffic to:
        ├─ Odoo ERP
        ├─ CX Service
        ├─ ApplyOn Service
        └─ Insight Service
```

### Key Features & Configuration

| Feature | Implementation | Benefit |
|---------|-----------------|---------|
| **SSL/TLS Termination** | Certificates from AWS Certificate Manager (ACM) | Offload crypto from backend |
| **Health Checks** | HTTP GET to `/health` every 30s | Removes unhealthy instances |
| **Path-Based Routing** | `/api/*` → API Gateway, `/` → Odoo | Microservices support |
| **Hostname Routing** | `api.mfgfc.com` → API, `erp.mfgfc.com` → Odoo | Multi-tenant support |
| **Sticky Sessions** | Cookie-based (1 day) | Session persistence if needed |
| **Access Logging** | To S3 bucket | Audit trail of all requests |
| **Security Group** | HTTPS (443) from 0.0.0.0/0 | Internet-facing, SSL only |

### SSL/TLS Configuration

**Certificate Management:**
- Source: AWS Certificate Manager (ACM)
- Auto-renewal: Yes (45 days before expiry)
- Minimum TLS: 1.2 (recommended: 1.3 when available)
- Cipher suites: Modern (ECDHE, ChaCha20)
- HSTS: Enabled (Strict-Transport-Security header)

**Sample Security Group Rules:**

```
Inbound:
  HTTPS (443)    | 0.0.0.0/0     | From users
  HTTP (80)      | 0.0.0.0/0     | Redirect to HTTPS (optional)

Outbound:
  All traffic    | Private subnet | To backend services
```

### Routing Rules Example

```
Rule 1: Hostname = "api.mfgfc.com"
        → Forward to API Gateway target group (port 8000)
        
Rule 2: Path = "/odoo/*"
        → Forward to Odoo target group (port 8069)
        
Rule 3: Path = "/*" (default)
        → Forward to Odoo target group (port 8069)
```

### Monitoring & Logging

**CloudWatch Metrics:**
- Request count (total, per target)
- Target response time (p50, p99)
- HTTP status codes (2xx, 4xx, 5xx)
- Active connection count

**Access Logs:**
- Sent to S3 every 5-60 minutes
- Contains: Client IP, request time, path, response code, bytes sent/received
- Used for compliance audits, troubleshooting

### Cost Structure

| Component | Cost | Notes |
|-----------|------|-------|
| ALB instance | ~$16/month | Fixed hourly charge |
| LCU (Capacity) | ~$5/month | Per million requests + GB processed |
| Data transfer | Varies | Out = $0.02/GB, inter-AZ = $0.01/GB |
| **Estimated/month** | **$20-50** | Depends on traffic volume |

### Recommendations for MFGFC

✅ **Enable AWS WAF** on ALB for protection  
✅ **Configure access logs** to S3 for audit  
✅ **Use ACM certificates** (free, auto-renewal)  
✅ **Enable HTTPS redirect** (HTTP → HTTPS)  
✅ **Set appropriate health check intervals** (30s typical)  
✅ **Configure deregistration delay** (30-60s) for graceful shutdown  
✅ **Implement rate limiting** via WAF rules  

---

## Odoo ERP

### Overview
Odoo is an open-source Enterprise Resource Planning (ERP) system that serves as the core business application for MFGFC. It manages sales, inventory, accounting, HR, and other business processes.

### Purpose in MFGFC

| Module | Function |
|--------|----------|
| **Sales** | Quotations, orders, invoicing |
| **Inventory** | Stock management, warehousing |
| **Accounting** | General ledger, AP/AR, reporting |
| **HR** | Employees, leave, payroll |
| **Manufacturing** | Work orders, BOM, production planning |
| **CRM** | Lead management, customer interactions |
| **Reporting** | Dashboards, analytics via MetaBase |

### Deployment Architecture

```
Public Subnet (ALB)
    ↓ HTTPS port 443
Private Subnet (Odoo)
    ├── Odoo Web Server (port 8069)
    ├── Long Polling (port 8072)
    └── Database Connection → RDS
```

**Instance Configuration:**
- **Type**: EC2 t3.medium to t3.large (2-4 vCPU)
- **OS**: Ubuntu 20.04 LTS or CentOS 8
- **Storage**: 50-100 GB SSD (gp3)
- **Memory**: 4-8 GB RAM minimum
- **Scaling**: Auto Scaling Group (if multiple instances)

### Security Implementation

**Network Security:**
- Running in private subnet (no direct internet access)
- Accessible only through ALB (HTTPS)
- Security group: Allow port 8069 only from ALB
- No SSH access except through Bastion Host

**Application Security:**
- Strong Odoo admin password (20+ characters)
- Database credentials from AWS Secrets Manager
- Session timeout configured (30 minutes)
- API tokens for external integrations
- Two-factor authentication via Cognito integration
- CORS policies configured

**Data Security:**
- Database encryption (at rest via RDS, in transit via SSL)
- Automatic backups (daily, 30-day retention)
- Point-in-time recovery capability

### Key Configurations

**Odoo Settings:**
```yaml
admin_passwd: ${SECRETS_MANAGER/odoo_admin_password}
db_name: mfgfc_production
db_user: odoo_user
db_password: ${SECRETS_MANAGER/db_password}
db_host: mfgfc-rds-primary.xxxxx.rds.amazonaws.com
db_port: 5432
db_sslmode: require

# Security
session_timeout: 30  # minutes
password_security_enabled: true
api_token_expiry: 24  # hours
```

### Custom Modules & Extensions

**For MFGFC:**
- Custom manufacturing workflows
- Integration with external systems (CX, ApplyOn via API)
- Custom reports and dashboards
- Compliance modules (audit trails, data retention)

### Monitoring

**CloudWatch Metrics:**
- CPU utilization
- Memory usage
- Disk I/O
- Application response time (via ALB)
- Error rates

**Odoo Logging:**
- Application logs to CloudWatch Logs
- Database audit logs
- User activity logs (logins, changes)

### Cost Analysis

| Item | Cost | Notes |
|------|------|-------|
| t3.large (1 instance) | ~$30/month | On-demand; reserved cheaper |
| EBS storage (100GB) | ~$5/month | gp3 storage |
| Data transfer | ~$2-5/month | Within VPC |
| **Total/month** | **~$40-50** | Scales with instances |

### Recommendations for MFGFC

✅ **Use configuration management** (Ansible, Terraform) for consistency  
✅ **Implement automated deployments** (CodePipeline, CodeDeploy)  
✅ **Set up proper backup strategy** (daily snapshots, cross-region replication)  
✅ **Regular security patching** (monthly OS updates, Odoo modules)  
✅ **Performance tuning** (database indexes, caching via Redis if needed)  
✅ **Custom module code review** (security, performance)  
✅ **Integration with Cognito** for centralized authentication  

---

## ECS - Container Services (CX, ApplyOn, Insight)

### Overview
AWS Elastic Container Service (ECS) is a fully managed container orchestration service that runs containerized applications. MFGFC uses ECS to run three microservices: CX, ApplyOn, and Insight.

### Microservices Architecture

```
ALB (Public Subnet)
    ├─ /api/cx/*        → CX Service (ECS)
    ├─ /api/applyon/*   → ApplyOn Service (ECS)
    └─ /api/insight/*   → Insight Service (ECS)

All running in private subnet with:
- Auto-scaling based on CPU/memory
- Service discovery (AWS Cloud Map)
- Logging to CloudWatch
- Secrets from AWS Secrets Manager
```

### Service Specifications

**CX Service (Customer Experience)**
- Purpose: Manage customer interactions, feedback, support tickets
- Language/Framework: (e.g., Node.js, Python, Java)
- Port: 8080 (internal), routed via ALB
- Replicas: 2-4 (auto-scaling)
- Memory: 512 MB per task
- CPU: 256 units per task

**ApplyOn Service (Application Processing)**
- Purpose: Process applications, workflows, approvals
- Language/Framework: (e.g., Python FastAPI, Node.js)
- Port: 8081 (internal), routed via ALB
- Replicas: 2-4 (auto-scaling)
- Memory: 1024 MB per task
- CPU: 512 units per task

**Insight Service (Analytics/Intelligence)**
- Purpose: Data analytics, ML predictions, reporting
- Language/Framework: (e.g., Python with pandas, ML models)
- Port: 8082 (internal), routed via ALB
- Replicas: 1-2 (less frequently accessed)
- Memory: 2048 MB per task
- CPU: 1024 units per task

### ECS Cluster Configuration

**Cluster Type**: Fargate (serverless)
- No EC2 instances to manage
- Automatic scaling
- Pay per CPU/memory used
- Recommended for MFGFC (simpler, more secure)

**Alternative**: EC2 Launch Type (if tighter cost control needed)
- Requires EC2 instance management
- More control over resources
- Potentially cheaper at scale

### Container Image Security

**Image Storage:**
- AWS Elastic Container Registry (ECR)
- Private registry (no public access)
- Encryption enabled (KMS)

**Image Scanning:**
- Automatic vulnerability scanning
- Failed scans prevent deployment
- Integration with AWS Security Hub

**Image Best Practices:**
```dockerfile
# Good practices for MFGFC services
FROM python:3.11-alpine  # Minimal base image
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

# Non-root user
RUN useradd -m appuser
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD python -c "import requests; requests.get('http://localhost:8080/health')"

EXPOSE 8080
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

### Task Definition Configuration

**Environment Variables (non-sensitive):**
```json
{
  "name": "ENVIRONMENT",
  "value": "production"
},
{
  "name": "LOG_LEVEL",
  "value": "INFO"
},
{
  "name": "DB_HOST",
  "value": "mfgfc-rds.xxxxx.rds.amazonaws.com"
}
```

**Secrets (from Secrets Manager):**
```json
{
  "name": "DB_PASSWORD",
  "valueFrom": "arn:aws:secretsmanager:region:account:secret:mfgfc/db/password::"
},
{
  "name": "API_KEY",
  "valueFrom": "arn:aws:secretsmanager:region:account:secret:mfgfc/api/key::"
}
```

### Auto-Scaling Configuration

**CX Service:**
- Target CPU: 70%
- Target Memory: 80%
- Min tasks: 2
- Max tasks: 10
- Scale-up: 1 minute
- Scale-down: 5 minutes

**ApplyOn Service:**
- Target CPU: 75%
- Target Memory: 80%
- Min tasks: 2
- Max tasks: 15
- Scale-up: 1 minute
- Scale-down: 3 minutes

**Insight Service:**
- Fixed: 1-2 tasks (less variable workload)
- Or scale on memory if batch processing enabled

### Networking & Security

**Security Group for ECS:**
- Inbound: Port 8080, 8081, 8082 from ALB security group only
- Outbound: RDS (port 5432), S3, external APIs
- No SSH access (Fargate is immutable)

**Service Discovery:**
- AWS Cloud Map for internal DNS
- Services can reference each other: `cx.mfgfc.local:8080`

### Logging & Monitoring

**CloudWatch Logs:**
- `/aws/ecs/cx-service`
- `/aws/ecs/applyon-service`
- `/aws/ecs/insight-service`
- Log retention: 30 days (configurable)

**CloudWatch Metrics:**
- CPU/Memory utilization per service
- Task count
- Deployment success/failure
- Service availability

### Cost Breakdown (Fargate)

| Service | CPU | Memory | Replicas | Cost/month |
|---------|-----|--------|----------|-----------|
| CX | 256 | 512MB | 2-4 avg | ~$20 |
| ApplyOn | 512 | 1024MB | 2-4 avg | ~$40 |
| Insight | 1024 | 2048MB | 1-2 avg | ~$40 |
| **Total** | | | | **~$100** |

### Recommendations for MFGFC

✅ **Use Fargate** for simplicity and security  
✅ **Enable container image scanning** in ECR  
✅ **Implement logging** to CloudWatch  
✅ **Use Secrets Manager** for sensitive data  
✅ **Configure auto-scaling** based on realistic metrics  
✅ **Implement health checks** in container definitions  
✅ **Blue/Green deployments** for zero-downtime updates  
✅ **Service-to-service authentication** (TLS, API keys)  

---

## RDS - PostgreSQL Database (Primary)

### Overview
AWS Relational Database Service (RDS) with PostgreSQL is the core data store for MFGFC, hosting all production data for Odoo, services, and applications.

### Database Configuration

| Aspect | Configuration | Reason |
|--------|---------------|--------|
| **Engine** | PostgreSQL 15.x | Latest stable, excellent performance |
| **Instance Class** | db.t3.medium to db.t3.large | Burstable for development, general purpose for prod |
| **Storage** | 500 GB - 1 TB gp3 | Covers growth + headroom |
| **IOPS** | 3000 IOPS (gp3) | Good for transactional workloads |
| **Multi-AZ** | Yes | Automatic failover to standby |
| **Backup Window** | 03:00 UTC, 30 days | Off-peak, long retention |
| **Maintenance Window** | Sunday 04:00 UTC | Off-hours |

### High Availability Setup

```
Primary Database (AZ-1)
    ↓ Synchronous replication
Standby Database (AZ-2)
    ↓ Automatic failover (<1 minute)
Read Replica (AZ-2 or 3)
    ← Asynchronous replication
```

**Multi-AZ Benefits:**
- Automatic failover if primary fails
- Data synchronized to standby (RPO = 0)
- Standby not accessible until failover
- Minimal performance impact

### Security Configuration

**Network:**
- Running in private subnet (no internet access)
- DB security group: Allow port 5432 from application layer only
- No public endpoint
- VPC endpoints for managed access

**Authentication:**
- Master password: 20+ characters, complex
- IAM database authentication (optional, recommended)
- Database users with specific roles (least privilege)

**Credentials Management:**
```
Odoo user:
  - Permissions: SELECT, INSERT, UPDATE, DELETE
  - Restricted to mfgfc_production schema
  
Backup user:
  - Permissions: pg_dump capability
  - Used for backup automation
  
Reporting user:
  - Permissions: SELECT only
  - Used by MetaBase (read-only)
```

### Encryption

**At Rest:**
- AWS KMS encryption enabled
- Customer-managed CMK (recommended for compliance)
- Automatic key rotation (annual)

**In Transit:**
- SSL/TLS required for connections
- Parameter: `rds.force_ssl = 1`
- Certificate verification enforced

**Encryption Key Management:**
- Key stored in AWS KMS
- Access controlled via IAM
- Key rotation policy: Annual

### Backup Strategy

**Automated Backups:**
- Daily snapshots during backup window
- 30-day retention (adjustable up to 35 days)
- Stored in S3 (encrypted)

**Manual Backups:**
- Before major changes (schema migrations, updates)
- Retained indefinitely until deleted

**Point-in-Time Recovery (PITR):**
- Restore to any point in time (within 30 days)
- Transaction logs preserved
- Useful for data recovery scenarios

**Cross-Region Backup:**
- Optional: Automated snapshots copied to another region
- Disaster recovery capability

### Performance Optimization

**Parameters:**
```sql
-- Connection pooling
max_connections = 200
max_prepared_transactions = 100

-- Memory
shared_buffers = 4GB (25% RAM)
effective_cache_size = 12GB (75% RAM)
work_mem = 50MB

-- Query planning
random_page_cost = 1.1 (SSD disks)
effective_io_concurrency = 200

-- Logging
log_statement = 'mod'  # Log DML statements
log_duration = on
log_min_duration_statement = 1000  # Log queries > 1s
```

**Monitoring:**
- CloudWatch metrics: CPU, memory, disk I/O, connections
- Enhanced monitoring: OS-level metrics
- Performance Insights: Identify bottlenecks
- Slow query logs: Queries exceeding threshold

### Cost Analysis

| Component | Cost | Notes |
|-----------|------|-------|
| db.t3.large instance | ~$55/month | Production instance, on-demand |
| Storage (500GB gp3) | ~$45/month | General purpose |
| Backup storage | ~$10/month | 30-day retention |
| Data transfer (inter-AZ) | ~$20/month | Multi-AZ replication |
| **Standby instance** | ~$55/month | For Multi-AZ (separate AZ) |
| **Total/month** | **~$185** | With Multi-AZ HA |

### Monitoring & Alerts

**CloudWatch Alarms:**
```
- CPU > 80% for 5 minutes
- Connections > 150
- Storage < 50 GB free
- Replication lag > 1 second
- Failed backups
```

### Recommendations for MFGFC

✅ **Enable Multi-AZ** for production HA  
✅ **Use KMS encryption** with customer-managed keys  
✅ **Implement automated backups** with 30-day retention  
✅ **Regular restore tests** (quarterly DR drills)  
✅ **Performance Insights** enabled for monitoring  
✅ **Parameter groups** for optimization  
✅ **CloudWatch alarms** for proactive monitoring  
✅ **Cross-region read replica** for disaster recovery  

---

## RDS - Read Replica

### Overview
A read-only copy of the primary RDS database used for scaling read traffic, disaster recovery, and reporting without impacting production database performance.

### Purpose in MFGFC Architecture

```
Primary RDS (AZ-1)
    ↓ Asynchronous replication (slight lag)
Read Replica (AZ-2 or different region)
    └── Used by:
        - Reporting/Analytics (MetaBase)
        - Batch jobs
        - Business Intelligence queries
        - Disaster recovery (can be promoted)
```

### Configuration

| Aspect | Specification | Reason |
|--------|---------------|--------|
| **Instance Class** | db.t3.large | Same or larger than primary |
| **Storage** | Same as primary (500GB+) | Matches primary capacity |
| **Replication Type** | Asynchronous | Faster, acceptable lag for reporting |
| **Replication Lag** | Typically <1 second | Minimal impact on queries |
| **Location** | Different AZ (or region) | Disaster recovery |
| **Backup** | Enabled | Can be restored independently |

### Replication Details

**How it Works:**
1. Primary database commits transaction
2. Transaction log sent to Read Replica
3. Read Replica applies changes asynchronously
4. Replication lag: typically <100ms in same AZ

**Lag Monitoring:**
```sql
-- On primary, check replica lag
SELECT slot_name, restart_lsn FROM pg_replication_slots;

-- On replica, check sync status
SELECT slot_name, state FROM pg_stat_replication;
```

### Use Cases in MFGFC

**MetaBase Reporting:**
- All analytics queries run against read replica
- Protects production from heavy reporting queries
- Users see slightly delayed data (acceptable for BI)

**Batch Processing:**
- Data export jobs
- ETL operations
- Complex aggregations

**Backup Source:**
- Snapshots taken from replica
- Zero impact on primary performance

**Disaster Recovery:**
- If primary fails, replica can be promoted
- Promotion: ~1 minute downtime
- Data loss: Only transactions in flight (RPO ~1 second)

### Promotion Process (Disaster Recovery)

**If primary database fails:**

1. **Detection:** Health checks fail, CloudWatch alarm triggers
2. **Manual Decision:** Team decides to promote replica
3. **Promotion Steps:**
   ```bash
   # AWS CLI
   aws rds promote-read-replica --db-instance-identifier mfgfc-replica-1
   ```
4. **Time Required:** ~1 minute
5. **Results:**
   - Replica becomes standalone primary
   - Replication stops
   - New writer endpoint available
   - Update application connection strings

### Monitoring

**CloudWatch Metrics:**
- Replication lag (ReplicaLag)
- CPU/Memory utilization
- Query performance
- Connection count

**Alerts:**
```
- Replica lag > 5 seconds → immediate alert
- CPU > 80% → investigate query load
- Storage < 50 GB free → plan capacity
```

### Cost Analysis

| Item | Cost | Notes |
|------|------|-------|
| db.t3.large replica | ~$55/month | Same cost as primary |
| Storage (500GB) | ~$45/month | Replicated from primary |
| Data transfer | ~$0 | No charge for replication |
| **Total/month** | **~$100** | Effective DR solution |

### Recommendations for MFGFC

✅ **Deploy in different AZ** (at minimum) or region (ideal)  
✅ **Use for MetaBase only** (read-only analytics)  
✅ **Monitor replication lag** closely  
✅ **Test promotion quarterly** (DR drills)  
✅ **Automated promotion scripts** (Infrastructure as Code)  
✅ **DNS failover** (Route 53 for automatic switchover)  
✅ **Consider cross-region replica** for true DR  

---

## S3 - Storage

### Overview
Amazon S3 (Simple Storage Service) is object storage for MFGFC, handling application data, backups, logs, file uploads, and archives.

### Use Cases in MFGFC

| Use Case | Bucket | Lifecycle | Encryption |
|----------|--------|-----------|-----------|
| **Application Data** | mfgfc-app-data | Retain 1 year | KMS |
| **Database Backups** | mfgfc-db-backups | Glacier after 90 days | KMS |
| **CloudTrail Logs** | mfgfc-audit-logs | Glacier after 1 year | KMS |
| **Application Logs** | mfgfc-app-logs | Delete after 30 days | KMS |
| **RDS Snapshots** | mfgfc-snapshots | Retain, manual delete | KMS |
| **User Uploads** | mfgfc-uploads | Retain with versioning | KMS |

### Bucket Configuration

**Security Settings:**

```
Bucket Policy:
- Deny all public access
- Allow only specific IAM roles
- Require HTTPS for all uploads/downloads
- Deny unencrypted uploads

Block Public Access Settings:
✅ Block public ACLs
✅ Ignore public ACLs
✅ Block public bucket policies
✅ Restrict public bucket policies
```

**Sample Bucket Policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedObjectUploads",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::mfgfc-app-data/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    },
    {
      "Sid": "AllowOdooRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789:role/mfgfc-odoo-role"
      },
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::mfgfc-app-data/*"
    }
  ]
}
```

### Encryption Configuration

**KMS Encryption:**
- Customer-managed CMK (not AWS-managed)
- Key alias: `alias/mfgfc-s3-key`
- Key rotation: Annual
- Access: Restricted to application IAM roles

**Default Encryption:**
- Algorithm: AES-256 (SSE-S3) or KMS (SSE-KMS)
- Recommended: SSE-KMS for compliance
- Applied to all new objects automatically

### Versioning & Protection

**Versioning:**
- Enabled on critical buckets (app data, backups)
- Allows recovery of deleted/modified objects
- Costs: Storage for all versions

**MFA Delete:**
- Additional layer: Requires MFA to permanently delete
- Prevents accidental data loss
- Requires root account MFA to enable

**Object Lock (Compliance):**
- Optional: Immutable objects (write-once, read-many)
- WORM (Write Once Read Many) mode
- Useful for audit logs, regulatory compliance

### Lifecycle Policies

**Example: Database Backups Bucket**

```
Rule 1: Transition to Glacier after 90 days
- Action: Move from S3 Standard to Glacier
- Cost: $0.004/GB (vs $0.023/GB in Standard)
- Retrieval time: Minutes to hours

Rule 2: Delete after 7 years
- Action: Permanently delete
- Retention: Meets compliance requirements
```

### Access Control

**IAM Roles & Policies:**

```
Odoo Role:
- Action: s3:GetObject, s3:PutObject
- Resource: arn:aws:s3:::mfgfc-app-data/*
- Condition: IP whitelist (internal only)

Backup Role:
- Action: s3:PutObject
- Resource: arn:aws:s3:::mfgfc-db-backups/*

MetaBase Role:
- Action: s3:GetObject
- Resource: arn:aws:s3:::mfgfc-app-data/reports/*
```

### Logging & Monitoring

**Access Logging:**
- S3 access logs → mfgfc-logs bucket
- Records: Requester, time, action, result
- Used to detect unauthorized access

**CloudTrail Integration:**
- Logs S3 API calls (ListBucket, GetObject, etc.)
- Retained in separate S3 bucket
- Enables audit trails for compliance

**CloudWatch Metrics:**
- Bucket size (can trigger alarms if > threshold)
- Request count (detect unusual activity)
- Data transfer (monitor costs)

### Cost Breakdown

| Component | Cost | Notes |
|-----------|------|-------|
| Storage (1 TB Standard) | ~$23/month | Application data |
| Storage (100 GB Glacier) | ~$0.40/month | Archived backups |
| PUT requests (10k/day) | ~$0.50/month | Uploads |
| GET requests (100k/day) | ~$0.40/month | Downloads |
| Data transfer out (10 GB) | ~$0.20/month | Internet egress |
| **Total/month** | **~$25-40** | Varies with usage |

### Best Practices for MFGFC

✅ **Encrypt everything** with customer-managed KMS keys  
✅ **Enable versioning** on critical buckets  
✅ **Implement lifecycle policies** for cost optimization  
✅ **Block all public access** by default  
✅ **Enable access logging** to detect breaches  
✅ **CloudTrail integration** for audit trails  
✅ **Regular access reviews** (quarterly)  
✅ **Intelligent-Tiering** for unpredictable access patterns  

---

## AWS Secrets Manager

### Overview
AWS Secrets Manager is a centralized service for storing, managing, and rotating sensitive credentials (passwords, API keys, database credentials) used by MFGFC applications.

### Secrets Stored for MFGFC

| Secret | Value | Rotation | User |
|--------|-------|----------|------|
| **mfgfc/odoo/db-password** | RDS password | 90 days | Odoo |
| **mfgfc/odoo/admin-password** | Odoo admin user | Manual | Admin |
| **mfgfc/rds/master-password** | Master DB password | 30 days | RDS |
| **mfgfc/cx/api-key** | CX service API key | 90 days | CX Service |
| **mfgfc/applyon/api-key** | ApplyOn service key | 90 days | ApplyOn Service |
| **mfgfc/bedrock/api-key** | Bedrock credentials | 180 days | Bedrock |
| **mfgfc/jwt-secret** | JWT signing key | Manual | Auth |

### Secret Storage & Encryption

**Encryption:**
- Encrypted at rest using KMS (customer-managed key)
- Encrypted in transit (TLS/SSL)
- Keys managed separately from values

**Storage:**
- Multi-AZ redundancy (high availability)
- Not logged in CloudTrail (for sensitive values)
- Access logs available separately

### Rotation Configuration

**Automatic Rotation:**

```
Secret: mfgfc/rds/master-password
- Rotation enabled: Yes
- Rotation interval: 30 days
- Rotation function: Lambda (AWS-provided or custom)
- Notification: SNS topic on rotation failure
```

**Rotation Lambda:**
- Updates RDS master password
- Tests new password works
- Fails if unable to update (triggers alert)
- Automatically rolled back if failed

**Manual Rotation:**
- For secrets without auto-rotation capability
- Use `rotate-secret` API call
- Useful for: Admin passwords, API keys, JWT secrets

### Access Control

**IAM Policy Example:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOdooToReadSecret",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789:role/mfgfc-odoo-role"
      },
      "Action": [
        "secretsmanager:GetSecretValue",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:secretsmanager:region:account:secret:mfgfc/odoo/db-password-xxxxx",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "10.0.0.0/8"
        }
      }
    }
  ]
}
```

### Integration Patterns

**Odoo Integration (EC2):**
```bash
#!/bin/bash
# In Odoo startup script

SECRET=$(aws secretsmanager get-secret-value \
  --secret-id mfgfc/odoo/db-password \
  --query SecretString \
  --output text)

export DB_PASSWORD=$SECRET

# Start Odoo
odoo --config=/etc/odoo/odoo.conf
```

**ECS Container Integration:**
```json
{
  "name": "DB_PASSWORD",
  "valueFrom": "arn:aws:secretsmanager:region:account:secret:mfgfc/odoo/db-password::password"
}
```

**Application Code (Node.js):**
```javascript
const AWS = require('aws-sdk');
const secretsManager = new AWS.SecretsManager();

async function getDatabasePassword() {
  try {
    const response = await secretsManager.getSecretValue({
      SecretId: 'mfgfc/odoo/db-password'
    }).promise();
    
    return JSON.parse(response.SecretString).password;
  } catch (error) {
    console.error('Failed to retrieve secret:', error);
    throw error;
  }
}
```

### Monitoring & Auditing

**CloudTrail Logging:**
- GetSecretValue calls logged
- User/role identity tracked
- Timestamp and IP recorded

**Alerts:**
- Rotation failures
- Unauthorized access attempts
- Secret deletion warnings

**Compliance:**
- Audit trail for regulatory requirements
- Supports: HIPAA, PCI-DSS, SOC 2

### Cost Structure

| Item | Cost | Notes |
|------|------|-------|
| Per secret (monthly) | $0.40 | First 30 days free |
| Rotation Lambda | Varies | Usually <$1/month |
| **Total/month** | **~$4-5** | For 10 secrets |

### Best Practices for MFGFC

✅ **Enable automatic rotation** for database passwords  
✅ **Use resource-based policies** for access control  
✅ **Implement least privilege** (only needed permissions)  
✅ **Encrypt with customer-managed KMS keys**  
✅ **Monitor rotation failures** with CloudWatch alarms  
✅ **Never hardcode secrets** in application code  
✅ **Regular secret audits** (quarterly access reviews)  
✅ **Immediate rotation** if compromise suspected  

---

## AWS Cognito

### Overview
AWS Cognito provides user identity and access management for MFGFC, handling authentication and authorization for both internal and external users.

### Components

**1. User Pool (Authentication)**
- Manages user identities
- Stores user attributes
- Handles password management
- Multi-factor authentication (MFA)
- Compliance: GDPR, HIPAA-ready

**2. Identity Pool (Authorization)**
- Provides temporary AWS credentials
- Enables federated access
- Used for external partners/customers

### Configuration for MFGFC

**User Pool: mfgfc-users**

```
Attributes:
- Username (required, unique)
- Email (required, verified)
- Phone (optional)
- Department
- Employee_ID
- Manager_Email

Policies:
- Password length: 12+ characters
- Require uppercase, lowercase, numbers, special chars
- Password expiry: 90 days
- History: Cannot reuse last 5 passwords
```

**User Groups:**
```
- Admins: Full system access
- Managers: Department-specific access
- Employees: Read-only to own records
- Auditors: Read-only audit logs
- Partners: Limited external access
```

### Multi-Factor Authentication (MFA)

**MFA Settings:**

| Setting | Configuration | Reason |
|---------|---------------|--------|
| **MFA Required** | Yes (for all users) | Security requirement |
| **MFA Options** | TOTP, SMS, Email | Flexibility |
| **MFA Enforcement** | At login | Prevents unauthorized access |
| **Device Tracking** | Enabled | Detect compromised devices |

**TOTP (Time-based One-Time Password):**
- Apps: Google Authenticator, Authy, Microsoft Authenticator
- More secure than SMS
- No delivery delays

**SMS MFA:**
- Fallback option
- Used for recovery
- Cost: ~$0.01 per SMS

### Authentication Flow

```
User Login Attempt
    ↓
Cognito User Pool receives credentials
    ↓
Username/password validated
    ↓
MFA challenge sent (SMS/TOTP)
    ↓
User enters MFA code
    ↓
MFA validated
    ↓
JWT tokens issued:
  - ID Token (identity claims)
  - Access Token (permissions)
  - Refresh Token (extends session)
    ↓
Application receives tokens
    ↓
ALB validates token with Cognito
    ↓
User logged in, session created
```

### Integration with Applications

**ALB + Cognito Authentication:**
```
User visits ERP site
    ↓ (HTTPS)
ALB checks for Cognito cookie
    ↓
No cookie found → Redirect to Cognito login
    ↓
User authenticates + MFA
    ↓
Cognito redirects back to ALB with auth code
    ↓
ALB exchanges code for tokens
    ↓
ALB sets Cognito cookie
    ↓
User forwards to Odoo (with valid token)
```

**Odoo Integration:**
- OAuth 2.0 connector (plugin)
- Reads ID token claims
- Auto-creates user on first login
- Maps Cognito groups to Odoo roles

### Session Management

**Token Lifetimes:**

```
ID Token: 1 hour
  - Contains user identity claims
  - Used for accessing user info

Access Token: 1 hour
  - Contains permissions
  - Used for API authorization

Refresh Token: 30 days
  - Extends ID/Access tokens
  - Used to get new tokens
  - Can be revoked
```

**Session Timeout:**
- Idle timeout: 15 minutes (after inactive period)
- Absolute timeout: 8 hours (max session duration)
- User notified before logout

### Security Features

**Password Reset:**
- User-initiated: Email verification link
- Admin-initiated: Temporary password sent
- Expiry: 24 hours

**Account Lockout:**
- Failed attempts: 5 in 15 minutes
- Lockout duration: 30 minutes
- Email notification on lockout

**Anomalous Login Detection:**
- Unusual location
- Unusual device
- Unusual time
- Action: Require additional verification

**Device Tracking:**
- Remembers trusted devices
- Optional: Skip MFA on trusted device
- Compromised device: Clear trust

### User Attributes & Custom Data

**Standard Attributes:**
```json
{
  "sub": "user-unique-id",
  "email": "user@example.com",
  "email_verified": true,
  "phone_number": "+1-555-555-0000",
  "given_name": "John",
  "family_name": "Doe",
  "updated_at": 1234567890
}
```

**Custom Attributes (MFGFC-specific):**
```json
{
  "custom:department": "Sales",
  "custom:employee_id": "EMP-12345",
  "custom:manager_email": "manager@example.com",
  "custom:cost_center": "CC-001",
  "custom:location": "New York"
}
```

### Compliance & Audit

**Compliance Certifications:**
- GDPR ready (privacy controls)
- HIPAA eligible (audit logs)
- SOC 2 compliant
- PCI-DSS ready

**Audit Logs:**
- User registration
- Sign-in activity
- MFA setup/changes
- Password changes
- Group membership changes

### Cost Structure

| Item | Cost | Notes |
|------|------|-------|
| Monthly user fee | $0.0055/user/month | First 50,000 free |
| MFA (SMS) | $0.01/SMS | Optional |
| Email sent | Free | Up to daily limit |
| **Total (1000 users)** | **~$5.50/month** | Plus MFA costs |

### Recommendations for MFGFC

✅ **Require MFA for all users**  
✅ **Use strong password policies**  
✅ **Enable anomalous login detection**  
✅ **Implement device tracking**  
✅ **Regular password expiry** (90 days)  
✅ **Session timeout** (15 min idle, 8 hr absolute)  
✅ **Custom attributes** for MFGFC-specific data  
✅ **Audit log retention** (CloudTrail integration)  

---

## MetaBase Analytics

### Overview
MetaBase is an open-source business intelligence tool that provides dashboards, reports, and data exploration for MFGFC stakeholders, connecting to the RDS read replica for analytics.

### Purpose in MFGFC

| User Type | Access | Use Case |
|-----------|--------|----------|
| **Executives** | Dashboards | KPIs, revenue, inventory status |
| **Sales Managers** | Reports, Drill-down | Pipeline, deal tracking |
| **Finance Team** | GL, AP/AR reports | Accounting, tax prep |
| **Operations** | Manufacturing metrics | Production, quality |
| **BI Analysts** | SQL queries, modeling | Custom analysis |

### Deployment Architecture

```
Private Subnet
    ├── MetaBase Application (ECS or EC2)
    ├── MetaBase Database (RDS PostgreSQL)
    └── Read Replica (for data queries)

ALB (Public)
    ↓ HTTPS 443
MetaBase (private)
    ↓
RDS Read Replica (queries)
    ↓
Data returned to dashboards
```

### Instance Configuration

**Option 1: ECS (Recommended)**
- Image: metabase/metabase (official)
- Memory: 2048 MB
- CPU: 1024 units
- Port: 3000 (internal)
- Auto-scaling: No (single instance)

**Option 2: EC2**
- Instance type: t3.large
- OS: Ubuntu 20.04
- Docker: Metabase in container
- Port: 3000 (internal)
- Monitoring: CloudWatch agent

### Database Configuration

**MetaBase Database:**
- Separate RDS instance (or shared)
- Purpose: Store MetaBase metadata (dashboards, queries)
- Size: Small (db.t3.micro)
- Backup: Daily

**Data Source (RDS Read Replica):**
- Read-only connection
- User: reporting_user (no UPDATE/DELETE)
- Connection string:
  ```
  postgresql://reporting_user:password@mfgfc-replica.xxxxx.rds.amazonaws.com:5432/mfgfc_production
  ```

### Security Configuration

**Network Security:**
- Running in private subnet
- Security group: Port 3000 from ALB only
- No direct internet access
- Bastion host for admin access

**Application Security:**
- Cognito integration for authentication
- Role-based permissions:
  ```
  Admin: Create/edit all dashboards
  Analyst: Create dashboards, query data
  Viewer: View dashboards only
  ```
- Row-level security (based on department)

**Data Security:**
- Connection to RDS encrypted (TLS)
- Credentials stored in MetaBase DB
- API keys for integrations (Bedrock, etc.)
- Audit logs: All user actions

### Dashboard Configuration

**Sample Dashboards for MFGFC:**

1. **Executive Dashboard**
   - Revenue trends (last 12 months)
   - Order count
   - Inventory value
   - Top customers
   - Refresh: Daily

2. **Sales Dashboard**
   - Pipeline by stage
   - Win/loss rate
   - Rep performance
   - Deal size distribution
   - Refresh: Daily

3. **Inventory Dashboard**
   - Stock levels by warehouse
   - Stock turns
   - Low stock alerts
   - Slow-moving items
   - Refresh: Real-time (hourly)

4. **Financial Dashboard**
   - Revenue vs budget
   - Expenses by category
   - Cash flow
   - Receivables aging
   - Refresh: Monthly

### Data Masking & Privacy

**Sensitive Field Handling:**
- Customer SSN: Masked (last 4 digits only)
- Credit card: Masked (last 4 digits only)
- Salary data: Hidden from non-HR users
- Email: Visible to authorized users only

**Row-Level Security (RLS):**
```sql
-- Sales users see only their department
WHERE department = current_user_department

-- Managers see their team
WHERE manager_id = current_user_id

-- Auditors see everything (read-only)
-- No WHERE clause
```

### Integration with AWS Bedrock

**Purpose:** AI-powered insights and natural language queries

```
User asks (natural language):
"What's our revenue trend for Q1?"
    ↓
Bedrock processes query
    ↓
Generates SQL
    ↓
Query executed on read replica
    ↓
Results displayed in MetaBase
    ↓
AI generates insights
```

### Monitoring & Alerting

**MetaBase Metrics:**
- Active dashboards (usage)
- Query execution time
- Database connection health
- Error rates

**CloudWatch Alarms:**
```
- MetaBase pod down
- Read replica lag > 5 seconds
- Slow queries (>30 seconds)
- Failed authentications
```

### Cost Analysis

| Component | Cost | Notes |
|-----------|------|-------|
| MetaBase application | ~$30/month | ECS Fargate 2GB |
| MetaBase DB | ~$20/month | t3.micro RDS |
| Data transfer | ~$5/month | Queries, exports |
| **Total/month** | **~$55** | Cost-effective BI |

### Recommendations for MFGFC

✅ **Deploy on Read Replica** (protects production)  
✅ **Implement Cognito authentication**  
✅ **Row-level security** for multi-tenant dashboards  
✅ **Data masking** for sensitive fields  
✅ **Regular backups** of MetaBase metadata  
✅ **Performance tuning** (dashboard caching)  
✅ **User training** (dashboard navigation, filtering)  
✅ **Export controls** (who can download data)  

---

## AWS Bedrock

### Overview
AWS Bedrock is a fully managed service that provides access to foundation models (large language models) from various providers, enabling MFGFC to leverage AI for analytics, insights, and automation without managing infrastructure.

### Purpose in MFGFC Architecture

```
Analytics Pipeline:
MetaBase (dashboards)
    ↓
Bedrock (AI insights)
    ├─ Natural language query processing
    ├─ Anomaly detection
    ├─ Trend analysis
    └─ Recommendations generation
```

### Available Models

**Via AWS Bedrock (Examples):**

| Model | Provider | Use Case | Cost |
|-------|----------|----------|------|
| Claude 3 Opus | Anthropic | Complex analysis, reasoning | ~$0.015/1k tokens |
| Claude 3 Sonnet | Anthropic | Balanced, fast responses | ~$0.003/1k tokens |
| Llama 2 | Meta | Text generation, classification | ~$0.0008/1k tokens |
| Titan | AWS | Embeddings for similarity search | ~$0.00013/1k tokens |

### Integration with MFGFC

**1. Natural Language Analytics:**
```
User: "Show me sales by region for Q1"
    ↓ MetaBase frontend
Bedrock processes query
    ↓ Claude generates SQL
SELECT region, SUM(amount) FROM sales 
WHERE quarter = 1 
GROUP BY region
    ↓
MetaBase executes query
    ↓
Results displayed with AI-generated insights
```

**2. Anomaly Detection:**
```
Daily job runs:
- Pulls last 30 days of data
- Sends to Bedrock for analysis
- Detects unusual patterns:
  * Sudden revenue drop
  * Unusual customer churn
  * Inventory discrepancies
- Alerts sent to relevant teams
```

**3. Predictive Analytics:**
```
Bedrock model analyzes:
- Historical sales data
- Customer behavior
- Seasonality
- External factors

Generates predictions:
- Demand forecast (next quarter)
- Customer churn risk
- Optimal inventory levels
- Pricing recommendations
```

### API Integration Pattern

**Node.js Example:**
```javascript
const AWS = require('aws-sdk');
const bedrock = new AWS.BedrockRuntime({
  region: 'us-east-1'
});

async function generateInsights(data) {
  const response = await bedrock.invokeModel({
    modelId: 'anthropic.claude-3-sonnet',
    contentType: 'application/json',
    body: JSON.stringify({
      anthropic_version: 'bedrock-2023-06-01',
      max_tokens: 1024,
      messages: [
        {
          role: 'user',
          content: `Analyze this sales data and provide insights: ${JSON.stringify(data)}`
        }
      ]
    })
  }).promise();
  
  return JSON.parse(response.body.toString());
}
```

### Security & Privacy

**Data Handling:**
- No training data sharing (Bedrock respects privacy)
- Regional processing (data stays in region)
- Audit logging (CloudTrail)
- No data retention beyond request

**Access Control:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789:role/mfgfc-bedrock-role"
      },
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": "arn:aws:bedrock:region:123456789:foundation-model/*"
    }
  ]
}
```

**Prompt Injection Protection:**
- Validate input data before sending
- Use system prompts carefully
- Limit model outputs (max tokens)
- Monitor for abuse

### Cost Structure

| Model | Input | Output | Example Cost |
|-------|-------|--------|--------------|
| Claude 3 Sonnet | $0.003/1k | $0.015/1k | ~$0.50/query |
| Llama 2 | $0.0008/1k | $0.001/1k | ~$0.05/query |
| Titan Embeddings | $0.0001/1k | N/A | ~$0.01/operation |

**MFGFC Usage Estimate:**
- 100 AI queries/day (MetaBase + analytics)
- Average 500 tokens input, 500 output
- Cost: ~$50-100/month (depending on model)

### Use Cases for MFGFC

**1. Business Intelligence:**
- Auto-generate insights from dashboards
- Answer ad-hoc questions
- Trend analysis

**2. Operational Insights:**
- Manufacturing efficiency analysis
- Quality issue root cause analysis
- Supply chain optimization

**3. Customer Analytics:**
- Churn prediction
- Lifetime value forecasting
- Recommendation engine

**4. Automation:**
- Invoice processing
- Document classification
- Email categorization

### Monitoring

**CloudWatch Metrics:**
- API call count
- Token usage
- Latency
- Error rates

**Alarms:**
```
- Invoice processing errors
- API quota exceeded
- Unusual token usage (potential abuse)
- Latency > 30 seconds
```

### Recommendations for MFGFC

✅ **Start with Claude 3 Sonnet** (balanced cost/performance)  
✅ **Implement prompt templates** (consistency, safety)  
✅ **Cache prompts** when possible (reduces cost)  
✅ **Monitor token usage** (unexpected costs)  
✅ **Audit all AI-generated content** (humans verify)  
✅ **Document guardrails** (what Bedrock can/cannot do)  
✅ **Regular cost reviews** (quarterly)  
✅ **Test models in sandbox** before production  

---

## Supporting Services

### AWS CloudWatch

**Purpose:** Monitoring, logging, and alerting for all MFGFC services

**Components:**

1. **Metrics:**
   - EC2: CPU, network, disk I/O
   - RDS: Connections, replication lag, query performance
   - ECS: CPU, memory, task count
   - ALB: Request count, latency, error rates
   - Custom metrics: Application-specific KPIs

2. **Logs:**
   - `/aws/ec2/bastion-host`: SSH activity
   - `/aws/rds/mfgfc-primary`: Database logs
   - `/aws/ecs/cx-service`: Container logs
   - `/aws/odoo/application`: Odoo logs
   - CloudTrail logs: API activity

3. **Alarms:**
   - CPU > 80% → SNS notification
   - RDS replication lag > 5s → Alert
   - Failed backups → Email
   - Security group changes → Immediate alert

4. **Dashboards:**
   - Executive overview (system health)
   - Operations dashboard (real-time metrics)
   - Security dashboard (audit logs, anomalies)

**Cost:** ~$10/month for basic monitoring

### AWS CloudTrail

**Purpose:** Audit all AWS API calls and resource changes

**Configuration:**
- Enabled: Multi-region, all trails
- Destination: S3 bucket (mfgfc-audit-logs)
- Encryption: KMS
- Retention: 2+ years
- Validation: Log integrity enabled

**Logged Events:**
- IAM changes (users, roles, policies)
- RDS modifications (password changes, backups)
- S3 bucket policy changes
- Security group changes
- Console logins

**Cost:** ~$2/month (per 100k events)

### AWS KMS (Key Management Service)

**Purpose:** Encryption key management for all sensitive data

**Keys:**
- Customer-managed CMK for S3
- Customer-managed CMK for RDS
- Customer-managed CMK for Secrets Manager
- Automatic annual rotation

**Access Control:**
- Root account can manage keys
- Service roles can use keys (not modify)
- Audit: CloudTrail logs all key usage

**Cost:** ~$1/key/month

### AWS IAM (Identity and Access Management)

**Purpose:** Centralized access control for all AWS resources

**Roles for MFGFC:**
- `mfgfc-odoo-role`: EC2 instance permissions
- `mfgfc-ecs-task-role`: ECS container permissions
- `mfgfc-backup-role`: RDS backup automation
- `mfgfc-bedrock-role`: AI model access
- `mfgfc-admin-role`: Administrative access

**Best Practices:**
- No root account usage (except key management)
- MFA for all human users
- Temporary credentials via STS
- Quarterly access reviews
- Regular role audits

**Cost:** Free (included in AWS)

### AWS Systems Manager

**Purpose:** System management, patching, and configuration

**Components:**
- **Session Manager**: Browser-based SSH (replaces Bastion)
- **Patch Manager**: Automated OS patching
- **Parameter Store**: Configuration management
- **Automation**: Infrastructure remediation

**Use Cases:**
- SSH into instances without SSH key (better audit trail)
- Automatic monthly security patches
- Configuration management (database credentials, API keys)
- Auto-remediation of security issues

**Cost:** ~$5-10/month

### AWS Config

**Purpose:** Compliance monitoring and configuration tracking

**Rules:**
```
- required-tags: All EC2 instances have cost center tag
- ec2-volume-inuse-check: No orphaned EBS volumes
- s3-bucket-public-read-prohibited: S3 buckets not public
- encrypted-volumes: All EBS volumes encrypted
- iam-password-policy: Strong password requirements
```

**Compliance Dashboard:**
- Real-time compliance status
- Configuration history
- Audit trail of changes

**Cost:** ~$2/rule/month + ~$0.001/config item

### Route 53 (DNS)

**Purpose:** Domain name resolution and health checks

**Hosted Zone: mfgfc.com**
```
mfgfc.com                    → ALB IP
erp.mfgfc.com                → ALB IP (alias)
api.mfgfc.com                → API Gateway
bi.mfgfc.com                 → MetaBase
admin-console.mfgfc.com      → Management console
```

**Health Checks:**
- ALB health (HTTP 200)
- API endpoint health
- RDS endpoint reachability
- Failover routing if primary fails

**Cost:** ~$0.50/domain/month + ~$0.50/health check/month

### AWS Certificate Manager (ACM)

**Purpose:** SSL/TLS certificate management

**Certificates:**
- mfgfc.com (wildcard: *.mfgfc.com)
- Auto-renewal (45 days before expiry)
- Multiple certificates for different domains
- Email validation

**Cost:** Free (included in AWS)

---

## Architecture Summary Table

| Service | Purpose | Cost/Month | Criticality |
|---------|---------|-----------|------------|
| VPC | Network isolation | Free | Critical |
| EC2 (Bastion) | Admin access | $5-15 | High |
| ALB | Load balancing | $20-50 | Critical |
| Odoo ERP | Core business app | $40-50 | Critical |
| ECS (CX/ApplyOn/Insight) | Microservices | $100 | High |
| RDS Primary | Database | $185 | Critical |
| RDS Replica | Read-only, DR | $100 | High |
| S3 | Storage | $25-40 | High |
| Secrets Manager | Credential mgmt | $4-5 | High |
| Cognito | Authentication | $5-10 | High |
| MetaBase | Analytics | $55 | Medium |
| Bedrock | AI insights | $50-100 | Medium |
| CloudWatch | Monitoring | $10 | High |
| CloudTrail | Audit logs | $2 | High |
| Supporting Services | KMS, IAM, Config, etc | $30-50 | High |
| **TOTAL/MONTH** | | **~$680-900** | |

---

## Deployment Checklist

- [ ] VPC and subnets configured
- [ ] Security groups defined and tested
- [ ] Bastion host deployed and hardened
- [ ] ALB created with SSL certificates
- [ ] RDS primary and replica deployed
- [ ] Odoo configured and tested
- [ ] ECS cluster and services deployed
- [ ] MetaBase configured
- [ ] Bedrock integration tested
- [ ] Secrets Manager populated
- [ ] Cognito user pool configured
- [ ] CloudWatch monitoring enabled
- [ ] CloudTrail logging enabled
- [ ] Backup and recovery tested
- [ ] Security assessments completed
- [ ] Documentation completed
- [ ] Team training completed
- [ ] Go-live readiness confirmed

---

**Document Version:** 1.0  
**Last Updated:** 2026-03-24  
**Next Review:** 2026-06-24  
**Classification:** Internal - Technical
