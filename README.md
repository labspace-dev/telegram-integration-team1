# Telegram integration starter

This repository currently provides a Docker-based web server and a small
environment smoke test. The application purpose, programming language,
framework, and Telegram API approach are intentionally undecided.

## Start development

Requires Docker with the Compose plugin:

```sh
docker compose up --build
```

Open [http://localhost:8080](http://localhost:8080). The default published port
is `8080`; choose another host port with `PORT`, for example:

```sh
PORT=3000 docker compose up --build
```

Compose publishes the port on all host interfaces by default, so the service is
reachable through the server's IP when its firewall and hosting network allow
traffic to that port. To stop the service, press `Ctrl+C` and run
`docker compose down`.

The `site/` directory is mounted into the running container. Edit
`site/index.html` and refresh the browser; source changes do not require an
image rebuild.

## Build a standalone image

```sh
docker build -t telegram-integration-starter .
docker run --rm -p 8080:80 telegram-integration-starter
```

Docker's published port uses all host interfaces by default. Change the host
port or binding as needed for your deployment environment.

## Next steps

Before adding application code, agree on the product purpose, language,
framework, Telegram integration needs, and deployment requirements. See
[AGENTS.md](AGENTS.md) for instructions for AI coding agents and
[DEVELOPMENT.md](DEVELOPMENT.md) for supplementary engineering guidance.
