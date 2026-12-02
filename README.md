# 🛡️ SecOps Mentor Bot

A Discord bot that monitors your RSS security feeds, summarizes articles using Claude AI with a SecOps Mentor skill, and posts daily digests to your Discord server. Built for security engineers who want to stay on top of threat intel without drowning in articles.

---

## Features

- **Scheduled Digests** — Posts batch summaries 3x a day (8AM, 1PM, 6PM EST) to a dedicated Discord channel
- **SecOps Mentor Summaries** — Each article is analyzed by Claude using a custom SecOps Mentor prompt tailored for junior security engineers
- **`!deep-dive` Command** — Reply to any summary with `!deep-dive` for a detailed technical breakdown posted to a separate channel
- **Error Handling** — Per-article isolation, exponential backoff retry, rate limit handling, and startup validation
- **No Duplicates** — Cursor-based tracking via SSM ensures articles are never summarized twice
- **Secure by Design** — Secrets stored in AWS SSM Parameter Store, IAM role-based auth, outbound-only security group, encrypted EBS

---

## Architecture

```
MonitorRSS → #rss-feed (Discord)
                 ↓
         SecOps Mentor Bot (EC2 t4g.nano)
                 ↓
         Claude API (Haiku)
                 ↓
         #summary (Discord)
                 ↓
         !deep-dive → #deep-dive (Discord)
```

---

## Project Structure

```
secops-bot/
├── bot.py              # Entry point — starts bot, routes messages
├── config.py           # Loads all secrets from SSM Parameter Store
├── claude.py           # All Claude API calls and prompts
├── discord_client.py   # All Discord HTTP API helpers
├── digest.py           # Scheduled batch digest logic
├── deep_dive.py        # !deep-dive command handler
├── scheduler.py        # Background digest scheduler
├── errors.py           # Centralized error handling and retry logic
├── requirements.txt    # Python dependencies
└── terraform/
    ├── main.tf         # All AWS infrastructure
    └── vars.tf         # Input variables
```

---

## AWS Infrastructure

| Resource | Purpose | Cost |
|---|---|---|
| EC2 t4g.nano | Runs the bot 24/7 | ~$3.07/month |
| EBS 8GB gp3 (encrypted) | Root volume | ~$0.64/month |
| Elastic IP | Permanent public IP | Free while attached |
| SSM Parameter Store | Encrypted secret storage | Free |
| IAM Role + Policy | Scoped SSM access for EC2 | Free |
| Security Group | Outbound HTTPS only, SSH from your IP | Free |

**Total AWS cost: ~$3.71/month**
**Claude Haiku: ~$0.50–$2/month depending on article volume**

---

## SSM Parameters

| Parameter | Type | Description |
|---|---|---|
| `/secops-bot/discord-bot-token` | SecureString | Discord bot token |
| `/secops-bot/anthropic-api-key` | SecureString | Anthropic API key |
| `/secops-bot/rss-feed-channel-id` | SecureString | Channel ID receiving RSS feeds |
| `/secops-bot/summary-channel-id` | SecureString | Channel ID for digest summaries |
| `/secops-bot/deep-dive-channel-id` | SecureString | Channel ID for deep dives |
| `/secops-bot/digest-times` | String | UTC times e.g. `13:00,18:00,23:00` |

---

## Prerequisites

- AWS account with SSO configured
- Discord server with 3 channels: `#rss-feed`, `#summary`, `#deep-dive`
- MonitorRSS configured to post RSS feeds to `#rss-feed` using Components V1 format
- Anthropic API key with credits loaded
- Terraform >= 1.0
- Python 3.11

---

## Deployment

### 1. Clone the repo
```bash
git clone YOUR_REPO_URL
cd secops-bot
```

### 2. Set up SSM parameters
Go to AWS Console → Systems Manager → Parameter Store and create all 6 parameters listed above.

### 3. Deploy infrastructure
```bash
cd terraform
terraform init
terraform apply -auto-approve
```

### 4. SSH into EC2
```bash
# Get your SSH command from Terraform output
terraform output ssh_command
```

### 5. Upload bot files
```bash
scp -i ~/.ssh/id_ed25519 ../*.py ../requirements.txt ec2-user@YOUR_EC2_IP:~/secops-bot/
```

### 6. Set up systemd service
```bash
sudo nano /etc/systemd/system/secops-bot.service
```

Paste:
```ini
[Unit]
Description=SecOps Mentor Discord Bot
After=network.target

[Service]
ExecStart=/usr/bin/python3.11 /home/ec2-user/secops-bot/bot.py
WorkingDirectory=/home/ec2-user/secops-bot
Restart=always
RestartSec=10
User=ec2-user
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable secops-bot
sudo systemctl start secops-bot
```

### 7. Verify
```bash
sudo systemctl status secops-bot
sudo journalctl -u secops-bot -f
```

---

## Usage

### Daily Digests
The bot automatically posts summaries at your configured digest times. Each digest includes:
- Article count and timestamp
- Per-article SecOps Mentor analysis (summary, why it matters, key terms, bigger picture)
- Failure notices for any articles that couldn't be processed

### !deep-dive Command
1. In your `#summary` channel, reply to any summary message
2. Type `!deep-dive`
3. The bot reacts with 🔬 while processing
4. Full deep dive analysis posts to `#deep-dive`
5. Bot reacts with ✅ when done or ❌ on error

---

## Useful Commands

```bash
# Check bot status
sudo systemctl status secops-bot

# Follow live logs
sudo journalctl -u secops-bot -f

# Restart bot
sudo systemctl restart secops-bot

# Update digest times (no code change needed)
aws ssm put-parameter \
  --name /secops-bot/digest-times \
  --value '13:00,18:00,23:00' \
  --type String \
  --overwrite \
  --profile YOUR_PROFILE

# Rotate an API key
aws ssm put-parameter \
  --name /secops-bot/anthropic-api-key \
  --value YOUR_NEW_KEY \
  --type SecureString \
  --overwrite \
  --profile YOUR_PROFILE
sudo systemctl restart secops-bot
```

---

## Security Notes

- Secrets are stored as `SecureString` in SSM — encrypted at rest with KMS
- EC2 uses an IAM instance role — no static credentials ever touch the instance
- IAM policy is scoped to `/secops-bot/*` only — principle of least privilege
- Security group allows outbound HTTPS only — no inbound except SSH from your IP
- EBS root volume is encrypted
- EC2 instance profiles are not vulnerable to confused deputy attacks — AWS enforces same-account-only attachment at the infrastructure level

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `Unable to locate credentials` | Check IAM role is attached: `curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/` |
| `BotStartupError` | Check all 6 SSM parameters exist and have real values |
| `0 articles processed` | Check MonitorRSS is using Components V1 format with `{{description}}` in the template |
| Bot goes offline | systemd will restart it automatically within 10 seconds |
| SSH hangs | Check security group has port 22 open for your IP |
| IP changed after stop/start | Use the Elastic IP from `terraform output ec2_public_ip` |
