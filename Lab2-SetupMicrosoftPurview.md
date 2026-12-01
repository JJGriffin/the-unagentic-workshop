# Lab 2 - Setup Microsoft Purview

In this lab, you will setup the necessary components in Microsoft Purview to manage and govern the agents deployed in Lab 1.

## Lab Overview

### 🎯 Goal

- Discover how AI apps and agents are being used with Data Security Posture Management (DSPM).
- Create a custom sensitive information type for Up-n-Atom data.
- Create and publish a sensitivity label.
- Create a data loss prevention (DLP) policy for Copilot interactions in simulation mode.
- Review recommended AI protections and run a data risk assessment.
- Verify AI activity using Microsoft Purview Audit.

### ✅ Prerequisites

- Make sure you have completed all steps and pre-requisites in [Lab 0](Lab0-ConfigureLabEnvironment.md) and [Lab 1](Lab1-ConfigureAgenticALM.md).
- Access to the Microsoft Purview portal using the credentials provided by your lab instructors.

### 📖 Scenario

In Lab 1, you gave the **Employee Policy Agent** a controlled, repeatable and auditable route to production.

That solved *how* the agent moves between environments. It did not answer a far more uncomfortable question: **what organisational data can it actually reach?**

The Employee Policy Agent answers questions using HR content stored in SharePoint. Nobody is entirely sure what else lives in those sites. Somewhere between the holiday policy and the uniform guidelines, there are documents containing employee identifiers, salary bands and - rumour has it - a copy of the closely guarded Up-n-Atom secret sauce recipe.

Agents honour existing permissions. They are also extremely good at finding things that people had forgotten were shared with everyone.

Before any more agents go live, the AI Platform Team has been asked to put the data foundations in place. The objective is not to switch on every Microsoft Purview feature. The objective is to follow a deliberate sequence: **discover** what is happening, **protect** what matters, **govern** what is generated, and **detect and respond** when something goes wrong.

### ⌛ Length

Approximately 45-60 minutes

## ✍️ Exercise 1: Discover AI and agent activity with DSPM

Discovery comes before protection. You will start by reviewing what Microsoft Purview already knows about AI usage in the tenant.

1. You should have the Microsoft Purview portal open from Lab 0; if not, open a new InPrivate browser session, navigate to [https://purview.microsoft.com/](https://purview.microsoft.com/) and sign in using your lab credentials.
2. Select **Solutions** -> **DSPM** to open Data Security Posture Management. You can also navigate there directly using [https://purview.microsoft.com/dspm/posture](https://purview.microsoft.com/dspm/posture).
3. On the **Posture** page, review the initial setup tasks and confirm that **Microsoft Purview Audit** is shown as enabled. Do **not** change any tenant-wide settings.

> [!IMPORTANT]
> DSPM needs activity data before it can show anything useful. Audit must be enabled so that AI prompts and responses are logged, and it can take up to 24 hours for new activity to surface. Do not be alarmed if some pages are sparsely populated in a fresh lab tenant.

4. Select **Discover** -> **Apps and agents**.
5. Review the AI apps and agents that have been used across the organisation. Look for the **Employee Policy Agent** you worked with in Lab 1, and note for each entry:
  - How often it is being used and whether usage is increasing
  - Whether it has accessed sensitive data
  - Whether it is currently protected by any Microsoft Purview policies
6. Select **Discover** -> **Activity explorer**.
7. Select the **AI activities** tab and review the available events. Use the filters to narrow the results by app, user or activity type.
8. Select an individual event, if one is available, and review the details shown. Take note of whether the prompt and response contained any sensitive information types.
9. Take a moment to answer the following questions, based on what you have seen so far:
  - Which AI apps and agents are in use at Up-n-Atom Burger Inc?
  - Is any sensitive information appearing in prompts or responses?
  - Which agents are not covered by any protection today?

> [!TIP]
> Use discovery insights to decide where protection is needed. Policies that reflect real activity and real risk are far easier to justify than policies that block everything "just in case".

10. Leave the Microsoft Purview portal open if you plan to continue to the next exercise.

## ✍️ Exercise 2: Create a custom sensitive information type

Microsoft Purview includes hundreds of built-in sensitive information types (SITs), such as credit card and passport numbers. None of them know what an Up-n-Atom employee ID looks like.

Up-n-Atom employee IDs always follow the same format: the letters `UNA`, a hyphen and six digits, e.g. `UNA-004217`.

1. In the Microsoft Purview portal, select **Solutions** -> **Information Protection**.
2. In the left navigation, select **Classifiers** -> **Sensitive info types (classic)**.
3. Select **Create sensitive info type**.
4. Enter the following values and then click **Next**:

| Field | Value |
|---|---|
| Name | Up-n-Atom Employee ID - <Your Initials> e.g. `Up-n-Atom Employee ID - JJG` |
| Description | Detects Up-n-Atom Burger Inc employee identifiers in the format UNA-000000 |

5. On the **Define patterns for this sensitive info type** page, select **Create pattern**.
6. Configure the pattern using the values below:

| Setting | Value |
|---|---|
| Confidence level | High confidence |
| Primary element | Select **Add primary element** -> **Regular expression** |
| ID | `UpnAtomEmployeeId` |
| Regular expression | `\bUNA-\d{6}\b` |
| Supporting elements | Select **Add supporting elements or group of elements** -> **Keyword list**, give it the ID `UpnAtomEmployeeKeywords` and add the keywords `employee`, `employee id`, `staff number` and `payroll` (one per line) |
| Character proximity | 300 characters |

7. Select **Done** to save the regular expression, then **Create** to save the pattern and click **Next**.
8. Leave the recommended confidence level as **High confidence** and click **Next**.
9. Review the settings, click **Create** and then **Done**.
10. On your local machine, create a new text file named `employee-sample.txt` with the following content:

```text
Up-n-Atom Burger Inc - Shift Supervisor Onboarding

Employee: Walter Patty
Employee ID: UNA-004217
Payroll band: C
```

11. Back in the Microsoft Purview portal, open the sensitive info type you have just created and select **Test**.
12. Upload the `employee-sample.txt` file and select **Test**.
13. Review the results and verify that a single match is returned for your sensitive info type.

> [!TIP]
> Always test a custom sensitive info type before you use it in a policy. A pattern that is too loose generates noise and false positives; a pattern that is too tight silently misses the data you were trying to protect.

14. Leave the Microsoft Purview portal open if you plan to continue to the next exercise.

## ✍️ Exercise 3: Create and publish a sensitivity label

Sensitivity labels travel with the content. Copilot and agents follow the protections applied by a label when they read content, and responses based on labelled content inherit the label.

1. You should have the **Information Protection** solution open from the previous exercise; if not, navigate there now.
2. In the left navigation, select **Sensitivity labels**.
3. Select **Create a label**.
4. Enter the label details as specified below and then click **Next**:

| Field | Value |
|---|---|
| Name | Confidential HR - <Your Initials> e.g. `Confidential HR - JJG` |
| Display name | Confidential HR - <Your Initials> e.g. `Confidential HR - JJG` |
| Description for users | Use for Up-n-Atom HR content that contains employee data and must not be shared outside of Human Resources |
| Description for admins | Workshop label used to protect HR content accessed by Copilot and agents |

5. On the **Define the scope for this label** page, make sure **Files & other data assets** is selected and then click **Next**.
6. On the **Choose protection settings for the types of items you selected** page, select **Apply content marking** and then click **Next**.
7. Turn on **Content marking**, select **Add a footer**, customise the text to `Confidential - Up-n-Atom HR` and then click **Next**.
8. Skip the remaining pages by clicking **Next** until you reach the **Review your settings and finish** page. Do **not** configure auto-labelling at this stage.
9. Click **Create label**, select **Don't create a policy yet** and then click **Done**.

> [!WARNING]
> A sensitivity label does nothing until it is published. Creating a label and forgetting to publish it is one of the most common reasons why "the label isn't showing up".

10. On the **Sensitivity labels** page, select your new label and then select **Publish label**.
11. Work through the **Create policy** wizard, using the values indicated below:

| Setting | Value |
|---|---|
| Sensitivity labels to publish | Your `Confidential HR - <Your Initials>` label |
| Admin units | Leave as the default |
| Users and groups | Select **Choose user or group** and add **only** your own lab account |
| Policy settings | Leave all options unselected |
| Default label for documents | None |
| Name | Up-n-Atom HR Label Policy - <Your Initials> e.g. `Up-n-Atom HR Label Policy - JJG` |

12. Review the settings, click **Submit** and then **Done**.

> [!IMPORTANT]
> It can take up to 24 hours for a newly published label to appear in Microsoft 365 apps. You do not need to wait for this to complete the rest of the lab.

13. Leave the Microsoft Purview portal open if you plan to continue to the next exercise.

## ✍️ Exercise 4: Create a DLP policy for Copilot interactions

Labels describe how sensitive content is. DLP decides what is allowed to happen to it.

You will now create a DLP policy that stops Copilot from processing content carrying your new label. You will deploy it in **simulation mode**, so you can see what the policy *would* do before it affects anyone.

1. In the Microsoft Purview portal, select **Solutions** -> **Data Loss Prevention**.
2. In the left navigation, select **Policies** and then **Create policy**.
3. When asked what type of data you want to protect, choose the option covering **data stored in connected sources**, such as Microsoft 365 locations.
4. Select **Custom** as the category and **Custom policy** as the regulation, then click **Next**.
5. Enter the following values and then click **Next**:

| Field | Value |
|---|---|
| Name | Up-n-Atom HR Copilot Protection - <Your Initials> e.g. `Up-n-Atom HR Copilot Protection - JJG` |
| Description | Prevents Copilot from processing content labelled as Confidential HR |

6. On the **Assign admin units** page, leave the default selected and click **Next**.
7. On the **Choose where to apply the policy** page, select **only** the **Microsoft 365 Copilot and Copilot Chat** location. Deselect all other locations and then click **Next**.
8. Select **Create or customize advanced DLP rules** and then click **Next**.
9. Select **Create rule** and configure the rule as indicated below:

| Setting | Value |
|---|---|
| Name | Block Copilot processing of Confidential HR content |
| Conditions | Select **Add condition** -> **Content contains** -> **Add** -> **Sensitivity labels** and choose your `Confidential HR - <Your Initials>` label |
| Actions | Select **Add an action** and choose the action that **prevents Copilot from processing content** |
| Incident reports | Turn on **Send an alert to admins when a rule match occurs** and leave the severity as **Low** |

10. Click **Save** to save the rule and then click **Next**.
11. On the **Policy mode** page, select **Run the policy in simulation mode** and then click **Next**.

> [!WARNING]
> Never turn on a brand new DLP policy straight away in a production tenant. Simulation mode lets you evaluate the impact, tune the rules and brief the affected teams before anything is actually blocked.

12. Review the settings, click **Submit** and then **Done**.
13. On the **Policies** page, verify that your policy is listed with a mode of **In simulation**.
14. Leave the Microsoft Purview portal open if you plan to continue to the next exercise.

## ✍️ Exercise 5: Review recommended protections and assess oversharing

You have now built the foundations by hand. DSPM can also recommend protections for you and highlight where content is overshared - which matters a great deal once agents start grounding their answers on it.

1. Navigate back to **Solutions** -> **DSPM**.
2. Select **Objectives** and review the data security objectives that are available, such as preventing data exposure in Copilot interactions and preventing the oversharing of sensitive data.
3. Open one of the objectives and review the key metrics and the prioritised actions that are suggested.
4. Select **Tasks and actions** -> **Remediation actions**.
5. Review the policies that Microsoft Purview is able to create for you automatically. For each one, identify:
  - Which Microsoft Purview solution owns the policy (for example DLP, Insider Risk Management or Communication Compliance)
  - Which AI apps or agents it would apply to
  - Whether it would detect, or actively block, the activity

> [!IMPORTANT]
> These automatic policies apply to the **whole tenant**. For the purposes of this lab, review them only. Do **NOT** create them unless your lab instructors ask you to.

6. Select **Discover** -> **Data risk assessments**.
7. Open the default assessment, if one is available, and review the results. If no assessment has run yet, review the options available under **Create custom assessment** and then cancel out of the wizard.
8. For any SharePoint site listed, select it and review the following:
  - The number of sensitive items it contains
  - How widely the items are shared, including any organisation-wide or anonymous links
  - The remediation options that are suggested

> [!TIP]
> Oversharing is not a new problem; agents simply make it far more visible. Fixing permissions at the source protects the data from every agent, not just the one you happen to be reviewing.

9. Leave the Microsoft Purview portal open if you plan to continue to the next exercise.

## ✍️ Exercise 6: Verify AI activity with Microsoft Purview Audit

The final step is to prove who did what. Microsoft Purview Audit records when users interact with Copilot and other AI applications, providing the evidence needed for investigations and compliance reviews.

1. In the Microsoft Purview portal, select **Solutions** -> **Audit**.
2. On the **Search** page, configure a new search using the values below:

| Setting | Value |
|---|---|
| Date and time range | The last 7 days |
| Activities - friendly names | Search for and select the activities relating to **Copilot** and **AI app** interactions |
| Users | Leave blank |
| Search name | Up-n-Atom AI Activity - <Your Initials> e.g. `Up-n-Atom AI Activity - JJG` |

3. Click **Search**. The search will be queued and may take several minutes to complete.
4. Once the search status shows as **Completed**, select it to open the results.
5. Select an individual record, if any are returned, and review the details. Identify the following:
  - The user who performed the interaction
  - The app or agent that was involved
  - The date and time of the interaction
  - Any resources that were accessed in order to generate the response
6. Leave all browser tabs open if you plan to continue to the next lab.

**Congratulations, you've finished Lab 2 🥳**