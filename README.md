# Family Doctor — AI Mediator for Couples

An AI-powered family therapist and mediator that works through Telegram. Built on top of [claude-telegram](https://github.com/bluzir/claude-telegram).

Two partners add the bot to a group chat. The bot observes the conversation in real-time, mediates conflicts, helps reframe accusations into "I-statements", and tracks relationship patterns over time.

## How It Works

```
Partner A ──┐
             ├──► Telegram Group Chat ──► Claude Code (with CLAUDE.md prompt)
Partner B ──┘                                    │
                                                 ▼
                                          context/ files
                                     (patterns, insights, wins)
```

- **Group chat**: Bot acts as a neutral mediator — validates both perspectives, de-escalates, suggests small steps
- **Private messages**: Partners can share things they're not ready to say directly. Bot helps formulate thoughts
- **Persistent memory**: Bot reads and updates context files (patterns, wins, action items) across sessions

## Therapeutic Framework

The bot uses established techniques:

- **Active listening** — paraphrasing to show understanding
- **NVC (Nonviolent Communication)** — observation → feeling → need → request
- **Gottman Method** — detecting the "Four Horsemen" (criticism, contempt, defensiveness, stonewalling)
- **Attachment Theory** — understanding anxious/avoidant/secure styles
- **Emotional Bank Account** — encouraging "deposits" (gratitude, attention, support)

## Setup

### Prerequisites

- [Claude Code CLI](https://claude.ai/install.sh)
- [claude-telegram](https://github.com/bluzir/claude-telegram) (`npm install -g claude-telegram`)
- Telegram bot token (from [@BotFather](https://t.me/BotFather))

### Quick Start

```bash
git clone https://github.com/beskrovnykh/family-doctor.git
cd family-doctor

# Edit config
cp claude-telegram.yaml.example claude-telegram.yaml
# Set your bot token and Telegram user IDs

# Fill in context about both partners (optional but recommended)
# Edit context/about-partner-a.md and context/about-partner-b.md

# Start
npx claude-telegram start
```

### Configuration

```yaml
token: ${FAMILY_DOCTOR_BOT_TOKEN}
workspace: .
whitelist: [PARTNER_A_ID, PARTNER_B_ID]
permission_mode: bypassPermissions
allow_groups: true
modules:
  - import: ./modules/identify.mjs    # identifies who is writing
    options:
      user_names:
        PARTNER_A_ID: "Name A"
        PARTNER_B_ID: "Name B"
  - import: ./modules/voice.mjs       # voice message support
    options:
      language: ru
  - import: ./modules/reminder.mjs    # gentle check-ins
    options:
      dm_after_days: 2
      group_after_days: 4
```

## Project Structure

```
family-doctor/
├── CLAUDE.md                    # Core prompt — therapist personality and rules
├── claude-telegram.yaml.example # Bot configuration template
├── context/
│   ├── about-partner-a.md       # Partner A: personality, triggers, needs
│   ├── about-partner-b.md       # Partner B: personality, triggers, needs
│   ├── our-story.md             # Relationship history and key events
│   ├── patterns.md              # Recurring conflict patterns (bot-maintained)
│   └── wins.md                  # What works well (bot-maintained)
├── progress/
│   ├── insights.md              # Accumulated insights (bot-maintained)
│   └── action-items.md          # Current recommendations (bot-maintained)
└── conversations/               # Saved conversation fragments for analysis
```

The `context/` and `progress/` files form the bot's long-term memory. The bot reads them before responding and updates them as it learns about the couple.

## Strict Rules

The bot is designed to **never**:
- Take sides or say "you're right, they're wrong"
- Diagnose ("you're a narcissist", "this is abuse")
- Suggest breaking up (unless there are signs of violence)
- Invalidate feelings ("don't worry", "it's nothing")
- Leak private messages to the group chat

## Why This Exists

I built this to solve a real problem — helping two people understand each other when direct communication breaks down. The prompt engineering turned out to be more important than the code: getting the bot to be genuinely neutral, empathetic, and non-judgmental required careful iteration.

The project demonstrates that Claude Code + good prompt design can create useful tools for domains far beyond software engineering.

## License

MIT
