# PRD: Custom Camunda Tasklist UI — v1

## Problem Statement

Internal employees who need to action human tasks in Camunda 8 business processes have no custom interface tailored to their workflows. The default Camunda Tasklist UI is generic and cannot display enriched data from external systems, rendering custom forms, or process diagrams in a way that fits the organisation's needs. As a result, employees lack the context required to make informed decisions when completing tasks, slowing down process execution and increasing error rates.

## Solution

A custom Tasklist UI consisting of a React frontend and a Spring Boot backend-for-frontend (BFF). The BFF aggregates task data from the Camunda 8 Tasklist API and an external database before serving a unified API to the frontend. Employees can view their assigned tasks, claim available tasks, inspect task details (including enriched data, an interactive form, and a read-only process diagram), and complete tasks by submitting the form. The solution supports both Camunda 8 SaaS and self-managed deployments and is deployed on Kubernetes via Helm.

## User Stories

1. As an internal employee, I want to log in via my company's identity provider, so that I can access the Tasklist UI securely without managing a separate password.
2. As an internal employee, I want to be redirected to the login page automatically if my session has expired, so that I never see a broken or unauthorised state.
3. As an internal employee, I want to see a "My Tasks" tab listing all tasks currently assigned to me, so that I know exactly what work I am responsible for.
4. As an internal employee, I want to see an "Available" tab listing unassigned tasks I am eligible to claim, so that I can pick up work when my queue is empty.
5. As an internal employee, I want the Available tab to show only tasks where I belong to a candidate group, so that I do not see tasks I am not authorised to action.
6. As an internal employee, I want to filter the task list by process name, so that I can focus on a specific type of work.
7. As an internal employee, I want to filter the task list by priority, so that I can address urgent tasks first.
8. As an internal employee, I want to sort the task list by creation date, so that I can work tasks in the order they arrived.
9. As an internal employee, I want to sort the task list by due date, so that I can avoid breaching SLAs.
10. As an internal employee, I want page-based pagination on the task list, so that I can navigate large queues without performance degradation and bookmark my position.
11. As an internal employee, I want the task list to refresh automatically at a regular interval, so that newly assigned or claimed tasks appear without me having to manually reload the page.
12. As an internal employee, I want to click a task in the list to open its detail view, so that I can see everything I need to action it.
13. As an internal employee, I want the task detail view to display task metadata (name, process name, creation date, due date, priority, assignee), so that I have full context about the task.
14. As an internal employee, I want the task detail view to display enriched data pulled from the external database alongside Camunda variables, so that I have all business context in one place.
15. As an internal employee, I want to see a rendered form in the task detail view, so that I can fill in the required information to complete the task.
16. As an internal employee, I want the form to be pre-populated with existing task variables and external data, so that I do not have to re-enter information the system already holds.
17. As an internal employee, I want to see a read-only BPMN process diagram in the task detail view with my current task highlighted, so that I understand where in the process I am acting.
18. As an internal employee, I want to see a clear error message when the external database is unavailable, so that I know the task detail cannot be safely displayed rather than seeing incomplete data.
19. As an internal employee, I want to claim an unassigned task with a single action, so that I can take ownership of it and it moves to my "My Tasks" tab.
20. As an internal employee, I want to unclaim a task assigned to me, so that I can return it to the available pool if I cannot action it.
21. As an internal employee, I want to submit the task form to complete the task, so that the business process can continue to the next step.
22. As an internal employee, I want to see validation feedback on the form before submission, so that I know which fields are required or incorrect.
23. As an internal employee, I want the form submission to be rejected with a clear message if Camunda reports a validation error, so that I can correct my input.
24. As an internal employee, I want a loading state while the task detail is being fetched, so that I know the application is working.
25. As an internal employee, I want a confirmation state after successfully completing a task, so that I know my submission was accepted before being returned to the task list.
26. As a system administrator, I want the application to work with both Camunda 8 SaaS and self-managed deployments, so that it can be adopted across different infrastructure configurations.
27. As a system administrator, I want the application deployed on Kubernetes via Helm, so that it fits into our standard infrastructure and release process.
28. As a system administrator, I want all Camunda API tokens to remain on the BFF server and never be sent to the browser, so that credentials are not exposed to client-side code.

## Implementation Decisions

### Architecture

- The system is split into two deployable units: a **React frontend** and a **Spring Boot BFF**.
- The frontend communicates exclusively with the BFF over a REST API. It never calls the Camunda API or the external database directly.
- The BFF holds a single OIDC-authenticated session per user (cookie-based, managed by Spring Security). It exchanges the user session for a Camunda API token internally on each outbound Camunda request.
- The BFF abstracts the SaaS vs self-managed difference: both use the Camunda 8 Tasklist REST API, but token acquisition differs. The BFF handles both auth flows behind a configuration flag, presenting a unified interface to the frontend.

### Authentication & Session

- Spring Security handles the OIDC login flow for the BFF.
- On successful login, Spring Security issues a server-side session with a cookie returned to the browser.
- All BFF endpoints are session-protected. Unauthenticated requests return 401; the frontend redirects to the login route.
- The user's OIDC token claims (including group memberships) are forwarded to the Camunda Tasklist API as query filters where needed (e.g. candidate group filtering on the Available tab).

### BFF API Contract

The BFF exposes the following REST endpoints to the frontend:

- `GET /api/tasks` — returns a paginated, filtered, sorted task list. Query params: `tab` (mine|available), `processName`, `priority`, `sortBy`, `sortOrder`, `page`, `pageSize`.
- `GET /api/tasks/{taskId}` — returns aggregated task detail: Camunda task metadata + variables + external DB data + form schema + BPMN XML.
- `POST /api/tasks/{taskId}/claim` — claims the task for the logged-in user.
- `POST /api/tasks/{taskId}/unclaim` — unclaims the task.
- `POST /api/tasks/{taskId}/complete` — submits form variables to complete the task.

### BFF Data Aggregation

- For `GET /api/tasks/{taskId}`, the BFF:
  1. Fetches task metadata and variables from the Camunda Tasklist API.
  2. Extracts a key from the task variables (e.g. `customerId`, `caseId`) and queries the external database.
  3. Fetches the form schema linked to the task definition from Camunda.
  4. Fetches the BPMN XML for the process definition from Camunda.
  5. Merges all four payloads into a single response.
- If the external database is unreachable or returns an error, the BFF returns a 502 response. The frontend renders a hard error state — no partial data is shown.

### Camunda 8 Spring Boot Starter

- The Camunda 8 Spring Boot Starter is used for Camunda connectivity configuration and client setup.
- Tasklist API calls are made via the Tasklist REST API (HTTP client, not Zeebe gRPC).
- SaaS and self-managed auth modes are toggled via Spring Boot configuration profiles.

### Frontend Stack

- **React + TypeScript** — component language.
- **Vite** — build tool and dev server.
- **TanStack Router** — type-safe routing. Page number, filters, and sort order are stored as URL search params so task list state is bookmarkable and back-button friendly.
- **TailwindCSS 4.x + shadcn/ui** — styling and accessible UI primitives (dialogs, dropdowns, tables, pagination controls).
- **@bpmn-io/form-js** — renders Camunda form schemas. Form submission triggers the complete task API call.
- **bpmn-js** — renders BPMN process diagrams read-only with the current task's flow node highlighted.
- **Vitest** — unit and component testing.

### Task List Behaviour

- "My Tasks" tab: queries tasks assigned to the logged-in user's identity.
- "Available" tab: queries unassigned tasks where the user belongs to a candidate group, using group claims from the OIDC token.
- Polling interval is configurable; default 30 seconds. Polling re-runs the current query (including active filters/sort/page) and updates the list in place.
- Active tab, filters, sort, and page are reflected in the URL.

### Deployment

- The React app is built as a static bundle served by a lightweight container (e.g. nginx).
- The Spring Boot BFF runs as a separate container.
- Both are packaged as Helm charts and deployed to Kubernetes.
- Local development uses a Kind cluster with Camunda 8 installed via the official Helm chart.
- No multi-tenancy configuration in v1 — single tenant assumed.

## Testing Decisions

### What makes a good test

Tests should verify **external behaviour observable at a seam boundary**, not internal implementation details. A test should not need to change when a class is renamed or a method is refactored — only when the observable contract changes.

### Seam 1: BFF API contract (Spring Boot integration tests)

- Tests target the BFF's REST endpoints directly, treating the BFF as a black box.
- The Camunda Tasklist API is stubbed with **WireMock** — no real Camunda instance required.
- The external database uses a **test database** (e.g. H2 or a Testcontainers-managed instance) seeded with fixture data.
- Spring Security is configured in test mode with a pre-authenticated user carrying known group claims.
- Tests cover: task list pagination and filtering, task detail aggregation, claim/unclaim/complete happy paths, 502 response when external DB is unreachable, 401 for unauthenticated requests.
- This seam provides the highest confidence for the most critical behaviour: data aggregation correctness and API contract stability.

### Seam 2: Frontend component behaviour (Vitest + React Testing Library)

- Tests target React components and pages, mounting them with mocked BFF API responses (using `msw` or `vi.fn()` fetch mocks).
- Tests cover: tab switching, task list rendering with filters/sort/pagination, task detail form rendering and submission, error states (DB unavailable, task not found), claim/unclaim button interactions, loading states.
- Tests assert on rendered DOM output and user interaction flows, not on component internal state or implementation details.
- No tests reach the real BFF or Camunda — all network calls are intercepted.

## Out of Scope

- **Multi-tenancy** — all tasks are assumed to be in a single tenant. Tenant ID filtering can be added in v2.
- **Real-time updates (SSE/WebSocket)** — task list freshness is achieved via polling only. Push-based updates are deferred to v2.
- **Custom form rendering beyond form-js** — forms are rendered using Camunda's form-js library only. Custom-coded forms per task type are not supported in v1.
- **Variable-based search** — searching by task variable value is not supported. Full-text search on task names and process names only.
- **Task reassignment** — managers reassigning tasks to other users is not part of v1.
- **Notifications** — no email, push, or in-app notifications for new task assignments.
- **Audit trail / history** — completed or cancelled tasks are not shown. The UI shows active tasks only.
- **Mobile / responsive design** — the UI targets desktop browsers. Responsive layout is not a v1 requirement.
- **Process start / ad-hoc task creation** — users can only action existing tasks; they cannot start new process instances from the UI.

## Further Notes

- The BFF's aggregation key (the field in Camunda task variables used to query the external DB) should be configurable per process/task type, not hardcoded. This allows multiple process types with different key fields to share the same BFF without code changes.
- form-js and bpmn-js are `@bpmn-io` libraries maintained by Camunda. They are embeddable in React but are not React-native — wrapping them in React refs/effects is the standard integration pattern.
- The Camunda 8 Tasklist REST API supports cursor-based pagination. The BFF should map this to the page-number model expected by the frontend.
- For SaaS deployments, the BFF must handle Camunda's OAuth2 client credentials token refresh transparently — tokens expire and must be renewed without user interaction.
