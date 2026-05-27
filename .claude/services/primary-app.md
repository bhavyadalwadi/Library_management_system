# Primary App

## Responsibility
Main runtime for `Library_management_system`.

## Dependencies
- HTML
- CSS
- PHP

## Inbound APIs
- No formal inbound API is visible.

## Outbound APIs
- No confirmed external provider or downstream API.

## Databases Used
- No dedicated database visible.

## Queues / Topics
- No queue/topic layer visible.

## Critical Workflows
- Separate login flows for student and staff users
- Book search flows by author and by title
- Library portal navigation with account-oriented actions
- Coursework-style online library experience for availability, reservation, and renewal tasks
- PHP-backed pages grouped under the main library application folder

## Failure Modes
- Project maturity is uneven; expect weaker docs, less automation, and more manual assumptions than the active product repos.

## Scaling Concerns
- current implementation appears intentionally lightweight
- there is no evidence of multi-service scaling machinery unless repo docs add it

## Operational Concerns
- start from repo-local `.claude/` docs and Graphify summary before code changes
- validate environment assumptions before debugging logic

## Important Source Files
- `Library managament System/Login.html`
- `Library managament System/StudentLogin.php`
- `Library managament System/StaffLogin.php`
- `README.md`
- `README.MD`

## Dangerous Code Paths
- Project maturity is uneven; expect weaker docs, less automation, and more manual assumptions than the active product repos.

## Testing Strategy
- No standardized automated test command is visible.

## Known Technical Debt
- Pending work is unknown from current repo docs.
