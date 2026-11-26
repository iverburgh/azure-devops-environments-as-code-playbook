# Orchestrating an environment

Four operations on a complete environment, all driven by
[`orchestration/system.json`](../orchestration/system.json):

| Operation | Does | Script | Pipeline |
| --- | --- | --- | --- |
| [Deploy all](#deploy-all) | Deploys every component from its branch, in dependency order | `Invoke-Rollout.ps1 -Mode DeployAll` | [deploy-all.yml](../pipelines/deploy-all.yml) |
| [Redeploy](#redeploy) | Deploys every component again at the commit that last deployed successfully | `Invoke-Rollout.ps1 -Mode Redeploy` | [redeploy.yml](../pipelines/redeploy.yml) |
| [Remove](#remove) | Deletes the resource groups, dependents first | `Remove-Environment.ps1` | [remove.yml](../pipelines/remove.yml) |
| [Cleanup](#cleanup) | Finds and deletes orphaned role assignments | `Remove-OrphanedRoleAssignments.ps1` | [cleanup.yml](../pipelines/cleanup.yml) |

Each one is off for an environment unless `system.json` switches it on, and all of them support
`-WhatIf`. `Get-OrchestrationPlan.ps1` prints the plan of deploy all, redeploy and remove offline.
A [pause](#pausing-an-environment) holds deploy all, redeploy and remove for one environment for a
while, and [exercises and recovery drills](#exercises-and-recovery-drills) combine them into a
checklist.

## The dependency graph

```text
 wave 1   network
 wave 2   monitoring   messaging   data
 wave 3   gateway (messaging, monitoring)    payments-fn (data, messaging)
 wave 4   orders-api (data, messaging, gateway)    web-ui (gateway)
```

A wave holds every component whose dependencies are all in earlier waves. Deploy all runs the waves
top down; remove runs the components bottom up. The graph lives in one file, so "what does the
environment consist of, and in what order" has one answer.

## Deploy all

```powershell
./scripts/Invoke-Rollout.ps1 -Organization my-org -Project my-project -Environment test -Mode DeployAll -WhatIf
./scripts/Invoke-Rollout.ps1 -Organization my-org -Project my-project -Environment test -Mode DeployAll
```

1. Checks that deploy all is enabled for the environment and that every component pipeline exists -
   before queuing anything.
2. Queues the pipelines of wave 1 with the branch of each component and
   `templateParameters.environment = test`.
3. Polls until every run of the wave has completed. All succeeded: next wave. Any run failed, was
   cancelled or did not complete within `-TimeoutMinutes`: stop, and start no later wave.

The component pipelines do the deploying, in their own deployment jobs bound to their own
environments ([orders-api.yml](../pipelines/components/orders-api.yml),
[deploy-component.yml](../pipelines/templates/deploy-component.yml)). Orchestration never bypasses
a check: an approval on `shop - acc` stops the wave until someone approves. That is also why the
orchestrator needs nothing more than permission to queue the pipelines.

**A component pipeline must accept a template parameter `environment`** and, when it is set, deploy
to that environment only. The samples use `all` (the default for CI: dev, test, acc, prod in order)
and a single environment name.

### Validating the result

A green deploy all or redeploy means every pipeline succeeded, not that the environment works.
Treat these as part of the deployment:

- **Test settings per environment.** Smoke and integration tests need the endpoints, identities
  and test data of the environment they run against, usually in a settings file per environment.
  Add it in the same change that adds the environment to `system.json`; without it, tests fail for
  the wrong reason, run against defaults, or are skipped without anyone noticing.
- **Observability is a component.** Dashboards, alert rules and the pipelines that back them up or
  sync them belong in the graph (here: `monitoring`), so a rebuilt environment gets them back. When
  there is no second instance to test those pipelines against, test their scripts offline with
  Pester, and let a live test refuse any target but the one instance set aside for it.
- **Validate after the last wave**, in the orchestrating pipeline or a test pipeline it triggers,
  so "the environment is complete" includes "and it passed its tests".

### Why one orchestrator instead of a chain

The source chained the pipelines: the first one tags its run, the pipelines that depend on it
declare it as a resource with a tag trigger, and so on
([example](../pipelines/examples/tag-chain-downstream.yml)). That needs no waiting job and no token
that queues runs, but the dependency graph is spread over every pipeline file, a component with two
dependencies is triggered by each of them separately, and nothing tells you when the environment is
complete. The orchestrator keeps the graph in one file, stops at the first failure and ends with one
result. The cost is an agent that waits; give the job a long enough timeout.

## Redeploy

```powershell
./scripts/Invoke-Rollout.ps1 -Organization my-org -Project my-project -Environment dev -Mode Redeploy
```

Same waves, but each component is queued at the **exact commit** of its last successful deployment
to the environment. That comes from the deployment history of the Azure DevOps environment (the
records a deployment job leaves behind) and the run that made it (branch and commit). Use it to:

- rebuild an environment after [remove](#remove), with the versions it had;
- undo configuration drift in the resources by deploying the same versions again;
- prove that the deployment is repeatable.

A component that never deployed successfully to the environment stops the redeploy before anything
is queued: use deploy all first. Deleting an Azure DevOps environment deletes its history, which is
one more reason `Set-Environments.ps1` never deletes environments by default.

> The source's "redeploy" was different: a weekly schedule that removed short-lived environments at
> night and deployed them again from main, so they never drifted far and never ran for nothing over
> the weekend. You can do the same with this playbook: schedule [remove.yml](../pipelines/remove.yml)
> and then [deploy-all.yml](../pipelines/deploy-all.yml) or [redeploy.yml](../pipelines/redeploy.yml).
> Note that scheduled runs cannot type a confirmation; a scheduled teardown needs its own
> pipeline with the confirmation built in and the approval check removed from its gate - a
> deliberate decision for dev only. To keep such an environment as it is for a while, do not
> comment out the schedule: [pause](#pausing-an-environment) it.

> UNVERIFIED: the deployment record fields (`definition.id`, `owner.id`, `result`, `finishTime`)
> and pinning a run to a commit with `resources.repositories.self.version` follow the REST
> documentation; the tests use a fake with that shape.

## Remove

```powershell
./scripts/Remove-Environment.ps1 -Environment dev -WhatIf
./scripts/Remove-Environment.ps1 -Environment dev -Confirmation dev
./scripts/Remove-Environment.ps1 -Environment dev -Components messaging -Confirmation dev
```

Tearing an environment down is the most destructive thing in this playbook, so it has the most
guards. In order:

1. **Configured**: the environment is in `system.json` with `"remove": true`.
2. **Not protected**: `"protected": true` is never removable; the configuration check refuses
   `protected` together with `remove`.
3. **Not production-like**: names with `prod`, `prd`, `production` or `live` as a separate word are
   refused even when the configuration allows them. A copy-pasted configuration does not become a
   production teardown.
4. **Typed confirmation**: `-Confirmation` must be exactly the environment name, case-sensitive.
   Not needed for `-WhatIf`.
5. **Locks**: any management lock on any of the resource groups stops the removal **before the
   first deletion**, so a lock never leaves an environment half removed. `-IgnoreLocks` deletes the
   locks first.
6. **Order**: dependents first (web and APIs, then gateway and functions, then data, messaging and
   monitoring, then the network). With `-Components`, everything that depends on them goes too.
7. **Approval** (in the pipeline): a deployment job on `shop - <env> - RemoveAll`, whose approval
   check has *requester cannot approve*. A second person approves the teardown.

Guards 1-3 and 5 also apply with `-WhatIf`, so the pipeline's Plan stage fails on them before
anyone is asked to approve. A resource group that is already gone is reported as `AlreadyGone`, so
an interrupted removal can be run again.

The script deletes resource groups only. It leaves alone what lives outside them: Entra ID
applications, role assignments at subscription level, DNS records in a shared zone, Azure DevOps
environments. Clean those up separately, or keep them, as the [cleanup](#cleanup) does for role
assignments.

## Cleanup

```powershell
./scripts/Remove-OrphanedRoleAssignments.ps1 -Environment test -ReportPath ./orphans-test.csv
./scripts/Remove-OrphanedRoleAssignments.ps1 -Environment test -Execute -ApprovedReport ./orphans-test.csv
```

Environments that are removed and rebuilt leave **orphaned role assignments** behind: assignments
whose managed identity or service principal was deleted with its resource. They show up as
"Identity not found", clutter access reviews and count towards the role assignment limit of the
subscription.

The script scans the resource groups that match `cleanup.resourceGroupPattern` and is a **dry run
unless `-Execute`**. The safety nets:

1. **Two-step detection.** The Azure CLI shows an empty principal name both for a deleted principal
   and when the caller cannot read the directory. Every candidate is therefore looked up by ID; only
   "does not exist" counts. Any other lookup error stops the run.
2. **Grace period.** Assignments younger than `minimumAgeDays` are reported as `TooRecent`: a new
   identity can take a while to replicate.
3. **Protected roles.** Owner and User Access Administrator are reported as `ProtectedRole`, never
   deleted.
4. **Circuit breaker.** When more than `maxOrphanRatio` of the assignments look orphaned (from
   `minimumAssignmentsForRatioCheck` assignments up), the lookup is probably broken - wrong tenant,
   missing permission - and the script stops, **also in a dry run**, so a misleading report is never
   reviewed and approved.
5. **Approved report.** With `-ApprovedReport`, only the assignments in the reviewed CSV are deleted,
   and only if they are still orphaned. An empty report deletes nothing.
6. **Locks.** A resource group with a lock is skipped, unless `-RemoveLocksTemporarily`; then the
   locks are deleted and always restored afterwards, also when a deletion fails.

The [cleanup pipeline](../pipelines/cleanup.yml) runs the dry run, publishes the CSV, waits for a
person to review it (`ManualValidation`) and then executes with the reviewed report.

> The source had two cleanups: a simple one that deleted every assignment without a principal name,
> without a dry run, and a careful one with the safety nets above. This playbook keeps only the
> careful one, and adds the breaker in dry runs and the empty-report rule.

## Pausing an environment

Sometimes an environment must stay exactly as it is for a while: it is reserved for an exercise, a
fault is being investigated, a demo depends on it. Do not comment out schedules or switch
`redeploy` off and hope someone remembers why. Add a `pause` to the environment in `system.json`,
through a pull request:

```json
"pause": { "reason": "Reserved for a recovery exercise", "owner": "Platform Team", "until": "2026-12-04" }
```

- **While paused**, deploy all, redeploy and remove refuse the environment, also with `-WhatIf` and
  also when a schedule starts them. The refusal names the owner and the reason, so whoever sees the
  failed run knows whom to ask. Cleanup and the environments pipeline are not affected.
- **To resume**, delete the `pause` in a pull request, then [redeploy](#redeploy) or deploy all to
  bring the environment back to its desired state, and run its tests.
- **The risk is forgetting to resume.** A paused environment drifts further from main every week,
  and its scheduled runs fail. That is why `until` is required. It is a reminder, not an automatic
  resume: from the day after, `Test-Configuration.ps1` - and with it CI on every pull request -
  fails until the pause is deleted or deliberately extended. An automatic resume would be worse: an
  exercise that runs over would be torn down by the next scheduled remove.

## Exercises and recovery drills

A dedicated non-production environment is where you practise outages: break a dependency on
purpose, see whether monitoring and people notice, restore it, and prove that the environment comes
back. The operations above provide the end state; this checklist provides the rest.

1. **Reserve.** Run `Invoke-Rollout.ps1 -Mode Redeploy -WhatIf` first: it fails now, rather than at
   the end, when a component has no successful deployment to return to. Then
   [pause](#pausing-an-environment) the environment with the exercise as reason and its last day as
   `until`, and tell the people who use it. Rehearse the scenarios on another non-production
   environment first.
2. **Catalogue the scenarios.** Per scenario: goal, intervention, expected symptoms, how it should
   be detected and how it is restored. Give each one a script to introduce, to analyse and to
   restore it, all with `-WhatIf`, defaulting to the exercise environment and refusing production
   whatever the parameters say.
3. **Plan slots.** Assign scenario variants to time slots, at most one disturbance per dependency
   per slot, so their effects can be told apart. Introducing a slot refuses while a disturbance of
   an earlier slot is still active.
4. **Take a baseline.** Record errors, failed dependencies and alerts before the first slot. Every
   environment has background noise; judge a scenario against the baseline, not against zero.
5. **Execute slot by slot.** Introduce, wait for the telemetry (it lags minutes), analyse, and
   restore before the next slot starts. Give injected changes a time-to-live where the tooling
   allows it, so a forgotten restore expires by itself.
6. **Restore and verify.** Run every restore step and check that the disturbance is gone. Keep a
   reset that undoes all scenarios at once as a safety net.
7. **Return to the desired state.** Delete the pause, [redeploy](#redeploy), run
   `Set-Environments.ps1 -Check` (approvals loosened by hand during the exercise show up here) and
   the environment's [tests](#validating-the-result). The environment is back when those pass, not
   when the last restore script reports success.
