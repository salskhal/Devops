# Level 1: Foundation & Core Tools
**Duration**: Months 1-2  
**Difficulty**: Beginner  
**Prerequisites**: Basic computer literacy

## 🎯 Learning Objectives

By the end of Level 1, you will:
- Master Linux system administration fundamentals
- Implement version control workflows with Git
- Containerize applications using Docker
- Build basic CI/CD pipelines
- Understand infrastructure basics
- Deploy applications to cloud platforms

## 📚 Core Technologies

- **Linux**: Ubuntu/CentOS, Shell scripting, System administration
- **Git**: Version control, Branching strategies, Collaboration workflows
- **Docker**: Containerization, Image building, Container orchestration basics
- **CI/CD**: Jenkins/GitHub Actions, Pipeline basics, Automated testing
- **Cloud**: AWS/Azure basics, Virtual machines, Basic networking
- **Monitoring**: Basic logging, System metrics, Health checks

---

## 🛠️ Project 1: Linux System Administration Lab

**Duration**: Week 1-2  
**Objective**: Master Linux fundamentals through hands-on system administration

### Project Overview
Set up and manage a multi-server Linux environment with user management, security hardening, and automated maintenance tasks.

### Hands-on Tasks

#### Task 1.1: Server Setup & Configuration
```bash
# Set up 3 Ubuntu servers (use VirtualBox/VMware)
# Server roles: Web server, Database server, Monitoring server

# Configure hostname and network settings
sudo hostnamectl set-hostname web-server-01
sudo systemctl restart systemd-hostnamed

# Set up SSH key-based authentication
ssh-keygen -t rsa -b 4096 -C "devops@company.com"
ssh-copy-id user@server-ip
```

#### Task 1.2: User Management & Security
```bash
# Create user groups and manage permissions
sudo groupadd developers
sudo groupadd sysadmins
sudo useradd -m -g developers -s /bin/bash john
sudo usermod -aG sudo alice

# Configure sudo access with NOPASSWD for specific commands
echo "developers ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx" | sudo tee /etc/sudoers.d/developers

# Set up firewall rules
sudo ufw enable
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

#### Task 1.3: System Monitoring & Automation
```bash
# Create system monitoring script
cat > system_monitor.sh << 'EOF'
#!/bin/bash
# System monitoring script

LOG_FILE="/var/log/system_monitor.log"
DATE=$(date '+%Y-%m-%d %H:%M:%S')

# Check disk usage
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 80 ]; then
    echo "$DATE - WARNING: Disk usage is ${DISK_USAGE}%" >> $LOG_FILE
fi

# Check memory usage
MEM_USAGE=$(free | grep Mem | awk '{printf("%.2f", $3/$2 * 100.0)}')
if (( $(echo "$MEM_USAGE > 80" | bc -l) )); then
    echo "$DATE - WARNING: Memory usage is ${MEM_USAGE}%" >> $LOG_FILE
fi

# Check running services
systemctl is-active --quiet nginx || echo "$DATE - ERROR: Nginx is not running" >> $LOG_FILE
EOF

chmod +x system_monitor.sh

# Set up cron job for automated monitoring
echo "*/5 * * * * /home/user/system_monitor.sh" | crontab -
```

### Assessment Criteria
- [ ] Successfully configure 3 Linux servers with different roles
- [ ] Implement proper user management and security policies
- [ ] Create automated monitoring and alerting system
- [ ] Document all configurations and procedures
- [ ] Demonstrate troubleshooting skills for common issues

### Deliverables
- Server configuration documentation
- User management procedures
- Monitoring scripts and logs
- Security hardening checklist

---

## 🛠️ Project 2: Git Workflow Mastery

**Duration**: Week 2-3  
**Objective**: Implement professional Git workflows for team collaboration

### Project Overview
Create a complete Git workflow system with branching strategies, code review processes, and automated quality checks.

### Hands-on Tasks

#### Task 2.1: Repository Setup & Branching Strategy
```bash
# Initialize repository with proper structure
git init devops-project
cd devops-project

# Create initial project structure
mkdir -p {src,tests,docs,scripts,configs}
echo "# DevOps Project" > README.md
echo "node_modules/" > .gitignore

# Set up Git flow branching model
git checkout -b develop
git checkout -b feature/user-authentication
git checkout -b hotfix/security-patch

# Configure Git hooks for quality control
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
# Pre-commit hook for code quality

# Check for TODO comments
if git diff --cached | grep -i "TODO\|FIXME"; then
    echo "Error: TODO/FIXME comments found. Please resolve before committing."
    exit 1
fi

# Run linting (example for shell scripts)
for file in $(git diff --cached --name-only | grep '\.sh$'); do
    shellcheck "$file" || exit 1
done

echo "Pre-commit checks passed!"
EOF

chmod +x .git/hooks/pre-commit
```

#### Task 2.2: Collaborative Workflow Implementation
```bash
# Create feature branch workflow
git checkout develop
git checkout -b feature/docker-integration

# Make changes and commit with conventional commits
echo "FROM nginx:alpine" > Dockerfile
git add Dockerfile
git commit -m "feat: add Docker configuration for web server

- Add Dockerfile with nginx base image
- Configure for production deployment
- Include health check endpoint"

# Create pull request template
mkdir .github
cat > .github/pull_request_template.md << 'EOF'
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
EOF
```

#### Task 2.3: Advanced Git Operations
```bash
# Interactive rebase for clean history
git rebase -i HEAD~3

# Cherry-pick specific commits
git cherry-pick abc123def

# Create and apply patches
git format-patch -1 HEAD
git apply 0001-feature-patch.patch

# Set up Git aliases for productivity
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual '!gitk'

# Configure Git for team collaboration
git config --global user.name "Your Name"
git config --global user.email "your.email@company.com"
git config --global core.editor "vim"
git config --global merge.tool "vimdiff"
```

### Assessment Criteria
- [ ] Implement Git flow branching strategy correctly
- [ ] Create meaningful commit messages following conventions
- [ ] Set up automated quality checks with Git hooks
- [ ] Demonstrate conflict resolution skills
- [ ] Create comprehensive documentation for Git workflows

### Deliverables
- Git repository with complete branching strategy
- Git hooks for automated quality control
- Team collaboration guidelines
- Conflict resolution procedures

---

## 🛠️ Project 3: Docker Containerization Workshop

**Duration**: Week 3-4  
**Objective**: Master Docker containerization for application deployment

### Project Overview
Containerize a multi-tier web application with proper optimization, security, and orchestration using Docker Compose.

### Hands-on Tasks

#### Task 3.1: Application Containerization
```dockerfile
# Frontend Dockerfile (React application)
FROM node:16-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
```

```dockerfile
# Backend Dockerfile (Node.js API)
FROM node:16-alpine

# Create non-root user for security
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# Copy application code
COPY --chown=nodejs:nodejs . .

USER nodejs

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

CMD ["node", "server.js"]
```

#### Task 3.2: Multi-Container Orchestration
```yaml
# docker-compose.yml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
    depends_on:
      - backend
    networks:
      - app-network
    restart: unless-stopped

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=database
      - DB_PORT=5432
      - DB_NAME=appdb
      - DB_USER=appuser
      - DB_PASS=securepassword
    depends_on:
      database:
        condition: service_healthy
    networks:
      - app-network
    restart: unless-stopped
    volumes:
      - ./logs:/app/logs

  database:
    image: postgres:13-alpine
    environment:
      - POSTGRES_DB=appdb
      - POSTGRES_USER=appuser
      - POSTGRES_PASSWORD=securepassword
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 30s
      timeout: 10s
      retries: 3

  redis:
    image: redis:6-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - app-network
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

#### Task 3.3: Docker Security & Optimization
```bash
# Create .dockerignore for optimization
cat > .dockerignore << 'EOF'
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.nyc_output
coverage
.nyc_output
.coverage
.coverage.*
EOF

# Security scanning with Trivy
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  -v $HOME/Library/Caches:/root/.cache/ aquasec/trivy:latest \
  image myapp:latest

# Image optimization techniques
docker build --no-cache -t myapp:optimized .
docker images | grep myapp

# Container resource limits
docker run -d --name myapp \
  --memory="512m" \
  --cpus="1.0" \
  --restart=unless-stopped \
  myapp:latest

# Docker system cleanup
docker system prune -a
docker volume prune
```

### Assessment Criteria
- [ ] Create optimized, multi-stage Docker builds
- [ ] Implement proper security practices in containers
- [ ] Set up multi-container application with Docker Compose
- [ ] Configure health checks and monitoring
- [ ] Demonstrate container troubleshooting skills

### Deliverables
- Dockerized multi-tier application
- Docker Compose orchestration files
- Security scanning reports
- Container optimization documentation

---

## 🛠️ Project 4: CI/CD Pipeline Foundation

**Duration**: Week 4-5  
**Objective**: Build automated CI/CD pipelines for continuous integration and deployment

### Project Overview
Create a complete CI/CD pipeline using GitHub Actions that includes testing, security scanning, building, and deployment automation.

### Hands-on Tasks

#### Task 4.1: GitHub Actions CI Pipeline
```yaml
# .github/workflows/ci.yml
name: Continuous Integration

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [14.x, 16.x, 18.x]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linting
      run: npm run lint
    
    - name: Run unit tests
      run: npm test -- --coverage
    
    - name: Upload coverage reports
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage/lcov.info
        flags: unittests
        name: codecov-umbrella

  security:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Run security audit
      run: npm audit --audit-level high
    
    - name: Run Snyk security scan
      uses: snyk/actions/node@master
      env:
        SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

  build:
    needs: [test, security]
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Login to DockerHub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKERHUB_USERNAME }}
        password: ${{ secrets.DOCKERHUB_TOKEN }}
    
    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: |
          myapp:latest
          myapp:${{ github.sha }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
```

#### Task 4.2: Deployment Pipeline
```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [ main ]
  workflow_run:
    workflows: ["Continuous Integration"]
    types:
      - completed

jobs:
  deploy:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    
    environment:
      name: production
      url: https://myapp.example.com
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Deploy to staging
      run: |
        echo "Deploying to staging environment..."
        # Add staging deployment commands
    
    - name: Run integration tests
      run: |
        echo "Running integration tests..."
        # Add integration test commands
    
    - name: Deploy to production
      if: success()
      run: |
        echo "Deploying to production..."
        # Add production deployment commands
    
    - name: Notify team
      if: always()
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        channel: '#deployments'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

#### Task 4.3: Jenkins Pipeline (Alternative)
```groovy
// Jenkinsfile
pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'your-registry.com'
        IMAGE_NAME = 'myapp'
        KUBECONFIG = credentials('kubeconfig')
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'npm ci'
                        sh 'npm test -- --coverage'
                        publishHTML([
                            allowMissing: false,
                            alwaysLinkToLastBuild: true,
                            keepAll: true,
                            reportDir: 'coverage',
                            reportFiles: 'index.html',
                            reportName: 'Coverage Report'
                        ])
                    }
                }
                
                stage('Security Scan') {
                    steps {
                        sh 'npm audit --audit-level high'
                        sh 'docker run --rm -v $(pwd):/app securecodewarrior/docker-security-scan /app'
                    }
                }
            }
        }
        
        stage('Build') {
            steps {
                script {
                    def image = docker.build("${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}")
                    docker.withRegistry("https://${DOCKER_REGISTRY}", 'docker-registry-credentials') {
                        image.push()
                        image.push('latest')
                    }
                }
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh '''
                    kubectl set image deployment/myapp \
                        myapp=${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
                    kubectl rollout status deployment/myapp
                '''
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
        success {
            slackSend(
                channel: '#deployments',
                color: 'good',
                message: "✅ Pipeline succeeded for ${env.JOB_NAME} - ${env.BUILD_NUMBER}"
            )
        }
        failure {
            slackSend(
                channel: '#deployments',
                color: 'danger',
                message: "❌ Pipeline failed for ${env.JOB_NAME} - ${env.BUILD_NUMBER}"
            )
        }
    }
}
```

### Assessment Criteria
- [ ] Create comprehensive CI pipeline with testing and security scanning
- [ ] Implement automated deployment with proper staging
- [ ] Set up monitoring and notification systems
- [ ] Configure pipeline security and secrets management
- [ ] Demonstrate rollback and recovery procedures

### Deliverables
- Complete CI/CD pipeline configuration
- Automated testing and security scanning setup
- Deployment automation scripts
- Pipeline monitoring and alerting system

---

## 🛠️ Project 5: Cloud Infrastructure Basics

**Duration**: Week 5-6  
**Objective**: Deploy and manage infrastructure on cloud platforms

### Project Overview
Set up a scalable cloud infrastructure using Infrastructure as Code principles with Terraform and cloud-native services.

### Hands-on Tasks

#### Task 5.1: AWS Infrastructure Setup
```hcl
# main.tf - Terraform configuration
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  
  backend "s3" {
    bucket = "myapp-terraform-state"
    key    = "infrastructure/terraform.tfstate"
    region = "us-west-2"
  }
}

provider "aws" {
  region = var.aws_region
}

# VPC and Networking
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name        = "myapp-vpc"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {
  count = 2
  
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.${count.index + 1}.0/24"
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
  
  tags = {
    Name = "myapp-public-subnet-${count.index + 1}"
    Type = "Public"
  }
}

resource "aws_subnet" "private" {
  count = 2
  
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 10}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  tags = {
    Name = "myapp-private-subnet-${count.index + 1}"
    Type = "Private"
  }
}

# Internet Gateway and NAT Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "myapp-igw"
  }
}

resource "aws_eip" "nat" {
  count  = 2
  domain = "vpc"
  
  tags = {
    Name = "myapp-nat-eip-${count.index + 1}"
  }
}

resource "aws_nat_gateway" "main" {
  count = 2
  
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  
  tags = {
    Name = "myapp-nat-gateway-${count.index + 1}"
  }
}

# Application Load Balancer
resource "aws_lb" "main" {
  name               = "myapp-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id
  
  enable_deletion_protection = false
  
  tags = {
    Name = "myapp-alb"
  }
}

# ECS Cluster
resource "aws_ecs_cluster" "main" {
  name = "myapp-cluster"
  
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
  
  tags = {
    Name = "myapp-ecs-cluster"
  }
}
```

#### Task 5.2: Container Orchestration with ECS
```hcl
# ecs.tf
resource "aws_ecs_task_definition" "app" {
  family                   = "myapp"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.ecs_execution_role.arn
  task_role_arn           = aws_iam_role.ecs_task_role.arn
  
  container_definitions = jsonencode([
    {
      name  = "myapp"
      image = "${aws_ecr_repository.app.repository_url}:latest"
      
      portMappings = [
        {
          containerPort = 3000
          protocol      = "tcp"
        }
      ]
      
      environment = [
        {
          name  = "NODE_ENV"
          value = "production"
        },
        {
          name  = "DB_HOST"
          value = aws_rds_cluster.main.endpoint
        }
      ]
      
      secrets = [
        {
          name      = "DB_PASSWORD"
          valueFrom = aws_ssm_parameter.db_password.arn
        }
      ]
      
      logConfiguration = {
        logDriver = "awslogs"
        options = {
          awslogs-group         = aws_cloudwatch_log_group.app.name
          awslogs-region        = var.aws_region
          awslogs-stream-prefix = "ecs"
        }
      }
      
      healthCheck = {
        command     = ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"]
        interval    = 30
        timeout     = 5
        retries     = 3
        startPeriod = 60
      }
    }
  ])
  
  tags = {
    Name = "myapp-task-definition"
  }
}

resource "aws_ecs_service" "app" {
  name            = "myapp-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 2
  launch_type     = "FARGATE"
  
  network_configuration {
    security_groups  = [aws_security_group.ecs_tasks.id]
    subnets          = aws_subnet.private[*].id
    assign_public_ip = false
  }
  
  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = "myapp"
    container_port   = 3000
  }
  
  depends_on = [aws_lb_listener.app]
  
  tags = {
    Name = "myapp-ecs-service"
  }
}
```

#### Task 5.3: Database and Monitoring Setup
```hcl
# rds.tf
resource "aws_rds_cluster" "main" {
  cluster_identifier      = "myapp-cluster"
  engine                 = "aurora-postgresql"
  engine_version         = "13.7"
  database_name          = "myapp"
  master_username        = "dbadmin"
  master_password        = random_password.db_password.result
  backup_retention_period = 7
  preferred_backup_window = "07:00-09:00"
  
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  skip_final_snapshot = true
  
  tags = {
    Name = "myapp-rds-cluster"
  }
}

# monitoring.tf
resource "aws_cloudwatch_dashboard" "main" {
  dashboard_name = "myapp-dashboard"
  
  dashboard_body = jsonencode({
    widgets = [
      {
        type   = "metric"
        x      = 0
        y      = 0
        width  = 12
        height = 6
        
        properties = {
          metrics = [
            ["AWS/ECS", "CPUUtilization", "ServiceName", aws_ecs_service.app.name],
            [".", "MemoryUtilization", ".", "."]
          ]
          view    = "timeSeries"
          stacked = false
          region  = var.aws_region
          title   = "ECS Service Metrics"
          period  = 300
        }
      }
    ]
  })
}

resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "myapp-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace           = "AWS/ECS"
  period              = "300"
  statistic           = "Average"
  threshold           = "80"
  alarm_description   = "This metric monitors ECS CPU utilization"
  
  dimensions = {
    ServiceName = aws_ecs_service.app.name
    ClusterName = aws_ecs_cluster.main.name
  }
  
  alarm_actions = [aws_sns_topic.alerts.arn]
}
```

### Assessment Criteria
- [ ] Deploy scalable infrastructure using Infrastructure as Code
- [ ] Implement proper security groups and network segmentation
- [ ] Set up container orchestration with auto-scaling
- [ ] Configure monitoring and alerting systems
- [ ] Demonstrate cost optimization techniques

### Deliverables
- Complete Terraform infrastructure code
- Container orchestration configuration
- Monitoring and alerting setup
- Cost optimization report

---

## 🛠️ Project 6: Monitoring & Observability Foundation

**Duration**: Week 6-8  
**Objective**: Implement comprehensive monitoring, logging, and observability solutions

### Project Overview
Build a complete observability stack with metrics collection, log aggregation, distributed tracing, and alerting for your applications.

### Hands-on Tasks

#### Task 6.1: Prometheus & Grafana Setup
```yaml
# docker-compose.monitoring.yml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    networks:
      - monitoring

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:rw
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    networks:
      - monitoring

volumes:
  prometheus_data:
  grafana_data:

networks:
  monitoring:
    driver: bridge
```

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'myapp'
    static_configs:
      - targets: ['myapp:3000']
    metrics_path: '/metrics'
    scrape_interval: 5s
```

#### Task 6.2: ELK Stack for Log Management
```yaml
# docker-compose.elk.yml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.5.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
    networks:
      - elk

  logstash:
    image: docker.elastic.co/logstash/logstash:8.5.0
    container_name: logstash
    ports:
      - "5044:5044"
      - "9600:9600"
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
      - ./logstash/config:/usr/share/logstash/config
    depends_on:
      - elasticsearch
    networks:
      - elk

  kibana:
    image: docker.elastic.co/kibana/kibana:8.5.0
    container_name: kibana
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch
    networks:
      - elk

  filebeat:
    image: docker.elastic.co/beats/filebeat:8.5.0
    container_name: filebeat
    user: root
    volumes:
      - ./filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    depends_on:
      - logstash
    networks:
      - elk

volumes:
  elasticsearch_data:

networks:
  elk:
    driver: bridge
```

```yaml
# filebeat/filebeat.yml
filebeat.inputs:
- type: container
  paths:
    - '/var/lib/docker/containers/*/*.log'
  processors:
  - add_docker_metadata:
      host: "unix:///var/run/docker.sock"

output.logstash:
  hosts: ["logstash:5044"]

logging.level: info
logging.to_files: true
logging.files:
  path: /var/log/filebeat
  name: filebeat
  keepfiles: 7
  permissions: 0644
```

#### Task 6.3: Application Instrumentation
```javascript
// app.js - Node.js application with monitoring
const express = require('express');
const prometheus = require('prom-client');
const winston = require('winston');
const { createProxyMiddleware } = require('http-proxy-middleware');

const app = express();

// Prometheus metrics setup
const collectDefaultMetrics = prometheus.collectDefaultMetrics;
collectDefaultMetrics({ timeout: 5000 });

const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.1, 0.3, 0.5, 0.7, 1, 3, 5, 7, 10]
});

const httpRequestTotal = new prometheus.Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status_code']
});

// Winston logger setup
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'myapp' },
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' }),
    new winston.transports.Console({
      format: winston.format.simple()
    })
  ]
});

// Middleware for metrics collection
app.use((req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    const route = req.route ? req.route.path : req.path;
    
    httpRequestDuration
      .labels(req.method, route, res.statusCode)
      .observe(duration);
    
    httpRequestTotal
      .labels(req.method, route, res.statusCode)
      .inc();
    
    logger.info('HTTP Request', {
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      duration: duration,
      userAgent: req.get('User-Agent'),
      ip: req.ip
    });
  });
  
  next();
});

// Health check endpoint
app.get('/health', (req, res) => {
  res.status(200).json({
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime()
  });
});

// Metrics endpoint for Prometheus
app.get('/metrics', (req, res) => {
  res.set('Content-Type', prometheus.register.contentType);
  res.end(prometheus.register.metrics());
});

// Error handling middleware
app.use((error, req, res, next) => {
  logger.error('Unhandled error', {
    error: error.message,
    stack: error.stack,
    url: req.url,
    method: req.method
  });
  
  res.status(500).json({
    error: 'Internal server error',
    timestamp: new Date().toISOString()
  });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  logger.info(`Server started on port ${PORT}`);
});
```

#### Task 6.4: Alerting Configuration
```yaml
# alert_rules.yml
groups:
- name: myapp_alerts
  rules:
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage detected"
      description: "CPU usage is above 80% for more than 5 minutes"

  - alert: HighMemoryUsage
    expr: (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100 > 85
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High memory usage detected"
      description: "Memory usage is above 85% for more than 5 minutes"

  - alert: ApplicationDown
    expr: up{job="myapp"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "Application is down"
      description: "MyApp instance {{ $labels.instance }} is down"

  - alert: HighErrorRate
    expr: rate(http_requests_total{status_code=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100 > 5
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
      description: "Error rate is above 5% for more than 5 minutes"
```

### Assessment Criteria
- [ ] Set up comprehensive monitoring stack with Prometheus and Grafana
- [ ] Implement centralized logging with ELK stack
- [ ] Create meaningful dashboards and visualizations
- [ ] Configure intelligent alerting rules
- [ ] Instrument applications for observability

### Deliverables
- Complete monitoring and observability stack
- Custom Grafana dashboards
- Log aggregation and analysis setup
- Alerting and notification system
- Application instrumentation code

---

## 🎯 Level 1 Assessment & Portfolio

### Final Project: Complete DevOps Environment
Combine all Level 1 skills to create a production-ready environment:

1. **Infrastructure**: Multi-server Linux environment with proper security
2. **Version Control**: Git workflow with automated quality checks
3. **Containerization**: Dockerized multi-tier application
4. **CI/CD**: Automated pipeline with testing and deployment
5. **Cloud Deployment**: Scalable cloud infrastructure
6. **Monitoring**: Complete observability stack

### Portfolio Requirements
- [ ] Document all projects with clear explanations
- [ ] Create architecture diagrams for each solution
- [ ] Include troubleshooting guides and lessons learned
- [ ] Demonstrate security best practices throughout
- [ ] Show cost optimization considerations

### Skills Validation
By completing Level 1, you should be able to:
- ✅ Manage Linux systems and automate administrative tasks
- ✅ Implement professional Git workflows for team collaboration
- ✅ Containerize applications with Docker and Docker Compose
- ✅ Build and maintain CI/CD pipelines
- ✅ Deploy and manage cloud infrastructure
- ✅ Set up monitoring and observability solutions

**Ready for Level 2?** You now have the foundation to tackle intermediate automation and orchestration challenges!

---

*Next: [Level 2 - Intermediate Automation & Orchestration](./level-2-automation.md)*