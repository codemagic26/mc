# Project Context
A super Mission Control for clawdbot  super AI assistant ref https://github.com/moltbot/moltbot 
 

## Purpose
Shows tasks in kanban style simple task list for our AI Assistant Clawdbot to report task, running, in progress, to do. it must be real time update, its important to keep close track of: tokens usage, commands and api calls, tasks failed. main communication will be thru the telegram chat

## Key Features
- Real-time task tracking
- Token usage monitoring, for clawdbot and opencode (data maybe in logs not sure where) but cmds like : opencode stats or study clawdbot bash cmds like status -all / health / etc.. clawdbot docs
- Command and API call logging
- Task status visualization (To Do, In Progress, Running, Completed, Failed)
- Task failure analysis
- Performance metrics
- User feedback integration

## Tech Stack
- Backend: Python 3.13 with FastAPI
- Frontend: React with Node.js
- Database: SQLite
- Web Server: Caddy with Uvicorn
- Authentication: Basic HTTP Auth via Caddy
- Version Control: Git with GitHub integration
- Deployment: Systemd --user for service management
- Environment: Python virtual environment (venv) with requirements file (User ONly permission)
- Create start/stop/status scripts for service management and install service using systemd --user 

## Development Practices
- Use GitHub for version control and collaboration
-
- Follow semantic versioning for releases
- Maintain comprehensive documentation
- Regularly update dependencies
- Implement proper error handling and logging
- Ensure security best practices are followed
- Document all public APIs and interfaces
- Implement basic testing via bash files inside tests/ for all components

## Project Conventions

### Code Style
- keep it simple and consistent

### Architecture Patterns
- Use a modular architecture with clear separation of concerns
-- Adopt a layered architecture for the backend
- Utilize a component-based approach for the frontend

### Testing Strategy
simple bash files in tests/ folder

### Git Workflow
follow skills git-manager instructions 

## Domain Context

## Important Constraints
user permission only (no sudo)

## External Dependencies
Caddy, Uvicorn, Python 3.13, FastAPI, React, Node.js, SQLite, GitHub, Systemd, any other be sure to put in requirements.txt or if nodejs package.json
