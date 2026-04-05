# Nex SkillMon - Quick Start Guide

## Installation (60 seconds)

```bash
cd nex-skillmon
bash setup.sh
```

That's it! The setup script will:
- Check Python 3
- Create data directory (~/.nex-skillmon)
- Initialize the database
- Create command symlink
- Display quick start instructions

## Your First Commands

### 1. Scan Your Skills
```bash
nex-skillmon scan
```
Discovers all installed skills in your OpenClaw directory.

### 2. View Health Dashboard
```bash
nex-skillmon health
```
See all skills with health scores, usage, costs, and status at a glance.

### 3. Check Costs
```bash
nex-skillmon cost
```
View API costs this month with breakdown by skill and model.

### 4. Find Unused Skills
```bash
nex-skillmon stale
```
Identify skills you haven't used in 30+ days.

### 5. Check Security
```bash
nex-skillmon security
```
Scan for flagged skills, integrity changes, and vulnerabilities.

## Common Workflows

### Monitor Spending
```bash
# Set monthly budget
nex-skillmon budget --set 50

# View dashboard
nex-skillmon health

# Check costs anytime
nex-skillmon cost
```

### Find Expensive Skills
```bash
nex-skillmon list
nex-skillmon show "expensive-skill-name"
```

### Cleanup Unused Skills
```bash
# Find stale skills
nex-skillmon stale

# Get details
nex-skillmon show "stale-skill-name"

# Consider removing
```

### Check for Updates
```bash
nex-skillmon updates
```

### Get Security Alerts
```bash
nex-skillmon alerts
nex-skillmon acknowledge 42  # Acknowledge alert #42
```

## All Commands Quick Reference

| Command | Purpose |
|---------|---------|
| `scan` | Discover installed skills |
| `list` | List all skills |
| `show` | Show skill details |
| `health` | Health dashboard |
| `check` | Run health checks |
| `security` | Security scan |
| `cost` | Cost overview |
| `stale` | Show unused skills |
| `usage` | Usage statistics |
| `updates` | Check for updates |
| `alerts` | Show alerts |
| `acknowledge` | Mark alert as seen |
| `budget` | Budget management |
| `export` | Export report (JSON/Markdown) |
| `config` | Configuration |

## Configuration

### Set Custom Skills Directory
```bash
export SKILLS_BASE_DIR=/path/to/custom/skills
nex-skillmon scan
```

### Change Currency
```bash
export CURRENCY=USD
nex-skillmon cost
```

### Set Budget
```bash
nex-skillmon budget --set 100  # Set €100 budget
```

## Dashboard Output

```
Skill Health Dashboard
---
Score  Skill              Triggers  Cost/mo  Last Used    Status
 95    nex-life-logger    1,245     €2.34    2 hours ago  OK
 90    nex-crm             342      €0.89    1 day ago    OK
 60    nex-healthcheck       89     €0.00    5 days ago   OK
 30    telegram-bot          12     €0.45    28 days ago  STALE
  0    flagged-plugin         3     €1.20    2 days ago   FLAGGED
---
Total skills: 5 | Active: 3 | Stale: 1 | Flagged: 1
This month: €5.00 | Budget: €50.00 (10% used)
```

Health scores:
- **90-100**: Healthy, frequently used
- **60-89**: OK, occasionally used
- **30-59**: Stale, not used recently
- **0-29**: Flagged or high error rate

## Data Location

All data stored locally:
- **Database**: `~/.nex-skillmon/skillmon.db`
- **Logs**: `~/.nex-skillmon/logs/nex-skillmon.log`
- **Config**: `~/.nex-skillmon/.env` (optional)

## Tips & Tricks

### Export Report for Analysis
```bash
# JSON for scripting
nex-skillmon export --format json > report.json

# Markdown for sharing
nex-skillmon export --format markdown > report.md
```

### Monitor Specific Skill
```bash
nex-skillmon show "skill-name"
nex-skillmon usage --skill "skill-name"
```

### Track Trends
```bash
nex-skillmon cost --period weekly --last 4
```

### Batch Actions (via JSON export)
```bash
python3 -c "
import json
data = json.load(open('report.json'))
for skill in data['skills']:
    if skill['status'] == 'flagged':
        print(f'FLAGGED: {skill[\"name\"]}')
"
```

## Troubleshooting

### Command not found
```bash
# Add to PATH
export PATH="$PATH:$HOME/.local/bin"
```

### Python not found
```bash
# Install Python 3.9+
# Ubuntu/Debian: sudo apt install python3
# macOS: brew install python3
# Windows: https://python.org
```

### Skills not found
```bash
# Set correct directory
export SKILLS_BASE_DIR=~/.config/openclaw/skills
nex-skillmon scan
```

### Reset database
```bash
rm ~/.nex-skillmon/skillmon.db
nex-skillmon scan
```

## Next Steps

1. Run `nex-skillmon scan` to discover skills
2. Check `nex-skillmon health` to see status
3. Set budget with `nex-skillmon budget --set 50`
4. Review `nex-skillmon cost` regularly
5. Check `nex-skillmon alerts` for issues

## Get Help

```bash
nex-skillmon --help                 # Show all commands
nex-skillmon COMMAND --help         # Help for specific command
cat README.md                       # Full documentation
```

---

**Built by Nex AI | nex-ai.be**
