In this exercise, we will set up a pipeline to run our build, test, lint, and e2e tests on each pull request with Azure Pipelines.

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/exercise-7`

# Exercise

We will set up our pipeline to run build, test, lint, and e2e tests only for affected apps.

1. Make sure you have forked this repo.

2. Go to Azure pipelines and create a free account.

- [ ] 3. Create a pipeline for running test, lint, e2e and build on affected projects for PRs and for last commit for main/master builds

<details><summary>Solution</summary><blockquote>
tools/pipelines/pipeline.yml

```
trigger:
  - master
pr:
  - master

variables:
  ${{ if eq(variables['Build.Reason'], 'PullRequest') }}:
    NX_BRANCH: $(System.PullRequest.PullRequestNumber)
    TARGET_BRANCH: $[replace(variables['System.PullRequest.TargetBranch'],'refs/heads/','origin/')]
    BASE_SHA: $(git merge-base $(TARGET_BRANCH) HEAD)
    AFFECTED_APPS: $(npx nx affected:apps --base=$(BASE_SHA) --plain)
  ${{ if ne(variables['Build.Reason'], 'PullRequest') }}:
    NX_BRANCH: $(Build.SourceBranchName)
    BASE_SHA: $(git rev-parse HEAD~1)
    HEAD_SHA: $(git rev-parse HEAD)
    AFFECTED_APPS: if [ -z $(npx nx affected:apps --base=$(BASE_SHA) ]; then echo $(npx nx affected:apps --all --plain); else echo $(npx nx affected:apps --base=$(BASE_SHA) --plain); fi;
jobs:
  - job: Lint
    pool:
      vmImage: 'ubuntu-latest'
    steps:
      - script: npm ci

      - script: npx nx workspace-lint
      - script: npx nx format:check --base=$(BASE_SHA)

      - script: npx nx affected --base=$(BASE_SHA) --target=lint --parallel=3
  - job: Test
    pool:
      vmImage: 'ubuntu-latest'
    steps:
      - script: npm ci

      - script: npx nx affected --base=$(BASE_SHA) --target=test --parallel=3 --code-coverage
  - job: Build
    pool:
      vmImage: 'ubuntu-latest'
    steps:
      - script: npm ci

      - script: npx nx affected --target=build --base=$(BASE_SHA) --parallel=3

      - task: PowerShell@2
        displayName: Tags build artifact for affected apps
        env:
          SYSTEM_ACCESSTOKEN: $(System.AccessToken)
        inputs:
          targetType: 'filePath'
          filePath: 'tools/pipelines/scripts/tags-for-affected-apps.ps1'
          pwsh: true

      - template: templates/publish-artifacts.yml

```

</blockquote></details>

- [ ] 3. Make a pull request and see the build run

Example of the pipeline running on Azure Pipelines: https://dev.azure.com/christian0385/christian/_build?definitionId=11