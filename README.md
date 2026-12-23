# go-web-base

A [Copier](https://copier.readthedocs.io) template for a Go API and a
SvelteKit PWA with Google sign-in and Casbin RBAC, whose
server code lives in the `core/` Go module of this repository, which a
generated project imports instead of copying. The code began as
`andrewmyhre/huddle-go` at `v0.1.0` (commit `6028ffc`).

## What a generated project has

The Go code below is `core`, imported at the version pinned in the project's
`go.mod`. The project itself holds a small `cmd/<slug>/main.go` that calls
`app.Main` with its name, env prefix and cookie prefix, tests for the files it
owns, docs, deploy manifests, CI and the UI. See [core/README.md](core/README.md).

- A Go API on chi and Huma. Every route goes through `server.Register` with a
  typed `server.Permission`, `server.Public` or `server.Authenticated`, and an
  unchecked route fails `Build`.
- Google OIDC sign-in: browser-bound state taken with `GETDEL`, PKCE, a nonce,
  the ID token verified with go-oidc, and sessions in Redis rotated at sign-in.
- Casbin RBAC with project domains plus `global`, the example role graph in
  `roles.go` and `docs/roles.md` (six roles, edit them per project; core
  ships none), an admin bootstrapped from config, and users with no binding
  refused at sign-in.
- Optional feature modules (`app.Options.Features`), each switched on by a
  Copier question, that add routes,
  resources and role grants, migrations, settings and a log scope. See
  [features/example](features/example/README.md).
- `GET /me` and `POST /auth/logout`.
- A SvelteKit 2 / Svelte 5 PWA in `ui/`, whose API client is generated from the
  API's OpenAPI document (drift fails CI). Its reusable parts (account menu,
  avatar, side menu, API helpers, service worker policy) come from the
  `@andrewmyhre/web-base-ui` package in `packages/web-base-ui/`, pinned by
  URL in `ui/package.json`. See [packages/web-base-ui/README.md](packages/web-base-ui/README.md).
- Twenty optional UI styles (a Copier question; the default is the plain look), each restyling every component of the UI package in light and dark. See [docs/styles.md](docs/styles.md).
- Postgres via pgx, sqlc and goose. Redis via go-redis.
- zap logging with scopes `api`, `rbac`, `queue` and `agent`, for Loki, with a
  Grafana dashboard in `deploy/grafana/`.
- A Woodpecker pipeline: tests, lint, UI checks, BuildKit image builds, and
  `deploy-dev` with a `/health` and `/` smoke check.

## Use

For how projects are meant to build on the base over time (versioned
packages, feature toggles, what belongs where), read
[docs/consuming.md](docs/consuming.md).

Copier is pinned to **9.19.1**. Run it through `uvx`; nothing needs installing
beyond [uv](https://docs.astral.sh/uv/).

```sh
uvx copier@9.19.1 copy gh:andrewmyhre/go-web-base my-app
```

Later, to merge template changes into the project (a three-way merge against
the answers in `.copier-answers.yml`; commit first):

```sh
cd my-app
uvx copier@9.19.1 update
```

### Questions

| Question | Default | Used for |
|---|---|---|
| `project_slug` | none | binary, images, Deployments, ServiceAccount, dashboard |
| `project_name` | slug in title case | UI title, PWA manifest, prose |
| `github_repo` | `andrewmyhre/<slug>` | references to the repo |
| `go_module` | `github.com/<github_repo>` | `go.mod` and every import |
| `env_prefix` | slug in upper case, `-` as `_` | every `PREFIX_*` variable |
| `dev_host` | `<slug>-dev.immutablesoftware.dev` | ingress, redirect URI, docs |
| `dev_namespace` | `<slug>-dev` | dev environment |
| `registry` | `192.168.0.10:30500` | image names |
| `admin_sub` | empty | the global Admin's Google sub |
| `feature_example` | `false` | installs the `example` feature (see below) |
| `style` | `default` | the UI's visual style: `default` (the plain look) or one of twenty named styles (see [docs/styles.md](docs/styles.md)); one stylesheet import in `ui/src/routes/+layout.svelte` |

Each optional feature is a boolean question named `feature_<name>`, default
`false`. Answering `true` renders only the glue the feature needs: its import
and entry in `Features` in `main.go`, the module in `go.mod`, its setting in
`deploy/dev/api.yaml`, a line in the README and `llms.txt`, and its route in
`ui/openapi.json` and `ui/src/lib/api/openapi.d.ts`. With `false`, nothing of
the feature appears. To change it later:
`uvx copier@9.19.1 update -d feature_example=true`. See
[docs/consuming.md](docs/consuming.md#enabling-a-feature).

Two values are derived and never asked: the lower case of `env_prefix` names
the cookies (`<ident>_session`, `<ident>_oauth_state`), the Postgres user and
database, the Redis key prefixes and the root Go package; the first label of
`dev_host` is the Cloudflare subdomain.

## Per-project setup checklist

Nothing in a generated project works on the cluster until these are done.
Each one needs a human or an admin kubeconfig. `<slug>`, `<prefix>` and so on
are your answers.

1. **GitHub.** Create the repo and push the generated project. Leave
   Woodpecker for step 5: a push to `main` deploys, and that needs the
   namespace, secrets and data stores from steps 3 and 4.
2. **Google OAuth Web client.**
   - Authorized origin: `https://<dev_host>`.
   - Redirect URI: `https://<dev_host>/auth/google/callback`.
   - The OAuth consent screen's authorized domains must include the host's
     domain.
3. **Namespace, deploy token and secrets.** Add the project to
   `k8s-apps/projects/values.yaml` in the homelab repo, which creates
   `<slug>-dev` and its `deployer` account. That name is fixed, so keep the
   default `dev_namespace`. Then seal the secrets with `kubeseal` (controller
   `sealed-secrets-controller` in `kube-system`). The commands are in the
   generated `deploy/dev/README.md`:
   - `dev-services` (`postgres-password`, `redis-password`) in
     `<dev_namespace>`;
   - `<slug>-google-oauth` (`client-id`, `client-secret`) in
     `<dev_namespace>`.

   The template never ships a SealedSecret: each is encrypted for one cluster
   and namespace.
4. **One-time applies** from `deploy/dev`: Postgres and Redis, then check the
   deployer (`deploy/dev/README.md`, steps 3 and 4).
5. **Woodpecker.** Enable the repo (a new repo shows up after "Reload
   repositories" on the add-repository page) and add the deploy token as the
   secret `dev_deploy_token`, for push events only (`deploy/dev/README.md`,
   step 1). Then push to `main`, an empty commit if need be: the first
   pipeline builds both images and `deploy-dev` creates the API, UI and
   Ingress.
6. **Cloudflare route, DNS and Access app.** Needs Andrew's yes. The default
   zone is `immutablesoftware.dev`:

   ```sh
   python3 ~/.claude-test/skills/cloudflare-zero-trust/scripts/cf_ops.py \
     add-service "<project_name> Dev" <dev_subdomain>
   ```

7. **The admin.** Set `<prefix>_ADMIN_SUB` in `deploy/dev/api.yaml` to the
   owner's Google sub (digits, never an email). If you left `admin_sub` empty,
   nobody can sign in yet, so `/me` cannot tell you. Sign in once anyway: the
   refusal logs an `rbac` deny line whose `subject` is the sub.

   ```sh
   kubectl -n <dev_namespace> logs deploy/<slug>-api | grep '"decision":"deny"'
   ```

8. **Dependabot.** The generated `.github/dependabot.yml` opens weekly,
   grouped PRs for Go modules once it is on the repo's default branch. No
   setting is needed for these version updates; optionally enable Dependabot
   alerts and security updates under Settings, Code security. It does not
   touch `ui/`: UI changes come from `copier update`. See
   [docs/consuming.md](docs/consuming.md#keeping-up-to-date).

## Developing the template

- `copier.yml` holds the questions. `template/` is what gets rendered.
- Only files where a value varies are templated, and only those carry the
  `.jinja` suffix. Paths are templated too (`cmd/[[ project_slug ]]/`).
- The delimiters are `[[ ]]`, `[[% %]]` and `[[# #]]`, not Jinja's defaults:
  Svelte's `{#if}` is a Jinja comment opener, and Go uses `[%q]`. A YAML flow
  list of one templated value needs quotes (`["[[ project_slug ]]"]`), or
  `[[[` confuses the lexer.
- A generated project's tests need no Postgres or Redis: those tests live in
  `core/` and run against Woodpecker `services:` in this repository's own CI.
  The generated pipeline therefore has no test services and no secrets.
- A generated project's `go.mod` requires a published core release, and
  `template/go.sum` carries its hash. Both are set by the release script below,
  because a release has to exist before it can be hashed.

### Releasing

Core, every feature module, the UI package and the template share one version
number (lockstep). Core is tagged `core/vX.Y.Z` (the Go convention for a module
in a subdirectory), each feature `features/<name>/vX.Y.Z`, the UI package is a
GitHub release `ui/vX.Y.Z`, and the template is tagged `vX.Y.Z`, one commit
later, once it pins them all. From a clean, green `main`:

```sh
scripts/release.sh v0.3.0
```

The script tags and pushes `core/v0.3.0`, waits until `proxy.golang.org`
serves it, then builds, tests and packs `packages/web-base-ui` at `0.3.0`
(`pnpm pack`, from a copy, so `main` stays at version `0.0.0`) and creates the
GitHub release `ui/v0.3.0` with `andrewmyhre-web-base-ui-0.3.0.tgz` attached,
using your `gh` login. No registry is involved, and the repository is public
so consumers need no GitHub credential: generated projects depend on the tarball's download URL,
`https://github.com/andrewmyhre/go-web-base/releases/download/ui%2Fv0.3.0/andrewmyhre-web-base-ui-0.3.0.tgz`.
On a `release/v0.3.0` branch it then makes `features/example/go.mod` require
that core (the in-repo `replace` stays), commits that, tags and pushes
`features/example/v0.3.0` from that commit, and waits for the proxy to serve it
too. It pins the template to core, to each feature and to the UI URL, renders a
sample with every feature on to record `template/go.sum` (so it holds the
hashes of all of them) and `template/ui/pnpm-lock.yaml` (made by installing
that sample's UI against the real URL, then checked with `--frozen-lockfile`;
one lockfile serves every render, since a feature changes only `openapi.json`
and `openapi.d.ts`, not the UI's dependencies), and pushes the branch. Open a
PR from that branch and merge it with a merge commit, not a squash, so the
feature tag's commit stays in `main`'s history. Then tag the merge commit
`v0.3.0`. The tag's pipeline runs `release-check`, which builds and tests
samples with every feature off and on against the published modules with no
`replace` and a read-only `go.sum`, and `release-check-ui`, which installs
each sample's UI from the release URL with a frozen lockfile and runs its
checks.

Re-running the script skips what exists: the core tag, the feature tags and
the `ui/vX.Y.Z` release. Until the first release, the template pins the
`ui/v0.2.0` URL, which does not exist yet, and its `ui/pnpm-lock.yaml` does not
match; the pipeline's `ui` steps do not use either (below), and `release.sh`
fixes both.

Semver applies to core's exported Go API and to the `app.Options` and feature
contract. Before `v1`, a minor version may break them; say how in the release
notes. A feature module's version is the release's version, even when the feature did
not change, so a project that enables one always pairs it with the core of the
same release. Each feature module states the core it requires in its own
`go.mod`.

### Template CI

`.woodpecker.yml` renders `sample/` from the commit under test (with
`--vcs-ref HEAD`, since Copier otherwise renders the latest tag), then:

- sweeps it for `huddle` and for unrendered `[[ ]]` tags, with a control
  render using huddle answers that must bring the string back;
- in `sample/`, runs `go mod edit -replace github.com/andrewmyhre/go-web-base/core=../core`
  and `go mod tidy`, so the template is tested against the core in the same
  commit, then `gofmt`, `go vet` and `go test`;
- in `ui-package`, installs, builds, tests, type-checks and packs
  `packages/web-base-ui` (committed version `0.0.0`);
- in the `ui` step, points the sample's `@andrewmyhre/web-base-ui` dependency
  at that local tarball (`pnpm pkg set` to a `file:` path, then a non-frozen
  install, since the pinned release URL may not exist yet), so the template is
  tested against the UI package in the same commit, then runs `check:client`,
  `test`, `check` and `build`;
- checks that `.github/dependabot.yml` is rendered, parses as YAML and watches
  `gomod`, and that `.gitignore` lists `go.work`;
- does all of that twice, in parallel: `sample/` with every feature off (the
  defaults) and `sample-features/` with every feature on (steps `go` and `ui`,
  and `go-features` and `ui-features`). With a feature on, the Go step also
  replaces `github.com/andrewmyhre/go-web-base/features/<name>` with the
  in-repo path. A sweep fails the build if feature glue appears in `sample/`;
- on a `v*` tag, `release-check-ui` runs the same UI checks in the untouched
  samples with the pinned URL and a frozen lockfile;
- tests `core/` and `features/example` against real Postgres and Redis
  services.

The sample's own image build and deploy steps never run: Woodpecker reads only
the root `.woodpecker.yml`.

To run the same checks locally (the replace path is absolute because the
sample is outside this checkout):

```sh
uvx copier@9.19.1 copy --vcs-ref HEAD --defaults --trust . /tmp/sample \
  -d project_slug=sample-app -d github_repo=example/sample-app
cd /tmp/sample
go mod edit -replace github.com/andrewmyhre/go-web-base/core=/path/to/go-web-base/core
go mod tidy
test -z "$(gofmt -l .)" && go vet ./... && go test ./...
(cd /path/to/go-web-base/packages/web-base-ui && pnpm install --frozen-lockfile \
  && pnpm build && pnpm pack --pack-destination /tmp)   # makes /tmp/andrewmyhre-web-base-ui-0.0.0.tgz
cd ui
pnpm pkg set "dependencies.@andrewmyhre/web-base-ui=file:/tmp/andrewmyhre-web-base-ui-0.0.0.tgz"
pnpm install --no-frozen-lockfile
pnpm run check:client && pnpm test && pnpm check && pnpm build
```

### Regression control

The control render uses huddle answers (`project_slug=huddle-go`,
`env_prefix=HUDDLE`). It no longer reproduces `huddle-go` `v0.1.0`, because
that code moved into `core/`. What it proves now is that the sweep works: the
render must contain the string `huddle`, so a sweep that finds nothing in the
sample means the template is clean, not that the sweep is blind.

### Updating from an older template

A project generated at `v0.1.x` carries its own `config`, `db`, `server` and
the other packages. `copier update` to a core-based version deletes the files
the template no longer renders, then the project needs `go mod tidy` once
(and a `go.sum` line for core, once core is tagged). Edits the project made to
those packages are lost with them: move them upstream into `core/` first.

A project already on core `v0.2.0` also gains `roles.go` when it updates to
the template that adds feature support, and its `main.go` must pass
`Roles` and `Resources` to `app.Options`, because core no longer ships a role
graph. Copier renders `roles.go` and merges `main.go`; check the merge and run
`go test ./...`. `TestRolesMatchDocs` now compares `docs/roles.md` with
`roles.go`.

## Licence

go-web-base is licensed under the [Apache License 2.0](LICENSE), including the
`core` Go module, the `features/example` module and the
`@andrewmyhre/web-base-ui` package (`"license": "Apache-2.0"`). A project
generated from the template does not inherit this licence: the template renders
no `LICENSE` file and the generated `ui/package.json` is `private`, so the
project's owner chooses its licence.
