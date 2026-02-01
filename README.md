# Grafana One-Click Disaster Recovery

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/platform-AWS-orange.svg)
![Docker](https://img.shields.io/badge/docker-required-blue.svg)
![Status](https://img.shields.io/badge/status-production--ready-brightgreen.svg)

**Automated backup and restore solution for Grafana dashboards using Docker volumes and AWS S3**

> 🎯 This project provides a production-ready disaster recovery mechanism for self-hosted Grafana, ensuring that dashboards and configuration can be reliably recovered in case of container crashes, data loss, or service failures.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Technology Stack](#technology-stack)
- [Project Objectives](#project-objectives)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Repository Structure](#repository-structure)
- [Installation Guide](#installation-guide)
- [Configuration](#configuration)
- [Usage](#usage)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Important Implementation Notes](#important-implementation-notes)
- [Key Learnings](#key-learnings)
- [Contributors](#contributors)
- [License](#license)

---

## 🎯 Overview

This project demonstrates how to implement **automated disaster recovery for Grafana** using modern DevOps practices:

- ✅ **Docker volumes** for persistent storage management
- ✅ **AWS S3** for secure, off-site backup storage
- ✅ **IAM roles** for credential-less authentication
- ✅ **Bash automation** for backup and restore workflows
- ✅ **Production-ready** error handling and logging

The solution follows **real-world best practices** including IAM-based authentication, persistent storage handling, and automated recovery workflows suitable for production environments.

---

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Operating System** | Ubuntu 22.04 / 24.04 | Compute platform |
| **Cloud Platform** | Amazon Web Services (AWS) | Infrastructure |
| **Compute** | EC2 Instance | Virtual machine |
| **Storage** | Amazon S3 | Backup repository |
| **Authentication** | IAM Role | Secure AWS access |
| **Containerization** | Docker, Docker Compose | Container orchestration |
| **Monitoring Tools** | Grafana, Prometheus, Node Exporter | Observability stack |
| **Automation** | Bash Scripting | Backup/restore logic |

---

## 🎯 Project Objectives

This project demonstrates the following capabilities:

✅ **Persist** Grafana dashboards and configuration data across container restarts  
✅ **Automate** Grafana backup process using Docker volumes  
✅ **Store** backups securely in AWS S3 with versioning  
✅ **Restore** Grafana data quickly when recovery is required  
✅ **Avoid** hardcoded AWS credentials by leveraging IAM roles  
✅ **Demonstrate** proper handling of stateful applications in containers  

---

## 🏗️ Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                           AWS VPC                                │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │              EC2 Instance (Ubuntu 22.04)                │    │
│  │                                                          │    │
│  │  ┌──────────────┐  ┌────────────┐  ┌──────────────┐   │    │
│  │  │   Grafana    │  │ Prometheus │  │ Node Exporter│   │    │
│  │  │   :3000      │  │   :9090    │  │    :9100     │   │    │
│  │  └──────┬───────┘  └──────┬─────┘  └──────┬───────┘   │    │
│  │         │                 │                │            │    │
│  │         └─────────────────┴────────────────┘            │    │
│  │                           │                             │    │
│  │                  Docker Volumes                         │    │
│  │             /var/lib/grafana (persistent)               │    │
│  │                           │                             │    │
│  │                      ┌────▼────┐                        │    │
│  │                      │backup.sh│                        │    │
│  │                      └────┬────┘                        │    │
│  │                           │                             │    │
│  └───────────────────────────┼─────────────────────────────┘    │
│                              │                                  │
│                              ▼                                  │
│                      ┌──────────────┐                           │
│                      │  IAM Role    │                           │
│                      │ (S3 Access)  │                           │
│                      └──────┬───────┘                           │
│                             │                                   │
└─────────────────────────────┼───────────────────────────────────┘
                              │
                              ▼
                      ┌──────────────┐
                      │   AWS S3     │
                      │   Bucket     │
                      │  (Backups)   │
                      └──────────────┘
```

### Data Flow

1. **Metrics Collection**: `Node Exporter` → `Prometheus` → `Grafana`
2. **Backup Flow**: `Grafana Volume` → `backup.sh` → `S3 Bucket`
3. **Restore Flow**: `S3 Bucket` → `restore.sh` → `Grafana Volume`
4. **Recovery**: `Grafana Container` ← `Restored Volume`

---

## 📦 Prerequisites

### AWS Requirements

Before starting, ensure you have:

- [x] **AWS Account** with appropriate permissions
- [x] **S3 Bucket** created (e.g., `grafana-recovery-bucket`)
- [x] **IAM Role** with S3 read/write permissions
- [x] **EC2 Instance** with IAM role attached
- [x] **Security Group** configured with:
  - Port `3000` (Grafana web UI)
  - Port `9090` (Prometheus - optional)
  - Port `22` (SSH access)

### Required IAM Policy

Your IAM role must include the following S3 permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::grafana-recovery-bucket",
        "arn:aws:s3:::grafana-recovery-bucket/*"
      ]
    }
  ]
}
```

### System Requirements (EC2 Instance)

Your EC2 instance must have:

- **Docker** (version 20.10 or higher)
- **Docker Compose** (version 2.0 or higher)
- **Git**
- **AWS CLI v2**
- **jq** (JSON processor)
- **Minimum**: t2.medium (2 vCPU, 4 GB RAM)

---

## 📂 Repository Structure

```
Grafana-one-click-disaster-recovery-yashvi-prem/
│
├── docker-compose.yml          # Container orchestration configuration
├── prometheus.yml              # Prometheus scraping configuration
├── .env.template               # Environment variables template
├── backup.sh                   # Backup automation script
├── restore.sh                  # Restore automation script
├── README.md                   # This documentation
└── .gitignore                  # Git exclusions
```

---

## 🚀 Installation Guide

### Step 1: Launch EC2 Instance

```bash
# Launch Ubuntu EC2 instance with IAM role attached
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.medium \
  --key-name your-key-pair \
  --security-group-ids sg-xxxxxxxxx \
  --iam-instance-profile Name=GrafanaS3AccessRole \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Grafana-DR}]'
```

### Step 2: Connect to EC2 Instance

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

### Step 3: Install Required Software

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install Docker
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Install AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install -y unzip
unzip awscliv2.zip
sudo ./aws/install

# Install jq for JSON processing
sudo apt install -y jq

# Logout and login again to apply docker group
exit
```

### Step 4: Clone Repository

```bash
# SSH back into the instance
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>

# Clone this repository
cd /opt
sudo git clone https://github.com/yashvi-itara/Grafana-one-click-disaster-recovery-yashvi-prem.git grafana-dr
sudo chown -R ubuntu:ubuntu /opt/grafana-dr
cd /opt/grafana-dr
```

### Step 5: Configure Prometheus Permissions

⚠️ **CRITICAL STEP** - Prometheus runs as UID 65534 (nobody) and requires specific permissions:

```bash
# Create Prometheus data directory
sudo mkdir -p /opt/grafana-dr/prometheus-data

# Set ownership to UID 65534
sudo chown -R 65534:65534 /opt/grafana-dr/prometheus-data

# Verify permissions (should show 'nobody nogroup')
ls -la /opt/grafana-dr/prometheus-data
```

**Why this is required**: Prometheus container runs as non-root user (UID 65534). Without proper ownership, the container will fail to start with permission errors.

---

## ⚙️ Configuration

### Step 1: Create Environment File

```bash
# Copy the template
cp .env.template .env

# Edit with your values
nano .env
```

### Step 2: Configure Environment Variables

```bash
# AWS Configuration
AWS_DEFAULT_REGION=us-east-1
S3_BUCKET_NAME=grafana-recovery-bucket

# Grafana Configuration
GRAFANA_URL=http://localhost:3000
GRAFANA_USER=admin
GRAFANA_PASSWORD=admin

# Project Paths
PROJECT_DIR=/opt/grafana-dr
BACKUP_DIR=/opt/grafana-dr/backups
```

⚠️ **Important**: Change the S3 bucket name to match your bucket. All other values can remain as defaults for initial testing.

### Step 3: Make Scripts Executable

```bash
chmod +x backup.sh restore.sh
```

### Step 4: Start Docker Services

```bash
# Start all containers in detached mode
docker-compose up -d

# Verify all containers are running
docker-compose ps
```

**Expected output:**
```
NAME            STATUS          PORTS
grafana         Up              0.0.0.0:3000->3000/tcp
prometheus      Up              0.0.0.0:9090->9090/tcp
node-exporter   Up              0.0.0.0:9100->9100/tcp
```

### Step 5: Access Grafana

1. Open browser: `http://<EC2-PUBLIC-IP>:3000`
2. Login with default credentials: `admin` / `admin`
3. Change password when prompted (or skip)

### Step 6: Add Prometheus Data Source

1. Navigate to **Configuration** → **Data Sources**
2. Click **Add data source**
3. Select **Prometheus**
4. Set URL: `http://prometheus:9090`
5. Click **Save & Test**

### Step 7: Import Sample Dashboard

1. Navigate to **Dashboards** → **Import**
2. Enter dashboard ID: `1860` (Node Exporter Full)
3. Select **Prometheus** as data source
4. Click **Import**

Now you have a working Grafana instance with metrics - ready for backup!

---

## 📖 Usage

### Creating a Backup

```bash
# Navigate to project directory
cd /opt/grafana-dr

# Run backup script
./backup.sh
```

**What happens during backup:**
1. Script verifies AWS IAM role access
2. Connects to Grafana API
3. Exports all dashboards as JSON files
4. Exports all datasources as JSON files
5. Creates timestamped backup directory
6. Uploads everything to S3 bucket
7. Displays backup report

**Expected output:**
```
==========================================
    GRAFANA BACKUP SCRIPT
==========================================
Started: 2026-02-01 14:30:00

[INFO] Checking prerequisites...
[SUCCESS] All prerequisites met
[INFO] Creating backup directory: /opt/grafana-dr/backups/backup-2026-02-01_14-30-00
[INFO] Backing up dashboards...
[SUCCESS] Backed up 3 dashboard(s)
[INFO] Backing up datasources...
[SUCCESS] Backed up 2 datasource(s)
[INFO] Creating backup metadata...
[INFO] Uploading to S3: s3://grafana-recovery-bucket/backup-2026-02-01_14-30-00/
[SUCCESS] Upload complete

==========================================
       BACKUP REPORT
==========================================
Backup Name:     backup-2026-02-01_14-30-00
Timestamp:       2026-02-01_14-30-00
S3 Location:     s3://grafana-recovery-bucket/backup-2026-02-01_14-30-00/

Dashboards:      3
Datasources:     2

Status:          ✅ SUCCESS
==========================================

[SUCCESS] Backup completed successfully!
```

### Restoring from Backup

```bash
# Restore latest backup
./restore.sh

# OR restore specific backup by name
./restore.sh backup-2026-02-01_14-30-00
```

**What happens during restore:**
1. Script finds latest (or specified) backup in S3
2. Downloads backup to local directory
3. Stops Grafana container
4. Removes old container and volume
5. Creates fresh Grafana container
6. Waits for Grafana to be ready
7. Restores datasources via API
8. Restores dashboards via API
9. Verifies restoration success

**Expected output:**
```
==========================================
    GRAFANA RESTORE SCRIPT
==========================================
Started: 2026-02-01 15:00:00

[INFO] Finding latest backup in S3...
[SUCCESS] Latest backup: backup-2026-02-01_14-30-00
[INFO] Restoring backup: backup-2026-02-01_14-30-00
[INFO] Downloading backup: backup-2026-02-01_14-30-00
[SUCCESS] Downloaded to: /opt/grafana-dr/backups/backup-2026-02-01_14-30-00

[WARNING] This will restart Grafana container
Continue? (y/N): y

[INFO] Restarting Grafana container...
[SUCCESS] Grafana restarted
[INFO] Waiting for Grafana to be ready...
..........
[SUCCESS] Grafana is ready (45s)
[INFO] Restoring datasources...
[SUCCESS] Restored 2/2 datasource(s)
[INFO] Restoring dashboards...
[SUCCESS] Restored 3/3 dashboard(s)
[INFO] Verifying restore...

Verification:
  Dashboards:   3
  Datasources:  2

[SUCCESS] Restore verified

==========================================
Status: ✅ RESTORE COMPLETE
Access: http://localhost:3000
Login:  admin / admin
==========================================

[SUCCESS] Restore completed successfully!
```

### Automating Backups with Cron (Optional)

```bash
# Edit crontab
crontab -e

# Add daily backup at 2:00 AM
0 2 * * * /opt/grafana-dr/backup.sh >> /var/log/grafana-backup.log 2>&1

# Add weekly cleanup (keep last 30 backups)
0 3 * * 0 aws s3 ls s3://grafana-recovery-bucket/ | head -n -30 | awk '{print $2}' | xargs -I {} aws s3 rm s3://grafana-recovery-bucket/{} --recursive
```

---

## ✅ Verification Steps

### 1. Verify AWS IAM Role Access

```bash
# Check IAM role is properly attached
aws sts get-caller-identity
```

**Expected output:**
```json
{
    "UserId": "AIDAI...",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/GrafanaS3Role/i-xxxxx"
}
```

### 2. Verify S3 Bucket Access

```bash
# List S3 bucket contents
aws s3 ls s3://grafana-recovery-bucket/
```

**Expected output:**
```
                           PRE backup-2026-02-01_14-30-00/
                           PRE backup-2026-02-01_18-00-00/
```

### 3. Verify Grafana API Access

```bash
# Check Grafana health endpoint
curl -s http://localhost:3000/api/health | jq
```

**Expected output:**
```json
{
  "commit": "abc123def",
  "database": "ok",
  "version": "10.0.0"
}
```

### 4. Verify Docker Volumes

```bash
# List Docker volumes
docker volume ls | grep grafana

# Inspect Grafana volume
docker volume inspect grafana-dr_grafana-data
```

### 5. Verify Backup Contents

```bash
# Download and inspect a backup
aws s3 sync s3://grafana-recovery-bucket/backup-latest/ /tmp/test-backup/

# Check contents
ls -la /tmp/test-backup/
# Should show: dashboards/, datasources/, metadata.json
```

---

## 🔧 Troubleshooting

### Issue 1: Prometheus Container Fails to Start

**Symptoms:**
```
Error response from daemon: permission denied
```

**Root Cause**: Prometheus data directory has incorrect permissions.

**Solution:**
```bash
sudo chown -R 65534:65534 /opt/grafana-dr/prometheus-data
docker-compose restart prometheus
```

---

### Issue 2: Backup Script Reports "No Dashboards Found"

**Symptoms:**
```
[WARNING] No dashboards found
[SUCCESS] Backed up 0 dashboard(s)
```

**Root Cause**: Grafana has no dashboards to backup.

**Solution:**
```bash
# Import a sample dashboard first
# Go to Grafana UI → Dashboards → Import → Dashboard ID: 1860

# Then run backup again
./backup.sh
```

---

### Issue 3: S3 Upload Fails with "Access Denied"

**Symptoms:**
```
[ERROR] Failed to upload to S3
An error occurred (AccessDenied) when calling the PutObject operation
```

**Root Cause**: IAM role lacks S3 permissions or bucket name is wrong.

**Solution:**
```bash
# Verify IAM role
aws sts get-caller-identity

# Test S3 access
aws s3 ls s3://grafana-recovery-bucket/

# Check bucket name in .env file
cat .env | grep S3_BUCKET_NAME

# Verify IAM policy includes PutObject permission
```

---

### Issue 4: Restore Fails - "Volume Not Found"

**Symptoms:**
```
[ERROR] Restore failed - volume not found
```

**Root Cause**: Volume name mismatch between backup and docker-compose.

**Solution:**
```bash
# Check current volume names
docker-compose config | grep volumes

# Volume names must match exactly in:
# - docker-compose.yml (volumes section)
# - restore.sh (volume references)

# Standardize to: grafana-dr_grafana-data
```

---

### Issue 5: Grafana Shows Empty After Restore

**Symptoms**: Grafana starts successfully but no dashboards are visible.

**Root Cause**: Restore happened after Grafana started, creating empty database.

**Solution:**
```bash
# ALWAYS restore BEFORE starting Grafana
# Correct order:
docker-compose stop grafana
./restore.sh
docker-compose start grafana

# Verify data exists
docker exec grafana ls -la /var/lib/grafana/
```

---

## ⚠️ Important Implementation Notes

### 1. Docker Volume Name Consistency

**Issue**: Docker Compose auto-generates volume names with project prefix.

**Example**:
- Project directory: `/opt/grafana-dr`
- Volume name becomes: `grafana-dr_grafana-data`

**Critical Requirement**: Volume names must match exactly between:
- `docker-compose.yml`
- `backup.sh`
- `restore.sh`

**Best Practice**: Explicitly name volumes in docker-compose.yml:
```yaml
volumes:
  grafana-data:
    name: grafana-dr_grafana-data
```

---

### 2. Restore Must Happen Before Grafana Starts

**⚠️ CRITICAL**: The restore process must complete BEFORE Grafana container starts.

**Why**: When Grafana starts with an empty volume, it initializes a new SQLite database. Once initialized, you cannot restore over it.

**Correct Order**:
```bash
1. Stop Grafana container
2. Remove Grafana container and volume
3. Run restore script
4. Start Grafana container (restore script does this)
```

**Incorrect Order** (will fail):
```bash
1. Start Grafana container  ❌
2. Try to restore           ❌ (too late - database already initialized)
```

---

### 3. UI Visibility ≠ Data Persistence

**Lesson Learned**: Just because a dashboard appears in Grafana UI doesn't mean it's persisted to disk.

**Why This Matters**: During testing, dashboards may appear in UI but not survive container restart.

**How to Verify Properly**:
```bash
# Don't trust the UI alone - verify at database level
docker exec grafana sqlite3 /var/lib/grafana/grafana.db \
  "SELECT COUNT(*) FROM dashboard;"

# Should return number greater than 0
```

---

### 4. IAM Role Authentication - No Credentials Needed

**Security Best Practice**: This project uses IAM roles exclusively - no AWS credentials are stored anywhere.

**How It Works**:
1. IAM role is attached to EC2 instance
2. AWS CLI automatically uses instance role
3. No access keys needed in code or environment

**Verification**:
```bash
# This works without configuring AWS credentials
aws s3 ls s3://grafana-recovery-bucket/

# Because IAM role provides temporary credentials automatically
```

---

### 5. Prometheus UID 65534 Permission Requirement

**Technical Detail**: Prometheus container runs as non-root user with UID 65534 (nobody).

**Why This Matters**: If data directory is owned by root (UID 0), Prometheus cannot write and crashes.

**Solution**: Always set ownership to 65534 before starting Prometheus:
```bash
sudo chown -R 65534:65534 /opt/grafana-dr/prometheus-data
```

---

## 📚 Key Learnings

### Technical Insights Gained

1. **Stateful Applications in Docker Require Careful Volume Management**
   - Volumes persist independently of containers
   - Volume naming must be explicit and consistent
   - Data lifecycle is separate from container lifecycle

2. **Docker Compose Auto-Generated Volume Names**
   - Format: `{project-dir-name}_{volume-name}`
   - Can cause restore failures if not handled properly
   - Solution: Explicitly name volumes

3. **Container Permission Issues Are Common**
   - Non-root containers need proper file ownership
   - UID/GID must match between host and container
   - Especially critical for monitoring tools (Prometheus, Grafana)

4. **Backup/Restore Order Is Critical**
   - Restore must happen before application initialization
   - Starting app first creates empty state
   - Can't restore over initialized database

5. **Data Layer Verification Is Essential**
   - UI doesn't reflect true persistence state
   - Always verify at database/filesystem level
   - SQLite queries reveal actual data state

### Production Best Practices Learned

✅ **Use IAM roles instead of hardcoded credentials**  
✅ **Enable S3 versioning for backup history**  
✅ **Test restore procedures regularly (don't wait for disaster)**  
✅ **Monitor backup success/failure with logging**  
✅ **Document volume naming conventions in team docs**  
✅ **Automate backups but verify manually periodically**  
✅ **Keep restoration documentation up-to-date**  

---

## 👥 Contributors

This project was developed by:

- **Premkumar K Patel** - [@yashvi-itara](https://github.com/yashvi-itara)
- **Yashvi D Patel** - [@yashvi-itara](https://github.com/yashvi-itara)

### Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🔗 Additional Resources

### Documentation
- [Grafana Official Documentation](https://grafana.com/docs/)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)
- [AWS IAM Roles Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [Prometheus Documentation](https://prometheus.io/docs/)

### Tutorials
- [Grafana Dashboard Best Practices](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/)
- [Docker Volume Management](https://docs.docker.com/storage/volumes/)
- [AWS CLI Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)

---

## 📞 Support

For issues, questions, or suggestions:

1. **Check existing documentation** in this README
2. **Review troubleshooting section** above
3. **Open an issue** in this repository with:
   - Detailed description of the problem
   - Steps to reproduce
   - Expected vs actual behavior
   - Relevant log outputs

---

## 🙏 Acknowledgments

- Grafana Labs for the excellent monitoring platform
- Docker team for containerization technology
- Prometheus community for metrics collection
- AWS for reliable cloud infrastructure
- Open source community for tools and inspiration

---

**⭐ If you found this project helpful, please consider giving it a star!**

---

**Built with ❤️ for production-grade disaster recovery**

*Repository: [yashvi-itara/Grafana-one-click-disaster-recovery-yashvi-prem](https://github.com/yashvi-itara/Grafana-one-click-disaster-recovery-yashvi-prem)*

*Last updated: February 2026*
