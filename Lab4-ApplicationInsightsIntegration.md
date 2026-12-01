# Lab 4 - Integrate Copilot Studio & Microsoft Foundry Agents with Application Insights

In this lab, you will integrate the agents you deployed in Lab 1 with Application Insights to monitor and analyze their performance.

## Lab Overview

### 🎯 Goal

- Create an Application Insights resource to store agent telemetry.
- Configure agent-level telemetry for a Copilot Studio agent.
- Configure environment-level telemetry export from the Power Platform admin center.
- Connect a Microsoft Foundry project to Application Insights and review agent traces.
- Interrogate agent telemetry using Kusto Query Language (KQL).
- Monitor agents using workbooks, dashboards and alerts.

### ✅ Prerequisites

- Make sure you have completed all steps and pre-requisites in [Lab 0](Lab0-ConfigureLabEnvironment.md) and [Lab 1](Lab1-ConfigureAgenticALM.md).
- Access to the Azure subscription validated as part of Lab 0.

### 📖 Scenario

The AI Platform Team at Up-n-Atom Burger Inc has made real progress. Agents now have a controlled route to production, the data they use is protected, and every agent has an identity and an accountable owner.

Then, on a busy Friday lunchtime, a restaurant manager reports that the **Employee Policy Agent** "has gone a bit weird". It is slow. Sometimes it does not answer at all. Nobody can say when it started, how many people are affected, or whether Marketing's **Double Double Insights** agent is suffering from the same problem.

The team has no shortage of opinions. What it does not have is any evidence.

This takes us back to the last of the uncomfortable questions from Lab 0: *what happens when an agent behaves unexpectedly?* Today, the honest answer is that somebody complains, and somebody else starts guessing.

The objective of this lab is not to build an impressive dashboard. The objective is to make sure that every agent, regardless of where it was built, **sends its telemetry to a single place**, so the team can see what is happening, find out why, and be told about problems before the restaurant managers are.

### ⌛ Length

Approximately 45-60 minutes

## ✍️ Exercise 1: Create an Application Insights resource

1. You should have the Azure portal open from Lab 0; if not, open a new InPrivate browser session, navigate to [https://portal.azure.com/](https://portal.azure.com/) and sign in using your lab credentials.
2. In the search bar at the top of the portal, search for and select **Application Insights**.
3. Select **Create**.
4. Enter the following values on the **Basics** tab:

| Field | Value |
|---|---|
| Subscription | Select your lab subscription |
| Resource group | Select the resource group provided for your lab. If one does not exist, select **Create new** and name it rg-upnatom-observability-<your-initials> e.g. `rg-upnatom-observability-jjg` |
| Name | appi-upnatom-agents-<your-initials> e.g. `appi-upnatom-agents-jjg` |
| Region | Select the region closest to you, or the region specified by your lab instructors |
| Log Analytics Workspace | Leave as the default, which will create a new workspace for you |

5. Select **Review + create** and then **Create**.
6. Wait for the deployment to complete and then select **Go to resource**.
7. On the **Overview** page, locate the **Connection string** value and copy it to a safe location, such as Notepad. You will need this in the next exercise.

> [!WARNING]
> Treat the connection string in the same way as any other environment-specific value. Each environment should send its telemetry to its own Application Insights resource, so this is an ideal candidate for the environment variables you worked with in Lab 1 - not something to be hard-coded and forgotten about.

8. Leave the Azure portal open - you will be returning to it throughout this lab.

## ✍️ Exercise 2: Configure agent-level telemetry for the Employee Policy Agent

Agent-level telemetry connects an individual Copilot Studio agent to its own Application Insights resource.

1. In a new browser tab, open Microsoft Copilot Studio by navigating to [https://copilotstudio.microsoft.com/](https://copilotstudio.microsoft.com/).
2. Use the environment selector to select the **Sandbox** environment.
3. Open the **Employee Policy Agent**.
4. Select **Settings** in the top right of the page and then select **Advanced**.
5. Expand the **Application Insights** section.
6. Paste the connection string you copied in the previous exercise into the **Connection string** field.
7. Configure the remaining settings as indicated below and then click on **Save**:

| Setting | Value |
|---|---|
| Enable logging | On |
| Log conversation details | On |
| Log sensitive Activity properties | Off |
| Node execution events | On |

> [!WARNING]
> **Log conversation details** captures the user ID, user name and the text of each message. Think carefully before enabling this in production, and make sure it is consistent with the data protection decisions you made in Lab 2. Your telemetry store should not become the easiest place to find sensitive data.

8. Close the **Settings** page to return to the agent.
9. Using the **Test your agent** pane, ask the agent at least five different questions to generate some telemetry. For example:
  - `How many days of annual leave am I entitled to?`
  - `What is the uniform policy for kitchen staff?`
  - `How do I report an accident at work?`
  - `Can I swap shifts with a colleague?`
  - `What is the recipe for the secret sauce?`
10. Take note of how the agent responds to each question, particularly the last one.

> [!TIP]
> Telemetry is logged for all conversations, including the ones you have in the test pane. You will see how to exclude test conversations from your queries later in this lab.

11. Leave Copilot Studio open if you plan to continue to the next exercise.

## ✍️ Exercise 3: Configure environment-level telemetry export

Agent-level telemetry relies on every maker remembering to configure it. Up-n-Atom also needs a setting that applies to every agent in an environment, and which is controlled by the AI Platform Team.

1. You should have the Power Platform admin center open from Lab 0; if not, open a new browser tab and navigate to [https://admin.powerplatform.microsoft.com](https://admin.powerplatform.microsoft.com).
2. In the left navigation, select **Manage** -> **Data export**.
3. Select the **App Insights** tab and then select **New data export**.
4. Enter the export details as indicated below and then click on **Next**:

| Setting | Value |
|---|---|
| Name of the export package | Up-n-Atom Agent Telemetry <Your Initials> e.g. `Up-n-Atom Agent Telemetry JJG` |
| Export type | Copilot Studio (preview) |

5. Select your **sandbox** environment and then click on **Next**.
6. Select the subscription, resource group and the Application Insights resource you created in Exercise 1, and then click on **Next**.
7. Review the details of the export package and then click on **Create**.

> [!IMPORTANT]
> There are several key considerations to be aware of when using this feature:
> - It is only available for **Managed Environments**.
> - Only a single export package can be configured for each Application Insights resource. If you receive an error at this stage, review the details with your lab instructors and then move on to the next exercise.
> - It can take up to **24 hours** for telemetry to start arriving following the creation of a new export package, so you will not see this data during the lab.
> - This is a preview feature, and is not recommended for use in production environments.

8. Verify that your new export package is shown in the list on the **Data export** page.
9. Take a moment to compare the two options you have now configured:

| | Agent-level telemetry | Environment-level export |
|---|---|---|
| Configured in | Copilot Studio, for each agent | Power Platform admin center, for each environment |
| Configured by | The maker of the agent | A Power Platform administrator |
| Application Insights table | `customEvents` | `dependencies` |
| Format | Copilot Studio events, such as messages and topics | OpenTelemetry-aligned traces, such as `InvokeAgent` and `ExecuteTool` |

10. Leave the current browser window open if you plan to continue to the next exercise.

## ✍️ Exercise 4: Connect the Double Double Insights agent to Application Insights

Marketing's Double Double Insights agent was built in Microsoft Foundry, not Copilot Studio. It still needs to send its telemetry to the same place.

1. In a new browser tab, open Microsoft Foundry by navigating to [https://ai.azure.com/](https://ai.azure.com/). Make sure the **New Foundry** toggle at the top of the page is switched on.
2. Open the Foundry project that contains the **Double Double Insights** agent.
3. In the left navigation, select **Build** -> **Agents**.
4. Select **Traces** at the top of the page.
5. Select **Connect**.
6. Select the Application Insights resource you created in Exercise 1 and then select **Connect**.

> [!TIP]
> If you do not see the **Connect** button, select **Manage** in the top right of the page, followed by **Project details**. From the **Connected resources** tab, select **Add connection** and then choose **Application Insights**.

7. Wait for the confirmation message to appear, indicating that the connection has been created successfully.
8. Select **Build** -> **Agents** and open the **Double Double Insights** agent.
9. Using the playground, ask the agent at least three different questions to generate some telemetry. For example:
  - `Which marketing campaign had the highest engagement last month?`
  - `Summarise customer sentiment for the Double Double burger.`
  - `Which channel should we prioritise for the next campaign?`
10. Navigate back to **Traces** and wait for your conversations to appear. This may take a few minutes; refresh the page if needed.
11. Select one of the traces to open it and review the details. Identify the following:
  - The overall duration of the request
  - Each of the individual steps (spans) taken by the agent, and how long each one took
  - Any calls to models or tools, including the inputs and outputs
  - The number of tokens consumed

> [!IMPORTANT]
> No code changes were needed to capture this information. Server-side tracing is enabled automatically for agents hosted in Foundry, as soon as an Application Insights resource is connected to the project.

12. Leave the current browser window open if you plan to continue to the next exercise.

## ✍️ Exercise 5: Interrogate agent telemetry with KQL

Both agents are now sending telemetry to the same Application Insights resource. You will now use Kusto Query Language (KQL) to find out what is actually going on.

1. Navigate back to your Application Insights resource in the Azure portal.
2. In the left navigation, select **Monitoring** -> **Logs**.
3. Close the **Queries hub** dialog if it appears, and switch the query editor from **Simple mode** to **KQL mode**.
4. Enter the following query and then select **Run** to return the telemetry logged by the Employee Policy Agent:

```kusto
customEvents
| where timestamp > ago(1h)
| take 50
```

> [!TIP]
> If no results are returned, wait a few minutes and try again. It can take a short while for telemetry to be ingested and become available to query.

5. Expand one of the rows that has been returned, followed by the `customDimensions` field. Review the properties that have been captured, such as `channelId`, `text` and `designMode`.
6. Run the following query to exclude any telemetry that was generated from the Copilot Studio test pane:

```kusto
customEvents
| where timestamp > ago(1h)
| extend isDesignMode = tostring(customDimensions['designMode'])
| where isDesignMode == "False"
```

7. No results should be returned, as all of your conversations so far have taken place in the test pane. Change the value from `"False"` to `"True"` and run the query again to confirm this.
8. Run the following query to summarise the types of events that have been logged, and display them as a chart:

```kusto
customEvents
| where timestamp > ago(1h)
| summarize eventCount = count() by name
| order by eventCount desc
| render barchart
```

9. Run the following query to return the traces that have been logged by the Double Double Insights agent:

```kusto
dependencies
| where timestamp > ago(1h)
| extend operationName = tostring(customDimensions['gen_ai.operation.name'])
| project timestamp, name, operationName, duration, success, resultCode, operation_Id
| order by timestamp desc
```

10. Review the results, and take note of how each of the spans belonging to the same request share an `operation_Id` value.
11. Run the following query to identify which operations are the slowest. Note the use of percentiles, which reveal the outliers that are hidden by an average:

```kusto
dependencies
| where timestamp > ago(1h)
| summarize requestCount = sum(itemCount),
    avgDuration = avg(duration),
    p95Duration = percentile(duration, 95)
    by name
| order by p95Duration desc
```

12. Finally, run the following query to look for any failures across both agents:

```kusto
union dependencies, exceptions
| where timestamp > ago(1h)
| where itemType == "exception" or success == false
| summarize failureCount = sum(itemCount) by bin(timestamp, 5m), itemType
| render timechart
```

> [!TIP]
> Use `sum(itemCount)` instead of `count()` when calculating totals. If sampling has been enabled to reduce costs, a single row can represent more than one event, and `count()` will under-report what actually happened.

13. Leave the **Logs** page open if you plan to continue to the next exercise.

## ✍️ Exercise 6: Monitor agents with workbooks, dashboards and alerts

Nobody at Up-n-Atom wants to run KQL queries on a Friday lunchtime. The final step is to make the important information visible at a glance, and to be notified automatically when something goes wrong.

1. You should have your Application Insights resource open from the previous exercise; if not, navigate there now.
2. In the left navigation, select **Monitoring** -> **Workbooks**.
3. In the workbooks gallery, locate and open the **Copilot Studio Dashboard** workbook.
4. Review the information shown for the Employee Policy Agent, including the total number of conversations, latency, exceptions, tool usage and topic analytics.

> [!IMPORTANT]
> The Copilot Studio Dashboard workbook is currently a preview feature. Anyone you share the workbook with will need at least the **Reader** role on the Application Insights resource in order to view it.

5. Navigate back to **Monitoring** -> **Logs** and run the following query:

```kusto
customEvents
| where timestamp > ago(24h)
| summarize eventCount = count() by bin(timestamp, 15m)
| render timechart
```

6. Select **Save** -> **Pin to** -> **Azure dashboard**.
7. Select **Create new**, enter the dashboard name as indicated below and then select **Pin**:

| Setting | Value |
|---|---|
| Type | Private |
| Dashboard name | Up-n-Atom Agent Operations - <Your Initials> e.g. `Up-n-Atom Agent Operations - JJG` |

8. In the left navigation, select **Monitoring** -> **Alerts**.
9. Select **Create** -> **Alert rule**.
10. On the **Condition** tab, select **Custom log search** as the signal and then enter the following query:

```kusto
dependencies
| where success == false
| summarize failedCount = sum(itemCount) by name
```

11. Configure the remaining settings on the **Condition** tab as indicated below and then select **Next: Actions**:

| Setting | Value |
|---|---|
| Measure | failedCount |
| Aggregation type | Total |
| Aggregation granularity | 5 minutes |
| Split by dimensions | Leave as the default |
| Operator | Greater than |
| Threshold value | 5 |
| Frequency of evaluation | 5 minutes |

12. Select **Use action groups** -> **Create action group**, enter the details indicated below and then select **Next: Notifications**:

| Setting | Value |
|---|---|
| Resource group | The resource group that contains your Application Insights resource |
| Action group name | ag-upnatom-ai-platform-<your-initials> e.g. `ag-upnatom-ai-platform-jjg` |
| Display name | AI Platform |

13. Select **Email/SMS message/Push/Voice** as the notification type, name it `Email AI Platform Team`, select **Email**, enter your lab email address and then select **OK**.
14. Select **Review + create** and then **Create** to save the action group and return to the alert rule.
15. Select **Next: Details** and enter the following values:

| Setting | Value |
|---|---|
| Resource group | The resource group that contains your Application Insights resource |
| Severity | 2 - Warning |
| Alert rule name | Up-n-Atom Agent Failures - <Your Initials> e.g. `Up-n-Atom Agent Failures - JJG` |
| Alert rule description | Raised when an agent records more than 5 failed operations in a 5 minute period |

16. Select **Review + create** and then **Create**.
17. Select **Alert rules** at the top of the **Alerts** page and verify that your new alert rule is listed and enabled.

> [!TIP]
> Alerts based on a fixed threshold work best alongside the anomaly detection that Application Insights provides out of the box. A threshold tells you when something has definitely gone wrong; anomaly detection tells you when something has started to look unusual.

18. Take a moment to reflect on the uncomfortable questions that were asked back in Lab 0, and how the foundation you have built during this workshop helps Up-n-Atom Burger Inc to answer each of them:

| Question | Answered by |
|---|---|
| How are changes tested and deployed? | Lab 1 - Solutions, environment variables and pipelines |
| What organisational data can they access? | Lab 2 - Microsoft Purview |
| Who owns these agents? How do we know what is running in production? | Lab 3 - Agent 365 |
| What happens when an agent behaves unexpectedly? | Lab 4 - Application Insights |

**Congratulations, you've finished Lab 4 🥳**