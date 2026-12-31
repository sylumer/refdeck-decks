---
theme: default
version: 1.0
tags: [docker, dockerfile, containers, reference]
plugins: [com.thoughtasylum.diagram, com.thoughtasylum.callout]
---

# Dockerfile Syntax Reference

Build-time instructions for the `Dockerfile` itself — how an image is assembled.

## Instructions, in typical order of appearance

| Instruction                     | Does                                                                                            |
| :------------------------------ | :---------------------------------------------------------------------------------------------- |
| `FROM image:tag`                | Base image this stage builds on. Must be the first instruction in a stage.                      |
| `ARG NAME=default`              | Build-time-only variable, available from the point it's declared onward                         |
| `ENV KEY=value`                 | Environment variable baked into the image, available at build **and** run time                  |
| `WORKDIR /path`                 | Sets (and creates, if needed) the working directory for subsequent instructions                 |
| `COPY src dest`                 | Copy files from the build context into the image                                                |
| `ADD src dest`                  | Like `COPY`, plus auto-extracts local tar archives and can fetch URLs                           |
| `RUN command`                   | Executes a command in a new layer at build time (installs, compiles, ...)                       |
| `EXPOSE port`                   | Documents which port(s) the container listens on (does not publish it — that's `docker run -p`) |
| <code>USER name&#124;uid</code> | Sets the user subsequent instructions and the container itself run as                           |
| `VOLUME ["/path"]`              | Marks a path as holding externally-managed data                                                 |
| `ENTRYPOINT [...]`              | The fixed command the container always runs                                                     |
| `CMD [...]`                     | Default arguments — to `ENTRYPOINT` if set, or the command itself otherwise                     |
| `LABEL key=value`               | Attaches arbitrary metadata to the image                                                        |
| `HEALTHCHECK CMD ...`           | Command Docker runs periodically to judge container health                                      |

## COPY vs ADD

{callout type="tip"}
Default to `COPY`. Reach for `ADD` only for its two extra tricks below — using it as a plain file copy is a common source of confusion since it silently auto-extracts.
{/callout}

|                                                   | `COPY` | `ADD`                                                                                                          |
|:--------------------------------------------------|:-------|:---------------------------------------------------------------------------------------------------------------|
| Copy local files/dirs                             | ✓      | ✓                                                                                                              |
| Auto-extract a local `.tar`/`.tar.gz` into `dest` | ✗      | ✓                                                                                                              |
| Fetch a remote URL as the source                  | ✗      | ✓ (but a `RUN curl`/`RUN wget` is generally preferred — it can download, use and delete the file in one layer) |

## ENV vs ARG

|                                    | `ARG`                                 | `ENV`                                                                              |
| :--------------------------------- | :------------------------------------ | :--------------------------------------------------------------------------------- |
| Available during `docker build`    | ✓                                     | ✓                                                                                  |
| Available in the running container | ✗                                     | ✓                                                                                  |
| Set from the CLI                   | `docker build --build-arg NAME=value` | not directly — bake a default with `ENV`, override at runtime with `docker run -e` |
| Typical use                        | Version pins, build flags             | Runtime config (paths, feature flags, ports the app reads)                         |

An `ARG` declared before the first `FROM` is only visible to `FROM` lines themselves; redeclare it inside a stage (`ARG NAME`) to use its value in that stage's instructions.

```dockerfile
ARG NODE_VERSION=26
FROM node:${NODE_VERSION}-alpine
ARG NODE_VERSION
ENV NODE_ENV=production
```

## ENTRYPOINT vs CMD

Both accept **exec form** (`["executable", "arg1"]` — runs directly, no shell, signals propagate cleanly) or **shell form** (`executable arg1` — runs via `/bin/sh -c`, so shell features like `$VAR` expansion work but `SIGTERM` goes to the shell, not your process).

| Set               | Not set      | Result                                                                                                            |
|:------------------|:-------------|:------------------------------------------------------------------------------------------------------------------|
| `ENTRYPOINT` only | `CMD`        | Runs `ENTRYPOINT`. In exec form, any args after the image name are appended to it; in shell form they are ignored |
| `CMD` only        | `ENTRYPOINT` | Runs `CMD` as the whole command; fully overridden by any command given to `docker run IMAGE ...`                  |
| Both              | —            | Runs `ENTRYPOINT`, with `CMD`'s items appended as its default arguments — overridable per-run                     |

```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]
```

`docker run myimage` → `python app.py --port 8080`. `docker run myimage --port 9090` → `python app.py --port 9090` (the run-time args replace `CMD`, not `ENTRYPOINT`).

{callout type="warning"}
Keep both in exec form. A shell-form `ENTRYPOINT` ignores `CMD` completely. With an exec-form `ENTRYPOINT`, a shell-form `CMD` is passed to it as the arguments `/bin/sh -c "..."`, which is rarely what you want.
{/callout}

## Multi-stage builds

Give each `FROM` a name with `AS`, then pull just the artefacts you need into the final stage with `COPY --from=stage_name`. Earlier stages (and everything they installed) never reach the final image — this is how a Go/Node/Rust build toolchain stays out of a production image.

```dockerfile
FROM golang:1.27 AS build
WORKDIR /src
COPY . .
RUN go build -o /out/app

FROM alpine:3.25
COPY --from=build /out/app /usr/local/bin/app
ENTRYPOINT ["app"]
```

{diagram}
flowchart LR
    A["FROM golang:1.27 AS build\n(compiler, source, build cache)"] -->|"COPY --from=build /out/app"| B["FROM alpine:3.25\n(final image)"]
    A -.discarded, not in final image.-> C[" "]
    style C fill:transparent,stroke-dasharray: 3 3
{/diagram}

## .dockerignore

Same syntax as `.gitignore`, sits next to the `Dockerfile`. Excludes paths from the build context sent to the daemon — smaller context means faster builds and avoids accidentally `COPY`ing secrets or bulky local artefacts.

```gitignore
.git
node_modules
*.log
.env
dist/
```

{callout type="note"}
Build-context exclusion happens before any `COPY`/`ADD` runs — an ignored (`.dockerignore`) path can't be copied into the image no matter what the Dockerfile says.
{/callout}
