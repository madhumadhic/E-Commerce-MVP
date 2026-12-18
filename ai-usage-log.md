# AI Usage Log

This log records completed work evidenced by the available project conversation.
Historical dates and complete historical Git diffs were not available, so they
are marked as unrecorded rather than inferred.

**Verification distinction:** “What I verified” records work the AI assistant
inspected or tests it executed. The conversation does not record the student
independently reviewing every generated change or rerunning the checks; this log
does not claim that they did.

| Date | Tool | Task | Files changed | What I verified | What I learned |
| --- | --- | --- | --- | --- | --- |
| Not recorded | Copilot SDK in VS Code | Requirements planning: product brief, user stories, and acceptance criteria | `docs/product-brief.md`, `docs/user-stories.md`, `docs/acceptance-criteria.md` | The documents were created to reflect requirements supplied in the conversation. No automated test was applicable; independent student review is not recorded. | Planning artifacts can make the MVP scope, user goals, and expected behavior explicit before implementation. |
| Not recorded | Copilot SDK in VS Code | Frontend development: product browsing and details, cart, checkout, API client, and confirmation UI | `client/src/App.tsx`, `client/src/pages/`, `client/src/components/`, `client/src/services/`, `client/src/types/`, `client/src/utils/`, and related tests. The complete historical per-file diff is unavailable. | The client test suite was run on 2026-12-18: 36 tests passed. Earlier session records also show client lint and build checks passed; those were not rerun for this log. A manual end-to-end journey is not recorded as verified. | The frontend owns display and in-session cart state; order confirmation should use the server response rather than fabricated data. |
| Not recorded | Copilot SDK in VS Code | Backend development: Express API, validation, error responses, product/order services, and models | `server/src/` routes, controllers, services, middleware, models, configuration, and tests. The complete historical per-file diff is unavailable. | The server test suite was run on 2026-12-18: 47 tests passed. Earlier session records show a server build passed. No live deployment was tested. | Backend validation and server-side price calculation are needed even when the browser validates forms and shows a cart total. |
| Not recorded | Copilot SDK in VS Code | Database integration: MongoDB access through Mongoose for products and orders | `server/src/config/database.ts`, `server/src/models/`, `server/src/services/`, and related tests; exact historical diff unavailable. | The API tests use mocked database operations. A live MongoDB persistence flow was not verified. | Mocked API tests can verify request and response behavior, but they do not prove connectivity or persistence against a live database. |
| Not recorded | Copilot SDK in VS Code | Testing: cart unit tests, API tests, and UI tests | `client/src/App.test.tsx`, `client/src/utils/*.test.ts`, `client/src/services/api.test.ts`, and `server/src/tests/` plus colocated server tests | Current assistant-run results: client 36/36 and server 47/47. A prior API-focused run reported 24/24. These are execution results, not evidence of independent student verification. | Focused tests cover cart rules, request validation, API behavior, and UI states; database mocks leave live integration as a separate check. |
| Not recorded | Copilot SDK in VS Code | Debugging/tooling investigation for the intentional error lab | `docs/bug-fixing-report.md`; no application defect was introduced or fixed | Git was found on an unborn `main` branch with project files untracked, preventing an isolated feature branch without first creating a baseline. No controlled defect was reproduced or fixed. | Establishing a safe Git baseline is a prerequisite for an isolated bug lab; an unreproduced bug must not be documented as fixed. |
| Not recorded | Copilot SDK in VS Code | Code review and selected approved fixes | `client/src/utils/cart.ts`, `client/src/utils/filterProducts.ts`, `client/src/components/ProductCard.tsx`, related client tests, server validation/CORS files and tests, package configuration, and `README.md`; complete historical diff unavailable | Earlier review work records selected fixes and passing test/build checks. The current Git repository has no commit baseline, so a complete change diff could not be inspected. | Review recommendations are not proof of correctness; changes still need targeted tests and an inspectable diff. |
| 2026-12-18 | Copilot SDK in VS Code | Security checklist review | No files changed for this review | The review identified that `GET /api/orders/:id` returns customer and delivery details without authentication or ownership checks. Current client and server test suites passed, but do not establish authorization. The dependency audit reported zero vulnerabilities. | Passing tests and a clean dependency audit do not prove the application secure; order access remains a privacy risk and needs an approved fix. |
| 2026-12-18 | Copilot SDK in VS Code | Project documentation: README and architecture note | `README.md`, `docs/architecture.md` | Package scripts, environment variables, API routes, frontend filtering, cart calculations, and order persistence were checked against the manifests and source. No application tests were run for these documentation-only changes. | Documentation should distinguish implemented behavior from planned behavior, including the browser-side catalog filters and mocked database tests. |

## Tool attribution and limitations

- The project context mentions OpenAI Codex, but the available work record does
  not verify any Codex-specific session or changes. The tasks above are
  attributed to the Copilot SDK in VS Code used for this work, not to Codex.
- The conversation records AI-generated code and assistant-run checks. It does
  not establish that the student personally reviewed or independently verified
  each change.
- A prior request supplied placeholders rather than an actual error report, so
  it did not result in a reproduced application bug or verified fix and is not
  logged as a completed debugging fix.
