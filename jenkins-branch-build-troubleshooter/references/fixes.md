# Fixes and how to verify them

Say who has to do each step: the job owner (job configuration), a Jenkins admin (Script Console,
global security settings) or the branch owners (merging or deleting branches).

## 1. Remove stale branches from Jenkins's clones

Use this when the log shows deleted branches, or a `Seen N remote branches` count far above the
remote's real count.

1. **Turn on pruning (job owner).** In the job's Git settings, under Additional Behaviours, add
   "Prune stale remote-tracking branches", then save. In `config.xml` this appears as
   `<hudson.plugins.git.extensions.impl.PruneStaleBranch/>` in `<extensions>`. Pruning applies to
   both the controller clone and the agent checkout, because they use the same Git settings.
2. **Clear the cached clones (Jenkins admin).** Pruning removes stale branches on the next fetch.
   To start clean straight away, delete the controller's `<job>@script` folder and the agent
   workspace. The script below does it from Manage Jenkins → Script Console.

### Script Console cleanup script

Fill in the job's full name and agent names from the log (`Running on <agent> in <path>`).
Run it once with `dryRun = true`, check the printed paths, then set `dryRun = false`.

```groovy
import jenkins.model.Jenkins

def jobName = '<folder>/<job>'   // the job's full name, as in its URL path
def agents  = ['<agent-name>']   // from "Running on <agent-name> in ..."
def dryRun  = true               // set to false to delete

def jenkins = Jenkins.get()
def job = jenkins.getItemByFullName(jobName)
assert job : "Job not found: ${jobName}"
assert !job.isBuilding() : "A build is running; wait for it to finish"

// Controller: the clone that Jenkins reads the Jenkinsfile from (<job>@script)
def ws = jenkins.getWorkspaceFor(job)
def scriptDir = ws.sibling(ws.name + '@script')
println "Controller: ${scriptDir.remote} exists=${scriptDir.exists()}"
if (!dryRun && scriptDir.exists()) { scriptDir.deleteRecursive(); println '  deleted' }

// Agent workspaces
agents.each { name ->
    def node = jenkins.getNode(name)
    if (!node || !node.toComputer()?.isOnline()) { println "Agent ${name}: offline or not found, skipped"; return }
    def aws = node.getWorkspaceFor(job)
    println "Agent ${name}: ${aws.remote} exists=${aws.exists()}"
    if (!dryRun && aws.exists()) { aws.deleteRecursive(); println '  deleted' }
}
println(dryRun ? 'Dry run only; nothing deleted.' : 'Done.')
```

Notes for the user:

- It deletes only this job's workspace folders. Build history, other jobs and the `@libs`
  folder (shared libraries) aren't touched.
- On-demand agents that are offline are skipped. That's fine if each launch starts clean;
  otherwise pruning cleans them on their next fetch. The job page's "Wipe Out Current Workspace"
  also clears the agent workspace while an agent is online.

**Verify:** run a build with the usual filters. Expect `Cloning the remote Git repository` (a
fresh clone), a `Seen N remote branches` count that matches the remote, and the same branch in
the Jenkinsfile checkout and the agent checkout.

## 2. Stop the Jenkinsfile and the code coming from different branches

Pick one, depending on what the team needs:

| Option | Effect | Trade-off |
|---|---|---|
| **One exact branch entry** (e.g. `develop`) | Lightweight read; always that branch's latest commit and its own Jenkinsfile. | Other branches need their own jobs. |
| **Multibranch Pipeline** | One job per branch; each push builds only that branch, with its own Jenkinsfile; "Build Now" on a branch job builds that branch. | Set up branch discovery filters, and turn on "Suppress automatic SCM triggering" or a build strategy that skips the first build, or the first scan builds every discovered branch. |
| **Keep several entries, but keep every matching branch current** | Works once every matching branch has the current Jenkinsfile and the clones are pruned. | A push can still build another matching branch; "Build Now" can rebuild the last branch built. Explain this to the team. |

To get "Build Now" off an unwanted branch once: switch to a single exact entry for the wanted
branch, build it once, then restore the other entries. The wanted branch becomes the "last built"
revision that manual builds fall back to.

**Verify:** "Checking out Revision … (<expected branch>)" appears in both the Jenkinsfile
checkout and the agent checkout, and the failing stage shows the steps of the current
Jenkinsfile.

## 3. Bring old Jenkinsfiles up to date, or remove the branches

When many branches still have an old Jenkinsfile:

1. **Back up first (suggest it).** A bare clone plus a bundle keeps every branch restorable:
   `git clone --bare <repo-url> <dir>/repo.git` and
   `git -C <dir>/repo.git bundle create <dir>/all-branches.bundle --branches --tags`, then
   `git bundle verify`. A list of branch, last commit date, author and whether it's merged
   helps the team decide what to delete.
2. **Delete what's abandoned**, after the branch owners agree. Branches already merged into the
   default branch lose nothing. For a branch that has the same name as a tag, delete it with
   the full ref: `git push origin --delete refs/heads/<name>`.
3. **Update branches that still get built.** Merge the default branch into them, or, with the
   owners' approval, commit the current Jenkinsfile to each one. Disable the job first if it
   builds on push; webhooks aren't queued while it's disabled, but the new commits are unbuilt
   candidates after it's re-enabled.

**Verify:** for each branch, `git show origin/<branch>:Jenkinsfile` matches the default branch's
Jenkinsfile, or the branch is gone from `git ls-remote --heads origin`.

## 4. SSH clone failures inside a stage

For `Host key verification failed` / `No ED25519 host key is known for <host>`:

- **Check the key first.** A revoked or removed SSH key fails the same way. Confirm with whoever
  owns the credential.
- **Host keys for every agent (Jenkins admin):** Manage Jenkins → Security → Git Host Key
  Verification Configuration → "Manually provided keys", with the host's published keys (for
  github.com, from the `ssh_keys` list at `https://api.github.com/meta`). This applies to every job
  and agent, so include every SSH host that jobs clone from.
- **Or per agent:** add the host's keys to `known_hosts` for the account the agent runs as.
- **Don't use "No verification".**
- **If the stage isn't needed any more,** remove it from the Jenkinsfile instead.
