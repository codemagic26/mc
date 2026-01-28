## Context

We're building a comprehensive MC Mission Control system to monitor and manage clawdbot (an AI assistant based on moltbot). The current state has no central monitoring - tasks, token usage, and errors are invisible. Stakeholders include system administrators who need real-time visibility and AI developers who need to debug and optimize the assistant's behavior. Key constraints include user-only deployment (no sudo), single-server architecture, and requirement for real-time updates.

## Goals / Non-Goals

**Goals:**
- Provide real-time visibility into AI assistant operations through web dashboard
- Enable task tracking with Kanban board interface (Todo, In Progress, Running, Failed)
- Monitor resource consumption (tokens, API calls, commands) with usage analytics
- Implement robust error detection and alerting system
- Ensure deployment simplicity with user-only permissions and systemd integration
- Maintain high performance with WebSocket-based real-time updates

**Non-Goals:**
- Multi-server or distributed deployment support
- User management beyond basic HTTP authentication
- Advanced analytics beyond token usage and command tracking
- Mobile applications or native desktop clients
- Integration with external monitoring systems (Prometheus, Grafana)

## Decisions

**Architecture: FastAPI + React + Caddy**
- **Why**: FastAPI provides excellent WebSocket support and automatic OpenAPI docs. React ecosystem offers rich component libraries for dashboards. Caddy handles SSL termination and basic auth with zero config.
- **Alternatives considered**: Django Channels (more complex), Express.js (less Python-friendly), Nginx (more configuration overhead)

**Database: SQLite**
- **Why**: Single-server deployment, user-only permissions, embedded operation. SQLite is file-based, requires no server process, and has excellent performance for read-heavy workloads.
- **Alternatives considered**: PostgreSQL (overkill for single server, requires system daemon)

**Real-time: WebSockets**
- **Why**: Bi-directional communication, efficient for frequent updates, widely supported. Perfect for pushing task status changes and metrics updates to dashboard.
- **Alternatives considered**: Server-Sent Events (unidirectional only), Long polling (inefficient, high latency)

**Authentication: HTTP Basic Auth via Caddy**
- **Why**: Simple, no session management required, works well for single-admin use case. Caddy handles it transparently.
- **Alternatives considered**: JWT tokens (overkill), OAuth2 (complex for single user)

**Task State Management**
- **Why**: Simple state machine with clear transitions. States: todo → in_progress → running → completed/failed. SQLite with indexed status columns for fast queries.
- **Alternatives considered**: Redis (additional dependency), In-memory only (persistence lost on restart)

## Risks / Trade-offs

**Database Locking** → Use WAL mode and connection pooling for FastAPI to handle concurrent access
**WebSocket Scaling** → Implement connection limits and heartbeat detection for stale connections  
**Resource Monitoring Overhead** → Sample token usage rather than track every single API call
**Single-Point Monitoring** → If mission control goes down, monitoring continues but visibility is lost
**State Synchronization** → Use atomic transactions and proper locking to prevent race conditions in task updates

## Migration Plan

**Initial Deployment:**
1. Set up Python 3.13 venv and install requirements
2. Initialize SQLite database with migration scripts
3. Deploy Caddy configuration with basic auth
4. Create systemd --user service files
5. Test start/stop/status scripts

**Data Migration:** N/A - fresh system with no existing data to migrate

**Rollback Strategy:**
- Stop systemd service and disable
- Remove Caddy configuration block
- Database is self-contained SQLite file - no cleanup needed
- All deployment is user-scoped, no system-wide changes

## Open Questions

- Should we implement data retention policies for historical metrics?
- What's the expected task volume for performance tuning?
- Do we need alert thresholds for token usage or failure rates?
- Should task execution timeouts be configurable per task type?
- Is backup/restore of the SQLite database needed for disaster recovery?