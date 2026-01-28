## ADDED Requirements

### Requirement: Kanban Task Board Interface
The system SHALL provide a Kanban-style board for visualizing and managing AI assistant tasks.

#### Scenario: Task board displays all columns
- **WHEN** user navigates to task management section
- **THEN** system displays four columns: Todo, In Progress, Running, Failed
- **AND** each column shows tasks sorted by creation time (newest first)

#### Scenario: Task card information display
- **WHEN** task card is displayed in any column
- **THEN** card shows task title, creation time, current status, and assignee
- **AND** card displays progress indicator for long-running tasks

### Requirement: Task State Transitions
The system SHALL enforce proper task state transitions through the Kanban workflow.

#### Scenario: Task moves from Todo to In Progress
- **WHEN** clawdbot starts working on a task
- **THEN** system automatically moves task from Todo to In Progress column
- **AND** updates task timestamp and status in database

#### Scenario: Task execution begins
- **WHEN** task moves from In Progress to Running state
- **THEN** system records start time and begins monitoring for timeout
- **AND** updates task card to show live execution status

#### Scenario: Task completion handling
- **WHEN** task completes successfully
- **THEN** system moves task to completed state and removes from active board
- **AND** updates completion metrics and token usage statistics

#### Scenario: Task failure handling
- **WHEN** task fails during execution
- **THEN** system moves task to Failed column with error message
- **AND** highlights failed tasks for admin attention

### Requirement: Task Detail View
The system SHALL provide detailed information for individual tasks when selected.

#### Scenario: Task detail modal opens
- **WHEN** user clicks on any task card
- **THEN** system opens modal with full task details including description, parameters, logs
- **AND** provides options to retry failed tasks or view execution history

#### Scenario: Task retry functionality
- **WHEN** user clicks retry button on failed task
- **THEN** system resets task status to Todo and queues for re-execution
- **AND** preserves original task parameters and context