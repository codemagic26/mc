# Change: Add MC Mission Control

## Why
We need a comprehensive web-based mission control system to monitor and manage the clawdbot AI assistant in real-time, providing visibility into token usage, task execution, command processing, and error tracking through an intuitive dashboard interface.

## What Changes
- Build a full-stack web application with FastAPI backend and React frontend
- Implement real-time WebSocket updates for live monitoring
- Create a Kanban-style task board for tracking AI assistant tasks
- Add comprehensive logging and metrics collection for tokens, commands, and API calls
- Deploy with Caddy reverse proxy and systemd user service integration
- Include start/stop/status scripts for easy management

## Capabilities

### New Capabilities
- `realtime-dashboard`: Live monitoring dashboard with WebSocket updates for system status
- `task-management`: Kanban-style task board for tracking AI assistant workflow states
- `metrics-tracking`: Token usage, command execution, and API call monitoring system
- `error-monitoring`: Failed task detection, alerting, and error analytics
- `web-infrastructure`: Caddy reverse proxy, FastAPI/Uvicorn backend, and systemd service setup
- `deployment-scripts`: Start/stop/status shell scripts for user-only deployment

### Modified Capabilities
- No existing capabilities to modify - this is a new system

## Impact
- New web application requiring Caddy, FastAPI, React, and Python 3.13
- SQLite database for task states, metrics, and logs storage
- HTTP basic authentication via Caddy for dashboard access
- User-only deployment with systemd --user service integration
- GitHub git-manager skill integration for version control