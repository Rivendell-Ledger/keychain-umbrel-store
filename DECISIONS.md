# DECISIONS — Keychain Umbrel community app store

Status: Phase 2 complete, **not published**. Local repo only; no remote, no image push, no store registration.

Every rule below was checked against the Umbrel community store template, the current
`umbrel-apps` packaging skill, or the umbreld source — not guessed. Citations are pinned to the
commit that was read on 2026-12-12. Anything that could not be verified is listed under
"Unverified / judgment calls".

## Files in this repo

```
umbrel-app-store.yml
kingdom-keychain/
  umbrel-app.yml
  docker-compose.yml
  icon.svg                 placeholder icon
  gallery-1.svg            placeholder screenshot
  gallery-2.svg            placeholder screenshot
  gallery-3.svg            placeholder screenshot
  data/.gitkeep            empty bind-mount source for ${APP_DATA_DIR}/data
.gitignore
DECISIONS.md
```

`PUBLISH_GATE.md` is deliberately **not tracked** (listed in `.gitignore`): it contains local
paths and the secrets-scan output and is an internal gate artifact, not part of the store.

## Conventions verified

| # | Convention | What this repo does | Source (verified) |
|---|---|---|---|
| 1 | A community store is a repo with `umbrel-app-store.yml` at the root and one directory per app | Matches | [`umbrel-community-app-store` README](https://github.com/getumbrel/umbrel-community-app-store/blob/1b147ae7209f42ef37917a94af2d99cf5b77cc7d/README.md) |
| 2 | `umbrel-app-store.yml` has `id` (lowercase letters/dashes) and `name` | `id: kingdom`, `name: Kingdom Apps` | [template `umbrel-app-store.yml`](https://github.com/getumbrel/umbrel-community-app-store/blob/1b147ae7209f42ef37917a94af2d99cf5b77cc7d/umbrel-app-store.yml) |
| 3 | App directory name = app `id`; the id must start with the store id and a dash | `kingdom-keychain/` with `id: kingdom-keychain` | [skill, "Community App Stores"](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md); umbreld also filters manifests with `app.id.startsWith(meta.id)` ([`app-repository.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/app-repository.ts)) |
| 4 | `manifestVersion` is framework compatibility; `1` is the default | `manifestVersion: 1` | [skill, Manifest](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 5 | New packages declare `storage: {dataRoot: data}` so the data folder can be moved in umbrelOS 2.0 | Added; `dataRoot` is the only accepted value | [skill, Manifest](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md); umbreld requires the literal `data` ([`schema.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/schema.ts)); `manifestVersion: 1` + storage is used in the official store ([`activepieces/umbrel-app.yml`](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/activepieces/umbrel-app.yml)) |
| 6 | `port` is the host-facing app_proxy port; `APP_PORT` is the container's internal port | `port: 8086` (trial; 8085 at cutover), `APP_PORT: 8085` | [skill, Manifest / app_proxy](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 7 | `app_proxy` is an environment-only service; in umbrelOS 2.0 no proxy container runs | `app_proxy` has only `environment:` and no image | [skill, app_proxy](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md); umbreld reads it as gateway config ([`app-gateway.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/app-gateway/app-gateway.ts)) |
| 8 | `APP_HOST` is the Umbrel-injected container name `<app-id>_<service-name>_1` | `kingdom-keychain_web_1` | [template compose](https://github.com/getumbrel/umbrel-community-app-store/blob/1b147ae7209f42ef37917a94af2d99cf5b77cc7d/sparkles-hello-world/docker-compose.yml); umbreld forces this name ([`app.ts` patchComposeFile](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/app.ts)) |
| 9 | `PROXY_AUTH_ADD: "false"` disables Umbrel's login in front of the app | Set to `"false"` (Keychain has its own auth; phones/Tailscale cannot do a second Umbrel login) | [skill, app_proxy](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md); gateway defaults to auth unless the value is `false` ([`app-gateway.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/app-gateway/app-gateway.ts)) |
| 10 | Services run as `user: "1000:1000"` when the image supports it | Set; the image's built-in user is uid/gid 1000 anyway | [skill, Services](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 11 | Durable state is a bind mount under `${APP_DATA_DIR}/data/...` | `${APP_DATA_DIR}/data:/app/data` | [skill, Persistence](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 12 | Commit empty `${APP_DATA_DIR}/data` sources with `.gitkeep`; Umbrel strips them before runtime | `kingdom-keychain/data/.gitkeep` | [skill, Persistence](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md); install rsync excludes `.gitkeep` ([`apps.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/apps.ts)) |
| 13 | Images are prebuilt, public, multi-arch and pinned `tag@sha256:<manifest-list digest>` | `ghcr.io/CHANGE_ME/kingdom-keychain:4.3.0@sha256:000…0` — placeholder | [skill, Images](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 14 | No compose `build:` in a store package | None | [skill, Images](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 15 | Long-running services use `restart: on-failure` by default | Set | [skill, Services](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 16 | Community stores set `icon` and `gallery` to full URLs the developer hosts | Raw GitHub URLs into this repo (placeholder owner still `CHANGE_ME`) | [skill, Community App Stores](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 17 | Community stores set `submission` to the app's own repository | Store repo URL | [skill, Community App Stores](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |
| 18 | Manifest fields read by umbreld: `manifestVersion,id,name,tagline,category,version,port,description,website,support,gallery` (+ optional `icon,storage,…`) | All present | [`schema.ts` AppManifestSchema](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/schema.ts) |
| 19 | `category` is free text; the official store currently uses files/bitcoin/networking/media/developer/social/ai/automation/finance/crypto | `files` (same as Vaultwarden, another password manager) | observed across [`umbrel-apps`](https://github.com/getumbrel/umbrel-apps/tree/17c53ae198aa099f1a9dd435deb2d84752a04b45); no formal enum found |
| 20 | `version` is the upstream release version, not `latest` or a digest | `4.3.0` (source repo has no tags; badge in git log says v4.3) | [skill, Manifest](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md) |

## Answers to the five questions

### (a) How does umbreld mount the app data directory, and which uid does the container see?

- The store repo is cloned to `${UMBREL_ROOT}/app-stores/<cleaned-url>`, then `chown -R 1000:1000`
  and every `.gitkeep` is deleted ([`app-repository.ts` `atomicClone`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/app-repository.ts)).
- On install, umbreld creates `${UMBREL_ROOT}/app-data/<app-id>` and copies the package there with
  `rsync --archive --exclude ".gitkeep"`, preserving the 1000:1000 ownership
  ([`apps.ts` install](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/apps.ts)).
- The app is started **from the copy** in `app-data/<app-id>`, not from the store repo.
- Compose mounts `${APP_DATA_DIR}/data` (i.e. `${UMBREL_ROOT}/app-data/<app-id>/data`) at
  `/app/data` as a Docker bind mount. Because our manifest declares `storage.dataRoot: data`,
  umbreld rewrites that compose source to `${APP_DATA_ROOT}` at install/update time, which is the
  same folder by default and may point at an ext4 external drive if the user moves app data
  ([`app.ts` `redirectAppDataRootSource` / `patchComposeFile`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/app.ts)).
- The container process runs as uid **1000**, gid **1000**, because the service sets
  `user: "1000:1000"` and the image's user is also uid 1000. Verified in the Phase 1 run:
  `docker exec kc-test-vault id` → `uid=1000(kingdom) gid=1000(kingdom)`.

### (b) How does an app declare a fixed host port, and can 8085 be used?

- A fixed host port is the top-level integer `port:` in `umbrel-app.yml`. umbrelOS uses it to
  build the launch URL and serves the app there over HTTP and HTTPS; for an `app_proxy` app this
  is the proxy's host port, distinct from `APP_PORT` inside the container. The web UI must not
  publish raw `ports:` when `app_proxy` fronts it
  ([skill, Manifest / Networking](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/.agents/skills/umbrel-package-app/SKILL.md)).
- **8085 is a legal value.** It is already used by the official `gitea` package
  ([`gitea/umbrel-app.yml`](https://github.com/getumbrel/umbrel-apps/blob/17c53ae198aa099f1a9dd435deb2d84752a04b45/gitea/umbrel-app.yml)),
  so it is not reserved. Reserved/avoid: 80, 443, 2000, and 40000–49999 (VM forwards).
- On the target device, 8085 is currently bound by the **live non-Umbrel Keychain container**, so an
  app installed on 8085 would collide at bind time. Hence `port: 8086` for the trial install and
  8085 only at cutover after the old container is stopped.
- umbreld's install-time check only rejects a port promised to a VM
  (`machines.assertAppPortAvailable(manifest.port)`, [`apps.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/apps.ts));
  it does not pre-check other apps' manifest ports, so the operator must keep them unique.

### (c) Does Umbrel need a registry-pulled image, or will it accept a locally loaded one?

- **Registry-pulled.** `App.install()` calls `pull()`, which calls `pullAll()` on every compose
  `image:`, and that issues a Docker API `docker.pull` for each one
  ([`app.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/app.ts),
  [`docker-pull.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/utilities/docker-pull.ts)).
  A local-only image (`docker load`) with no registry behind its reference fails the pull and the
  install. `build:` is not supported in store packages.
- Therefore the Phase 1 image is a verification artifact only; Phase 4 must push a multi-arch
  image to GHCR and put its manifest-list digest in `docker-compose.yml`.

### (d) Can a community store be added through the Umbrel MCP, or only the UI?

- **UI only in practice.** The documented flow is App Store → ⋯ → Community App Stores → paste
  URL → Add, and only the owner account can do it
  ([umbrelOS support](https://umbrel.com/support/apps/how-to-add-a-community-app-store)).
- The Umbrel MCP server exposes no store-management tool: its app-store tools are
  `search_app_store` and `get_app_store_details` (official registry) plus `install_app`; nothing
  to list/add/remove repositories (enumerated with `umbrel_mcp.py` on 2026-12-12).
- In umbreld the operation is the owner-only tRPC mutation `appStore.addRepository`
  (`privateProcedure`, [`routes.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/routes.ts)).
  It could be called directly with an owner session cookie, but MCP does not proxy it.

### (e) Can a private GitHub repo serve as a store?

- **Not with the supported flow.** `addRepository(url)` stores the URL and immediately clones it
  with `isomorphic-git.clone({url, depth: 1, singleBranch: true})` and no auth provider or token
  option ([`app-store.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/app-store.ts),
  [`app-repository.ts`](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/app-repository.ts)).
  An unauthenticated clone of a private GitHub repo returns 404/auth failure, so the add fails.
- A token embedded in the URL (`https://<token>@github.com/owner/repo`) would technically be used
  by the clone and umbreld acknowledges repository URLs can contain credentials
  ([`routes.ts` comment](https://github.com/getumbrel/umbrel/blob/c7f382f5456fc5580cdc2660427b9c25acb83a0d/packages/umbreld/source/modules/apps/routes.ts)),
  but this is undocumented, stores the token in plaintext, and reuses it every 5-minute refresh.
  Not recommended and not used here. **Public repo** is the supported path.

## Unverified / judgment calls

1. **No live Umbrel install was performed.** The target device is off-limits for this task (no SSH, no
   state-changing MCP calls), so the manifest has not been exercised by umbreld itself. Port
   binding, icon rendering and data-directory permissions are verified from source only.
2. **`CHANGE_ME` owner.** `icon`, `gallery`, `website`, `repo`, `support`, `submission` and the
   compose image all contain `CHANGE_ME`; they must be replaced after the repo/registry owner is
   chosen. The gallery files are SVG placeholders, not screenshots; real PNG/WebP screenshots are
   expected before anyone else uses the store.
3. **Digest placeholder.** The compose image uses an all-zero sha256. It is syntactically valid
   (compose renders), but the real multi-arch manifest-list digest must replace it; publishing
   with the placeholder guarantees a failed pull.
4. **Version `4.3.0`** is inferred from the source repo's commit message ("badge v4.3"); the
   source repo has no tags, so the exact upstream release string is unconfirmed.
5. **`version: "3.7"`** is kept because the template and current official packages still carry
   it, but Docker Compose v2 prints "`version` is obsolete". umbreld ignores the key.
6. **Category taxonomy** has no published enum; `files` follows Vaultwarden and the largest
   observed group. If the store UI rejects it, `productivity` is not an existing value — choose
   from the observed list.
7. **Manifest validation is lenient.** umbreld's `validateManifest` currently validates only
   `storage` (the zod schema parse is a TODO), so a malformed manifest may be accepted at
   registry-read time and fail later. Do not treat "it loaded" as schema validation.
8. **Port 8085 vs. gitea** only matters if both apps are installed on the same device; gitea is
   not installed on the target device today.
9. **`PROXY_AUTH_ADD: "false"`** means anyone who can reach the app port gets Keychain's own
   login page directly, with no Umbrel gate. This is deliberate (phone clients, Tailscale URL),
   but it also means port 8086/8085 must not be exposed beyond the LAN/tailnet.
10. **Startup time.** The emulated arm64 container took ~25–35 s from start to listening under
    qemu; the 30 s healthcheck `start_period` is adequate there, and native Pi 4 startup should
    be faster. Re-check after the trial install.
11. **Build context.** The Phase 1 image was built from a scratch copy containing only
    `Dockerfile`, `requirements.txt`, `app/`, `frontend/` (11 files, 196 KB). The source repo has
    no `.dockerignore`; before any CI/GHCR build, add one (or keep using an explicit clean
    context) so `data/`, `backups/`, `archive/`, `deploy/`, `scripts/`, `systemd/`, `venv/`,
    `.env`, `*.db`, `*.key` and `__pycache__` can never enter the image.
12. **Standalone `docker compose config` fails by design.** `app_proxy` has no image (umbrelOS
    injects it), so plain compose reports "service app_proxy has neither an image nor a build
    context". The package was rendered for validation with a temporary `alpine` override; the
    volume source, `user`, ports and env were checked. yamllint: 0 errors (the only warnings are
    `document-start`, because Umbrel manifests omit `---`).
