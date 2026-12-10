This repository has been setup for Microsoft personnel to play with a demo GHAzDO environment. 

## Resources ##
 - [GHAzDO pitch deck](https://microsoft.sharepoint.com/teams/GithubSales/_layouts/15/search.aspx/siteall?q=GHAZDO%20Pitch%20Deck) on [ghsales](aka.ms/ghsales)
 - [Sample delivery](https://aka.ms/ghazdo-sample-demo). This is for the java version but the flow is identical. This can be shared directly with customers.
 - [GHAzDO intro demo video](https://www.youtube.com/watch?v=cTkUhKkMD_c), covering why a tool like this is needed and how to set it up. This video is usually hidden behind a form to collect leads so do not spread it to far.
 - [ADO roadmap](https://aka.ms/azdo-roadmap)
 - [PR Gating Script](https://gh.io/GHAzDO_pr_gating). PR Gating is added to this repo via scripts and configurations. The product team plans to add this feature at a later state, the current setup is a temporary workaround. 
 - [GHAzDO documentation](https://learn.microsoft.com/en-us/azure/devops/repos/security/configure-github-advanced-security-features).

## Preparations ##

Please review the GHAzDO pitch deck and the intro demo video. The pitch deck is useful if you need to explain the why of Advanced Security. The demo is a good next step after the customer understands the need. 
Advanced customers might want to dig deeper into the GHAzDO security capabilities. For larger customers, you will get support from the GitHub account team in these discussions if you reach out. 

## Demo for the customer ##

Start by talking about how easy it is to enable GHAzDO and how you can enable it at the repo, project, or organization level. This is a competitive advantage, most of our competitors have clunky setups and extra installs for this. Start by opening the project settings and show where you can enable all for the project and also the checkbox to turn GHAzDO on automatically for new repos. With the latest updates, you can now enable secret scanning and code protection separately, giving you more granular control over which security features to activate. Next, go back to the repo list and show the icon showing GHAzDO is enabled. You can also show the repo enablement page and demonstrate how you can toggle between different scanning options. You can mention the confirmation dialog box that displays the number of new unique active committers. This is a good time to go into the licensing model for GHAzDO to explain how we bill per committer on a pro-rated, monthly basis to your linked Azure subscription. 

Talk about what happens when GHAzDO secret protection is enabled. How we will 'start a background process' to scan for forgotten secrets in the codebase. Leaked credentials are one of the main attack vectors and most of our competitors does not do it. 

Show Push Protection. Create a new ADO PAT that can be used for showing off push protection
[Setup a new ADO PAT](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=Windows#create-a-pat). 
Give it minimal access rights. Copy the key value. I do this in a new tab to make it easy to revoke later. Try to add the ADO PAT to any file. I normally use a markdown file so we don’t break anything in the code. It also lets you mention that our scanning works on any type of file and isn’t dependent on a label like ADO_PAT=x. Try and commit and show the push protection kick in. Mention that inside an IDE this same message would show up in your terminal instead. Show how you can change just 1 char of the PAT, and the push will not be blocked. This shows how we can keep our false positive rate low. Lastly, add skip-secret-scanning:true to your commit message to push the real secret into your code so we can work through the remediation process. Mention this is a break-glass mechanism in the rare case of a false positive or if you need to rotate an existing hard-coded secret. We never want to block a dev from getting their jobs done.

Mention while we bypass the push protection, we will still generate a finding. Switch over to the Advanced Security UI and show the secret finding we just pushed. Open up the finding and talk through how we show the secret and a recommended remediation path. Discuss how we now are able to verify whether secrets are active by communicating with some of our secret scanning partners. 
Swap back to your secret tab and revoke the PAT. Go back to the finding and re-verify that the secret is no longer active. Then use the close alert button. Mention the other options can be used if you want to sign off on the risk. Be sure to point out you can control access to who can sign-off on risk through standard ADO RBAC. By default, contributors can see alerts, project administrators can dismiss alerts, and project collection administrators can turn on/off GHAzDO. Go back to all findings and show that we preserve the history under closed alerts. Show that we have findings from our background/historic scan as well. Mention that we recently expanded support for non-provider patterns (JWT, certs, db connection strings). In the future we’ll also enable AI-based secret scanning for custom secrets. This is already available in the demo environment as part of early access beta testing.

Transition to talking about dependency and code scanning. We now support automatic dependency scanning with one-click enablement. This is currently in public preview. This will automatically "inject" the dependency scanning step into any pipeline targetting your default branch. This is the easiest way to get started with dependency scanning. We're also working towards a preview for CodeQL as well. However, for this demo, we will show the more traditional way of adding dependency and code scanning to a build pipeline.  Show the GHAS pipeline and note the CodeQL and dependency scanning tasks. Walkthrough the options of the initialize step and explain the different types of query packs, need to install CodeQL on self-hosted agents, etc…

Show in the GHAS pipeline build logs the result of a dependency scan. Show the number of direct and transient dependencies. We will check all these libraries against the GitHub advisory database. Any libraries used with known vulnerabilities will be flagged and show in the GHAzDO UI. Show the dependency alerts. Mention how you can sort/filter for example to look at just critical vulnerabilities. Dig into one vulnerability. Talk about the details and show the link out to the GitHub Advisory Database. Mention that soon we will have a deeper integration with ADO with dependabot where PRs will get created automatically to update vulnerable libraries.

Switch to code scanning. Talk about how CodeQL is a two-step process, of first building a Database describing the dataflow of the application and that we then run queries against this database. Show the results of the code scanning. Dig into one vulnerability and show the details. Jump into the code that is referenced, I usually pick a SQL injection. Show the code and explain the issue, mention that we know in this instance that the SQL query is user controlled, that is, the tool has detected that some parts of the SQL query comes unfiltered from user input. Again, since we can follow the data from source to sink we can keep our false positive rate low. 

While you are in the code scanning alert details page, show the new Copilot Autofix preview flow. For supported CodeQL alerts, click **Generate fix** in the Advanced Security experience to generate a remediation PR directly from the alert. Walk through reviewing the proposed change, refining if needed, and merging through normal PR checks/policies. Note that Autofix can take a minute or two to generate, so consider pre-staging this by triggering a fix before the demo and having the result ready to show. The SQL injection alerts are a good candidate in the .NET version of the demo. Mention this is currently in limited private preview and requires signup via [form](https://nam.dcv.ms/VeDNq3VRhX). A sample demo video can be found [here](https://microsoft.sharepoint.com/:v:/r/sites/DevRel/_layouts/15/stream.aspx?id=%2Fsites%2FDevRel%2FContent%20Library%2FDeveloper%20Programs%2FMSFT%20Build%202026%2FAzure%20DevOps%2FAutofix%20for%20Code%20Scanning%20Alerts%20on%20Azure%20Pipelines.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQpS_YByqWhdRrvsC7zSTSiiEgUDG_ZOnym50nW9sjxOuWnh_A).

PR gating come up in most discussions. That is, the ability to block new code going into the main branch if it adds any new vulnerabilities. If this come up, show the PR that is there and blocked. Show how a branch policy has been set on the main branch. Show the result of the PR - how it has been annotated with information about the vulnerabilities. Jump into the details referenced in the PR annotation and show how the scan has happened on the PR branch. Currently, this is done through a [custom script]( (https://gh.io/GHAzDO_pr_gating) but will soon be available as part of GHAzDO itself.

If you want to show Copilot Code Review in Azure Repos, use the sample PR in this demo. The PR has already requested Copilot to review the code so you don't need to trigger it manually — just open the PR and the review will already be there (or in progress). Explain to the audience that Copilot Code Review can be requested manually by going to the **Reviewers** section and clicking **Request** next to **Copilot Code Review**. Walk through the suggestions show that for simple fixes Copilot may suggestion fixes in line. Other more complicated requests might require manual intervention. Mention this is currently in limited private preview and requires signup via [form](https://nam.dcv.ms/VeDNq3VRhX). A brief demo video can be found [here](https://microsoft.sharepoint.com/:v:/r/sites/DevRel/_layouts/15/stream.aspx?id=%2Fsites%2FDevRel%2FContent%20Library%2FDeveloper%20Programs%2FMSFT%20Build%202026%2FAzure%20DevOps%2FGetting%20Started%20with%20Copilot%20Code%20Review%20for%20Azure%20Repos.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQrnPfnYSwVWQKpwgBDgLsbTEgUDLgenynp43Of-k9SItCjS2Q).

Discuss our new Security Overview page (org settings -> security -> security overview). This helps aggregate results beyond just the repo level. Note that this is just our first pass and there are plans to continue to expand these pages to bring more parity with what is available within GitHub. For customers looking for more information you can disuss the integration with Microsoft Defender. If you have access to Contoso Hotels, you should be able to show the basic experience within the Azure portal. 

For users of other security tools or for those with languages not supported in CodeQL like Terraform you can mention how we can import in findings from other tools and bring them into GHAzDO. The GHAS pipeline already has this in place with a prebuilt task in the marketplace for Trivy. If you show the code scanning findings you can show you can select a filter for tool=trivy. You can show a sample alert and mention the description here will come from the 3rd party vendor, not MSFT.


## Recent GHAzDO Releases ##

Stay informed about the latest GHAzDO improvements and features with these recent sprint updates:

### June 17, 2026 - Sprint 275 Update ###
[Sprint 275 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2026/ghazdo/sprint-275-update)

- Copilot Autofix for CodeQL alerts entered limited public preview, with PR-based fix suggestions.

- CodeQL default setup rollout completed for all customers, and PR status checks reached general availability.

- Build service identity access to Advanced Security alerts is being removed in favor of status-check based gating.

### May 5, 2026 - Sprint 273 Update ###
[Sprint 273 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2026/ghazdo/sprint-273-update)

- Security overview now hides deleted repositories and repos where Advanced Security is disabled, keeping org views accurate.

### April 14, 2026 - Sprint 272 Update ###
[Sprint 272 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2026/ghazdo/sprint-272-update)

- CodeQL default setup launched in public preview for one-click code scanning enablement.

- Security overview added combined alerts and campaign views to help coordinate remediation at scale.

- Secret alert UX added an "All" confidence filter as the default view.

### March 31, 2026 - Sprint 271 Update ###
[Sprint 271 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2026/ghazdo/sprint-271-update)

- Advanced Security PR status checks were introduced for branch policies with both new-only and all-alert gating options.

- Security overview exports are now available for Risk and Coverage views.

- Added audit log coverage for enablement changes and automatic cleanup for alerts tied to stale pipeline configs.

### March 5, 2026 - Sprint 270 Update ###
[Sprint 270 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2026/ghazdo/sprint-270-update)

- Push protection bypasses are now logged in Azure DevOps audit logs with repository, secret type, and actor details.

### February 17, 2026 - Sprint 269 Update ###
[Sprint 269 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2026/ghazdo/sprint-269-update)

- Security overview now enforces Advanced Security alert-read permissions across Risk and Coverage views.

- Coverage now flags tools with scans older than 90 days to highlight stale scanning configurations.

- Build identity restrictions for Advanced Security APIs were introduced, then temporarily rolled back.

### January 26, 2026 - Sprint 268 Update ###
[Sprint 268 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2026/ghazdo/sprint-268-update)

- CodeQL default setup entered private preview and CodeQL tasks moved to Node.js v24 requirements.

- CodeQL Autobuild was deprecated in favor of buildless scanning (`buildtype: none`).

- Added a secret validation service hook event and a new API for linking work items to alerts.

### Dec 19, 2025 - Sprint 266 Update ###
[Sprint 266 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2025/ghazdo/sprint-266-update)

- Secret alerts now expose richer asset metadata via API for faster risk triage.

- Code scanning added Rust support and expanded buildless scanning support for C/C++.

### Nov 4, 2025 - Sprint 264 Update ###
[Sprint 264 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2025/ghazdo/sprint-264-update)

- Work item linking for Advanced Security alerts is now generally available.

- One-click dependency scanning reached general availability for repo, project, and org setup flows.

- CodeQL automatic install throttling issues were addressed for more reliable pipeline runs.

### Sept 25, 2025 - Sprint 262 Update ###
[Sprint 262 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2025/ghazdo/sprint-262-update)

- New state filter available for Coverage in security overview to see what features are enabled across your organization

- Enhanced filtering by project and added search capabilities for Coverage

- Granular enablement panels now available for project and organization-level enablement


### Sept 4, 2025 - Sprint 261 Update ###
[Sprint 261 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2025/ghazdo/sprint-261-update)

- New SARIF processing completed service hook event for better integration with third-party tools

### Aug 11, 2025 - Sprint 260 Update ###
[Sprint 260 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2025/ghazdo/sprint-260-update)

- New secret scanning patterns for improved detection of sensitive information. See [full list](https://learn.microsoft.com/azure/devops/repos/security/github-advanced-security-secret-scan-patterns?view=azure-devops#partner-provider-patterns).

- Periodic repository re-scans performed for secret scanning to scan for newly introduced secret patterns in existing code.

- Alert dismissal reason now visible in the UI to improve auditability of dismissed alerts.

- Secret validity checking goes GA. This feature checks if a detected secret is still valid by querying the provider's API, helping to reduce false positives.

### July 17, 2025 - Sprint 259 Update ###
[Sprint 259 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2025/ghazdo/sprint-259-update)

- Advanced Security properly picks up on default branch changes and deleted branches

### June 30, 2025 - Sprint 258 Update ###
[Sprint 258 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2025/ghazdo/sprint-258-update)

- One click enablement for dependency scanning now in public preview

- Service hooks for GitHub Advanced Security for Azure DevOps alerts generally available  

### June 16, 2025 - Sprint 257 Update ###
[Sprint 257 Release Notes](https://learn.microsoft.com/azure/devops/release-notes/2025/ghazdo/sprint-257-update)

- GitHub Advanced Security is now available as GitHub Secret Protection and Code Security for Azure DevOps