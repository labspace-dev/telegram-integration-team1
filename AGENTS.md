# Instructions for AI coding agents

## Project intent

This repository is a deployment and development shell for a future Telegram API
integration. The product purpose, programming language, application framework,
and Telegram integration approach have not been selected yet.

- Do not assume or introduce an application language, framework, Telegram
  library, or product behavior without a task explicitly choosing it.
- Keep the container setup independent of the eventual application toolkit
  where practical. The current static page is only a smoke test.
- Ask for clarification when a requested change depends on an undecided product
  or technology choice. Otherwise, make the smallest reversible change.

## Working agreements

- Read the relevant code and documentation before changing them. Preserve
  existing user changes and keep changes focused on the request.
- Prefer simple, maintainable solutions; avoid speculative features and
  dependencies.
- Validate external input at system boundaries and handle errors explicitly.
- Never commit credentials, tokens, or real environment files. Use environment
  variables or a secure secret store; document required variable names without
  secret values.
- Keep Docker services least-privileged and expose only ports needed for the
  requested behavior.
- Update the relevant documentation when setup or operating behavior changes.
- Run the smallest relevant checks and report what was and was not verified.

## Docker workflow

- `docker compose up --build` starts the local development container.
- Compose mounts `site/` into the web root, so edits are served without
  rebuilding the image; refresh the browser to see them.
- Set `PORT` to change the published host port. The default published port is
  `8080`; Docker publishes it on all host interfaces unless configured
  otherwise.
- The standalone image copies the smoke-test page at build time. Rebuild that
  image after changing its contents.

## Project standards

Use [DEVELOPMENT.md](DEVELOPMENT.md) as supplementary guidance where applicable.
It defines server-side engineering standards for the future Telegram
integration without selecting a programming language, framework, or Telegram
update-delivery model.
