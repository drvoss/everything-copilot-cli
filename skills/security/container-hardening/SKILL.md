---
name: container-hardening
license: MIT
description: Use when writing, reviewing, or releasing a Dockerfile or OCI image — pin the base by digest, build multi-stage onto a minimal base, run as a non-root user with dropped capabilities, keep secrets out of layers, scan the image, and prove it still starts under those limits before publishing.
metadata:
  category: security
  agent_type: general-purpose
---

# Container Hardening

`security-scan` reviews source and dependency manifests. An image adds its own attack surface: the
base distribution, every layer you copied in, the user it runs as, and the kernel privileges it keeps.
This skill hardens that surface and checks that the hardened image still works.

## When to Use

- Writing a new `Dockerfile` or `Containerfile`, or reviewing one in a pull request
- Before publishing an image to a registry or promoting a tag to production
- A scanner, base-image update, or security review reports vulnerabilities or misconfiguration in an image
- Changing the base image, the runtime user, or the privileges a container is started with

## When NOT to Use

| Instead of container-hardening | Use |
|--------------------------------|-----|
| Dependency CVEs in the application's own lockfile | `security-scan` |
| A token or key already committed to the repository | `secret-detection` |
| Dev container startup speed or Codespaces machine sizing | `github-codespaces-efficiency` |
| Supply-chain integrity of agent skills and plugins | `agent-supply-chain` |

## Prerequisites

- A container build tool (Docker, Podman, or BuildKit) and the image's build context
- An image scanner such as Trivy or Grype, and optionally Hadolint for Dockerfile linting
- The command and port the service needs to start, so the hardened image can be smoke-tested

## Workflow

### 1. Pin the Base and Build in Stages

- Pin the base image by digest (`FROM image:tag@sha256:...`), not by a moving tag alone, and record
  how the digest gets updated (a scheduled rebuild or a dependency bot)
- Compile and install build tools in a builder stage; copy only the runtime artifacts into a minimal
  final stage (distroless, `-slim`, or `scratch` for static binaries)
- Keep a `.dockerignore` that excludes `.git`, local env files, and test data from the build context

### 2. Drop Privileges in the Image

```dockerfile
FROM golang:<version>@sha256:<digest> AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot@sha256:<digest>
COPY --from=build --chown=65532:65532 /out/app /app
USER 65532:65532
ENTRYPOINT ["/app"]
```

- Set a numeric non-root `USER`; a name alone cannot be checked by `runAsNonRoot` policies
- Do not install shells, package managers, or debuggers in the final stage unless the service needs them
- Make application files read-only to the runtime user; write only to declared volumes or `/tmp`

### 3. Keep Secrets Out of Layers

Files added with `COPY` or `ADD` stay in their layer, `ENV` values are stored in the image
configuration, and an `ARG` value used by a build step can show up in the image history or build
provenance. Pass build-time credentials with BuildKit secret mounts
(`RUN --mount=type=secret,id=npm_token ...`), never as `ARG` or `ENV`, and do not copy `.env` files.
Deleting a file in a later layer does not remove it from earlier ones.

### 4. Lint and Scan

```bash
set -e
hadolint Dockerfile
docker build -t app:candidate .
trivy image --scanners vuln,misconfig --image-config-scanners misconfig \
  --severity HIGH,CRITICAL --exit-code 1 app:candidate
trivy image --scanners secret --image-config-scanners secret \
  --severity UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL --exit-code 1 app:candidate
```

`--exit-code 1` is what makes the scan fail the build; without it Trivy exits 0 even when it finds
something. `--image-config-scanners` adds the image configuration (`ENV`, history) to the file scan.
The secret scan runs on its own with every severity listed: Trivy rates many secret rules MEDIUM or
LOW (a Slack webhook URL, an `age` secret key), so a `HIGH,CRITICAL` filter would let them through,
and naming the full list keeps a `TRIVY_SEVERITY` variable or `trivy.yaml` from narrowing it. Run the
two scans as separate CI steps (or under `set -e`) so that either one failing fails the build.
Grype (`grype app:candidate --fail-on high`) can replace the vulnerability part only; keep a secret
and configuration scan alongside it. Record exceptions with a
reason and an expiry instead of lowering the threshold. A clean scan covers known CVEs in packages
the scanner can see; it says nothing about the application's own logic.

### 5. Run with Least Privilege

Start the container the way production will, with privileges removed:

```bash
docker run --rm --read-only --tmpfs /tmp --cap-drop ALL \
  --security-opt no-new-privileges -p 127.0.0.1:8080:8080 app:candidate
```

Publishing to `127.0.0.1` keeps the port on this host only from Docker Engine 28.0.0 on; with older
releases, machines on the same network segment can still reach it. Check with
`docker version --format '{{.Server.Version}}'`.

Add back only the capabilities and writable paths the service proves it needs, and mirror the same
settings in the orchestrator manifest (`runAsNonRoot`, `readOnlyRootFilesystem`,
`allowPrivilegeEscalation: false`, dropped capabilities).

## Common Rationalizations

| Rationalization | Reality |
|-----------------|---------|
| "It's internal, root inside the container is fine" | A container escape or mounted volume turns root in the container into root on the host |
| "The tag is pinned, so the base is pinned" | Tags move; only a digest names the bytes you scanned |
| "We delete the credentials in the next layer" | Earlier layers keep the file; anyone who pulls the image can read it |
| "Scanner noise — raise the threshold" | Lowering the gate hides the next real finding; record a dated exception instead |

## Red Flags

- `USER root`, no `USER` line, or `--privileged` in run scripts and manifests
- `ARG`/`ENV` named `*_TOKEN`, `*_KEY`, or `*_PASSWORD`, or `COPY .env`
- `FROM image:latest` with no digest
- Compilers, `curl`, or package managers present in the final stage of a production image

## Verification

- [ ] `docker image inspect -f '{{.Config.User}}' app:candidate` shows a non-zero numeric UID
      (distroless images have no `id` binary to run)
- [ ] The scanner passes at the agreed threshold, with every exception dated and justified
- [ ] The secret and image-config scan passes, and `docker history --no-trunc app:candidate` shows no
      credentials in build commands (history lists commands, not file contents, so it supports the
      scan rather than replacing it)
- [ ] The service starts and answers its health check under `--read-only --cap-drop ALL`
- [ ] The base image reference in the Dockerfile includes a digest

If the hardened image fails to start or a privilege removal breaks a feature, keep the previous
image digest deployed, add back the single privilege or writable path the logs name, and rerun the
checks; do not promote a mutable tag that points at an untested build.

## Tips

- Distroless images have no shell; debug with an ephemeral debug container or a `:debug` variant, not
  by adding a shell to production
- Generate an SBOM at build time (for example `trivy image --format cyclonedx`) so later CVE
  disclosures can be matched against what you shipped
- Rebuild on a schedule even when the code has not changed; base images receive security fixes
