# Server Engineering Standards

## 1. Purpose and scope

This project is being prepared for a server-side Telegram API integration. Its
product purpose, programming language, application framework, Telegram library,
and update-delivery model (webhooks or polling) have not yet been selected.

These standards guide current and future server-side work without selecting a
stack. Do not introduce a language, framework, Telegram integration approach, or
product behavior unless the task or team has decided it. The current static
page is only a Docker environment smoke test, not the intended product UI.

## 2. Working approach

- Understand the requirements, constraints, and acceptance criteria before
  designing a change.
- Choose the simplest solution that satisfies the current need; avoid
  speculative features, dependencies, and abstractions.
- Keep changes focused, reviewable, and reversible. Preserve unrelated work.
- Separate application logic, transport/API handling, persistence, and
  configuration where those concerns exist in the chosen architecture.
- Make failure, retry, and operational behavior explicit.
- Follow established conventions and tooling for the language and framework
  selected by the team; do not impose frontend-specific or language-specific
  rules on this toolkit-neutral starter.
- Update documentation and validate the relevant behavior when a change affects
  setup, interfaces, or operations.

## 3. Implementation quality

### 3.1. Clarity and design

- Prefer clear control flow, early validation, and small functions with focused
  responsibilities. Avoid deeply nested logic and complex conditional
  expressions.
- Use explicit braces for control-flow blocks where the language supports
  them. Avoid nested ternary expressions.
- Use descriptive names and extract meaningful limits, timeouts, and protocol
  values into named constants when that improves clarity.
- Keep module interfaces small. Share abstractions only when they represent a
  real, stable responsibility.
- Avoid dead code, unused dependencies, commented-out implementations, and
  unnecessary comments.
- Follow the selected language's type system and static analysis. Model
  untrusted or unknown input safely rather than bypassing type checks.
- Use formatting, linting, and compiler checks provided by the chosen stack;
  resolve warnings introduced by the change.

### 3.2. Server boundaries and Telegram API

- Treat all network input, including Telegram updates and requests from
  downstream services, as untrusted. Validate and normalize it at the boundary
  before using it.
- Keep Telegram transport concerns separate from application behavior so that
  the eventual integration model can be changed without rewriting core logic.
- Do not choose webhooks, polling, a Telegram SDK, update types, or business
  behavior by assumption. Implement them only when requirements select them.
- Handle Telegram API errors, timeouts, rate limits, and transient network
  failures explicitly. Retry only when safe, with bounded policies appropriate
  to the operation; avoid duplicate side effects.
- Design handlers to safely cope with repeated or out-of-order updates when
  required by the selected delivery model and product behavior.
- If an HTTP API is added, define and validate its request/response contracts.
  Authenticate and authorize callers as appropriate; never rely on obscurity
  or network location alone for access control.

### 3.3. Configuration and operations

- Keep environment-specific configuration outside source code. Validate
  required configuration at startup and report actionable errors without
  revealing secret values.
- Store bot tokens, credentials, and other secrets only in environment
  variables or an approved secret manager. Commit templates with variable
  names and safe placeholders only; never commit real `.env` files.
- Use explicit, documented defaults only where they are safe. Keep a single
  authoritative source for each configuration value.
- Log useful operational context, but never log tokens, authorization headers,
  or unnecessary personal or message data. Use structured logs where supported
  by the selected stack.
- Apply bounded timeouts to external calls and resource use. Ensure shutdown
  and restart behavior does not silently lose work where that matters.
- Expose only required network ports and privileges. Document deployment
  requirements, including firewall, persistence, and secret configuration
  needs when applicable.
- Provide health/readiness checks when the selected service architecture and
  deployment environment need them; distinguish process health from dependency
  availability.

## 4. Testing

- Test observable behavior, contracts, input validation, error handling, and
  important edge cases.
- Keep tests deterministic and independent. Prefer testing public behavior over
  implementation details.
- Test external integrations at their boundaries; do not rely on live Telegram
  credentials or the production Telegram API in routine automated tests.
- Add regression coverage for defects when a focused, reliable test is
  practical.
- Use unit, integration, or end-to-end tests according to risk. Do not target a
  test count or coverage percentage at the expense of meaningful assertions.
- Store and run tests according to the conventions of the selected language
  and framework; no language or test framework is prescribed yet.

## 5. Security

- Keep bot tokens and other secrets out of source, images, logs, test fixtures,
  documentation, and error responses. Rotate any exposed credential promptly.
- Enforce least privilege for application credentials, operating-system
  permissions, and container configuration.
- Authenticate and authorize every protected operation. Validate input and
  avoid unsafe query, command, or output construction.
- Return only necessary data to callers. Do not expose stack traces, internal
  paths, credentials, or implementation details in externally visible errors.
- Minimize collection and retention of Telegram user or message data. Protect
  persisted data and logs according to its sensitivity and applicable
  requirements.
- Review dependencies for known vulnerabilities and update them deliberately.
- Apply rate limiting and abuse controls to externally reachable endpoints
  where appropriate.

## 6. Engineering principles

- **DRY:** keep shared rules and knowledge in one authoritative place without
  forcing unrelated code into an abstraction.
- **KISS:** prefer the clearest solution that meets the requirements.
- **YAGNI:** do not implement unconfirmed product behavior or future
  extension points.
- **SOLID:** use focused responsibilities and stable contracts where they
  make the system easier to change and test.
- Apply these principles pragmatically; correctness, security, and clarity take
  priority over rigid rules.

## 7. Definition of done

A change is complete when:

- it meets the agreed requirements without silently deciding unresolved
  product or technology choices;
- boundaries, configuration, errors, and security-sensitive behavior are
  handled explicitly;
- relevant tests and the selected stack's checks pass, or any unavailable
  checks are clearly reported;
- documentation is updated when setup, contracts, or operational behavior
  change; and
- no secrets, debugging artifacts, or unexplained warnings are introduced.
