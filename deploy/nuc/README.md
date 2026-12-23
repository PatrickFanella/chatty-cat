# Automatic production deploy on the production server

Every push to `main` runs the Verify workflow. Once its Go and frontend jobs
pass, the **Deploy to production** job deploys that commit to the production server. A deploy
restarts the service, which ends all in-memory sign-in sessions, so it is skipped
when nothing that ships in the release changed (for example a docs-only merge).

## How it works

1. **CI job:** connects to `onnwee@192.0.2.56` with the `NUC_DEPLOY_KEY`
   repository secret and passes no input. The production server's `authorized_keys` restricts that
   key to `restrict,from="192.0.2.0/24",command="/usr/local/bin/chatty-cat-autodeploy"`,
   so it can do nothing else. The host key is pinned in the workflow.
2. **`chatty-cat-autodeploy`:** runs as `onnwee`. It fetches `main` with the
   `subcult-agent` credential helper and requires both Verify push checks to have
   passed on that exact commit, waiting up to 10 minutes. It compares the commit
   with the live release's `baseCommit`:
   - If no path under `cmd/`, `internal/`, `web/` or `companion/` changed, nor
     `go.mod`, `go.sum`, `.go-version`, `NOTICE.md`, `LICENSE` or
     `scripts/build-release.py`, production stays as it is.
   - Otherwise it builds the release with `scripts/build-release.py` in a builder
     container (Node 24 with Go 1.27.4, as in the repository `Dockerfile`).
3. **`release.py`:** runs as root through `sudo`.
   - `install` copies the build into `releases/<name>` as root.
   - `prepare` writes a recovery checkpoint, builds the image from
     `Dockerfile.release` and starts it in an isolated staging container. Staging
     must pass readiness, and every packaged file must match the manifest.
   - `activate` switches `image.env` and `current` and waits for the container to
     report healthy. Any failure restores the previous image and release.
4. **Public check:** the autodeploy script confirms that https://chat.subcult.tv
   serves the new main bundle with matching bytes and that readiness returns 200.
   If not, it runs `release.py rollback`. It finishes with the read-only
   rollback guards.

A lock file allows one deploy at a time. Releases, images and recovery
checkpoints are kept; nothing is pruned automatically.

## Installed files on the production server

| Path | Owner | Source |
| --- | --- | --- |
| `/usr/local/bin/chatty-cat-autodeploy` | root, 755 | `deploy/nuc/chatty-cat-autodeploy` |
| `/usr/local/lib/chatty-cat-deploy/release.py` | root, 644 | `deploy/nuc/release.py` |
| `/srv/apps/projects/chatty-cat/Dockerfile.release` | onnwee, 644 | `deploy/nuc/Dockerfile.release` |
| `/srv/apps/projects/chatty-cat/build/` | onnwee | created by the script: clone, builder, temporary output |

The installed copies are not updated from the repository automatically. After
changing one of these files here, review it and install it again by hand, for
example:

```sh
sudo install -o root -g root -m 755 deploy/nuc/chatty-cat-autodeploy /usr/local/bin/chatty-cat-autodeploy
sudo install -o root -g root -m 644 deploy/nuc/release.py /usr/local/lib/chatty-cat-deploy/release.py
install -m 644 deploy/nuc/Dockerfile.release /srv/apps/projects/chatty-cat/Dockerfile.release
```

Hold `/srv/apps/projects/chatty-cat/deploy.lock` while you do this, so
`release.py` cannot run halfway through.

`Dockerfile.release` sets no application settings. `compose.nuc.yaml`,
`compose.m4.yaml` and `shared/app.env` set them for production, and `release.py`
sets them for the staging container.

Releases from before `03bc4ec` (November 13, 2026) used another binary and
setting names. The current files cannot stage them, and their images do not
start with the current settings, so do not roll back or redeploy to them.

## Operating it

- Deploy the current green `main` by hand: `chatty-cat-autodeploy` on the production server.
- Build and stage without activating: `chatty-cat-autodeploy --stage-only`. Delete
  the staged release, its checkpoint and its image afterwards.
- Roll back the live release:
  `sudo python3 /usr/local/lib/chatty-cat-deploy/release.py check <name>`, then
  `... rollback <name>`, where `<name>` is the target of `current`.
- Turn automatic deploys off: remove the `chatty-cat-actions-deploy` line from
  `~onnwee/.ssh/authorized_keys` on the production server. The CI job then fails and nothing deploys.
  The copy from before installation is in
  `~/.local/state/chatty-cat-autodeploy/authorized_keys.before-20261104`.
