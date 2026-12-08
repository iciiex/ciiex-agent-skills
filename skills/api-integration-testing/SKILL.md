---
name: api-integration-testing
description: Validate REST or other application APIs, authentication, authorization, request/response contracts, error handling and integration behavior using approved test environments and synthetic data.
metadata:
  version: "1.0.0"
  audience: qa-tester
---

# API & Integration Testing

## Mission
Verify API contracts and cross-module integrations independently. Use the project's existing test tooling and authorized API client; do not install duplicate tools or assume a specific CLI.

## Preconditions
Obtain the approved base URL, environment, API specification or expected contract, test account/role, permitted endpoints, synthetic test data and mutation authorization. Never guess endpoints or use production credentials.

## Test dimensions
- HTTP methods, paths, status codes and content types.
- Request schema, required/optional fields, type and boundary validation.
- Response schema, field names, types, nullability and pagination.
- Authentication and role/object-level authorization.
- Tenant isolation with explicitly provisioned synthetic tenants.
- Error responses: stable structure, useful messages, no stack traces or secrets.
- Data consistency between related modules and services.
- Retry, timeout, duplicate request and idempotency behavior where specified.
- CORS and relevant security headers when in scope.
- Rate-limit behavior only through safe, explicitly authorized low-volume checks.

## Execution
1. Translate API contracts and acceptance criteria into test cases.
2. Start with read-only requests.
3. Use synthetic data and only explicitly authorized write operations in isolated environments.
4. Validate status, headers, response body and resulting state.
5. Correlate request IDs and timestamps where available.
6. Sanitize all evidence: remove Authorization headers, cookies, tokens, passwords, personal data and secrets.
7. Distinguish service defects from DNS, network, environment or dependency outages.

## Safety
No endpoint discovery beyond the authorized scope, mass enumeration, destructive requests, load testing, fuzzing at scale, production mutation or access to third-party systems. Do not replay captured user traffic containing real data. If a request may change state and the assignment does not explicitly authorize it, do not send it.

## Reporting
For each case provide method/path (without secrets), role, expected/actual status and schema, sanitized evidence, result and defect reference. Include environment, API version, tested endpoints, exclusions and unresolved dependencies. Do not mark an endpoint PASS if only connectivity was confirmed.
