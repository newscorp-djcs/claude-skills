# npm / yarn installs in a code repo's build (reference for `SKILL.md` → "Code repositories")

Read this when a code repo's build scripts run `npm`, `yarn` (or `npx`) against Artifactory. It is the
one place where the "script body must keep working unchanged" rule in the Code repositories table does
**not** hold: npm reads its credential from config, not from `$ARTIFACTORY_USR`/`$ARTIFACTORY_PSW`, so the
script needs a small addition that writes an `.npmrc` from the OIDC token.

Worked example: `ibd-cms-wordpress` `ci-cd/Jenkinsfile` + `ci-cd/jenkins_build.sh`. Background and other
tool recipes (pip, Maven, docker, twine, NuGet): the Jenkins Artifactory OIDC guide's "Tool Recipes".

**Status of this recipe:** verified on `ibd-cms-wordpress` (build 956 on `release/26.50`, `SUCCESS`): clean
`npm config list` (only the `~/.npmrc` block), global `npm install -g yarn`, then the build scripts (run
under `set -e`) through `yarn build:production`, then the publish stage's `scope: 'rw'` upload, with no
401/403. The pasted log did not include yarn's own install lines, so if a yarn install ever returns 401,
check that yarn is really resolving through the Artifactory registry (`registry.yarnpkg.com` URLs in
`yarn.lock` are rewritten to the configured registry by yarn 1) and try `_authToken=$ARTIFACTORY_PSW`
in place of `_auth`.

## When it applies

- A build script runs `npm install`/`npm ci`/`yarn install` (directly or via another script) and the repo
  resolves packages through Artifactory (look at `resolved` URLs in `package-lock.json`/`yarn.lock`:
  `.../artifactory/api/npm/<npm-virtual>/...`).
- Or the build fails with `403 Forbidden ... credential 'djsp-jenkins-ro' may not be used from this
  network ... Use OIDC instead`. That message means npm is still sending the agent's **stored** credential.

## Why a plain `.npmrc` is not enough

Jenkins agents can inject the stored reader credential as **environment variables**:
`NPM_CONFIG_//artifactory.dowjones.io/artifactory/api/npm/<npm-virtual>/:_authToken`, `NPM_CONFIG__AUTH`
and `NPM_CONFIG_REGISTRY`. npm and yarn give environment config priority over `~/.npmrc` and the project
`.npmrc`, so an OIDC-based `.npmrc` is silently ignored (`npm config list` shows `; overridden by env`).
The first name contains `/` and `:`, which is not a valid shell identifier, so `unset` cannot remove it;
`env -u` can.

## Jenkinsfile

Wrap the stage's `sh` in a `ro` binding (default variable names), outside any unrelated
`withCredentials`, and mint it in the stage that uses it (`ro` tokens last 30 minutes). Run the script as a
child process (`bash ./ci-cd/x.sh`): the recipe below `exec`s, which would replace a *sourced* shell.

```groovy
withArtifactoryOidcCredentials(scope: 'ro') {            // ARTIFACTORY_USR / ARTIFACTORY_PSW
    withCredentials([/* unrelated bindings stay as they were */]) {
        sh('''\
            ...
            bash ./ci-cd/jenkins_build.sh
        ''')
    }
}
```

If the stage runs in `docker.image(...).inside`, the binding may be inside it; its env vars reach `sh`.

## Build script (before the first npm/yarn command)

```bash
# 1. Strip agent-injected NPM_CONFIG_* (env config outranks ~/.npmrc).
if [ -z "$NPM_ENV_SCRUBBED" ]; then
    scrub_args=()
    while IFS= read -r -d '' kv; do
        name=${kv%%=*}
        case "${name^^}" in NPM_CONFIG_*) scrub_args+=(-u "$name") ;; esac
    done < <(env -0)
    exec env "${scrub_args[@]}" NPM_ENV_SCRUBBED=1 bash -e "$0" "$@"
fi

# 2. Never trace the token: Mask Passwords masks the raw token, NOT its base64 form.
case $- in *x*) XTRACE_WAS_ON=1 ;; *) XTRACE_WAS_ON=0 ;; esac
set +x

# 3. Lengths only; fail early if the OIDC binding is missing.
echo "ARTIFACTORY_USR length: ${#ARTIFACTORY_USR}, ARTIFACTORY_PSW length: ${#ARTIFACTORY_PSW}"
if [ -z "$ARTIFACTORY_USR" ] || [ -z "$ARTIFACTORY_PSW" ]; then
    echo "ERROR: ARTIFACTORY_USR/ARTIFACTORY_PSW not set" >&2; exit 1
fi

# 4. User-level .npmrc: outside the workspace (never in the build artifact), removed on exit.
NPM_REGISTRY_PATH="//artifactory.dowjones.io/artifactory/api/npm/<npm-virtual>/"
NPM_AUTH=$(echo -n "$ARTIFACTORY_USR:$ARTIFACTORY_PSW" | base64 | tr -d '\n')
( umask 077; { echo "registry=https:${NPM_REGISTRY_PATH}"
               echo "${NPM_REGISTRY_PATH}:_auth=${NPM_AUTH}"
               echo "always-auth=true"; } > "$HOME/.npmrc" )
unset NPM_AUTH
trap 'rm -f "$HOME/.npmrc"' EXIT
if [ "$XTRACE_WAS_ON" = 1 ]; then set -x; fi      # `if`, not `&&`: `[ ] && cmd` aborts under sh -e

npm config list      # auth shows as (protected); there must be NO "env" config block
```

`<npm-virtual>` comes from the lockfile `resolved` URLs (e.g. `dj-global-npm-virtual`).

## Verify

- Console shows `Artifactory OIDC token exchange: scope=ro ...`, then `ARTIFACTORY_USR length: ~50,
  ARTIFACTORY_PSW length: ~800`, then an `npm config list` containing only the `~/.npmrc` block.
- No 401/403, and no token or base64 blob anywhere in the log. If one leaked, tell the user to delete or
  redact that build's log.
- `tar tzf <artifact> | grep npmrc` is empty.
- Before pushing, `bash -n` the script and reproduce risky parts in a clean container
  (`docker run --rm amazonlinux:2023 bash -c '...'`).

## Common mistakes

| Mistake | Symptom / fix |
|---|---|
| `set +x` only in a *sub*script while the parent shell runs `sh -x` | base64(user:token) printed in the console log. Disable tracing in the shell that handles the token |
| Writing `~/.npmrc` but leaving agent `NPM_CONFIG_*` env vars | `403 ... Use OIDC instead`; `npm config list` shows `; overridden by env`. Scrub with the `env -u` re-exec |
| `unset NPM_CONFIG_//...` in bash | "not a valid identifier". Only `env -u` works |
| `exec` from a script the Jenkinsfile *sources* | replaces the Jenkins shell. Run it as `bash ./script.sh` |
| `[ "$X" = 1 ] && set -x` under `sh -e` | script exits when the test is false. Use `if ...; then ...; fi` |
| Minting once at the top of a long build | `ro` token (30 min) expires before npm runs. Mint in the stage that uses it |
| Blaming OIDC for the next failure | Once auth passes, unrelated breakage surfaces. Example: an unpinned `wp-cli.phar` 3.x downloads WordPress as a zip and needs `php8.3-zip` (2.x did not). Reproduce in a clean container before assuming |
