# Docker

A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably across multiple environments. Docker is a tool to build and run these containers.

This guide covers how to build and run containers well: image construction, security, and Compose configuration. It applies wherever containers run, including CI.

It does not tell you whether to run your service in a container while developing it. That is a separate decision, and the [local development patterns guide](local_development_patterns.md) sets out the options and our recommended defaults. The rules any approach has to satisfy are in the [local development standards](../standards/local_development_standards.md).

## More information

[Docker introduction on docker.com](https://www.docker.com/resources/what-container)

## Terminology

`Dockerfile` - set of instructions for building a Docker image  
`Image` - a constructed set of layered Docker instructions  
`Container` - a running instance of an image  
`Compose file` - a `compose.yaml` file describing how to build and run one or more services

> **Docker Compose v1 has reached end of life.** Use the Compose v2 plugin, invoked as `docker compose` (with a space), not the standalone `docker-compose` binary. The canonical Compose filename is `compose.yaml`, and the top-level `version:` key is obsolete and should be omitted.

## Base images

Defra publishes hardened base images that provide a non-root user, CA certificates, and the debugging tooling needed for local development. 

These images are scanned for vulnerabilities daily using [Trivy](https://github.com/aquasecurity/trivy) and [Grype](https://github.com/anchore/grype).

Build on these rather than the raw upstream images:

- [defra-docker-node](https://github.com/DEFRA/defra-docker-node) - Node.js (`defradigital/node` and `defradigital/node-development`)
- [defra-docker-dotnetcore](https://github.com/DEFRA/defra-docker-dotnetcore) - .NET (`defradigital/dotnetcore` and `defradigital/dotnetcore-development`)
- [defra-docker-python](https://github.com/DEFRA/defra-docker-python) - Python (`defradigital/python` and `defradigital/python-development`)

Always pin the base image version and never depend on `latest`. Enable Dependabot for the `docker` ecosystem so version bumps arrive as pull requests. The READMEs linked above explain how, including a caveat about `ARG` in `FROM` lines.

## Dockerfile guidance for each base image

The detail that depends on the runtime lives in the README of each base image repository, next to the example Dockerfile it describes, so that it changes in step with the images:

| Runtime | Guidance and example Dockerfile |
| --- | --- |
| Node.js | [defra-docker-node README](https://github.com/DEFRA/defra-docker-node#building-a-service-on-these-images) and [`examples/`](https://github.com/DEFRA/defra-docker-node/tree/main/examples) |
| .NET | [defra-docker-dotnetcore README](https://github.com/DEFRA/defra-docker-dotnetcore#building-a-service-on-these-images) and [`example/`](https://github.com/DEFRA/defra-docker-dotnetcore/tree/main/example) |
| Python | [defra-docker-python README](https://github.com/DEFRA/defra-docker-python) and [`examples/`](https://github.com/DEFRA/defra-docker-python/tree/main/examples) |

They cover:

- multi-stage builds with `development` and `production` targets
- pinning the base image version, and Dependabot
- running as a non-root user
- read-only application files in the production stage (and why not in the development stage)
- `.dockerignore`
- bind mounting source for reload
- attaching a debugger to a process in a container

The rules that apply whichever runtime you use are:

- **Use multi-stage builds.** A production image does not need dev dependencies, test files or a watch command, whereas a development image does.
- **Run as a non-root user.** Containers are not trust boundaries.
- **Make application files read-only in the production stage.** A running process should not be able to modify its own code. Leave the development stage writable.
- **Have a `.dockerignore`.** It is a security control as well as an optimisation. At a minimum exclude `.git`, `.env`, local dependency and build output, and test files that are not needed in the image.
- **Set `TZ`** so container timestamps match the expected timezone.

## Docker Compose

Use Compose for running containers locally and on build agents, even for a single service. It gives you one declarative, version-controlled definition of how to build and run the service rather than a long `docker run` command to remember.

Use Compose to:

- run backing dependencies (databases, caches, message brokers, emulators) alongside an application running on the host
- run the full stack locally, including the application container, to check it behaves as it will when deployed
- stand up a multi-service environment in CI, for example for end-to-end or contract tests

For integration tests that only need a dependency started and stopped per test run, prefer [Testcontainers](#running-tests) over a test-specific Compose file.

Use a single `compose.yaml` per repository. Older services may split configuration across many files (`docker-compose.override.yaml`, `docker-compose.test.yaml`, `docker-compose.test.watch.yaml`, and so on), which drift out of sync and are hard to reason about. Compose v2 profiles remove the need for most of these.

### One file with profiles

Put the application service behind a profile so that `docker compose up` starts only the backing dependencies, and the full stack starts on demand:

```yaml
services:
  my-service:
    profiles: ["app"]
    build:
      context: .
      target: development
    ports:
      - "3000:3000"
      - "9229:9229"
    env_file:
      - .env
    environment:
      REDIS_HOST: redis
    depends_on:
      redis:
        condition: service_healthy
    volumes:
      - ./src:/home/node/src
    networks:
      - my-network

  redis:
    image: redis
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - my-network

networks:
  my-network:
    driver: bridge
    name: my-network
```

Start dependencies only, or the whole stack:

```bash
docker compose up -d                 # start dependencies only (Redis here)
docker compose --profile app up -d   # start dependencies and the application
```

Gating the app behind `profiles: ["app"]` supports the common local workflow of running the app itself on the host (or in your IDE) while its dependencies run in containers, and still lets an orchestration repo bring up the whole stack with `--profile app`.

### Layer environment variables

Keep one set of developer values in `.env` and override only what has to change inside a container. Compose reads `env_file` first, then applies `environment`, which takes precedence:

```yaml
    env_file:
      - .env                       # every developer-supplied value, e.g. REDIS_HOST=localhost
    environment:
      REDIS_HOST: redis            # overridden, because inside Docker the dependency is on its service name
```

In practice only a handful of values need overriding, almost always hostnames and ports, because the same dependency is reached at `localhost` from the host and at its Compose service name from inside the network.

The same `.env` serves both modes. When the application runs on the host, its runtime loads the file directly rather than Compose loading it, so there is a single place to set a value regardless of where the application runs.

This removes the old pattern of duplicating every variable across a base file and an override file. Keep `.env` out of source control and out of images by listing it in both `.gitignore` and `.dockerignore`, and commit a `.env.example` instead.

### Health checks and start ordering

Give each dependency a `healthcheck` and make the app `depends_on` it with `condition: service_healthy`. Without this, the app can start before the dependency is ready and fail to connect:

```yaml
  postgres:
    image: postgres:16.6
    environment:
      POSTGRES_DB: my_database
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d my_database"]
      interval: 10s
      timeout: 10s
      retries: 5

  my-service:
    image: my-service
    depends_on:
      postgres:
        condition: service_healthy
```

Where a service is a one-off script that must finish before another service starts (for example a database migration), use `condition: service_completed_successfully` instead:

```yaml
  my-service:
    depends_on:
      migrate:
        condition: service_completed_successfully
```

### Set image and container names

If you do not set an image or container name, Compose derives one from the project and service names, which can be unpredictable. Set them explicitly where you need to reference the container later:

```yaml
services:
  my-service:
    image: my-service
    container_name: my-service
```

### Isolate projects to avoid collisions

Compose derives network, volume and container names from the project name, which defaults to the directory name. On a build agent running several pipelines, or a machine running two branches of the same service, that causes collisions.

Set the project name explicitly with `-p` so each run gets its own network and volumes:

```bash
docker compose -p my-service-${PR_NUMBER}-${BUILD_NUMBER} up -d
```

Use whatever unique values your CI platform provides. Container names interpolate the same variables if you set them explicitly:

```yaml
services:
  my-service:
    container_name: my-service-${PR_NUMBER}-${BUILD_NUMBER}
```

### Avoid port conflicts

When running multiple services locally, each must bind to a unique host port. Map container ports to different host ports per service, and do the same for dependency containers:

```yaml
# service 1
ports:
  - "3000:3000"
  - "9229:9229"

# service 2
ports:
  - "3001:3000"
  - "9230:9229"
```

Do not expose ports on containers used only in CI, as they may conflict with ports already in use on the build agent.

### Bind mount source for reload

Where the application itself runs in a container during development, mount only the source you want watched so changes are picked up without a rebuild. Do not bind `node_modules` (or `bin` and `obj` for .NET), because the host and the image can hold different platform binaries. A rebuild is still needed when dependencies change. That is the main cost of running the application in a container, and it is worth being upfront about it when choosing an approach.

The mount target depends on the working directory set by the base image. See the [Node.js](https://github.com/DEFRA/defra-docker-node#bind-mount-source-for-reload) and [.NET](https://github.com/DEFRA/defra-docker-dotnetcore#bind-mount-source-for-reload) READMEs.

### Preserving database volumes

Integration tests that run against a containerised database write and delete data. To keep test data separate from local development data, declare the persistent volume only where you want persistence rather than in a shared base definition. For most repositories, prefer [Testcontainers](#running-tests) for integration tests, which gives each run a fresh, isolated database with no volume management at all.

### .dockerignore

Every service should have a `.dockerignore`. It is a security control as well as an optimisation, and keeps `.git`, `.env`, local dependencies and build output out of the image. See the [Node.js](https://github.com/DEFRA/defra-docker-node#dockerignore) and [.NET](https://github.com/DEFRA/defra-docker-dotnetcore#dockerignore) READMEs for the minimum contents and an example.

## Running tests

For integration tests that need real infrastructure, prefer [Testcontainers](https://testcontainers.com/) over a test-specific Compose file. The test process starts and stops the container itself, so each run gets a fresh, isolated dependency and the same code path runs locally and in CI. There are no `docker-compose.test*.yaml` files to keep in sync and no shared volumes to reset.

Tests need a running Docker daemon, but do not need `docker compose up` first.

See the [local development patterns guide](local_development_patterns.md) for the full pattern, including container lifecycle, database migrations and wait strategies.

## Debugging in a container

Where the application runs on the host, debug it directly with a normal launch configuration. Where you need to debug a process running inside a container, use an attach configuration.

Commit debug configurations to `.vscode/launch.json` so they work from a clean clone. Working out an attach configuration individually is the main reason developers stop using a debugger on container-first services.

The configuration depends on the runtime, so it is documented with the base images:

- **Node.js**: the inspector must be bound to all interfaces (`node --inspect=0.0.0.0`) and `localRoot`/`remoteRoot` must map correctly. See [Debugging in VS Code](https://github.com/DEFRA/defra-docker-node#debugging-in-vs-code).
- **.NET**: debug with `vsdbg`, which is already installed in `defradigital/dotnetcore-development`. See [Debugging in a Linux container](https://github.com/DEFRA/defra-docker-dotnetcore#debugging-in-a-linux-container) for VS Code and Visual Studio.

When running several services together, give each a unique host debug port (for example 9229, 9230, 9231) mapped to the container's debug port, so you can attach to more than one at a time.

## Windows Git Bash

Git Bash may not correctly interpret volume paths when running Docker Compose on Windows. To avoid this, add the following to the `.bashrc` in the home directory of the user running Git Bash:

```bash
# --- Make Docker work nicely in Git Bash ---

# Prevent MSYS from mangling paths
__docker_env() {
  MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*' "$@"
}

# Wrapper for docker.exe
docker() {
  local needs_winpty=
  for a in "$@"; do
    [[ "$a" == "-it" || "$a" == "-i" || "$a" == "-t" ]] && needs_winpty=1
  done

  if [[ -n "$needs_winpty" ]] && command -v winpty >/dev/null 2>&1; then
    __docker_env winpty docker.exe "$@"
  else
    __docker_env docker.exe "$@"
  fi
}
```

## References

- [local development patterns](local_development_patterns.md) - choosing how to run and test a service locally
- [local development standards](../standards/local_development_standards.md) - the rules any local setup must meet
- [container standards](../standards/container_standards.md) - Defra container requirements
- [defra-docker-node](https://github.com/DEFRA/defra-docker-node) - Defra Node.js base images
- [defra-docker-dotnetcore](https://github.com/DEFRA/defra-docker-dotnetcore) - Defra .NET base images
- [defra-docker-python](https://github.com/DEFRA/defra-docker-python) - Defra Python base images
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Testcontainers](https://testcontainers.com/)
