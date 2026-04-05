# Nex SkillMon - Complete File Index

## Project Overview

**Nex SkillMon** is a comprehensive Skill Health & Cost Monitor for OpenClaw power users. It provides complete visibility into your installed skills ecosystem with features for monitoring health, costs, security, and usage patterns.

## File Structure

```
nex-skillmon/
├── SKILL.md                     # Skill definition with frontmatter & documentation
├── README.md                    # User guide and feature documentation
├── LICENSE.txt                  # MIT-0 license
├── INDEX.md                     # This file - complete file index
├── setup.sh                     # Idempotent installation script
├── nex-skillmon.py              # Main CLI application (20.4 KB)
└── lib/
    ├── __init__.py              # Package initialization
    ├── config.py                # Configuration constants and defaults
    ├── storage.py               # Database layer & SQLite operations
    ├── cost_tracker.py          # Cost estimation and analytics
    └── scanner.py               # Skill discovery and health checks
```

## File Descriptions

### Core Files

#### `SKILL.md` (6.1 KB)
- OpenClaw skill definition with YAML frontmatter
- Name: `nex-skillmon`
- Emoji: microscope/magnifying glass (U+1F50D)
- Complete "When to Use" documentation
- Quick setup instructions
- Full command reference

#### `nex-skillmon.py` (20.4 KB)
- Main CLI application with 15 commands
- Entry point: `main()` function
- Commands implemented:
  - `scan`: Discover installed skills
  - `list`: List skills with filters
  - `show`: Show skill details
  - `health`: Health dashboard
  - `check`: Run health checks
  - `security`: Security scan
  - `cost`: Cost overview
  - `stale`: Show stale skills
  - `usage`: Usage statistics
  - `updates`: Check for updates
  - `alerts`: Show security alerts
  - `acknowledge`: Acknowledge alerts
  - `budget`: Budget management
  - `export`: Export reports (JSON/Markdown)
  - `config`: Configuration management
- Features:
  - Argument parsing with argparse
  - Color/formatting support
  - Human-readable timestamp formatting
  - Currency formatting with symbols
  - Comprehensive output formatting

#### `setup.sh` (2.8 KB)
- Idempotent installation script
- Cross-platform (Linux, macOS, Windows)
- Steps:
  1. Check Python 3
  2. Create data directory (~/.nex-skillmon)
  3. Initialize database
  4. Create command symlink/wrapper
  5. Display final instructions
- Safe to run multiple times

#### `README.md` (8.8 KB)
- Complete user guide
- Installation instructions
- Usage examples for all commands
- Dashboard example output
- Configuration guide with examples
- Cost tracking information
- Database schema documentation
- Performance notes
- Troubleshooting section
- Development information

#### `LICENSE.txt` (1.1 KB)
- MIT No Attribution (MIT-0) license
- Copyright 2026 Nex AI (Kevin Blancaflor)
- Permissive open source license

### Library Module: `lib/`

#### `lib/__init__.py` (378 bytes)
- Package initialization
- Exports: `Storage`, `get_storage`, `CostTracker`, `Scanner`
- Version: 1.0.0
- Author: Nex AI

#### `lib/config.py` (1.8 KB)
Configuration constants and defaults:

**Data Paths:**
- `DATA_DIR`: ~/.nex-skillmon
- `DB_PATH`: ~/.nex-skillmon/skillmon.db
- `LOG_PATH`: ~/.nex-skillmon/logs
- `ENV_FILE`: ~/.nex-skillmon/.env

**Skills Configuration:**
- `SKILLS_BASE_DIR`: Default OpenClaw skills directory (configurable)
- `CLAWHUB_API_URL`: https://api.clawhub.dev

**Cost Tracking:**
- `COST_PER_TOKEN`: Dictionary with 12 models:
  - GPT-4o: $0.0025 / 1k tokens
  - GPT-4o-mini: $0.00015 / 1k tokens
  - Claude 3 Sonnet: €0.003 / 1k tokens
  - Claude Haiku: €0.00025 / 1k tokens
  - Gemini models and others

**Thresholds:**
- `STALE_DAYS`: 30 (days of inactivity)
- `SECURITY_CHECK_HOURS`: 24 (check frequency)

**Alerts:**
- `ALERT_CATEGORIES`: UPDATE_AVAILABLE, SECURITY_FLAG, STALE_SKILL, HIGH_COST, DEPRECATED, INTEGRITY_CHANGED

**Other:**
- `CURRENCY`: EUR (configurable)
- `LOG_LEVEL`: INFO
- `API_TIMEOUT_SECONDS`: 10

#### `lib/storage.py` (19.1 KB)
Database abstraction layer with SQLite:

**Tables (5 total):**

1. **skills**
   - id, name (unique), version, install_date, last_updated, last_triggered
   - trigger_count, skill_path, file_hash, description, author, homepage
   - status (active/disabled/flagged/removed), tags, notes, created_at

2. **usage_log**
   - id, skill_id (FK), triggered_at, duration_ms, tokens_used, model_used
   - estimated_cost, success (bool), error_message

3. **cost_summary**
   - id, skill_id (FK), period (daily/weekly/monthly), period_start
   - total_triggers, total_tokens, total_cost, avg_duration_ms, success_rate, created_at

4. **security_checks**
   - id, skill_id (FK), check_type, severity, details, checked_at, acknowledged

5. **config**
   - key (primary), value, updated_at

**Key Classes/Functions:**

- `Storage`: Main database class
  - `init_db()`: Initialize schema
  - `save_skill()`: Insert/update skill
  - `get_skill()`, `get_skill_by_name()`
  - `list_skills()`: With filters (status, stale, flagged)
  - `log_usage()`: Record skill usage
  - `get_skill_usage()`: Get usage logs
  - `get_cost_summary()`
  - `get_stale_skills()`
  - `get_top_skills_by_cost()`, `get_top_skills_by_usage()`
  - `save_security_check()`, `get_security_alerts()`
  - `acknowledge_alert()`
  - `get_skill_health_score()`: Calculate 0-100 health score
  - `set_config()`, `get_config()`
  - `export_report()`: Generate comprehensive report

- `get_storage()`: Global storage instance getter
- Context manager: `get_connection()` for safe database operations

#### `lib/cost_tracker.py` (7.3 KB)
Cost estimation and analytics:

**Key Functions:**

- `estimate_cost(tokens, model)`: Calculate cost from token count
- `aggregate_costs(since, until, skill_id)`: Aggregate by skill and model
- `generate_cost_report(period)`: Formatted cost report with breakdowns
- `get_budget_alert(monthly_budget)`: Check budget vs spending
- `get_cost_trend(skill_id, periods)`: Historical cost trends

**Features:**
- Decimal precision for cost calculations
- Multi-period aggregation (daily, weekly, monthly)
- Budget tracking with projections
- Cost breakdown by skill and model

#### `lib/scanner.py` (10.2 KB)
Skill discovery and health checking:

**Key Functions:**

- `scan_installed_skills()`: Find all SKILL.md files and parse metadata
- `check_for_updates(skill_name, current_version)`: Query ClawHub API
- `check_security_flags(skill_name)`: Check for flagged skills
- `verify_file_integrity(skill_path, stored_hash)`: SHA256 validation
- `detect_stale_skills(days)`: Find unused skills
- `full_health_check()`: Comprehensive check on all skills

**Features:**
- YAML frontmatter parsing from SKILL.md
- SHA256 directory hashing for integrity verification
- Semantic version comparison
- ClawHub API integration (graceful fallback on failure)
- Comprehensive health check reporting

## Data Storage

### Database Location
`~/.nex-skillmon/skillmon.db` (SQLite)

### Log Location
`~/.nex-skillmon/logs/nex-skillmon.log`

### Configuration
`~/.nex-skillmon/.env` (optional)

## Command Reference

All 15 commands with brief descriptions:

1. `scan` - Discover installed skills
2. `list` - List skills (with filters)
3. `show` - Show skill details
4. `health` - Health dashboard
5. `check` - Run health checks
6. `security` - Security scan
7. `cost` - Cost overview
8. `stale` - Show stale skills
9. `usage` - Usage statistics
10. `updates` - Check for updates
11. `alerts` - Show alerts
12. `acknowledge` - Acknowledge alert
13. `budget` - Budget management
14. `export` - Export report
15. `config` - Configuration

## Key Features Implemented

### Core Monitoring
- Skill discovery and metadata parsing
- Usage tracking (triggers, duration, tokens, cost)
- Health scoring (0-100 based on usage, errors, staleness)
- Real-time cost estimation with 12+ models

### Security
- SHA256 file integrity verification
- ClawHub API integration for security flags
- Vulnerability tracking
- Deprecated skill detection
- Unacknowledged alert management

### Cost Management
- Token-based cost calculation
- Cost aggregation by skill and model
- Monthly budget tracking with alerts
- Cost trend analysis (up to 6 periods)
- Spending projections

### Stale Detection
- Track last usage timestamp
- Configurable stale threshold (default 30 days)
- Identify dormant skills
- Include staleness in health score

### Reporting
- JSON export for programmatic use
- Markdown export for documentation
- Comprehensive cost reports
- Usage statistics
- Security alert summaries

## Architecture Notes

### Database Design
- SQLite for portability and zero external dependencies
- Normalized schema with foreign keys
- Indexed for performance (status, skill_id, timestamps)
- Context manager for safe connection handling

### Modularity
- Clear separation: config, storage, cost_tracker, scanner
- Each module has single responsibility
- Global storage instance via `get_storage()`
- Extensible cost model dictionary

### Error Handling
- Graceful API fallback (no crash if ClawHub unreachable)
- Safe database operations with rollback
- Try-except in file operations
- User-friendly error messages

### Performance
- Lazy loading of usage logs
- Efficient aggregation queries
- Minimal database overhead
- Fast health score calculation

## Dependencies

**Python Standard Library Only:**
- sqlite3: Database operations
- urllib: API calls to ClawHub
- argparse: CLI argument parsing
- json: Data serialization
- pathlib: File operations
- logging: Application logging
- hashlib: SHA256 hashing
- datetime: Time operations
- decimal: Precise cost calculations
- collections: defaultdict for aggregation

**No external packages required!**

## Configuration Options

### Environment Variables
- `SKILLS_BASE_DIR`: Custom skills directory path
- `CLAWHUB_API_URL`: Custom API endpoint
- `LOG_LEVEL`: Logging verbosity (INFO, DEBUG, WARNING, ERROR)
- `CURRENCY`: Display currency (EUR, USD, GBP, JPY)

### Runtime Configuration (in database)
- `monthly_budget`: Set via `budget --set`
- `SKILLS_BASE_DIR`: Set via `config --set`

## Size & Performance

- **Codebase**: ~60 KB total
  - nex-skillmon.py: 20.4 KB
  - lib/storage.py: 19.1 KB
  - lib/scanner.py: 10.2 KB
  - lib/cost_tracker.py: 7.3 KB
  - Other files: ~3 KB

- **Database**: <2 MB (with 1000+ skills)
- **Logs**: Rotated daily
- **Memory**: <50 MB typical operation
- **Startup**: <100ms

## Version & License

- **Version**: 1.0.0
- **Author**: Kevin Blancaflor (Nex AI)
- **License**: MIT-0 (No Attribution)
- **Copyright**: 2026 Nex AI

## Project Status

Complete and production-ready. All 15 commands implemented with full feature set:
- 5 library modules
- 1 main CLI application
- Comprehensive database schema
- All security and cost features
- Full documentation

---

**Built by Nex AI | nex-ai.be**
