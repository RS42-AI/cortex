# Cortex Repository Instructions

## Git Workflow — Human-Only Production Gate

`main` is the production branch. A change to `main` can publish the Cortex site.

- AI agents may create branches, commit, push non-production branches, create or update pull requests, monitor checks, and report preview results.
- AI agents must never push directly to `main`, force-push or delete `main`, submit an approving review, enable auto-merge, or merge a pull request targeting `main` through GitHub UI, CLI, API, connector, or any other mechanism.
- “Deploy,” “publish,” “ship,” “go live,” approval of the changes, or approval to create a PR never authorize an AI to perform the production merge. The human owner must personally review and merge the PR in GitHub.
- Before any push, run `git branch --show-current`. If it returns `main`, stop and create or switch to a work branch.
- After the PR is open and required checks pass, stop and hand the owner the PR URL, reviewed head commit, check results, preview URL when available, and production consequence of merging.
- If PR creation, review, or merge access is unavailable, stop and report the blocker. Never substitute a direct push or AI-executed merge.
- The absence or failure of GitHub branch protection never relaxes these rules.
- Never change repository visibility, branch protections, rulesets, CODEOWNERS, access permissions, default branches, or production-hosting settings without a separate exact preview and explicit human authorization.
- Never use an owner or administrator credential to bypass the human gate. Automation credentials must be non-owner identities with no production bypass.

If a direct push or AI-executed production merge is discovered, preserve the evidence, disclose it immediately, document it as a workflow incident, and create a remediation task for server-side branch protection and credential separation.

### RS42 approval-final merge exception — all existing and future repositories

For every current and future repository owned by RS42-AI, Yandi's valid
GitHub approval as the designated human CODEOWNER of the current reviewable
changes is his final human authorization for that pull request's merge.
GitHub may perform the mechanical merge after all mandatory checks and other
protection requirements pass. A second human merge click is not required.
This exception takes precedence over the personal-merge requirement and the
blanket auto-merge prohibition elsewhere in these instructions for RS42-AI
repositories only. Other organizations and personal repositories retain their
existing gate. Archived repositories remain archived; apply this policy before
resuming contributions if they are reactivated.

An agent may request GitHub-native auto-merge only for its specifically
authorized contribution, through a separately reviewed, explicitly scoped
non-admin scheduling identity and mechanism whose protection tests pass.
The request must bind the repository, PR, production base and current head
using GitHub's expectedHeadOid field. Enroll before asking for human approval.
No generic merge operation, arbitrary GraphQL, owner credential, review vote,
production push or protection bypass is authorized. A rejected enrollment
must never fall back to a direct merge. Interactive developer credentials
remain restricted to the authorized supervised contribution; unattended
execution uses its assigned restricted App through the contribution service.
This amendment alone does not select or grant a new scheduling identity.

GitHub must enforce designated-human CODEOWNER approval, dismissal of stale
approval after new reviewable changes, resolved required conversations and
the repository's actual mandatory trusted checks. Missing protection, missing
CODEOWNERS, stale approval, failed or absent required checks, draft status or
merge conflicts must block completion. A controls-only starter check does not
prove application code is tested. Repository onboarding must establish the
appropriate required-check profile before admission to automatic merging.

Contributors must remain unable to directly push or merge production changes;
prove this with the final production protections and scheduling identity.
Do not remove the existing update-only restriction until its replacement
and the contribution-service verifier are installed and verified together.
Native enrollment and eventual execution must be tested with the real
restricted identity on a disposable non-production target first. Then verify
one real human-approval-to-GitHub-merge cycle before declaring a repository
operational. A canary limits testing exposure, not the intended rollout scope.

Apply the reviewed standard to all existing active RS42-AI repositories and
make it a mandatory gate for all newly created repositories. A starter file
copy is not server-policy installation. Repository-local instruction and PR
checklist updates follow reviewed non-production PRs; never silently rewrite
human-owned instruction files. Production hosting and final deployment retain
their existing separate human authorization. Record the approved head, actual
merged result, checks and authenticated execution identity without inferring
task or project closure.

### RS42 organization-inherited PR-only update eligibility

For current and future RS42-AI repositories only, a separately reviewed
native-merge enforcement profile may use an organization update-only
ruleset instead of a separate push restriction on every repository.
The assigned restricted Product App may receive bypass_mode: pull_request
on that update-only ruleset and on no other ruleset. This is the sole
exception to the prohibition on an App receiving a production-rule bypass;
it authorizes no bypass of human review, required checks, conversation
resolution, deletion protection or force-push protection.

The update-only ruleset must contain only the update rule and must cover
the declared production refs of all intended current and future RS42-AI
repositories. The App's always and exempt bypass modes are forbidden.
Designated-human CODEOWNER approval, stale-review dismissal, resolved
required conversations and every actual mandatory trusted check remain
separately enforced, with no bypass for the App. Direct production pushes,
generic merge operations, review votes, owner credentials and direct-merge
fallbacks remain forbidden.

Before activating this alternative, review the complete actor/selector
configuration, establish ownership and appropriate checks on affected
active production branches, adapt the contribution-service verifier, and
prove the intended inheritance, denied direct pushes, denied unapproved
merges and a real exact-head human-approval-to-native-merge cycle on an
authorized disposable target. Coordinate the verifier and rule transition;
never change a gate that the installed verifier still requires unchanged.
Unadmitted, uninitialized or untested repositories remain held, archived
repositories remain archived, and final hosting/deployment retain their
separate human authorization. This amendment alone does not apply a GitHub
setting or activate a runtime or repository-creation route.

### RS42 native asynchronous merge request — exact-revision API alternative

For current and future RS42-AI repositories only, a separately reviewed
restricted merge-service profile may use GitHub's native asynchronous merge
request instead of deferred auto-merge enrollment. The service records the
specifically authorized repository, PR, base and head before asking for human
review, and submits the native request only after current designated-human
CODEOWNER approval and every actual mandatory trusted check are satisfied.

For this profile, the REST request's sha field is the permitted exact-head
alternative to expectedHeadOid. The only merge request is the fixed
PUT /repos/{owner}/{repo}/pulls/{pull_number}/merge-async endpoint, with the
configured merge method, merge_action: direct_merge and bypass_rules: true.
GitHub performs the merge in the background. Here direct_merge selects no
merge queue; it does not permit a direct branch push or the synchronous
PUT /pulls/{pull_number}/merge endpoint.

The permitted exception remains only Product App bypass_mode: pull_request
on a ruleset containing exactly update. Complete current actors, selectors
and versions must prove that the App has no exception on human review,
required checks, conversation resolution, deletion or force-push protection.
The App's always and exempt modes remain forbidden. Verify the designated
human's current-head approval, ownership, instructions, all trusted required
checks, exact authorized base/head, non-draft state and merge compatibility
immediately before submission. Stacked PRs, merge queues, unknown evidence,
changed scope, missing requirements or conflicting requests must hold.

This is a separately selected primary native execution profile, never an
automatic fallback from a rejected or stalled enrollment. Workers and clients
receive no arbitrary merge endpoint, GraphQL, installation token or bypass
choice. Keep tokens restricted to one repository and existing permission
levels. Owner credentials, agent review votes, direct production pushes,
synchronous merge calls and bypass of review or checks remain forbidden.
An explicitly authorized fixed disposable negative test may check server
refusal; it must never target production or broaden a normal operation.

A pending/enqueued response is not proof of merging. Verify the native
result, actual PR state, approved head, merge actor, merged tree, trusted
checks and unchanged protections; retain a private accountable-human/operator
receipt and revoke temporary tokens. Prove negative cases and a real approved
native merge on an authorized non-production target before admitting any
production profile. The tested outcome is attributed to this method, not to
the earlier deferred-enrollment method. Coordinate service/rule transitions;
unadmitted, empty and untested repositories remain held, archives unchanged,
and final hosting/deployment separately human-authorized. This exception
changes only the exact-head field, submission timing and native API mechanism
for this reviewed profile; it grants no new GitHub permission, settings change,
production runtime activation or generic/direct-merge fallback.
