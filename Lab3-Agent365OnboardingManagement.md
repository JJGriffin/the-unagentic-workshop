# Lab 3 - Agent 365 Onboarding and Management

In this lab, you will see how to onboard a non-Microsoft agent into the Agent 365 platform and then work with the various management features for the agents you deployed in Lab 1.

## Lab Overview

### 🎯 Goal

- Validate the Agent 365 CLI prerequisites for your tenant.
- Create an agent blueprint for a non-Microsoft agent, giving it a governed identity.
- Review the permissions the agent requests and understand who needs to consent to them.
- Assign a sponsor and owner so that the agent has clear accountability.
- Locate and classify agents in the Agent 365 registry.
- Review the available lifecycle actions and turn a signal into a governance case.

### ✅ Prerequisites

- Make sure you have completed all steps and pre-requisites in [Lab 0](Lab0-ConfigureLabEnvironment.md) and [Lab 1](Lab1-ConfigureAgenticALM.md).
- The [Agent 365 CLI](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/agent-365-cli#install-the-agent-365-cli) installed and validated as part of Lab 0.

### 📖 Scenario

So far, the AI Platform Team has focused on the agents it already knew about: the **Employee Policy Agent** built in Copilot Studio, and Marketing's **Double Double Insights** agent built in Microsoft Foundry.

Then Procurement mentioned, almost in passing, that they have an agent too.

The **Procurement Intake Agent** was built by an external supplier on a non-Microsoft framework. It takes purchase requests from restaurant managers - everything from burger buns to fryer oil - and raises them with the procurement team. It works. It authenticates using a service principal that somebody created eighteen months ago. And nobody can say with any confidence who owns it.

A service principal is a technical identity. It tells you that something can sign in. It does not tell you what that something is for, who is accountable for it, or what should happen when its creator leaves the organisation.

Up-n-Atom Burger Inc does not need to rebuild the Procurement Intake Agent. The objective is to leave the agent exactly where it was built, and bring it under the same control plane as every other agent in the organisation, with a **governed identity, accountable owners and a managed lifecycle**.

### ⌛ Length

Approximately 45-60 minutes

## ✍️ Exercise 1: Validate Agent 365 CLI prerequisites

The Agent 365 CLI (`a365`) is the route in for any non-Microsoft agent, regardless of what was used to build it.

1. Open a terminal session on your current machine (Command Prompt, PowerShell etc.)
2. Run the following commands to create and move into a working folder for the Procurement Intake Agent:

```bash
mkdir upnatom-procurement-intake
cd upnatom-procurement-intake
```

3. Run the following command and hit RETURN to verify that the Agent 365 CLI is still available:

```bash
a365 -h
```

4. Review the list of available commands. Take note of the following, which map to the stages of onboarding an agent:

| Command | Purpose |
|---|---|
| `a365 setup blueprint` | Creates the agent blueprint and configures its permissions |
| `a365 develop` | Manages the tools, such as MCP servers, that the agent can use |
| `a365 deploy` | Deploys the agent application code to Azure |
| `a365 publish` | Builds the package used to publish the agent via the admin center |

5. Run the following command to check that your tenant and machine meet all of the requirements:

```bash
a365 setup requirements
```

6. If prompted, sign in using the credentials provided by your lab instructors.
7. Review the summary shown once all of the checks have finished. Confirm that there are no failed checks; if there are, review the resolution guidance provided in the output and ask your lab instructors for assistance.

> [!TIP]
> `a365 setup requirements` does not need a configuration file and does not make any changes to your agent, so it is safe to run in any folder at any time. Run it first whenever something is not behaving as expected.

8. Leave the terminal window open if you plan to continue to the next exercise.

## ✍️ Exercise 2: Create the agent blueprint

The blueprint is the reusable definition of the agent, and the anchor for its policies. Creating it is the moment a non-Microsoft agent gets a real enterprise identity.

1. You should have the terminal open in the `upnatom-procurement-intake` folder from the previous exercise; if not, open a new terminal session and navigate there now.
2. Run the following command to preview what will be created, **without** making any changes. Make sure to replace `<your-initials>` with your own initials and `<Your Tenant ID>` with the tenant ID provided by your lab instructors:

```bash
a365 setup blueprint --agent-name "upnatom-procurement-intake-<your-initials>" --tenant-id <Your Tenant ID> --no-endpoint --dry-run
```

> [!IMPORTANT]
> The `--no-endpoint` option creates the blueprint only, without registering a messaging endpoint. The Procurement Intake Agent is hosted by an external supplier, so for the purposes of this lab we are only bringing its identity under governance. We will **not** be deploying any agent code.

3. Review the output and confirm that it describes the creation of an agent blueprint, using the name you supplied.
4. Run the command again, this time without the `--dry-run` option, to create the blueprint:

```bash
a365 setup blueprint --agent-name "upnatom-procurement-intake-<your-initials>" --tenant-id <Your Tenant ID> --no-endpoint
```

5. Wait for the command to complete. This may take several minutes.
6. Once the command has finished, verify that a new file called `a365.generated.config.json` has been created in the current folder:

```bash
code a365.generated.config.json
```

7. Review the contents of the file and locate the identifiers that have been generated for the blueprint.

> [!WARNING]
> Treat the generated configuration file with care. It describes the identity of your agent and should be handled in the same way as any other environment-specific configuration - do not paste its contents into chats, tickets or documents.

8. Take a moment to map what you have just created to the Agent ID object model:

| Object | Description | Created in this lab? |
|---|---|---|
| Blueprint | The reusable agent definition and policy anchor | Yes |
| Blueprint principal | The instance of that blueprint in your tenant | Yes |
| Agent identities | One or more deployed identities, created from the blueprint | Not yet - these are created for each agent instance |
| Agent user | An optional user account, only needed if a target system requires one | No |

9. Leave the terminal window open if you plan to continue to the next exercise.

## ✍️ Exercise 3: Review the agent's permissions

A blueprint with no permissions cannot do very much. Every agent identity created from the blueprint automatically inherits the permissions granted to it, so this is a decision that deserves scrutiny.

1. You should have the terminal open in the `upnatom-procurement-intake` folder from the previous exercise; if not, navigate there now.
2. Run the following command to review the permission options that are available:

```bash
a365 setup permissions -h
```

3. Review the subcommands that are listed and what each one would grant:

| Subcommand | Grants access to |
|---|---|
| `mcp` | MCP tool servers, such as those provided by Work IQ |
| `bot` | The messaging API, so the agent can send and receive messages |
| `copilotstudio` | Copilot Studio agents, so they can be invoked by this agent |
| `custom` | Any additional Microsoft Graph or custom API permissions |

4. Run the following command to request the MCP permissions for your blueprint, ensuring that you replace `<your-initials>` with your own initials.

```bash
a365 setup permissions mcp --agent-name "upnatom-procurement-intake-<your-initials>"
```

5. Review the output carefully. The result will depend on the role that has been assigned to your lab account:
  - If your account is a **Global Administrator**, the permissions are granted immediately.
  - If your account is **not** a Global Administrator, the CLI completes everything it is able to and then prints the next steps, including a consent link, for a Global Administrator to complete.

> [!IMPORTANT]
> Do **NOT** attempt to work around a missing consent. This separation of duties is deliberate: the developer requests access, and an administrator decides whether to grant it. If consent is outstanding, simply take note of the next steps shown and move on.

6. Before continuing, consider the request using the three-layer model covered earlier in the workshop:

| Layer | Question to ask |
|---|---|
| Declared capability | What does the tool or MCP server say that it can do? |
| Requested permission | Which scopes, resources or operations is the agent asking for? |
| Data authorisation | What can the agent identity actually reach, once the permission is granted? |

> [!WARNING]
> Available does not mean authorised. Approving a tool does not create permission to the underlying data, and the layer most likely to make an approved tool unsafe is the one nobody reviewed.

7. Close the terminal window. The remaining exercises will be completed in the browser.

## ✍️ Exercise 4: Assign a sponsor and owner

The Procurement Intake Agent now has an identity. It does not yet have anybody who is accountable for it.

1. Open a new browser tab and navigate to the Microsoft Entra admin center at [https://entra.microsoft.com/](https://entra.microsoft.com/). You should already be signed in with your lab credentials from the earlier labs.
2. In the left navigation, expand **Entra ID** and select **Agents**.
3. Review the overview page, taking note of the total number of agent identities and blueprints in the tenant.
4. Select **Agent blueprints**.
5. Search for and open the blueprint you created in the previous exercises, e.g. `upnatom-procurement-intake-jjg`.
6. Review the following details for the blueprint:
  - The blueprint name and identifiers, and verify that they match the values in your `a365.generated.config.json` file
  - The permissions that have been requested, and whether consent has been granted
  - Any agent identities that have been created from the blueprint
7. Open the **Owners and sponsors** page for the blueprint.
8. Review the currently assigned sponsors and owners, then assign the following:

| Role | Value | Accountable for |
|---|---|---|
| Sponsor | Your own lab account | The business purpose of the agent |
| Owner | Your own lab account | The identity, lifecycle and access administration of the agent |

> [!TIP]
> In a production tenant, the sponsor and owner should be different people. The sponsor is the business representative who can answer "why does this agent exist?", while the owner is the technical administrator who can answer "what can it access?".

9. Save your changes and verify that your lab account is now listed as both a sponsor and an owner.
10. Take a moment to answer the following questions:
  - What should happen to the Procurement Intake Agent if its sponsor changes role or leaves Up-n-Atom Burger Inc?
  - Who should be notified, and who needs to approve the successor?
  - What would need to be reviewed if there was no approved successor?

> [!WARNING]
> An agent without an owner does not stop working. It keeps running with all of the access it was originally given, and nobody is watching it. Always transfer sponsorship **before** it is needed.

11. Leave the current browser window open if you plan to continue to the next exercise.

## ✍️ Exercise 5: Explore the Agent 365 registry

Identity tells you who an agent is. The registry tells you which agents exist in the first place.

1. You should have the **Agent 365** admin center open from Lab 0; if not, open a new browser tab and navigate to [https://admin.cloud.microsoft/#/agents/overview](https://admin.cloud.microsoft/#/agents/overview).
2. Review the **Overview** page, taking note of the summary information that is provided for the agents in the tenant.
3. In the left navigation, select **Agents** -> **All agents** and then select the **Registry** tab.
4. Review the summary shown at the top of the registry and take note of the following values:

| Value | Description |
|---|---|
| Total agents | The number of agents that are available in the tenant |
| Agents without owners | The number of agents that no longer have an owner in the organisation |
| Unmanaged agents | The number of agents created or managed outside of Agent 365 |

5. Use the **Publisher Type** filter to view each of the following categories in turn and review the agents that are returned:
  - Microsoft agents
  - External partner-built agents
  - Published by your org
  - Shared by creator
6. Clear the filter, then use the **Platform** filter to show only the agents that have been built using Copilot Studio.
7. Use the **Search** box to locate the **Employee Policy Agent** you deployed in Lab 1.

> [!IMPORTANT]
> The same agent can legitimately appear more than once in the registry, for example as both **Shared by creator** and **Published by your org**. These represent separate lifecycle records for the same underlying agent, and are not an error. If you cannot see the agent at all, make sure you do not have a filter applied; an agent that has only been published in Copilot Studio may not yet be visible in the registry.

8. Select the agent to open its details and review the information that is available, including:
  - The publisher and platform
  - The channels the agent is available in
  - The owner of the agent
  - The data sources and tools the agent is using
  - Any activity or risk information that has been recorded
9. Using the information shown, classify the agent by completing the table below:

| Signal | Administrative question | Your answer |
|---|---|---|
| Publisher | Is this a Microsoft, partner or organisational agent? | |
| Channel | Where is the agent available or deployed? | |
| Owner | Is there a named, current owner? | |
| Activity | Is the agent being used, and by whom? | |

> [!WARNING]
> Inventory is visibility, not approval. An agent appearing in the registry tells you that it exists; it does not tell you that anybody has agreed that it should. Equally, a familiar publisher is helpful for routing a review, but it is not proof of trust.

10. Leave the current browser window open if you plan to continue to the next exercise.

## ✍️ Exercise 6: Manage the agent lifecycle

Finding an agent is only useful if you are able to do something about it.

1. You should have the agent **Registry** open from the previous exercise; if not, navigate there now.
2. Select the **Agents without owners** summary to filter the list and review any agents that are returned.
3. Clear the filter, then locate and select the **Employee Policy Agent**.
4. Review the actions that are available for the agent. Depending on the type of agent and how it has been published, these may include:
  - Publishing or deploying the agent to specific users and groups
  - Assigning or changing the owner of the agent
  - Blocking the agent, so that it can no longer be used
  - Removing or deleting the agent

> [!IMPORTANT]
> Do **NOT** block, remove or delete any agents during this exercise. The lab tenant is shared, and these actions will affect other attendees. Review the options that are available only.

5. For each of the actions available, identify which stage of the agent lifecycle it supports:

| Stage | Description |
|---|---|
| Activate | Publish or start the agent, only once ownership, access, tools and policy have been approved |
| Operate | Monitor the activity, effectiveness, risk and ownership of the agent |
| Restrict or retire | Block, stop, reassign or delete the agent through the supported lifecycle path |

6. Imagine that the registry has flagged the Procurement Intake Agent as an agent without an owner, shortly after its original creator left the organisation. Using what you have learned in this lab, work through the signal and record your answers to turn it into a governance case:

| Step | Question to answer |
|---|---|
| Signal | Which agent, activity and time window are involved, and what was detected? |
| Scope | Who is the publisher, which channels and tools are involved, and what data is affected? |
| Control | Is this an identity, registry, policy, tool or data control that needs to change? |
| Closure | Who owns the action, by when, and how will it be retested and evidenced? |

> [!TIP]
> Always apply the fix at the layer that owns the problem. Blocking an agent in the registry stops it from being used, but it does not remove the access its identity has to the underlying data - that needs to be addressed using identity, permission and Microsoft Purview controls.

7. Leave all browser tabs open if you plan to continue to the next lab.

**Congratulations, you've finished Lab 3 🥳**
