# jenkins-branch-build-troubleshooter

A Claude Code skill for troubleshooting Jenkins "Pipeline script from SCM" jobs (Git plugin)
whose "Branches to build" setting has more than one entry, or a wildcard.

Claude can't reach Jenkins, so the skill guides the user: it asks for specific parts of the
console log and the job's `config.xml`, explains where to find them and what to redact, matches
them to known causes, and gives fixes with a test that proves each one worked.

## When to use it

Typical symptoms:

- A build works when the job is set to one specific branch, but fails with several filters.
- The build name or checkout shows one branch, but the stages behave like an older Jenkinsfile.
- A credential error appears for a credential the current Jenkinsfile doesn't use, such as an
  Artifactory 403 "Use OIDC instead" after a move to short-lived tokens.
- A stage that the current Jenkinsfile doesn't have still runs.
- "Build Now" keeps building the same unwanted branch.
- A developer pushes and a build runs, but it doesn't contain their change.

Example prompts:

- "this Jenkins build fails with multiple branch filters but works with one branch"
- "why does Jenkins run a stage I removed from the Jenkinsfile?"
- "my push triggered a build, but the build doesn't have my changes"

## What it covers

- How the Git plugin chooses a branch with several filters, including the manual-build fallback
  to the last revision built.
- Why lightweight checkout silently falls back to a full checkout with several filters, and how
  that lets the Jenkinsfile and the code come from different branches in one build.
- Stale branches kept in Jenkins's clones when "Prune stale remote-tracking branches" is off.
- `config.xml` pitfalls: empty branch entries, comma-separated filters, the inverse build chooser.
- Common errors seen along the way, such as SSH host key verification failures, and errors that
  look like causes but aren't.
- Fixes: pruning, a Script Console script (with a dry run) that clears the job's cached clones,
  single-branch jobs or Multibranch Pipelines, and bringing branches' Jenkinsfiles up to date.

## Files

- `SKILL.md`: ground rules and the troubleshooting workflow.
- `references/evidence-request.md`: what to ask the user for, where to find it, and a message
  template.
- `references/log-signatures.md`: log lines and config values, and what each one proves.
- `references/fixes.md`: fixes, the Script Console cleanup script, and how to verify each fix.

## Installation

This skill ships as a plugin in the `claude-skills` marketplace (this repo's root). Install it
in one step (Claude Code 2.1.275 or later):

```
/plugin install jenkins-branch-build-troubleshooter --marketplace newscorp-djcs/claude-skills
```

Or, if you've already added the marketplace:

```
/plugin install jenkins-branch-build-troubleshooter@claude-skills
```

See the top-level [`README.md`](../README.md) for the full steps and troubleshooting.

To install manually instead, copy the folder into your user-level skills directory:

```bash
cp -r jenkins-branch-build-troubleshooter ~/.claude/skills/
```
