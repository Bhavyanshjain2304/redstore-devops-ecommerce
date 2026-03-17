# System Architecture

## Overview

This document describes the complete architecture of the RedStore DevOps pipeline, from development to production deployment and monitoring.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         DEVELOPER                                │
│                                                                   │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐  │
│  │   HTML/CSS   │      │  Terraform   │      │   Ansible    │  │
│  │  JavaScript  │      │    Files     │      │  Playbooks   │  │
│  └──────────────┘      └──────────────┘      └──────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                      CONTAINERIZATION                            │
│                                                                   │
│                      ┌──────────────┐                            │
│                      │    Docker    │                            │
│                      │   Container  │                            │
│                      └──────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                   INFRASTRUCTURE (AWS)                           │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Terraform Provisions                   │  │
│  │                                                            │  │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐ │  │
│  │  │   EC2       │  │   Security   │  │   SSH Key       │ │  │
│  │  │  Instance   │  │    Group     │  │    Pair         │ │  │
│  │  │  (t2.micro) │  │  (Firewall)  │  │                 │ │  │
│  │  └─────────────┘  └──────────────┘  └─────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT (Ansible)                          │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                  Ansible Configures                       │  │
│  │                                                            │  │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐ │  │
│  │  │   Nginx     │  │   Website    │  │   Firewall      │ │  │
│  │  │   Server    │  │    Files     │  │    (UFW)        │ │  │
│  │  └─────────────┘  └──────────────┘  └─────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MONITORING (Nagios)                           │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Nagios Monitors                         │  │
│  │                                                            │  │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐ │  │
│  │  │    HTTP     │  │     SSH      │  │   Response      │ │  │
│  │  │   Service   │  │  Connection  │  │     Time        │ │  │
│  │  └─────────────┘  └──────────────┘  └─────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
                        ┌──────────────┐
                        │   END USER   │
                        │   (Browser)  │
                        └──────────────┘
```

## Component Details

### 1. Development Layer

**Frontend Application**
- HTML5 for structure
- CSS3 for styling (responsive design)
- JavaScript for interactivity
- Font Awesome for icons

**Infrastructure Code**
- Terraform files (.tf) define AWS resources
- Variables for configuration
- Outputs for resource information

**Configuration Code**
- Ansible playbooks (.yml) define deployment steps
- Templates for server configuration
- Inventory for server management

### 2. Containerization Layer

**Docker Container**
```
┌─────────────────────────┐
│   Nginx Alpine Image    │
│                          │
│  ┌────────────────────┐ │
│  │  Website Files     │ │
│  │  - HTML            │ │
│  │  - CSS             │ │
│  │  - Images          │ │
│  └────────────────────┘ │
│                          │
│  Port 80 Exposed        │
└─────────────────────────┘
```

### 3. Infrastructure Layer (AWS)

**EC2 Instance**
- Type: t2.micro (Free Tier eligible)
- OS: Ubuntu
- Region: us-east-2
- Storage: 20GB gp3

**Security Group (Firewall)**
```
Inbound Rules:
├── Port 22  (SSH)    ← Management access
├── Port 80  (HTTP)   ← Web traffic
└── Port 443 (HTTPS)  ← Secure web traffic

Outbound Rules:
└── All traffic allowed
```

**SSH Key Pair**
- Public key stored in AWS
- Private key kept secure locally
- Used for Ansible connection

### 4. Deployment Layer

**Ansible Workflow**
```
1. Connect to EC2 via SSH
2. Update system packages
3. Install Nginx web server
4. Create website directory
5. Copy website files
6. Configure Nginx
7. Set file permissions
8. Configure firewall (UFW)
9. Start/restart services
10. Verify deployment
```

**Nginx Configuration**
```
┌─────────────────────────┐
│   Nginx Web Server      │
│                          │
│  Listen: Port 80        │
│  Root: /var/www/ecom    │
│  Index: index.html      │
│                          │
│  Serves:                │
│  - HTML pages           │
│  - CSS files            │
│  - Images               │
│  - Static assets        │
└─────────────────────────┘
```

### 5. Monitoring Layer

**Nagios Checks**
```
┌─────────────────────────────────────┐
│         Nagios Monitoring           │
├─────────────────────────────────────┤
│                                     │
│  HTTP Service Check                 │
│  ├── Interval: 5 minutes            │
│  ├── Timeout: 10 seconds            │
│  └── Alert: If down                 │
│                                     │
│  SSH Service Check                  │
│  ├── Interval: 5 minutes            │
│  ├── Timeout: 10 seconds            │
│  └── Alert: If unreachable          │
│                                     │
│  Response Time Check                │
│  ├── Warning: > 2 seconds           │
│  ├── Critical: > 5 seconds          │
│  └── Alert: If threshold exceeded   │
│                                     │
│  Content Verification               │
│  ├── Check: "Redstore" text present │
│  ├── Interval: 10 minutes           │
│  └── Alert: If content missing      │
│                                     │
└─────────────────────────────────────┘
```

## Data Flow

### Deployment Flow
```
1. Developer writes code
   ↓
2. Terraform provisions AWS infrastructure
   ↓
3. EC2 instance created with security groups
   ↓
4. Ansible connects via SSH
   ↓
5. Ansible installs and configures Nginx
   ↓
6. Website files copied to server
   ↓
7. Nginx serves website on port 80
   ↓
8. Nagios begins monitoring
   ↓
9. Users access website via browser
```

### User Request Flow
```
User Browser
    ↓
Internet
    ↓
AWS Security Group (Firewall)
    ↓
EC2 Instance
    ↓
UFW Firewall
    ↓
Nginx Web Server
    ↓
Website Files
    ↓
Response sent back to user
```

### Monitoring Flow
```
Nagios Server
    ↓
Check HTTP (every 5 min)
    ↓
EC2 Instance responds
    ↓
Nagios logs result
    ↓
If issue detected → Alert sent
```

## Network Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    AWS Cloud (us-east-2)                 │
│                                                           │
│  ┌────────────────────────────────────────────────────┐ │
│  │              Default VPC                            │ │
│  │                                                      │ │
│  │  ┌────────────────────────────────────────────┐   │ │
│  │  │         Public Subnet                       │   │ │
│  │  │                                              │   │ │
│  │  │  ┌──────────────────────────────────────┐  │   │ │
│  │  │  │   EC2 Instance (t2.micro)            │  │   │ │
│  │  │  │                                        │  │   │ │
│  │  │  │   Public IP: X.X.X.X                 │  │   │ │
│  │  │  │   Private IP: 10.0.X.X               │  │   │ │
│  │  │  │                                        │  │   │ │
│  │  │  │   ┌──────────────────────────────┐   │  │   │ │
│  │  │  │   │   Nginx (Port 80)            │   │  │   │ │
│  │  │  │   │   Website Files              │   │  │   │ │
│  │  │  │   └──────────────────────────────┘   │  │   │ │
│  │  │  └──────────────────────────────────────┘  │   │ │
│  │  │                                              │   │ │
│  │  └────────────────────────────────────────────┘   │ │
│  │                                                      │ │
│  │  Security Group: ecommerce-website-sg               │ │
│  │  ├── Inbound: 22, 80, 443                          │ │
│  │  └── Outbound: All                                  │ │
│  │                                                      │ │
│  └────────────────────────────────────────────────────┘ │
│                                                           │
└─────────────────────────────────────────────────────────┘
                         ▲
                         │
                    Internet Gateway
                         │
                         ▼
                   ┌──────────┐
                   │  Users   │
                   └──────────┘
```

## Technology Stack

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Flexbox, Grid, Animations
- **JavaScript**: DOM manipulation, event handling
- **Font Awesome**: Icon library

### Backend/Server
- **Nginx**: High-performance web server
- **Ubuntu**: Linux operating system
- **UFW**: Uncomplicated Firewall

### DevOps Tools
- **Docker**: Container platform
- **Terraform**: Infrastructure as Code
- **Ansible**: Configuration management
- **Nagios**: Monitoring and alerting

### Cloud Platform
- **AWS EC2**: Virtual servers
- **AWS Security Groups**: Network firewall
- **AWS Key Pairs**: SSH authentication

## Security Architecture

```
┌─────────────────────────────────────────┐
│         Security Layers                  │
├─────────────────────────────────────────┤
│                                          │
│  1. AWS Security Group                  │
│     ├── Port filtering                  │
│     ├── IP-based rules                  │
│     └── Stateful firewall               │
│                                          │
│  2. UFW Firewall (Host-level)          │
│     ├── Additional port control         │
│     ├── Rate limiting                   │
│     └── Logging                         │
│                                          │
│  3. SSH Key Authentication             │
│     ├── No password login               │
│     ├── Public/private key pair         │
│     └── Secure access only              │
│                                          │
│  4. File Permissions                    │
│     ├── www-data user/group             │
│     ├── 644 for files                   │
│     └── 755 for directories             │
│                                          │
│  5. Nginx Configuration                 │
│     ├── No directory listing            │
│     ├── Limited request size            │
│     └── Timeout settings                │
│                                          │
└─────────────────────────────────────────┘
```

## Deployment Pipeline

```
┌──────────────┐
│   Step 1     │  Developer runs: terraform init
│   Terraform  │                  terraform apply
│   Init       │  
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Step 2     │  Terraform provisions:
│   Provision  │  - EC2 instance
│   AWS        │  - Security group
└──────┬───────┘  - SSH key pair
       │
       ▼
┌──────────────┐
│   Step 3     │  Get EC2 public IP
│   Get IP     │  Update inventory file
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Step 4     │  Developer runs:
│   Ansible    │  ansible-playbook deploy.yml
│   Deploy     │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Step 5     │  Ansible:
│   Configure  │  - Installs packages
│   Server     │  - Copies files
└──────┬───────┘  - Configures Nginx
       │
       ▼
┌──────────────┐
│   Step 6     │  Website live at:
│   Live       │  http://EC2_PUBLIC_IP
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Step 7     │  Nagios monitors:
│   Monitor    │  - HTTP service
│              │  - Response time
└──────────────┘  - Content
```

## Scalability Considerations

### Current Architecture
- Single EC2 instance
- Single availability zone
- Manual scaling

### Production Improvements
```
┌─────────────────────────────────────────┐
│      Production Architecture             │
├─────────────────────────────────────────┤
│                                          │
│  ┌────────────────────────────────┐    │
│  │   Route 53 (DNS)               │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│  ┌────────────▼───────────────────┐    │
│  │   CloudFront (CDN)             │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│  ┌────────────▼───────────────────┐    │
│  │   Application Load Balancer    │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│       ┌───────┴───────┐                │
│       │               │                 │
│  ┌────▼────┐    ┌────▼────┐           │
│  │  EC2-1  │    │  EC2-2  │           │
│  │  (AZ-A) │    │  (AZ-B) │           │
│  └────┬────┘    └────┬────┘           │
│       │               │                 │
│       └───────┬───────┘                │
│               │                         │
│  ┌────────────▼───────────────────┐    │
│  │   RDS Database (Multi-AZ)      │    │
│  └────────────────────────────────┘    │
│                                          │
└─────────────────────────────────────────┘
```

## Cost Breakdown

### Current Setup (AWS Free Tier)
```
EC2 t2.micro:     $0/month (first 12 months)
Data Transfer:    $0/month (1GB free)
EBS Storage:      $0/month (30GB free)
───────────────────────────────────────
Total:            $0/month (Free Tier)
```

### After Free Tier
```
EC2 t2.micro:     ~$8.50/month
Data Transfer:    ~$0.09/GB
EBS Storage:      ~$2/month (20GB)
───────────────────────────────────────
Total:            ~$10-15/month
```

## Performance Metrics

### Expected Performance
- **Page Load Time**: < 2 seconds
- **Server Response**: < 500ms
- **Uptime**: 99.9% (with monitoring)
- **Concurrent Users**: ~100 (single instance)

### Monitoring Thresholds
- **Warning**: Response time > 2 seconds
- **Critical**: Response time > 5 seconds
- **Alert**: Service down for > 5 minutes

---

This architecture demonstrates a production-ready DevOps pipeline with proper separation of concerns, security best practices, and monitoring capabilities.
