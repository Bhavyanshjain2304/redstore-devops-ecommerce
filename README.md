# RedStore | E-commerce Website with Full DevOps Pipeline

A modern e-commerce website for sports shoes and accessories, featuring a complete DevOps automation pipeline with Infrastructure as Code, Configuration Management, and Monitoring.

![Project Type](https://img.shields.io/badge/Project-DevOps%20Portfolio-blue)
![Tech Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS-orange)
![Infrastructure](https://img.shields.io/badge/IaC-Terraform-purple)
![Deployment](https://img.shields.io/badge/Config-Ansible-red)
![Monitoring](https://img.shields.io/badge/Monitor-Nagios-green)

## 🎯 Project Overview

This project demonstrates a complete DevOps workflow from development to production deployment and monitoring. It showcases skills in:

- **Frontend Development**: Responsive e-commerce website
- **Containerization**: Docker & Docker Compose
- **Infrastructure as Code**: Terraform for AWS provisioning
- **Configuration Management**: Ansible for automated deployment
- **Monitoring & Alerting**: Nagios for system health checks

## 🚀 Quick Start

### Option 1: Run Locally (No Setup Required)

Simply open `index.html` in your browser:

```bash
# Windows
start index.html

# Mac/Linux
open index.html
```

### Option 2: Docker (Recommended)

```bash
docker-compose up -d
```

Access at: `http://localhost:3000`

### Option 3: Python HTTP Server

```bash
python -m http.server 8000
```

Access at: `http://localhost:8000`

## 📁 Project Structure

```
redstore/
├── index.html              # Home page
├── products.html           # Products catalog
├── cart.html              # Shopping cart
├── account.html           # User account
├── style.css              # Styles
├── images/                # Product images
│
├── Dockerfile             # Container configuration
├── docker-compose.yml     # Docker orchestration
│
├── terraform/             # Infrastructure as Code
│   ├── main.tf           # AWS EC2 configuration
│   ├── variables.tf      # Input variables
│   ├── outputs.tf        # Output values
│   └── terraform.tfvars  # Variable values
│
├── ansible/              # Configuration Management
│   ├── playbooks/
│   │   └── deploy.yml    # Deployment automation
│   ├── templates/
│   │   └── nginx.conf.j2 # Nginx configuration
│   ├── inventory/
│   │   └── hosts         # Server inventory
│   └── ansible.cfg       # Ansible settings
│
└── nagios/               # Monitoring
    ├── redstore-monitoring.cfg  # Service checks
    ├── ec2-monitoring.cfg       # EC2 monitoring
    └── commands.cfg             # Custom commands
```

## 🛠️ Technologies Used

### Frontend
- HTML5, CSS3, JavaScript
- Font Awesome Icons
- Responsive Design

### DevOps Stack
- **Docker**: Application containerization
- **Terraform**: AWS infrastructure provisioning
- **Ansible**: Automated deployment and configuration
- **Nagios**: System and service monitoring
- **AWS EC2**: Cloud hosting
- **Nginx**: Web server

## 📋 Features

### Website Features
- ✅ Responsive design for all devices
- ✅ Product catalog with ratings
- ✅ Shopping cart functionality
- ✅ User authentication pages
- ✅ Modern UI with smooth animations

### DevOps Features
- ✅ One-command Docker deployment
- ✅ Automated AWS infrastructure provisioning
- ✅ Zero-touch deployment with Ansible
- ✅ Real-time monitoring with Nagios
- ✅ Security group configuration
- ✅ Firewall automation

## 🔧 Full DevOps Pipeline Setup

### Prerequisites

- AWS Account with credentials
- Terraform installed
- Ansible installed (WSL/Linux)
- Nagios installed (optional)
- SSH key pair generated

### Step 1: Provision Infrastructure

```bash
cd terraform
terraform init
terraform apply
```

Note the EC2 public IP from the output.

### Step 2: Deploy Website

```bash
# Update ansible/inventory/hosts with your EC2 IP
ansible-playbook -i ansible/inventory/hosts ansible/playbooks/deploy.yml
```

### Step 3: Setup Monitoring

```bash
# Update nagios/redstore-monitoring.cfg with your EC2 IP
sudo cp nagios/redstore-monitoring.cfg /etc/nagios4/conf.d/
sudo systemctl restart nagios4
```

### Step 4: Access Your Website

Visit: `http://YOUR_EC2_IP`

## 📊 Monitoring

Nagios monitors:
- HTTP service availability
- SSH connectivity
- Website response time
- Content verification
- Server health

Access Nagios dashboard: `http://localhost/nagios4`

## 🧹 Cleanup

To avoid AWS charges:

```bash
cd terraform
terraform destroy
```

## 📸 Screenshots

The website includes:
- Home page with featured products
- Product catalog with filtering
- Shopping cart interface
- User account management
- Responsive mobile design

## 🎓 Skills Demonstrated

This project showcases:

1. **Frontend Development**: Clean, responsive HTML/CSS/JS
2. **Containerization**: Docker best practices
3. **Infrastructure as Code**: Terraform for AWS
4. **Configuration Management**: Ansible automation
5. **Monitoring**: Nagios setup and configuration
6. **Cloud Computing**: AWS EC2 deployment
7. **Security**: Firewall rules, security groups
8. **Documentation**: Clear setup guides

## 📝 Documentation

- [Setup Guide](SETUP_GUIDE.md) - Complete setup instructions
- [Docker Setup](DOCKER_SETUP.md) - Docker-specific guide
- [Setup Instructions](SETUP_INSTRUCTIONS.md) - Quick reference

## ⚠️ Important Notes

- Never commit AWS credentials to Git
- Always run `terraform destroy` after testing
- Use AWS Free Tier (t2.micro) to minimize costs
- Keep SSH keys secure and never commit them

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

This is a portfolio project, but suggestions are welcome! Feel free to open an issue or submit a pull request.

## 👤 Author

**Your Name**

- GitHub: [Bhavyansh Jain](https://github.com/Bhavyanshjain2304)
- LinkedIn: [Bhavyansh Jain](www.linkedin.com/in/bhavyanshjain)

## 🌟 Acknowledgments

- Website design inspired by modern e-commerce platforms
- DevOps pipeline follows industry best practices
- Built as a learning project to demonstrate full-stack DevOps skills

---

**⭐ If you find this project helpful, please give it a star!**
