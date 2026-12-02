# Lab 1 - Configure Agentic Application Lifecycle Management (ALM)

In this lab, you will setup source control integration in Azure DevOps for a Copilot Studio and Microsoft Foundry agent, before configuring the necessary deployment pipelines and validating the setup.

## Lab Overview

### 🎯 Goal

- Create a custom Dataverse solution for the existing agent.
- Add the agent and its required dependencies to that solution.
- Create and work with environment variables.
- Create and run a Power Platform pipeline.
- Create an equivalent deployment process in Azure DevOps.

### ✅ Prerequisites

- Make sure you have completed all steps and pre-requisites in [Lab 0](Lab0-ConfigureLabEnvironment.md).

### 📖 Scenario

In Lab 0, you adopted the role as an AI Platform Engineer at Up-n-Atom Burger Inc and reviewed its emerging agent estate.

The **Up-n-Atom Burger Employee Policy Agent** already exists in the Up-n-Atom Burger Inc Development environment. It was created as a prototype in Microsoft Copilot Studio and currently resides in a default Dataverse solution.

Human Resources now wants to release the agent to a Test environment and, following successful validation, make it available in Production.

Up-n-Atom Burger Inc cannot achieve this by manually recreating the agent in each environment. The objective is not simply to move an agent. The objective is to create a **controlled, repeatable and auditable route to production**.

### ⌛ Length

Approximately 30-60 minutes

## ✍️ Exercise 1: Inspect the pre-existing agent

1. You should have the signed in browser session open from Lab 0; if not, open a new InPrivate browser session and sign in using your lab credentials.
2. In a new browser tab, open Microsoft Copilot Studio by navigating to [https://copilotstudio.microsoft.com/](https://copilotstudio.microsoft.com/). 
3. Use the environment selector to select the **Sandbox** environment.
4. Open the **Up-n-Atom Burger Employee Policy Agent**.
5. Confirm that the agent opens successfully. Do **not** make any changes.
6. Review the following aspects of the agent configuration:
  - Agent name and description
  - Agent instructions
  - Knowledge sources
  - Topics
  - Actions
  - Agent flows
  - Connections
  - Authentication settings
  - Channels
  - Environment-specific URLs or identifiers

## ✍️ Exercise 2: Create the custom Dataverse solution

1. Open the [Power Apps maker portal](https://make.powerapps.com/).
2. Select the **Sandbox** environment.
3. In the left navigation, select **Solutions**.
4. Select **New solution**.
5. In the **Publisher** field, select **New publisher**.
6. Enter the following values and then click **Save**:

| Field | Value |
|---|---|
| Display name | Up-n-Atom AI Platform - <Your Initials> e.g. `Up-n-Atom AI Platform - JJG` |
| Name | UpnAtomAIPlatform<Your Initials> e.g. `UpnAtomAIPlatformJJG` |
| Description | Publisher for Up-n-Atom governed AI and agent solutions |
| Prefix | Your initials e.g `jjg` |

> [!TIP]
> Always use a meaningful publisher prefix. Do not use the default publisher for production-bound business solutions.

7. On the **New solution** form, enter the solution details as specified below and then click **Create**.

| Field | Value |
|---|---|
| Display name | Up-n-Atom Up-n-Atom Burger Employee Policy Agent - <Your Initials> e.g. `Up-n-Atom Up-n-Atom Burger Employee Policy Agent - JJG` |
| Name | UpnAtomEmployeePolicyAgent<Your Initials> e.g. `UpnAtomEmployeePolicyAgentJJG` |
| Publisher | Up-n-Atom AI Platform - <Your Initials> e.g. `Up-n-Atom AI Platform - JJG` |
| Version | 1.0.0.0 |

8. When the new solution opens, it should initially contain no components. Leave this page open if you plan to continue to the next exercise.

## ✍️ Exercise 3: Add the pre-existing agent

1. You should have the **Up-n-Atom Up-n-Atom Burger Employee Policy Agent** solution open from the previous exercise. If not, navigate to **Solutions** in the left navigation and open it.
2. Select **Add existing** -> **Agent** -> **Agent**.
3. Locate the component category used for Copilot Studio agents in the workshop environment.
4. Select the **Up-n-Atom Burger Employee Policy Agent** and then **Add**.
5. Wait for the agent to be added to the solution.
6. Select **Add required objects** for the agent component.
7. Review the components proposed by Dataverse before adding them. These might include:
  - Topics
  - Bot components
  - Agent flows
  - Cloud flows
  - Connection references
  - Environment variable definitions
  - Custom connectors
  - Dataverse tables
  - Security roles
  - Other dependent components

8. Add the required objects to the solution.

> [!WARNING]
> Do not assume that Add required objects detects every operational dependency. External resources, data permissions, SharePoint sites, credentials and environment configuration might still require separate preparation.

## ✍️ Exercise 4: Externalise environment-specific configuration

The Up-n-Atom Burger Employee Policy Agent uses approved HR knowledge.

The Development, Test and Production environments must not rely on the same development resources by accident.

Inspect the agent and it's associated components for hard-coded environment-specific values. For example:

- SharePoint site URLs
- Dataverse environment URLs
- API base URLs
- Team or channel identifiers
- Email addresses
- Record identifiers
- Queue identifiers
- Connection-specific values

## ✍️ Exercise 5: Create an environment variable

> [!IMPORTANT]
> For the purposes of this exercise, we will just simply create a single environment variable for the HR policy knowledge location. Do **NOT** make any changes to the agent itself.

1. You should still be in the **Up-n-Atom Up-n-Atom Burger Employee Policy Agent** solution from the previous exercises; if not, navigate there now.
2. Select **New** -> **More** ->**Environment variable**.
3. Create the variable using the following values and then click on **Save**:

| Field | Value |
|---|---|
| Display name | HR Policy Knowledge Location |
| Name | `HRPolicyKnowledgeLocation` |
| Data type | Text |
| Description | Environment-specific location of the approved HR policy knowledge source |
| Default value | Type in "https://dev.upnatom.com/hr-policy-knowledge" |
| Current value | Click on **New value** and type in "https://dev.upnatom.com/hr-policy-knowledge" |

4. Once the environment variable is saved, click on **Publish all customizations**.

> [!TIP]
> If you get an error when publishing, wait a few moments and try again; only 1 **PublishAll** operation can run in a single environment at a time.

5. Click on back to return to the solution overview page
6. Leave this page open if you plan to continue to the next exercise.

## ✍️ Exercise 6: Create a Power Platform pipeline and deploy to Development

Up-n-Atom will initially use Power Platform Pipelines to provide a low-code deployment experience.

1. You should have the **Solutions** page open from the previous exercise; if not, navigate there now.
2. Select the **Up-n-Atom Up-n-Atom Burger Employee Policy Agent** solution you created in the previous exercises and then select **Deploy**.
3. Click on **Create new pipeline**.
4. Enter the pipeline details as indicated below and then click on **Save**:

| Setting | Value |
|---|---|
| Pipeline name | Up-n-Atom Agent Release Pipeline <Your Initials> e.g. `Up-n-Atom Agent Release Pipeline JJG` |
| Description | Deploys governed Up-n-Atom agent solutions through Test and Production |
| Target Environment | Select your **development** environment |

5. On the **Details** tab, click on **Deploy here**.
6. On the **Select deployment target** page, click on **Next**.
7. On the **Environment variables** page, provide type in `https://prod.upnatom.com/hr-policy-knowledge` and then click on **Next**.
8. On the **Summary** page, review the deployment details, including the AI generated deployment notes, and then click on **Deploy**.
9. The deployment may take several minutes to complete. Monitor the progress and wait until the deployment completes successfully.
10. Once the deployment is complete, navigate to the **development** environment and verify that the solution is available and functioning correctly in the development environment. You may (optionally) open the agent and test it further.

> [!IMPORTANT]
> Once you have finished testing and are satisifed the deployment has completed successfully, **delete** the solution from the **development** environment. This will ensure you have no issues when completing the next exercise.

11. Leave the current browser window open if you plan to continue to the next exercise.

## ✍️ Exercise 7: Setup Azure DevOps environment

Power Platform Pipelines provides a streamlined deployment experience within Power Platform.

Up-n-Atom also needs a pro-code pipeline that can:

- Store solution source in Git.
- Run automated quality checks.
- Produce versioned deployment artefacts.
- Integrate with wider Azure DevOps processes.
- Apply environment approvals.
- Produce a central engineering audit trail.

You will create a single Azure DevOps pipeline to handle the deployment from the **sandbox** environment to **development**

1. Navigate to [Azure DevOps](https://dev.azure.com/) and open the **Labs** project.
2. Click on **Repos**.
3. On the Lab repo, click on **Clone** and then select **Clone in VS Code**.
4. If prompted with a **This site is trying to open Visual Studio Code** dialog, click on **Open**.
5. Select a folder on your local file machine to clone the repo to.
6. If prompted, sign in to Git with your lab credentials.
7. Visual Studio Code will open the repository in the folder you selected.
8. Open a terminal in Visual Studio Code, and run the following commands to configure your Git user name and email for the current repo:

```bash
git config user.name "<Your Name>"
git config user.email "<Your Lab Email>"
```
9. Run the following command to create a new branch for your planned work. Make sure the branch name includes your initials:

```bash
git checkout -b <your-branch-name>
```
10. Verify that you are on the correct branch by running:

```bash
git branch
```

11. Run the following commands to create a folder structure for the solution contents and the YAML pipelines you will build in the next exercise. Make sure to replace `<Your Solution Name>` with the actual name of your solution.

```bash
mkdir -p pipelines solutions/<Your Solution Name> deployment docs
touch README.md
```

12. Commit and push the initial repository structure:

```bash
git add .
git commit -m "Initial repository structure"
git push -u origin <your-branch-name>
```

13. Leave Visual Studio Code open if you plan to move to the next exercise.

## ✍️ Exercise 8: Prepare YAML build pipeline

1. You should have Visual Studio Code open with the repository cloned and the terminal ready for running commands; if not, open the repository in Visual Studio Code and ensure the terminal is ready.
2. Create a new file for the build pipeline YAML:

```bash
touch pipelines/build-solution.yml
```
3. Open the newly created file in Visual Studio Code:

```bash
code pipelines/build-solution.yml
```

4. Add the starter YAML definition to the file and then **save** your changes. Make sure you update the `<Your Solution Name>` and `<Sandbox Environment Name>` tags to reflect the earlier exercises:

```yaml
trigger: none

pr: none

pool:
  vmImage: windows-latest

variables:
  solutionName: <Your Solution Name>
  solutionSourceFolder: $(Build.SourcesDirectory)\solutions\$(solutionName)
  solutionOutputFolder: $(Build.ArtifactStagingDirectory)\solutions

steps:
- checkout: self
  persistCredentials: true

- task: PowerPlatformToolInstaller@2
  displayName: Install Power Platform tools

- task: PowerPlatformWhoAmi@2
  displayName: Verify Development connection
  inputs:
    authenticationType: PowerPlatformSPN
    PowerPlatformSPN: <Sandbox Environment Name>

- task: PowerPlatformSetSolutionVersion@2
  displayName: Set solution version
  inputs:
    authenticationType: PowerPlatformSPN
    PowerPlatformSPN: <Sandbox Environment Name>
    SolutionName: $(solutionName)
    SolutionVersionNumber: 1.0.0.$(Build.BuildId)

- task: PowerPlatformExportSolution@2
  displayName: Export unmanaged solution
  inputs:
    authenticationType: PowerPlatformSPN
    PowerPlatformSPN: <Sandbox Environment Name>
    SolutionName: $(solutionName)
    SolutionOutputFile: $(Build.ArtifactStagingDirectory)\$(solutionName)_unmanaged.zip
    Managed: false
    AsyncOperation: true
    MaxAsyncWaitTime: 60

- task: PowerPlatformChecker@2
  displayName: Run Power Apps checker
  inputs:
    authenticationType: PowerPlatformSPN
    PowerPlatformSPN: <Sandbox Environment Name>
    FilesToAnalyze: $(Build.ArtifactStagingDirectory)\$(solutionName)_unmanaged.zip
    RuleSet: 0ad12346-e108-40b8-a956-9a8f95ea18c9
    ErrorLevel: HighIssueCount
    ErrorThreshold: 0
    FailOnPowerAppsCheckerAnalysisError: true

- task: PowerPlatformUnpackSolution@2
  displayName: Unpack solution for source control
  inputs:
    SolutionInputFile: $(Build.ArtifactStagingDirectory)\$(solutionName)_unmanaged.zip
    SolutionTargetFolder: $(solutionSourceFolder)
    SolutionType: Both
    OverwriteFiles: true

- powershell: |
    git config user.email "azure-pipelines@upnatom.net"
    git config user.name "Azure Pipelines"

    git add "solutions/$(solutionName)"

    if (git diff --cached --quiet) {
      Write-Host "No solution changes detected. Nothing to commit."
    }
    else {
      git commit -m "Update $(solutionName) from Dataverse [skip ci]"
      git push origin HEAD:$(Build.SourceBranchName)
    }
  displayName: Commit solution changes to repository

- task: PowerPlatformExportSolution@2
  displayName: Export managed solution
  inputs:
    authenticationType: PowerPlatformSPN
    PowerPlatformSPN: <Sandbox Environment Name>
    SolutionName: $(solutionName)
    SolutionOutputFile: $(solutionOutputFolder)\$(solutionName)_managed.zip
    Managed: true
    AsyncOperation: true
    MaxAsyncWaitTime: 60

- task: PublishPipelineArtifact@1
  displayName: Publish managed solution artefact
  inputs:
    targetPath: $(solutionOutputFolder)
    artifact: power-platform-solutions
    publishLocation: pipeline
```
5. Commit and sync your changes to the repo:

```bash
git add .
git commit -m "Update build pipeline for <Your Solution Name>"
git push
```

6. Open the Azure DevOps project from the previous exercise and click on **Pipelines**.
7. On the **Pipelines** page, click on **Create pipeline**.
8. On the **Where is your code?** page, select **Azure Repos Git**.
9. Select your repository.
10. Select **Existing Azure Pipelines YAML file**.
11. Select the branch you created earlier, then select `/pipelines/build-solution.yml`.
12. Select **Continue**.
13. Review the pipeline.
14. Select **Run**.
15. Wait for the pipeline run to complete. This may take several minutes.
16. Once the pipeline has finished executing, check your branch and the `solutions/<Your Solution Name>` folder for the unpacked agent contents.

**Congratulations, you've finished Lab 1 🥳**