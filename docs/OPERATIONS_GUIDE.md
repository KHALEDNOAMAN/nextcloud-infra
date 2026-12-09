# Nextcloud Infrastructure - Operations Guide

## Architecture
```
Reverse Proxy --> Nextcloud AIO Container --> Data & DB Volumes
                        |
                Automated Backups --> Offsite / USB Storage
```

## Quick Deployment
```bash
git clone https://github.com/Alessandro624/nextcloud-infra.git
cd nextcloud-infra
docker compose up -d
```

## Maintenance Checklist
| Task | Frequency | Purpose |
|------|-----------|---------|
| Container Updates | Weekly | Security patches |
| Backup Verification | Monthly | Ensure restore works |
| Disk Usage Audit | Monthly | Prevent volume overflow |