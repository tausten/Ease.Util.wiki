# CI/CD Platform

We're currently using Azure DevOps's pipelines for CI/CD. The build pipelines are at [Pipelines -> Builds](https://dev.azure.com/easeoss/Ease.Util/_build?definitionId=2) and the release pipelines are at [Pipelines -> Releases](https://dev.azure.com/easeoss/Ease.Util/_release?view=mine&definitionId=1).

## Continuous Integration

As currently confgiured, the build pipeline is not quite continuous integration in that it is not triggered on commits. Instead, it is triggered on pull requests to the develop and master branches. This is to reduce the load on the agents which are being given kindly for free.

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
1. PR and merge this baseline back to `develop` branch

### Initial setup of CI (for Pull Requests)
The goal for this phase is to get basic Pull-Request CI set up so that our pull requests will now trigger the builds and be gated by their success / failure.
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
1. Look at the PR on GitHub, review, merge (do not delete the branch - we'll use it again in a moment)
1. Now we'll rename the pipeline YAML file in Git:
    1. `git pull`
    1. `git checkout "#1-DevOps-PipelineYaml"`
    1. `cp .\azure-pipelines.yml .\azure-pipelines-pull-requests.yml`
    1. `cp .\azure-pipelines.yml .\azure-pipelines-nuget-deploy.yml`
    1. `rm .\azure-pipelines.yml`
    1. commit these changes to the branch and push back up to GitHub
1. Now in Azure DevOPs, we'll rename the PR build pipeline and YAML file:
    1. Navigate to `Pipelines->Builds->(the pipeline default name)` view
    1. Click the `...` and choose `Rename/move`
    1. `Name`: (the pipeline default name) Pull Request CI Builds  (eg. `tyler-test1.Tt1.Hello Pull Request CI Builds`)
    1. `Save`
    1. Click `Edit`
    1. If prompted, `Authorize Azure Pipelines by Microsoft`
    1. In the branch dropdown, pick `#1-DevOps-PipelineYaml`  (ignore the error, we're about to fix that)
    1. Click the `...` from the YAML file edit mode
    1. `Settings`
    1. Change `YAML file path` to: /azure-pipelines-pull-requests.yml
    1. TAB / click out of the edit field, then click the freshly-enabled `Save` button
    1. `Are you sure you want to leave?`: Leave
    1. Stay in the edit mode for next steps
1. Edit the `azure-pipelines-pull-requests.yml` file to match:

        # Pipeline for building and testing a general .NET solution
        # Intentionally does not generate artifacts.
        trigger: none

        pr:
        - master
        - develop

        pool:
          vmImage: 'windows-latest'

        variables:
          solution: '**/*.sln'
          buildPlatform: 'Any CPU'
          buildConfiguration: 'Release'

        # Let's have these named to match the Pull Request Numbers
        name: PR_#$(System.PullRequest.PullRequestNumber)$(Rev:.r)

        steps:
        - task: NuGetToolInstaller@1
          displayName: 'Use NuGet'

        - task: NuGetCommand@2
          displayName: 'NuGet Restore'
          inputs:
        	restoreSolution: '$(solution)'

        - task: VSBuild@1
          displayName: 'Build solution'
          inputs:
        	solution: '$(solution)'
        	platform: '$(buildPlatform)'
        	configuration: '$(buildConfiguration)'

        - task: VSTest@2
          displayName: 'Test solution'
          inputs:
        	platform: '$(buildPlatform)'
        	configuration: '$(buildConfiguration)'
1. `Save` this
    * `Commit message`: #1 initial .NET PR build yaml
    * `Commit directly to...`
    * `Save`
1. Update branch with boiler-plate solution files and open new PR:
    1. `git checkout develop`
    1. `git pull`
    1. `git checkout "#1-DevOps-PipelineYaml"`
    1. `git pull`
    1. `git merge develop`
    1. `git push`
1. Open a new PR for the `#1-DevOps-PipelineYaml` branch into `develop`
    1. Monitor the build that gets triggered in Azure DevOps
    1. Review and merge the PR once the CI build succeeds  (go ahead and delete that branch now too)

### Initial setup of CI (for `develop` and `master` branch version tagged builds)
The goal of this phase is to get the artifact-generating builds for the main branches going. These are the builds that we'd want with nice looking "versions", and the ones that we'll want to be deploying to various environments eventually. The idea is that when a tag is created in git matching "v#.#.#[{potential suffix}]", we want to trigger "official" build with corresponding version tagging, and generate artifacts. Then, we can come up with different flows for creating such tags... including manual publish of releases, or some automated nightly thing, etc etc...
1. Create the new pipeline
    1. `Pipelines->Builds` view and then click `+ New`
    1. `GitHub YAML`
    1. Select the repo
    1. `Starter pipeline`
    1. `Save and run`
    1. `Commit message`: #1 boilerplate for new main builds pipeline 
    1. `Create a new branch...`: #1-DevOps-MainBuilds
    1. `Save and run`
1. Copy boiler plate YAML file
    1. `git pull`
    1. `git checkout "#1-DevOps-MainBuilds"`
    1. `cp .\azure-pipelines-pull-requests.yml .\azure-pipelines-build-tagged.yml`
    1. `rm .\azure-pipelines.yml`
    1. Edit the new `azure-pipelines-build-tagged.yml` file to look like this:

            # Pipeline for building artifacts for tagged versions
            # Tags that should match:
            #   1.2.3
            #   v4.5.6
            #   v7.8.9-alpha1
            #
            # Tags that should not match:
            #   1.2
            #   HappyFunThing
            #
            trigger:
              tags:
                include:
                - v*

            # Work around the default PR trigger on everything... :facepalm:
            pr:
              branches:
                exclude:
                - '*'

            pool:
              vmImage: 'windows-latest'

            variables:
              solution: '**/*.sln'
              buildPlatform: 'Any CPU'
              buildConfiguration: 'Release'

            # Let's have these named to match the tags
            name: $(Build.SourceBranchName)$(Rev:.r)

            steps:
            - task: NuGetToolInstaller@1
              displayName: 'Use NuGet'

            - task: NuGetCommand@2
              displayName: 'NuGet Restore'
              inputs:
                restoreSolution: '$(solution)'

            - task: VSBuild@1
              displayName: 'Build solution'
              inputs:
                solution: '$(solution)'
                platform: '$(buildPlatform)'
                configuration: '$(buildConfiguration)'

            - task: VSTest@2
              displayName: 'Test solution'
              inputs:
                platform: '$(buildPlatform)'
                configuration: '$(buildConfiguration)'

            - task: CopyFiles@2
              displayName: 'Copy Files to: $(build.artifactstagingdirectory)'
              inputs:
                SourceFolder: '$(system.defaultworkingdirectory)'
                Contents: '**\bin\$(BuildConfiguration)\**\*.nupkg'
                TargetFolder: '$(build.artifactstagingdirectory)'
              condition: succeededOrFailed()

            - task: PublishBuildArtifacts@1
              displayName: 'Publish Artifact: drop'
              inputs:
                PathtoPublish: '$(build.artifactstagingdirectory)'
              condition: succeededOrFailed()
    1. `git add .`
    1. `git commit ....`
    1. `git push`
1. Rename and wire up the new pipeline
    1. `Pipelines-Builds` and select the newly created pipeline
    1. Click the `...` and choose `Rename/move`
    1. `Name`: (the default) Tagged Builds    (eg. `tyler-test1.Tt1.Hello Tagged Builds`)
    1. Click the `Edit` button
    1. Select the `#1-DevOps-MainBuilds` branch
    1. Click the `...` and select `Settings`
    1. Select the `/azure-pipelines-build-tagged.yml` YAML file path
    1. `Save`
    1. `Are you sure...`:  Leave
    1. Go to the `Pipelines->Builds->this new Tagged Builds` pipeline view to keep an eye on it
    1. Open PR for the `#1-DevOps-MainBuilds` branch, and review + merge + delete branch
1. Test the tag-triggered pipeline
    1. With git/github, create a new tag `v0.0.0-alpha` (on develop after you've merged the latest work to it)
    1. monitor the pipeline

### NuGet packaging
The intent here is to have the triggered builds produce nuget packages versioned based on the tag that triggered the build.
1. Install [Assembly Info Task](https://marketplace.visualstudio.com/items?itemName=bleddynrichards.Assembly-Info-Task) to your Azure DevOps organization (we'll use this later for version stamping the built assemblies)
1. Create branch on which to integrate the nuget packaging: `#1-DevOps-NuGetPackaging`
1. Add the default packaging information to your .csproj file
    1. eg. in VS, edit the project's properties `Package` page
    1. Be sure to enable `Generate NuGet package on build`
    1. some of these values will be overwritten by any properties specified later as part of build task in the YAML
1. Add a mechanism for setting the `$(majorVersion)`, `$(minorVersion)`, `$(patchVersion)`, and optional `$(suffixVersion)` variables
    1. could optionally hard-code these in the yaml file itself in the `variables` section, and just manually version
    1. alternatively (how we're doing it) programmatically parse from the $(Build.SourceBranchName) using this powershell script 
        1. Save in your repo's top level folder and call it `ExtractVersionComponents.ps1`:

                # Use to take passed string and break out the majorVersion, minorVersion, patchVersion, and suffixVersion components

                param(
                    [string] $dirtyVersionString = $(throw "Please specify a string to parse the version components from."),
                    [string] $majorVersionOutName = "majorVersion",
                    [string] $minorVersionOutName = "minorVersion",
                    [string] $patchVersionOutName = "patchVersion",
                    [string] $suffixVersionOutName = "suffixVersion"
                )

                $verMatches = [Regex]::Matches($dirtyVersionString, '0*(?<majorVersion>\d+)\.0*(?<minorVersion>\d+)\.0*(?<patchVersion>\d+)([-\.](?<suffixVersion>[\w\.-]+))?')

                $majorVersion = $verMatches[0].Groups["majorVersion"]
                $minorVersion = $verMatches[0].Groups["minorVersion"]
                $patchVersion = $verMatches[0].Groups["patchVersion"]
                $suffixVersion = $verMatches[0].Groups["suffixVersion"]

                # Massage the suffix into normalized form so it can be directly appended to the end of the others
                IF (-Not [string]::IsNullOrWhiteSpace($suffixVersion))
                {
                    $suffixVersion = "-$suffixVersion"
                }

                # Write the variables to the Azure agent environment
                Write-Host "##vso[task.setvariable variable=$majorVersionOutName]$majorVersion"
                Write-Host "##vso[task.setvariable variable=$minorVersionOutName]$minorVersion"
                Write-Host "##vso[task.setvariable variable=$patchVersionOutName]$patchVersion"
                Write-Host "##vso[task.setvariable variable=$suffixVersionOutName]$suffixVersion"

                [pscustomobject]@{
                    MajorVersion = $majorVersion
                    MinorVersion = $minorVersion
                    PatchVersion = $patchVersion
                    SuffixVersion = $suffixVersion
                }
        1. Go to `Pipelines->Builds->...Tagged Builds` view
        1. `Edit`
        1. Select the `#1-DevOps-NuGetPackaging` branch
        1. Add the following as first `task` in the `steps:` section:

                - task: PowerShell@2
                  inputs:
                    targetType: filePath
                    filePath: ./ExtractVersionComponents.ps1
                    arguments: "$(Build.SourceBranchName)"
                    pwsh: true
                  displayName: 'Extract version number details'
1. Make use of the Assembly-Info task and the version variables
    1. Get into edit mode for the YAML file in Azure
    1. Position yourself just before the `task: NuGetToolInstaller@1` line
    1. Now add the appropriate "Assembly Info" task from the right pane for your project (in this example, it's the Core & Standard variant)
    1. Now edit the task so it looks something like this:

            - task: Assembly-Info-NetCore@2
              inputs:
                Path: '$(Build.SourcesDirectory)'
                FileNames: '**/*Hello.csproj'
                InsertAttributes: true
                FileEncoding: 'auto'
                WriteBOM: false
                GeneratePackageOnBuild: true
                VersionNumber: '$(majorVersion).$(minorVersion).$(patchVersion)'
                FileVersionNumber: '$(majorVersion).$(minorVersion).$(patchVersion)'
                InformationalVersion: '$(majorVersion).$(minorVersion).$(patchVersion)$(suffixVersion)'
                PackageVersion: '$(majorVersion).$(minorVersion).$(patchVersion)$(suffixVersion)'
    1. In particular, Note the following:
        * `FileNames` is very finnicky... if you end up accidentally including Test assemblies or the csproj's aren't all same character set, the plug-in currently barfs... so safer to be more explicit/selective
        * `InsertAttributes`: true 
        * `VersionNumber` and `FileVersionNumber` - can not include the $(suffixVersion) as it'll generally violate format rules
        * `InformationalVersion` and `PackageVersion` - can handle SemVer-compatible $(suffixVersion) component
1. `Save`, give yourself a commit message and commit to the current branch
1. Test the tag-triggered build
    1. `git checkout "#1-DevOps-NuGetPackaging"`
    1. `git pull`
    1. `tag -a test0.0.1-alpha.1 -m "testing tag-triggered builds"`
    1. `git push origin test0.0.1-alpha.1`
    1. Go to the `Pipeline->Builds->...Tagged Builds` view and watch (refresh page till) build trigger
    1. Monitor the build
    1. When done, sanity check that the `Artifacts` contain the nuget package(s) expected including being named with appropriate version (matching either your tag or the hard-coded version params you established), and unzip the package to see that the nuspec has the properties you wanted, and that the assembly dlls' Details page contains appropriate version info.

### NuGet deployment
Create release pipeline for publishing nuget packages from the tagged builds to NuGet's integration test site first, and then based on our desired gating criteria, enable publishing of that same build to NuGet's production site.
1. Go to the `Pipelines->Releases` view
1. Click `New pipeline`
1. Click on `Empty job` to start with a blank slate  (there doesn't appear to be a NuGet publish template)
1. Click on the pipeline name field near the top and edit it to be `NuGet Publish`
1. Now we'll create the integration environment stage
    1. `Stage name`:  Integration Env (NuGet.org)
    1. Click on the `1 job, o task` link in the stage's box
    1. Click on the Agent job's `+` so we can add a task
    1. Search for and add the `NuGet tool installer` task (so that we ensure latest NuGet is present)
    1. Search for and add the `NuGet` task
    1. Click on the newly added task under the `Agent job` section so we can configure it
    1. `Command`: push
    1. `Path to NugGet package(s)...`:  `$(System.DefaultWorkingDirectory)/**/drop/**/*.nupkg;!$(System.DefaultWorkingDirectory)/**/drop/**/*.symbols.nupkg`
        * NOTE: This is _different_ from the default that is pre-popped... 
    1. Select `External NuGet server...`
    1. If not already configured yet, we'll create the external NuGet integration server connection
        1. Click `+ New`
        1. `Connection Name`: Integration Env (NuGet.org)
        1. `Feed URL`: https://apiint.nugettest.org/v3/index.json
        1. We need to go to NuGet's test env to generate the appropriate API key
            1. Go to https://int.nugettest.org/
            1. `Sign in` with your MS ID
            1. Go to the [API Keys](https://int.nugettest.org/account/apikeys) management page
            1. Click `+ Create`
            1. `Key Name`: Azure DevOps
            1. Adjust the other params as needed or just leave default (and enter `*` for the glob pattern)
            1. Click the `Create` button
            1. Click the `Copy` link to copy the new API key to clipboard
            1. Now go back to your Azure DevOps tab where we're in progress on configuring the task
        1. `ApiKey`:  (paste the API key you copied from setting up the key in the NuGet integration site)
        1. Click `OK`
1. Click back to the `Pipeline` view for this release pipeline
1. Click the `Add an artifact` button within `Artifacts`
    1. Select `Build`
    1. `Project`:  your desired project  (in this example, `tt1-hello`)
    1. `Source (build pipeline)`: pick the `.... Tagged Builds` pipeline
    1. If desired, change the `Source alias`, though default is OK
    1. Click `Add`
1. Click the `Save` link near upper right of the view
    1. Leave `Folder` at default
    1. Add a comment if you wish (eg. "Initial NuGet.org integration env stage configuration.")
    1. Click `OK`
1. Test the release flow to integration env
    1. Click `Create release`
        1. From the `Artifacts` section, pick the desired build from the `Tagged Builds`
        1. `Release description`: Testing release flow.
        1. Click `Create`
    1. Click on the new `Release-???` link in the alert to monitor
    1. If things aren't working, troubleshoot... 
    1. Once succeeded, go to the NuGet integration site [Package Management](https://int.nugettest.org/account/Packages) and sanity check that the deployed package is there and looks OK
1. Create the release environment stage
    1. Go back to the `Pipelines->Releases->NuGet Publish` pipeline view
    1. Click on `Edit`
    1. In the `Stages` box, click on the `+ Add` button
    1. Click `New Stage` (unfortunately clone is disabled here)
    1. Click `Empty job`
        1. `Stage name`: Prod Env (NuGet.org)
    1. Click the lightning bolt + person icon on the new stage block (it's the `Pre-deployment conditions` button)
        1. Select the `Manual only` trigger  (for now, we want to make deliberate human-gated decisions on which builds to push to production and when)
    1. Click the `1 job, 0 task` link in the new stage
    1. Click the `Agent job`'s `+` button
    1. Add the `NuGet tool installer` task
    1. Add the `NuGet` task
    1. Click on the newly added `NuGet restore` task from the `Agent job`'s list so we can edit it
        1. `Command`: push
        1. `Path to NugGet package(s)...`:  `$(System.DefaultWorkingDirectory)/**/drop/**/*.nupkg;!$(System.DefaultWorkingDirectory)/**/drop/**/*.symbols.nupkg`
            * NOTE: This is _different_ from the default that is pre-popped... 
        1. Select `External NuGet server...`
        1. If not already configured yet, we'll create the external NuGet integration server connection
            1. Click `+ New`
            1. `Connection Name`: Prod Env (NuGet.org)
            1. `Feed URL`: https://api.nuget.org/v3/index.json
            1. We need to go to NuGet's test env to generate the appropriate API key
                1. Go to https://www.nuget.org/
                1. `Sign in` with your MS ID
                1. Go to the [API Keys](https://www.nuget.org/account/apikeys) management page
                1. Click `+ Create`
                1. `Key Name`: Azure DevOps
                1. Adjust the other params as needed or just leave default (and enter `*` for the glob pattern)
                1. Click the `Create` button
                1. Click the `Copy` link to copy the new API key to clipboard
                1. Now go back to your Azure DevOps tab where we're in progress on configuring the task
        1. `ApiKey`:  (paste the API key you copied from setting up the key in the NuGet integration site)
        1. Click `OK`
    1. Click the `Save` button near upper right of the view to save these changes

### Release tagging strategy
Release tags will follow the form: `v{major}.{minor}.{patch}[-{suffix}]`

[optional] `develop` branch nightly builds:
* `v{major}.{minor}.{patch}-nightly.{yyyymmdd}`
* eg. `v1.2.3-nightly.20190131`
* not intended for external consumption / deployment to live environments

`develop` branch releases:
* `v{major}.{minor}.{patch}-alpha.{num}`
* eg. `v1.2.3-alpha.5`
* official pre-releases suitable for deployment at least to external alpha / integration environments
* done via GitHub and marked as "pre-release" explicitly

`master` branch releases:
* `v{major}.{minor}.{patch}`
* eg. `v1.2.3`
* official releases suitable for deployment alpha / integration and then on to production environments
* done via GitHub and marked as true full release explicitly  (or rather, not marked as a pre-release)
* represents the culmination of all the `*-alpha.*` releases for the same major-minor-patch level
* no further alphas permitted at that release.. subsequent alphas must work from incremented major-minor-patch

### DocFx Integration
It looks like [DocFx]() is all the rage for project documentation generation. It generates a static website from a set of markdown / text files and optionally from your sourcecode metadata and code comments. It's one of the underlying technologies used for generating and maintaining the https://docs.microsoft.com/en-us/dotnet/csharp/ and other similar pages.
1. For dev machine and docfx "project" bootstrapping, we'll install docfx on the dev machine via chocolatey (or one of the other install options for DocFx)
1. In powershell, go to your top-level folder (into which we'll create the root docfx project folder)
1. `docfx init`
    * `Does the website contain API documentation from source code?`: Yes
    * `Where to save the generated documentation?`: leave the default of `_site` by just pressing `ENTER`
    * `What are the locations of your source code files?`: Tt1.Hello/**.csproj   (i.e. be specific with the project folder here otherwise your test projects' classes and/or other unwanted projects' info will also show up in the docs)
    * `What are the locations of your markdown files overwriting triple slash comments?`: leave the default of `apidoc/**.md` by just pressing `ENTER`
    * `What are the locations of your conceptual files?`: leave the default by just pressing `ENTER`
    * `What are the locations of your resource files?`: leave the default of `images/**` by just pressing `ENTER` 
    * `Do you want to specify external API references?`: leave the default by just pressing `ENTER`
    * `What documentation templates do you want to use?`: leave the default by just pressing `ENTER` 
1. Modify the `docfx.json` file
    1. Add `"cwd": "../",` just above the `"src"."files"` property:` object
    1. Add more patterns to the `"src"."files"` as needed
    * NOTE: The negation (`"!"`) support doesn't behave like you might think... it basically says "consider everything except".. so you can end up having DocFx scanning everything under the sun by trying to use it.
1. Add more concept articles and/or update the `intro.md` article
    * don't forget to add references to your new articles in the `articles/toc.yml` file
1. Add some `///`-based code comment documentation to your main assembly's classes
1. Test that the generation is working
    1. from powershell prompt in your solution's directory:
        * `docfx.exe .\docfx_project\docfx.json`
        * `docfx ".\docfx_project\docfx.json" --serve`
    1. open http://localhost:8080 in a browser and explore the initial state
        * make sure you can see your new article(s)
        * make sure your code comment docs show up in the `Api Documentation` section
1. Set up the `github-pages` orphan branch
    * Follow https://www.gep13.co.uk/blog/how-to-create-gh-pages-branch
    * Use actual HTML content in the file rather than just "Hello World" though..
    * Protect the `gh-pages` branch so it can't be accidentally deleted
    * F5 spam this URL: https://{user|org}.github.io/{repo}/ (eg. https://tyler-test1.github.io/Tt1.Hello/ )
    * NOTE: It took about 10-15 minutes for the first time for the page to show up after initial commits
    * I also did some "thrashing" while I was getting 404-not found... including things like switching to `master` and then back to `gh-pages` in the settings, etc...
1. Get DocFx building as an artifact
    1. Add the following marketplace add-ons to your Azure project/org
        * https://marketplace.visualstudio.com/items?itemName=chrismason.vsts-docfxtasks
    1. Add the DocFx steps tagged builds config to build and copy `_site` to the artifact staging

            # DocFx building
            - task: DocFxTask@0
              inputs:
                solution: 'docfx_project/docfx.json'

            - task: CopyFiles@2
              displayName: 'Copy DocFx output to: $(build.artifactstagingdirectory)'
              inputs:
                SourceFolder: '$(system.defaultworkingdirectory)'
                Contents: '**\docfx_project\_site\**'
                TargetFolder: '$(build.artifactstagingdirectory)'
              condition: succeededOrFailed()
1. Get the DocFx artifacts deployed for release tagged builds (not alpha / nightly)
    1. Add the following marketplace add-ons to your Azure project/org
        * https://marketplace.visualstudio.com/items?itemName=AccidentalFish.githubpages-publish
    1. Follow the instructions around creating personal access token (for the plug-in to use for doing git operations)
        * https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line
        * Read [this](https://medium.com/@johnclarke_82232/handling-secrets-in-azure-devops-deployment-pipelines-and-k8s-69933e80f26d) for help on managing secret config values  (different than keystore stuff, but good for other secrets like API access tokens, etc...)
    1. Add the step to be triggered after the Release stage, configuring the params (they're pretty self-explanatory)
        * Watch out for the Documentation source though... that needs changing from the default
        * NOTE: we make this a new stage with a single task and have that triggered from successful Release stage, so that we can re-deploy the docs without having to re-deploy to nuget if needed
1. Update the README.md to refer to the new documentation site (rather than aiming folks at the wiki)
1. Consider using an extension like this one for editing markdown within VS
    * https://marketplace.visualstudio.com/items?itemName=MadsKristensen.MarkdownEditor

### Warts / things I want to improve so far
This section is sort of a poor-man's todo list of things that I don't love and want to sort out.
* CI and NuGet badges on GitHub page  -  this is a great generator:  https://shields.io/
* NuGet build / code signing
    * there is a way to sign the nuget packages before pushing, and configure NuGet.org with the public key of the signing key
* Have a look at [GitVersion](https://marketplace.visualstudio.com/items?itemName=gittools.gitversion) marketplace app... it may take care of the things the `ExtractVersionComponents.ps1` powershell script is doing.
* Sort out some way to automatically generate release notes from commit messages? to include as part of the DocFx output... or, at least be able to generate for manual inclusion as part of CHANGELOG.md