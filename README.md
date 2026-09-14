# Synodos Play

## Docker development sandbox

This project uses [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) to
run Codex in an isolated microVM. A project-local kit installs the pinned
[jonaswre/superpowers](https://github.com/jonaswre/superpowers) plugin when the
sandbox is created.

Sign in to Docker Sandboxes and store the OpenAI credential on the host:

```bash
sbx login
sbx secret set -g openai --oauth
```

Create the sandbox without attaching to it:

```bash
sbx create \
  --name synodos-play \
  --kit ./docker/sandbox-kit \
  codex .
```

Attach to Codex. The sandbox persists between sessions:

```bash
sbx run --name synodos-play
```

Confirm that Superpowers is enabled:

```bash
sbx exec synodos-play -- codex plugin list
```

Open a shell or stop the sandbox without deleting it:

```bash
sbx exec -it synodos-play bash
sbx stop synodos-play
```

Remove the sandbox and all of its persistent state:

```bash
sbx rm synodos-play
```
