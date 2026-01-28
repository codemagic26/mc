## ADDED Requirements

### Requirement: Shell Scripts for Service Management
The system SHALL provide shell scripts for starting, stopping, and checking service status.

#### Scenario: Start script execution
- **WHEN** user runs ./start.sh script
- **THEN** script activates Python virtual environment and starts backend service
- **AND** validates that FastAPI and Caddy processes are running successfully

#### Scenario: Stop script execution
- **WHEN** user runs ./stop.sh script
- **THEN** script gracefully stops FastAPI and Caddy processes
- **AND** ensures all processes terminate within 30 seconds

#### Scenario: Status script execution
- **WHEN** user runs ./status.sh script
- **THEN** script displays running status, process IDs, and memory usage for services
- **AND** shows last 10 lines from service logs for health check

### Requirement: Systemd User Service Configuration
The system SHALL provide systemd --user service files for automatic service management.

#### Scenario: User service installation
- **WHEN** user runs systemctl --user enable mc.service
- **THEN** systemd registers service file for user session management
- **AND** service starts automatically on user login

#### Scenario: Service control via systemd
- **WHEN** user runs systemctl --user start mc.service
- **THEN** systemd starts the application with proper user permissions
- **AND** manages service dependencies (network, database access)

#### Scenario: Service status monitoring
- **WHEN** user runs systemctl --user status mc.service
- **THEN** systemd displays service status, recent logs, and resource usage
- **AND** shows if service is active, failed, or inactive

### Requirement: Virtual Environment Setup
The system SHALL create and manage Python virtual environment with dependency isolation.

#### Scenario: Virtual environment creation
- **WHEN** setup script runs first time
- **THEN** system creates Python 3.13 virtual environment in ./venv directory
- **AND** installs all requirements from requirements.txt with pinned versions

#### Scenario: Dependency management
- **WHEN** requirements.txt is updated
- **THEN** running pip install -r requirements.txt updates virtual environment
- **AND** system validates compatibility with Python 3.13

### Requirement: Deployment Automation
The system SHALL provide automated deployment process with rollback capabilities.

#### Scenario: Initial deployment
- **WHEN** deployment script runs on fresh system
- **THEN** system installs dependencies, creates database, and starts services
- **AND** validates all components are working correctly

#### Scenario: Update deployment
- **WHEN** new version deployment script runs
- **THEN** system backs up current version, updates code, and restarts services
- **AND** performs health checks with automatic rollback on failure

#### Scenario: Git Integration
- **WHEN** deployment requires code updates
- **THEN** system uses git-manager skill to pull latest changes from main branch
- **AND** validates repository integrity before deployment