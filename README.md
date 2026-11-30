<!-- Sonar Marketing hosts these approved brand assets on its Kentico Kontent CDN (assets-eu-01.kc-usercontent.com).
Shared URLs are intentional; consult Marketing before replacing them. -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://assets-eu-01.kc-usercontent.com/ef593040-b591-0198-9506-ed88b30bc023/a23fc7ba-23f0-489a-829d-ed88c0748521/Sonar_Logo_Dark%20Backgrounds.svg">
    <img
      src="https://assets-eu-01.kc-usercontent.com/ef593040-b591-0198-9506-ed88b30bc023/82c13eba-d95c-4bb8-8007-7ce77c14e043/Sonar_Logo_Light%20Backgrounds.svg"
      alt="Sonar logo" width="400">
  </picture>
</p>

[![Build status](https://github.com/SonarSource/sonarqube-auth-action/actions/workflows/build.yml/badge.svg)](https://github.com/SonarSource/sonarqube-auth-action/actions/workflows/build.yml)

<!-- sonar-marketing:start -->
<!-- Marketing maintains this section. For wording changes, consult the relevant Product Marketing Manager (PMM).
Repository CODEOWNERS review accuracy and merge changes. -->

# Secretless analysis for SonarQube Cloud in GitHub Actions

If you analyze code with [SonarQube Cloud](https://www.sonarsource.com/products/sonarqube/cloud/) in GitHub Actions,
this action lets your workflow scan without any stored secret.
It exchanges the ephemeral GitHub Actions OpenID Connect (OIDC) token of the job for a short-lived SonarQube Cloud token,
scoped to a project bound to the repository. Run it right before the
[SonarQube scan action](https://github.com/SonarSource/sonarqube-scan-action).

Continue to the [quick start](#quick-start) to configure authentication for your workflow.

<!-- sonar-marketing:end -->

## Why use this action?

- **No secret to store.** No `SONAR_TOKEN` to create, copy into GitHub secrets, rotate, or leak.
- **Not tied to a person.** No personal token expires, and none needs revoking when its owner leaves.
- **Short-lived.** The ephemeral token lasts 30 minutes by default, and up to 2 hours if your builds need it.
  If it is exposed in a log or a cache, it is of no use soon after.
- **Least privilege.** This token can only analyze one project bound to the repository, not the whole organization.
- **One line.** The action exports the ephemeral token as `SONAR_TOKEN`. The scan action and the SonarScanners need no extra setup.
  The outputs cover every other case.

## Quick start

### 1. Prerequisites

Before you add the action, check that:

- The repository is bound to a project in SonarQube Cloud, through the GitHub integration.
- An administrator of the SonarQube Cloud organization has enabled Secretless analysis for GitHub Actions in the organization settings.
- The job has the `id-token: write` permission.
- If the organization restricts access with an IP allow list, the runner must run from an allowed IP address.
  GitHub-hosted runners with shared IP addresses cannot be added to an allow list.

### 2. Workflow example

```yaml
name: Analysis
on:
  push:
    branches: [main]
  pull_request:

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    permissions:
      id-token: write # lets the job request a GitHub OIDC token
      contents: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: SonarSource/sonarqube-auth-action@v1
        id: auth
      - uses: SonarSource/sonarqube-scan-action@v8
        with:
          args: >
            -Dsonar.organization=${{ steps.auth.outputs.organization }}
            -Dsonar.projectKey=${{ steps.auth.outputs.project-key }}
```

You do not need to create a `SONAR_TOKEN` secret.
The action generates an ephemeral token and exports it as the `SONAR_TOKEN` environment variable
for the later steps of the job.

The organization and project key come back with the token, as the `organization` and `project-key` outputs.
The scanner needs both. Pass them with `args`.
If your `sonar-project.properties` already sets `sonar.organization` and `sonar.projectKey`, you can drop the `id` and the `args`.

Other scanners read the same outputs, for example Gradle:

```yaml
- uses: SonarSource/sonarqube-auth-action@v1
  id: auth
- run: ./gradlew sonar
  env:
    SONAR_SCANNER_JSON_PARAMS: >-
      {"sonar.organization": "${{ steps.auth.outputs.organization }}",
      "sonar.projectKey": "${{ steps.auth.outputs.project-key }}"}
```

### Monorepo

A repository can be bound to several SonarQube Cloud projects, for example a monorepo with one project per module.
Set `project-key` to the key of the project that the job scans.
Each token is scoped to that one project, so add one auth step per project.
The key must be one of the projects bound to the repository, or the exchange fails.

```yaml
jobs:
  sonarqube:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: SonarSource/sonarqube-auth-action@v1
        id: auth-frontend
        with:
          project-key: acme_frontend
      - uses: SonarSource/sonarqube-scan-action@v8
        with:
          projectBaseDir: frontend
          args: >
            -Dsonar.organization=${{ steps.auth-frontend.outputs.organization }}
            -Dsonar.projectKey=${{ steps.auth-frontend.outputs.project-key }}
      - uses: SonarSource/sonarqube-auth-action@v1
        id: auth-backend
        with:
          project-key: acme_backend
      - uses: SonarSource/sonarqube-scan-action@v8
        with:
          projectBaseDir: backend
          args: >
            -Dsonar.organization=${{ steps.auth-backend.outputs.organization }}
            -Dsonar.projectKey=${{ steps.auth-backend.outputs.project-key }}
```

With `export-env: true`, each auth step replaces `SONAR_TOKEN` for the steps that follow, so run each scan right after its own auth step.
Because a token lasts 30 minutes by default, authenticate right before each scan,
or request a longer lifetime with `token-lifetime-minutes`. See [Long-running builds](#long-running-builds).
To scan the projects in parallel, use one job per project (or a matrix), each with its own auth step.

If the repository is bound to a single project, you can leave `project-key` out.

### Long-running builds

An ephemeral token is valid for 30 minutes unless you ask for more.
If a scan can start more than 30 minutes after the auth step, or the analysis itself runs longer, request a longer lifetime:

```yaml
      - uses: SonarSource/sonarqube-auth-action@v1
        with:
          token-lifetime-minutes: 90
```

The value is a number of minutes from 1 to 120.
It must not exceed the maximum lifetime of your organization, which is 30 minutes until an organization administrator raises it
(up to 120) in Administration > Organization settings > Analysis (Secretless analysis section).
If the request exceeds that maximum, or is not an integer from 1 to 120, the step fails and the message explains why.

### SonarQube Cloud US and Australia

Set `sonar-region` to `us` to target the US instance, `https://sonarqube.us`, or `au` to target the Australian instance, `https://sonarqube.au`.
The default is the EU instance, `https://sonarcloud.io`.

```yaml
- uses: SonarSource/sonarqube-auth-action@v1
  id: auth
  with:
    sonar-region: us
- uses: SonarSource/sonarqube-scan-action@v8
  with:
    args: >
      -Dsonar.organization=${{ steps.auth.outputs.organization }}
      -Dsonar.projectKey=${{ steps.auth.outputs.project-key }}
```

For Australia, use the same workflow with `sonar-region: au`.

With `export-env: true`, the action exports `SONAR_REGION=us` or `SONAR_REGION=au` together with the ephemeral token.
The scan step needs no other change.
The organization and the project must belong to your account in the selected SonarQube Cloud region.

If you set `export-env: false`, pass the values to the scan yourself:

```yaml
- uses: SonarSource/sonarqube-auth-action@v1
  id: auth
  with:
    sonar-region: us
    export-env: false
- uses: SonarSource/sonarqube-scan-action@v8
  env:
    SONAR_TOKEN: ${{ steps.auth.outputs.sonar-token }}
    SONAR_REGION: ${{ steps.auth.outputs.sonar-region }}
  with:
    args: >
      -Dsonar.organization=${{ steps.auth.outputs.organization }}
      -Dsonar.projectKey=${{ steps.auth.outputs.project-key }}
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `project-key` | | Key of the SonarQube Cloud project to get a token for. Required when the repository is bound to several projects (monorepo), optional otherwise. Must be a project bound to the repository. |
| `token-lifetime-minutes` | `30` | Lifetime of the token, in minutes (integer from 1 to 120). Without it, the token is valid for 30 minutes. It cannot exceed the maximum an organization administrator set in Administration > Organization settings > Analysis (30 to 120 minutes), otherwise the exchange fails. See [Long-running builds](#long-running-builds). |
| `sonar-region` | `eu` | SonarQube Cloud region: `eu` (`https://sonarcloud.io`), `us` (`https://sonarqube.us`), or `au` (Australia, `https://sonarqube.au`). |
| `sonar-api-base-url` | | Advanced, for testing on non-production environments only: API base URL of the environment to exchange the token with. Requires `oidc-audience`. Cannot be combined with `sonar-region`. Configure the scanner for the same environment separately. |
| `oidc-audience` | | Advanced, for testing on non-production environments only: audience of the GitHub OIDC token expected by that environment. Requires `sonar-api-base-url`. |
| `export-env` | `true` | Export the ephemeral token as `SONAR_TOKEN` to the next steps of the job, with `SONAR_REGION` for the US and Australian regions. |

## Outputs

| Output | Description |
|---|---|
| `sonar-token` | The ephemeral, project-scoped token. Masked in the logs. |
| `organization` | Key of the organization that owns the project. |
| `project-key` | Key of the project the token is scoped to. |
| `sonar-region` | Region to pass to the scanner as `SONAR_REGION`: `us` for the US region, `au` for the Australian region, empty for the EU region, which is the scanner default. |

## Security

- The ephemeral token lasts 30 minutes by default, or the `token-lifetime-minutes` you request.
  Run the action right before the scan, not at the start of a long job, and keep the lifetime as short as your build allows.
- With `export-env: true`, every later step of the job can read `SONAR_TOKEN`, including third-party actions.
  If that matters to you, set `export-env: false` and pass the `sonar-token` output only to the steps that need it.
- Workflows triggered by pull requests from forks do not get the `id-token: write` permission, which makes the action fail there.
  That's a GitHub restriction, and it's what keeps the exchange out of reach of untrusted code.

## Troubleshooting

| Message | Cause and fix |
|---|---|
| `No GitHub OIDC token is available to this job` | The job lacks the `id-token: write` permission. Add `permissions: id-token: write` to the job. GitHub does not grant it to pull requests from forks. |
| `Access denied` | The organization has not enabled Secretless analysis for GitHub Actions. Ask an administrator to enable it in the organization settings. |
| `This repository is not bound to a SonarQube Cloud project` | Bind the repository to a project through the GitHub integration of SonarQube Cloud. |
| `Project key '...' does not match any SonarCloud project bound to repository` | The `project-key` input is not one of the projects bound to the repository. Check the key for typos, and bind the project to the repository through the GitHub integration of SonarQube Cloud if needed. |
| `is bound to 2 SonarCloud projects. Provide the project_key of the project to analyze.` (the number is the count of projects bound to the repository) | The repository is a monorepo and no `project-key` was given. Set the `project-key` input to the project this job scans. See [Monorepo](#monorepo). |
| `Requested token lifetime of ... exceeds the maximum of ... minutes allowed` | The `token-lifetime-minutes` input is above the maximum set for your organization. An administrator can raise it in Administration > Organization settings > Analysis, or you can request a shorter lifetime. |
| `Invalid token-lifetime-minutes` | The input is not an integer from 1 to 120. |
| `Unsupported sonar-region` | The region is not one of the supported SonarQube Cloud regions. Use `eu`, `us`, or `au`. |
| `HTTP 403` from the scanner, right after a successful exchange | The organization IP allow list does not include the IP address of the runner. Add it, or use a runner with a fixed IP address. |

## Development

To build and test the action locally:

```bash
npm ci
npm test
npm run test:coverage # also writes coverage/lcov.info, read by the SonarQube analysis
npm run build
```

`dist/` is the code GitHub runs, and is committed. The build workflow fails when it's out of date: run `npm run build` and commit the result.

## Support and community

To request a feature or report a bug, post in the
[GitHub Actions topic of the SonarSource Community forum](https://community.sonarsource.com/tags/c/sc/9/github-actions/200).

## License

Copyright SonarSource Sàrl. Licensed under the [GNU Lesser General Public License, Version 3.0](LICENSE).
