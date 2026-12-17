> [!IMPORTANT]
> This project is _community supported_. This means that you should not contact
> Qlik Support for help with these apps. See below for additional information
> on how to raise issues on this repository to ask for help.

# Qlik Cloud AI Analyzer

> **Note**
> This application is one of a set of community built and supported monitoring apps for Qlik Cloud.
> For links to all monitoring apps, visit the [Qlik Cloud Monitoring Apps](https://github.com/qlik-oss/qlik-cloud-monitoring-apps) repository.

The AI Analyzer is a Qlik Sense application built for Qlik Cloud, which helps you to analyze and monitor Qlik Answers and MCP usage across your tenant. It replaces the legacy Answers Analyzer.

The goal of the app is to track the **who / what / where** of AI usage in your tenant. It shows which users are consuming questions, in which spaces that consumption is happening, and through what medium (for example, Qlik Answers within a specific application, or usage via MCP). It covers both **Qlik Answers** and **Qlik Answers (Legacy)** assistants.

It provides information such as:

* **Who** – which users are asking questions, how many they've asked this month vs. last month, and how their usage is trending
* **Where** – which spaces and assets (resources) the questions are being asked against
* **What / How** – the source of each question (e.g. Qlik Answers in a given app, or MCP), and for MCP, which tools are being called, by which user agent, and with what latency
* **Trends** – monthly usage (current year vs. prior), daily usage (current month vs. prior), and accumulated usage (current month vs. prior)
* **Quality / feedback** – thumbs up and down votes on answers, with the reason, comment and review status, and which questions received positive, negative, mixed or no feedback
* **Knowledge base usage** – which knowledge base documents are actually cited in answers, how often and how recently, and which documents are never cited

**Overview sheet**

![Overview sheet in the AI Analyzer](images/Overview%20Sheet.png)

**MCP Detail sheet**

![MCP Detail sheet in the AI Analyzer](images/MCP%20Sheet.png)

## Installing / Updating

These applications can be installed via an interactive Qlik Automate [installer](https://community.qlik.com/t5/Official-Support-Articles/Qlik-Cloud-Monitoring-Apps-Workflow-Guide/ta-p/2134140) or [manually](/../../releases) using the PDF guide.

## Configuration

After importing the app, open the load script and go to the **Variable Set Up / Config** tab. Four variables need to be populated before the first reload:

| Variable | Description |
| --- | --- |
| `vDataConnection` | The REST data connection the app uses to call the Qlik Cloud APIs. See [Data connection requirements](#data-connection-requirements) below. |
| `vQVDSpaceName` | The name of an **existing** space where the QVDs produced by this app will be stored. |
| `vQVDFolderName` | The name of the folder within the above space that the QVDs will be placed in. This folder does **not** need to exist beforehand. |
| `vIncrementalMode` | `0` = full load on every reload. `1` = incremental reloads after the initial full load. |

The first reload (and every reload when `vIncrementalMode` is `0`) loads data from the start of the month roughly 90 days back. With incremental mode on, later reloads add new data to the stored QVDs, so history builds up from that point forward.

### Data connection requirements

If you already have other Qlik Cloud monitoring apps installed, you can reuse the data connection those apps use.

If not, create a REST connection to any Qlik Cloud API endpoint on your tenant and make sure that:

* The **Allow "WITH CONNECTION"** option is checked.
* The owner of the connection (specifically, the owner of the API key used in the connection) has:
  * the **Tenant Admin** role,
  * the **Audit Admin** role, and
  * permission for **Features and Actions > Agentic AI > Data analysis**, granted either through the default user permissions or a custom role.

### Multi-tenant support

The app can also report on AI usage across multiple tenants. In multi-tenant mode, each tenant stores the QVDs it produces in its own cloud storage location (for example, Amazon S3), and a designated parent app pulls that data together into a single view. The following variables control this behavior:

| Variable | Description |
| --- | --- |
| `vu_multi_tenant_enabled` | `0` = multi-tenant support off. `1` = multi-tenant support on. |
| `vu_is_parent_app` | When running in multi-tenant mode, set to `1` to make this app the parent, which pulls data from the other tenants into itself. |
| `vMulti_Tenant_Storage_Location` | The data connection for the cloud storage location (e.g. S3) where the QVDs produced for multi-tenant reporting are stored. Each tenant writes its QVDs to the storage location specified for it, and the parent app reads them from there. |

All child apps must run the same version of the app as the parent app. Otherwise the tables they store will not fit the parent's data model. The parent pulls the Feedback, Citations and KB_Documents tables from each child along with the other tables.

## Feedback and citations

The app ties each piece of user feedback, and each knowledge base document cited in an answer, to the question it belongs to. This works for both Qlik Answers and Qlik Answers (Legacy).

**Question-level fields.** Every question carries two fields, so you can also select questions that have *no* feedback or citations:

| Field | Values |
| --- | --- |
| `[Question Feedback]` | `Positive`, `Negative`, `Mixed` (both up and down votes), or `No feedback` |
| `[Question Cites Documents]` | `Y` if the answer cited at least one knowledge base document, otherwise `N` |

**Tables.**

* **Feedback** – one row per vote, with the vote and sentiment, reason, comment, review status and date.
* **Citations** – one row per question and cited document, with the date the question first cited the document.
* **KB_Documents** – every file in every knowledge base, plus cited files that have since been removed. It holds each file's type, size, page count and last indexed / modified dates, along with:
  * `[Document Citations]` – the number of distinct questions that cited the file
  * `[Document Last Cited]` and `[Days Since Last Cited]`
  * `[Document Usage Status]` – `Used`, `Not cited` (in the knowledge base but never cited in the app's date window), or `Not in KB anymore` (cited, but since removed from the knowledge base)

**Selecting a knowledge base** shows the questions whose answers *cited* that knowledge base. It does not show every question asked to an assistant that has the knowledge base set up.

**Late feedback.** Users can vote on an answer days after it was given. To catch these votes, each incremental reload pulls the last `vFeedbackLookbackDays` (default 10) days of feedback again. This variable is set on the **Variable Set Up / Config** tab and normally doesn't need to be changed.

## Known limitations

* **Question counts may be slightly lower than actual consumption.** Questions used by Bias detection in Qlik Predict are not yet tracked, so they are not included in the app's question counts.
* **Some late feedback can be missed.** A vote added, changed or removed on an answer older than the `vFeedbackLookbackDays` window is not picked up by incremental reloads.
* **Qlik Answers (Legacy) feedback has no timestamp of its own.** Its date is the last-updated time of the interaction it belongs to.
* **Knowledge bases the connection owner can't see show up as "Deleted KB xxxxxxxx".** If an answer cites a knowledge base in a space that the owner of the data connection's API key can't access, the knowledge base is shown with that placeholder name, and its files are shown as `Not in KB anymore`.
* **Feedback and citations only cover questions in the app's date window.** Help Agent questions are excluded, so their feedback and citations are too.
* **Upgrading from an earlier version.** QVDs written by an earlier version of the app are detected and rebuilt automatically on the first reload. The `Assistants_KB_Link` table and the `[Knowledgebase Tenant Name]` field have been removed (assistants and knowledge bases are now linked through the link table), so custom sheet objects that use them need to be updated.

## Subscription Compatibility

Some monitoring apps are designed for specific Qlik Cloud subscription types. Refer to the compatibility matrix within the [Qlik Cloud Monitoring Apps](https://github.com/qlik-oss/qlik-cloud-monitoring-apps?tab=readme-ov-file#applications) repository.

## Support policy

This app is provided as-is and is not supported by Qlik. Over time, the APIs and
metrics used by the app may change, so it is advised to monitor this repository
for updates, and to update the app promptly when new versions are available.

If you have issues while using this app, support is provided on a best-efforts
basis by contributors to this project.

If you have an issue:

* Review the [Known limitations](#known-limitations) section in this readme to see if your issue is a common one
* Review open and closed [issues](/../../issues)
* Open a [new issue](/../../issues/new), following the issue template

If you are able to resolve the issue, then close your issue with the resolution,
and if you feel inclined, open a PR with your proposed changes so that we can
consider including the improvement in the next release of the app.

Thank you for your support!
