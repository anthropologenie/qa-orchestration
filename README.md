# 🔄 QA Orchestration - The Nervous System

**Digital Earth Layer**: Mantle (Workflow Automation)  
**Purpose**: Automate the complete client journey from booking to delivery  
**Philosophy**: Sovereign workflows - transparent, auditable, export-ready

---

## What This Repository Does

qa-orchestration is the **automation hub** that connects all layers of the Seed to Tree stack:

```
Cal.com Booking → n8n Workflows → Sacred QA Studio → Client Deliverables
     ↓               ↓                  ↓                    ↓
  Webhook      Orchestration       Tests Execute       Reports Generated
```

**Key Responsibilities**:
- Process Cal.com booking webhooks
- Manage client intake workflows
- Trigger audit execution (sacred-qa-studio API)
- Generate and deliver reports
- Maintain activity logs (transparency)
- Create sovereignty export packages

---

## 🏗️ Architecture

### Docker Stack Components

```yaml
Services:
  n8n:           Workflow automation engine
  postgres:      Workflow state & execution history
  redis:         Queue management & caching

Ports:
  5678:          n8n web interface
  5432:          PostgreSQL (for backups/inspection)
  6379:          Redis (for monitoring)
```

### Workflow Pipeline

```
Workflow 01: Booking → Intake
  ├─ Receives Cal.com webhook
  ├─ Creates client record in Supabase
  ├─ Initializes folder structure
  ├─ Sends welcome email
  └─ Logs activity

Workflow 02: Intake → Audit
  ├─ Receives completed intake form
  ├─ Calls sacred-qa-studio API
  ├─ Updates client status
  └─ Logs audit initiation

Workflow 03: Audit → Report
  ├─ Fetches audit results
  ├─ Generates PDF reports
  ├─ Creates export package (ZIP)
  ├─ Sends completion email
  └─ Logs delivery
```

---

## 🚀 Quick Start

### 1. Prerequisites

```bash
# Verify installations
docker --version  # 20+
node --version    # 18+
git --version     # 2.30+

# Create Supabase project
# Visit: https://supabase.com
# Note: Project URL and API keys
```

### 2. Clone & Configure

```bash
cd ~/projects/qa-orchestration

# Copy environment template
cp .env.example .env

# Edit with your credentials
nano .env
```

**Required .env values**:
- `SUPABASE_URL` - Your Supabase project URL
- `SUPABASE_KEY` - Anon key from Supabase
- `CALCOM_WEBHOOK_SECRET` - From Cal.com webhook settings
- `N8N_BASIC_AUTH_PASSWORD` - Choose a secure password
- `POSTGRES_PASSWORD` - Choose a secure password
- `REDIS_PASSWORD` - Choose a secure password

### 3. Launch Stack

```bash
# Start all services
docker-compose up -d

# Verify running
docker-compose ps

# Check logs
docker-compose logs -f n8n
```

### 4. Access n8n

Visit: **http://localhost:5678**

Login with credentials from `.env`:
- Username: From `N8N_BASIC_AUTH_USER`
- Password: From `N8N_BASIC_AUTH_PASSWORD`

### 5. Import Workflows

In n8n UI:
1. Click "Workflows" → "Import from File"
2. Upload each workflow:
   - `workflows/01_booking_to_intake.json`
   - `workflows/02_intake_to_audit.json`
   - `workflows/03_audit_to_report.json`
3. Activate each workflow

### 6. Configure Supabase Credentials

In n8n:
1. Go to "Credentials" → "Create New"
2. Choose "Supabase API"
3. Add:
   - Host: Your `SUPABASE_URL`
   - Service Role Secret: Your `SUPABASE_KEY`

---

## 🛡️ Sovereignty Features

### Complete Transparency

**Activity Logging**: Every action logged to `activity_logs` table in Supabase
- Client can review all actions
- Timestamp precision
- IP address tracking (where applicable)
- Full audit trail

**Workflow Visibility**: All workflow definitions stored as JSON
- Version controlled in Git
- Clients can review logic
- No black-box automation

### Data Ownership

**Client-Controlled Storage**:
- All client data in THEIR Supabase project
- We have read-only access via API key
- They can revoke access anytime
- No data stored in our infrastructure

**Folder Structure**:
```
marketing-qa-audits/clients/{client-name}/
├── intake/           - Form submissions
├── audit-prep/       - Pre-audit artifacts
├── reports/          - Generated reports
├── exports/          - Complete export packages
└── sovereignty/      - Data manifest, activity logs
```

### Export Capabilities

**One-Click Export**: Workflow 03 creates complete ZIP:
- All reports (PDF)
- Raw audit data (JSON, CSV)
- Playwright test scripts
- Screenshots and videos
- Activity logs
- Migration guide

**Export Contents**:
```
complete-audit-export.zip
├── reports/
│   ├── executive-summary.pdf
│   ├── detailed-findings.pdf
│   └── agq-scorecard.pdf
├── raw-data/
│   ├── audit-results.json
│   ├── test-logs.csv
│   └── performance-metrics.json
├── test-scripts/
│   └── playwright-tests/
│       ├── critical-paths.spec.js
│       ├── accessibility.spec.js
│       └── config.json
├── media/
│   ├── screenshots.zip
│   └── videos.zip (if recorded)
├── sovereignty/
│   ├── data-manifest.json
│   ├── activity-log-full.csv
│   └── MIGRATION_GUIDE.md
└── README.md
```

---

## 📊 Workflow Details

### Workflow 01: Booking → Intake

**Trigger**: Cal.com webhook on `booking.created`

**Steps**:
1. Verify webhook signature
2. Extract client data
3. Generate unique `client_id`
4. Create record in Supabase `clients` table
5. Initialize folder structure
6. Send welcome email with intake form link
7. Log activity

**Output**: Client ready to complete intake

### Workflow 02: Intake → Audit

**Trigger**: Intake form submission webhook

**Steps**:
1. Parse form data
2. Build audit configuration
3. Call `sacred-qa-studio` API: `POST /api/audit`
4. Update client status to `audit_in_progress`
5. Log audit initiation

**Output**: Audit executing in sacred-qa-studio

### Workflow 03: Audit → Report

**Trigger**: sacred-qa-studio webhook on audit completion

**Steps**:
1. Fetch full audit results via API
2. Generate reports (call Python script)
3. Create export package (ZIP)
4. Update client status to `completed`
5. Send completion email with dashboard link
6. Log delivery

**Output**: Client can access report and export

---

## 🔧 Operations

### Daily Monitoring

```bash
# Check all services healthy
docker-compose ps

# Review workflow executions
# Visit n8n: http://localhost:5678 → "Executions"

# Check for failed workflows
docker-compose logs n8n | grep ERROR

# Monitor database size
docker exec seed-to-tree-postgres psql -U n8n_user -d n8n_workflows -c "SELECT pg_size_pretty(pg_database_size('n8n_workflows'));"
```

### Backup Strategy

**Daily Backups** (automated via cron):
```bash
#!/bin/bash
# backup.sh

DATE=$(date +%Y-%m-%d)

# Backup PostgreSQL
docker exec seed-to-tree-postgres pg_dump -U n8n_user n8n_workflows > backups/postgres_$DATE.sql

# Backup workflows
cp -r workflows/ backups/workflows_$DATE/

# Backup .env (encrypted)
gpg --encrypt --recipient your@email.com .env > backups/env_$DATE.gpg

echo "Backup complete: $DATE"
```

**Run daily**:
```bash
# Add to crontab
0 2 * * * /home/user/projects/qa-orchestration/backup.sh
```

### Scaling Considerations

**When to scale**:
- Processing > 10 audits/day
- Workflow execution queue building up
- Response time > 30 seconds

**How to scale**:
1. Uncomment `n8n-worker` service in `docker-compose.yml`
2. Increase worker replicas:
   ```bash
   docker-compose up -d --scale n8n-worker=3
   ```
3. Monitor with `docker-compose logs -f n8n-worker`

---

## 🐛 Troubleshooting

### Issue: Containers won't start

```bash
# Check port conflicts
sudo lsof -i :5678  # n8n
sudo lsof -i :5432  # postgres
sudo lsof -i :6379  # redis

# Kill conflicting processes or change ports
# Edit docker-compose.yml ports section
```

### Issue: n8n workflows not triggering

```bash
# Test webhook manually
curl -X POST http://localhost:5678/webhook/test \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}'

# Check n8n logs
docker-compose logs n8n | grep webhook

# Verify workflow is active in n8n UI
```

### Issue: Supabase connection failing

```bash
# Test connection
curl $SUPABASE_URL/rest/v1/ \
  -H "apikey: $SUPABASE_KEY"

# Check credentials in .env
echo $SUPABASE_URL
echo $SUPABASE_KEY

# Verify in n8n credentials
```

### Issue: Email not sending

```bash
# Test SMTP connection
curl --url 'smtp://smtp.gmail.com:587' \
  --mail-from $SMTP_USER \
  --mail-rcpt test@example.com \
  --user "$SMTP_USER:$SMTP_PASSWORD"

# Check n8n email node configuration
```

---

## 🔒 Security Best Practices

### Environment Variables

```bash
# Secure .env file
chmod 600 .env

# Never commit to Git
echo ".env" >> .gitignore

# Use strong passwords (20+ characters)
# Rotate every 90 days
```

### Webhook Security

```bash
# Always verify webhook signatures
# In workflow: Check CALCOM_WEBHOOK_SECRET

# Use HTTPS in production
# Set N8N_PROTOCOL=https in .env
```

### Database Access

```bash
# Limit PostgreSQL external access
# In docker-compose.yml, comment out:
# ports:
#   - "5432:5432"

# Only expose locally
ports:
  - "127.0.0.1:5432:5432"
```

---

## 📈 Monitoring & Metrics

### Key Metrics to Track

1. **Workflow Execution Time**:
   - Booking → Intake: Target < 30s
   - Intake → Audit Start: Target < 60s
   - Audit → Report: Target < 300s

2. **Success Rate**:
   - Target: > 99%
   - Alert if < 95% over 24 hours

3. **Queue Depth**:
   - Redis queue should stay < 10
   - Scale workers if consistently > 5

### n8n Monitoring Dashboard

Visit: http://localhost:5678/executions

Track:
- Total executions
- Failed workflows
- Average execution time
- Active workflows

---

## 🌱 Integration Points

### Upstream Dependencies

- **Cal.com**: Booking webhooks
- **Client intake forms**: Manual or automated submission

### Downstream Dependencies

- **sacred-qa-studio**: API calls for audit execution
  - `POST /api/audit` - Start audit
  - `GET /api/audit/{id}` - Fetch results
- **marketing-qa-audits**: File system for reports/exports
- **Supabase**: Client data storage

---

## 📚 Workflow Development

### Creating New Workflows

1. **Design in n8n UI**:
   - Start with webhook trigger
   - Add nodes step-by-step
   - Test with sample data

2. **Export JSON**:
   - Workflow → "⋮" → "Export"
   - Save to `workflows/` directory

3. **Version Control**:
   ```bash
   git add workflows/04_new_workflow.json
   git commit -m "Add: New workflow for [purpose]"
   ```

### Testing Workflows

```bash
# Use n8n test webhook feature
# Or curl:
curl -X POST http://localhost:5678/webhook/your-workflow \
  -H "Content-Type: application/json" \
  -d '{"your": "test data"}'
```

---

## 🎯 Sprint 1 Deliverables

- [x] Docker stack operational
- [x] 3 core workflows implemented
- [x] Supabase integration complete
- [x] Activity logging functional
- [ ] Cal.com webhook configured (requires production URL)
- [ ] Email sending tested
- [ ] First audit end-to-end test

---

## 🔗 Related Documentation

- [Sovereignty Manifesto](../SOVEREIGNTY_MANIFESTO.md)
- [Master Quickstart](../MASTER_QUICKSTART.md)
- [sacred-qa-studio API](../sacred-qa-studio/API_SPEC.md)
- [n8n Official Docs](https://docs.n8n.io/)

---

## 🆘 Support

**Questions?**
- GitHub Issues: Open an issue in this repo
- Email: support@krapheno.com
- Sovereignty: sovereignty@krapheno.com

---

**From Seed to Tree** 🌱 → 🌳

This orchestration layer ensures every client journey is:
- Fully automated
- Completely transparent
- Sovereignty-first
- Export-ready from day 1

The nervous system of the Digital Earth. Every signal matters. Every client owns their data.
