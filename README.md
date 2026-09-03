# Production Control center
- WEBAPP DEMO : ON GOING

## 1. System Overview

This system supports production planning, monitoring, target management, work-in-progress tracking, reporting, and automatic progress notifications.

It provides:

- Dashboards and operational reports.
- A separate portal for managing daily production targets.
- Integration with a production database.
- Current work-in-progress monitoring.
- Scheduled progress notifications through a messaging service.
- Local data storage for configuration and operational records.
- Automated tests for calculations, formatting, fallback behavior, and time rules.

## 2. Technology Stack

| Area | Technology | Role |
|---|---|---|
| Programming language | Python | Application logic, data processing, scheduling, and automation |
| Web interface | Streamlit | Reporting and administration interfaces |
| REST service | FastAPI | Read-only access to target information |
| Application server | Uvicorn | Runs the REST service |
| Database | Oracle Database | Production and work-in-progress data source |
| Database connectivity | Oracle database driver | Connects the application to the database |
| Data processing | pandas | Filtering, grouping, aggregation, and transformation |
| Scheduling | APScheduler | Runs scheduled production notifications |
| Notifications | Messaging webhook | Delivers production progress messages |
| HTTP communication | requests | Sends requests to external services |
| Visualization | Plotly | Interactive charts and graphs |
| Data formats | JSON, SQL, CSV, Excel | Configuration, queries, operational data, and reports |
| Testing | pytest and supporting test libraries | Unit, integration, property-based, and time-based tests |

## 3. High-Level Architecture

The system consists of five main areas:

1. **Reporting interface** displays production, output, work-in-progress, schedule, and achievement information.
2. **Administration interface** allows authorized users to maintain daily targets.
3. **Data service** provides target information to other applications.
4. **Scheduled processing service** collects data, calculates progress, and sends notifications.
5. **Database and local storage** provide production data, target data, configuration, logs, and snapshots.

The reporting and administration interfaces are used by people. The scheduled processing service runs automatically. All areas use shared business rules for courses, workstations, targets, production dates, and quantities.

### Workflow Diagram

```mermaid
flowchart TD
	User[User] --> Portal[Web Portal]
	Admin[Administrator] --> Management[Target Management]
	Management --> Targets[(Target Data)]
	Portal --> Reports[Reports and Dashboards]
	Reports --> Database[(Production Database)]

	Scheduler[Scheduler] --> Processing[Progress Processing]
	Processing --> Targets
	Processing --> Database
	Database --> Output[Production Output]
	Database --> WIP[Work-in-Progress]
	Output --> Calculation[Achievement Calculation]
	Targets --> Calculation
	WIP --> Message[Progress Message]
	Calculation --> Message
	Message --> Notification[Notification Service]
	Notification --> User
```

The diagram shows the two main paths: users view operational information through the web portal, while the scheduled process collects data, calculates achievement, and sends progress notifications.

## 4. Application Workflow

### 4.1 Reporting workflow

1. The web application starts and initializes the user session.
2. Language and display preferences are loaded.
3. The user selects a report from the navigation area.
4. The selected report requests data from the production database or local operational storage.
5. The data is validated, filtered, grouped, and converted into useful metrics.
6. Results are displayed as tables, summary values, dashboards, or charts.
7. The user can change reports or language without restarting the application.

### 4.2 Target management workflow

1. An administrator opens the management interface.
2. User authentication is checked before access is granted.
3. The administrator selects a production date, course, and workstation.
4. A daily target is entered or updated.
5. The system validates that the selected course and workstation are valid and that the target is not negative.
6. The updated target is saved to operational storage.
7. Cached target information is refreshed so later calculations use the latest value.
8. Login, logout, and important changes are recorded for auditing.

### 4.3 Target-data service workflow

The data service provides read-only access to target information. It can return all targets, targets for a selected date, targets for a selected course, available dates, available courses, the latest target information, and service health status.

The service reads the latest target data when a request is received. It does not change target values.

## 5. Automated Notification Workflow

The scheduled process runs at the configured production time-slot boundaries.

1. The scheduler triggers the notification process.
2. The process loads database settings, target data, and notification settings.
3. Daily targets are loaded for the relevant production date.
4. Production output for the current time slot is collected from the database.
5. Output is grouped by course and workstation and then added to the running daily total.
6. Current work-in-progress is collected separately from the database.
7. Achievement percentages are calculated by comparing actual output with daily targets.
8. The results are formatted into a readable progress message.
9. The message is sent through the configured messaging webhook.
10. Success, failure, timing, data volume, and notification details are written to the application logs.

## 6. Production-Day Logic

The system uses a production day rather than a calendar day.

- A production day starts at 07:00.
- It continues until 06:59 on the following calendar day.
- Before 07:00, the active production date is the previous date.
- A time slot that starts before 07:00 belongs to the previous production day.
- Other time slots belong to the current production day.

This rule ensures that targets, production output, cumulative totals, and notifications all refer to the same operational day.

## 7. Cumulative Output Logic

The scheduled process maintains a running total for each production day.

- During normal operation, only the current time slot is collected.
- The current slot total is added to the existing daily total.
- When the production date changes, the running total is cleared.
- If the process restarts during the day, previous slots are collected again from the start of the production day up to the current slot.
- Missing courses or workstations are represented with zero so reports have a consistent structure.
- The running total is held in memory and is rebuilt after a process restart.

## 8. Work-in-Progress Logic

Work-in-progress represents the current quantity waiting at each workstation. It is different from production output because it is a current inventory value, not a total collected over a time range.

The system:

1. Reads the current work-in-progress records.
2. Groups records by course and workstation.
3. Sums the quantity for each group.
4. Applies the configured unit or quantity mode where required.
5. Fills missing configured workstations with zero.
6. Sends the result to reports and progress notifications.

## 9. Achievement Calculation

Achievement is calculated independently for each workstation:

Achievement percentage = actual cumulative output divided by daily target, multiplied by 100.

The calculation follows these rules:

- A target of zero or less produces an achievement of zero percent.
- Missing targets are treated as zero.
- Missing actual output is treated as zero.
- Extremely large percentages are capped to protect the system from abnormal numeric values.

## 10. Notification Reliability

The notification process includes several protections:

- Messages are cleaned before transmission.
- Requests are rate-limited to avoid sending too quickly.
- Failed requests are retried several times.
- Retry intervals increase between attempts.
- A successful response is checked before the notification is considered complete.
- Errors are logged without stopping future scheduled jobs.
- Missed schedules can still run within the configured grace period.

## 11. Data and Storage

The system uses two types of storage:

- **Database storage** for production output and current work-in-progress information.
- **Local operational storage** for targets, users, permissions, audit records, mappings, schedules, snapshots, settings, and logs.

Target data is organized by production date, course, and workstation. Each workstation has a daily target value that can be read by reports, the data service, and the scheduled notification process.

## 12. Testing Strategy

Testing covers:

- Notification behavior.
- Message formatting.
- Target and achievement calculations.
- Fallback behavior when data is missing.
- Production-day and midnight boundary behavior.
- Workstation target management.
- Language and display behavior.
- Schedule and report enhancements.

Tests that send real messages or connect to a real database should be run only in an environment intended for integration testing. Unit tests should use controlled sample data and mocked external services where possible.

## 13. Operational Considerations

- Database and notification credentials should be kept outside source control.
- Local file updates should be controlled when multiple processes may write at the same time.
- Default administrator credentials must be replaced before production use.
- Passwords should be stored using a password-specific hashing method.
- Logs should be monitored for database failures, missing targets, empty data, delayed jobs, and failed notifications.
- The scheduled process should be monitored because its cumulative daily state is rebuilt after a restart.

