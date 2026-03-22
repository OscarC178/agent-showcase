# Operations & Reliability

## The Problem

AI agents are unreliable by default. They crash, hang, get rate-limited, run out of context, and silently fail. Building a "multi-agent system" sounds impressive until one agent goes down at 2am and nobody notices for 19 days.

This document covers the reliability patterns that keep the system running.

---

## Process Management

### Two Independent Services

The system runs as **two independent processes**, each with its own LaunchAgent:

```
ai.openclaw.gateway.plist     → openclaw gateway (port 18765)
ai.openclaw.mission-control.plist → Mission Control Next.js app (port 4000)
```

**Critical insight:** The gateway and Mission Control are completely separate. Restarting one does NOT restart the other. Both must be independently managed.

### LaunchAgent Plist (Reference Pattern)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"...">
<plist version="1.0">
<dict>
    <key>Label</key><string>ai.openclaw.mission-control</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/oscar/mission-control/start-launchd.sh</string>
    </array>
    <key>RunAtLoad</key><true/>
    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key><false/>
        <key>History</key><integer>1024</integer>
    </dict>
    <key>ProcessType</key><string>Interactive</string>
    <key>ExitTimeOut</key><integer>60</integer>
    <key>WorkingDirectory</key><string>/Users/oscar/mission-control</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>NODE_ENV</key><string>development</string>
        <key>PATH</key><string>/opt/homebrew/opt/node/bin:/usr/bin:/bin</string>
    </dict>
    <key>StandardOutPath</key><string>/Users/oscar/.openclaw/logs/mission-control.log</string>
    <key>StandardErrorPath</key><string>/Users/oscar/.openclaw/logs/mission-control.err.log</string>
</dict>
</plist>
```

Key settings:
- `RunAtLoad` — starts on user login without requiring a reboot
- `KeepAlive.SuccessfulExit = false` — respawns if process exits non-zero
- `KeepAlive.History = 1024` — keeps 1024 recent exit records for debugging
- `ProcessType = Interactive` — not killed when UI logs out
- `ExitTimeOut = 60` — waits 60s for graceful shutdown before killing

### Wrapper Script

Next.js dev servers need a clean working directory and PATH. A wrapper script handles this:

```bash
#!/bin/bash
cd /Users/oscar/mission-control
export NODE_ENV=development
export PATH="/opt/homebrew/opt/node/bin:$PATH"
exec npm run dev
```

---

## Health Check Cron

A cron job pings both services every 5 minutes:

```bash
*/5 * * * * ~/openclaw/scripts/health-check.sh
```

```bash
#!/bin/bash
# Ping gateway
curl -s --connect-timeout 3 http://localhost:18765/health > /dev/null 2>&1
if [ $? -ne 0 ]; then
    # Alert + restart
    launchctl kickstart -k gui/$(id -u)/ai.openclaw.gateway
    # Telegram alert
    curl -s -X POST "https://api.telegram.org/..." \
        -d "chat_id=8587605017&text=Gateway DOWN, restarting..."
fi

# Ping MC
curl -s --connect-timeout 3 http://localhost:4000/api/tasks > /dev/null 2>&1
if [ $? -ne 0 ]; then
    launchctl bootout gui/$(id -u)/ai.openclaw.mission-control
    sleep 2
    launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.mission-control.plist
fi
```

**Decision made:** Auto-restart, not just alert. Manual intervention adds latency. The system should fix itself and notify simultaneously.

---

## Diagnosing Downtime

```bash
# Is MC running?
ps aux | grep "next dev" | grep -v grep

# Is port 4000 listening?
lsof -i :4000

# Can MC respond?
curl http://localhost:4000/api/tasks

# Check launchd status
launchctl list | grep openclaw

# Check logs
tail -50 ~/.openclaw/logs/mission-control.log
```

---

## Cron Reliability

### The `cron edit` Problem

Early versions of the system used `openclaw cron edit` to modify cron jobs. This was a mistake — `cron edit` sends a SIGTERM (exit code 1000) to the gateway process, which launchd interprets as a crash and then prevents KeepAlive from restarting it.

**Rule:** Never use `openclaw cron edit`. Use `openclaw cron disable` / `openclaw cron add` / `openclaw cron rm` instead.

### Cron Delivery

Every cron job must specify a delivery target. Without it, the job fires but the output has nowhere to go:

```bash
# Wrong — output goes nowhere
openclaw cron add "..." --agent dwight

# Correct — output delivered to Telegram
openclaw cron add "..." --agent dwight --delivery.to "8587605017"
```

---

## Zero-Downtime Migration

When updating the LaunchAgent plist or the underlying script:

```
1. Keep old process running
2. Load new plist (launchctl bootstrap)
3. Verify new process started and is healthy (curl test)
4. Only then stop old process (launchctl bootout)
```

Skipping step 3 causes a brief outage.

---

## Log Rotation

Logs are written to:
- `/Users/oscar/.openclaw/logs/mission-control.log`
- `/Users/oscar/.openclaw/logs/mission-control.err.log`

These are NOT automatically rotated. For a production system, add a `newsyslog` configuration or use `logrotate`.

---

## Recovery Time

| Incident | Detection | Recovery |
|----------|-----------|----------|
| MC crash | 5 min (cron) | ~10 seconds (launchd respawn) |
| Gateway crash | 5 min (cron) | ~10 seconds (launchd respawn) |
| Full reboot | Manual or RunAtLoad | ~30 seconds |
| MC port conflict | Health check alert | Manual intervention required |

---

## What Was Learned the Hard Way

1. **MC needs its own LaunchAgent** — 19-day outage because MC was started manually and died without anyone noticing
2. **Gateway restart ≠ MC restart** — these are independent processes
3. **`cron edit` kills the gateway** — use disable/enable/add instead
4. **launchd needs `SuccessfulExit = false`** — if true, launchd won't respawn after a non-zero exit
5. **KeepAlive.History is essential for debugging** — without it, you don't know how many times the process has restarted
