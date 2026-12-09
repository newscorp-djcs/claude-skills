---
name: jenkins-branch-build-troubleshooter
description: "Troubleshoot Jenkins Pipeline jobs that build the wrong branch, run an old Jenkinsfile, or fail only with multiple or wildcard branch filters. Claude can't reach Jenkins, so it asks for exact log and config evidence, maps it to causes and gives tested fixes."
argument-hint: "paste the failing build's console log, or describe the symptom"
---

# Troubleshoot Jenkins branch-selection and Jenkinsfile mix-ups

Help a user find out why a "Pipeline script from SCM" job (Git plugin) misbehaves when its
"Branches to build" setting has more than one entry, or a wildcard. Typical symptoms:

- The build works when the job is set to one specific branch, but fails with several filters.
- The build name or checkout shows one branch, but the stages behave like an older Jenkinsfile.
- A credential error appears for a credential the current Jenkinsfile doesn't use.
- "Build Now" keeps building the same unwanted branch.
- A developer pushes, a build runs, but the build doesn't contain their change (it built
  another branch, or rebuilt an older commit).
- A stage that the current Jenkinsfile doesn't have (for example, a removed scan stage) still runs.

Files next to this one:

- `references/evidence-request.md`: what to ask the user for, and how they get it.
- `references/log-signatures.md`: log lines and config values, and what each one proves.
- `references/fixes.md`: fixes, including a Script Console cleanup script, and how to verify them.

## Ground rules

- **You can't reach Jenkins.** Everything comes from what the user pastes. Ask for specific lines,
  not "the whole log", and explain where to find them.
- **Get evidence before changing code.** Don't edit the Jenkinsfile, shared libraries or
  credentials until the log shows which Jenkinsfile actually ran and which branch was checked out.
  Most of these failures are in the job configuration, and code changes made on a guess waste
  the user's time.
- **Don't ask for secrets.** Ask the user to remove tokens, passwords and credential IDs from
  anything they paste. Credential *names* in log lines are fine.
- **Don't use the user's credentials** to call Jenkins, Artifactory or cloud APIs. Give the user
  the steps to run instead.
- **Say when a theory was wrong.** If new evidence contradicts an earlier conclusion, say so
  plainly and update the diagnosis.
- **Changing jobs, wiping workspaces and deleting branches affect other people.** Recommend
  them, explain the effect, and let the user run them or approve them.

## Workflow

### 1. Get the symptom and the setup

Ask only what the user hasn't already said:

1. What fails, and what the error says (one or two lines are enough at first).
2. Does it work when "Branches to build" is set to one specific branch? This is the most useful
   question: if yes, the problem is almost always branch selection, not the code.
3. The job type: Pipeline job with "Pipeline script from SCM", Multibranch Pipeline, or something
   else.
4. Whether builds start from a webhook, polling or "Build Now".

### 2. Ask for the evidence

Use `references/evidence-request.md`. Ask for, in this order:

1. The **top of the failing build's console log**, from the first line to `[Pipeline] Start of Pipeline`.
2. The **agent checkout** lines in the first stage that checks out code.
3. The **failing stage**, from its `[Pipeline] { (<stage name>)` line to the error.
4. The **`<scm>` and `<definition>` parts of the job's `config.xml`**, with credential IDs removed.
5. If there's a passing build of the same branch, the same sections from it, for comparison.

Ask for 1 and 3 first; they usually settle it.

### 3. Match the evidence to a cause

Read `references/log-signatures.md` and check, in this order:

1. **Was the Jenkinsfile read the lightweight way?** "Lightweight checkout support not available,
   falling back to full checkout." means Jenkins read the Jenkinsfile from its own clone on the
   controller (the `<job>@script` folder), choosing a revision from all matching branches.
2. **Did the Jenkinsfile and the code come from the same commit?** Compare the "Checking out
   Revision <sha> (<branch>)" line before `Start of Pipeline` (Jenkinsfile) with the one inside
   the node (code). If they differ, the stages ran another branch's Jenkinsfile.
3. **Is the chosen branch still on the remote?** If "Seen N remote branches" is much larger than
   the branch count on the remote, or the chosen branch is missing from the remote, Jenkins is choosing
   from stale, unpruned branches.
4. **Does the failing stage match the current Jenkinsfile?** Look for steps or stages the current
   file doesn't have, such as `withCredentials` or a removed stage.
5. **Does `config.xml` explain the choice?** Empty branch entries, `**`, an inverse build chooser,
   comma-separated filters in one entry, or no prune extension.

State the cause, quote the log lines that prove it, and say what's still unproven.

### 4. Give the fix and a test

Use `references/fixes.md`. Prefer configuration fixes:

- **Stale branches:** add "Prune stale remote-tracking branches", then clear the cached clones
  (controller `@script` folder and agent workspace). The Script Console script in
  `references/fixes.md` does both, with a dry run first.
- **Jenkinsfile and code from different branches:** a single exact branch filter, or a
  Multibranch Pipeline so each branch builds with its own Jenkinsfile.
- **Old Jenkinsfiles on live branches:** merge the current Jenkinsfile into branches that still
  get built, or delete abandoned branches after the team agrees. Suggest a backup first.

Always give a test that proves the fix, with the exact log lines to expect (see
`references/fixes.md`).

### 5. Report

Keep it short:

- **Cause:** one or two sentences, with the log lines that prove it.
- **Fix:** numbered steps, saying who has to do each one (job owner, Jenkins admin, branch owners).
- **Test:** what to run, and the log lines that show it worked.
- **Still open:** anything unproven, and the evidence that would settle it.
