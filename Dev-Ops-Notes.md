# CI/CD Platform

We're currently using Azure DevOps's pipelines for CI/CD. The build pipelines are at [Pipelines -> Builds](https://dev.azure.com/easeoss/Ease.Util/_build?definitionId=2) and the release pipelines are at [Pipelines -> Releases](https://dev.azure.com/easeoss/Ease.Util/_release?view=mine&definitionId=1).

## Continuous Integration

As currently confgiured, the build pipeline is not quite continuous integration in that it is not triggered on commits. Instead, it is triggered on pull requests to the develop and master branches. This is the reduce the load on the agents which are being given kindly for free.

## Deployment to NuGet.org

The [Nuget publish](https://dev.azure.com/easeoss/Ease.Util/_release?view=mine&definitionId=1) release pipeline can be used to publish to two stages. The first is the `Nuget Alpha` stage which will deploy to [NuGet.org's integration test site](https://int.nugettest.org/). The second stage is `Nuget Prod`, is manual-trigger only, and deploys to live nuget.org. The intent is to establish PR merge to develop / master-based triggers to automatically release to `Nuget Alpha`, and then when we're happy with something that's gone to alpha, go ahead and manually push that release to prod.

## HOWTO: Get all the pieces up and running (the story so far)

This section provides a detailed list of the steps taken to get the end-to-end going, so that it can serve as a quick reference for future projects.

### Accounts needed
1. [Microsoft ID](https://login.live.com) - the other accounts may want you to SSO with this (in particular, Azure DevOps)
1. [GitHub](https://github.com) - create a free account here or if you want to just use Azure DevOps's source repos, then skip this
1. [Azure DevOps](https://dev.azure.com) - if using GitHub, then choose `Start free with GitHub` and choose free plan options (unless you want to be paying)...   also, be sure to choose a reasonable "project name" or be ready to rename it ASAP and deal with weirdness until eventual consistency dust settles..  ideally, it should match what you'll use for your repo and nuget package to keep things consistent
1. [nuget.org](https://www.nuget.org/users/account/LogOn) - you'll need to sign in with your Microsoft account (from above)

Get those all signed-up / established, then you can proceed with next steps.

### Get your GitHub repo set up
1. Create the new repository
    * for this example, we'll use `Tt1.Hello`
1. [optional] if you're doing this with a fresh set of test accounts, but want to use your main github user / environment to "contribute" to the new repo, then invite your other git user(s) to the repo
1. Create your initial mainline branches and set desired protections
1. For this example, we'll create a `Tt1.Hello.sln` with a class library `Tt1.Hello.csproj` and test project `Tt1.Hello.Tests.csproj` with a couple simple tests

### Initial setup of CI (for Pull Requests)
1. Log in to Azure DevOps
1. Go to the `Pipelines->Builds` view
1. `New pipeline`
1. `GitHub (YAML)`
1. Sign in to GitHub and/or `Authorize AzurePipelines`
1. Select the repo you want to work with (eg. `Tt1.Hello`)
1. `Approve & Install` the GitHub app  ([optional] for `All repositories`, otherwise just do for this one)
1. "Pick" your appropriate MS account if prompted
1. Configure your pipeline:  `Starter pipeline`
1. Leave the default contents of the `azure-pipelines.yml` file as-is and click `Save and run` (we'll be renaming it and then changing the contents later)
1. Save and run dialog:
    * `Commit message`: #1 BoilerPlate Azure DevOps pipeline file
    * `Create a new branch for this commit ...`: #1-DevOps-PipelineYaml
    * `Save and run`
1. Monitor the new pipeline's execution in Azure DevOps
1. Look at the PR on GitHub, review, merge and delete the extra branch
1. 
