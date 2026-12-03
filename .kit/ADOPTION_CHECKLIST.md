# Adopt the secure CI/CD kit (kit init)

kit init wrote the files below, pinned to the kit at `68cf16e85004daf6d4552c804d2fa565293ac83b`. Everything a file can do is in this pull request. The steps under **Only a person can do these** change settings, so kit init never does them; each has the exact command. When they are done, merge, and follow [Getting started in 1 hour](https://github.com/deedeerich/secure-cicd-kit-public/blob/68cf16e85004daf6d4552c804d2fa565293ac83b/docs/adoption/GETTING_STARTED_1_HOUR.md).

**Detected:** container (Dockerfile, kit-attestation-proof/signed/Dockerfile), node (web/package.json), python (app/requirements.txt), terraform (infra/main.tf). **Deploy shape:** `container` (a Dockerfile is present (Dockerfile, kit-attestation-proof/signed/Dockerfile, kit-attestation-proof/unsigned/Dockerfile)).

## What this pull request adds

| file | owner |
|---|---|
| `.github/CODEOWNERS` | kit init wrote a DRAFT with placeholder teams: replace them (step below); edit it freely (kit init then only proposes) |
| `.github/dependabot.yml` | kit init: re-running updates it until you edit it |
| `.github/workflows/build-deploy.yml` | kit init: re-running updates it until you edit it |
| `.github/workflows/dependabot-config-check.yml` | kit init: re-running updates it until you edit it |
| `.github/workflows/kit-init.yml` | kit init: re-running updates it until you edit it |
| `.kit/ADOPTION_CHECKLIST.md` | kit init: re-running updates it until you edit it |
| `.kit/environments.json` | kit init: re-running updates it until you edit it |
| `.kit/settings.json` | kit init: re-running updates it until you edit it |

**Resolve before merging:** `.github/workflows/security.yml` exists and was not written by kit init; with `.github/workflows/build-deploy.yml` the repository would run the whole suite twice. Delete `.github/workflows/security.yml` in this pull request (KDEC-033).

## Only a person can do these

Each step says **what** to do, **how** (the exact command), and **why it matters**, in plain words.

- [ ] **1. Create the environments and their reviewers**

  **What:** Create dev, test, uat and prod (and build/ticketing where listed) with the reviewers and branch rule from `.kit/environments.json`. Needs a repository admin.

  **How:**

  ```bash
  export GH_HOST=github.com   # this repository's host (API https://api.github.com)
  REVIEWER_ID=$(gh api users/<a reviewer who is not the deployer> --jq .id)   # replace <a reviewer who is not the deployer> with the login
  gh api -X PUT repos/deedeerich/hello-world/environments/dev --input - <<JSON
  {"wait_timer":0,"prevent_self_review":false,"reviewers":[],"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}
  JSON
  gh api -X POST repos/deedeerich/hello-world/environments/dev/deployment-branch-policies -f name=master -f type=branch
  gh api -X PUT repos/deedeerich/hello-world/environments/test --input - <<JSON
  {"wait_timer":0,"prevent_self_review":false,"reviewers":[],"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}
  JSON
  gh api -X POST repos/deedeerich/hello-world/environments/test/deployment-branch-policies -f name=master -f type=branch
  gh api -X PUT repos/deedeerich/hello-world/environments/uat --input - <<JSON
  {"wait_timer":0,"prevent_self_review":true,"reviewers":[{"type":"User","id":$REVIEWER_ID}],"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}
  JSON
  gh api -X POST repos/deedeerich/hello-world/environments/uat/deployment-branch-policies -f name=master -f type=branch
  gh api -X PUT repos/deedeerich/hello-world/environments/prod --input - <<JSON
  {"wait_timer":0,"prevent_self_review":true,"reviewers":[{"type":"User","id":$REVIEWER_ID}],"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}
  JSON
  gh api -X POST repos/deedeerich/hello-world/environments/prod/deployment-branch-policies -f name=master -f type=branch
  gh api -X PUT repos/deedeerich/hello-world/environments/build --input - <<JSON
  {"wait_timer":0,"prevent_self_review":false,"reviewers":[],"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}
  JSON
  gh api -X POST repos/deedeerich/hello-world/environments/build/deployment-branch-policies -f name=master -f type=branch
  ```

  Check: `gh api repos/deedeerich/hello-world/environments/prod --jq '.protection_rules'` lists `required_reviewers` with at least one reviewer.

  No approver team was given and the organisation has no pools in its overlay, so uat and prod name one person as reviewer: someone who is **not** the person deploying (Prevent self-review is on). A team of one with nobody else can only use the organisation's small-team mode, declared in the org overlay ([SETTINGS_PRECEDENCE.md](https://github.com/deedeerich/secure-cicd-kit-public/blob/68cf16e85004daf6d4552c804d2fa565293ac83b/docs/adoption/SETTINGS_PRECEDENCE.md)).

  **Why it matters:** uat and prod are production. The deploy waits in the environment until a reviewer says yes, even for a push straight to master, and before it signs in the kit reads these rules back and refuses an environment that is missing (ENVIRONMENT_NOT_FOUND), names no reviewer (ENVIRONMENT_REVIEWERS_ABSENT, ENVIRONMENT_REVIEWERS_EMPTY), lets the deployer approve (ENVIRONMENT_SELF_REVIEW_ALLOWED), has no platform or security reviewer when pools exist (ENVIRONMENT_APPROVER_POOL_MISSING) or only app-team reviewers (ENVIRONMENT_APPROVERS_ALL_APP_TEAM). dev and test stay ungated so feedback is fast. An environment name the kit cannot class is refused (ENVIRONMENT_UNCLASSED): add it to `.kit/environments.json` with its class.

- [ ] **2. Pin who may approve, as variables**

  **What:** Set the approver pools as repository variables.

  **How:**

  ```bash
  gh variable set KIT_APPROVER_POOLS --repo deedeerich/hello-world --body '{"platform":[],"security":[]}'
  ```

  **Why it matters:** A push to master can edit `.kit/settings.json` but not a variable, so the variable is what the deploy trusts first. No pools were given, so the pool check stays off until you name them (that is not a refusal: owner O-42b). An organisation with an overlay in its kit repository sets these there instead.

- [ ] **3. Add the OIDC federated credentials (no client secret, ever)**

  **What:** Add one federated credential per environment on that environment's deploy identity (the landing zone vends it; outside one, the identity's owner adds them).

  **How:**

  ```bash
  APP_ID=<the deploy identity's application (client) id>
  az ad app federated-credential create --id "$APP_ID" --parameters '{"name":"gh-hello-world-dev","issuer":"https://token.actions.githubusercontent.com","subject":"repo:deedeerich/hello-world:environment:dev","audiences":["api://AzureADTokenExchange"]}'
  az ad app federated-credential create --id "$APP_ID" --parameters '{"name":"gh-hello-world-prod","issuer":"https://token.actions.githubusercontent.com","subject":"repo:deedeerich/hello-world:environment:prod","audiences":["api://AzureADTokenExchange"]}'
  az ad app federated-credential create --id "$APP_ID" --parameters '{"name":"gh-hello-world-test","issuer":"https://token.actions.githubusercontent.com","subject":"repo:deedeerich/hello-world:environment:test","audiences":["api://AzureADTokenExchange"]}'
  az ad app federated-credential create --id "$APP_ID" --parameters '{"name":"gh-hello-world-uat","issuer":"https://token.actions.githubusercontent.com","subject":"repo:deedeerich/hello-world:environment:uat","audiences":["api://AzureADTokenExchange"]}'
  # the BUILD identity (AcrPush on this image repository only) is a different identity:
  BUILD_APP_ID=<the build identity's application (client) id>
  az ad app federated-credential create --id "$BUILD_APP_ID" --parameters '{"name":"gh-hello-world-build","issuer":"https://token.actions.githubusercontent.com","subject":"repo:deedeerich/hello-world:environment:build","audiences":["api://AzureADTokenExchange"]}'
  ```

  Check without deploying: run the kit's `verify-azure-oidc.yml` for each environment.

  **Why it matters:** The deploy signs in with a short-lived token and no stored secret. This host's issuer is `https://token.actions.githubusercontent.com`; the subject must match character for character (it is case-sensitive). `AADSTS700213` means a subject does not match; `AADSTS70025` means none exists.

- [ ] **4. Set these variables and secrets (names only; kit init never sees a value)**

  **What:** Create each variable and secret below, at the level the column says.

  **How:**

  | name | kind | where | required |
  |---|---|---|---|
  | `AZURE_TENANT_ID` | variable (not a secret: the identity is federated) | each environment | yes |
  | `AZURE_SUBSCRIPTION_ID` | variable (not a secret: the identity is federated) | each environment | yes |
  | `AZURE_CLIENT_ID` | variable (not a secret: the identity is federated) | each environment | yes |
  | `KIT_RESOURCE_GROUP` | variable | each environment (vended by the landing zone) | yes |
  | `KIT_APP_NAME` | variable | each environment (vended by the landing zone) | yes |
  | `KIT_ENVIRONMENT_TIER` | variable | each environment (vended by the landing zone) | yes |
  | `KIT_CLOUD` | variable | each deploy environment (never organisation-wide) | only for Azure Government (`gov`) |
  | `KIT_E2E_TEST_COMMAND` | variable | repository | to promote to uat/prod ("tested") |
  | `KIT_ACR_LOGIN_SERVER` | variable | repository (the build reads it) | yes |
  | `KIT_IMAGE_REPOSITORY` | variable | repository (the build reads it) | yes |
  | `SEMGREP_APP_TOKEN` | secret | repository | no (optional) |
  | `KIT_INIT_TOKEN` | secret | repository | only to let the kit-init workflow open its PR (Contents, Pull requests and Workflows: read and write; without it the workflow uploads the files instead) |

  Settings > Secrets and variables > Actions (or per environment), or `gh variable set NAME --repo deedeerich/hello-world` / `gh secret set NAME --repo deedeerich/hello-world` (add `--env <name>` for an environment).

  **Why it matters:** The workflows read these names. Values never go into a file. GitHub uses the most specific level that has a value (environment, then repository, then organisation), so set each at the level shown: [SETTINGS_PRECEDENCE.md](https://github.com/deedeerich/secure-cicd-kit-public/blob/68cf16e85004daf6d4552c804d2fa565293ac83b/docs/adoption/SETTINGS_PRECEDENCE.md).

- [ ] **5. Know your adoption level and the crawl clock**

  **What:** This repository starts at **crawl** (kit default (crawl)).

  **How:**

  - Crawl started: 2026-12-03.
  - Optimal: move on by **2026-12-31** (4 weeks).
  - Advisory: after **2027-01-28** (8 weeks) the summary flags it; prefer no more than two months.
  - Hard maximum: **2027-06-03** (26 weeks, six months): escalated to the platform lead.

  Nothing promotes or extends by itself: moving to walk is a policy-register change a person signs (POLICY_REGISTER.md): re-run kit init with `--adoption-level walk`, which writes `.security/policy-registration.json`.

  **Why it matters:** At crawl only secrets, known-exploited vulnerabilities and malicious packages block, so the team learns the results without being blocked by an old backlog. A deadline keeps report-only from becoming permanent (ROLLOUT_PLAN.md).

- [ ] **6. Check the CODEOWNERS kit init wrote (a draft: its teams are placeholders)**

  **What:** Read `.github/CODEOWNERS`: a DRAFT whose kit-governed paths are owned by `@YOUR_ORG/...` placeholders (NOT_ESTABLISHED: no overlay names them, none were given, and the teams were not listed (re-run with --list-teams and a token that can read them)).

  **How:**

  It is not complete until the next step replaces the placeholders. To customise before it is written, run kit init with `--codeowners customise`.

  **Why it matters:** A placeholder owns nothing: until it is replaced, code-owner review requires nobody on the pipeline files.

- [ ] **7. Know what is already wired (the connectors kit init can see)**

  **What:** Read the inventory below: every workflow and `.kit` file it found, and what each is for.

  **How:**

  | connector | kind | what it is for |
  |---|---|---|
  | `.github/workflows/attestation-proof.yml` | file | not a kit workflow (kit init leaves it alone) |
  | `.github/workflows/security.yml` | file | calls the kit (reusable-security.yml, pinned at 2d653a2a14b0); the same name as the kit template |

  Environments, secrets and variables: not listed: run kit init with --inventory-api and a token that can read the repository's settings, or list them yourself (gh secret list, gh variable list, gh api repos/deedeerich/hello-world/environments). Names only, never a value. What to keep, rename or remove when the repository was wired by hand: [MIGRATE_FROM_HAND_WIRED.md](https://github.com/deedeerich/secure-cicd-kit-public/blob/68cf16e85004daf6d4552c804d2fa565293ac83b/docs/adoption/MIGRATE_FROM_HAND_WIRED.md).

  **Why it matters:** A repository wired by hand keeps old callers and settings; one the kit no longer reads, or one at the wrong level, is confusing at best and shadows the organisation's value at worst.

- [ ] **8. Name the real teams in CODEOWNERS**

  **What:** Replace the `@YOUR_ORG/...` placeholders in the kit-init block of CODEOWNERS.

  **How:**

  Re-run with `--appsec-team @<org>/<team> --platform-team @<org>/<team>`, or edit the block (kit init then keeps your edit).

  **Why it matters:** A placeholder team owns nothing, so changes to the workflows and `.kit/` would need no review.

- [ ] **9. Make the security check and code-owner review required on master (after the first green run)**

  **What:** Require `security / Security gate` and code-owner review on `master`.

  **How:**

  Settings > Rules > Rulesets, or `gh api -X POST repos/deedeerich/hello-world/rulesets --input ruleset.json` with the ruleset in [BRANCH_PROTECTION_SETTINGS.md](https://github.com/deedeerich/secure-cicd-kit-public/blob/68cf16e85004daf6d4552c804d2fa565293ac83b/docs/adoption/BRANCH_PROTECTION_SETTINGS.md), section 3.

  **Why it matters:** Until it is required, a red gate does not stop a merge, and the approver teams' CODEOWNERS lines on `.github/workflows/`, `.kit/` and `id-mappings.json` are only advice. Not before the first green run: a required check that has never passed blocks every pull request.

## When something fails

Every refusal starts with a plain sentence and the state name in brackets, e.g. "The security scan found a committed secret, so nothing is built or deployed. [BLOCKED]". The catalogue: [ERRORS.md](https://github.com/deedeerich/secure-cicd-kit-public/blob/68cf16e85004daf6d4552c804d2fa565293ac83b/docs/errors/ERRORS.md).

_Generated by `scripts/kit_init.py` (kit 68cf16e85004daf6d4552c804d2fa565293ac83b). Re-running it updates its own files and keeps yours._
