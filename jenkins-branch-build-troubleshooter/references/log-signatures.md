# Log signatures and what they prove

Behavior described here is for "Pipeline script from SCM" jobs using the Jenkins Git plugin
with its default build chooser.

## How the Jenkinsfile is read

| Log line | Meaning |
|---|---|
| `Obtained Jenkinsfile from git <url>` with no fetch or checkout before it | Lightweight read: the Jenkinsfile came straight from the remote, from the one configured branch. |
| `Lightweight checkout support not available, falling back to full checkout.` | Jenkins cloned or fetched into the controller's `<job>@script/<hash>` folder and chose a revision there. The "Lightweight checkout" box is ignored. |
| `Checking out Revision <sha> (<branch>)` **before** `[Pipeline] Start of Pipeline` | The commit the Jenkinsfile came from. |

**Lightweight reads only work with exactly one branch entry and no wildcard.** With several
entries, or a wildcard, Jenkins falls back to the full checkout every time, without warning
in the job configuration page.

## Which branch Jenkins chooses

With several branch entries or a wildcard, the Git plugin's default chooser:

1. lists every remote-tracking branch in its local clone that matches an entry,
2. removes commits this job has already built,
3. builds one of the rest (`Multiple candidate revisions` in the log means there were several),
4. for a manual build (not a webhook or poll) with nothing left, rebuilds **the last revision this
   job built**, whatever branch that was.

With **one exact entry** (for example `develop` or `*/develop`), it always builds that branch's
latest commit, whether or not it was built before. That's why single-branch jobs behave.

Consequences:

- A push to one branch can start a build of a *different* matching branch that has unbuilt commits.
  The developer sees a build start right after their push, but it doesn't contain their change.
  Compare the build's `Checking out Revision <sha> (<branch>)` with the pushed commit.
- "Build Now" can keep rebuilding an unwanted branch until something new arrives.
- The controller's clone (for the Jenkinsfile) and the agent's workspace (for the code) choose
  **separately**, so they can pick different branches in the same build.
- A disabled job ignores webhooks. Nothing is queued, but commits pushed while it was disabled
  are unbuilt candidates after it's re-enabled.

## Stale branches

| Signal | Meaning |
|---|---|
| `Seen N remote branches` much larger than the remote's real count | The local clone still has branches deleted on the remote. |
| `Seen branch in repository origin/<name>` for a branch missing from the remote | Same: deleted remotely, still a candidate locally. |
| `First time build. Skipping changelog.` on an old commit | The job had never built that commit, so it counted as new. |
| No `PruneStaleBranch` entry in `<extensions>` | Fetches never remove deleted branches. |

The controller clone and the agent workspace can hold different stale sets, so the two
`Seen N` counts can differ.

## Did the current Jenkinsfile run?

Compare the steps in the failing stage with the current Jenkinsfile on the branch that was built.

| In the stage | Suggests |
|---|---|
| `[Pipeline] withCredentials` and `Masking supported pattern matches of %<var>%` | A `withCredentials` block bound a stored credential. If the current Jenkinsfile has none, an older Jenkinsfile ran. |
| A token exchange line from an OIDC or short-lived-token step | The newer token-based Jenkinsfile ran. |
| A stage name the current Jenkinsfile doesn't have (`[Pipeline] { (<stage>)`) | An older Jenkinsfile ran. |
| A plugin step (`newArtifactoryServer`, `artifactoryUpload`, …) the current file doesn't call | An older Jenkinsfile ran, or a shared-library step calls it. Check the library source at the ref the log shows. |

A shared library can't add stages or steps by itself: it only runs when the Jenkinsfile calls it.

## Common error messages

| Error | Likely cause | Check |
|---|---|---|
| `403 … credential '<name>' may not be used from this network … Use OIDC instead` (Artifactory) | A stored, static credential was used from a network that now requires short-lived tokens. | Which Jenkinsfile ran (section above). If an old one, it's branch selection, not the upload code. |
| `401` / "token expired" or "invalid token" | An expired or wrong token. | Token lifetime and where it's minted. A 403 naming a credential is not an expiry problem. |
| `No ED25519 host key is known for <host> and you have requested strict checking` / `Host key verification failed` | SSH clone on an agent with no matching `known_hosts`, under the "Known hosts file" strategy. | Manage Jenkins → Security → Git Host Key Verification Configuration. Also check the SSH key itself still works; a revoked key fails too. |
| `Couldn't find any revision to build` | No branch matched, or a scheduled build found nothing. | Branch entries in `config.xml`. |
| `No such DSL method '<step>'` | A step from a plugin that isn't installed. | Installed plugins, or use another step. |

## Things that look like causes but usually aren't

- **Errors inside a stage that still finishes green.** Some shared-library steps catch their own
  errors and only log them (look for an `echo` of the error after a stack trace, with the stage
  still succeeding). They don't decide whether the build passes.
- **A stage that runs "too fast".** Steps outside any `stage` (for example a checkout before the
  first stage) aren't counted in stage timings. Check the log before guessing.
- **A wrong-looking build name.** If the name comes from the checkout's `GIT_BRANCH`, it shows the
  branch the agent actually checked out, even when the Jenkinsfile came from somewhere else.
- **A branch label in a shared-library step.** Steps that read `scm.branches[0]` get the first
  *filter*, such as `develop` from a list, not the branch being built. Passing the real branch
  name to the step fixes the label.

## Branch entry gotchas in `config.xml`

- An **empty** `<name>` in `<branches>` means `**`: every branch.
- Entries are case-sensitive, and the Git plugin doesn't split on commas: `a, b` in one entry is
  one odd pattern. Each filter needs its own entry.
- `<buildChooser class="hudson.plugins.git.util.InverseBuildChooser">` builds every branch
  **except** the listed ones.
- `<lightweight>true</lightweight>` has no effect unless there's exactly one exact branch entry.
- The "GitHub project" URL property only links the job to the repository. It doesn't affect
  which branch is built.
