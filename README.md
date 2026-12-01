# Family setup

Runs the family applications (Kaonty, Sakafoko, Tantam-Bola) on one machine of
the home network with Docker. The machine needs only Docker: no source code,
Java, Node.js or pnpm.

## How it works

Each application is published as one public Docker image on the GitHub
Container Registry. The image contains the built browser app and the Spring
Boot API; Spring Boot serves both.

| Image | Address on the home network |
| --- | --- |
| `ghcr.io/toki-niaina/kaonty` | `http://<machine>:3000` |
| `ghcr.io/toki-niaina/sakafoko` | `http://<machine>:3001` |
| `ghcr.io/toki-niaina/tantam-bola` | `http://<machine>:3002` |

[`compose.yaml`](compose.yaml) starts the whole family stack:

- one PostgreSQL 17 server with a separate database and user per application;
- the three applications;
- a Caddy proxy, the only service reachable from the network. On the Sakafoko
  and Tantam-Bola ports it forwards `/api/auth/*` and `/api/family/*` to
  Kaonty, so each browser app calls Kaonty on its own address: no CORS and no
  machine address to configure;
- a daily backup of each database into `./backups`, kept 14 days.

The stack uses plain HTTP inside the home network, so Kaonty's refresh cookie is
not marked `Secure` (`AUTH_REFRESH_COOKIE_SECURE=false`). Do not expose these
ports to the internet.

## Install on a machine

1. Install Docker: Docker Desktop on Windows and macOS, Docker Engine with the
   Compose plugin on Linux (`docker compose version` must work).
2. Create a folder (for example `family-deploy`) and copy into it
   [`compose.yaml`](compose.yaml) and [`.env.example`](.env.example) renamed
   to `.env`.
3. Fill in `.env`: every password with `openssl rand -hex 32` and
   `JWT_SECRET` with `openssl rand -base64 32` (any long random text works for
   passwords if `openssl` is missing). Keep `.env` private.
4. From that folder, start everything:

   ```sh
   docker compose up -d
   ```

   The first start downloads the images. The applications restart by
   themselves after a reboot of the machine.
5. Create the first administrator (prompts for a password):

   ```sh
   docker compose run --rm kaonty --kaonty.admin.operation=register --logging.level.root=OFF
   ```

   The administrator recovery file is stored in the private `kaonty-recovery`
   Docker volume. Copy it to a safe place outside the machine:

   ```sh
   docker compose cp kaonty:/recovery/admin-recovery-token ./admin-recovery-token
   ```

   To change the administrator password later:

   ```sh
   docker compose run --rm kaonty --kaonty.admin.operation=update-password --kaonty.admin.recovery-file=/recovery/admin-recovery-token --logging.level.root=OFF
   ```

6. Find the machine's address on the home network (for example in the router,
   `ip addr` on Linux, `ipconfig` on Windows) and open
   `http://<machine>:3000` to sign in to Kaonty and create family accounts.

## Operate

| Task | Command (from the deployment folder) |
| --- | --- |
| Status | `docker compose ps` |
| Logs of one app | `docker compose logs -f kaonty` |
| Update to the newest releases | `docker compose pull && docker compose up -d` |
| Apply a new `compose.yaml` | `docker compose up -d --force-recreate proxy` (the proxy does not reload its configuration by itself) |
| Stop / start | `docker compose stop` / `docker compose start` |

To pin a version, set `KAONTY_VERSION`, `SAKAFOKO_VERSION` or
`TANTAM_BOLA_VERSION` in `.env` (for example `1.2.0`), then run
`docker compose up -d`.

Restore a database from a backup (replace the database and the date):

```sh
docker compose stop sakafoko
docker compose exec -T postgres pg_restore -U postgres -d sakafoko --clean < backups/sakafoko-2026-12-01.dump
docker compose start sakafoko
```

`docker compose down -v` deletes the databases and the recovery volume: never
run it on the family machine.

## Publish a release

Each project is released on its own. Push a version tag from the project's
repository:

```sh
git tag v1.2.0
git push origin v1.2.0
```

The `Release image` GitHub Actions workflow runs the tests, then publishes
`ghcr.io/toki-niaina/<project>:1.2.0`, `:1.2` and `:latest` for `linux/amd64`
and `linux/arm64`. After the very first release of a project, open the
package settings on GitHub (profile → Packages → the image → Package settings)
and set its visibility to **Public**; GitHub creates new packages as private.

Release Kaonty first when a change also requires the other applications to
change (for example the access-token format).

## Test the stack locally

Build the images from each project's repository root, then use the `dev` tag:

```sh
docker build -t ghcr.io/toki-niaina/kaonty:dev .
```

Set `KAONTY_VERSION=dev` (and the others) in the deployment folder's `.env`
and run `docker compose up -d`.
