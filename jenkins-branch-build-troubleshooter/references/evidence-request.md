# What to ask the user for

Claude can't open Jenkins, so ask for these pieces and tell the user where to find each one.
Ask for the first and third items first; they settle most cases.

Remind the user to remove tokens, passwords and credential IDs before pasting. Credential
names that appear in log lines are fine.

## 1. Top of the failing build's console log

**Where:** open the build, choose "Console Output", and copy from the first line down to
`[Pipeline] Start of Pipeline`.

**Why:** shows how the build started and where Jenkins read the Jenkinsfile from:

- `Started by user …`, `Started by GitHub push …` or `Replayed #…`
- `Obtained Jenkinsfile from …`, or
  `Lightweight checkout support not available, falling back to full checkout.`
- the `git fetch` into `<job>@script`, the `Seen branch in repository …` lines and
  `Seen N remote branches`
- `Checking out Revision <sha> (<branch>)`: the commit the Jenkinsfile came from
- `Loading library <name>@<version>` and the library's `Checking out Revision` line

## 2. The agent checkout

**Where:** the first `[Pipeline] checkout` after `[Pipeline] node`, usually in the first stage.

**Why:** shows the commit and branch whose code the agent built:

- `Running on <agent> in <workspace path>`
- `Cloning the remote Git repository` or `Fetching changes from the remote Git repository`
  (whether the workspace was fresh)
- `Checking out Revision <sha> (<branch>)` and `Commit message: …`

## 3. The failing stage

**Where:** from `[Pipeline] { (<stage name>)` to the error and the stack trace's first lines.

**Why:** shows which steps actually ran, for example `withCredentials`,
`Masking supported pattern matches of …`, a token exchange line, or a plugin step name.
Compare those steps with the current Jenkinsfile.

## 4. The job's `config.xml` (branch and definition parts)

**Where:** add `/config.xml` to the job's URL, for example
`https://<jenkins-host>/job/<folder>/job/<job>/config.xml`. It needs read access to the job's
configuration.

**What to copy:** the `<definition>` block, including:

- `<scm>`: `<userRemoteConfigs>` (URL only, remove `<credentialsId>`), `<branches>`,
  `<extensions>`, and any `<buildChooser>`
- `<scriptPath>` and `<lightweight>`

Also note the `<triggers>` section and whether `<disabled>` is true.

## 5. A passing build, for comparison (optional but useful)

If a build of the same branch passed with a different setting (for example, with a single
branch filter), ask for items 1–3 from it too. A side-by-side comparison usually shows the
difference straight away.

## 6. Facts about the repository (Claude can often check these itself)

If the repository is cloned locally, check these yourself instead of asking:

- the branches on the remote now: `git ls-remote --heads origin`
- each branch's Jenkinsfile: `git show origin/<branch>:Jenkinsfile`
- which branches contain a commit: `git branch -r --contains <sha>`
- the shared library's step source, if it's cloned too: check the same ref the log shows in
  `Loading library <name>@<version>`, not the default branch

## Message template

Adapt this to what's already known:

> To find out why, I need a few parts of the failing build's console log. Please remove any
> tokens or credential IDs first.
>
> 1. From the first line down to `[Pipeline] Start of Pipeline`.
> 2. The stage that failed, from `[Pipeline] { (<stage name>)` to the error.
>
> If a build of the same branch passed with another setting, the same two parts from that
> build would help too.
