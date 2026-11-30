# Lab 0 - Configure Lab Environment

In this lab, you will configure and validate the environment that will be used to complete all subsequent lab exercises.

## Lab Overview

### 🎯 Goal

- Validate all required tooling is installed on your machine.
- Validate access to the required Power Platform and Azure environments.

### ✅ Prerequisites

- [Visual Studio Code](https://code.visualstudio.com/download)
- [Power Platform CLI](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction#install-microsoft-power-platform-cli)
- [Agent 365 CLI](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/agent-365-cli#install-the-agent-365-cliw)
- [Git](https://git-scm.com/downloads)

### 📖 Scenario

You are an AI Developer working for Up-n-Atom Burger Inc, a fast-growing burger chain that has embraced AI enthusiastically. Well, a little to enthusiastically, let's say.

Different teams across the organisation have started experimenting with AI assistants and agents:

- Human Resources has created an Employee Policy Agent in Copilot Studio that answers employee questions using organisational content stored in SharePoint.
- Marketing will shortly be going live with their Double Double Insights agent, built in Microsoft Foundry, that will ingest data 
  from various marketing platforms to provide insights into marketing campaigns and customer engagement.
- Other departments are beginning their own experiments.

Individual prototypes have demonstrated value, but the organisation has started asking some uncomfortable questions:

- Who owns these agents?
- What organisational data can they access?
- How are changes tested and deployed?
- How do we know what is running in production?
- What happens when an agent behaves unexpectedly?

The CIO has therefore created a new AI Platform Team, which you are now part of. Your objective is **not** to build another impressive AI demonstration. Your objective is to establish the foundation that allows Up-n-Atom Burger Inc to adopt agentic AI safely, consistently and at scale.

### ⌛ Length

## ✍️ Exercise 1: Validate Tooling

1. Open a terminal session on your current machine (Command Prompt, PowerShell etc.)
2. Type in the following command and hit RETURN:
```bash
code --version
```
3. You should see an output similar to the below, confirming that Visual Studio Code is installed correctly; if not, proceed to install it using the link provided in the prerequisites section.

![Images/Lab0-ConfigureLabEnvironment/E1_1.png](Images/Lab0-ConfigureLabEnvironment/E1_1.png)

4. Next, run the following command and hit RETURN:
```bash
pac
```
5. You should see an output similar to the below, confirming that the Power Platform CLI is installed correctly; if not, proceed to install it using the link provided in the prerequisites section.

![Images/Lab0-ConfigureLabEnvironment/E1_2.png](Images/Lab0-ConfigureLabEnvironment/E1_2.png)

6. Next, run the following command and hit RETURN:
```bash
a365 -h
```
7. You should see an output similar to the below, confirming that the Agent 365 CLI is installed correctly; if not, proceed to install it using the link provided in the prerequisites section.

![Images/Lab0-ConfigureLabEnvironment/E1_3.png](Images/Lab0-ConfigureLabEnvironment/E1_3.png)

8. Finally, run the following command and hit RETURN to verify that Git is installed correctly:
```bash
git --version
```
9. Check the output and verify it resembles the expected output shown below; otherwise, proceed to install Git using the link provided in the prerequisites section.

![Images/Lab0-ConfigureLabEnvironment/E1_4.png](Images/Lab0-ConfigureLabEnvironment/E1_4.png)

10. Leave the terminal window open if you plan to continue to the next exercise.

## ✍️ Exercise 2: Validate Power Platform and Azure Environment Access

1. Open a new InPrivate or Incognito browser window.
2. Navigate to the Power Platform admin center at [https://admin.powerplatform.microsoft.com](https://admin.powerplatform.microsoft.com).
3. Sign in with the credentials provided by your lab instructors
4. With **Manage** -> **Environments** selected, verify that you have access to a **sandbox** and **developer** environment.

![Images/Lab0-ConfigureLabEnvironment/E2_1.png](Images/Lab0-ConfigureLabEnvironment/E2_1.png)

5. Open a new browser tab and navigate to the **Subscriptions** blade in Azure portal at [https://portal.azure.com/#servicemenu/Microsoft_Azure_Resources/ResourceManager/subscriptions](https://portal.azure.com/#servicemenu/Microsoft_Azure_Resources/ResourceManager/subscriptions).
6. Verify that you have access to a single Azure subscription. You may need to click on the **Subscriptions** filter to ensure it displays correctly.

![Images/Lab0-ConfigureLabEnvironment/E2_2.png](Images/Lab0-ConfigureLabEnvironment/E2_2.png)

7. Open a new browser tab and navigate to the **Agent 365** admin center at [https://admin.cloud.microsoft/#/agents/overview](https://admin.cloud.microsoft/#/agents/overview). Verify that you can open this admin center without any error.
8. Open a new browser tab and navigate to the **Microsoft Purview** admin center at [https://purview.microsoft.com/](https://purview.microsoft.com/). Verify that you can open this admin center without any error and click on **Get started** on the **Welcome to the new Microsoft Purview portal!** dialog if it appears.

![Images/Lab0-ConfigureLabEnvironment/E2_3.png](Images/Lab0-ConfigureLabEnvironment/E2_3.png)

9. Leave all browser tabs open - we will be returning to these respective interfaces in later labs.

**Congratulations, you've finished Lab 0 🥳**